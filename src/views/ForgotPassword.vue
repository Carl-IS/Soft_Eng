<template>
  <div class="forgot-page">
    <form class="forgot-card" @submit.prevent="handleResetPassword">
      <button type="button" class="cancel-btn" aria-label="Cancel password reset" @click="cancelReset">
        x
      </button>

      <img src="../assets/logo1.png" alt="Logo" class="logo" />

      <h2>{{ isChangePassword ? 'Change Password' : 'Reset Password' }}</h2>
      <p class="subtitle">{{ isChangePassword ? 'Enter your current and new password' : 'Enter your details to reset your password' }}</p>

      <div v-if="!isChangePassword" class="form-group">
        <label>User ID</label>
        <input
          type="text"
          placeholder="Enter your user ID"
          v-model="userId"
          autocomplete="username"
        />
      </div>

      <div v-if="!isChangePassword" class="form-group">
        <label>Security Code</label>
        <div class="password-wrapper">
          <input
            :type="showSecurity ? 'text' : 'password'"
            placeholder="Enter Security Code"
            v-model="securityCode"
          />
          <button type="button" class="toggle" @click="showSecurity = !showSecurity">
            {{ showSecurity ? 'Hide' : 'Show' }}
          </button>
        </div>
      </div>

      <div v-if="isChangePassword" class="form-group">
        <label>Current Password</label>
        <div class="password-wrapper">
          <input
            :type="showCurrent ? 'text' : 'password'"
            placeholder="Enter your current password"
            v-model="currentPassword"
            autocomplete="current-password"
          />
          <button type="button" class="toggle" @click="showCurrent = !showCurrent">
            {{ showCurrent ? 'Hide' : 'Show' }}
          </button>
        </div>
      </div>

      <div class="form-group">
        <label>New Password</label>
        <div class="password-wrapper">
          <input
            :type="showPassword ? 'text' : 'password'"
            placeholder="Enter your new password"
            v-model="newPassword"
            autocomplete="new-password"
          />
          <button type="button" class="toggle" @click="showPassword = !showPassword">
            {{ showPassword ? 'Hide' : 'Show' }}
          </button>
        </div>
      </div>

      <div class="form-group">
        <label>Confirm New Password</label>
        <div class="password-wrapper">
          <input
            :type="showConfirm ? 'text' : 'password'"
            placeholder="Re-enter your new password"
            v-model="confirmPassword"
            autocomplete="new-password"
          />
          <button type="button" class="toggle" @click="showConfirm = !showConfirm">
            {{ showConfirm ? 'Hide' : 'Show' }}
          </button>
        </div>
      </div>

      <p v-if="errorMessage" class="form-message error">{{ errorMessage }}</p>

      <button class="reset-btn" type="submit" :disabled="isSubmitting">
        {{ isSubmitting ? 'Updating Password...' : isChangePassword ? 'Change Password' : 'Reset Password' }}
      </button>
    </form>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import { apiRequest } from '../lib/api';
import { isAuthenticated } from '../lib/auth';

const router = useRouter();
const route = useRoute();

const userId = ref('');
const securityCode = ref('');
const currentPassword = ref('');
const newPassword = ref('');
const confirmPassword = ref('');

const showCurrent = ref(false);
const showSecurity = ref(false);
const showPassword = ref(false);
const showConfirm = ref(false);
const isSubmitting = ref(false);
const errorMessage = ref('');
const isChangePassword = computed(() => route.path === '/change-password');

function cancelReset() {
  router.push(isAuthenticated() ? '/dashboard' : '/login');
}

async function handleResetPassword() {
  errorMessage.value = '';
  isSubmitting.value = true;

  try {
    if (isChangePassword.value) {
      await apiRequest('/auth/change-password', {
        method: 'POST',
        body: {
          currentPassword: currentPassword.value,
          newPassword: newPassword.value,
          confirmPassword: confirmPassword.value,
        },
      });
    } else {
      await apiRequest('/auth/reset-password', {
        method: 'POST',
        body: {
          userId: userId.value,
          securityCode: securityCode.value,
          newPassword: newPassword.value,
          confirmPassword: confirmPassword.value,
        },
        token: null,
      });
    }

    window.alert('Password updated successfully.');
    await router.push(isAuthenticated() ? '/dashboard' : '/login');
  } catch (error) {
    errorMessage.value = error.message;
  } finally {
    isSubmitting.value = false;
  }
}
</script>

<style scoped>
.forgot-page {
  min-height: 100vh;
  background: url("../assets/bg2.jpg") no-repeat center center / cover;
  display: flex;
  justify-content: center;
  align-items: center;
}

.forgot-card {
  position: relative;
  background: #e5e5e5;
  width: 380px;
  padding: 30px 25px;
  border-radius: 8px;
  text-align: center;
}

.cancel-btn {
  position: absolute;
  top: 12px;
  right: 14px;
  border: none;
  background: transparent;
  color: #000;
  cursor: pointer;
  font-size: 15px;
  line-height: 1;
  padding: 4px;
}

.cancel-btn:hover {
  opacity: 0.65;
}

.logo {
  width: 70px;
  margin-bottom: 10px;
}

h2 {
  margin: 10px 0 5px;
  font-size: 29px;
  color: #000;
}

.subtitle {
  font-size: 14px;
  color: #555;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 16px;
  text-align: left;
}

label {
  display: block;
  font-size: 13px;
  font-weight: 600;
  color: #000;
  margin-bottom: 6px;
}

input {
  width: 100%;
  padding: 12px;
  border-radius: 6px;
  border: 1px solid #bbb;
  background-color: #f4f7f8;
  color: #333;
  outline: none;
}

input::placeholder {
  color: #6c757d;
}

.password-wrapper {
  position: relative;
}

.toggle {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  cursor: pointer;
  opacity: 0.7;
  color: #000;
  background: none;
  border: none;
  font-size: 12px;
}

.toggle:hover {
  opacity: 1;
}

input:-webkit-autofill,
input:-webkit-autofill:hover,
input:-webkit-autofill:focus {
  -webkit-box-shadow: 0 0 0 1000px #f4f7f8 inset !important;
  -webkit-text-fill-color: #333 !important;
}

.form-message {
  margin-bottom: 12px;
  font-size: 13px;
  text-align: left;
}

.form-message.error {
  color: #a32900;
}

.reset-btn {
  width: 100%;
  padding: 14px;
  background: #cc3300;
  color: #fff;
  border: none;
  border-radius: 10px;
  font-weight: bold;
  cursor: pointer;
  margin-top: 10px;
}

.reset-btn:disabled {
  opacity: 0.7;
  cursor: wait;
}

.reset-btn:hover:enabled {
  background: #b52d00;
}
</style>
