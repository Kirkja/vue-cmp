<script setup>
import { ref, computed, watch, onMounted } from 'vue'

const props = defineProps({
  // Static rows (array of objects). Ignored if `url` is set.
  data: { type: Array, default: () => [] },
  // REST endpoint returning a JSON array (or an object, see `dataPath`).
  url: { type: String, default: '' },
  // Optional fetch() init, e.g. { headers: { Authorization: '...' } }
  fetchOptions: { type: Object, default: () => ({}) },
  // Key of the array inside the response, e.g. "items". Empty = response is the array.
  dataPath: { type: String, default: '' },
  // [{ key, label, type: 'text'|'int'|'double', precision, hidden,
  //    sortable, class, style, headerClass, headerStyle, cellClass, cellStyle }]
  columns: { type: Array, required: true },
  // Styling hooks
  tableClass: { type: [String, Array, Object], default: '' },
  tableStyle: { type: [String, Object], default: '' },
  // (row, rowIndex) => class/style
  rowClass: { type: Function, default: () => '' },
  rowStyle: { type: Function, default: () => ({}) },
  // (value, row, column) => class/style
  cellClass: { type: Function, default: () => '' },
  cellStyle: { type: Function, default: () => ({}) },
})

const rows = ref([])
const loading = ref(false)
const error = ref('')
const sortKey = ref('')
const sortDir = ref('asc')
const hiddenKeys = ref(new Set(props.columns.filter(c => c.hidden).map(c => c.key)))
const showColumnMenu = ref(false)

async function load() {
  if (!props.url) {
    rows.value = props.data
    return
  }
  loading.value = true
  error.value = ''
  try {
    const res = await fetch(props.url, props.fetchOptions)
    if (!res.ok) throw new Error(`HTTP ${res.status}`)
    const json = await res.json()
    const arr = props.dataPath
      ? props.dataPath.split('.').reduce((o, k) => o?.[k], json)
      : json
    rows.value = Array.isArray(arr) ? arr : []
  } catch (e) {
    error.value = e.message
    rows.value = []
  } finally {
    loading.value = false
  }
}

onMounted(load)
watch(() => props.url, load)
watch(() => props.data, () => { if (!props.url) rows.value = props.data })

const visibleColumns = computed(() =>
  props.columns.filter(c => !hiddenKeys.value.has(c.key))
)

function toggleColumn(key) {
  const s = new Set(hiddenKeys.value)
  s.has(key) ? s.delete(key) : s.add(key)
  hiddenKeys.value = s
}

function toggleSort(col) {
  if (col.sortable === false) return
  if (sortKey.value === col.key) {
    sortDir.value = sortDir.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortKey.value = col.key
    sortDir.value = 'asc'
  }
}

function coerce(value, col) {
  if (value === null || value === undefined || value === '') return null
  if (col.type === 'int') {
    const n = parseInt(value, 10)
    return Number.isNaN(n) ? null : n
  }
  if (col.type === 'double') {
    const n = parseFloat(value)
    return Number.isNaN(n) ? null : n
  }
  return String(value)
}

function format(value, col) {
  const v = coerce(value, col)
  if (v === null) return ''
  if (col.type === 'double') return v.toFixed(col.precision ?? 2)
  return String(v)
}

const sortedRows = computed(() => {
  const col = props.columns.find(c => c.key === sortKey.value)
  if (!col) return rows.value
  const dir = sortDir.value === 'asc' ? 1 : -1
  return [...rows.value].sort((a, b) => {
    const av = coerce(a[col.key], col)
    const bv = coerce(b[col.key], col)
    if (av === null && bv === null) return 0
    if (av === null) return 1   // nulls always last
    if (bv === null) return -1
    if (typeof av === 'number') return (av - bv) * dir
    return av.localeCompare(bv, undefined, { sensitivity: 'base' }) * dir
  })
})

function alignFor(col) {
  return col.type === 'int' || col.type === 'double' ? 'right' : 'left'
}
</script>

<template>
  <div class="dg-wrap">
    <div class="dg-toolbar">
      <button type="button" class="dg-btn" @click="showColumnMenu = !showColumnMenu">
        Columns
      </button>
      <div v-if="showColumnMenu" class="dg-menu">
        <label v-for="c in columns" :key="c.key" class="dg-menu-item">
          <input type="checkbox"
                 :checked="!hiddenKeys.has(c.key)"
                 @change="toggleColumn(c.key)" />
          {{ c.label ?? c.key }}
        </label>
      </div>
    </div>

    <div v-if="loading" class="dg-msg">Loading...</div>
    <div v-else-if="error" class="dg-msg dg-error">Error: {{ error }}</div>

    <table v-else class="dg-table" :class="tableClass" :style="tableStyle">
      <thead>
        <tr>
          <th v-for="c in visibleColumns" :key="c.key"
              :class="['dg-th', { 'dg-sortable': c.sortable !== false }, c.headerClass]"
              :style="[{ textAlign: alignFor(c) }, c.style, c.headerStyle]"
              @click="toggleSort(c)">
            {{ c.label ?? c.key }}
            <span v-if="sortKey === c.key">{{ sortDir === 'asc' ? ' ▲' : ' ▼' }}</span>
          </th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(row, i) in sortedRows" :key="i"
            :class="rowClass(row, i)" :style="rowStyle(row, i)">
          <td v-for="c in visibleColumns" :key="c.key"
              :class="[c.class, c.cellClass, cellClass(row[c.key], row, c)]"
              :style="[{ textAlign: alignFor(c) }, c.style, c.cellStyle, cellStyle(row[c.key], row, c)]">
            <slot :name="`cell-${c.key}`" :value="row[c.key]" :row="row">
              {{ format(row[c.key], c) }}
            </slot>
          </td>
        </tr>
        <tr v-if="!sortedRows.length">
          <td :colspan="visibleColumns.length || 1" class="dg-msg">No data</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.dg-wrap { position: relative; font-family: system-ui, sans-serif; }
.dg-toolbar { margin-bottom: 6px; position: relative; }
.dg-btn { padding: 4px 10px; cursor: pointer; }
.dg-menu { position: absolute; z-index: 10; background: #fff; border: 1px solid #ccc;
           padding: 6px; display: flex; flex-direction: column; gap: 4px; }
.dg-table { border-collapse: collapse; width: 100%; }
.dg-th, .dg-table td { border: 1px solid #ddd; padding: 6px 10px; }
.dg-th { background: #f3f4f6; user-select: none; }
.dg-sortable { cursor: pointer; }
.dg-msg { padding: 10px; text-align: center; color: #666; }
.dg-error { color: #b00020; }
</style>