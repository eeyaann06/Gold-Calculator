<template>
  <div class="app-container">
    <div class="wrapper">
      <!-- Header with Logout Button (only when logged in) -->
      <div v-if="isLoggedIn" class="header">
        <h1 class="app-title">💰 Gold Price Calculator</h1>
        <button @click="logout" class="logout-btn">
          <span class="logout-icon">🚪</span> Logout
        </button>
      </div>

      <!-- Gold Price Calculator (only visible when logged in) -->
      <div v-if="isLoggedIn">
        <GoldPriceCalculator :userData="currentUser" />
      </div>

      <!-- Authentication Section (only when not logged in) -->
      <div v-else>
        <div class="welcome-header">
          <h1 class="app-title">💰 Gold Price Calculator</h1>
          <p class="welcome-text">
            Please login or create an account to use the calculator
          </p>
        </div>

        <div class="auth-section">
          <div class="auth-toggle">
            <button
              @click="isCreateAccount = false"
              :class="{ active: !isCreateAccount }"
              class="toggle-btn"
            >
              Login
            </button>
            <button
              @click="isCreateAccount = true"
              :class="{ active: isCreateAccount }"
              class="toggle-btn"
            >
              Create Account
            </button>
          </div>

          <transition name="fade" mode="out-in">
            <CreateAccount
              v-if="isCreateAccount"
              @toggle-form="toggleForm"
              @account-created="handleAccountCreated"
            />
            <Login
              v-else
              @toggle-form="toggleForm"
              @login-success="handleLoginSuccess"
            />
          </transition>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import CreateAccount from "./components/Register/CreateAccount.vue";
import Login from "./components/Register/Login.vue";
import GoldPriceCalculator from "./components/Cal_Components/GoldPriceCalculator.vue";

export default {
  components: {
    CreateAccount,
    Login,
    GoldPriceCalculator,
  },
  data() {
    return {
      isCreateAccount: false,
      isLoggedIn: false,
      currentUser: null,
    };
  },
  methods: {
    toggleForm() {
      this.isCreateAccount = !this.isCreateAccount;
    },
    handleLoginSuccess(userData) {
      this.currentUser = {
        name: userData.name || userData.username,
        username: userData.username,
      };
      this.isLoggedIn = true;
      console.log("User logged in!", this.currentUser);
    },
    handleAccountCreated(userData) {
      this.currentUser = {
        name: userData.name,
        username: userData.username,
      };
      this.isCreateAccount = false;
    },
    logout() {
      if (confirm("Are you sure you want to logout?")) {
        this.isLoggedIn = false;
        this.currentUser = null;
        console.log("User logged out!");
      }
    },
  },
};
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.app-container {
  min-height: 100vh;
  padding: 1rem;
  display: flex;
  background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%);
  justify-content: center;
  align-items: center;
}

.wrapper {
  width: 100%;
  max-width: 550px;
  margin: 0 auto;
}

/* Header */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
  gap: 1rem;
  background: rgba(255, 255, 255, 0.1);
  padding: 1rem 1.5rem;
  border-radius: 12px;
  backdrop-filter: blur(10px);
}

.welcome-header {
  text-align: center;
  margin-bottom: 2rem;
}

.welcome-text {
  color: white;
  font-size: 1rem;
  margin: 0.5rem 0 0 0;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.2);
}

.app-title {
  color: white;
  font-size: 1.8rem;
  font-weight: 700;
  margin: 0;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
  flex: 1;
  min-width: 200px;
}

.logout-btn {
  padding: 0.6rem 1.2rem;
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: 2px solid white;
  border-radius: 8px;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  backdrop-filter: blur(10px);
}

.logout-btn:hover {
  background: rgba(255, 255, 255, 0.3);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.logout-icon {
  font-size: 1.1rem;
}

/* Auth Section */
.auth-section {
  margin-top: 2rem;
  background: transparent;
  border-radius: 12px;
  padding: 0;
}

.auth-toggle {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
  background: rgba(255, 255, 255, 0.1);
  padding: 0.3rem;
  border-radius: 10px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(212, 175, 55, 0.2);
}

.toggle-btn {
  flex: 1;
  padding: 0.7rem;
  background: transparent;
  border: none;
  border-radius: 8px;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  color: #b8b8b8;
}

.toggle-btn.active {
  background: linear-gradient(135deg, #d4af37 0%, #f4d03f 100%);
  color: #1a1a1a;
  box-shadow: 0 4px 15px rgba(212, 175, 55, 0.3);
  text-shadow: 0 1px 2px rgba(255, 255, 255, 0.3);
}

.toggle-btn:hover:not(.active) {
  color: #f4d03f;
  background: rgba(212, 175, 55, 0.1);
}

/* Transitions */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* Responsive Design */
@media (max-width: 768px) {
  .app-title {
    font-size: 1.5rem;
  }

  .welcome-text {
    font-size: 0.9rem;
  }

  .header {
    justify-content: center;
    text-align: center;
    padding: 1rem;
  }

  .logout-btn {
    width: 100%;
    justify-content: center;
  }
}

@media (max-width: 480px) {
  .app-container {
    padding: 0.5rem;
  }

  .app-title {
    font-size: 1.3rem;
  }

  .welcome-text {
    font-size: 0.85rem;
  }

  .auth-section {
    padding: 1rem;
  }

  .header {
    padding: 0.8rem;
  }
}

@media (min-width: 1200px) {
  .wrapper {
    max-width: 600px;
  }
}
</style>
