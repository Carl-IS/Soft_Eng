<template>
  <div class="dashboard-home">
    <div class="page-header">
      <h2>Monthly Report</h2>
      <div class="topbar-controls">
        <div class="month-selector">
          <span class="month-text">{{ summary.monthLabel }}</span>
          <div class="nav-arrows">
            <button class="nav-btn" @click="goToPreviousMonth">
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="15 18 9 12 15 6"></polyline></svg>
            </button>
            <button class="nav-btn" @click="goToNextMonth">
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="9 18 15 12 9 6"></polyline></svg>
            </button>
          </div>
        </div>
        <div class="calendar-wrapper">
          <button class="calendar-btn" @click="openMonthPicker">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect><line x1="16" y1="2" x2="16" y2="6"></line><line x1="8" y1="2" x2="8" y2="6"></line><line x1="3" y1="10" x2="21" y2="10"></line></svg>
          </button>
          <input ref="monthInput" type="text" class="hidden-month-input" />
        </div>
      </div>
    </div>

    <p v-if="errorMessage" class="page-message error">{{ errorMessage }}</p>

    <div class="stats-grid">
      <div v-for="item in stats" :key="item.label" class="stat-card">
        <div class="stat-header">
          <span class="stat-label">{{ item.label }}</span>
          <div :class="['status-box', item.label.toLowerCase().replace(/\s+/g, '-')]">
            <svg v-if="item.label === 'Returned'" width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><polyline points="1 4 1 10 7 10"></polyline><path d="M3.51 15a9 9 0 1 0 2.13-9.36L1 10"></path></svg>
            <svg v-else-if="item.label === 'Pending'" width="10" height="10" viewBox="0 0 24 24" fill="currentColor"><circle cx="12" cy="12" r="10"></circle></svg>
            <svg v-else-if="item.label === 'Cancelled'" width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
            <svg v-else-if="item.label === 'Double Waybill'" width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path></svg>
            <svg v-else-if="item.label === 'Outbound'" width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><rect x="1" y="3" width="15" height="13"></rect><polygon points="16 8 20 8 23 11 23 16 16 16 16 8"></polygon><circle cx="5.5" cy="18.5" r="2.5"></circle><circle cx="18.5" cy="18.5" r="2.5"></circle></svg>
          </div>
        </div>
        <h2 class="stat-value">{{ item.value }}</h2>
      </div>
    </div>

    <section class="card reports-card full-width">
      <h3>Unresolved Reports</h3>
      <div class="list-container">
        <div v-for="report in summary.unresolvedReports" :key="report.id" class="report-row">
          <div class="report-left">
            <div class="report-icon-x">✕</div>
            <span class="report-text">Order ID {{ report.trackingNumber }} Still Unresolved</span>
          </div>
          <span class="report-date">{{ formatDate(report.reportedAt) }}</span>
        </div>
        <div v-if="!summary.unresolvedReports.length" class="empty-state">No unresolved reports.</div>
      </div>
      <div class="card-footer centered">
        <button class="footer-link" @click="router.push('/dashboard/reports-issues')">Go to Report/Issue Tab</button>
      </div>
    </section>

    <div class="bottom-grid">
      <section class="card history-card">
        <h3>History Records</h3>
        <div class="list-container">
          <div v-for="entry in summary.recentHistory" :key="entry.id" class="history-row">
            <div class="history-icon" :class="historyType(entry.action)">
              <svg v-if="historyType(entry.action) === 'success'" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><polyline points="20 6 9 17 4 12"></polyline></svg>
              <svg v-else-if="historyType(entry.action) === 'warning'" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><circle cx="12" cy="12" r="10"></circle><line x1="12" y1="8" x2="12" y2="12"></line><line x1="12" y1="16" x2="12.01" y2="16"></line></svg>
              <svg v-else width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><rect x="1" y="3" width="15" height="13"></rect><polygon points="16 8 20 8 23 11 23 16 16 16 16 8"></polygon><circle cx="5.5" cy="18.5" r="2.5"></circle><circle cx="18.5" cy="18.5" r="2.5"></circle></svg>
            </div>
            <div class="history-text">
              <span class="tracking">Tracking Number: {{ entry.trackingNumber }}</span> {{ entry.action }}
            </div>
          </div>
        </div>
        <div class="card-footer centered">
          <button class="footer-link" @click="router.push('/dashboard/history-records')">View Full History Records Tab</button>
        </div>
      </section>

      <section class="card chart-card">
        <div class="chart-header">
          <h3>Parcel Status Chart</h3>
          <div class="total-label">{{ totalParcels }} Parcels</div>
        </div>
        
        <div class="chart-content">
          <div class="donut-wrapper">
            <svg viewBox="0 0 36 36" class="donut">
              <path class="donut-ring" d="M18 2.0845 a 15.9155 15.9155 0 0 1 0 31.831 a 15.9155 15.9155 0 0 1 0 -31.831" fill="transparent" stroke="#f0f0f0" stroke-width="4"></path>
              <path v-for="(segment, i) in chartSegments" :key="i"
                class="donut-segment"
                :d="segment.d"
                fill="transparent"
                :stroke="segment.color"
                stroke-width="4"
                :stroke-dasharray="`${segment.percent} ${100 - segment.percent}`"
                :stroke-dashoffset="segment.offset"
              ></path>
            </svg>
          </div>
          <div class="chart-legend">
            <div v-for="item in summary.chart" :key="item.label" class="legend-item">
              <span class="dot" :style="{ backgroundColor: getStatusColor(item.label) }"></span>
              <span class="label">{{ item.label }}</span>
              <span class="percent">{{ getPercent(item.value) }}%</span>
            </div>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'
import { apiRequest } from '../lib/api'
import flatpickr from 'flatpickr'
import 'flatpickr/dist/flatpickr.css'

const router = useRouter()
const loading = ref(false)
const errorMessage = ref('')
const monthInput = ref(null)
const selectedDate = ref(toDateValue(new Date()))
const currentMonth = ref(selectedDate.value.slice(0, 7))
const currentMonthLimit = toMonthValue(new Date())
const summary = ref({
  month: currentMonth.value,
  monthLabel: '-',
  totals: { Returned: 0, Pending: 0, Cancelled: 0, 'Double Waybill': 0, Outbound: 0 },
  chart: [],
  unresolvedReports: [],
  recentHistory: [],
})

const stats = computed(() => [
  { label: 'Returned', value: summary.value.totals.Returned ?? 0 },
  { label: 'Pending', value: summary.value.totals.Pending ?? 0 },
  { label: 'Cancelled', value: summary.value.totals.Cancelled ?? 0 },
  { label: 'Double Waybill', value: summary.value.totals['Double Waybill'] ?? 0 },
  { label: 'Outbound', value: summary.value.totals.Outbound ?? 0 },
])

const totalParcels = computed(() => summary.value.chart.reduce((sum, item) => sum + item.value, 0))

function getStatusColor(label) {
  const colors = {
    'Returned': '#6e7ff3',
    'Pending': '#ffb038',
    'Cancelled': '#ff5e5e',
    'Double Waybill': '#34d399',
    'Outbound': '#a855f7'
  }
  return colors[label] || '#94a3b8'
}

const chartSegments = computed(() => {
  let currentOffset = 25
  return summary.value.chart.map(item => {
    const percent = (item.value / (totalParcels.value || 1)) * 100
    const segment = {
      percent,
      offset: currentOffset,
      color: getStatusColor(item.label),
      d: "M18 2.0845 a 15.9155 15.9155 0 0 1 0 31.831 a 15.9155 15.9155 0 0 1 0 -31.831"
    }
    currentOffset -= percent
    return segment
  })
})

function getPercent(value) {
  if (!totalParcels.value) return 0
  return ((value / totalParcels.value) * 100).toFixed(1)
}

function formatDate(value) {
  if (!value) return '-'
  return new Date(value).toLocaleDateString(undefined, { month: 'long', day: 'numeric', year: 'numeric' })
}

function historyType(action) {
  if (/created|outbound|success/i.test(action)) return 'success'
  if (/cancelled|warning|error/i.test(action)) return 'warning'
  return 'info'
}

function toMonthValue(date) {
  const year = date.getFullYear()
  const month = String(date.getMonth() + 1).padStart(2, '0')
  return `${year}-${month}`
}

function toDateValue(date) {
  const day = String(date.getDate()).padStart(2, '0')
  return `${toMonthValue(date)}-${day}`
}

function syncDashboardDate(date, options = {}) {
  selectedDate.value = toDateValue(date)
  currentMonth.value = selectedDate.value.slice(0, 7)

  if (options.updatePicker) {
    calendarInstance?.setDate(selectedDate.value, false, 'Y-m-d')
  }

  loadSummary()
}

function syncVisibleCalendarMonth(instance) {
  selectedDate.value = toDateValue(new Date(instance.currentYear, instance.currentMonth, 1))
  currentMonth.value = selectedDate.value.slice(0, 7)
  loadSummary()
}

async function loadSummary() {
  loading.value = true
  errorMessage.value = ''
  try {
    const data = await apiRequest('/dashboard/summary', { params: { month: currentMonth.value } })
    if (data) summary.value = data
  } catch (error) {
    errorMessage.value = error.message
  } finally {
    loading.value = false
  }
}

function shiftMonth(offset) {
  const [year, month] = selectedDate.value.split('-').map(Number)
  const target = new Date(year, month - 1 + offset, 1)
  if (toMonthValue(target) > currentMonthLimit) return
  syncDashboardDate(new Date(target.getFullYear(), target.getMonth(), 1), { updatePicker: true })
}

const goToPreviousMonth = () => shiftMonth(-1)
const goToNextMonth = () => shiftMonth(1)

let calendarInstance = null
function openMonthPicker() {
  calendarInstance?.open()
}

onMounted(() => {
  loadSummary()
  
  calendarInstance = flatpickr(monthInput.value, {
    dateFormat: 'Y-m-d',
    defaultDate: selectedDate.value,
    maxDate: new Date(),
    monthSelectorType: 'dropdown',
    position: 'auto right',
    onChange(selectedDates) {
      if (selectedDates.length) {
        syncDashboardDate(selectedDates[0])
      }
    },
    onMonthChange(_selectedDates, _dateStr, instance) {
      syncVisibleCalendarMonth(instance)
    },
    onYearChange(_selectedDates, _dateStr, instance) {
      syncVisibleCalendarMonth(instance)
    },
    onReady(_selectedDates, _dateStr, instance) {
      instance.calendarContainer.classList.add('dashboard-month-calendar')
      instance.jumpToDate(selectedDate.value)
      instance.setDate(selectedDate.value, false, 'Y-m-d')
    },
    onOpen(_selectedDates, _dateStr, instance) {
      instance.jumpToDate(selectedDate.value)
    },
  })
})
</script>

<style scoped>
.dashboard-home { padding: 24px; background: #f5f6f8; min-height: 100vh; font-family: 'Inter', sans-serif; color: #1e293b; }

/* Header */
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; color: #000; font-size: 25px; }
.page-header h2 { font-size: inherit; font-weight: 700; margin: 0; }
.topbar-controls { display: flex; align-items: center; gap: 12px; }
.month-selector { display: flex; align-items: center; gap: 12px; background: transparent; padding: 4px 8px; }
.month-text { font-size: 16px; font-weight: 500; color: #64748b; }
.nav-arrows { display: flex; align-items: center; gap: 4px; }
.nav-btn { background: none; border: none; padding: 4px; cursor: pointer; color: #94a3b8; display: flex; align-items: center; transition: color 0.2s; }
.nav-btn:hover { color: #1e293b; }

.calendar-wrapper { position: relative; }
.calendar-btn { background: #fff; border: 1px solid #e2e8f0; padding: 8px; border-radius: 6px; cursor: pointer; color: #64748b; display: flex; box-shadow: 0 1px 2px rgba(0,0,0,0.05); }
.hidden-month-input { position: absolute; opacity: 0; pointer-events: none; width: 0; height: 0; right: 0; bottom: 0; }
:global(.dashboard-month-calendar .flatpickr-day) {
  pointer-events: none;
  cursor: default;
}
:global(.dashboard-month-calendar .flatpickr-day.flatpickr-disabled) {
  visibility: visible;
  color: #c7c7c7;
  opacity: 1;
  pointer-events: none;
}

/* Stats Grid */
.stats-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 16px; margin-bottom: 24px; }
.stat-card { background: #fff; padding: 20px; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.03); border: 1px solid #f1f5f9; }
.stat-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 12px; }
.stat-label { font-size: 14px; font-weight: 600; color: #64748b; }
.stat-value { font-size: 32px; font-weight: 700; color: #0f172a; margin: 0; }

.status-box { width: 24px; height: 24px; border-radius: 6px; display: flex; align-items: center; justify-content: center; }
.status-box.returned { background: #eef2ff; color: #6366f1; }
.status-box.pending { background: #fffbeb; color: #f59e0b; }
.status-box.cancelled { background: #fef2f2; color: #ef4444; }
.status-box.double-waybill { background: #ecfdf5; color: #10b981; }
.status-box.outbound { background: #faf5ff; color: #a855f7; }

/* Content Cards */
.card { background: #fff; padding: 24px; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.03); border: 1px solid #f1f5f9; margin-bottom: 24px; }
.card h3 { font-size: 16px; font-weight: 600; margin-bottom: 20px; color: #334155; }
.full-width { width: 100%; }

/* Layout Grid */
.bottom-grid { display: grid; grid-template-columns: 1.8fr 1fr; gap: 24px; align-items: start; }

/* Reports Section */
.report-row { display: flex; justify-content: space-between; align-items: center; padding: 16px 0; border-bottom: 1px solid #f1f5f9; }
.report-left { display: flex; align-items: center; gap: 12px; }
.report-icon-x { color: #ef4444; font-size: 12px; width: 18px; height: 18px; display: flex; align-items: center; justify-content: center; border: 1px solid #fee2e2; border-radius: 4px; }
.report-text { font-size: 14px; font-weight: 500; color: #1e293b; }
.report-date { font-size: 13px; color: #94a3b8; }

/* History Section */
.history-row { display: flex; align-items: flex-start; gap: 12px; padding: 16px 0; border-bottom: 1px solid #f1f5f9; }
.history-icon { width: 24px; height: 24px; border-radius: 6px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
.history-icon.success { background: #ecfdf5; color: #10b981; }
.history-icon.warning { background: #fff1f2; color: #ef4444; }
.history-icon.info { background: #f8fafc; color: #64748b; border: 1px solid #e2e8f0; }
.history-text { font-size: 14px; line-height: 1.5; color: #475569; }
.history-text .tracking { font-weight: 600; color: #0f172a; }

/* Chart Section */
.chart-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; }
.chart-header h3 { margin-bottom: 0; }
.total-label { font-size: 12px; background: #f1f5f9; padding: 4px 10px; border-radius: 4px; color: #64748b; font-weight: 600; }

.chart-content { display: flex; align-items: center; gap: 32px; padding: 10px 0; }
.donut-wrapper { width: 150px; height: 150px; }
.donut { transform: rotate(-90deg); }
.chart-legend { flex: 1; display: flex; flex-direction: column; gap: 12px; }
.legend-item { display: flex; align-items: center; gap: 8px; font-size: 13px; }
.legend-item .dot { width: 8px; height: 8px; border-radius: 50%; }
.legend-item .label { flex: 1; color: #475569; font-weight: 500; }
.legend-item .percent { color: #94a3b8; font-size: 12px; min-width: 45px; text-align: right; }

/* Footer Links */
.card-footer { margin-top: 16px; }
.centered { text-align: center; }
.footer-link { background: none; border: none; color: #3b82f6; font-size: 13px; font-weight: 500; cursor: pointer; transition: color 0.2s; }
.footer-link:hover { text-decoration: underline; color: #2563eb; }

.empty-state { padding: 40px 0; text-align: center; color: #94a3b8; font-size: 14px; }
</style>
