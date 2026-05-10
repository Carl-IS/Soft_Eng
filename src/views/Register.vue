<template>
  <div class="register-page">
    <form class="register-card" @submit.prevent="handleRegister">
      <img src="../assets/logo1.png" alt="Logo" class="logo" />

      <h2>Creating Account</h2>
      <p class="subtitle">View your growth and connect!</p>

      <div class="form-group">
        <label>First Name</label>
        <input
          type="text"
          placeholder="Enter First Name"
          v-model="firstName"
          autocomplete="given-name"
        />
      </div>

      <div class="form-group">
        <label>Last Name</label>
        <input
          type="text"
          placeholder="Enter Last Name"
          v-model="lastName"
          autocomplete="family-name"
        />
      </div>

      <div class="form-group">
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

      <div class="form-group">
        <label>Password</label>
        <div class="password-wrapper">
          <input
            :type="showPassword ? 'text' : 'password'"
            placeholder="Enter your Password"
            v-model="password"
            autocomplete="new-password"
          />
          <button type="button" class="toggle" @click="showPassword = !showPassword">
            {{ showPassword ? 'Hide' : 'Show' }}
          </button>
        </div>
      </div>

      <div class="form-group">
        <label>Confirm Password</label>
        <div class="password-wrapper">
          <input
            :type="showConfirm ? 'text' : 'password'"
            placeholder="Confirm your Password"
            v-model="confirmPassword"
            autocomplete="new-password"
          />
          <button type="button" class="toggle" @click="showConfirm = !showConfirm">
            {{ showConfirm ? 'Hide' : 'Show' }}
          </button>
        </div>
      </div>

      <p v-if="errorMessage" class="form-message error">{{ errorMessage }}</p>

      <router-link to="/login" class="login-link">
        Already have an account?
      </router-link>

      <button class="register-btn" type="submit" :disabled="isSubmitting">
        {{ isSubmitting ? 'Creating Account...' : 'Register' }}
      </button>
    </form>

    <div v-if="showSuccessPopup" class="success-backdrop">
      <div class="success-popup">
        <img src="../assets/logo1.png" alt="PinPoint" class="success-logo" />
        <h3>Thanks For Signing Up!</h3>
        <p class="success-subtitle">Your account is ready. Keep this user ID for future logins.</p>

        <div class="generated-row">
          <span>Your Generated User ID</span>
          <button type="button" class="generated-id" @click="copyGeneratedId" aria-label="Copy generated user ID">
            {{ generatedUserId }}
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <rect x="9" y="9" width="13" height="13" rx="2"></rect>
              <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
            </svg>
          </button>
        </div>

        <p v-if="copyMessage" class="copy-message">{{ copyMessage }}</p>

        <button type="button" class="continue-btn" @click="continueToDashboard">
          Continue
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import { apiRequest } from '../lib/api';
import { setAuthSession } from '../lib/auth';

const router = useRouter();

const firstName = ref('');
const lastName = ref('');
const securityCode = ref('');
const password = ref('');
const confirmPassword = ref('');

const showSecurity = ref(false);
const showPassword = ref(false);
const showConfirm = ref(false);
const isSubmitting = ref(false);
const errorMessage = ref('');
const showSuccessPopup = ref(false);
const generatedUserId = ref('');
const copyMessage = ref('');

async function handleRegister() {
  errorMessage.value = '';
  isSubmitting.value = true;

  try {
    const session = await apiRequest('/auth/register', {
      method: 'POST',
      body: {
        firstName: firstName.value,
        lastName: lastName.value,
        securityCode: securityCode.value,
        password: password.value,
        confirmPassword: confirmPassword.value,
      },
    });

    setAuthSession(session);
    generatedUserId.value = session.user.userId;
    showSuccessPopup.value = true;
  } catch (error) {
    errorMessage.value = error.message;
  } finally {
    isSubmitting.value = false;
  }
}

async function copyGeneratedId() {
  copyMessage.value = '';

  try {
    await navigator.clipboard.writeText(generatedUserId.value);
    copyMessage.value = 'Copied';
  } catch {
    copyMessage.value = 'Copy unavailable';
  }
}

async function continueToDashboard() {
  await router.push('/dashboard');
}
</script>

<style scoped>
.register-page {
  min-height: 100vh;
  background: url("../assets/bg2.jpg") no-repeat center center / cover;
  display: flex;
  justify-content: center;
  align-items: center;
}

.register-card {
  background: #e5e5e5;
  width: 480px;
  padding: 30px 25px;
  border-radius: 8px;
  text-align: center;
}

.logo {
  width: 70px;
  margin-bottom: 2px;
}

h2 {
  margin: 10px 0 5px;
  font-size: 29px;
  color: #000000;
}

.subtitle {
  font-size: 14px;
  color: #555;
  margin-bottom: 20px;
}

input {
  width: 100%;
  padding: 12px;
  margin-bottom: 15px;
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
  top: 34%;
  transform: translateY(-50%);
  cursor: pointer;
  opacity: 0.7;
  color: #000000;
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

.register-btn {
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

.register-btn:disabled {
  opacity: 0.7;
  cursor: wait;
}

.register-btn:hover:enabled {
  background: #b52d00;
}

.form-group {
  margin-bottom: 3px;
  text-align: left;
}

label {
  display: block;
  font-size: 13px;
  font-weight: 600;
  color: #000;
  margin-bottom: 6px;
}

.form-message {
  margin-bottom: 12px;
  font-size: 13px;
  text-align: left;
}

.form-message.error {
  color: #a32900;
}

.login-link {
  font-size: 13px;
  color: #0334a5;
  text-decoration: underline;
  display: block;
  margin-bottom: 16px;
  text-align: center;
}

.success-backdrop {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.35);
}

.success-popup {
  width: min(500px, calc(100vw - 32px));
  padding: 34px 38px 30px;
  border: 1px solid #c9c9c9;
  border-radius: 8px;
  background: #e5e5e5;
  color: #000;
  text-align: center;
  box-shadow: 0 18px 42px rgba(0, 0, 0, 0.24);
}

.success-logo {
  width: 72px;
  height: 72px;
  object-fit: contain;
  margin-bottom: 8px;
}

.success-popup h3 {
  margin: 0 0 8px;
  font-size: 28px;
  font-weight: 700;
  letter-spacing: 0;
}

.success-subtitle {
  margin: 0 auto 24px;
  max-width: 360px;
  color: #555;
  font-size: 14px;
  line-height: 1.4;
}

.generated-row {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  flex-wrap: wrap;
  font-size: 15px;
  font-weight: 600;
}

.generated-id {
  min-width: 150px;
  padding: 10px 14px;
  border: 1px solid #999;
  border-radius: 6px;
  background: #f4f7f8;
  color: #111;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-weight: 700;
  letter-spacing: 1px;
}

.copy-message {
  margin: 10px 0 0;
  font-size: 12px;
  color: #555;
}

.continue-btn {
  margin-top: 24px;
  min-width: 140px;
  padding: 12px 22px;
  border: none;
  border-radius: 10px;
  background: #cc3300;
  color: #fff;
  font-weight: 700;
  cursor: pointer;
}

.continue-btn:hover {
  background: #b52d00;
}
</style>
