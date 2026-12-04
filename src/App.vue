<script setup>

import { ref, onMounted, computed } from "vue";

// Stores lessons added to the shopping cart

const cart = ref([]);


// stores all lessons fetched from the backend

const lessons = ref([]);


// Stores the selected option sorted

const sortBy = ref("topic");


// Stores the search text

const searchQuery = ref("");


// Controls whether the cart is visible

const showCart = ref(false);


// Stores customer checkout details

const customerName = ref("");

const customerPhone = ref("");


// Stores validation errors

const nameError = ref("");

const phoneError = ref("");


// Stores success messages

const orderSuccess = ref("");


// Shows or hides the cart

function toggleCart() {

 showCart.value = !showCart.value;

}


// Search Lessons

const filteredLessons = computed(() => {

 return lessons.value.filter((lesson) =>

  lesson.topic
   .toLowerCase()
   .includes(searchQuery.value.toLowerCase()) ||

  lesson.location
   .toLowerCase()
   .includes(searchQuery.value.toLowerCase())

 );

});


// Sort Lessons

const sortedLessons = computed(() => {



 return [...filteredLessons.value].sort((a, b) => {

  if (typeof a[sortBy.value] === "string") {

   return a[sortBy.value].localeCompare(
    b[sortBy.value]
   );

  }

  return a[sortBy.value] - b[sortBy.value];

 });

});

// Calculates cart total

const cartTotal = computed(() => {

 return cart.value.reduce(

  (total, lesson) => total + lesson.price,

  0

 );

});


// Fetch Lessons From Backend

onMounted(async () => {

 try {

  const response = await fetch(
   "https://m00994466-fullstack-backend.onrender.com/lessons"
  );

  lessons.value = await response.json();

 } catch (error) {

  console.error(error);

 }

});


// Add a lesson to the cart

function addToCart(lesson) {

 if (lesson.space > 0) {

  cart.value.push(lesson);

  lesson.space--;

 }

}


// Remove a lesson from the cart

function removeFromCart(index) {

 const lesson = cart.value[index];

 lesson.space++;

 cart.value.splice(index, 1);

}


// Submit customer order

async function checkout() {

 nameError.value = "";

 phoneError.value = "";

 orderSuccess.value = "";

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

   lessonIDs: cart.value.map(item => item._id),

   spaces: cart.value.length

  };

  const response = await fetch(

   "https://m00994466-fullstack-backend.onrender.com/order",

   {
    method: "POST",
    headers: {
     "Content-Type": "application/json"
    },
    body: JSON.stringify(order)
   }

  );

  if (response.ok) {

    for (const lesson of cart.value) {

 await fetch(
  `https://m00994466-fullstack-backend.onrender.com/lesson/${lesson._id}`,
  {
   method: "PUT",
   headers: {
    "Content-Type": "application/json"
   },
   body: JSON.stringify({
    space: lesson.space
   })
  }
 );

}
   orderSuccess.value = "Order submitted successfully!";

   cart.value = [];

   customerName.value = "";

   customerPhone.value = "";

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

   <button
    class="cart-button"
    @click="toggleCart()"
   >
    🛒 Cart ({{ cart.length }})
   </button>

  </div>

  <!-- Shopping Cart -->

  <div
   v-if="showCart"
   class="cart-panel"
  >

   <h2>Shopping Cart</h2>

   <div
    v-if="cart.length === 0"
   >
    <p>No lessons added yet. Add some lessons to your cart!</p>
   </div>

   <div
    v-for="(item, index) in cart"
    :key="index"
    class="cart-item"
   >

  <h3>{{ item.topic }}</h3>

  <p>
 <strong>Location:</strong>
 {{ item.location }}
</p>

<p>
 <strong>Price:</strong>
 £{{ item.price }}
</p>


    <button @click="removeFromCart(index)">
     Remove
    </button>

   </div>


   <hr>

<h3>
 Total: £{{ cartTotal }}
</h3>

   <!-- Checkout -->

   <div
    v-if="cart.length > 0"
    class="checkout-form"
   >

    <hr>

    <h2>Checkout</h2>

    <input
     type="text"
     placeholder="Full Name"
     v-model="customerName"
    >

    <p
     v-if="nameError"
     class="error-message"
    >
     {{ nameError }}
    </p>

    <input
     type="text"
     placeholder="Phone Number"
     v-model="customerPhone"
    >

    <p
     v-if="phoneError"
     class="error-message"
    >
     {{ phoneError }}
    </p>

    <button
     class="checkout-button"
     @click="checkout()"
    >
     Complete Order
    </button>

    <p
     v-if="orderSuccess"
     class="success-message"
    >
     {{ orderSuccess }}
    </p>

   </div>

  </div>

  <!-- Search Lessons -->

  <div class="search-section">

   <input
    type="text"
    placeholder="Search by Subject or Location"
    v-model="searchQuery"
   >

  </div>

  <!-- Sort Dropdown -->

  <div class="sort-section">

   <label for="sort">
    Sort By:
   </label>

   <select
    id="sort"
    v-model="sortBy"
   >
    <option value="topic">Subject</option>
    <option value="location">Location</option>
    <option value="price">Price</option>
    <option value="space">Spaces</option>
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
  >
  {{ lesson.space === 0 ? "Out Of Stock" : "Add To Cart" }}
</button>

   </div>

  </div>

 </div>

</template>