<template>
  <div class="page">
    <div class="card">
      <div class="page-header">
        <h2>Reports / Issues</h2>
        <div class="header-actions">
          <button class="btn" :disabled="!selectedIssue || loading" @click="openEdit">Edit</button>
        </div>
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

          <button class="btn filter" @click="openFilter">
            Filter
            <svg class="filter-icon" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
              <polyline points="6 9 12 15 18 9"></polyline>
            </svg>
          </button>
        </div>
      </div>

      <p v-if="pageError" class="page-message error">{{ pageError }}</p>

      <table>
        <thead>
          <tr>
            <th></th>
            <th>Tracking Number</th>
            <th>Date Reported</th>
            <th>Remarks</th>
            <th>Status</th>
          </tr>
        </thead>

        <tbody>
          <tr v-if="loading">
            <td colspan="5" class="table-state">Loading reports...</td>
          </tr>
          <tr v-else-if="issues.length === 0">
            <td colspan="5" class="table-state">No reports found.</td>
          </tr>
          <tr
            v-for="issue in issues"
            :key="issue.id"
            @click="toggleSelection(issue)"
            :class="{ selected: selectedIssueId === issue.id }"
          >
            <td><input type="radio" name="selectedIssue" :checked="selectedIssueId === issue.id" /></td>
            <td>{{ issue.trackingNumber }}</td>
            <td>{{ formatDate(issue.reportedAt) }}</td>
            <td class="remarks">{{ issue.remarks }}</td>
            <td><span :class="['status', issue.status.toLowerCase()]">{{ issue.status }}</span></td>
          </tr>
        </tbody>
      </table>

      <div class="table-footer">
        <span class="total-rows">Total rows: {{ meta.total }}</span>
        <div class="pagination" v-if="meta.totalPages > 1">
          <div class="pagination-buttons">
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

    <div v-if="showEditModal" class="modal-backdrop" @click.self="closeEdit">
      <div class="modal edit-modal">
        <button class="modal-close" @click="closeEdit">x</button>
        <h3>Edit Reports / Issues</h3>

        <div class="form-group">
          <label>Tracking Number</label>
          <div class="readonly-box">{{ editForm.trackingNumber }}</div>
        </div>

        <div class="form-group">
          <label>Remarks</label>
          <textarea v-model="editForm.remarks" placeholder="Enter text" class="remarks-textbox"></textarea>
        </div>

        <div class="form-group">
          <label>Edit Status</label>
          <div class="status-options">
            <label><input type="radio" value="Unresolved" v-model="editForm.status" /> Unresolved</label>
            <label><input type="radio" value="Resolved" v-model="editForm.status" /> Resolved</label>
          </div>
        </div>

        <p v-if="editError" class="page-message error">{{ editError }}</p>

        <div class="form-actions">
          <button class="btn primary update-btn" @click="updateIssue" :disabled="savingEdit">{{ savingEdit ? 'Saving...' : 'Update' }}</button>
        </div>
      </div>
    </div>

    <div v-if="showFilterPopup" class="filter-backdrop" @click.self="closeFilter">
      <div class="filter-popup">
        <h4>Status</h4>
        <div class="filter-group">
          <label><input type="checkbox" v-model="filterStatus.Resolved" /> Resolved</label>
          <label><input type="checkbox" v-model="filterStatus.Unresolved" /> Unresolved</label>
        </div>

        <div class="filter-actions">
          <button class="btn" @click="clearFilter">Clear</button>
          <button class="btn primary" @click="closeFilter">Apply</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import flatpickr from 'flatpickr'
import 'flatpickr/dist/flatpickr.css'
import { apiJsonRequest, apiRequest } from '../lib/api'

const search = ref('')
const selectedIssueId = ref(null)
const showEditModal = ref(false)
const showFilterPopup = ref(false)
const loading = ref(false)
const savingEdit = ref(false)
const pageError = ref('')
const editError = ref('')
const issues = ref([])
const pageSize = 15
const maxVisiblePages = 3
const meta = ref({ page: 1, pageSize, total: 0, totalPages: 1 })
const calendarInput = ref(null)
const dateFilterContainer = ref(null)
const dateRange = ref([])
const activeRangeField = ref('start')
let filterTimer = null
let calendarInstance = null

const filterStatus = ref({ Resolved: false, Unresolved: false })
const selectedIssue = computed(() => issues.value.find(issue => issue.id === selectedIssueId.value) ?? null)
const editForm = ref({ id: '', trackingNumber: '', remarks: '', status: 'Unresolved' })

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

function buildReportParams(page = meta.value.page) {
  const activeStatuses = Object.keys(filterStatus.value).filter(key => filterStatus.value[key])
  return {
    page,
    pageSize,
    search: search.value.trim() || undefined,
    status: activeStatuses.length ? activeStatuses.join(',') : undefined,
    dateFrom: dateRange.value[0] ? dateRange.value[0].toISOString().slice(0, 10) : undefined,
    dateTo: dateRange.value[1] ? dateRange.value[1].toISOString().slice(0, 10) : undefined,
  }
}

function formatDate(value) {
  if (!value) return '-'
  return new Date(value).toLocaleDateString(undefined, { year: 'numeric', month: 'long', day: 'numeric' })
}

async function loadReports(page = meta.value.page) {
  loading.value = true
  pageError.value = ''

  try {
    const payload = await apiJsonRequest('/reports', { params: buildReportParams(page) })
    issues.value = payload.data ?? []
    meta.value = payload.meta ?? meta.value

    if (selectedIssueId.value && !issues.value.some(issue => issue.id === selectedIssueId.value)) {
      selectedIssueId.value = null
    }
  } catch (error) {
    pageError.value = error.message
    issues.value = []
    selectedIssueId.value = null
  } finally {
    loading.value = false
  }
}

function changePage(page) {
  if (page < 1 || page > meta.value.totalPages) return
  loadReports(page)
}

function toggleSelection(issue) {
  selectedIssueId.value = selectedIssueId.value === issue.id ? null : issue.id
}

function openEdit() {
  if (!selectedIssue.value) return
  editError.value = ''
  editForm.value = {
    id: selectedIssue.value.id,
    trackingNumber: selectedIssue.value.trackingNumber,
    remarks: selectedIssue.value.remarks,
    status: selectedIssue.value.status,
  }
  showEditModal.value = true
}

function closeEdit() {
  showEditModal.value = false
}

async function updateIssue() {
  savingEdit.value = true
  editError.value = ''

  try {
    await apiRequest(`/reports/${editForm.value.id}`, {
      method: 'PATCH',
      body: {
        remarks: editForm.value.remarks,
        status: editForm.value.status,
      },
    })
    closeEdit()
    await loadReports(meta.value.page)
  } catch (error) {
    editError.value = error.message
  } finally {
    savingEdit.value = false
  }
}

function openFilter() {
  showFilterPopup.value = true
}

function closeFilter() {
  showFilterPopup.value = false
}

function clearFilter() {
  filterStatus.value.Resolved = false
  filterStatus.value.Unresolved = false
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

watch([search, filterStatus, dateRange], () => {
  clearTimeout(filterTimer)
  filterTimer = setTimeout(() => loadReports(1), 250)
}, { deep: true })

onMounted(() => {
  calendarInstance = flatpickr(calendarInput.value, {
    mode: 'range',
    dateFormat: 'Y-m-d',
    monthSelectorType: 'dropdown',
    clickOpens: false,
    positionElement: dateFilterContainer.value,
    position: 'auto',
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
  loadReports(1)
})
</script>

<style scoped>
.page { padding: 24px; background: #f5f6f8; min-height: 100vh; }
.card { background: #fff; border-radius: 10px; padding: 20px; color: #000; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; font-size: 25px; color: #000; }
.page-header h2 { font-size: inherit; font-weight: 700; margin: 0; }
.header-actions { display: flex; gap: 12px; }
.controls { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 12px; margin-bottom: 12px; }
.controls-right { display: flex; align-items: center; gap: 8px; }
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
.controls input { background: #ffffff; color: #000000; height: 38px; padding: 8px 12px 8px 34px; border-radius: 6px; border: 1px solid #000; width: 100%; font-size: 15px; }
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
table { width: 100%; border-collapse: collapse; table-layout: fixed; font-size: 14px; }
th, td { padding: 12px 20px; border-bottom: 1px solid #ccc; text-align: center; color: #000; }
th { font-weight: 600; color: #444; }
th:first-child,
td:first-child { width: 48px; padding-left: 8px; padding-right: 8px; }
th:nth-child(2),
td:nth-child(2) { width: 22%; }
th:nth-child(3),
td:nth-child(3) { width: 18%; }
th:nth-child(4),
td:nth-child(4) { width: 42%; }
th:nth-child(5),
td:nth-child(5) { width: 18%; }
.remarks { text-align: left; white-space: normal; word-break: break-word; }
.status { padding: 6px 14px; border-radius: 999px; font-size: 12px; font-weight: 500; }
.status.resolved { background: #5fbf8f; color: #fff; }
.status.unresolved { background: #c0392b; color: #fff; }
tr.selected td { background: #e6e6e6; }
.btn { padding: 8px 14px; border: 1px solid #000; border-radius: 6px; background: #fff; cursor: pointer; color: #000; font-size: 15px; }
.btn.primary { background: #888b8e; color: #fff; }
.btn.filter { background: #ffffff; display: inline-flex; align-items: center; justify-content: center; gap: 8px; min-width: auto; }
.filter-icon { flex-shrink: 0; display: block; width: 12px; height: 12px; transform: translateY(1px); }
.btn:disabled { opacity: 0.5; cursor: not-allowed; }
.modal-backdrop { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.3); backdrop-filter: blur(4px); z-index: 999; color: #000; }
.filter-backdrop { position: fixed; inset: 0; background: rgba(0,0,0,0.2); z-index: 9999; color: #000; }
.modal { background: #fff; padding: 30px; width: 345px; border-radius: 8px; position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%); color: #000; border: 2px solid #000; }
.modal-close { position: absolute; top: 10px; right: 12px; background: none; border: none; font-size: 22px; cursor: pointer; color: #000 !important; }
.filter-popup { position: absolute; top: 240px; right: 80px; background: #fff; border: 1px solid #000; padding: 18px; width: 280px; border-radius: 8px; }
.filter-group { display: grid; grid-template-columns: 1fr 1fr; gap: 8px 12px; font-size: 13px; }
.filter-group label { display: flex; gap: 6px; align-items: center; color: #000000; }
.filter-actions { display: flex; justify-content: flex-end; gap: 10px; margin-top: 18px; }
.filter-actions .btn { padding: 6px 14px; font-size: 13px; }
.filter-popup h4 { margin: 0 0 10px; font-size: 14px; font-weight: 700; }
.edit-modal { width: 360px; }
.edit-modal h3 { text-align: center; margin-bottom: 18px; }
.edit-modal .form-group { margin-bottom: 14px; }
.edit-modal input, .edit-modal textarea { width: 100%; padding: 8px; background: #f0f0f0; border: 1px solid #000; border-radius: 4px; font-size: 14px; }
.edit-modal textarea { resize: vertical; }
.readonly-box { padding: 8px; background: #f0f0f0; border: 1px solid #000; border-radius: 4px; font-size: 14px; }
.status-options { display: flex; justify-content: center; gap: 30px; border: 1px solid #000; padding: 10px; border-radius: 4px; }
.status-options label { display: flex; align-items: center; gap: 6px; font-size: 13px; }
.update-btn { width: 160px; padding: 10px 0; }
.remarks-textbox { color: #000000; background: #f0f0f0; border: 1px solid #000; border-radius: 4px; padding: 8px; font-size: 14px; width: 100%; }
.form-actions { display: flex; justify-content: center; margin-top: 22px; }
.table-footer { display: grid; grid-template-columns: 1fr auto 1fr; align-items: center; min-height: 40px; padding: 0 45px; margin-top: 10px; }
.total-rows { grid-column: 1; justify-self: start; font-size: 12px; font-style: italic; color: #777; }
.pagination { grid-column: 2; justify-self: center; width: max-content; display: flex; align-items: center; gap: 16px; }
.pagination-buttons { display: flex; gap: 5px; justify-content: center; }
.page-btn { width: 32px; height: 32px; padding: 0; border: 1px solid #222; background: #fff; cursor: pointer; border-radius: 5px; color: #000; font-size: 13px; line-height: 1; }
.page-btn.active { background: #777b80; color: #fff; border-color: #777b80; }
.page-btn:disabled { opacity: 0.4; cursor: not-allowed; }
.page-info { display: block; font-size: 12px; color: #555; white-space: nowrap; position: static; }
</style>
