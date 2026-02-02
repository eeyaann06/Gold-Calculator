<!-- src/components/Cal_Components/GoldPriceCalculator.vue -->
<template>
    <div class="gold-calculator">
      <!-- User Info Header -->
      <div class="user-info-card">
        <div class="user-details">
          <div class="user-icon">👤</div>
          <div class="user-text">
            <h3 class="user-name">{{ userData?.name || 'Guest User' }}</h3>
            <p class="username">@{{ userData?.username || 'guest' }}</p>
          </div>
        </div>
        <div class="datetime-info">
          <div class="date">📅 {{ currentDate }}</div>
          <div class="time">🕐 {{ currentTime }}</div>
        </div>
      </div>
  
      <div class="calculator-header">
        <h2>💰 Gold Price Calculator</h2>
        <p class="subtitle">Calculate your gold value instantly</p>
      </div>
      
      <!-- Input fields -->
      <div class="input-grid">
        <div class="input-group">
          <label for="weight">
            <span class="icon">⚖️</span> Weight (grams)
          </label>
          <input 
            type="text" 
            v-model="weight" 
            id="weight" 
            placeholder="0.00" 
            required
            @input="validateNumberInput('weight')"
            @keypress="preventInvalidChars"
          >
        </div>
        
        <div class="input-group">
          <label for="goldrate">
            <span class="icon">💵</span> Gold Rate (₱/gram)
          </label>
          <input 
            type="text" 
            v-model="goldRate" 
            id="goldrate" 
            placeholder="0.00" 
            required
            @input="validateNumberInput('goldRate')"
            @keypress="preventInvalidChars"
          >
        </div>
    
        <div class="input-group">
          <label for="makingCharge">
            <span class="icon">🔨</span> Making Charge (₱)
          </label>
          <input 
            type="text" 
            v-model="makingCharge" 
            id="makingCharge" 
            placeholder="0.00" 
            required
            @input="validateNumberInput('makingCharge')"
            @keypress="preventInvalidChars"
          >
        </div>
    
        <div class="input-group full-width">
          <label for="purity">
            <span class="icon">✨</span> Gold Purity Type
          </label>
          <select v-model="purity" id="purity" @change="clearResults">
            <optgroup label="Fine Gold (Millesimal Fineness)">
              <option value="999">999 (99.9% - 24K)</option>
              <option value="995">995 (99.5%)</option>
              <option value="990">990 (99.0%)</option>
              <option value="986">986 (98.6%)</option>
            </optgroup>
            <optgroup label="Karat Gold">
              <option value="24k">24 Karat (99.9% - Pure Gold)</option>
              <option value="22k">22 Karat (91.6%)</option>
              <option value="21k">21 Karat (87.5%)</option>
              <option value="18k">18 Karat (75.0%)</option>
              <option value="14k">14 Karat (58.5%)</option>
              <option value="10k">10 Karat (41.7%)</option>
              <option value="9k">9 Karat (37.5%)</option>
            </optgroup>
            <optgroup label="Other Standards">
              <option value="916">916 (91.6% - Indian Standard)</option>
              <option value="750">750 (75.0% - European 18K)</option>
              <option value="585">585 (58.5% - European 14K)</option>
              <option value="375">375 (37.5% - European 9K)</option>
            </optgroup>
          </select>
        </div>
      </div>
  
      <!-- Calculate Button -->
      <button @click="calculatePrice" class="calculate-btn">
        <span class="btn-icon">🧮</span> Calculate Final Price
      </button>
  
      <!-- Price Breakdown -->
      <transition name="slide-fade">
        <div v-if="finalPrice !== null" class="result-card">
          <h3 class="breakdown-title">💰 Price Breakdown</h3>
          
          <div class="breakdown">
            <!-- Input Details -->
            <div class="breakdown-section">
              <h4 class="section-title">Input Details</h4>
              <div class="breakdown-row detail">
                <span class="label">Weight:</span>
                <span class="value">{{ parseFloat(weight).toFixed(2) }} grams</span>
              </div>
              <div class="breakdown-row detail">
                <span class="label">Gold Rate:</span>
                <span class="value">₱{{ parseFloat(goldRate).toFixed(2) }} per gram</span>
              </div>
              <div class="breakdown-row detail">
                <span class="label">Purity:</span>
                <span class="value">{{ getPurityLabel(purity) }}</span>
              </div>
              <div class="breakdown-row detail">
                <span class="label">Making Charge:</span>
                <span class="value">₱{{ parseFloat(makingCharge).toFixed(2) }}</span>
              </div>
            </div>
  
            <!-- Calculation Details -->
            <div class="breakdown-section">
              <h4 class="section-title">Calculation</h4>
              <div class="breakdown-row">
                <span class="label">Base Gold Value:</span>
                <span class="value">₱{{ baseGoldValue.toFixed(2) }}</span>
              </div>
              <div class="breakdown-row">
                <span class="label">Purity Adjusted Value:</span>
                <span class="value">₱{{ goldAmount.toFixed(2) }}</span>
              </div>
              <div class="breakdown-row">
                <span class="label">Making Charge:</span>
                <span class="value">₱{{ parseFloat(makingCharge).toFixed(2) }}</span>
              </div>
              <div class="breakdown-row subtotal-row">
                <span class="label">Subtotal (Before Tax):</span>
                <span class="value">₱{{ subtotal.toFixed(2) }}</span>
              </div>
              <div class="breakdown-row">
                <span class="label">Tax (12%):</span>
                <span class="value">₱{{ tax.toFixed(2) }}</span>
              </div>
            </div>
  
            <!-- Final Total -->
            <div class="breakdown-row total">
              <span class="label">Total Price:</span>
              <span class="value">₱{{ finalPrice }}</span>
            </div>
          </div>
        </div>
      </transition>
    </div>
  </template>
  
  <script>
  export default {
    props: {
      userData: {
        type: Object,
        default: () => ({ name: 'Guest User', username: 'guest' })
      }
    },
    data() {
      return {
        weight: "",
        goldRate: "",
        makingCharge: "",
        purity: "24k",
        finalPrice: null,
        goldAmount: 0,
        baseGoldValue: 0,
        subtotal: 0,
        tax: 0,
        currentDate: "",
        currentTime: "",
        dateTimeInterval: null,
      };
    },
    mounted() {
      this.updateDateTime();
      this.dateTimeInterval = setInterval(() => {
        this.updateDateTime();
      }, 1000);
    },
    beforeUnmount() {
      if (this.dateTimeInterval) {
        clearInterval(this.dateTimeInterval);
      }
    },
    methods: {
      updateDateTime() {
        const now = new Date();
        
        // Format date
        const options = { 
          year: 'numeric', 
          month: 'long', 
          day: 'numeric',
          weekday: 'long'
        };
        this.currentDate = now.toLocaleDateString('en-US', options);
        
        // Format time
        this.currentTime = now.toLocaleTimeString('en-US', { 
          hour: '2-digit', 
          minute: '2-digit', 
          second: '2-digit',
          hour12: true 
        });
      },
  
      // Prevent non-numeric characters (except decimal point)
      preventInvalidChars(event) {
        const char = String.fromCharCode(event.keyCode || event.which);
        const currentValue = event.target.value;
        
        // Allow only numbers and one decimal point
        if (!/^\d$/.test(char) && char !== '.') {
          event.preventDefault();
          return;
        }
        
        // Prevent multiple decimal points
        if (char === '.' && currentValue.includes('.')) {
          event.preventDefault();
          return;
        }
        
        // Prevent decimal point at start
        if (char === '.' && currentValue.length === 0) {
          event.preventDefault();
          return;
        }
      },
  
      // Validate and format number input
      validateNumberInput(field) {
        let value = this[field].toString();
        
        // Remove any non-numeric characters except decimal point
        value = value.replace(/[^\d.]/g, '');
        
        // Handle multiple decimal points
        const parts = value.split('.');
        if (parts.length > 2) {
          value = parts[0] + '.' + parts.slice(1).join('');
        }
        
        // Remove leading zeros except for decimal numbers
        if (value.length > 1 && value[0] === '0' && value[1] !== '.') {
          value = value.replace(/^0+/, '');
        }
        
        // Update the field
        this[field] = value;
        
        // Clear results when inputs change
        this.clearResults();
      },
  
      clearResults() {
        this.finalPrice = null;
        this.goldAmount = 0;
        this.baseGoldValue = 0;
        this.subtotal = 0;
        this.tax = 0;
      },
  
      calculatePrice() {
        const weightNum = parseFloat(this.weight);
        const goldRateNum = parseFloat(this.goldRate);
        const makingChargeNum = parseFloat(this.makingCharge) || 0;
  
        // Validate inputs
        if (!this.weight || !this.goldRate) {
          alert("Please enter weight and gold rate.");
          return;
        }
  
        if (weightNum <= 0 || goldRateNum <= 0) {
          alert("Weight and gold rate must be greater than 0.");
          return;
        }
  
        if (makingChargeNum < 0) {
          alert("Making charge cannot be negative.");
          return;
        }
  
        const purityMultiplier = this.getPurityMultiplier(this.purity);
        
        // Calculate all values
        this.baseGoldValue = goldRateNum * weightNum;
        this.goldAmount = this.baseGoldValue * purityMultiplier;
        this.subtotal = this.goldAmount + makingChargeNum;
        this.tax = this.subtotal * 0.12;
        this.finalPrice = (this.subtotal + this.tax).toFixed(2);
      },
      
      getPurityMultiplier(purity) {
        const purityMap = {
          // Fine Gold (Millesimal Fineness)
          "999": 0.999,
          "995": 0.995,
          "990": 0.990,
          "986": 0.986,
          // Karat Gold
          "24k": 0.999,
          "22k": 0.916,
          "21k": 0.875,
          "18k": 0.750,
          "14k": 0.585,
          "10k": 0.417,
          "9k": 0.375,
          // Other Standards
          "916": 0.916,
          "750": 0.750,
          "585": 0.585,
          "375": 0.375,
        };
        return purityMap[purity] || 1;
      },
  
      getPurityLabel(purity) {
        const purityLabels = {
          // Fine Gold
          "999": "999 Fine Gold (99.9% - 24K)",
          "995": "995 Fine Gold (99.5%)",
          "990": "990 Fine Gold (99.0%)",
          "986": "986 Fine Gold (98.6%)",
          // Karat Gold
          "24k": "24 Karat (99.9% Pure Gold)",
          "22k": "22 Karat (91.6% Pure Gold)",
          "21k": "21 Karat (87.5% Pure Gold)",
          "18k": "18 Karat (75.0% Pure Gold)",
          "14k": "14 Karat (58.5% Pure Gold)",
          "10k": "10 Karat (41.7% Pure Gold)",
          "9k": "9 Karat (37.5% Pure Gold)",
          // Other Standards
          "916": "916 Standard (91.6% - Indian)",
          "750": "750 Standard (75.0% - European 18K)",
          "585": "585 Standard (58.5% - European 14K)",
          "375": "375 Standard (37.5% - European 9K)",
        };
        return purityLabels[purity] || purity;
      }
    }
  };
  </script>
  
  <style scoped>
  .gold-calculator {
    background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%);
    padding: 2rem;
    border-radius: 20px;
    box-shadow: 0 20px 60px rgba(212, 175, 55, 0.3), 
                0 0 0 1px rgba(212, 175, 55, 0.2);
    max-width: 650px;
    margin: 0 auto;
    width: 100%;
    border: 2px solid rgba(212, 175, 55, 0.3);
  }
  
  /* User Info Card */
  .user-info-card {
    background: linear-gradient(135deg, #d4af37 0%, #f4d03f 100%);
    padding: 1.2rem;
    border-radius: 15px;
    margin-bottom: 1.5rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0 8px 25px rgba(212, 175, 55, 0.4);
    flex-wrap: wrap;
    gap: 1rem;
  }
  
  .user-details {
    display: flex;
    align-items: center;
    gap: 1rem;
  }
  
  .user-icon {
    width: 50px;
    height: 50px;
    background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
  }
  
  .user-text {
    display: flex;
    flex-direction: column;
  }
  
  .user-name {
    margin: 0;
    font-size: 1.1rem;
    font-weight: 700;
    color: #1a1a1a;
    text-shadow: 0 1px 2px rgba(255, 255, 255, 0.3);
  }
  
  .username {
    margin: 0;
    font-size: 0.85rem;
    color: #2d2d2d;
    font-weight: 600;
  }
  
  .datetime-info {
    display: flex;
    flex-direction: column;
    gap: 0.3rem;
    align-items: flex-end;
    text-align: right;
  }
  
  .date,
  .time {
    font-size: 0.85rem;
    font-weight: 600;
    color: #1a1a1a;
    text-shadow: 0 1px 2px rgba(255, 255, 255, 0.3);
  }
  
  .calculator-header {
    text-align: center;
    margin-bottom: 2rem;
    padding-bottom: 1.5rem;
    border-bottom: 2px solid rgba(212, 175, 55, 0.3);
  }
  
  .calculator-header h2 {
    margin: 0 0 0.5rem 0;
    font-size: 2rem;
    font-weight: 700;
    background: linear-gradient(135deg, #d4af37 0%, #f4d03f 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    text-shadow: 0 2px 10px rgba(212, 175, 55, 0.3);
  }
  
  .subtitle {
    margin: 0;
    color: #b8b8b8;
    font-size: 0.95rem;
  }
  
  .input-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1.2rem;
    margin-bottom: 1.5rem;
  }
  
  .input-group {
    display: flex;
    flex-direction: column;
  }
  
  .input-group.full-width {
    grid-column: 1 / -1;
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
  
  input,
  select {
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
  
  input:focus,
  select:focus {
    outline: none;
    border-color: #d4af37;
    box-shadow: 0 0 0 3px rgba(212, 175, 55, 0.2);
    background: rgba(255, 255, 255, 0.08);
  }
  
  input::placeholder {
    color: #666;
  }
  
  select {
    cursor: pointer;
  }
  
  select option {
    background: #2d2d2d;
    color: #ffffff;
    padding: 0.5rem;
  }
  
  select optgroup {
    background: #1a1a1a;
    color: #d4af37;
    font-weight: 700;
  }
  
  .calculate-btn {
    width: 100%;
    padding: 1rem;
    background: linear-gradient(135deg, #d4af37 0%, #f4d03f 100%);
    color: #1a1a1a;
    border: none;
    border-radius: 12px;
    font-size: 1.05rem;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.3s ease;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    box-shadow: 0 6px 20px rgba(212, 175, 55, 0.4);
    text-shadow: 0 1px 2px rgba(255, 255, 255, 0.3);
  }
  
  .calculate-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 30px rgba(212, 175, 55, 0.6);
  }
  
  .calculate-btn:active {
    transform: translateY(0);
  }
  
  .btn-icon {
    font-size: 1.2rem;
  }
  
  .result-card {
    margin-top: 1.5rem;
    padding: 1.5rem;
    background: linear-gradient(135deg, #2d2d2d 0%, #1a1a1a 100%);
    border-radius: 15px;
    border: 2px solid rgba(212, 175, 55, 0.3);
    box-shadow: 0 8px 25px rgba(212, 175, 55, 0.2);
  }
  
  .breakdown-title {
    margin: 0 0 1.5rem 0;
    font-size: 1.3rem;
    font-weight: 700;
    background: linear-gradient(135deg, #d4af37 0%, #f4d03f 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    text-align: center;
    padding-bottom: 1rem;
    border-bottom: 2px solid rgba(212, 175, 55, 0.3);
  }
  
  .breakdown {
    display: flex;
    flex-direction: column;
    gap: 1.2rem;
  }
  
  .breakdown-section {
    background: rgba(255, 255, 255, 0.03);
    padding: 1rem;
    border-radius: 10px;
    border: 1px solid rgba(212, 175, 55, 0.2);
  }
  
  .section-title {
    margin: 0 0 0.8rem 0;
    font-size: 1rem;
    font-weight: 600;
    color: #d4af37;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    font-size: 0.85rem;
  }
  
  .breakdown-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.6rem 0;
  }
  
  .breakdown-row:not(:last-child) {
    border-bottom: 1px solid rgba(212, 175, 55, 0.1);
  }
  
  .breakdown-row.detail {
    font-size: 0.9rem;
  }
  
  .breakdown-row.detail .label {
    color: #b8b8b8;
    font-weight: 500;
  }
  
  .breakdown-row.detail .value {
    color: #f4d03f;
    font-weight: 600;
  }
  
  .breakdown-row.subtotal-row {
    margin-top: 0.5rem;
    padding-top: 1rem;
    border-top: 2px solid rgba(212, 175, 55, 0.3) !important;
    border-bottom: none !important;
    font-weight: 600;
  }
  
  .breakdown-row.subtotal-row .label,
  .breakdown-row.subtotal-row .value {
    color: #d4af37;
    font-size: 1rem;
  }
  
  .breakdown-row.total {
    margin-top: 0.5rem;
    padding: 1.2rem;
    background: linear-gradient(135deg, #d4af37 0%, #f4d03f 100%);
    border-radius: 10px;
    border: none !important;
    box-shadow: 0 4px 15px rgba(212, 175, 55, 0.4);
  }
  
  .breakdown-row .label {
    color: #b8b8b8;
    font-weight: 500;
    font-size: 0.95rem;
  }
  
  .breakdown-row .value {
    color: #ffffff;
    font-weight: 600;
    font-size: 1rem;
  }
  
  .breakdown-row.total .label,
  .breakdown-row.total .value {
    font-size: 1.3rem;
    font-weight: 700;
    color: #1a1a1a;
    text-shadow: 0 1px 2px rgba(255, 255, 255, 0.3);
  }
  
  /* Animations */
  .slide-fade-enter-active {
    transition: all 0.3s ease;
  }
  
  .slide-fade-leave-active {
    transition: all 0.2s ease;
  }
  
  .slide-fade-enter-from {
    transform: translateY(-10px);
    opacity: 0;
  }
  
  .slide-fade-leave-to {
    transform: translateY(-10px);
    opacity: 0;
  }
  
  /* Responsive Design */
  @media (max-width: 768px) {
    .gold-calculator {
      padding: 1.5rem;
    }
  
    .calculator-header h2 {
      font-size: 1.6rem;
    }
  
    .input-grid {
      gap: 1rem;
    }
  
    .breakdown-title {
      font-size: 1.2rem;
    }
  
    .user-info-card {
      flex-direction: column;
      text-align: center;
    }
  
    .user-details {
      flex-direction: column;
    }
  
    .datetime-info {
      align-items: center;
    }
  }
  
  @media (max-width: 600px) {
    .input-grid {
      grid-template-columns: 1fr;
    }
  }
  
  @media (max-width: 480px) {
    .gold-calculator {
      padding: 1.2rem;
      border-radius: 15px;
    }
  
    .calculator-header h2 {
      font-size: 1.4rem;
    }
  
    .subtitle {
      font-size: 0.85rem;
    }
  
    input,
    select {
      padding: 0.75rem 0.9rem;
      font-size: 0.9rem;
    }
  
    .calculate-btn {
      padding: 0.9rem;
      font-size: 0.95rem;
    }
  
    .result-card {
      padding: 1.2rem;
    }
  
    .breakdown-title {
      font-size: 1.1rem;
    }
  
    .breakdown-section {
      padding: 0.8rem;
    }
  
    .section-title {
      font-size: 0.8rem;
    }
  
    .breakdown-row .label,
    .breakdown-row .value {
      font-size: 0.85rem;
    }
  
    .breakdown-row.detail {
      font-size: 0.8rem;
    }
  
    .breakdown-row.subtotal-row .label,
    .breakdown-row.subtotal-row .value {
      font-size: 0.9rem;
    }
  
    .breakdown-row.total .label,
    .breakdown-row.total .value {
      font-size: 1.1rem;
    }
  
    .breakdown-row.total {
      padding: 1rem;
    }
  
    .user-info-card {
      padding: 1rem;
    }
  
    .user-icon {
      width: 45px;
      height: 45px;
      font-size: 1.3rem;
    }
  
    .user-name {
      font-size: 1rem;
    }
  
    .username,
    .date,
    .time {
      font-size: 0.8rem;
    }
  }
  
  @media (max-width: 360px) {
    .gold-calculator {
      padding: 1rem;
    }
  
    .calculator-header h2 {
      font-size: 1.2rem;
    }
  
    label {
      font-size: 0.85rem;
    }
  
    .icon {
      font-size: 1rem;
    }
  
    .breakdown-row .label,
    .breakdown-row .value {
      font-size: 0.8rem;
    }
  
    .breakdown-row.total .label,
    .breakdown-row.total .value {
      font-size: 1rem;
    }
  
    .user-icon {
      width: 40px;
      height: 40px;
      font-size: 1.2rem;
    }
  }
  </style>