<template>
  <div class="page">
    <div class="card">
      <div class="page-header">
        <h2>History Records</h2>
        <button class="btn primary" @click="downloadCSV" :disabled="isDownloading">
          {{ isDownloading ? 'Downloading...' : 'Download CSV' }}
        </button>
      </div>

      <div class="controls">
        <div class="search-box">
          <input type="text" placeholder="Search Tracking Number" v-model="search" />
        </div>

        <div class="controls-right">
          <div class="date-range-filter" ref="dateFilterContainer">
            <span class="filter-label">From</span>
            <div class="date-input-box" @click="openCalendar">
              <span>{{ startDateText }}</span>
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"></polyline></svg>
            </div>

            <span class="filter-label">To</span>
            <div class="date-input-box" @click="openCalendar">
              <span>{{ endDateText }}</span>
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"></polyline></svg>
            </div>

            <button v-if="dateRange.length" class="clear-range-btn" @click.stop="clearDateFilter">X</button>
          </div>
        </div>

        <input ref="calendarInput" type="text" class="calendar-hidden-input" />
      </div>

      <p v-if="pageError" class="page-message error">{{ pageError }}</p>

      <table>
        <thead>
          <tr>
            <th>Tracking Number</th>
            <th>Date</th>
            <th>Action</th>
          </tr>
        </thead>

        <tbody>
          <tr v-if="loading">
            <td colspan="3" class="table-state">Loading history...</td>
          </tr>
          <tr v-else-if="records.length === 0">
            <td colspan="3" class="table-state">No history records found.</td>
          </tr>
          <tr v-for="record in records" :key="record.id">
            <td>{{ record.trackingNumber || '-' }}</td>
            <td>{{ formatDate(record.date) }}</td>
            <td>{{ record.action }}</td>
          </tr>
        </tbody>
      </table>

      <div class="table-footer" v-if="meta.totalPages > 1">
        <div class="pagination">
          <button class="page-btn" :disabled="meta.page === 1 || loading" @click="changePage(1)"><<</button>
          <button class="page-btn" :disabled="meta.page === 1 || loading" @click="changePage(meta.page - 1)"><</button>
          <button v-for="page in visiblePages" :key="page" class="page-btn" :class="{ active: meta.page === page }" @click="changePage(page)">{{ page }}</button>
          <button class="page-btn" :disabled="meta.page === meta.totalPages || loading" @click="changePage(meta.page + 1)">></button>
          <button class="page-btn" :disabled="meta.page === meta.totalPages || loading" @click="changePage(meta.totalPages)">>></button>
        </div>

        <span class="page-info">Page {{ meta.page }} of {{ meta.totalPages }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import flatpickr from 'flatpickr'
import 'flatpickr/dist/flatpickr.css'
import { apiJsonRequest, downloadFile } from '../lib/api'

const search = ref('')
const calendarInput = ref(null)
const dateRange = ref([])
const records = ref([])
const loading = ref(false)
const pageError = ref('')
const dateFilterContainer = ref(null)
const isDownloading = ref(false)
const meta = ref({ page: 1, pageSize: 10, total: 0, totalPages: 1 })
const maxVisiblePages = 3
let calendarInstance = null
let filterTimer = null

const selectedRangeText = computed(() => {
  if (dateRange.value.length !== 2) return ''
  const [start, end] = dateRange.value
  return `${start.toISOString().slice(0, 10)} - ${end.toISOString().slice(0, 10)}`
})

const startDateText = computed(() => {
  if (!dateRange.value[0]) return 'Select Date'
  return dateRange.value[0].toLocaleDateString('en-GB', { day: '2-digit', month: 'long', year: 'numeric' })
})

const endDateText = computed(() => {
  if (!dateRange.value[1]) return 'Select Date'
  return dateRange.value[1].toLocaleDateString('en-GB', { day: '2-digit', month: 'long', year: 'numeric' })
})

const visiblePages = computed(() => {
  const pages = []
  let start = meta.value.page - 1
  let end = meta.value.page + 1

  if (start < 1) {
    start = 1
    end = Math.min(maxVisiblePages, meta.value.totalPages)
  }

  if (end > meta.value.totalPages) {
    end = meta.value.totalPages
    start = Math.max(1, end - maxVisiblePages + 1)
  }

  for (let i = start; i <= end; i += 1) pages.push(i)
  return pages
})

function buildHistoryParams(page = meta.value.page) {
  return {
    page,
    pageSize: meta.value.pageSize,
    search: search.value.trim() || undefined,
    dateFrom: dateRange.value[0] ? dateRange.value[0].toISOString().slice(0, 10) : undefined,
    dateTo: dateRange.value[1] ? dateRange.value[1].toISOString().slice(0, 10) : undefined,
  }
}

function formatDate(value) {
  if (!value) return '-'
  return new Date(value).toLocaleDateString(undefined, { year: 'numeric', month: 'long', day: 'numeric' })
}

function openCalendar() {
  calendarInstance?.open()
}

function clearDateFilter() {
  dateRange.value = []
  calendarInstance?.clear()
}

async function loadHistory(page = meta.value.page) {
  loading.value = true
  pageError.value = ''

  try {
    const payload = await apiJsonRequest('/history', { params: buildHistoryParams(page) })
    records.value = payload.data ?? []
    meta.value = payload.meta ?? meta.value
  } catch (error) {
    pageError.value = error.message
    records.value = []
  } finally {
    loading.value = false
  }
}

function changePage(page) {
  if (page < 1 || page > meta.value.totalPages) return
  loadHistory(page)
}

async function downloadCSV() {
  isDownloading.value = true

  try {
    await downloadFile('/history/export.csv', {
      params: buildHistoryParams(),
      filename: 'history-records.csv',
    })
  } catch (error) {
    alert(error.message)
  } finally {
    isDownloading.value = false
  }
}

watch([search, dateRange], () => {
  clearTimeout(filterTimer)
  filterTimer = setTimeout(() => loadHistory(1), 250)
}, { deep: true })

onMounted(() => {
  calendarInstance = flatpickr(calendarInput.value, {
    mode: 'range',
    dateFormat: 'Y-m-d',
    clickOpens: false,
    positionElement: dateFilterContainer.value,
    onChange(selectedDates) {
      dateRange.value = [...selectedDates]
    },
  })

  loadHistory(1)
})
</script>

<style scoped>
.page { padding: 24px; background: #f5f6f8; min-height: 100vh; }
.card { background: white; border-radius: 10px; padding: 20px; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; font-size: 25px; color: #000; }
.page-header h2 { font-size: inherit; font-weight: 700; margin: 0; }
.controls { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; gap: 12px; flex-wrap: wrap; }
.search-box {
  position: relative;
  width: 240px;
}
.search-box::before {
  content: "";
  position: absolute;
  left: 11px;
  top: 50%;
  width: 12px;
  height: 12px;
  border: 1.8px solid #0a1633;
  border-radius: 50%;
  transform: translateY(-50%);
  pointer-events: none;
}
.search-box::after {
  content: "";
  position: absolute;
  left: 22px;
  top: 50%;
  width: 6px;
  height: 1.8px;
  background: #0a1633;
  transform: translateY(5px) rotate(45deg);
  transform-origin: left center;
  pointer-events: none;
}
.controls input { width: 100%; padding: 8px 12px 8px 34px; border: 1px solid #000; border-radius: 4px; color: #000; background: white; }
.controls-right { display: flex; align-items: center; gap: 8px; }
.date-range-filter {
  display: flex;
  align-items: center;
  gap: 10px;
  position: relative;
}
.filter-label {
  font-size: 14px;
  font-weight: 600;
  color: #333;
}
.date-input-box {
  background: #ffffff;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 8px 14px;
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  min-width: 180px;
  justify-content: space-between;
  box-shadow: 0 1px 2px rgba(0,0,0,0.05);
  transition: border-color 0.2s;
}
.date-input-box:hover {
  border-color: #ff6b00;
}
.date-input-box span {
  font-size: 13px;
  color: #555;
}
.date-input-box svg {
  color: #888;
}
.clear-range-btn {
  background: #eee;
  border: none;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  font-weight: bold;
  cursor: pointer;
  font-size: 11px;
  color: #666;
  display: flex;
  align-items: center;
  justify-content: center;
}
.clear-range-btn:hover {
  background: #ffdada;
  color: #c50c0c;
}
.calendar-hidden-input {
  position: absolute;
  width: 0;
  height: 0;
  opacity: 0;
  pointer-events: none;
  border: none;
}
.page-message { margin-bottom: 12px; font-size: 13px; }
.page-message.error { color: #a32900; }
.table-state { text-align: center; color: #666; }
table { width: 100%; border-collapse: collapse; font-size: 14px; }
th, td { padding: 12px 20px; border-bottom: 1px solid #ccc; text-align: center; color: #000; }
th { font-weight: 600; color: #444; }
.table-footer { margin-top: 16px; display: flex; justify-content: center; align-items: center; gap: 12px; }
.pagination { display: flex; gap: 6px; }
.page-btn { padding: 6px 12px; border: 1px solid #000; background: #fff; cursor: pointer; border-radius: 4px; color: #000; transition: all 0.15s ease; user-select: none; }
.page-btn.active { background: #888b8e; color: #fff; }
.page-btn:disabled { opacity: 0.4; cursor: not-allowed; }
.page-info { font-size: 13px; color: #444; }
.btn.primary { background-color: #777777; color: white; padding: 10px 20px; border: none; border-radius: 6px; font-weight: 600; cursor: pointer; transition: background-color 0.25s ease; user-select: none; box-shadow: 0 3px 6px rgba(0, 82, 204, 0.4); }
.btn.primary:disabled { background-color: #a0a8b9; cursor: not-allowed; box-shadow: none; color: #d0d4db; }
</style>
