<template>
  <header class="top-navbar">
    <div class="spacer"></div>

    <div class="admin-wrapper">
      <div class="navbar-actions">
        <div class="separator"></div>
        <button class="notif-btn">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"></path>
            <path d="M13.73 21a2 2 0 0 1-3.46 0"></path>
          </svg>
        </button>
      </div>

      <div class="profile-container">
        <button class="admin-btn" @click="toggleMenu">
          <div class="avatar-circle">
            <img src="../assets/logo1.png" alt="Avatar" v-if="false" />
            <span v-else>{{ currentUser?.fullName?.charAt(0) || 'A' }}</span>
          </div>
          <span class="admin-name">{{ userLabel }}</span>
          <svg class="chevron" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"></polyline></svg>
        </button>

        <div v-if="showMenu" class="admin-menu">
          <p class="menu-name">{{ fullName }}</p>
          <p class="menu-role">{{ roleLabel }}</p>
          <button class="menu-item change-password" @click="handleChangePassword">Change Password</button>
          <button class="menu-item sign-out" @click="handleLogout">Log out</button>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue';
import { useRouter } from 'vue-router';
import { clearAuthSession, getCurrentUser } from '../lib/auth';

const router = useRouter();
const showMenu = ref(false);
const currentUser = ref(getCurrentUser());

const userLabel = computed(() => currentUser.value?.userId ?? 'Account');
const fullName = computed(() => currentUser.value?.fullName ?? 'Signed in user');
const roleLabel = computed(() => currentUser.value?.role ?? 'staff');

function syncUser() {
  currentUser.value = getCurrentUser();
}

function toggleMenu() {
  showMenu.value = !showMenu.value;
}

async function handleChangePassword() {
  showMenu.value = false;
  await router.push('/change-password');
}

async function handleLogout() {
  clearAuthSession();
  showMenu.value = false;
  await router.push('/login');
}

onMounted(() => {
  window.addEventListener('auth-session-changed', syncUser);
});

onUnmounted(() => {
  window.removeEventListener('auth-session-changed', syncUser);
});
</script>

<style scoped>
.top-navbar {
  height: 56px;
  background: #ffffff;
  display: flex;
  align-items: center;
  padding: 0 32px;
  box-shadow: none;
  position: relative;
  top: 0;
  z-index: 1200;
  isolation: isolate;
}

.spacer {
  flex: 1;
}

.admin-wrapper {
  display: flex;
  align-items: center;
  gap: 16px;
  z-index: 1;
}

.navbar-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.separator {
  width: 1px;
  height: 24px;
  background: #e5e5e5;
  margin: 0 4px;
}

.notif-btn {
  background: none;
  border: none;
  cursor: pointer;
  color: #333;
  padding: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.profile-container {
  position: relative;
  padding: 7px;
}

.admin-btn {
  background: none;
  border: none;
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 4px 8px;
  border-radius: 20px;
  cursor: pointer;
  font-size: 14px;
  color: #000;
  transition: background 0.2s;
}

.admin-btn:hover {
  background: #f4f6f8;
}

.avatar-circle {
  width: 32px;
  height: 32px;
  background: #1f1f1f;
  color: #fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  font-size: 14px;
  overflow: hidden;
}

.admin-name {
  font-weight: 600;
}

.chevron {
  color: #666;
}

.admin-menu {
  position: absolute;
  top: 58px;
  right: 7px;
  width: 220px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  padding: 14px;
  border: 1px solid #e5e5e5;
  z-index: 20;
}

.menu-name {
  margin: 0;
  color: #000;
  font-weight: 600;
}

.menu-role {
  margin: 4px 0 12px;
  color: #666;
  font-size: 13px;
  text-transform: capitalize;
}

.menu-item {
  width: 100%;
  border: 1px solid #000;
  background: #fff;
  color: #000;
  padding: 7px 12px;
  border-radius: 999px;
  cursor: pointer;
  position: relative;
  z-index: 1;
  margin-top: 10px;
  font-size: 13px;
  font-weight: 500;
}

.menu-item.change-password {
  color: #0057b8;
}

.menu-item.sign-out {
  color: #d00000;
}
</style>

