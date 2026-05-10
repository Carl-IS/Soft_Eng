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
            <button class="date-filter-btn" @click="openCalendar" type="button" aria-label="Filter by date range">
              <svg class="calendar-icon" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
                <line x1="16" y1="2" x2="16" y2="6"></line>
                <line x1="8" y1="2" x2="8" y2="6"></line>
                <line x1="3" y1="10" x2="21" y2="10"></line>
              </svg>
            </button>
            <button v-if="dateRange.length" class="clear-range-btn" @click.stop="clearDateFilter">X</button>
            <input ref="calendarInput" type="text" class="calendar-hidden-input" />
          </div>
        </div>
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

      <div class="table-footer">
        <span class="total-rows">Total rows: {{ meta.total }}</span>
        <div class="pagination" v-if="meta.totalPages > 1">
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
const activeRangeField = ref('start')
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
  activeRangeField.value = 'start'
  calendarInstance?.clear()
  updateCalendarRangeHeader()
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

function formatCalendarHeaderDate(date, fallback) {
  if (!date) return fallback
  return date.toLocaleDateString('en-US', { month: 'short', day: '2-digit', year: 'numeric' })
}

function normalizeCalendarDate(date) {
  return new Date(date.getFullYear(), date.getMonth(), date.getDate())
}

function setActiveRangeField(field) {
  activeRangeField.value = field
  updateCalendarRangeHeader()
  calendarInstance?.open()
}

function syncCalendarSelection(instance = calendarInstance) {
  instance?.setDate(dateRange.value, false)
}

function handleCalendarChange(selectedDates, instance = calendarInstance) {
  const pickedDate = selectedDates[selectedDates.length - 1]

  if (!pickedDate) {
    dateRange.value = []
    activeRangeField.value = 'start'
    updateCalendarRangeHeader(instance)
    return
  }

  const picked = normalizeCalendarDate(pickedDate)
  const [currentStart, currentEnd] = dateRange.value

  if (activeRangeField.value === 'end') {
    if (currentStart && picked >= normalizeCalendarDate(currentStart)) {
      dateRange.value = [currentStart, picked]
      activeRangeField.value = 'start'
    } else {
      dateRange.value = [picked]
      activeRangeField.value = 'end'
    }
  } else if (currentEnd && picked <= normalizeCalendarDate(currentEnd)) {
    dateRange.value = [picked, currentEnd]
    activeRangeField.value = 'end'
  } else {
    dateRange.value = [picked]
    activeRangeField.value = 'end'
  }

  syncCalendarSelection(instance)
  updateCalendarRangeHeader(instance)
}

function updateCalendarRangeHeader(instance = calendarInstance, selectedDates = dateRange.value) {
  const calendar = instance?.calendarContainer
  if (!calendar) return

  let header = calendar.querySelector('.pinpoint-range-header')

  if (!header) {
    header = document.createElement('div')
    header.className = 'pinpoint-range-header'
    header.innerHTML = '<button type="button" class="pinpoint-range-date" data-range-start></button><button type="button" class="pinpoint-range-date" data-range-end></button>'
    calendar.insertBefore(header, calendar.firstChild)
    header.querySelector('[data-range-start]').addEventListener('click', () => setActiveRangeField('start'))
    header.querySelector('[data-range-end]').addEventListener('click', () => setActiveRangeField('end'))
  }

  const startButton = header.querySelector('[data-range-start]')
  const endButton = header.querySelector('[data-range-end]')
  startButton.textContent = formatCalendarHeaderDate(selectedDates[0], 'Start date')
  endButton.textContent = formatCalendarHeaderDate(selectedDates[1], 'End date')
  startButton.classList.toggle('active', activeRangeField.value === 'start')
  endButton.classList.toggle('active', activeRangeField.value === 'end')
}

watch([search, dateRange], () => {
  clearTimeout(filterTimer)
  filterTimer = setTimeout(() => loadHistory(1), 250)
}, { deep: true })

onMounted(() => {
  calendarInstance = flatpickr(calendarInput.value, {
    mode: 'range',
    dateFormat: 'Y-m-d',
    monthSelectorType: 'dropdown',
    clickOpens: false,
    positionElement: dateFilterContainer.value,
    onReady(selectedDates, _dateStr, instance) {
      updateCalendarRangeHeader(instance, selectedDates)
    },
    onOpen(selectedDates, _dateStr, instance) {
      updateCalendarRangeHeader(instance, selectedDates)
    },
    onChange(selectedDates, _dateStr, instance) {
      handleCalendarChange(selectedDates, instance)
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
.controls input { width: 100%; height: 38px; padding: 8px 12px 8px 34px; border: 1px solid #000; border-radius: 6px; color: #000; background: white; font-size: 15px; }
.controls-right { display: flex; align-items: center; gap: 8px; }
.date-range-filter {
  display: flex;
  align-items: center;
  gap: 8px;
  position: relative;
}
.date-filter-btn {
  width: 38px;
  height: 38px;
  padding: 0;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  background: #ffffff;
  color: #64748b;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  box-shadow: 0 1px 2px rgba(0,0,0,0.05);
}
.date-filter-btn:hover {
  border-color: #cbd5e1;
  background: #f7f7f7;
  color: #1e293b;
}
.date-filter-btn .calendar-icon { display: block; flex-shrink: 0; }
:global(.pinpoint-range-header) {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0;
  padding: 12px 12px 8px;
}
:global(.pinpoint-range-date) {
  min-height: 32px;
  border: 1px solid #b8b8b8;
  background: #fff;
  color: #111;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  font-family: inherit;
  font-weight: 500;
  padding: 0 8px;
  cursor: pointer;
}
:global(.pinpoint-range-date + .pinpoint-range-date) {
  border-left: none;
}
:global(.pinpoint-range-date.active) {
  border-color: #64748b;
  box-shadow: inset 0 0 0 1px #64748b;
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
.table-footer { display: grid; grid-template-columns: 1fr auto 1fr; align-items: center; min-height: 40px; padding: 0 45px; margin-top: 10px; column-gap: 16px; }
.total-rows { grid-column: 1; justify-self: start; font-size: 12px; font-style: italic; color: #777; }
.pagination { grid-column: 2; justify-self: center; display: flex; gap: 5px; }
.page-btn { width: 32px; height: 32px; padding: 0; border: 1px solid #222; background: #fff; cursor: pointer; border-radius: 5px; color: #000; font-size: 13px; line-height: 1; transition: all 0.15s ease; user-select: none; }
.page-btn.active { background: #777b80; color: #fff; border-color: #777b80; }
.page-btn:disabled { opacity: 0.4; cursor: not-allowed; }
.page-info { font-size: 12px; color: #555; white-space: nowrap; }
.btn.primary { background-color: #777777; color: white; padding: 10px 20px; border: none; border-radius: 6px; font-weight: 600; cursor: pointer; transition: background-color 0.25s ease; user-select: none; box-shadow: 0 3px 6px rgba(0, 82, 204, 0.4); }
.btn.primary:disabled { background-color: #a0a8b9; cursor: not-allowed; box-shadow: none; color: #d0d4db; }
</style>
