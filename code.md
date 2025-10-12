<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TechZone - Electronics Store</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-50 font-sans text-gray-900">

  <!-- Navbar -->
  <header class="fixed top-0 w-full bg-white/70 backdrop-blur-md shadow-md z-50">
    <div class="max-w-7xl mx-auto flex items-center justify-between px-6 py-4">
      <h1 class="text-2xl font-bold text-blue-600">⚡ TechZone</h1>
      <nav class="hidden md:flex gap-6 text-lg font-medium">
        <a href="#" class="hover:text-blue-600 transition">Home</a>
        <a href="#" class="hover:text-blue-600 transition">Products</a>
        <a href="#" class="hover:text-blue-600 transition">Deals</a>
        <a href="#" class="hover:text-blue-600 transition">Contact</a>
      </nav>
      <button class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition">Cart (0)</button>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="relative w-full h-[70vh] bg-cover bg-center flex items-center justify-center text-center text-white" 
    style="background-image: url('https://images.unsplash.com/photo-1517336714731-489689fd1ca8?auto=format&fit=crop&w=1500&q=80');">
    <div class="absolute inset-0 bg-gradient-to-r from-black/70 to-blue-800/40"></div>
    <div class="relative z-10 px-6">
      <h2 class="text-4xl md:text-6xl font-bold mb-4">Upgrade Your Tech Life</h2>
      <p class="text-lg md:text-2xl mb-6">Find the latest electronics at unbeatable prices!</p>
      <a href="#" class="bg-white text-blue-600 px-6 py-3 font-semibold rounded-lg hover:bg-gray-100 transition">Shop Now</a>
    </div>
  </section>

  <!-- Products Section -->
  <section class="max-w-7xl mx-auto py-20 px-6">
    <h3 class="text-3xl md:text-4xl font-bold mb-12 text-center text-gray-800">🔥 Featured Electronics</h3>

    <div class="grid sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-10">

      <!-- Product Card 1 -->
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden hover:-translate-y-2 hover:shadow-2xl transition-all">
        <img src="https://images.unsplash.com/photo-1517336714731-489689fd1ca8?auto=format&fit=crop&w=600&q=80" class="w-full h-52 object-cover" alt="Laptop">
        <div class="p-5 text-center">
          <h4 class="text-xl font-semibold mb-2">Gaming Laptop</h4>
          <p class="text-gray-600 mb-3">₹79,999</p>
          <button class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition">Add to Cart</button>
        </div>
      </div>

      <!-- Product Card 2 -->
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden hover:-translate-y-2 hover:shadow-2xl transition-all">
        <img src="https://images.unsplash.com/photo-1510552776732-13bbe512e6a0?auto=format&fit=crop&w=600&q=80" class="w-full h-52 object-cover" alt="Smartphone">
        <div class="p-5 text-center">
          <h4 class="text-xl font-semibold mb-2">Smartphone Pro X</h4>
          <p class="text-gray-600 mb-3">₹59,999</p>
          <button class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition">Add to Cart</button>
        </div>
      </div>

      <!-- Product Card 3 -->
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden hover:-translate-y-2 hover:shadow-2xl transition-all">
        <img src="https://images.unsplash.com/photo-1580894908361-967195033215?auto=format&fit=crop&w=600&q=80" class="w-full h-52 object-cover" alt="Headphones">
        <div class="p-5 text-center">
          <h4 class="text-xl font-semibold mb-2">Noise Cancelling Headphones</h4>
          <p class="text-gray-600 mb-3">₹9,499</p>
          <button class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition">Add to Cart</button>
        </div>
      </div>

      <!-- Product Card 4 -->
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden hover:-translate-y-2 hover:shadow-2xl transition-all">
        <img src="https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f?auto=format&fit=crop&w=600&q=80" class="w-full h-52 object-cover" alt="Camera">
        <div class="p-5 text-center">
          <h4 class="text-xl font-semibold mb-2">4K Action Camera</h4>
          <p class="text-gray-600 mb-3">₹14,999</p>
          <button class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition">Add to Cart</button>
        </div>
      </div>

      <!-- Product Card 5 -->
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden hover:-translate-y-2 hover:shadow-2xl transition-all">
        <img src="https://images.unsplash.com/photo-1589571894960-20bbe2828d0a?auto=format&fit=crop&w=600&q=80" class="w-full h-52 object-cover" alt="Tablet">
        <div class="p-5 text-center">
          <h4 class="text-xl font-semibold mb-2">Tablet Max 10</h4>
          <p class="text-gray-600 mb-3">₹32,499</p>
          <button class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition">Add to Cart</button>
        </div>
      </div>

      <!-- Product Card 6 -->
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden hover:-translate-y-2 hover:shadow-2xl transition-all">
        <img src="https://images.unsplash.com/photo-1580894894514-cf8b6e4b6b02?auto=format&fit=crop&w=600&q=80" class="w-full h-52 object-cover" alt="Smartwatch">
        <div class="p-5 text-center">
          <h4 class="text-xl font-semibold mb-2">Smart Watch Elite</h4>
          <p class="text-gray-600 mb-3">₹8,999</p>
          <button class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition">Add to Cart</button>
        </div>
      </div>

      <!-- Product Card 7 -->
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden hover:-translate-y-2 hover:shadow-2xl transition-all">
        <img src="https://images.unsplash.com/photo-1561154464-82e9adf32764?auto=format&fit=crop&w=600&q=80" class="w-full h-52 object-cover" alt="Speaker">
        <div class="p-5 text-center">
          <h4 class="text-xl font-semibold mb-2">Bluetooth Speaker</h4>
          <p class="text-gray-600 mb-3">₹3,499</p>
          <button class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition">Add to Cart</button>
        </div>
      </div>

      <!-- Product Card 8 -->
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden hover:-translate-y-2 hover:shadow-2xl transition-all">
        <img src="https://images.unsplash.com/photo-1598327105666-5b89351aff97?auto=format&fit=crop&w=600&q=80" class="w-full h-52 object-cover" alt="Gaming Console">
        <div class="p-5 text-center">
          <h4 class="text-xl font-semibold mb-2">Gaming Console</h4>
          <p class="text-gray-600 mb-3">₹49,999</p>
          <button class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition">Add to Cart</button>
        </div>
      </div>

    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-gray-900 text-gray-400 py-8 mt-20">
    <div class="max-w-6xl mx-auto text-center">
      <p>&copy; 2025 TechZone. All rights reserved.</p>
      <p class="text-sm mt-2">Made with ❤ by Kumar</p>
    </div>
  </footer>

</body>
</html>
https://drive.google.com/file/d/1LbgXhIUfZy13dd1ulr9oArflaJuAP3Ey/view?usp=drive_link
