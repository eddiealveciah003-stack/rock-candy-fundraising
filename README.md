<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Rock Candy Stars – Sweetness with Purpose</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');
    body { font-family: 'Poppins', sans-serif; background: linear-gradient(135deg, #fff5f5 0%, #f0f9ff 100%); }
    .candy-gradient { background: linear-gradient(135deg, #ff6b6b 0%, #4ecdc4 25%, #45b7d1 50%, #96ceb4 75%, #ffeaa7 100%); }
    .donation-card:hover { transform: translateY(-5px); box-shadow: 0 20px 25px -5px rgba(0,0,0,.1), 0 10px 10px -5px rgba(0,0,0,.04);}
    .print-section { display:none; }
    @media print {
      .no-print { display:none; }
      .print-section { display:block; }
      body { background:white !important; }
    }
  </style>
</head>
<body class="min-h-screen">
  <!-- Header -->
  <header class="bg-white shadow-lg">
    <div class="container mx-auto px-4 py-6">
      <div class="flex flex-col md:flex-row justify-between items-center">
        <div class="flex items-center space-x-4">
          <div class="w-12 h-12 candy-gradient rounded-full overflow-hidden flex items-center justify-center">
  <img src="https://i.imgur.com/2h0njku.png" alt="Rock Candy Stars Logo" class="w-10 h-10 object-contain" onerror="this.outerHTML='<i class=\'fas fa-star text-white text-xl\'></i>'" />
</div>

          <h1 class="text-2xl font-bold text-gray-800">Rock Candy Stars</h1>
        </div>
        <nav class="mt-4 md:mt-0">
          <ul class="flex space-x-6">
            <li><a href="#about" class="text-gray-600 hover:text-blue-500 transition">About</a></li>
            <li><a href="#donate" class="text-gray-600 hover:text-blue-500 transition">Donate</a></li>
            <li><a href="#contact" class="text-gray-600 hover:text-blue-500 transition">Contact</a></li>
          </ul>
        </nav>
      </div>
    </div>
  </header>

  <!-- Hero -->
  <section class="py-16 px-4">
    <div class="container mx-auto text-center">
      <div class="max-w-4xl mx-auto">
        <h2 class="text-4xl md:text-5xl font-bold text-gray-800 mb-6">
          Help Us Create <span class="text-blue-500">Sweet</span> Opportunities
        </h2>
        <p class="text-xl text-gray-600 mb-8">
          Supporting youth entrepreneurship and bringing joy through handmade rock candy in Kenya
        </p>
        <div class="bg-white rounded-2xl shadow-xl p-8 mb-8 relative">
  <!-- Carousel Wrapper -->
  <div id="candy-carousel" class="overflow-x-auto flex space-x-4 pb-4 scrollbar-hide scroll-smooth">
    <img src="https://i.imgur.com/VYParI8.jpeg" alt="Rock Candy 1" class="w-64 h-40 object-cover rounded-lg shadow-md flex-shrink-0 hover:scale-105 transition-transform duration-300"/>
    <img src="https://i.imgur.com/QOVrvGn.jpeg" alt="Rock Candy 2" class="w-64 h-40 object-cover rounded-lg shadow-md flex-shrink-0 hover:scale-105 transition-transform duration-300"/>
    <img src="https://i.imgur.com/2M6BXqv.jpeg" alt="Rock Candy 3" class="w-64 h-40 object-cover rounded-lg shadow-md flex-shrink-0 hover:scale-105 transition-transform duration-300"/>
    <img src="https://i.imgur.com/OshD5Ga.jpeg" alt="Rock Candy 4" class="w-64 h-40 object-cover rounded-lg shadow-md flex-shrink-0 hover:scale-105 transition-transform duration-300"/>
    <img src="https://i.imgur.com/ibZAtfi.jpeg" alt="Rock Candy 5" class="w-64 h-40 object-cover rounded-lg shadow-md flex-shrink-0 hover:scale-105 transition-transform duration-300"/>
  </div>

  <!-- Left Button -->
<button onclick="scrollCarousel(-1)" 
  class="absolute left-2 top-1/2 transform -translate-y-1/2 
         bg-gradient-to-r from-pink-400 to-red-400 text-white 
         shadow-xl rounded-full p-4 hover:scale-110 transition">
  <i class="fas fa-chevron-left"></i>
</button>

<!-- Right Button -->
<button onclick="scrollCarousel(1)" 
  class="absolute right-2 top-1/2 transform -translate-y-1/2 
         bg-gradient-to-r from-blue-400 to-green-400 text-white 
         shadow-xl rounded-full p-4 hover:scale-110 transition">
  <i class="fas fa-chevron-right"></i>
</button>


  <p class="text-lg text-gray-700 mt-6">
    "Rock Candy Stars is the vision of <b>Edwin Chege</b> & <b>Lucy Njambi</b> — a youth-led candy brand creating jobs and smiles across schools and events in Kenya."
  </p>
</div>

<style>
  /* Hide ugly scrollbars but keep scroll functionality */
  .scrollbar-hide::-webkit-scrollbar {
    display: none;
  }
  .scrollbar-hide {
    -ms-overflow-style: none;
    scrollbar-width: none;
  }
</style>

<script>
  const carousel = document.getElementById('candy-carousel');
  const scrollAmount = 280; // adjust based on image width

  function scrollCarousel(direction) {
    carousel.scrollBy({ left: direction * scrollAmount, behavior: 'smooth' });
  }

  // Auto-scroll every 3 seconds
  setInterval(() => {
    if (carousel.scrollLeft + carousel.clientWidth >= carousel.scrollWidth) {
      // If at the end, reset to start
      carousel.scrollTo({ left: 0, behavior: 'smooth' });
    } else {
      // Otherwise, scroll right
      scrollCarousel(1);
    }
  }, 3000);
</script>



      </div>
    </div>
  </section>

  <!-- About -->
  <section id="about" class="py-16 bg-white">
    <div class="container mx-auto px-4">
      <!-- Funding Goal -->
<div class="mb-10 text-center">
  <div class="inline-block bg-gradient-to-r from-yellow-200 via-yellow-300 to-yellow-200 
              text-yellow-900 px-6 py-3 rounded-full text-xl md:text-3xl font-extrabold 
              shadow-xl animate-pulse relative overflow-hidden">
    ✨ Funding Goal: <span class="font-bold">Ksh 124,500</span> ✨
    
    <!-- Sparkle Effect -->
    <span class="absolute inset-0 pointer-events-none">
      <span class="absolute top-0 left-1/4 w-2 h-2 bg-white rounded-full animate-ping"></span>
      <span class="absolute bottom-1/3 right-1/4 w-2 h-2 bg-white rounded-full animate-ping delay-150"></span>
      <span class="absolute top-1/2 right-1/3 w-2 h-2 bg-white rounded-full animate-ping delay-300"></span>
    </span>
  </div>
</div>

      <h2 class="text-3xl font-bold text-center text-gray-800 mb-12">Our Sweet Vision</h2>
      <div class="grid md:grid-cols-2 gap-12 mb-16">
        <div>
          <h3 class="text-2xl font-semibold text-blue-500 mb-4">Objectives</h3>
          <ul class="space-y-3 text-gray-700">
            <li class="flex items-start"><i class="fas fa-check-circle text-green-500 mt-1 mr-3"></i> Pilot a mini-factory (~380 sticks/week) and scale to large batches.</li>
            <li class="flex items-start"><i class="fas fa-check-circle text-green-500 mt-1 mr-3"></i> Create employment opportunities for local youth.</li>
            <li class="flex items-start"><i class="fas fa-check-circle text-green-500 mt-1 mr-3"></i> Support community services and wildlife conservation.</li>
            <li class="flex items-start"><i class="fas fa-check-circle text-green-500 mt-1 mr-3"></i> Bring joy to schools and community events.</li>
          </ul>
        </div>
        <div>
          <h3 class="text-2xl font-semibold text-blue-500 mb-4">Essential Materials</h3>
          <div class="bg-gray-50 rounded-lg p-6">
            <div class="grid grid-cols-2 gap-4 text-sm">
              <div>• 500ml Tumblers</div>
              <div>• 20cm Skewers</div>
              <div>• Food Colorants & Flavors</div>
              <div>• Sugar & Water</div>
              <div>• Cooking Equipment</div>
              <div>• Packaging Materials</div>
              <div>• Sanitary Equipment</div>
              <div>• Storage Solutions</div>
            </div>
          </div>
        </div>
      </div>

      <div class="bg-blue-50 rounded-2xl p-8">
  <h3 class="text-3xl font-extrabold text-blue-600 mb-8 text-center">💎 Investment Breakdown</h3>

  <!-- Slider container -->
  <div id="investmentCarousel" class="relative w-full overflow-hidden h-52">

    <!-- Slide 1 -->
    <div class="investment-slide opacity-0 transition-opacity duration-700 ease-in-out absolute inset-0 flex flex-col items-center justify-center p-6 bg-gradient-to-r from-pink-100 to-pink-200 rounded-xl shadow-xl">
      <i class="fas fa-lightbulb text-yellow-500 text-4xl mb-3"></i>
      <div class="text-2xl font-bold text-gray-800 mb-2">Ksh 75K–225K</div>
      <p class="text-sm text-gray-700">Development & Customization</p>
    </div>

    <!-- Slide 2 -->
    <div class="investment-slide opacity-0 transition-opacity duration-700 ease-in-out absolute inset-0 flex flex-col items-center justify-center p-6 bg-gradient-to-r from-green-100 to-green-200 rounded-xl shadow-xl">
      <i class="fas fa-cogs text-green-600 text-4xl mb-3"></i>
      <div class="text-2xl font-bold text-gray-800 mb-2">Ksh 38K–200K</div>
      <p class="text-sm text-gray-700">Hardware & Equipment</p>
    </div>

    <!-- Slide 3 -->
    <div class="investment-slide opacity-0 transition-opacity duration-700 ease-in-out absolute inset-0 flex flex-col items-center justify-center p-6 bg-gradient-to-r from-blue-100 to-blue-200 rounded-xl shadow-xl">
      <i class="fas fa-chalkboard-teacher text-blue-600 text-4xl mb-3"></i>
      <div class="text-2xl font-bold text-gray-800 mb-2">Ksh 15K–38K</div>
      <p class="text-sm text-gray-700">Installation & Training</p>
    </div>

    <!-- Slide 4 -->
    <div class="investment-slide opacity-0 transition-opacity duration-700 ease-in-out absolute inset-0 flex flex-col items-center justify-center p-6 bg-gradient-to-r from-purple-100 to-purple-200 rounded-xl shadow-xl">
      <i class="fas fa-tools text-purple-600 text-4xl mb-3"></i>
      <div class="text-2xl font-bold text-gray-800 mb-2">Ksh 15K–38K</div>
      <p class="text-sm text-gray-700">Annual Maintenance</p>
    </div>

    <!-- Navigation buttons -->
    <button id="prevSlide" 
            class="absolute top-1/2 left-2 -translate-y-1/2 bg-blue-500 text-white p-3 rounded-full shadow-lg hover:bg-blue-600 transition">
      ❮
    </button>
    <button id="nextSlide" 
            class="absolute top-1/2 right-2 -translate-y-1/2 bg-blue-500 text-white p-3 rounded-full shadow-lg hover:bg-blue-600 transition">
      ❯
    </button>
  </div>

  <!-- Dot indicators -->
  <div class="flex justify-center mt-6 space-x-2">
    <span class="dot w-3 h-3 bg-gray-300 rounded-full cursor-pointer"></span>
    <span class="dot w-3 h-3 bg-gray-300 rounded-full cursor-pointer"></span>
    <span class="dot w-3 h-3 bg-gray-300 rounded-full cursor-pointer"></span>
    <span class="dot w-3 h-3 bg-gray-300 rounded-full cursor-pointer"></span>
  </div>
</div>

<script>
  // Investment Breakdown Carousel
  document.addEventListener("DOMContentLoaded", () => {
    const slides = document.querySelectorAll(".investment-slide");
    const dots = document.querySelectorAll(".dot");
    let currentIndex = 0;
    let interval;

    function showSlide(index) {
      slides.forEach((slide, i) => {
        slide.classList.add("opacity-0");
        slide.classList.remove("opacity-100", "z-10");
        dots[i].classList.remove("bg-blue-500");
        dots[i].classList.add("bg-gray-300");
      });

      slides[index].classList.remove("opacity-0");
      slides[index].classList.add("opacity-100", "z-10");
      dots[index].classList.add("bg-blue-500");
      dots[index].classList.remove("bg-gray-300");
    }

    function nextSlide() {
      currentIndex = (currentIndex + 1) % slides.length;
      showSlide(currentIndex);
    }

    function prevSlide() {
      currentIndex = (currentIndex - 1 + slides.length) % slides.length;
      showSlide(currentIndex);
    }

    function startAutoPlay() {
      interval = setInterval(nextSlide, 5000); // autoplay every 5s
    }

    function resetAutoPlay() {
      clearInterval(interval);
      startAutoPlay();
    }

    document.getElementById("nextSlide").addEventListener("click", () => {
      nextSlide();
      resetAutoPlay();
    });

    document.getElementById("prevSlide").addEventListener("click", () => {
      prevSlide();
      resetAutoPlay();
    });

    dots.forEach((dot, index) => {
      dot.addEventListener("click", () => {
        currentIndex = index;
        showSlide(currentIndex);
        resetAutoPlay();
      });
    });

    showSlide(currentIndex);
    startAutoPlay();
  });
</script>


  <!-- Donate -->
  <section id="donate" class="py-16 bg-gray-50">
    <div class="container mx-auto px-4">
      <h2 class="text-3xl font-bold text-center text-gray-800 mb-2">Make a Sweet Difference</h2>
      <p class="text-center text-gray-600 mb-10">Primary method: <b>KCB Paybill 522522</b> → <b>Acc: 5173352010315815 (Lucy Njambi)</b></p>

      <div class="flex items-center justify-center mb-10">
        <div class="bg-white rounded-xl shadow p-4 mx-2">
          <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAcIAAAHCAQAAAABUY/ToAAADjklEQVR4nO2cTW7jOBBGX40EZEkBfQAfRb7BHCnIkfoG0lFyA2kZQMbXCxZJ2Z6eAXrasJKuWgiInAdRwIdi/Ykmfs3mv34RhCCDDDLIIIMMMsjjkebWw2zNemDtsTNg57XcPj95tUEekhwlSQvY6wLS0kkTYOe0AWsP0EmSdE0+Y7VBHpJci3+ZB2A+ba6mNzMDLgaA+6bf9Mwgvyg5SmJccDWRNphPui8BHGK1QR6Q1MTFmIeLQfqwcu+hzwzyc5Nla0oCVmA++x0BsnHJl3bv/z8zyK9Fuobm7HE6bFy+bTa+v8jG7982WOulBEVPXG2QRySzhnb+ZT59WL6QNnxDSxu69kKf7T2DfBxJTtc9t++yTDQBmpKkiU6akgR4vp8z/OlzvWeQjyOLItIGozYvDamUi3I4PWoDksS4dC640FCQxVxDdNnTQHE87oLospqywlxroaEgd1b8kJTDnilVqSzl11q2lrTFXhbkje38UNuoPDLqJKltcq6h8ENBXluJqbdSoi6iyX5oSht7IVULDQVZzNuoqXgfj583oMVDWVIlZAo/FOSVtbyseJianC3Q9rfSSOvCDwV5Y76XZdF0KpG0J/NZSJQQmzoAEhoKslrTkG9jQEnrqX/WkmNS7GVB3theQwu7abTmgnYZvaLGGOSdeUzdKou5PlS2sfEmRor6UJB3VvKyrU7A7qtCXp3G97eIqYP8GZkFMp9qo37t0Vude3U1feymYj/newb5CDLLxEiXHjAEnQzIk0TM1gnWAVgHNJ+EjdOzVhvkcckWKzO+2350aFzAzqUZa+cjrDbIY5E1pi4bWrZUhvBv8v3Iy4L8OdnJXmtDVe+9l6jnoZUcWxPk6asN8nhkdjermd6Gi5mdSjaWO/j5G8WL2Tli6iDvrPXtvQi9UOc8WvGx25UhI7cP8spK+r4O2Pjeb2IFIwnmvxd20fU8EN91BPlPpmsrDY+t/rqfgN0NEYUfCrJYy8toDQ9vafj0ousq5oeC/DeydloZlxI1z/Yiy6WhtM/LvKH/Kd8zyAeS7dwP6/PxHvaqqpfVDyaC1SIvC/I/SJ+illxX6cP0NpSUbGrF6kOsNsgDkOwj6atPgMifm6Xa1W/hUcRDQe7s7tyPUWCkxfsfcOkFF2z8PuT/s+etNsgDk/kUxsFPZtRUwyPWF/lpVoDf+z3PDPKLkBZnnAcZZJBBBhlkkH84+QO56Uk9SSz6xgAAAABJRU5ErkJggg==" alt="KCB Paybill QR" class="w-40 h-40 object-contain mx-auto"/>
          <p class="text-center text-sm text-gray-600 mt-2">KCB Paybill QR</p>
        </div>
        <div class="bg-white rounded-xl shadow p-4 mx-2">
          <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAXIAAAFyAQAAAADAX2ykAAACdklEQVR4nO2bW2rjQBBFT0035FOCLKi1g9myeilZgEH6DEjc+ehuR8k8PAFFIw1VH7ZkHcyForpetonPWP72KRycd95555133vnf8VYtQu5Xs2Gut+3KzIYD9Ti/Fx/LWxoB5mcsTSvKfVhgfkbMYQHAjtHj/Nfwc4vQbE+C7tWAtTi1BPaxepz/Sj5NQeT+NHqc34uXJrDhy77f+WP5dvB2AmYAVhOAQU292xHI2fQ7/1d8NjOzHmwgyIY5QprABtZSPh+rx/md+BK/mwjNfYAaxK+m99F7Pv3OPzBJEkmSNAVBJ0laAIKAII2N03g2/c4/sOJfugWSFjR2727vnnb/XpKvcfneje1ZEGmCFtPu36vyZvYkkhbIFtHYLaVT+kd6nN+Lj2+XyqVIrv0R9/mVYI11hHk2/c4/sG19Jank323q5Z6J/Xy+LJ/blgjm2uvaUNLx0mbSR+pxfn++RvIE1NZoNRvmiEZW3w9ek9/Wz2kKm5Oa0vp2rTFOfj5fkC/1lUGQ0b1aK7JKVWWkaY2ksWXi0+l3/s923y9MKFtQ2yqs0ehuKPeTjLk/So/z+/KbrFsP6bdx1hREmmqR5fXzJfm7f9useVtkNUuef6/N14GVFmwANEKN5LQZVx6nx/m9+Ht9BUBYlPtbFN0SlftbhPl5gW5pa8Kz6Xf+gX3YD9Zc265aOvb9wsX5t99P9u2FOZbBFuklUp6eVr/zv7b480dBVpYM3RKVv9+iwPvf/4vvFsz6emMDq5Wa6yr6nf/Ad1L1IKCRINJLC+5sT7LhUD3O78O33+cUC5tOuDwdeRtyeH11Pd78/93OO++88847fzj/A9kTpyqksXxoAAAAAElFTkSuQmCC" alt="M-Pesa QR" class="w-40 h-40 object-contain mx-auto"/>
          <p class="text-center text-sm text-gray-600 mt-2">M-Pesa Number QR</p>
        </div>
      </div>

      <div class="grid md:grid-cols-3 gap-8 mb-12">
        <div class="bg-white rounded-xl shadow-lg p-6 donation-card transition duration-300">
          <div class="text-center mb-6">
            <div class="w-16 h-16 bg-yellow-100 rounded-full flex items-center justify-center mx-auto mb-4">
              <i class="fas fa-candy-cane text-yellow-500 text-2xl"></i>
            </div>
            <h3 class="text-xl font-semibold text-gray-800">Starter Kit</h3>
            <div class="text-2xl font-bold text-blue-500 mt-2">Ksh 5,000</div>
          </div>
          <ul class="space-y-2 text-gray-600">
            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-2"></i> 100 Tumblers & Skewers</li>
            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-2"></i> Basic Colorants</li>
            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-2"></i> Starter Sugar Supply</li>
          </ul>
          <button class="w-full bg-blue-500 text-white py-3 rounded-lg mt-6 hover:bg-blue-600 transition"
            onclick="showPay()">
            Donate Now
          </button>
        </div>

        <div class="bg-white rounded-xl shadow-lg p-6 donation-card transition duration-300 border-2 border-blue-500 transform scale-105">
          <div class="text-center mb-6">
            <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-4">
              <i class="fas fa-industry text-blue-500 text-2xl"></i>
            </div>
            <h3 class="text-xl font-semibold text-gray-800">Production Pack</h3>
            <div class="text-2xl font-bold text-blue-500 mt-2">Ksh 25,000</div>
          </div>
          <ul class="space-y-2 text-gray-600">
            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-2"></i> Complete Cooking Setup</li>
            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-2"></i> Full Color & Flavor Kit</li>
            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-2"></i> Packaging Materials</li>
            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-2"></i> Training Session</li>
          </ul>
          <button class="w-full bg-blue-500 text-white py-3 rounded-lg mt-6 hover:bg-blue-600 transition"
            onclick="showPay()">
            Donate Now
          </button>
        </div>

        <div class="bg-white rounded-xl shadow-lg p-6 donation-card transition duration-300">
          <div class="text-center mb-6">
            <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
              <i class="fas fa-building text-green-500 text-2xl"></i>
            </div>
            <h3 class="text-xl font-semibold text-gray-800">Factory Sponsor</h3>
            <div class="text-2xl font-bold text-blue-500 mt-2">Ksh 100,000</div>
          </div>
          <ul class="space-y-2 text-gray-600">
            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-2"></i> Complete Room Setup</li>
            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-2"></i> All Equipment & Materials</li>
            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-2"></i> 6 Months Operation</li>
            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-2"></i> Naming Rights</li>
          </ul>
          <button class="w-full bg-blue-500 text-white py-3 rounded-lg mt-6 hover:bg-blue-600 transition"
            onclick="showPay()">
            Donate Now
          </button>
        </div>
      </div>

      <div class="text-center">
        <p class="text-gray-600 mb-4">Prefer to donate a custom amount?</p>
        <div class="max-w-md mx-auto">
          <div class="flex">
            <input id="amount" type="number" placeholder="Enter amount (Ksh)" class="flex-1 px-4 py-3 border border-gray-300 rounded-l-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
            <button onclick="showPay()" class="bg-blue-500 text-white px-6 py-3 rounded-r-lg hover:bg-blue-600 transition">
              Donate
            </button>
          </div>
        </div>

        <div class="flex items-center">
  <div class="w-10 h-10 bg-blue-100 rounded-full flex items-center justify-center mr-4"><i class="fas fa-phone text-blue-500"></i></div>
  <div>
    <p class="font-semibold">Phone</p>
    <p class="text-gray-600">+254 769 869 330 (Edwin) </p>
    <p class="text-gray-600">+254 704 834 554 (Lucy)</p> <!-- New phone number added here -->
  </div>
</div>

    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="py-16 bg-white">
    <div class="container mx-auto px-4">
      <h2 class="text-3xl font-bold text-center text-gray-800 mb-12">Get Involved</h2>
      <div class="grid md:grid-cols-2 gap-12">
        <div>
          <h3 class="text-xl font-semibold text-gray-800 mb-6">Contact Information</h3>
          <div class="space-y-4">
            <div class="flex items-center">
              <div class="w-10 h-10 bg-blue-100 rounded-full flex items-center justify-center mr-4"><i class="fas fa-user text-blue-500"></i></div>
              <div><p class="font-semibold">Edwin Chege & Lucy Njambi</p><p class="text-gray-600">Founders</p></div>
            </div>
            <div class="flex items-center">
              <div class="w-10 h-10 bg-blue-100 rounded-full flex items-center justify-center mr-4"><i class="fas fa-envelope text-blue-500"></i></div>
              <div><p class="font-semibold">Email</p><p class="text-gray-600">contact.candyrockstars003@gmail.com</p></div>
            </div>
            <div class="flex items-center">
              <div class="w-10 h-10 bg-blue-100 rounded-full flex items-center justify-center mr-4"><i class="fas fa-phone text-blue-500"></i></div>
              <div><p class="font-semibold">Phone</p><p class="text-gray-600">+254 769 869 330</p></div>
            </div>
            <div class="flex items-center">
              <div class="w-10 h-10 bg-blue-100 rounded-full flex items-center justify-center mr-4"><i class="fas fa-map-marker-alt text-blue-500"></i></div>
              <div><p class="font-semibold">Location</p><p class="text-gray-600">Naivasha, Kenya</p></div>
            </div>
          </div>
        </div>

        <div>
          <h3 class="text-xl font-semibold text-gray-800 mb-6">Send us a Message</h3>
          <form id="contactForm" action="https://formspree.io/f/mdklokyv" method="POST" class="space-y-4">
  <input type="text" name="name" placeholder="Your Name" class="w-full px-4 py-3 border rounded-lg" required>
  <input type="email" name="_replyto" placeholder="Your Email" class="w-full px-4 py-3 border rounded-lg" required>
  <textarea name="message" rows="4" placeholder="Your Message" class="w-full px-4 py-3 border rounded-lg" required></textarea>

  <!-- WhatsApp redirect -->
  <input type="hidden" name="_next" value="https://wa.me/254769869330?text=Hello%20Rock%20Candy%20Stars,%20I’d%20like%20to%20support%20your%20project!">

  <button type="submit" class="w-full bg-blue-500 text-white py-3 rounded-lg hover:bg-blue-600 transition">
    Send Message
  </button>
</form>

<!-- Stylish Thank You Modal -->
<div id="thankYouModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center hidden">
  <div class="bg-white rounded-2xl p-8 text-center shadow-xl w-96">
    <h2 class="text-2xl font-bold text-blue-600 mb-4">🍭 Every Shilling Counts!</h2>
    <p class="text-gray-700 mb-6">Thank you for supporting <b>Rock Candy Stars</b>.  
    Your message has been received, and we’ll reach out soon.</p>
    <button onclick="closeModal()" class="px-6 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition">
      Continue
    </button>
  </div>
</div>

<script>
  const form = document.getElementById("contactForm");
  const modal = document.getElementById("thankYouModal");

  form.addEventListener("submit", function (e) {
    e.preventDefault();
    const formData = new FormData(form);

    fetch(form.action, {
      method: "POST",
      body: formData,
      headers: { 'Accept': 'application/json' }
    }).then(response => {
      // Show modal
      modal.classList.remove("hidden");

      // Redirect after 3s
      setTimeout(() => {
        window.location.href = "https://wa.me/254769869330?text=Hello%20Rock%20Candy%20Stars,%20I’d%20like%20to%20support%20your%20project!";
      }, 3000);

      // Fallback for desktop if WhatsApp doesn’t open
      setTimeout(() => {
        if (!navigator.userAgent.match(/Android|iPhone|iPad|iPod/i)) {
          window.location.href = "https://facebook.com/your-rockcandy-page"; // replace with your FB link
        }
      }, 6000);
    }).catch(() => {
      alert("Oops! Something went wrong. Please try again.");
    });
  });

  function closeModal() {
    modal.classList.add("hidden");
  }
</script>


  <!-- Footer -->
<footer class="bg-gray-800 text-white py-12 no-print">
  <div class="container mx-auto px-4">
    <div class="text-center">
      <h3 class="text-2xl font-bold mb-4">Spread the Sweetness</h3>
      <p class="text-gray-300 mb-6">Help us reach more potential supporters by sharing our campaign</p>
      <div class="flex justify-center space-x-4 mb-8">
        <a href="#" class="w-10 h-10 bg-blue-500 rounded-full flex items-center justify-center hover:bg-blue-600 transition">
          <i class="fab fa-facebook-f"></i>
        </a>
        <a href="#" class="w-10 h-10 bg-blue-400 rounded-full flex items-center justify-center hover:bg-blue-500 transition">
          <i class="fab fa-twitter"></i>
        </a>
        <a href="#" class="w-10 h-10 bg-pink-500 rounded-full flex items-center justify-center hover:bg-pink-600 transition">
          <i class="fab fa-instagram"></i>
        </a>
        <a href="#" class="w-10 h-10 bg-green-500 rounded-full flex items-center justify-center hover:bg-green-600 transition">
          <i class="fab fa-whatsapp"></i>
        </a>
      </div>
      <p class="text-gray-400">© 2025 Rock Candy Stars. All rights reserved.</p>
    </div>
  </div>
</footer>




 <!-- Printable Flyer Section -->
  <div class="print-section">
    <div class="p-8">
      <div class="text-center mb-6">
        <h1 class="text-3xl font-bold text-gray-800 mb-1">Rock Candy Stars</h1>
        <h2 class="text-lg text-blue-500">Sweetness with Purpose — Donation Summary</h2>
      </div>

      <div class="grid grid-cols-2 gap-6 mb-4">
        <div>
          <h3 class="text-lg font-semibold text-gray-800 mb-2">What is Rock Candy?</h3>
          <p class="text-sm text-gray-700">A colorful crystalline sweet made by crystallizing sugar on sticks — loved by children for its vibrant look, fun flavors, and affordability.</p>
        </div>
        <div>
          <h3 class="text-lg font-semibold text-gray-800 mb-2">Our Plan</h3>
          <p class="text-sm text-gray-700">Pilot a mini-factory (~380 sticks/week), then scale to large batches. Create jobs for youth, supply schools & events, and support community programs.</p>
        </div>
      </div>

      <div class="grid grid-cols-2 gap-6 mb-4">
        <div>
          <h3 class="text-lg font-semibold text-gray-800 mb-2">Essential Materials</h3>
          <p class="text-sm text-gray-700">Tumblers, skewers, sugar, flavors & colors, packaging, cooking equipment, hygiene & storage tools.</p>
        </div>
        <div>
          <h3 class="text-lg font-semibold text-gray-800 mb-2">Key Benefits</h3>
          <p class="text-sm text-gray-700">Youth jobs • Joy for schools • Community causes • First artisanal rock candy in Kenya.</p>
        </div>
      </div>

      <div class="bg-yellow-100 border border-yellow-300 rounded-lg p-4 mb-4">
        <p class="text-base text-yellow-800 font-semibold">Funding Goal: Ksh 124,500</p>
      </div>
      </div>

      <div class="grid grid-cols-2 gap-6 items-center">
        <div class="text-sm">
          <h3 class="text-lg font-semibold text-gray-800 mb-2">How to Donate</h3>
          <p><b>KCB Paybill:</b> 522522</p>
          <p><b>Account:</b> 5173352010315815 (Lucy Njambi)</p>
          <p><b>M-Pesa:</b> +254 769 869 330</p>
          <p class="mt-2 text-gray-600">Please include your name so we can thank you!</p>
        </div>
        <div class="flex justify-center space-x-6">
          <div class="text-center">
            <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAcIAAAHCAQAAAABUY/ToAAADjklEQVR4nO2cTW7jOBBGX40EZEkBfQAfRb7BHCnIkfoG0lFyA2kZQMbXCxZJ2Z6eAXrasJKuWgiInAdRwIdi/Ykmfs3mv34RhCCDDDLIIIMMMsjjkebWw2zNemDtsTNg57XcPj95tUEekhwlSQvY6wLS0kkTYOe0AWsP0EmSdE0+Y7VBHpJci3+ZB2A+ba6mNzMDLgaA+6bf9Mwgvyg5SmJccDWRNphPui8BHGK1QR6Q1MTFmIeLQfqwcu+hzwzyc5Nla0oCVmA++x0BsnHJl3bv/z8zyK9Fuobm7HE6bFy+bTa+v8jG7982WOulBEVPXG2QRySzhnb+ZT59WL6QNnxDSxu69kKf7T2DfBxJTtc9t++yTDQBmpKkiU6akgR4vp8z/OlzvWeQjyOLItIGozYvDamUi3I4PWoDksS4dC640FCQxVxDdNnTQHE87oLospqywlxroaEgd1b8kJTDnilVqSzl11q2lrTFXhbkje38UNuoPDLqJKltcq6h8ENBXluJqbdSoi6iyX5oSht7IVULDQVZzNuoqXgfj583oMVDWVIlZAo/FOSVtbyseJianC3Q9rfSSOvCDwV5Y76XZdF0KpG0J/NZSJQQmzoAEhoKslrTkG9jQEnrqX/WkmNS7GVB3theQwu7abTmgnYZvaLGGOSdeUzdKou5PlS2sfEmRor6UJB3VvKyrU7A7qtCXp3G97eIqYP8GZkFMp9qo37t0Vude3U1feymYj/newb5CDLLxEiXHjAEnQzIk0TM1gnWAVgHNJ+EjdOzVhvkcckWKzO+2350aFzAzqUZa+cjrDbIY5E1pi4bWrZUhvBv8v3Iy4L8OdnJXmtDVe+9l6jnoZUcWxPk6asN8nhkdjermd6Gi5mdSjaWO/j5G8WL2Tli6iDvrPXtvQi9UOc8WvGx25UhI7cP8spK+r4O2Pjeb2IFIwnmvxd20fU8EN91BPlPpmsrDY+t/rqfgN0NEYUfCrJYy8toDQ9vafj0ousq5oeC/DeydloZlxI1z/Yiy6WhtM/LvKH/Kd8zyAeS7dwP6/PxHvaqqpfVDyaC1SIvC/I/SJ+illxX6cP0NpSUbGrF6kOsNsgDkOwj6atPgMifm6Xa1W/hUcRDQe7s7tyPUWCkxfsfcOkFF2z8PuT/s+etNsgDk/kUxsFPZtRUwyPWF/lpVoDf+z3PDPKLkBZnnAcZZJBBBhlkkH84+QO56Uk9SSz6xgAAAABJRU5ErkJggg==" class="w-28 h-28 mx-auto"/>
            <p class="text-xs text-gray-600 mt-1">KCB Paybill QR</p>
          </div>
          <div class="text-center">
            <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAXIAAAFyAQAAAADAX2ykAAACdklEQVR4nO2bW2rjQBBFT0035FOCLKi1g9myeilZgEH6DEjc+ehuR8k8PAFFIw1VH7ZkHcyForpetonPWP72KRycd95555133vnf8VYtQu5Xs2Gut+3KzIYD9Ti/Fx/LWxoB5mcsTSvKfVhgfkbMYQHAjtHj/Nfwc4vQbE+C7tWAtTi1BPaxepz/Sj5NQeT+NHqc34uXJrDhy77f+WP5dvB2AmYAVhOAQU292xHI2fQ7/1d8NjOzHmwgyIY5QprABtZSPh+rx/md+BK/mwjNfYAaxK+m99F7Pv3OPzBJEkmSNAVBJ0laAIKAII2N03g2/c4/sOJfugWSFjR2727vnnb/XpKvcfneje1ZEGmCFtPu36vyZvYkkhbIFtHYLaVT+kd6nN+Lj2+XyqVIrv0R9/mVYI11hHk2/c4/sG19Jank323q5Z6J/Xy+LJ/blgjm2uvaUNLx0mbSR+pxfn++RvIE1NZoNRvmiEZW3w9ek9/Wz2kKm5Oa0vp2rTFOfj5fkC/1lUGQ0b1aK7JKVWWkaY2ksWXi0+l3/s923y9MKFtQ2yqs0ehuKPeTjLk/So/z+/KbrFsP6bdx1hREmmqR5fXzJfm7f9useVtkNUuef6/N14GVFmwANEKN5LQZVx6nx/m9+Ht9BUBYlPtbFN0SlftbhPl5gW5pa8Kz6Xf+gX3YD9Zc265aOvb9wsX5t99P9u2FOZbBFuklUp6eVr/zv7b480dBVpYM3RKVv9+iwPvf/4vvFsz6emMDq5Wa6yr6nf/Ad1L1IKCRINJLC+5sT7LhUD3O78O33+cUC5tOuDwdeRtyeH11Pd78/93OO++88847fzj/A9kTpyqksXxoAAAAAElFTkSuQmCC" class="w-28 h-28 mx-auto"/>
            <p class="text-xs text-gray-600 mt-1">M-Pesa Number QR</p>
           </div>
        </div>
      </div>

      <div class="text-center mt-6">
        <p class="text-sm text-gray-700">Founders: <b>Edwin Chege</b> & <b>Lucy Njambi</b> • Naivasha, Kenya</p>
      </div>
    </div>
  </div>

    <!-- Print Button -->
  <div class="fixed bottom-6 right-6 no-print">
    <button onclick="window.print()" class="bg-blue-500 text-white px-6 py-3 rounded-full shadow-lg hover:bg-blue-600 transition flex items-center">
      <i class="fas fa-print mr-2"></i> Print Flyer
    </button>
  </div>

  <script>
    function showPay(){
      const amt = document.getElementById('amount')?.value;
      const msg = `Thank you for supporting Rock Candy Stars!\n\nPrimary: KCB Paybill 522522\nAccount: 5173352010315815 (Lucy Njambi)\n\nSecondary: M-Pesa +254 769 869 330\n${amt ? ('\nSuggested Amount: Ksh ' + amt) : ''}`;
      alert(msg);
    }
  </script>
</body>
</html>

