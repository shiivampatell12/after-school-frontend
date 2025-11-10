<template>
  <div id="app">
    <header class="header">
      <h1>After School Classes</h1>
      <button 
        v-if="cart.length > 0"
        @click="showCart = !showCart" 
        class="cart-btn"
        :disabled="cart.length === 0"
      >
        🛒 Cart ({{ cart.length }})
      </button>
    </header>

    <!-- Lessons Page -->
    <div v-if="!showCart" class="lessons-page">
      <!-- Search Box -->
      <div class="search-section">
        <input 
          v-model="searchQuery" 
          @input="handleSearch"
          placeholder="Search lessons..." 
          class="search-input"
        />
      </div>

      <!-- Sort Controls -->
      <div class="sort-controls">
        <label>Sort by:</label>
        <select v-model="sortBy" @change="sortLessons">
          <option value="subject">Subject</option>
          <option value="location">Location</option>
          <option value="price">Price</option>
          <option value="spaces">Availability</option>
        </select>
        
        <select v-model="sortOrder" @change="sortLessons">
          <option value="asc">Ascending</option>
          <option value="desc">Descending</option>
        </select>
      </div>

      <!-- Lessons List -->
      <div class="lessons-grid">
        <div 
          v-for="lesson in displayedLessons" 
          :key="lesson._id" 
          class="lesson-card"
        >
          <div class="lesson-icon">📚</div>
          <h3>{{ lesson.subject }}</h3>
          <p><strong>Location:</strong> {{ lesson.location }}</p>
          <p><strong>Price:</strong> £{{ lesson.price }}</p>
          <p><strong>Spaces:</strong> {{ lesson.spaces }}</p>
          
          <button 
            @click="addToCart(lesson)"
            :disabled="lesson.spaces <= 0"
            class="add-to-cart-btn"
          >
            {{ lesson.spaces <= 0 ? 'No Spaces' : 'Add to Cart' }}
          </button>
        </div>
      </div>
    </div>

    <!-- Shopping Cart Page -->
    <div v-if="showCart" class="cart-page">
      <h2>Shopping Cart</h2>
      
      <div v-if="cart.length === 0" class="empty-cart">
        <p>Your cart is empty</p>
        <button @click="showCart = false" class="back-btn">Back to Lessons</button>
      </div>

      <div v-else>
        <div class="cart-items">
          <div 
            v-for="item in cart" 
            :key="item._id" 
            class="cart-item"
          >
            <div class="lesson-icon">📚</div>
            <div class="item-details">
              <h4>{{ item.subject }}</h4>
              <p>{{ item.location }}</p>
              <p>£{{ item.price }}</p>
            </div>
            <button @click="removeFromCart(item)" class="remove-btn">
              Remove
            </button>
          </div>
        </div>

        <!-- Checkout Form -->
        <div class="checkout-section">
          <h3>Checkout</h3>
          <div class="checkout-form">
            <div class="form-group">
              <label>Name:</label>
              <input 
                v-model="customerName" 
                @input="validateForm"
                placeholder="Enter your name"
                class="form-input"
              />
              <span v-if="nameError" class="error">{{ nameError }}</span>
            </div>
            
            <div class="form-group">
              <label>Phone:</label>
              <input 
                v-model="customerPhone" 
                @input="validateForm"
                placeholder="Enter your phone number"
                class="form-input"
              />
              <span v-if="phoneError" class="error">{{ phoneError }}</span>
            </div>

            <div class="form-actions">
              <button @click="showCart = false" class="back-btn">
                Back to Lessons
              </button>
              <button 
                @click="checkout" 
                :disabled="!isFormValid"
                class="checkout-btn"
              >
                Checkout
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Success Message -->
    <div v-if="showSuccess" class="success-message">
      <p>✅ Order submitted successfully!</p>
      <button @click="resetApp" class="ok-btn">OK</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      lessons: [],
      displayedLessons: [],
      cart: [],
      showCart: false,
      showSuccess: false,
      
      // Sort and Search
      sortBy: 'subject',
      sortOrder: 'asc',
      searchQuery: '',
      
      // Checkout Form
      customerName: '',
      customerPhone: '',
      nameError: '',
      phoneError: '',
      isFormValid: false,
      
      // API Base URL
      apiUrl: process.env.NODE_ENV === 'production' 
      ? 'https://after-school-api.onrender.com'  // Replace with YOUR actual Render URL
      : 'http://localhost:3000'
    }
  },
  
  async created() {
    await this.fetchLessons();
  },
  
  methods: {
    async fetchLessons() {
      try {
        const response = await fetch(`${this.apiUrl}/lessons`);
        this.lessons = await response.json();
        this.displayedLessons = [...this.lessons];
        this.sortLessons();
      } catch (error) {
        console.error('Error fetching lessons:', error);
        alert('Error loading lessons. Please try again.');
      }
    },
    
    sortLessons() {
      this.displayedLessons.sort((a, b) => {
        let aVal = a[this.sortBy];
        let bVal = b[this.sortBy];
        
        if (typeof aVal === 'string') {
          aVal = aVal.toLowerCase();
          bVal = bVal.toLowerCase();
        }
        
        if (this.sortOrder === 'asc') {
          return aVal < bVal ? -1 : aVal > bVal ? 1 : 0;
        } else {
          return aVal > bVal ? -1 : aVal < bVal ? 1 : 0;
        }
      });
    },
    
    handleSearch() {
      if (!this.searchQuery) {
        this.displayedLessons = [...this.lessons];
      } else {
        const query = this.searchQuery.toLowerCase();
        this.displayedLessons = this.lessons.filter(lesson => 
          lesson.subject.toLowerCase().includes(query) ||
          lesson.location.toLowerCase().includes(query) ||
          lesson.price.toString().includes(query) ||
          lesson.spaces.toString().includes(query)
        );
      }
      this.sortLessons();
    },
    
    addToCart(lesson) {
      if (lesson.spaces > 0) {
        // Add to cart
        this.cart.push({...lesson});
        
        // Update lesson spaces locally
        lesson.spaces--;
        
        // Update in database
        this.updateLessonSpaces(lesson._id, lesson.spaces);
      }
    },
    
    removeFromCart(item) {
      const index = this.cart.findIndex(cartItem => cartItem._id === item._id);
      if (index > -1) {
        this.cart.splice(index, 1);
        
        // Find the lesson in the lessons array and increase spaces
        const lesson = this.lessons.find(l => l._id === item._id);
        if (lesson) {
          lesson.spaces++;
          this.updateLessonSpaces(lesson._id, lesson.spaces);
        }
      }
    },
    
    async updateLessonSpaces(lessonId, spaces) {
      try {
        await fetch(`${this.apiUrl}/lessons/${lessonId}`, {
          method: 'PUT',
          headers: {
            'Content-Type': 'application/json',
          },
          body: JSON.stringify({ spaces })
        });
      } catch (error) {
        console.error('Error updating lesson spaces:', error);
      }
    },
    
    validateForm() {
      // Validate name (letters only)
      const namePattern = /^[A-Za-z\s]+$/;
      if (!this.customerName) {
        this.nameError = 'Name is required';
      } else if (!namePattern.test(this.customerName)) {
        this.nameError = 'Name must contain letters only';
      } else {
        this.nameError = '';
      }
      
      // Validate phone (numbers only)
      const phonePattern = /^[0-9]+$/;
      if (!this.customerPhone) {
        this.phoneError = 'Phone is required';
      } else if (!phonePattern.test(this.customerPhone)) {
        this.phoneError = 'Phone must contain numbers only';
      } else {
        this.phoneError = '';
      }
      
      // Set form validity
      this.isFormValid = !this.nameError && !this.phoneError && 
                        this.customerName && this.customerPhone;
    },
    
    async checkout() {
      if (!this.isFormValid) return;
      
      const order = {
        name: this.customerName,
        phone: this.customerPhone,
        lessonIds: this.cart.map(item => item._id),
        lessons: this.cart.map(item => ({
          id: item._id,
          subject: item.subject,
          location: item.location,
          price: item.price
        })),
        totalAmount: this.cart.reduce((sum, item) => sum + item.price, 0),
        orderDate: new Date().toISOString()
      };
      
      try {
        const response = await fetch(`${this.apiUrl}/orders`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
          },
          body: JSON.stringify(order)
        });
        
        if (response.ok) {
          this.showSuccess = true;
        } else {
          throw new Error('Order submission failed');
        }
      } catch (error) {
        console.error('Error submitting order:', error);
        alert('Error submitting order. Please try again.');
      }
    },
    
    resetApp() {
      this.cart = [];
      this.showCart = false;
      this.showSuccess = false;
      this.customerName = '';
      this.customerPhone = '';
      this.nameError = '';
      this.phoneError = '';
      this.isFormValid = false;
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  padding: 20px;
}

.header {
  background: white;
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.header h1 {
  color: #333;
  font-size: 2rem;
}

.cart-btn {
  background: #4CAF50;
  color: white;
  border: none;
  padding: 12px 20px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
  transition: background 0.3s;
}

.cart-btn:hover:not(:disabled) {
  background: #45a049;
}

.cart-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.search-section {
  background: white;
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 20px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.search-input {
  width: 100%;
  padding: 12px;
  border: 2px solid #ddd;
  border-radius: 25px;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s;
}

.search-input:focus {
  border-color: #667eea;
}

.sort-controls {
  background: white;
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 20px;
  display: flex;
  gap: 15px;
  align-items: center;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.sort-controls label {
  font-weight: bold;
  color: #333;
}

.sort-controls select {
  padding: 8px 12px;
  border: 2px solid #ddd;
  border-radius: 5px;
  font-size: 1rem;
  outline: none;
}

.lessons-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
}

.lesson-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
  text-align: center;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s, box-shadow 0.3s;
}

.lesson-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
}

.lesson-icon {
  font-size: 3rem;
  margin-bottom: 15px;
}

.lesson-card h3 {
  color: #333;
  margin-bottom: 15px;
  font-size: 1.5rem;
}

.lesson-card p {
  margin-bottom: 10px;
  color: #666;
  font-size: 1.1rem;
}

.add-to-cart-btn {
  background: #2196F3;
  color: white;
  border: none;
  padding: 12px 25px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
  margin-top: 15px;
  transition: background 0.3s;
  width: 100%;
}

.add-to-cart-btn:hover:not(:disabled) {
  background: #1976D2;
}

.add-to-cart-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.cart-page {
  background: white;
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.cart-page h2 {
  color: #333;
  margin-bottom: 25px;
  font-size: 2rem;
  text-align: center;
}

.empty-cart {
  text-align: center;
  padding: 50px;
}

.empty-cart p {
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 20px;
}

.cart-items {
  margin-bottom: 30px;
}

.cart-item {
  display: flex;
  align-items: center;
  background: #f8f9fa;
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 15px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.cart-item .lesson-icon {
  font-size: 2rem;
  margin-right: 20px;
}

.item-details {
  flex-grow: 1;
}

.item-details h4 {
  color: #333;
  margin-bottom: 5px;
  font-size: 1.2rem;
}

.item-details p {
  color: #666;
  margin-bottom: 3px;
}

.remove-btn {
  background: #f44336;
  color: white;
  border: none;
  padding: 8px 15px;
  border-radius: 5px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: background 0.3s;
}

.remove-btn:hover {
  background: #d32f2f;
}

.checkout-section {
  border-top: 2px solid #eee;
  padding-top: 30px;
}

.checkout-section h3 {
  color: #333;
  margin-bottom: 20px;
  font-size: 1.5rem;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
  color: #333;
}

.form-input {
  width: 100%;
  padding: 12px;
  border: 2px solid #ddd;
  border-radius: 5px;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s;
}

.form-input:focus {
  border-color: #667eea;
}

.error {
  color: #f44336;
  font-size: 0.9rem;
  margin-top: 5px;
  display: block;
}

.form-actions {
  display: flex;
  gap: 15px;
  justify-content: flex-end;
}

.back-btn {
  background: #6c757d;
  color: white;
  border: none;
  padding: 12px 25px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 1rem;
  transition: background 0.3s;
}

.back-btn:hover {
  background: #5a6268;
}

.checkout-btn {
  background: #28a745;
  color: white;
  border: none;
  padding: 12px 25px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
  transition: background 0.3s;
}

.checkout-btn:hover:not(:disabled) {
  background: #218838;
}

.checkout-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.success-message {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: white;
  padding: 40px;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  text-align: center;
  z-index: 1000;
}

.success-message p {
  font-size: 1.3rem;
  color: #28a745;
  margin-bottom: 20px;
  font-weight: bold;
}

.ok-btn {
  background: #28a745;
  color: white;
  border: none;
  padding: 12px 30px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
  transition: background 0.3s;
}

.ok-btn:hover {
  background: #218838;
}

@media (max-width: 768px) {
  .header {
    flex-direction: column;
    gap: 15px;
    text-align: center;
  }
  
  .sort-controls {
    flex-direction: column;
    align-items: stretch;
    gap: 10px;
  }
  
  .lessons-grid {
    grid-template-columns: 1fr;
  }
  
  .cart-item {
    flex-direction: column;
    text-align: center;
    gap: 15px;
  }
  
  .form-actions {
    flex-direction: column;
  }
}
</style>