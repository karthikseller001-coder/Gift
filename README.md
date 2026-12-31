<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sanjay | Custom Photo Frames & Personalized Gifts</title>
  <meta name="description" content="Custom Photo Frames & Personalized Gifts Crafted with Love. Free custom photo printing with every frame." />

  <!-- Google Fonts: Playfair Display (Serif) & Inter (Sans-Serif) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;1,500&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            cream: '#FAF8F5',
            sandLight: '#F3EEE7',
            sandDark: '#EAE2D6',
            navy: '#223344',
            navyHover: '#192633',
            gold: '#C49A45',
            goldHover: '#A88134',
            charcoal: '#222222',
            slateMuted: '#5A626A',
          },
          fontFamily: {
            serif: ['"Playfair Display"', 'Georgia', 'serif'],
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          boxShadow: {
            soft: '0 6px 24px -6px rgba(34, 51, 68, 0.08)',
            card: '0 4px 16px -4px rgba(34, 51, 68, 0.07)',
            frame: '0 12px 24px -6px rgba(34, 34, 34, 0.18)',
          }
        }
      }
    };
  </script>

  <style>
    /* Custom subtle scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #FAF8F5;
    }
    ::-webkit-scrollbar-thumb {
      background: #D7CEBE;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #C49A45;
    }

    /* Frame preview styles inside the Customize Modal */
    .frame-oak {
      border: 14px solid #C6A074;
      box-shadow: inset 0 2px 6px rgba(0,0,0,0.22), 0 12px 28px rgba(0,0,0,0.16);
    }
    .frame-walnut {
      border: 14px solid #5D4037;
      box-shadow: inset 0 2px 6px rgba(0,0,0,0.35), 0 12px 28px rgba(0,0,0,0.18);
    }
    .frame-black {
      border: 14px solid #222222;
      box-shadow: inset 0 2px 6px rgba(0,0,0,0.4), 0 12px 28px rgba(0,0,0,0.18);
    }
    .frame-gold {
      border: 14px solid #C49A45;
      box-shadow: inset 0 2px 6px rgba(0,0,0,0.25), 0 12px 28px rgba(196,154,69,0.28);
    }
    .frame-acrylic {
      border: 10px solid rgba(255, 255, 255, 0.85);
      box-shadow: 0 0 28px rgba(251, 191, 36, 0.55), inset 0 0 12px rgba(255,255,255,0.9);
    }

    /* Drawer & Modal Animations */
    @keyframes slideInRight {
      from { transform: translateX(100%); }
      to { transform: translateX(0); }
    }
    .animate-slide-in {
      animation: slideInRight 0.28s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-up {
      animation: fadeUp 0.25s ease-out forwards;
    }
  </style>
</head>
<body class="bg-cream text-charcoal font-sans antialiased selection:bg-gold/25 selection:text-navy min-h-screen flex flex-col">

  <!-- ==================== STICKY HEADER / NAVBAR ==================== -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200/80 shadow-xs">
    <div class="max-w-[1380px] mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-[74px] gap-4">

        <!-- Left: Logo + Mobile Menu Toggle -->
        <div class="flex items-center gap-3 shrink-0">
          <button id="mobileMenuBtn" type="button" aria-label="Open menu"
            class="lg:hidden p-2 -ml-2 rounded-lg text-navy hover:bg-cream transition">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </button>

          <a href="#home" class="flex items-center gap-2.5 group focus:outline-none">
            <!-- Minimalist Camera Outline SVG Logo -->
            <svg class="w-9 h-9 text-navy group-hover:text-gold transition-colors" viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <rect x="5" y="11" width="30" height="22" rx="4" />
              <path d="M13 11l2.2-4h9.6L27 11" />
              <circle cx="20" cy="22" r="6" />
              <circle cx="20" cy="22" r="2.2" />
              <circle cx="29.5" cy="16" r="1" fill="currentColor" stroke="none" />
            </svg>
            <div class="flex flex-col leading-none">
              <span class="font-serif text-[23px] font-bold tracking-tight text-navy">Sanjay</span>
              <span class="text-[10px] font-medium tracking-wider text-slateMuted uppercase mt-0.5">Frames &amp; Gifts</span>
            </div>
          </a>
        </div>

        <!-- Center: Navigation Links (Desktop) -->
        <nav class="hidden xl:flex items-center gap-5 2xl:gap-6 text-[13.5px] font-medium text-charcoal">
          <a href="#home" class="nav-link relative py-6 text-navy font-semibold border-b-2 border-navy transition">Home</a>
          <a href="#categories" onclick="filterByCategory('Frames')" class="nav-link py-6 text-slateMuted hover:text-navy border-b-2 border-transparent hover:border-navy/30 transition">Photo Frames</a>
          <a href="#bestsellers" onclick="filterByCategory('Personalized')" class="nav-link py-6 text-slateMuted hover:text-navy border-b-2 border-transparent hover:border-navy/30 transition">Personalized Gifts</a>
          <a href="#categories" onclick="filterByCategory('Canvas')" class="nav-link py-6 text-slateMuted hover:text-navy border-b-2 border-transparent hover:border-navy/30 transition">Wall Art &amp; Collages</a>
          <a href="#bestsellers" onclick="filterByCategory('All')" class="nav-link py-6 text-slateMuted hover:text-navy border-b-2 border-transparent hover:border-navy/30 transition">Occasions</a>
          <a href="#categories" onclick="filterByCategory('Hampers')" class="nav-link py-6 text-slateMuted hover:text-navy border-b-2 border-transparent hover:border-navy/30 transition">Gift Hampers</a>
          <button type="button" onclick="openModal('trackModal')" class="py-6 text-slateMuted hover:text-navy border-b-2 border-transparent hover:border-navy/30 transition cursor-pointer">Track Order</button>
          <button type="button" onclick="openModal('contactModal')" class="py-6 text-slateMuted hover:text-navy border-b-2 border-transparent hover:border-navy/30 transition cursor-pointer">Contact Us</button>
        </nav>

        <!-- Right: Pill Search + Icons -->
        <div class="flex items-center gap-2 sm:gap-3.5 shrink-0">
          <!-- Pill Search Input -->
          <div class="relative hidden md:block">
            <svg class="w-4 h-4 text-slateMuted absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <circle cx="11" cy="11" r="7" />
              <path stroke-linecap="round" d="M20 20l-3.5-3.5" />
            </svg>
            <input
              id="desktopSearch"
              type="text"
              placeholder="Search frames, gifts, canvases..."
              oninput="handleSearch(this.value)"
              class="w-[210px] lg:w-[250px] pl-10 pr-4 py-2 text-[13px] rounded-full bg-cream border border-stone-200 text-charcoal placeholder:text-slateMuted/80 focus:outline-none focus:border-gold focus:ring-2 focus:ring-gold/20 transition"
            />
          </div>

          <!-- Wishlist Button -->
          <button type="button" onclick="openWishlistDrawer()" aria-label="Wishlist"
            class="relative p-2 rounded-full text-charcoal hover:text-navy hover:bg-cream transition">
            <svg class="w-[21px] h-[21px]" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" />
            </svg>
            <span id="wishlistBadge" class="hidden absolute top-0.5 right-0.5 w-4 h-4 rounded-full bg-navy text-white text-[10px] font-bold flex items-center justify-center">0</span>
          </button>

          <!-- Shopping Cart Button -->
          <button type="button" onclick="openCartDrawer()" aria-label="Shopping Cart"
            class="relative p-2 rounded-full text-charcoal hover:text-navy hover:bg-cream transition">
            <svg class="w-[21px] h-[21px]" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
            <span id="cartBadge" class="absolute -top-0.5 -right-0.5 min-w-[18px] h-[18px] px-1 rounded-full bg-gold text-white text-[10px] font-bold flex items-center justify-center shadow-xs">0</span>
          </button>

          <!-- User Account Button -->
          <button type="button" onclick="showToast('Welcome to Sanjay Frames & Gifts! Guest checkout is enabled.')" aria-label="Account"
            class="p-2 rounded-full text-charcoal hover:text-navy hover:bg-cream transition">
            <svg class="w-[21px] h-[21px]" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
              <circle cx="12" cy="8" r="4" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M5 20a7 7 0 0 1 14 0" />
            </svg>
          </button>
        </div>
      </div>

      <!-- Mobile Search Bar -->
      <div class="md:hidden pb-3">
        <div class="relative">
          <svg class="w-4 h-4 text-slateMuted absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <circle cx="11" cy="11" r="7" />
            <path stroke-linecap="round" d="M20 20l-3.5-3.5" />
          </svg>
          <input
            id="mobileSearch"
            type="text"
            placeholder="Search frames, gifts, canvases..."
            oninput="handleSearch(this.value)"
            class="w-full pl-10 pr-4 py-2 text-[13.5px] rounded-full bg-cream border border-stone-200 text-charcoal placeholder:text-slateMuted/80 focus:outline-none focus:border-gold focus:ring-2 focus:ring-gold/20"
          />
        </div>
      </div>
    </div>

    <!-- Mobile Navigation Dropdown -->
    <div id="mobileMenu" class="hidden lg:hidden bg-white border-t border-stone-200/80 px-4 py-3 space-y-1 shadow-lg">
      <a href="#home" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-sm font-semibold text-navy bg-cream">Home</a>
      <a href="#categories" onclick="filterByCategory('Frames'); toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-sm font-medium text-charcoal hover:bg-cream">Photo Frames</a>
      <a href="#bestsellers" onclick="filterByCategory('Personalized'); toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-sm font-medium text-charcoal hover:bg-cream">Personalized Gifts</a>
      <a href="#categories" onclick="filterByCategory('Canvas'); toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-sm font-medium text-charcoal hover:bg-cream">Wall Art &amp; Collages</a>
      <a href="#bestsellers" onclick="filterByCategory('All'); toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-sm font-medium text-charcoal hover:bg-cream">Occasions</a>
      <a href="#categories" onclick="filterByCategory('Hampers'); toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-sm font-medium text-charcoal hover:bg-cream">Gift Hampers</a>
      <div class="pt-2 border-t border-stone-100 flex gap-2">
        <button type="button" onclick="openModal('trackModal'); toggleMobileMenu()" class="flex-1 py-2 text-xs font-semibold text-navy border border-stone-200 rounded-lg hover:bg-cream">Track Order</button>
        <button type="button" onclick="openModal('contactModal'); toggleMobileMenu()" class="flex-1 py-2 text-xs font-semibold text-navy border border-stone-200 rounded-lg hover:bg-cream">Contact Us</button>
      </div>
    </div>
  </header>

  <main class="flex-grow">
    <!-- ==================== HERO SECTION ==================== -->
    <section id="home" class="relative overflow-hidden bg-gradient-to-r from-sandLight via-[#EFE9DF] to-sandDark border-b border-stone-200/70">
      <!-- Subtle warm decorative glow -->
      <div class="pointer-events-none absolute -top-24 -left-24 w-96 h-96 rounded-full bg-white/40 blur-3xl"></div>

      <div class="max-w-[1380px] mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-16 lg:py-14">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-6 items-center">

          <!-- Left Column: Copy & CTAs -->
          <div class="lg:col-span-5 relative z-10 text-center lg:text-left">
            <h1 class="font-serif text-[40px] sm:text-[50px] lg:text-[54px] font-bold text-charcoal leading-[1.08] tracking-tight">
              Cherish Your<br />Memories Forever
            </h1>
            <p class="mt-4 text-[16px] sm:text-[17px] text-slateMuted max-w-md mx-auto lg:mx-0 leading-relaxed">
              Custom Photo Frames &amp; Personalized Gifts Crafted with Love.
            </p>

            <div class="mt-8 flex flex-wrap items-center justify-center lg:justify-start gap-3.5">
              <a href="#categories" onclick="filterByCategory('Frames')"
                class="px-7 py-3.5 rounded-lg bg-navy hover:bg-navyHover text-white text-[14px] font-semibold shadow-soft hover:shadow-md transition-all transform hover:-translate-y-0.5">
                Shop Photo Frames
              </a>
              <a href="#bestsellers" onclick="filterByCategory('All')"
                class="px-7 py-3.5 rounded-lg bg-white/60 hover:bg-white text-goldHover border-[1.5px] border-gold text-[14px] font-semibold transition-all transform hover:-translate-y-0.5">
                Explore Custom Gifts
              </a>
            </div>
          </div>

          <!-- Right Column: Curated Living Room Gallery Wall Showcase -->
          <div class="lg:col-span-7 relative">
            <div class="relative rounded-2xl bg-gradient-to-b from-[#EDE6DB] to-[#E1D7C8] p-4 sm:p-6 lg:p-8 shadow-inner border border-white/60">
              <!-- Gallery Wall Frame Arrangement -->
              <div class="grid grid-cols-12 gap-3 sm:gap-4 items-end">
                <!-- Left Tall Frame -->
                <div class="col-span-3 hidden sm:block pb-6">
                  <div class="bg-white p-1.5 border-[6px] border-[#C6A074] rounded-sm shadow-frame transform hover:-translate-y-1 transition duration-300">
                    <img src="https://images.unsplash.com/photo-1511895426328-dc8714191300?auto=format&fit=crop&w=500&q=80"
                         alt="Family memory frame" class="w-full h-32 md:h-40 object-cover rounded-[1px]"
                         onerror="this.src='https://placehold.co/400x500/E5DDD0/223344?text=Family+Memory'" />
                  </div>
                </div>

                <!-- Center Focal Cluster -->
                <div class="col-span-8 sm:col-span-6 grid grid-cols-2 gap-3 sm:gap-4 items-center">
                  <div class="bg-white p-1.5 border-[7px] border-[#7A543B] rounded-sm shadow-frame transform hover:scale-[1.02] transition duration-300">
                    <img src="https://images.unsplash.com/photo-1522673607200-164d1b6ce486?auto=format&fit=crop&w=500&q=80"
                         alt="Couple portrait frame" class="w-full h-28 sm:h-32 md:h-36 object-cover"
                         onerror="this.src='https://placehold.co/400x400/E5DDD0/223344?text=Couple+Frame'" />
                  </div>
                  <div class="bg-white p-2 border-[8px] border-[#222222] rounded-sm shadow-frame transform -mt-3 sm:-mt-6 hover:scale-[1.02] transition duration-300">
                    <img src="https://images.unsplash.com/photo-1516589178581-6cd7833ae3b2?auto=format&fit=crop&w=500&q=80"
                         alt="Featured black wood frame" class="w-full h-32 sm:h-36 md:h-44 object-cover"
                         onerror="this.src='https://placehold.co/400x500/E5DDD0/223344?text=Featured+Frame'" />
                  </div>
                  <div class="bg-white p-1 border-[5px] border-[#C6A074] rounded-sm shadow-frame">
                    <img src="https://images.unsplash.com/photo-1476703993599-0035a21b17a9?auto=format&fit=crop&w=500&q=80"
                         alt="Childhood memory frame" class="w-full h-20 sm:h-24 object-cover"
                         onerror="this.src='https://placehold.co/400x300/E5DDD0/223344?text=Memories'" />
                  </div>
                  <div class="bg-white p-1 border-[5px] border-[#8D7B68] rounded-sm shadow-frame">
                    <img src="https://images.unsplash.com/photo-1529156069898-49953e39b3ac?auto=format&fit=crop&w=500&q=80"
                         alt="Friends collage frame" class="w-full h-20 sm:h-24 object-cover"
                         onerror="this.src='https://placehold.co/400x300/E5DDD0/223344?text=Friends'" />
                  </div>
                </div>

                <!-- Right Side: Canvas & Wooden Gift Box -->
                <div class="col-span-4 sm:col-span-3 space-y-3 sm:space-y-4">
                  <div class="bg-white p-1 border-[5px] border-[#C49A45]/80 rounded-sm shadow-frame">
                    <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=500&q=80"
                         alt="Travel canvas print" class="w-full h-20 sm:h-24 object-cover"
                         onerror="this.src='https://placehold.co/400x300/E5DDD0/223344?text=Travel+Art'" />
                  </div>
                  <div class="bg-white p-1.5 border-[6px] border-[#5D4037] rounded-sm shadow-frame">
                    <img src="https://images.unsplash.com/photo-1544717305-2782549b5136?auto=format&fit=crop&w=500&q=80"
                         alt="Personalized tabletop gift frame" class="w-full h-28 sm:h-32 object-cover"
                         onerror="this.src='https://placehold.co/400x400/E5DDD0/223344?text=Gift+Frame'" />
                  </div>
                </div>
              </div>

              <!-- Subtle sofa/shelf line at bottom -->
              <div class="mt-5 h-2 rounded-full bg-gradient-to-r from-[#D6CABA] via-[#C8BA9F] to-[#D6CABA] opacity-70"></div>

              <!-- Floating White Pill Badge (Bottom Right) -->
              <div class="absolute -bottom-4 right-3 sm:right-6 z-20 bg-white/95 backdrop-blur-sm px-4 sm:px-5 py-2.5 rounded-full shadow-lg border border-stone-200/80 flex items-center gap-2 text-[11.5px] sm:text-[12.5px] font-medium text-charcoal">
                <span class="text-gold text-sm">✨</span>
                <span>Free Custom Photo Printing with Every Frame <span class="text-stone-300 mx-1">|</span> <strong class="text-navy font-semibold">Order Online</strong></span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SHOP BY CATEGORY ==================== -->
    <section id="categories" class="max-w-[1380px] mx-auto px-4 sm:px-6 lg:px-8 pt-16 sm:pt-20 pb-10">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-3 mb-7">
        <h2 class="text-[24px] sm:text-[26px] font-bold text-charcoal tracking-tight">Shop by Category</h2>
        <button id="resetFilterBtn" type="button" onclick="filterByCategory('All')"
          class="hidden text-[13px] font-semibold text-gold hover:text-goldHover underline underline-offset-4 cursor-pointer self-start sm:self-auto">
          View All Products
        </button>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5 sm:gap-6">
        <!-- Category 1 -->
        <article class="group bg-white rounded-2xl border border-stone-200/70 shadow-card hover:shadow-soft transition-all duration-300 overflow-hidden flex flex-col">
          <div class="relative aspect-[16/10] overflow-hidden bg-sandLight">
            <img src="https://images.unsplash.com/photo-1582582621959-48d27397dc69?auto=format&fit=crop&w=700&q=80"
                 alt="Custom Photo Frames"
                 class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                 onerror="this.src='https://placehold.co/700x440/EAE2D6/223344?text=Custom+Photo+Frames'" />
          </div>
          <div class="p-5 text-center flex flex-col items-center flex-grow justify-between">
            <h3 class="text-[16px] font-bold text-charcoal mb-3.5">Custom Photo Frames</h3>
            <button type="button" onclick="filterByCategory('Frames')"
              class="px-5 py-2 rounded-lg bg-navy hover:bg-navyHover text-white text-[12.5px] font-semibold transition shadow-xs">
              Shop Now
            </button>
          </div>
        </article>

        <!-- Category 2 -->
        <article class="group bg-white rounded-2xl border border-stone-200/70 shadow-card hover:shadow-soft transition-all duration-300 overflow-hidden flex flex-col">
          <div class="relative aspect-[16/10] overflow-hidden bg-sandLight">
            <img src="https://images.unsplash.com/photo-1513519245088-0e12902e5a38?auto=format&fit=crop&w=700&q=80"
                 alt="Personalized Gifts"
                 class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                 onerror="this.src='https://placehold.co/700x440/EAE2D6/223344?text=Personalized+Gifts'" />
          </div>
          <div class="p-5 text-center flex flex-col items-center flex-grow justify-between">
            <h3 class="text-[16px] font-bold text-charcoal mb-3.5">Personalized Gifts</h3>
            <button type="button" onclick="filterByCategory('Personalized')"
              class="px-5 py-2 rounded-lg bg-navy hover:bg-navyHover text-white text-[12.5px] font-semibold transition shadow-xs">
              Shop Now
            </button>
          </div>
        </article>

        <!-- Category 3 -->
        <article class="group bg-white rounded-2xl border border-stone-200/70 shadow-card hover:shadow-soft transition-all duration-300 overflow-hidden flex flex-col">
          <div class="relative aspect-[16/10] overflow-hidden bg-sandLight">
            <img src="https://images.unsplash.com/photo-1513519107127-1bed33748e4c?auto=format&fit=crop&w=700&q=80"
                 alt="Canvas & Wall Art"
                 class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                 onerror="this.src='https://placehold.co/700x440/EAE2D6/223344?text=Canvas+%26+Wall+Art'" />
          </div>
          <div class="p-5 text-center flex flex-col items-center flex-grow justify-between">
            <h3 class="text-[16px] font-bold text-charcoal mb-3.5">Canvas &amp; Wall Art</h3>
            <button type="button" onclick="filterByCategory('Canvas')"
              class="px-5 py-2 rounded-lg bg-navy hover:bg-navyHover text-white text-[12.5px] font-semibold transition shadow-xs">
              Shop Now
            </button>
          </div>
        </article>

        <!-- Category 4 -->
        <article class="group bg-white rounded-2xl border border-stone-200/70 shadow-card hover:shadow-soft transition-all duration-300 overflow-hidden flex flex-col">
          <div class="relative aspect-[16/10] overflow-hidden bg-sandLight">
            <img src="https://images.unsplash.com/photo-1549465220-1a8b9238cd48?auto=format&fit=crop&w=700&q=80"
                 alt="Curated Gift Hampers"
                 class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                 onerror="this.src='https://placehold.co/700x440/EAE2D6/223344?text=Curated+Gift+Hampers'" />
          </div>
          <div class="p-5 text-center flex flex-col items-center flex-grow justify-between">
            <h3 class="text-[16px] font-bold text-charcoal mb-3.5">Curated Gift Hampers</h3>
            <button type="button" onclick="filterByCategory('Hampers')"
              class="px-5 py-2 rounded-lg bg-navy hover:bg-navyHover text-white text-[12.5px] font-semibold transition shadow-xs">
              Shop Now
            </button>
          </div>
        </article>
      </div>
    </section>

    <!-- ==================== TRENDING PERSONALIZED BEST SELLERS ==================== -->
    <section id="bestsellers" class="max-w-[1380px] mx-auto px-4 sm:px-6 lg:px-8 pt-6 pb-16 sm:pb-20">
      <div class="flex flex-wrap items-center justify-between gap-3 mb-7">
        <div class="flex items-center gap-3">
          <h2 class="text-[24px] sm:text-[26px] font-bold text-charcoal tracking-tight">Trending Personalized Best Sellers</h2>
          <span id="activeCategoryTag" class="hidden px-3 py-1 rounded-full bg-gold/15 text-goldHover text-xs font-semibold"></span>
        </div>
        <p id="resultsCount" class="text-[13px] text-slateMuted font-medium"></p>
      </div>

      <!-- Horizontal Product Cards Grid -->
      <div id="productGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-5">
        <!-- Populated dynamically by JavaScript -->
      </div>

      <!-- Empty Search State -->
      <div id="emptyState" class="hidden text-center py-14 bg-white rounded-2xl border border-stone-200/80 shadow-xs">
        <svg class="w-12 h-12 text-stone-300 mx-auto mb-3" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
          <circle cx="11" cy="11" r="7" />
          <path stroke-linecap="round" d="M20 20l-3.5-3.5" />
        </svg>
        <h3 class="text-base font-bold text-navy">No matching gifts found</h3>
        <p class="text-sm text-slateMuted mt-1">Try searching for "Oak", "Heart", "Box", or "Lamp".</p>
        <button type="button" onclick="resetSearch()" class="mt-4 px-5 py-2 rounded-lg bg-navy text-white text-xs font-semibold">Clear Search</button>
      </div>
    </section>
  </main>

  <!-- ==================== TRUST BAR / FEATURES STRIP ==================== -->
  <section class="bg-[#F6F2EB] border-t border-stone-200/80">
    <div class="max-w-[1380px] mx-auto px-4 sm:px-6 lg:px-8 py-5">
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-4 lg:gap-0 lg:divide-x divide-stone-300/70 text-center">
        <div class="flex items-center justify-center gap-2 text-[13px] sm:text-[14px] font-semibold text-charcoal">
          <span class="text-gold text-base">★</span>
          <span>Fast Doorstep Delivery</span>
        </div>
        <div class="flex items-center justify-center gap-2 text-[13px] sm:text-[14px] font-semibold text-charcoal">
          <span class="text-gold text-base">★</span>
          <span>100% Quality Guaranteed</span>
        </div>
        <div class="flex items-center justify-center gap-2 text-[13px] sm:text-[14px] font-semibold text-charcoal">
          <span class="text-gold text-base">★</span>
          <span>Easy Custom Upload</span>
        </div>
        <div class="flex items-center justify-center gap-2 text-[13px] sm:text-[14px] font-semibold text-charcoal">
          <span class="text-gold text-base">★</span>
          <span>Secure Checkout</span>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== FOOTER ==================== -->
  <footer class="bg-white border-t border-stone-200/70 py-6 text-center text-[12.5px] text-slateMuted">
    <div class="max-w-[1380px] mx-auto px-4 flex flex-col sm:flex-row items-center justify-between gap-2">
      <p>&copy; <span id="yearSpan"></span> <strong class="text-navy font-semibold">Sanjay Frames &amp; Gifts</strong> (sanjaygifts.com). All rights reserved.</p>
      <div class="flex items-center gap-4">
        <button type="button" onclick="openModal('trackModal')" class="hover:text-navy transition">Track Order</button>
        <button type="button" onclick="openModal('contactModal')" class="hover:text-navy transition">Contact Us</button>
      </div>
    </div>
  </footer>

  <!-- ==================== CUSTOMIZE & BUY MODAL ==================== -->
  <div id="customizeModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-navy/50 backdrop-blur-xs">
    <div class="animate-fade-up bg-white rounded-2xl shadow-2xl border border-stone-200 w-full max-w-4xl max-h-[92vh] overflow-y-auto">
      <div class="flex items-center justify-between px-6 py-4 border-b border-stone-200 sticky top-0 bg-white z-10">
        <div>
          <span class="text-[11px] font-semibold uppercase tracking-wider text-gold">Personalize Your Gift</span>
          <h3 id="modalProductTitle" class="text-xl font-bold text-navy">Product Name</h3>
        </div>
        <button type="button" onclick="closeModal('customizeModal')" class="p-2 rounded-full hover:bg-cream text-slateMuted hover:text-navy transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-8 p-6 sm:p-8">
        <!-- Left: Live Frame Preview -->
        <div class="bg-cream rounded-xl p-6 flex flex-col items-center justify-center border border-stone-200/80 min-h-[300px]">
          <p class="text-[11px] uppercase tracking-wider font-semibold text-slateMuted mb-4">Live Preview</p>
          <div id="previewFrameWrapper" class="frame-oak bg-white p-2 rounded-xs transition-all duration-300 w-full max-w-[260px]">
            <div class="relative aspect-[4/4] bg-stone-100 overflow-hidden">
              <img id="previewImage" src="" alt="Live photo preview" class="w-full h-full object-cover" />
              <div id="previewCaptionOverlay" class="hidden absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/75 via-black/40 to-transparent p-3 text-center">
                <p id="previewCaptionText" class="text-white font-serif italic text-xs tracking-wide truncate"></p>
              </div>
            </div>
          </div>
          <p class="text-[11px] text-slateMuted mt-5 text-center">
            Free high-resolution archival photo printing included.
          </p>
        </div>

        <!-- Right: Customization Controls -->
        <div class="flex flex-col justify-between space-y-5">
          <div class="space-y-4">
            <!-- Price & Rating -->
            <div class="flex items-center justify-between">
              <span id="modalProductPrice" class="text-2xl font-bold text-navy">$24.99</span>
              <span id="modalProductRating" class="text-sm font-semibold text-charcoal flex items-center gap-1">
                <span class="text-gold">★</span> 4.9
              </span>
            </div>

            <!-- Upload Photo -->
            <div>
              <label class="block text-xs font-semibold text-navy uppercase tracking-wide mb-2">1. Upload Your Photo</label>
              <label for="photoUploadInput" class="flex items-center justify-center gap-2 w-full px-4 py-3 rounded-xl border-2 border-dashed border-gold/60 bg-gold/5 hover:bg-gold/10 text-navy text-sm font-medium cursor-pointer transition">
                <svg class="w-5 h-5 text-gold" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
                </svg>
                <span id="uploadFileName">Choose photo from device (JPG, PNG)</span>
              </label>
              <input id="photoUploadInput" type="file" accept="image/*" class="hidden" onchange="handlePhotoUpload(event)" />
            </div>

            <!-- Size Select -->
            <div>
              <label class="block text-xs font-semibold text-navy uppercase tracking-wide mb-2">2. Select Size</label>
              <div class="grid grid-cols-3 gap-2">
                <button type="button" onclick="selectSize('5×7 in', 0, this)" class="size-btn py-2 px-2 rounded-lg border-2 border-navy bg-navy/5 text-navy text-xs font-semibold transition">5×7 in</button>
                <button type="button" onclick="selectSize('8×10 in', 8, this)" class="size-btn py-2 px-2 rounded-lg border border-stone-200 hover:border-navy/40 text-charcoal text-xs font-medium transition">8×10 in (+$8)</button>
                <button type="button" onclick="selectSize('12×16 in', 16, this)" class="size-btn py-2 px-2 rounded-lg border border-stone-200 hover:border-navy/40 text-charcoal text-xs font-medium transition">12×16 in (+$16)</button>
              </div>
            </div>

            <!-- Frame Finish -->
            <div>
              <label class="block text-xs font-semibold text-navy uppercase tracking-wide mb-2">3. Choose Finish</label>
              <div class="flex flex-wrap gap-2">
                <button type="button" onclick="selectFinish('Oak Wood', 'frame-oak', this)" class="finish-btn flex items-center gap-1.5 px-3 py-1.5 rounded-full border-2 border-navy bg-cream text-xs font-semibold">
                  <span class="w-3.5 h-3.5 rounded-full bg-[#C6A074] border border-black/10"></span> Oak Wood
                </button>
                <button type="button" onclick="selectFinish('Walnut', 'frame-walnut', this)" class="finish-btn flex items-center gap-1.5 px-3 py-1.5 rounded-full border border-stone-200 text-xs font-medium">
                  <span class="w-3.5 h-3.5 rounded-full bg-[#5D4037] border border-black/10"></span> Walnut
                </button>
                <button type="button" onclick="selectFinish('Matte Black', 'frame-black', this)" class="finish-btn flex items-center gap-1.5 px-3 py-1.5 rounded-full border border-stone-200 text-xs font-medium">
                  <span class="w-3.5 h-3.5 rounded-full bg-[#222222] border border-black/10"></span> Matte Black
                </button>
                <button type="button" onclick="selectFinish('Classic Gold', 'frame-gold', this)" class="finish-btn flex items-center gap-1.5 px-3 py-1.5 rounded-full border border-stone-200 text-xs font-medium">
                  <span class="w-3.5 h-3.5 rounded-full bg-[#C49A45] border border-black/10"></span> Classic Gold
                </button>
              </div>
            </div>

            <!-- Custom Engraving / Caption -->
            <div>
              <label for="customCaptionInput" class="block text-xs font-semibold text-navy uppercase tracking-wide mb-2">4. Custom Engraving / Caption (Optional)</label>
              <input
                id="customCaptionInput"
                type="text"
                maxlength="42"
                placeholder="e.g., Forever & Always • Est. 2026"
                oninput="updatePreviewCaption(this.value)"
                class="w-full px-3.5 py-2.5 rounded-lg border border-stone-200 text-sm focus:outline-none focus:border-gold focus:ring-2 focus:ring-gold/20"
              />
            </div>
          </div>

          <button type="button" onclick="addCustomizedItemToCart()"
            class="w-full py-3.5 rounded-xl bg-navy hover:bg-navyHover text-white font-semibold text-sm shadow-soft transition transform hover:-translate-y-0.5 flex items-center justify-center gap-2">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17"/></svg>
            <span>Add to Cart</span>
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== SLIDE-OUT SHOPPING CART DRAWER ==================== -->
  <div id="cartDrawer" class="hidden fixed inset-0 z-50 flex justify-end bg-navy/45 backdrop-blur-xs">
    <div class="animate-slide-in bg-white w-full max-w-md h-full shadow-2xl flex flex-col">
      <div class="px-6 py-4 border-b border-stone-200 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <h3 class="text-lg font-bold text-navy">Your Shopping Cart</h3>
          <span id="cartDrawerCount" class="px-2 py-0.5 rounded-full bg-cream text-navy text-xs font-bold">0</span>
        </div>
        <button type="button" onclick="closeCartDrawer()" class="p-2 rounded-full hover:bg-cream text-slateMuted hover:text-navy transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>

      <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-6 space-y-4">
        <!-- Populated dynamically -->
      </div>

      <div id="cartFooter" class="p-6 bg-cream border-t border-stone-200 space-y-4">
        <div class="flex items-center justify-between text-sm">
          <span class="text-slateMuted">Custom Photo Printing</span>
          <span class="text-emerald-700 font-semibold">FREE</span>
        </div>
        <div class="flex items-center justify-between text-base font-bold text-navy">
          <span>Subtotal</span>
          <span id="cartSubtotal">$0.00</span>
        </div>
        <button type="button" onclick="handleCheckout()"
          class="w-full py-3.5 rounded-xl bg-navy hover:bg-navyHover text-white font-semibold text-sm shadow-soft transition">
          Proceed to Checkout
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== WISHLIST DRAWER ==================== -->
  <div id="wishlistDrawer" class="hidden fixed inset-0 z-50 flex justify-end bg-navy/45 backdrop-blur-xs">
    <div class="animate-slide-in bg-white w-full max-w-md h-full shadow-2xl flex flex-col">
      <div class="px-6 py-4 border-b border-stone-200 flex items-center justify-between">
        <h3 class="text-lg font-bold text-navy">Saved Wishlist</h3>
        <button type="button" onclick="closeModal('wishlistDrawer')" class="p-2 rounded-full hover:bg-cream text-slateMuted hover:text-navy transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div id="wishlistItemsContainer" class="flex-1 overflow-y-auto p-6 space-y-4"></div>
    </div>
  </div>

  <!-- ==================== TRACK ORDER MODAL ==================== -->
  <div id="trackModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-navy/50 backdrop-blur-xs">
    <div class="animate-fade-up bg-white rounded-2xl shadow-2xl border border-stone-200 w-full max-w-md p-6">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-lg font-bold text-navy">Track Your Order</h3>
        <button type="button" onclick="closeModal('trackModal')" class="p-1.5 rounded-full hover:bg-cream text-slateMuted"><svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg></button>
      </div>
      <p class="text-sm text-slateMuted mb-4">Enter your order ID (e.g., <strong class="text-navy">SFG-2026</strong>) to check live crafting and shipping status.</p>
      <form onsubmit="submitTrackOrder(event)" class="space-y-3">
        <input id="trackOrderInput" type="text" required placeholder="Order ID (e.g. SFG-2026)"
          class="w-full px-4 py-2.5 rounded-lg border border-stone-200 text-sm focus:outline-none focus:border-gold focus:ring-2 focus:ring-gold/20" />
        <button type="submit" class="w-full py-2.5 rounded-lg bg-navy hover:bg-navyHover text-white text-sm font-semibold transition">Track Status</button>
      </form>
      <div id="trackResult" class="hidden mt-4 p-4 rounded-xl bg-cream border border-gold/40 text-sm">
        <p class="font-bold text-navy">Order #<span id="trackResultId"></span></p>
        <p class="text-emerald-700 font-medium mt-1">Status: Custom Framing Complete — Out for Delivery</p>
        <p class="text-xs text-slateMuted mt-1">Estimated arrival: Tomorrow by 6:00 PM</p>
      </div>
    </div>
  </div>

  <!-- ==================== CONTACT US MODAL ==================== -->
  <div id="contactModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-navy/50 backdrop-blur-xs">
    <div class="animate-fade-up bg-white rounded-2xl shadow-2xl border border-stone-200 w-full max-w-md p-6">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-lg font-bold text-navy">Contact Sanjay Frames &amp; Gifts</h3>
        <button type="button" onclick="closeModal('contactModal')" class="p-1.5 rounded-full hover:bg-cream text-slateMuted"><svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg></button>
      </div>
      <p class="text-sm text-slateMuted mb-4">Have a custom framing request or bulk gift order? Send us a message!</p>
      <form onsubmit="submitContactForm(event)" class="space-y-3">
        <input type="text" required placeholder="Your Name" class="w-full px-3.5 py-2.5 rounded-lg border border-stone-200 text-sm focus:outline-none focus:border-gold" />
        <input type="email" required placeholder="Email Address" class="w-full px-3.5 py-2.5 rounded-lg border border-stone-200 text-sm focus:outline-none focus:border-gold" />
        <textarea rows="3" required placeholder="How can we help?" class="w-full px-3.5 py-2.5 rounded-lg border border-stone-200 text-sm focus:outline-none focus:border-gold"></textarea>
        <button type="submit" class="w-full py-2.5 rounded-lg bg-navy hover:bg-navyHover text-white text-sm font-semibold transition">Send Message</button>
      </form>
    </div>
  </div>

  <!-- ==================== TOAST NOTIFICATION ==================== -->
  <div id="toast" class="pointer-events-none fixed bottom-6 left-1/2 -translate-x-1/2 z-[60] opacity-0 transition-all duration-300 translate-y-3">
    <div class="bg-navy text-white px-5 py-3 rounded-full shadow-xl text-sm font-medium flex items-center gap-2 border border-gold/40">
      <span class="text-gold">✓</span>
      <span id="toastMessage">Added to cart</span>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT ==================== -->
  <script>
    // Product Catalog matching "Sanjay Frames & Gifts" screenshot
    const PRODUCTS = [
      {
        id: 'oak-frame',
        title: 'Premium Oak Wood Photo Frame',
        price: 24.99,
        rating: 4.9,
        category: 'Frames',
        image: 'https://images.unsplash.com/photo-1582582621959-48d27397dc69?auto=format&fit=crop&w=450&q=80',
        fallback: 'https://placehold.co/300x300/EAE2D6/223344?text=Oak+Frame',
        defaultFinish: 'Oak Wood',
        defaultFrameClass: 'frame-oak'
      },
      {
        id: 'heart-collage',
        title: 'Heart Collage Multi-Photo Frame',
        price: 34.99,
        rating: 4.8,
        category: 'Canvas',
        image: 'https://images.unsplash.com/photo-1513519107127-1bed33748e4c?auto=format&fit=crop&w=450&q=80',
        fallback: 'https://placehold.co/300x300/EAE2D6/223344?text=Heart+Collage',
        defaultFinish: 'Walnut',
        defaultFrameClass: 'frame-walnut'
      },
      {
        id: 'engraved-box',
        title: 'Custom Engraved Wooden Photo Box',
        price: 29.99,
        rating: 4.9,
        category: 'Hampers',
        image: 'https://images.unsplash.com/photo-1549465220-1a8b9238cd48?auto=format&fit=crop&w=450&q=80',
        fallback: 'https://placehold.co/300x300/EAE2D6/223344?text=Photo+Box',
        defaultFinish: 'Walnut',
        defaultFrameClass: 'frame-walnut'
      },
      {
        id: 'acrylic-lamp',
        title: 'Personalized Acrylic LED Photo Lamp',
        price: 39.99,
        rating: 4.7,
        category: 'Personalized',
        image: 'https://images.unsplash.com/photo-1513519245088-0e12902e5a38?auto=format&fit=crop&w=450&q=80',
        fallback: 'https://placehold.co/300x300/EAE2D6/223344?text=LED+Lamp',
        defaultFinish: 'Classic Gold',
        defaultFrameClass: 'frame-acrylic'
      }
    ];

    // State
    let activeCategory = 'All';
    let searchQuery = '';
    let cart = [];
    let wishlist = [];
    let currentProduct = null;
    let customConfig = {
      size: '5×7 in',
      sizeUpcharge: 0,
      finish: 'Oak Wood',
      caption: '',
      photoUrl: ''
    };

    // Initialize
    document.addEventListener('DOMContentLoaded', () => {
      document.getElementById('yearSpan').textContent = new Date().getFullYear();
      renderProducts();
      updateBadges();
    });

    // Mobile Menu Toggle
    document.getElementById('mobileMenuBtn').addEventListener('click', toggleMobileMenu);
    function toggleMobileMenu() {
      document.getElementById('mobileMenu').classList.toggle('hidden');
    }

    // Render Product Grid (Horizontal Best-Seller Cards)
    function renderProducts() {
      const grid = document.getElementById('productGrid');
      const emptyState = document.getElementById('emptyState');
      const resultsCount = document.getElementById('resultsCount');
      const activeTag = document.getElementById('activeCategoryTag');
      const resetBtn = document.getElementById('resetFilterBtn');

      const filtered = PRODUCTS.filter(p => {
        const matchesCat = activeCategory === 'All' || p.category === activeCategory;
        const q = searchQuery.trim().toLowerCase();
        const matchesSearch = !q || p.title.toLowerCase().includes(q) || p.category.toLowerCase().includes(q);
        return matchesCat && matchesSearch;
      });

      if (activeCategory !== 'All') {
        activeTag.textContent = activeCategory;
        activeTag.classList.remove('hidden');
        resetBtn.classList.remove('hidden');
      } else {
        activeTag.classList.add('hidden');
        resetBtn.classList.add('hidden');
      }

      resultsCount.textContent = `${filtered.length} ${filtered.length === 1 ? 'product' : 'products'}`;

      if (filtered.length === 0) {
        grid.classList.add('hidden');
        emptyState.classList.remove('hidden');
        return;
      }

      grid.classList.remove('hidden');
      emptyState.classList.add('hidden');

      grid.innerHTML = filtered.map(product => {
        const isWished = wishlist.includes(product.id);
        return `
          <article class="bg-white rounded-2xl border border-stone-200/80 shadow-card hover:shadow-soft transition-all duration-300 p-3 flex items-center gap-3.5 relative group">
            <!-- Thumbnail on Left -->
            <div class="relative w-[92px] h-[92px] sm:w-[98px] sm:h-[98px] shrink-0 rounded-xl overflow-hidden bg-sandLight border border-stone-100">
              <img src="${product.image}" alt="${product.title}"
                   class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                   onerror="this.src='${product.fallback}'" />
              <button type="button" onclick="toggleWishlist('${product.id}')" aria-label="Toggle wishlist"
                class="absolute top-1.5 right-1.5 w-6 h-6 rounded-full bg-white/90 hover:bg-white shadow-xs flex items-center justify-center transition">
                <svg class="w-3.5 h-3.5 ${isWished ? 'text-rose-500 fill-rose-500' : 'text-slateMuted'}" fill="${isWished ? 'currentColor' : 'none'}" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" />
                </svg>
              </button>
            </div>

            <!-- Details on Right -->
            <div class="flex-1 min-w-0 flex flex-col justify-between h-full py-0.5">
              <div class="flex items-start justify-between gap-2">
                <h3 class="text-[13.5px] font-bold text-charcoal leading-snug line-clamp-2">${product.title}</h3>
                <span class="shrink-0 flex items-center gap-0.5 text-[12px] font-semibold text-charcoal">
                  <span class="text-gold">★</span>${product.rating}
                </span>
              </div>

              <div class="mt-1">
                <span class="text-[12px] text-slateMuted font-medium block leading-none">$${product.price.toFixed(2)}</span>
                <div class="mt-2 flex items-center justify-between gap-2 flex-wrap">
                  <span class="text-[15.5px] font-bold text-charcoal">$${product.price.toFixed(2)}</span>
                  <button type="button" onclick="openCustomizeModal('${product.id}')"
                    class="px-3 py-1.5 rounded-lg bg-navy hover:bg-navyHover text-white text-[11.5px] font-semibold transition shadow-xs whitespace-nowrap">
                    Customize &amp; Buy
                  </button>
                </div>
              </div>
            </div>
          </article>
        `;
      }).join('');
    }

    // Filter & Search
    function filterByCategory(cat) {
      activeCategory = cat;
      renderProducts();
      document.getElementById('bestsellers').scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function handleSearch(val) {
      searchQuery = val;
      const d = document.getElementById('desktopSearch');
      const m = document.getElementById('mobileSearch');
      if (d && d.value !== val) d.value = val;
      if (m && m.value !== val) m.value = val;
      renderProducts();
    }

    function resetSearch() {
      searchQuery = '';
      activeCategory = 'All';
      document.getElementById('desktopSearch').value = '';
      document.getElementById('mobileSearch').value = '';
      renderProducts();
    }

    // Customize & Buy Modal Logic
    function openCustomizeModal(productId) {
      currentProduct = PRODUCTS.find(p => p.id === productId);
      if (!currentProduct) return;

      customConfig = {
        size: '5×7 in',
        sizeUpcharge: 0,
        finish: currentProduct.defaultFinish,
        caption: '',
        photoUrl: currentProduct.image
      };

      document.getElementById('modalProductTitle').textContent = currentProduct.title;
      document.getElementById('modalProductPrice').textContent = `$${currentProduct.price.toFixed(2)}`;
      document.getElementById('modalProductRating').innerHTML = `<span class="text-gold">★</span> ${currentProduct.rating}`;
      document.getElementById('previewImage').src = currentProduct.image;
      document.getElementById('previewFrameWrapper').className = `${currentProduct.defaultFrameClass} bg-white p-2 rounded-xs transition-all duration-300 w-full max-w-[260px]`;
      document.getElementById('customCaptionInput').value = '';
      document.getElementById('previewCaptionOverlay').classList.add('hidden');
      document.getElementById('uploadFileName').textContent = 'Choose photo from device (JPG, PNG)';
      document.getElementById('photoUploadInput').value = '';

      openModal('customizeModal');
    }

    function handlePhotoUpload(event) {
      const file = event.target.files[0];
      if (!file) return;
      document.getElementById('uploadFileName').textContent = file.name;
      const reader = new FileReader();
      reader.onload = function(e) {
        customConfig.photoUrl = e.target.result;
        document.getElementById('previewImage').src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    function selectSize(label, upcharge, btn) {
      customConfig.size = label;
      customConfig.sizeUpcharge = upcharge;
      document.querySelectorAll('.size-btn').forEach(b => {
        b.className = 'size-btn py-2 px-2 rounded-lg border border-stone-200 hover:border-navy/40 text-charcoal text-xs font-medium transition';
      });
      btn.className = 'size-btn py-2 px-2 rounded-lg border-2 border-navy bg-navy/5 text-navy text-xs font-semibold transition';
      const newPrice = currentProduct.price + upcharge;
      document.getElementById('modalProductPrice').textContent = `$${newPrice.toFixed(2)}`;
    }

    function selectFinish(label, frameClass, btn) {
      customConfig.finish = label;
      document.getElementById('previewFrameWrapper').className = `${frameClass} bg-white p-2 rounded-xs transition-all duration-300 w-full max-w-[260px]`;
      document.querySelectorAll('.finish-btn').forEach(b => {
        b.className = b.className.replace('border-2 border-navy bg-cream font-semibold', 'border border-stone-200 font-medium');
      });
      btn.className = btn.className.replace('border border-stone-200 font-medium', 'border-2 border-navy bg-cream font-semibold');
    }

    function updatePreviewCaption(val) {
      customConfig.caption = val;
      const overlay = document.getElementById('previewCaptionOverlay');
      const text = document.getElementById('previewCaptionText');
      if (val.trim()) {
        text.textContent = val;
        overlay.classList.remove('hidden');
      } else {
        overlay.classList.add('hidden');
      }
    }

    function addCustomizedItemToCart() {
      if (!currentProduct) return;
      const unitPrice = currentProduct.price + customConfig.sizeUpcharge;
      cart.push({
        cartId: Date.now(),
        productId: currentProduct.id,
        title: currentProduct.title,
        price: unitPrice,
        qty: 1,
        size: customConfig.size,
        finish: customConfig.finish,
        caption: customConfig.caption,
        photoUrl: customConfig.photoUrl
      });
      updateBadges();
      closeModal('customizeModal');
      showToast(`Added "${currentProduct.title}" to cart!`);
      openCartDrawer();
    }

    // Shopping Cart Drawer
    function openCartDrawer() {
      renderCart();
      openModal('cartDrawer');
    }

    function closeCartDrawer() {
      closeModal('cartDrawer');
    }

    function renderCart() {
      const container = document.getElementById('cartItemsContainer');
      const footer = document.getElementById('cartFooter');
      const totalCount = cart.reduce((sum, item) => sum + item.qty, 0);
      document.getElementById('cartDrawerCount').textContent = totalCount;

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-16">
            <svg class="w-12 h-12 text-stone-300 mx-auto mb-3" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
            <p class="text-sm font-semibold text-navy">Your cart is empty</p>
            <p class="text-xs text-slateMuted mt-1">Personalize a frame or gift to get started!</p>
          </div>
        `;
        footer.classList.add('hidden');
        return;
      }

      footer.classList.remove('hidden');
      const subtotal = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);
      document.getElementById('cartSubtotal').textContent = `$${subtotal.toFixed(2)}`;

      container.innerHTML = cart.map(item => `
        <div class="flex gap-3.5 p-3 rounded-xl bg-cream/70 border border-stone-200/80">
          <img src="${item.photoUrl}" alt="${item.title}" class="w-16 h-16 rounded-lg object-cover border border-stone-200 shrink-0" />
          <div class="flex-1 min-w-0">
            <div class="flex items-start justify-between gap-2">
              <h4 class="text-xs font-bold text-charcoal leading-snug">${item.title}</h4>
              <button type="button" onclick="removeCartItem(${item.cartId})" class="text-slateMuted hover:text-rose-600 text-xs">✕</button>
            </div>
            <p class="text-[11px] text-slateMuted mt-0.5">${item.size} • ${item.finish}</p>
            ${item.caption ? `<p class="text-[11px] italic text-goldHover truncate mt-0.5">"${item.caption}"</p>` : ''}
            <div class="flex items-center justify-between mt-2">
              <div class="flex items-center border border-stone-200 bg-white rounded-md">
                <button type="button" onclick="changeCartQty(${item.cartId}, -1)" class="px-2 py-0.5 text-xs font-bold text-navy hover:bg-cream">−</button>
                <span class="px-2 text-xs font-semibold">${item.qty}</span>
                <button type="button" onclick="changeCartQty(${item.cartId}, 1)" class="px-2 py-0.5 text-xs font-bold text-navy hover:bg-cream">+</button>
              </div>
              <span class="text-sm font-bold text-navy">$${(item.price * item.qty).toFixed(2)}</span>
            </div>
          </div>
        </div>
      `).join('');
    }

    function changeCartQty(cartId, delta) {
      const item = cart.find(i => i.cartId === cartId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(i => i.cartId !== cartId);
      }
      updateBadges();
      renderCart();
    }

    function removeCartItem(cartId) {
      cart = cart.filter(i => i.cartId !== cartId);
      updateBadges();
      renderCart();
    }

    function handleCheckout() {
      const orderId = 'SFG-' + Math.floor(1000 + Math.random() * 9000);
      cart = [];
      updateBadges();
      closeCartDrawer();
      showToast(`Order #${orderId} confirmed! Thank you for shopping with Sanjay.`);
    }

    // Wishlist
    function toggleWishlist(productId) {
      if (wishlist.includes(productId)) {
        wishlist = wishlist.filter(id => id !== productId);
        showToast('Removed from wishlist');
      } else {
        wishlist.push(productId);
        showToast('Saved to wishlist!');
      }
      updateBadges();
      renderProducts();
    }

    function openWishlistDrawer() {
      const container = document.getElementById('wishlistItemsContainer');
      if (wishlist.length === 0) {
        container.innerHTML = `<div class="text-center py-16 text-sm text-slateMuted">No saved items yet. Tap the heart icon on any product to save it here.</div>`;
      } else {
        container.innerHTML = wishlist.map(id => {
          const p = PRODUCTS.find(x => x.id === id);
          return `
            <div class="flex items-center gap-3 p-3 rounded-xl bg-cream border border-stone-200/80">
              <img src="${p.image}" alt="${p.title}" class="w-16 h-16 rounded-lg object-cover" />
              <div class="flex-1 min-w-0">
                <h4 class="text-xs font-bold text-charcoal truncate">${p.title}</h4>
                <p class="text-xs font-semibold text-navy mt-0.5">$${p.price.toFixed(2)}</p>
                <div class="mt-2 flex gap-2">
                  <button type="button" onclick="closeModal('wishlistDrawer'); openCustomizeModal('${p.id}')" class="px-2.5 py-1 rounded bg-navy text-white text-[11px] font-semibold">Customize</button>
                  <button type="button" onclick="toggleWishlist('${p.id}'); openWishlistDrawer()" class="px-2 py-1 text-[11px] text-slateMuted hover:text-rose-600">Remove</button>
                </div>
              </div>
            </div>
          `;
        }).join('');
      }
      openModal('wishlistDrawer');
    }

    function updateBadges() {
      const cartCount = cart.reduce((sum, item) => sum + item.qty, 0);
      document.getElementById('cartBadge').textContent = cartCount;

      const wishBadge = document.getElementById('wishlistBadge');
      wishBadge.textContent = wishlist.length;
      if (wishlist.length > 0) {
        wishBadge.classList.remove('hidden');
      } else {
        wishBadge.classList.add('hidden');
      }
    }

    // Track Order & Contact Forms
    function submitTrackOrder(e) {
      e.preventDefault();
      const id = document.getElementById('trackOrderInput').value.trim().toUpperCase();
      document.getElementById('trackResultId').textContent = id;
      document.getElementById('trackResult').classList.remove('hidden');
    }

    function submitContactForm(e) {
      e.preventDefault();
      e.target.reset();
      closeModal('contactModal');
      showToast('Message sent! Our team will reply shortly.');
    }

    // Modal & Toast Helpers
    function openModal(id) {
      document.getElementById(id).classList.remove('hidden');
      document.body.classList.add('overflow-hidden');
    }

    function closeModal(id) {
      document.getElementById(id).classList.add('hidden');
      document.body.classList.remove('overflow-hidden');
    }

    let toastTimer;
    function showToast(msg) {
      const toast = document.getElementById('toast');
      document.getElementById('toastMessage').textContent = msg;
      toast.classList.remove('opacity-0', 'translate-y-3');
      toast.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-3');
        toast.classList.remove('opacity-100', 'translate-y-0');
      }, 3000);
    }
  </script>
</body>
</html>
