<template>
  <div class="dashboard-layout" :class="{ 'sidebar-collapsed': isSidebarCollapsed }">
    <aside class="sidebar">
      <!-- Sidebar Profile Header -->
      <div class="sidebar-profile">
        <div class="profile-left">
          <div class="avatar-wrapper">
            <img src="../assets/logo1.png" alt="Avatar" class="avatar-img" />
          </div>
          <div class="profile-info" v-if="!isSidebarCollapsed">
            <p class="profile-role">{{ roleLabel }}</p>
            <h3 class="profile-name">{{ currentUser?.fullName || 'Developer Mode' }}</h3>
          </div>
        </div>
        
        <button class="sidebar-toggle-inline" @click="toggleSidebar">
          <!-- Expand Icon (when collapsed) -->
          <svg v-if="isSidebarCollapsed" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="9 18 15 12 9 6"></polyline>
            <line x1="21" y1="5" x2="21" y2="19"></line>
          </svg>
          <!-- Collapse Icon (when expanded) -->
          <svg v-else width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="15 18 9 12 15 6"></polyline>
            <line x1="3" y1="5" x2="3" y2="19"></line>
          </svg>
        </button>
      </div>

      <nav class="nav">
        <div class="nav-category" v-if="!isSidebarCollapsed">MAIN</div>
        
        <router-link to="/dashboard" class="nav-item" exact-active-class="active" exact>
          <div class="nav-icon">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="7" height="7"></rect><rect x="14" y="3" width="7" height="7"></rect><rect x="14" y="14" width="7" height="7"></rect><rect x="3" y="14" width="7" height="7"></rect></svg>
          </div>
          <span class="nav-label" v-if="!isSidebarCollapsed">Dashboard</span>
        </router-link>

        <router-link to="/dashboard/order-records" class="nav-item" active-class="active">
          <div class="nav-icon">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2"></path><rect x="8" y="2" width="8" height="4" rx="1" ry="1"></rect></svg>
          </div>
          <span class="nav-label" v-if="!isSidebarCollapsed">Parcel Records</span>
        </router-link>

        <router-link to="/dashboard/history-records" class="nav-item" active-class="active">
          <div class="nav-icon">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline></svg>
          </div>
          <span class="nav-label" v-if="!isSidebarCollapsed">History Records</span>
        </router-link>

        <div class="nav-category" v-if="!isSidebarCollapsed">SUPPORT</div>

        <router-link to="/dashboard/reports-issues" class="nav-item" active-class="active">
          <div class="nav-icon">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"></path><line x1="12" y1="9" x2="12" y2="13"></line><line x1="12" y1="17" x2="12.01" y2="17"></line></svg>
          </div>
          <span class="nav-label" v-if="!isSidebarCollapsed">Reports / Issues</span>
        </router-link>

        <router-link v-if="isAdmin" to="/dashboard/user-management" class="nav-item" active-class="active">
          <div class="nav-icon">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M23 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>
          </div>
          <span class="nav-label" v-if="!isSidebarCollapsed">User Management</span>
        </router-link>
      </nav>
    </aside>

    <main class="main">
      <TopNavbar />
      <div class="page-content">
        <router-view />
      </div>
    </main>
  </div>
</template>

<script setup>
import { computed, onMounted, onUnmounted, ref } from "vue";
import TopNavbar from "../components/TopNavbar.vue";
import { getCurrentUser } from "../lib/auth";

const isSidebarCollapsed = ref(false);
const currentUser = ref(getCurrentUser());
const roleLabel = computed(() => currentUser.value?.role?.toUpperCase() ?? 'ACCOUNT');
const isAdmin = computed(() => currentUser.value?.role === 'admin');

function syncCurrentUser() {
  currentUser.value = getCurrentUser();
}

function toggleSidebar() {
  isSidebarCollapsed.value = !isSidebarCollapsed.value;
}

onMounted(() => {
  window.addEventListener('auth-session-changed', syncCurrentUser);
});

onUnmounted(() => {
  window.removeEventListener('auth-session-changed', syncCurrentUser);
});
</script>

<style scoped>
.dashboard-layout {
  display: flex;
  height: 100vh;
  background: #f4f6f8;
  font-family: Inter, sans-serif;
}

.sidebar {
  width: 260px;
  background: #1f1f1f;
  color: #fff;
  display: flex;
  flex-direction: column;
  transition: width 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  flex-shrink: 0;
  border-right: none;
  overflow: visible !important; /* Ensure the floating button is not clipped */
}

.dashboard-layout.sidebar-collapsed .sidebar {
  width: 88px;
}

/* Sidebar Toggle Inline */
.sidebar-toggle-inline {
  background: none;
  border: none;
  cursor: pointer;
  color: #666;
  padding: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: color 0.2s;
  flex-shrink: 0;
}

.sidebar-toggle-inline:hover {
  color: #ff6b00;
}

/* Sidebar Profile */
.sidebar-profile {
  padding: 30px 16px 30px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
  transition: all 0.3s;
}

.dashboard-layout.sidebar-collapsed .sidebar-profile {
  padding: 30px 0;
  flex-direction: column;
  gap: 12px;
  justify-content: center;
}

.profile-left {
  display: flex;
  align-items: center;
  gap: 12px;
  overflow: hidden;
}

.dashboard-layout.sidebar-collapsed .sidebar-toggle-inline {
  margin-top: 4px;
}

.avatar-wrapper {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  overflow: hidden;
  background: #2a2a2a;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid #333;
}

.avatar-img {
  width: 85%;
  height: 85%;
  object-fit: contain;
}

.profile-info {
  overflow: hidden;
}

.profile-role {
  font-size: 10px;
  font-weight: 700;
  color: #666;
  letter-spacing: 0.5px;
  margin: 0 0 2px;
}

.profile-name {
  font-size: 14px;
  font-weight: 600;
  margin: 0;
  white-space: nowrap;
  color: #fff;
}

.nav {
  padding: 0 16px;
}

.dashboard-layout.sidebar-collapsed .nav {
  padding: 0 12px;
}

.nav-category {
  font-size: 11px;
  font-weight: 700;
  color: #555;
  margin: 20px 8px 10px;
  letter-spacing: 1px;
}

.nav-item {
  padding: 12px 14px;
  cursor: pointer;
  color: #bbb;
  display: flex;
  align-items: center;
  text-decoration: none;
  transition: all 0.2s ease;
  border-radius: 10px;
  margin-bottom: 4px;
}

.nav-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 24px;
  margin-right: 12px;
  transition: margin 0.3s;
}

.dashboard-layout.sidebar-collapsed .nav-icon {
  margin-right: 0;
}

.dashboard-layout.sidebar-collapsed .nav-item {
  justify-content: center;
  padding: 12px 0;
}

.nav-label {
  font-size: 14px;
  font-weight: 500;
}

.nav-item:hover {
  background: rgba(255, 107, 0, 0.05);
  color: #ff6b00;
}

.nav-item.active {
  color: #ff6b00;
}

.nav-item.active .nav-icon svg {
  stroke: #ff6b00;
}

.main {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
}

.page-content {
  padding: 24px 32px;
  flex: 1;
}
</style>
