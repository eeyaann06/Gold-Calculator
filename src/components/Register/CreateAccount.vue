<!-- src/components/Register/CreateAccount.vue -->
<template>
  <div class="form-container">
    <div class="form-header">
      <h2>Create Account</h2>
      <p class="subtitle">Join us to get started</p>
    </div>
    
    <form @submit.prevent="createAccount">
      <div class="input-group">
        <label for="name">
          <span class="icon">👤</span> Full Name
        </label>
        <input 
          type="text" 
          v-model="name" 
          id="name" 
          placeholder="Enter your full name" 
          required
        >
      </div>

      <div class="input-group">
        <label for="username">
          <span class="icon">✉️</span> Username
        </label>
        <input 
          type="text" 
          v-model="username" 
          id="username" 
          placeholder="Choose a username" 
          required
        >
      </div>

      <div class="input-group">
        <label for="password">
          <span class="icon">🔒</span> Password
        </label>
        <input 
          type="password" 
          v-model="password" 
          id="password" 
          placeholder="Create a password" 
          required
        >
      </div>

      <button type="submit" class="submit-btn">Create Account</button>
    </form>
    
    <div class="form-footer">
      <p>Already have an account? <a href="#" @click.prevent="$emit('toggle-form')">Login here</a></p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: "",
      username: "",
      password: "",
    };
  },
  methods: {
    createAccount() {
      if (this.name && this.username && this.password) {
        const userData = {
          name: this.name,
          username: this.username,
          password: this.password,
        };
        console.log("Account Created:", userData);
        alert("Account Created Successfully! Please login.");
        this.resetForm();
        this.$emit('account-created', userData);
      } else {
        alert("Please fill all fields.");
      }
    },
    resetForm() {
      this.name = "";
      this.username = "";
      this.password = "";
    }
  }
};
</script>

<style scoped>
.form-container {
  background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%);
  padding: 2rem;
  border-radius: 15px;
  box-shadow: 0 15px 40px rgba(212, 175, 55, 0.3);
  border: 2px solid rgba(212, 175, 55, 0.3);
}

.form-header {
  margin-bottom: 1.5rem;
  text-align: center;
  padding-bottom: 1.5rem;
  border-bottom: 2px solid rgba(212, 175, 55, 0.3);
}

.form-header h2 {
  margin: 0 0 0.5rem 0;
  font-size: 1.8rem;
  background: linear-gradient(135deg, #d4af37 0%, #f4d03f 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: 700;
}

.subtitle {
  margin: 0;
  color: #b8b8b8;
  font-size: 0.95rem;
}

.input-group {
  margin-bottom: 1.2rem;
}

label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
  font-size: 0.9rem;
  font-weight: 600;
  color: #d4af37;
}

.icon {
  font-size: 1.1rem;
}

input {
  width: 100%;
  padding: 0.85rem 1rem;
  border: 2px solid rgba(212, 175, 55, 0.3);
  border-radius: 10px;
  font-size: 0.95rem;
  transition: all 0.3s ease;
  font-family: inherit;
  background: rgba(255, 255, 255, 0.05);
  color: #ffffff;
}

input:focus {
  outline: none;
  border-color: #d4af37;
  box-shadow: 0 0 0 3px rgba(212, 175, 55, 0.2);
  background: rgba(255, 255, 255, 0.08);
}

input::placeholder {
  color: #666;
}

input:-webkit-autofill,
input:-webkit-autofill:hover,
input:-webkit-autofill:focus {
  -webkit-text-fill-color: #ffffff;
  -webkit-box-shadow: 0 0 0px 1000px #2d2d2d inset;
  transition: background-color 5000s ease-in-out 0s;
}

.submit-btn {
  width: 100%;
  padding: 0.9rem;
  background: linear-gradient(135deg, #d4af37 0%, #f4d03f 100%);
  color: #1a1a1a;
  border: none;
  border-radius: 10px;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 0.5rem;
  box-shadow: 0 6px 20px rgba(212, 175, 55, 0.4);
  text-shadow: 0 1px 2px rgba(255, 255, 255, 0.3);
}

.submit-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(212, 175, 55, 0.6);
}

.submit-btn:active {
  transform: translateY(0);
}

.form-footer {
  margin-top: 1.5rem;
  text-align: center;
  padding-top: 1.5rem;
  border-top: 1px solid rgba(212, 175, 55, 0.2);
}

.form-footer p {
  margin: 0;
  font-size: 0.9rem;
  color: #b8b8b8;
}

.form-footer a {
  color: #f4d03f;
  text-decoration: none;
  font-weight: 600;
  transition: color 0.2s ease;
}

.form-footer a:hover {
  color: #d4af37;
  text-decoration: underline;
}

/* Responsive */
@media (max-width: 480px) {
  .form-container {
    padding: 1.5rem;
  }

  .form-header h2 {
    font-size: 1.5rem;
  }
  
  input {
    font-size: 0.9rem;
    padding: 0.75rem 0.9rem;
  }
  
  .submit-btn {
    padding: 0.8rem;
    font-size: 0.95rem;
  }
}

@media (max-width: 360px) {
  .form-container {
    padding: 1.2rem;
  }

  .form-header h2 {
    font-size: 1.3rem;
  }
  
  label {
    font-size: 0.85rem;
  }

  .icon {
    font-size: 1rem;
  }
}
</style>