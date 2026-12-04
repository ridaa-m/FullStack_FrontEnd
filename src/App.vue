<script setup>
import { ref, onMounted, computed } from "vue";

// Stores lessons added to the shopping cart

const cart = ref([]);

// Stores all lessons fetched from backend

const lessons = ref([]);

// Stores selected sorting option

const sortBy = ref("topic");

// Stores sort direction

const sortOrder = ref("asc");

// Stores search text

const searchQuery = ref("");

// Controls cart visibility

const showCart = ref(false);

// Stores checkout details

const customerName = ref("");

const customerPhone = ref("");

// Validation errors

const nameError = ref("");

const phoneError = ref("");

// Order confirmation

const orderConfirmed = ref(false);

const confirmationName = ref("");

const confirmationItems = ref(0);

const confirmationTotal = ref(0);

// Toggle cart

function toggleCart() {
  showCart.value = !showCart.value;
}

// Close confirmation and cart

function continueShopping() {
  orderConfirmed.value = false;

  showCart.value = false;
}

// Search lessons

const filteredLessons = computed(() => {
  return lessons.value.filter(
    (lesson) =>
      lesson.topic.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
      lesson.location.toLowerCase().includes(searchQuery.value.toLowerCase()),
  );
});

// Sort lessons

const sortedLessons = computed(() => {
  return [...filteredLessons.value].sort((a, b) => {
    let result;

    if (typeof a[sortBy.value] === "string") {
      result = a[sortBy.value].localeCompare(b[sortBy.value]);
    } else {
      result = a[sortBy.value] - b[sortBy.value];
    }

    return sortOrder.value === "asc" ? result : -result;
  });
});

// Cart total

const cartTotal = computed(() => {
  return cart.value.reduce(
    (total, lesson) => total + lesson.price,

    0,
  );
});

// Fetch lessons

onMounted(async () => {
  try {
    const response = await fetch(
      "https://m00994466-fullstack-backend.onrender.com/lessons",
    );

    lessons.value = await response.json();
  } catch (error) {
    console.error(error);
  }
});

// Add lesson

function addToCart(lesson) {
  if (lesson.space > 0) {
    cart.value.push(lesson);

    lesson.space--;
  }
}

// Remove lesson

function removeFromCart(index) {
  const lesson = cart.value[index];

  lesson.space++;

  cart.value.splice(index, 1);
}

// Checkout

async function checkout() {
  nameError.value = "";

  phoneError.value = "";

  if (cart.value.length === 0) {
    return;
  }

  if (!/^[A-Za-z\s]+$/.test(customerName.value)) {
    nameError.value = "Please enter a valid name";

    return;
  }

  if (!/^[0-9]+$/.test(customerPhone.value)) {
    phoneError.value = "Please enter a valid phone number";

    return;
  }

  try {
    const order = {
      name: customerName.value,

      phone: customerPhone.value,

      lessonIDs: cart.value.map((item) => item._id),

      spaces: cart.value.length,
    };

    const response = await fetch(
      "https://m00994466-fullstack-backend.onrender.com/order",

      {
        method: "POST",

        headers: {
          "Content-Type": "application/json",
        },

        body: JSON.stringify(order),
      },
    );

    if (response.ok) {
      for (const lesson of cart.value) {
        await fetch(
          `https://m00994466-fullstack-backend.onrender.com/lesson/${lesson._id}`,

          {
            method: "PUT",

            headers: {
              "Content-Type": "application/json",
            },

            body: JSON.stringify({
              space: lesson.space,
            }),
          },
        );
      }

      confirmationName.value = customerName.value;

      confirmationItems.value = cart.value.length;

      confirmationTotal.value = cartTotal.value;

      customerName.value = "";

      customerPhone.value = "";

      cart.value = [];

      orderConfirmed.value = true;
    }
  } catch (error) {
    console.error(error);
  }
}
</script>

<template>
  <div class="container">
    <!-- Header -->

    <div class="header">
      <h1>After School Lessons</h1>

      <button class="cart-button" @click="toggleCart()">
        🛒 Cart ({{ cart.length }})
      </button>
    </div>

    <!-- Shopping Cart -->

    <div v-if="showCart" class="cart-panel">
      <h2>Shopping Cart</h2>

      <div v-if="cart.length === 0 && !orderConfirmed">
        <p>No lessons added yet. Add some lessons to your cart!</p>
      </div>

      <!-- Cart Items -->

      <div v-for="(item, index) in cart" :key="index" class="cart-item">
        <h3>{{ item.topic }}</h3>

        <p>
          <strong>Location:</strong>
          {{ item.location }}
        </p>

        <p>
          <strong>Price:</strong>
          £{{ item.price }}
        </p>

        <button @click="removeFromCart(index)">Remove</button>
      </div>

      <!-- Cart Total -->

      <div v-if="cart.length > 0">
        <hr />

        <h3>Total: £{{ cartTotal }}</h3>
      </div>

      <!-- Order Confirmation -->

      <div v-if="orderConfirmed" class="confirmation-panel">
        <h2>✅ Order Confirmed</h2>

        <p>
          Thank you for your order,
          <strong>{{ confirmationName }}</strong>
        </p>

        <p>Lessons booked successfully.</p>

        <p>
          <strong>Total Items:</strong>
          {{ confirmationItems }}
        </p>

        <p>
          <strong>Total Cost:</strong>
          £{{ confirmationTotal }}
        </p>

        <button @click="continueShopping()">Continue Shopping</button>
      </div>

      <!-- Checkout -->

      <div v-if="cart.length > 0 && !orderConfirmed" class="checkout-form">
        <hr />

        <h2>Checkout</h2>

        <input type="text" placeholder="Full Name" v-model="customerName" />

        <p v-if="nameError" class="error-message">
          {{ nameError }}
        </p>

        <input type="text" placeholder="Phone Number" v-model="customerPhone" />

        <p v-if="phoneError" class="error-message">
          {{ phoneError }}
        </p>

        <button class="checkout-button" @click="checkout()">
          Complete Order
        </button>
      </div>
    </div>

    <!-- Search -->

    <div class="search-section">
      <input
        type="text"
        placeholder="Search by Subject or Location"
        v-model="searchQuery"
      />
    </div>

    <!-- Sort -->

    <div class="sort-section">
      <label for="sort"> Sort By: </label>

      <select id="sort" v-model="sortBy">
        <option value="topic">Subject</option>

        <option value="location">Location</option>

        <option value="price">Price</option>

        <option value="space">Spaces</option>
      </select>

      <select v-model="sortOrder">
        <option value="asc">Ascending</option>

        <option value="desc">Descending</option>
      </select>
    </div>

    <!-- Lesson Cards -->

    <div class="lesson-grid">
      <div
        class="lesson-card"
        v-for="lesson in sortedLessons"
        :key="lesson._id"
      >
        <h2>{{ lesson.topic }}</h2>

        <img
          :src="`https://m00994466-fullstack-backend.onrender.com/images/${lesson.image}`"
          :alt="lesson.topic"
          class="lesson-image"
        />

        <p>
          <strong>Location:</strong>
          {{ lesson.location }}
        </p>

        <p>
          <strong>Price:</strong>
          £{{ lesson.price }}
        </p>

        <p>
          <strong>Spaces:</strong>
          {{ lesson.space }}
        </p>

        <button
          @click="addToCart(lesson)"
          :disabled="lesson.space === 0"
          :class="lesson.space === 0 ? 'out-of-stock' : ''"
        >
          {{ lesson.space === 0 ? "Out Of Stock" : "Add To Cart" }}
        </button>
      </div>
    </div>
  </div>
</template>
