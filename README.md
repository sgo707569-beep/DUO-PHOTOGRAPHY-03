```html
<!DOCTYPE html>
<html lang="ar" dir="rtl" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DUO PHOTOGRAPHY | التصوير الفوتوغرافي والسينمائي</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Tajawal & Cairo -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Tajawal:wght@300;400;500;700;800&display=swap" rel="stylesheet">
    
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        gold: {
                            400: '#E5C76B',
                            500: '#D4AF37',
                            600: '#AA8C2C',
                        },
                        obsidian: {
                            900: '#050505',
                            800: '#0a0a0a',
                            700: '#141414',
                            600: '#1f1f1f',
                        }
                    },
                    fontFamily: {
                        sans: ['Tajawal', 'Cairo', 'sans-serif'],
                        heading: ['Cairo', 'Tajawal', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #0a0a0a;
            color: #ffffff;
            font-family: 'Tajawal', sans-serif;
            overflow-x: hidden;
        }
        
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0a0a0a;
        }
        ::-webkit-scrollbar-thumb {
            background: #D4AF37;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #E5C76B;
        }

        /* Cinematic Gold Gradient Text */
        .text-gold-gradient {
            background: linear-gradient(135deg, #FFF3B0 0%, #D4AF37 50%, #997A15 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* Glassmorphism */
        .glass-panel {
            background: rgba(20, 20, 20, 0.75);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(212, 175, 55, 0.15);
        }

        /* Smooth Reveal Animation */
        .fade-in-up {
            animation: fadeInUp 0.8s ease-out forwards;
        }
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(24px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Lightbox Animation */
        .modal-enter {
            animation: modalFadeIn 0.3s ease-out forwards;
        }
        @keyframes modalFadeIn {
            from { opacity: 0; transform: scale(0.95); }
            to { opacity: 1; transform: scale(1); }
        }
    </style>
</head>
<body class="antialiased selection:bg-gold-500 selection:text-black">

    <!-- Toast Notification Container (No alert/confirm) -->
    <div id="toast-container" class="fixed top-24 left-4 right-4 md:left-6 md:right-auto md:w-96 z-[100] flex flex-col gap-3 pointer-events-none"></div>

    <!-- Navigation Bar -->
    <nav id="navbar" class="fixed w-full top-0 z-50 transition-all duration-300 glass-panel border-b border-gold-500/20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <!-- Logo SVG matching brand identity -->
                <a href="#home" class="flex items-center gap-3 group">
                    <div class="flex flex-col items-center">
                        <div class="flex items-center font-heading font-extrabold text-2xl tracking-widest leading-none">
                            <span class="text-white">D</span>
                            <span class="relative inline-flex items-center justify-center mx-0.5">
                                <span class="text-gold-500">U</span>
                                <!-- Golden Camera Lens inside U -->
                                <svg class="w-4 h-4 absolute -top-0.5 text-gold-400 group-hover:rotate-45 transition-transform duration-500" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                    <circle cx="12" cy="12" r="9" fill="#0a0a0a" stroke="#D4AF37" stroke-width="2"/>
                                    <circle cx="12" cy="12" r="4" fill="#D4AF37"/>
                                    <circle cx="13.5" cy="10.5" r="1" fill="#ffffff"/>
                                </svg>
                            </span>
                            <span class="text-white">O</span>
                        </div>
                        <span class="text-[9px] tracking-[0.28em] text-gray-300 mt-1 font-medium">PHOTOGRAPHY</span>
                    </div>
                </a>

                <!-- Desktop Menu -->
                <div class="hidden lg:flex items-center gap-7 text-sm font-medium">
                    <a href="#home" class="text-white hover:text-gold-500 transition-colors">الرئيسية</a>
                    <a href="#portfolio" class="text-gray-300 hover:text-gold-500 transition-colors">معرض الأعمال</a>
                    <a href="#team" class="text-gray-300 hover:text-gold-500 transition-colors">فريق المصورين</a>
                    <a href="#about" class="text-gray-300 hover:text-gold-500 transition-colors">من نحن</a>
                    <a href="#testimonials" class="text-gray-300 hover:text-gold-500 transition-colors">آراء العملاء</a>
                    <a href="#contact" class="text-gray-300 hover:text-gold-500 transition-colors">تواصل معنا</a>
                </div>

                <!-- Actions -->
                <div class="hidden sm:flex items-center gap-3">
                    <button onclick="openAdminModal()" class="px-4 py-2 text-xs font-semibold text-gray-300 hover:text-gold-500 border border-white/10 hover:border-gold-500/50 rounded-full transition-all flex items-center gap-2">
                        <i class="fa-solid fa-shield-halved"></i>
                        <span>لوحة الإدارة</span>
                    </button>
                    <a href="#booking" class="px-5 py-2.5 text-sm font-bold bg-gold-500 hover:bg-gold-400 text-black rounded-full transition-all shadow-lg shadow-gold-500/20">
                        احجز جلستك
                    </a>
                </div>

                <!-- Mobile Menu Button -->
                <button id="mobile-menu-btn" class="lg:hidden text-white p-2 text-xl hover:text-gold-500 transition-colors">
                    <i class="fa-solid fa-bars"></i>
                </button>
            </div>
        </div>

        <!-- Mobile Menu Dropdown -->
        <div id="mobile-menu" class="hidden lg:hidden bg-obsidian-800 border-b border-gold-500/20 px-4 pt-2 pb-6 space-y-3">
            <a href="#home" class="block py-2 text-white hover:text-gold-500">الرئيسية</a>
            <a href="#portfolio" class="block py-2 text-gray-300 hover:text-gold-500">معرض الأعمال</a>
            <a href="#team" class="block py-2 text-gray-300 hover:text-gold-500">فريق المصورين</a>
            <a href="#about" class="block py-2 text-gray-300 hover:text-gold-500">من نحن</a>
            <a href="#testimonials" class="block py-2 text-gray-300 hover:text-gold-500">آراء العملاء</a>
            <a href="#contact" class="block py-2 text-gray-300 hover:text-gold-500">تواصل معنا</a>
            <div class="pt-3 flex flex-col gap-2 border-t border-white/10">
                <a href="#booking" class="w-full text-center py-2.5 font-bold bg-gold-500 text-black rounded-xl">احجز جلسة تصوير</a>
                <button onclick="openAdminModal()" class="w-full text-center py-2.5 text-sm font-semibold text-gold-500 border border-gold-500/40 rounded-xl">
                    <i class="fa-solid fa-shield-halved ml-1"></i> لوحة تحكم الإدارة
                </button>
            </div>
        </div>
    </nav>

    <!-- 1. Hero Section -->
    <section id="home" class="relative min-h-screen flex items-center justify-center pt-20 overflow-hidden">
        <!-- Background Image with Cinematic Overlay -->
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&w=1920&q=80" 
                 alt="Cinematic Photography Background" 
                 class="w-full h-full object-cover object-center opacity-40 scale-105"
                 onerror="this.src='https://placehold.co/1920x1080/0a0a0a/D4AF37?text=DUO+PHOTOGRAPHY'">
            <div class="absolute inset-0 bg-gradient-to-t from-obsidian-800 via-obsidian-800/60 to-obsidian-900/80"></div>
        </div>

        <div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 text-center fade-in-up">
            <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full border border-gold-500/40 bg-black/50 backdrop-blur-sm mb-6">
                <span class="w-2 h-2 rounded-full bg-gold-500 animate-pulse"></span>
                <span class="text-gold-400 text-xs sm:text-sm font-semibold tracking-wide">استوديو التصوير الفوتوغرافي والسينمائي الفاخر</span>
            </div>

            <h1 class="font-heading text-4xl sm:text-6xl lg:text-7xl font-extrabold leading-tight mb-6">
                <span class="text-white block mb-2">DUO PHOTOGRAPHY</span>
                <span class="text-gold-gradient text-2xl sm:text-4xl lg:text-5xl font-bold block mt-3">
                    «نحن لا نلتقط الصور فقط، بل نحفظ أجمل لحظاتكم»
                </span>
            </h1>

            <p class="text-gray-300 text-base sm:text-lg max-w-2xl mx-auto mb-10 leading-relaxed">
                نحوّل مشاعركم ومناسباتكم الخاصة إلى تحف فنية خالدة بعدسات سينمائية احترافية وإضاءة مدروسة تعكس الفخامة والرقي في كل إطار.
            </p>

            <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
                <a href="#booking" class="w-full sm:w-auto px-8 py-4 bg-gold-500 hover:bg-gold-400 text-black font-bold rounded-full text-base transition-all shadow-xl shadow-gold-500/25 flex items-center justify-center gap-2">
                    <i class="fa-regular fa-calendar-check"></i>
                    <span>احجز جلسة تصوير</span>
                </a>
                <a href="#portfolio" class="w-full sm:w-auto px-8 py-4 bg-white/5 hover:bg-white/10 text-white border border-white/20 hover:border-gold-500/60 font-semibold rounded-full text-base transition-all backdrop-blur-sm flex items-center justify-center gap-2">
                    <i class="fa-regular fa-images"></i>
                    <span>استكشف الأعمال</span>
                </a>
            </div>

            <!-- Stats Row -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4 sm:gap-8 mt-16 pt-10 border-t border-white/10">
                <div>
                    <div class="text-3xl font-heading font-bold text-gold-500">+500</div>
                    <div class="text-xs sm:text-sm text-gray-400 mt-1">مناسبة تم توثيقها</div>
                </div>
                <div>
                    <div class="text-3xl font-heading font-bold text-gold-500">+120</div>
                    <div class="text-xs sm:text-sm text-gray-400 mt-1">فيديو سينمائي</div>
                </div>
                <div>
                    <div class="text-3xl font-heading font-bold text-gold-500">4K</div>
                    <div class="text-xs sm:text-sm text-gray-400 mt-1">جودة تصوير فائقة</div>
                </div>
                <div>
                    <div class="text-3xl font-heading font-bold text-gold-500">100%</div>
                    <div class="text-xs sm:text-sm text-gray-400 mt-1">رضا العملاء</div>
                </div>
            </div>
        </div>
    </section>

    <!-- 2. Portfolio Gallery Section -->
    <section id="portfolio" class="py-24 bg-obsidian-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-12">
                <span class="text-gold-500 text-sm font-bold tracking-widest uppercase">إبداعاتنا</span>
                <h2 class="font-heading text-3xl sm:text-4xl font-extrabold text-white mt-2 mb-4">معرض الأعمال</h2>
                <p class="text-gray-400">مجموعة مختارة من أحدث جلسات التصوير الفوتوغرافي والأعمال السينمائية التي أبدعتها عدسات فريقنا.</p>
            </div>

            <!-- Filter Buttons -->
            <div id="portfolio-filters" class="flex flex-wrap justify-center gap-2 sm:gap-3 mb-12">
                <button data-filter="الكل" class="filter-btn active px-5 py-2.5 rounded-full text-sm font-bold bg-gold-500 text-black transition-all">الكل</button>
                <button data-filter="تصوير الأعراس" class="filter-btn px-5 py-2.5 rounded-full text-sm font-medium bg-obsidian-700 text-gray-300 hover:text-gold-500 border border-white/10 transition-all">تصوير الأعراس</button>
                <button data-filter="تصوير الخطوبة" class="filter-btn px-5 py-2.5 rounded-full text-sm font-medium bg-obsidian-700 text-gray-300 hover:text-gold-500 border border-white/10 transition-all">تصوير الخطوبة</button>
                <button data-filter="تصوير أعياد الميلاد" class="filter-btn px-5 py-2.5 rounded-full text-sm font-medium bg-obsidian-700 text-gray-300 hover:text-gold-500 border border-white/10 transition-all">تصوير أعياد الميلاد</button>
                <button data-filter="تصوير الفاتحة" class="filter-btn px-5 py-2.5 rounded-full text-sm font-medium bg-obsidian-700 text-gray-300 hover:text-gold-500 border border-white/10 transition-all">تصوير الفاتحة</button>
                <button data-filter="جلسات التصوير الشخصية" class="filter-btn px-5 py-2.5 rounded-full text-sm font-medium bg-obsidian-700 text-gray-300 hover:text-gold-500 border border-white/10 transition-all">جلسات شخصية</button>
                <button data-filter="تصوير المنتجات والإعلانات" class="filter-btn px-5 py-2.5 rounded-full text-sm font-medium bg-obsidian-700 text-gray-300 hover:text-gold-500 border border-white/10 transition-all">منتجات وإعلانات</button>
                <button data-filter="تصوير الفيديوهات السينمائية" class="filter-btn px-5 py-2.5 rounded-full text-sm font-medium bg-obsidian-700 text-gray-300 hover:text-gold-500 border border-white/10 transition-all">فيديو سينمائي</button>
            </div>

            <!-- Gallery Grid -->
            <div id="portfolio-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Populated dynamically via JS -->
            </div>
        </div>
    </section>

    <!-- 3. Photographers Team Section -->
    <section id="team" class="py-24 bg-obsidian-800 border-t border-white/5">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-16">
                <span class="text-gold-500 text-sm font-bold tracking-widest uppercase">صنّاع الجمال</span>
                <h2 class="font-heading text-3xl sm:text-4xl font-extrabold text-white mt-2 mb-4">فريق المصورين</h2>
                <p class="text-gray-400">نخبة من المصورين والمخرجين الشغوفين الذين يجمعون بين الخبرة التقنية والنظرة الفنية الراقية.</p>
            </div>

            <div id="team-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Populated dynamically via JS -->
            </div>
        </div>
    </section>

    <!-- 4. About Us Section -->
    <section id="about" class="py-24 bg-obsidian-900 border-t border-white/5">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                <div class="relative">
                    <div class="rounded-3xl overflow-hidden border border-gold-500/30 shadow-2xl shadow-gold-500/10">
                        <img src="https://images.unsplash.com/photo-1542038784456-1ea8e935640e?auto=format&fit=crop&w=1000&q=80" 
                             alt="DUO Studio Equipment" 
                             class="w-full h-[420px] object-cover"
                             onerror="this.src='https://placehold.co/800x600/141414/D4AF37?text=DUO+STUDIO'">
                    </div>
                    <div class="absolute -bottom-6 -left-6 bg-obsidian-700 border border-gold-500/40 p-6 rounded-2xl shadow-xl hidden sm:block">
                        <div class="text-gold-500 font-heading text-2xl font-bold">+7 سنوات</div>
                        <div class="text-gray-300 text-sm">من الخبرة والإبداع البصري</div>
                    </div>
                </div>

                <div class="space-y-6">
                    <span class="text-gold-500 text-sm font-bold tracking-widest uppercase">من نحن</span>
                    <h2 class="font-heading text-3xl sm:text-4xl font-extrabold text-white leading-snug">
                        شغفنا هو تحويل <span class="text-gold-gradient">لحظاتكم العابرة</span> إلى ذكريات خالدة
                    </h2>
                    <p class="text-gray-300 leading-relaxed">
                        في <strong>DUO PHOTOGRAPHY</strong>، نؤمن بأن كل صورة تحكي قصة وكل إطار يحمل إحساساً لا يُنسى. انطلقنا برؤية تهدف إلى تقديم تجربة تصوير استثنائية تجمع بين الفخامة السينمائية واللمسة الفنية الأصيلة.
                    </p>
                    <p class="text-gray-400 leading-relaxed">
                        نستخدم أحدث الكاميرات والعدسات الاحترافية وتقنيات الإضاءة المتطورة لنضمن لكم نتائج تفوق التوقعات في جميع مناسباتكم، سواء كانت أعراساً، خطوبات، فاتحة، أعياد ميلاد، أو حملات إعلانية للعلامات التجارية.
                    </p>
                    
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                        <div class="flex items-start gap-3 p-4 rounded-2xl bg-obsidian-800 border border-white/5">
                            <i class="fa-solid fa-camera-retro text-gold-500 text-xl mt-1"></i>
                            <div>
                                <h4 class="font-bold text-white">معدات عالمية</h4>
                                <p class="text-xs text-gray-400 mt-1">أحدث كاميرات وعدسات السينما بدقة 4K.</p>
                            </div>
                        </div>
                        <div class="flex items-start gap-3 p-4 rounded-2xl bg-obsidian-800 border border-white/5">
                            <i class="fa-solid fa-wand-magic-sparkles text-gold-500 text-xl mt-1"></i>
                            <div>
                                <h4 class="font-bold text-white">مونتاج ومعالجة</h4>
                                <p class="text-xs text-gray-400 mt-1">تلوين سينمائي فاخر ومعالجة احترافية للصور.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 5. Booking System Section -->
    <section id="booking" class="py-24 bg-obsidian-800 border-t border-white/5 relative">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-12">
                <span class="text-gold-500 text-sm font-bold tracking-widest uppercase">احجز موعدك</span>
                <h2 class="font-heading text-3xl sm:text-4xl font-extrabold text-white mt-2 mb-4">نظام حجز خدمات التصوير</h2>
                <p class="text-gray-400">اختر نوع الخدمة واملأ البيانات التالية، وسيتم حفظ طلبك وتحويلك مباشرة إلى واتساب لتأكيد الحجز.</p>
            </div>

            <div class="glass-panel rounded-3xl p-6 sm:p-10 shadow-2xl border border-gold-500/20">
                <form id="booking-form" class="space-y-6">
                    <!-- Service Quick Select -->
                    <div>
                        <label class="block text-sm font-semibold text-gold-400 mb-3">اختر نوع الخدمة المطلوبة</label>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3" id="service-chips">
                            <button type="button" data-service="تصوير عرس" class="service-chip p-3 rounded-xl border border-gold-500 bg-gold-500/15 text-gold-400 text-sm font-bold transition-all">تصوير عرس</button>
                            <button type="button" data-service="تصوير خطوبة" class="service-chip p-3 rounded-xl border border-white/10 bg-obsidian-700 text-gray-300 hover:border-gold-500/50 text-sm font-medium transition-all">تصوير خطوبة</button>
                            <button type="button" data-service="تصوير فاتحة" class="service-chip p-3 rounded-xl border border-white/10 bg-obsidian-700 text-gray-300 hover:border-gold-500/50 text-sm font-medium transition-all">تصوير فاتحة</button>
                            <button type="button" data-service="عيد ميلاد" class="service-chip p-3 rounded-xl border border-white/10 bg-obsidian-700 text-gray-300 hover:border-gold-500/50 text-sm font-medium transition-all">عيد ميلاد</button>
                            <button type="button" data-service="جلسة شخصية" class="service-chip p-3 rounded-xl border border-white/10 bg-obsidian-700 text-gray-300 hover:border-gold-500/50 text-sm font-medium transition-all">جلسة شخصية</button>
                            <button type="button" data-service="تصوير إعلاني ومنتجات" class="service-chip p-3 rounded-xl border border-white/10 bg-obsidian-700 text-gray-300 hover:border-gold-500/50 text-sm font-medium transition-all">تصوير إعلاني</button>
                            <button type="button" data-service="فيديو سينمائي" class="service-chip p-3 rounded-xl border border-white/10 bg-obsidian-700 text-gray-300 hover:border-gold-500/50 text-sm font-medium transition-all col-span-2">فيديو سينمائي</button>
                        </div>
                        <input type="hidden" id="booking-service" value="تصوير عرس" required>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                        <div>
                            <label class="block text-sm font-medium text-gray-300 mb-2">الاسم الكامل *</label>
                            <input type="text" id="booking-name" required placeholder="أدخل اسمك الكامل"
                                   class="w-full px-4 py-3.5 rounded-xl bg-obsidian-900 border border-white/10 focus:border-gold-500 text-white outline-none transition-all">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-300 mb-2">رقم الهاتف *</label>
                            <input type="tel" id="booking-phone" required placeholder="05XX XX XX XX"
                                   class="w-full px-4 py-3.5 rounded-xl bg-obsidian-900 border border-white/10 focus:border-gold-500 text-white outline-none transition-all" dir="ltr">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                        <div>
                            <label class="block text-sm font-medium text-gray-300 mb-2">تاريخ المناسبة *</label>
                            <input type="date" id="booking-date" required
                                   class="w-full px-4 py-3.5 rounded-xl bg-obsidian-900 border border-white/10 focus:border-gold-500 text-white outline-none transition-all">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-300 mb-2">مكان التصوير *</label>
                            <input type="text" id="booking-location" required placeholder="المدينة / القاعة / الاستوديو"
                                   class="w-full px-4 py-3.5 rounded-xl bg-obsidian-900 border border-white/10 focus:border-gold-500 text-white outline-none transition-all">
                        </div>
                    </div>

                    <div>
                        <label class="block text-sm font-medium text-gray-300 mb-2">تفاصيل إضافية</label>
                        <textarea id="booking-notes" rows="3" placeholder="أضف أي ملاحظات أو طلبات خاصة (عدد الساعات، التصوير الجوي، إلخ...)"
                                  class="w-full px-4 py-3.5 rounded-xl bg-obsidian-900 border border-white/10 focus:border-gold-500 text-white outline-none transition-all resize-none"></textarea>
                    </div>

                    <button type="submit" id="booking-submit-btn" class="w-full py-4 bg-gold-500 hover:bg-gold-400 text-black font-extrabold text-lg rounded-xl transition-all shadow-lg shadow-gold-500/20 flex items-center justify-center gap-3">
                        <i class="fa-brands fa-whatsapp text-2xl"></i>
                        <span>إرسال طلب الحجز عبر واتساب</span>
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- 6. Testimonials Section -->
    <section id="testimonials" class="py-24 bg-obsidian-900 border-t border-white/5">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-16">
                <span class="text-gold-500 text-sm font-bold tracking-widest uppercase">ثقة عملائنا</span>
                <h2 class="font-heading text-3xl sm:text-4xl font-extrabold text-white mt-2 mb-4">آراء العملاء</h2>
                <p class="text-gray-400">نفخر بكل كلمة جميلة يشاركنا إياها عملاؤنا بعد تجربتهم مع فريق DUO PHOTOGRAPHY.</p>
            </div>

            <!-- Reviews Grid -->
            <div id="reviews-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 mb-16">
                <!-- Populated dynamically via JS -->
            </div>

            <!-- Add Review Form -->
            <div class="max-w-2xl mx-auto glass-panel rounded-3xl p-6 sm:p-8 border border-gold-500/20">
                <h3 class="font-heading text-xl font-bold text-white mb-6 text-center">شاركنا رأيك وتجربتك معنا</h3>
                <form id="review-form" class="space-y-4">
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <input type="text" id="review-name" required placeholder="الاسم الكريم"
                               class="w-full px-4 py-3 rounded-xl bg-obsidian-900 border border-white/10 focus:border-gold-500 text-white outline-none">
                        <select id="review-rating" class="w-full px-4 py-3 rounded-xl bg-obsidian-900 border border-white/10 focus:border-gold-500 text-gold-400 outline-none">
                            <option value="5">⭐⭐⭐⭐⭐ (ممتاز - 5/5)</option>
                            <option value="4">⭐⭐⭐⭐ (جيد جداً - 4/5)</option>
                            <option value="3">⭐⭐⭐ (جيد - 3/5)</option>
                        </select>
                    </div>
                    <textarea id="review-comment" rows="3" required placeholder="اكتب انطباعك عن الخدمة وجودة الصور..."
                              class="w-full px-4 py-3 rounded-xl bg-obsidian-900 border border-white/10 focus:border-gold-500 text-white outline-none resize-none"></textarea>
                    <button type="submit" class="w-full py-3 bg-white/10 hover:bg-gold-500 hover:text-black text-gold-400 border border-gold-500/40 font-bold rounded-xl transition-all">
                        نشر التقييم
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- 7. Contact Us & Footer -->
    <footer id="contact" class="bg-obsidian-800 border-t border-gold-500/20 pt-20 pb-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-12 mb-16">
                <!-- Brand Info -->
                <div class="space-y-4">
                    <div class="flex flex-col items-start">
                        <div class="flex items-center font-heading font-extrabold text-3xl tracking-widest">
                            <span class="text-white">D</span>
                            <span class="text-gold-500 mx-0.5">U</span>
                            <span class="text-white">O</span>
                        </div>
                        <span class="text-xs tracking-[0.28em] text-gray-400">PHOTOGRAPHY</span>
                    </div>
                    <p class="text-gray-400 text-sm leading-relaxed">
                        استوديو متخصص في التصوير الفوتوغرافي وتصوير الفيديو السينمائي للأعراس والمناسبات والمنتجات بأعلى معايير الجودة والإبداع.
                    </p>
                    <div class="flex items-center gap-3 pt-2">
                        <a href="https://wa.me/213551812990" target="_blank" class="w-10 h-10 rounded-full bg-obsidian-700 border border-white/10 flex items-center justify-center text-gray-300 hover:bg-gold-500 hover:text-black transition-all">
                            <i class="fa-brands fa-whatsapp text-lg"></i>
                        </a>
                        <a href="#" target="_blank" class="w-10 h-10 rounded-full bg-obsidian-700 border border-white/10 flex items-center justify-center text-gray-300 hover:bg-gold-500 hover:text-black transition-all">
                            <i class="fa-brands fa-instagram text-lg"></i>
                        </a>
                        <a href="#" target="_blank" class="w-10 h-10 rounded-full bg-obsidian-700 border border-white/10 flex items-center justify-center text-gray-300 hover:bg-gold-500 hover:text-black transition-all">
                            <i class="fa-brands fa-facebook-f text-lg"></i>
                        </a>
                    </div>
                </div>

                <!-- Contact Info -->
                <div class="space-y-4">
                    <h4 class="font-heading text-lg font-bold text-white border-b border-gold-500/30 pb-2 inline-block">معلومات التواصل</h4>
                    <ul class="space-y-3 text-sm text-gray-300">
                        <li class="flex items-center gap-3">
                            <i class="fa-solid fa-phone text-gold-500 w-5"></i>
                            <a href="tel:0551812990" class="hover:text-gold-400 transition-colors" dir="ltr">0551 81 29 90</a>
                        </li>
                        <li class="flex items-center gap-3">
                            <i class="fa-brands fa-whatsapp text-gold-500 w-5"></i>
                            <a href="https://wa.me/213551812990" target="_blank" class="hover:text-gold-400 transition-colors" dir="ltr">+213 551 81 29 90</a>
                        </li>
                        <li class="flex items-center gap-3">
                            <i class="fa-solid fa-location-dot text-gold-500 w-5"></i>
                            <span>الأغواط، الجزائر (نغطي جميع الولايات)</span>
                        </li>
                        <li class="flex items-center gap-3">
                            <i class="fa-regular fa-clock text-gold-500 w-5"></i>
                            <span>يومياً من 09:00 صباحاً حتى 21:00 مساءً</span>
                        </li>
                    </ul>
                </div>

                <!-- Location Card -->
                <div class="glass-panel rounded-2xl p-5 border border-gold-500/20 flex flex-col justify-between">
                    <div>
                        <h4 class="font-heading text-base font-bold text-white mb-2 flex items-center gap-2">
                            <i class="fa-solid fa-map-location-dot text-gold-500"></i>
                            موقع الاستوديو
                        </h4>
                        <p class="text-xs text-gray-400 mb-4">يسعدنا استقبالكم في استوديو DUO PHOTOGRAPHY لمناقشة تفاصيل مناسبتكم القادمة.</p>
                    </div>
                    <a href="https://maps.google.com/?q=Laghouat,Algeria" target="_blank" class="w-full py-2.5 text-center rounded-xl bg-gold-500/15 hover:bg-gold-500 text-gold-400 hover:text-black border border-gold-500/40 text-sm font-bold transition-all">
                        فتح الموقع على خرائط Google
                    </a>
                </div>
            </div>

            <div class="text-center pt-8 border-t border-white/10 text-xs text-gray-500">
                <p>جميع الحقوق محفوظة © 2026 <span class="text-gold-500 font-bold">DUO PHOTOGRAPHY</span>. صُمم بشغف لتوثيق أجمل اللحظات.</p>
            </div>
        </div>
    </footer>

    <!-- Lightbox Modal for Portfolio Images -->
    <div id="lightbox-modal" class="fixed inset-0 z-[90] hidden bg-black/95 backdrop-blur-md flex items-center justify-center p-4">
        <button onclick="closeLightbox()" class="absolute top-6 left-6 w-12 h-12 rounded-full bg-white/10 hover:bg-gold-500 text-white hover:text-black flex items-center justify-center text-xl transition-all">
            <i class="fa-solid fa-xmark"></i>
        </button>
        <div class="max-w-5xl w-full modal-enter text-center">
            <img id="lightbox-img" src="" alt="" class="max-h-[75vh] mx-auto rounded-2xl border border-gold-500/30 shadow-2xl">
            <h3 id="lightbox-title" class="text-xl font-bold text-white mt-4"></h3>
            <span id="lightbox-category" class="text-sm text-gold-400"></span>
        </div>
    </div>

    <!-- Admin Dashboard Modal -->
    <div id="admin-modal" class="fixed inset-0 z-[80] hidden bg-black/90 backdrop-blur-md overflow-y-auto p-4 sm:p-6">
        <div class="max-w-5xl mx-auto my-8 bg-obsidian-800 border border-gold-500/30 rounded-3xl overflow-hidden shadow-2xl modal-enter">
            <!-- Admin Header -->
            <div class="bg-obsidian-900 px-6 py-4 border-b border-white/10 flex justify-between items-center">
                <div class="flex items-center gap-3">
                    <i class="fa-solid fa-shield-halved text-gold-500 text-xl"></i>
                    <h3 class="font-heading font-bold text-lg text-white">لوحة تحكم الإدارة - DUO PHOTOGRAPHY</h3>
                </div>
                <button onclick="closeAdminModal()" class="w-9 h-9 rounded-full bg-white/5 hover:bg-red-500/20 text-gray-400 hover:text-red-400 flex items-center justify-center transition-all">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <!-- Admin Login View -->
            <div id="admin-login-view" class="p-8 sm:p-12 max-w-md mx-auto text-center">
                <div class="w-16 h-16 mx-auto rounded-2xl bg-gold-500/10 border border-gold-500/40 flex items-center justify-center mb-6">
                    <i class="fa-solid fa-lock text-gold-500 text-2xl"></i>
                </div>
                <h4 class="font-heading text-2xl font-bold text-white mb-2">تسجيل دخول المدير</h4>
                <p class="text-xs text-gray-400 mb-6">أدخل بيانات الدخول لإدارة الأعمال والحجوزات والمصورين.</p>
                
                <form id="admin-login-form" class="space-y-4 text-right">
                    <div>
                        <label class="text-xs text-gray-400 block mb-1">البريد الإلكتروني</label>
                        <input type="email" id="admin-email" required placeholder="admin@duophotography.com"
                               class="w-full px-4 py-3 rounded-xl bg-obsidian-900 border border-white/10 focus:border-gold-500 text-white outline-none" dir="ltr">
                    </div>
                    <div>
                        <label class="text-xs text-gray-400 block mb-1">كلمة المرور</label>
                        <input type="password" id="admin-password" required placeholder="••••••••"
                               class="w-full px-4 py-3 rounded-xl bg-obsidian-900 border border-white/10 focus:border-gold-500 text-white outline-none" dir="ltr">
                    </div>
                    <button type="submit" class="w-full py-3 bg-gold-500 hover:bg-gold-400 text-black font-bold rounded-xl transition-all">
                        دخول آمن إلى لوحة التحكم
                    </button>
                    <p class="text-[11px] text-gray-500 text-center pt-2">
                        ملاحظة للمعاينة: يمكنك استخدام أي بريد إلكتروني مع كلمة مرور (مثلاً: <code class="text-gold-400">duo2026</code>) أو تسجيل الدخول عبر Firebase Auth.
                    </p>
                </form>
            </div>

            <!-- Admin Dashboard Content View -->
            <div id="admin-dashboard-view" class="hidden p-6">
                <!-- Tabs -->
                <div class="flex flex-wrap gap-2 border-b border-white/10 pb-4 mb-6">
                    <button onclick="switchAdminTab('bookings')" class="admin-tab-btn px-4 py-2 rounded-xl text-sm font-bold bg-gold-500 text-black" data-tab="bookings">
                        <i class="fa-regular fa-calendar-check ml-1"></i> طلبات الحجز
                    </button>
                    <button onclick="switchAdminTab('portfolio')" class="admin-tab-btn px-4 py-2 rounded-xl text-sm font-medium bg-obsidian-700 text-gray-300" data-tab="portfolio">
                        <i class="fa-regular fa-images ml-1"></i> إدارة المعرض
                    </button>
                    <button onclick="switchAdminTab('team')" class="admin-tab-btn px-4 py-2 rounded-xl text-sm font-medium bg-obsidian-700 text-gray-300" data-tab="team">
                        <i class="fa-solid fa-users ml-1"></i> فريق المصورين
                    </button>
                    <button onclick="switchAdminTab('reviews')" class="admin-tab-btn px-4 py-2 rounded-xl text-sm font-medium bg-obsidian-700 text-gray-300" data-tab="reviews">
                        <i class="fa-regular fa-star ml-1"></i> التقييمات
                    </button>
                    <button onclick="adminLogout()" class="mr-auto px-4 py-2 rounded-xl text-xs font-bold bg-red-500/10 text-red-400 border border-red-500/30 hover:bg-red-500 hover:text-white transition-all">
                        تسجيل الخروج
                    </button>
                </div>

                <!-- Tab: Bookings -->
                <div id="tab-bookings" class="admin-tab-content">
                    <h4 class="font-bold text-white mb-4">طلبات الحجز الواردة</h4>
                    <div id="admin-bookings-list" class="space-y-3 max-h-[55vh] overflow-y-auto pr-1"></div>
                </div>

                <!-- Tab: Portfolio -->
                <div id="tab-portfolio" class="admin-tab-content hidden">
                    <form id="admin-add-portfolio-form" class="bg-obsidian-900 p-4 rounded-2xl border border-white/10 mb-6 grid grid-cols-1 sm:grid-cols-4 gap-3">
                        <input type="text" id="new-photo-title" required placeholder="عنوان العمل" class="px-3 py-2 rounded-xl bg-obsidian-800 border border-white/10 text-white text-sm outline-none">
                        <select id="new-photo-category" class="px-3 py-2 rounded-xl bg-obsidian-800 border border-white/10 text-white text-sm outline-none">
                            <option value="تصوير الأعراس">تصوير الأعراس</option>
                            <option value="تصوير الخطوبة">تصوير الخطوبة</option>
                            <option value="تصوير أعياد الميلاد">تصوير أعياد الميلاد</option>
                            <option value="تصوير الفاتحة">تصوير الفاتحة</option>
                            <option value="جلسات التصوير الشخصية">جلسات التصوير الشخصية</option>
                            <option value="تصوير المنتجات والإعلانات">تصوير المنتجات والإعلانات</option>
                            <option value="تصوير الفيديوهات السينمائية">تصوير الفيديوهات السينمائية</option>
                        </select>
                        <input type="url" id="new-photo-url" required placeholder="رابط الصورة (URL)" class="px-3 py-2 rounded-xl bg-obsidian-800 border border-white/10 text-white text-sm outline-none" dir="ltr">
                        <button type="submit" class="py-2 bg-gold-500 text-black font-bold rounded-xl text-sm hover:bg-gold-400">إضافة للمعرض</button>
                    </form>
                    <div id="admin-portfolio-list" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4 max-h-[45vh] overflow-y-auto"></div>
                </div>

                <!-- Tab: Team -->
                <div id="tab-team" class="admin-tab-content hidden">
                    <form id="admin-add-team-form" class="bg-obsidian-900 p-4 rounded-2xl border border-white/10 mb-6 grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <input type="text" id="new-member-name" required placeholder="اسم المصور" class="px-3 py-2 rounded-xl bg-obsidian-800 border border-white/10 text-white text-sm outline-none">
                        <input type="text" id="new-member-role" required placeholder="التخصص (مثلاً: مصور أعراس)" class="px-3 py-2 rounded-xl bg-obsidian-800 border border-white/10 text-white text-sm outline-none">
                        <input type="url" id="new-member-img" required placeholder="رابط صورة المصور (URL)" class="px-3 py-2 rounded-xl bg-obsidian-800 border border-white/10 text-white text-sm outline-none" dir="ltr">
                        <input type="text" id="new-member-bio" required placeholder="نبذة مختصرة عن المصور" class="px-3 py-2 rounded-xl bg-obsidian-800 border border-white/10 text-white text-sm outline-none">
                        <button type="submit" class="sm:col-span-2 py-2 bg-gold-500 text-black font-bold rounded-xl text-sm hover:bg-gold-400">إضافة مصور للفريق</button>
                    </form>
                    <div id="admin-team-list" class="space-y-3 max-h-[45vh] overflow-y-auto"></div>
                </div>

                <!-- Tab: Reviews -->
                <div id="tab-reviews" class="admin-tab-content hidden">
                    <h4 class="font-bold text-white mb-4">إدارة تقييمات العملاء</h4>
                    <div id="admin-reviews-list" class="space-y-3 max-h-[55vh] overflow-y-auto"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- Main Application Script with Firebase Integration -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, addDoc, onSnapshot, deleteDoc, doc, updateDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Default Data (Displayed immediately before Firestore loads or when empty)
        const DEFAULT_PORTFOLIO = [
            { id: 'def1', title: 'ليلة العمر - حفل زفاف ملكي', category: 'تصوير الأعراس', url: 'https://images.unsplash.com/photo-1511285560929-80b456fea0bc?auto=format&fit=crop&w=800&q=80' },
            { id: 'def2', title: 'جلسة خطوبة سينمائية', category: 'تصوير الخطوبة', url: 'https://images.unsplash.com/photo-1522673607200-164d1b6ce486?auto=format&fit=crop&w=800&q=80' },
            { id: 'def3', title: 'جلسة بورتريه احترافية', category: 'جلسات التصوير الشخصية', url: 'https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=800&q=80' },
            { id: 'def4', title: 'إعلان عطر فاخر', category: 'تصوير المنتجات والإعلانات', url: 'https://images.unsplash.com/photo-1523293182086-7651a899d37f?auto=format&fit=crop&w=800&q=80' },
            { id: 'def5', title: 'توثيق حفل عيد ميلاد', category: 'تصوير أعياد الميلاد', url: 'https://images.unsplash.com/photo-1530103862676-de8c9debad1d?auto=format&fit=crop&w=800&q=80' },
            { id: 'def6', title: 'تغطية فيديو سينمائي 4K', category: 'تصوير الفيديوهات السينمائية', url: 'https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?auto=format&fit=crop&w=800&q=80' }
        ];

        const DEFAULT_TEAM = [
            {
                id: 'tm1',
                name: 'مصور DUO الرئيسي',
                role: 'مصور فوتوغرافي ومخرج سينمائي',
                bio: 'متخصص في توثيق الأعراس والمناسبات الخاصة بعدسة سينمائية احترافية وتقنيات إضاءة متقدمة.',
                image: 'https://images.unsplash.com/photo-1554048612-b6a482bc67e5?auto=format&fit=crop&w=600&q=80'
            },
            {
                id: 'tm2',
                name: 'أمين بن علي',
                role: 'مختص تصوير المنتجات والإعلانات',
                bio: 'خبرة واسعة في الإخراج البصري وتصوير العلامات التجارية بأسلوب عصري فاخر.',
                image: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=600&q=80'
            },
            {
                id: 'tm3',
                name: 'ياسين م.',
                role: 'محرر فيديو ومصمم ألوان (Colorist)',
                bio: 'مسؤول عن المونتاج السينمائي والتلوين لإخراج أفلام الأعراس والمناسبات بأبهى صورة.',
                image: 'https://images.unsplash.com/photo-1500648767791-00dcc994a43e?auto=format&fit=crop&w=600&q=80'
            }
        ];

        const DEFAULT_REVIEWS = [
            { id: 'rv1', name: 'محمد و سارة', rating: 5, comment: 'عمل أكثر من رائع! فريق محترف جداً وتعامل راقٍ. الصور والفيديو كانت بجودة سينمائية فاقت كل توقعاتنا.' },
            { id: 'rv2', name: 'عبد الرحمن ق.', rating: 5, comment: 'تعاملت مع DUO PHOTOGRAPHY لتصوير منتجات متجري وكانت النتيجة مذهلة وساهمت في رفع المبيعات.' },
            { id: 'rv3', name: 'أحمد بلقاسم', rating: 5, comment: 'التزام تام بالمواعيد وإبداع في الزوايا والإضاءة. أنصح بهم بشدة لكل من يبحث عن التميز.' }
        ];

        // Global App State
        let portfolioData = [...DEFAULT_PORTFOLIO];
        let teamData = [...DEFAULT_TEAM];
        let reviewsData = [...DEFAULT_REVIEWS];
        let bookingsData = [];
        let activeFilter = 'الكل';
        let isAdminLoggedIn = false;

        // Firebase Setup (Safe Initialization)
        let db = null;
        let auth = null;
        let currentUser = null;
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'duo-photography-app';

        async function initFirebase() {
            try {
                if (typeof __firebase_config !== 'undefined') {
                    const firebaseConfig = JSON.parse(__firebase_config);
                    const app = initializeApp(firebaseConfig);
                    db = getFirestore(app);
                    auth = getAuth(app);

                    if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                        const cred = await signInWithCustomToken(auth, __initial_auth_token);
                        currentUser = cred.user;
                    } else {
                        const cred = await signInAnonymously(auth);
                        currentUser = cred.user;
                    }

                    subscribeToFirestore();
                }
            } catch (err) {
                console.warn('Firebase running in fallback/local display mode:', err.message);
            }
        }

        function subscribeToFirestore() {
            if (!db || !currentUser) return;

            // Portfolio Collection
            onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'portfolio'), (snap) => {
                if (!snap.empty) {
                    portfolioData = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                }
                renderPortfolio();
                renderAdminPortfolio();
            }, (err) => console.error(err));

            // Team Collection
            onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'team'), (snap) => {
                if (!snap.empty) {
                    teamData = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                }
                renderTeam();
                renderAdminTeam();
            }, (err) => console.error(err));

            // Reviews Collection
            onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'reviews'), (snap) => {
                if (!snap.empty) {
                    reviewsData = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                }
                renderReviews();
                renderAdminReviews();
            }, (err) => console.error(err));

            // Bookings Collection
            onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'bookings'), (snap) => {
                bookingsData = snap.docs.map(d => ({ id: d.id, ...d.data() })).sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
                renderAdminBookings();
            }, (err) => console.error(err));
        }

        // Toast Helper (No alert)
        window.showToast = function(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const colors = type === 'success' 
                ? 'bg-obsidian-800 border-gold-500 text-gold-400' 
                : 'bg-obsidian-800 border-red-500 text-red-400';
            const icon = type === 'success' ? 'fa-circle-check' : 'fa-circle-exclamation';

            toast.className = `pointer-events-auto flex items-center gap-3 px-4 py-3.5 rounded-2xl border shadow-2xl text-sm font-bold fade-in-up ${colors}`;
            toast.innerHTML = `<i class="fa-solid ${icon} text-lg"></i><span>${message}</span>`;
            container.appendChild(toast);

            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateY(-10px)';
                toast.style.transition = 'all 0.3s ease';
                setTimeout(() => toast.remove(), 300);
            }, 4000);
        };

        // Render Portfolio Grid
        function renderPortfolio() {
            const grid = document.getElementById('portfolio-grid');
            const filtered = activeFilter === 'الكل' 
                ? portfolioData 
                : portfolioData.filter(item => item.category === activeFilter);

            if (filtered.length === 0) {
                grid.innerHTML = `<div class="col-span-full text-center py-12 text-gray-500">لا توجد أعمال مضافة في هذا التصنيف حالياً.</div>`;
                return;
            }

            grid.innerHTML = filtered.map(item => `
                <div onclick="openLightbox('${item.url}', '${item.title}', '${item.category}')" 
                     class="group relative h-80 rounded-2xl overflow-hidden cursor-pointer border border-white/10 hover:border-gold-500/60 transition-all duration-500">
                    <img src="${item.url}" alt="${item.title}" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700"
                         onerror="this.src='https://placehold.co/600x600/141414/D4AF37?text=DUO'">
                    <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/20 to-transparent opacity-80 group-hover:opacity-100 transition-opacity flex flex-col justify-end p-6">
                        <span class="text-gold-400 text-xs font-bold mb-1">${item.category}</span>
                        <h3 class="text-white font-heading font-bold text-lg">${item.title}</h3>
                        <div class="mt-3 flex items-center gap-2 text-xs text-gray-300 opacity-0 group-hover:opacity-100 transition-opacity">
                            <i class="fa-solid fa-expand text-gold-500"></i>
                            <span>اضغط للمعاينة بالحجم الكامل</span>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // Render Team Grid
        function renderTeam() {
            const grid = document.getElementById('team-grid');
            grid.innerHTML = teamData.map(member => `
                <div class="glass-panel rounded-3xl overflow-hidden border border-white/10 hover:border-gold-500/40 transition-all group">
                    <div class="h-80 overflow-hidden relative">
                        <img src="${member.image}" alt="${member.name}" class="w-full h-full object-cover object-top group-hover:scale-105 transition-transform duration-500"
                             onerror="this.src='https://placehold.co/500x600/141414/D4AF37?text=Photographer'">
                        <div class="absolute inset-0 bg-gradient-to-t from-obsidian-800 via-transparent to-transparent"></div>
                    </div>
                    <div class="p-6 text-center -mt-6 relative z-10">
                        <h3 class="font-heading text-xl font-bold text-white">${member.name}</h3>
                        <span class="text-gold-500 text-xs font-bold block mt-1 mb-3">${member.role}</span>
                        <p class="text-gray-400 text-sm leading-relaxed mb-6">${member.bio}</p>
                        <div class="flex items-center justify-center gap-3">
                            <a href="#portfolio" class="px-4 py-2 rounded-full bg-white/5 hover:bg-gold-500 hover:text-black text-white text-xs font-bold border border-white/10 transition-all">أعماله</a>
                            <a href="https://wa.me/213551812990" target="_blank" class="px-4 py-2 rounded-full bg-gold-500/15 hover:bg-gold-500 text-gold-400 hover:text-black text-xs font-bold border border-gold-500/30 transition-all">
                                <i class="fa-brands fa-whatsapp ml-1"></i> تواصل
                            </a>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // Render Reviews Grid
        function renderReviews() {
            const grid = document.getElementById('reviews-grid');
            grid.innerHTML = reviewsData.map(rev => {
                const stars = '★'.repeat(Number(rev.rating) || 5) + '☆'.repeat(5 - (Number(rev.rating) || 5));
                return `
                    <div class="glass-panel p-6 rounded-2xl border border-white/10 flex flex-col justify-between">
                        <div>
                            <div class="text-gold-500 text-lg tracking-widest mb-3">${stars}</div>
                            <p class="text-gray-300 text-sm leading-relaxed italic mb-4">"${rev.comment}"</p>
                        </div>
                        <div class="flex items-center gap-3 pt-4 border-t border-white/5">
                            <div class="w-9 h-9 rounded-full bg-gold-500/20 text-gold-500 font-bold flex items-center justify-center text-sm">
                                ${rev.name.charAt(0)}
                            </div>
                            <div class="font-bold text-white text-sm">${rev.name}</div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        // Lightbox Controls
        window.openLightbox = function(url, title, category) {
            document.getElementById('lightbox-img').src = url;
            document.getElementById('lightbox-title').textContent = title;
            document.getElementById('lightbox-category').textContent = category;
            document.getElementById('lightbox-modal').classList.remove('hidden');
        };
        window.closeLightbox = function() {
            document.getElementById('lightbox-modal').classList.add('hidden');
        };

        // Admin Modal Controls
        window.openAdminModal = function() {
            document.getElementById('admin-modal').classList.remove('hidden');
            if (isAdminLoggedIn) {
                document.getElementById('admin-login-view').classList.add('hidden');
                document.getElementById('admin-dashboard-view').classList.remove('hidden');
                renderAdminBookings();
                renderAdminPortfolio();
                renderAdminTeam();
                renderAdminReviews();
            }
        };
        window.closeAdminModal = function() {
            document.getElementById('admin-modal').classList.add('hidden');
        };

        window.switchAdminTab = function(tabName) {
            document.querySelectorAll('.admin-tab-content').forEach(el => el.classList.add('hidden'));
            document.getElementById(`tab-${tabName}`).classList.remove('hidden');
            document.querySelectorAll('.admin-tab-btn').forEach(btn => {
                if (btn.dataset.tab === tabName) {
                    btn.className = 'admin-tab-btn px-4 py-2 rounded-xl text-sm font-bold bg-gold-500 text-black';
                } else {
                    btn.className = 'admin-tab-btn px-4 py-2 rounded-xl text-sm font-medium bg-obsidian-700 text-gray-300';
                }
            });
        };

        window.adminLogout = function() {
            isAdminLoggedIn = false;
            document.getElementById('admin-dashboard-view').classList.add('hidden');
            document.getElementById('admin-login-view').classList.remove('hidden');
            showToast('تم تسجيل الخروج بنجاح');
        };

        // Admin Renders
        function renderAdminBookings() {
            const list = document.getElementById('admin-bookings-list');
            if (bookingsData.length === 0) {
                list.innerHTML = `<div class="text-center py-8 text-gray-500 text-sm">لا توجد طلبات حجز مسجلة بعد.</div>`;
                return;
            }
            list.innerHTML = bookingsData.map(b => `
                <div class="bg-obsidian-900 p-4 rounded-xl border border-white/10 flex flex-col sm:flex-row justify-between gap-4">
                    <div class="space-y-1 text-sm">
                        <div class="font-bold text-white">${b.name} <span class="text-gold-400 text-xs font-normal mr-2">(${b.service})</span></div>
                        <div class="text-gray-400 text-xs">الهاتف: <span dir="ltr">${b.phone}</span> | التاريخ: ${b.date} | المكان: ${b.location}</div>
                        ${b.notes ? `<div class="text-gray-500 text-xs">ملاحظات: ${b.notes}</div>` : ''}
                    </div>
                    <div class="flex items-center gap-2">
                        <select onchange="updateBookingStatus('${b.id}', this.value)" class="px-3 py-1.5 rounded-lg bg-obsidian-800 border border-gold-500/40 text-gold-400 text-xs outline-none">
                            <option value="قيد الانتظار" ${b.status === 'قيد الانتظار' ? 'selected' : ''}>قيد الانتظار</option>
                            <option value="مؤكد" ${b.status === 'مؤكد' ? 'selected' : ''}>مؤكد</option>
                            <option value="مكتمل" ${b.status === 'مكتمل' ? 'selected' : ''}>مكتمل</option>
                        </select>
                        <button onclick="deleteDocItem('bookings', '${b.id}')" class="p-2 text-red-400 hover:bg-red-500/20 rounded-lg"><i class="fa-solid fa-trash"></i></button>
                    </div>
                </div>
            `).join('');
        }

        function renderAdminPortfolio() {
            const list = document.getElementById('admin-portfolio-list');
            list.innerHTML = portfolioData.map(p => `
                <div class="bg-obsidian-900 rounded-xl overflow-hidden border border-white/10">
                    <img src="${p.url}" class="w-full h-28 object-cover" onerror="this.src='https://placehold.co/300x200/141414/D4AF37?text=IMG'">
                    <div class="p-3 flex justify-between items-center">
                        <div>
                            <div class="text-xs font-bold text-white truncate max-w-[140px]">${p.title}</div>
                            <div class="text-[10px] text-gold-400">${p.category}</div>
                        </div>
                        <button onclick="deleteDocItem('portfolio', '${p.id}')" class="text-red-400 hover:text-red-300 text-xs"><i class="fa-solid fa-trash"></i></button>
                    </div>
                </div>
            `).join('');
        }

        function renderAdminTeam() {
            const list = document.getElementById('admin-team-list');
            list.innerHTML = teamData.map(t => `
                <div class="bg-obsidian-900 p-3 rounded-xl border border-white/10 flex justify-between items-center">
                    <div class="flex items-center gap-3">
                        <img src="${t.image}" class="w-10 h-10 rounded-full object-cover">
                        <div>
                            <div class="text-sm font-bold text-white">${t.name}</div>
                            <div class="text-xs text-gold-400">${t.role}</div>
                        </div>
                    </div>
                    <button onclick="deleteDocItem('team', '${t.id}')" class="text-red-400 hover:text-red-300 p-2"><i class="fa-solid fa-trash"></i></button>
                </div>
            `).join('');
        }

        function renderAdminReviews() {
            const list = document.getElementById('admin-reviews-list');
            list.innerHTML = reviewsData.map(r => `
                <div class="bg-obsidian-900 p-3 rounded-xl border border-white/10 flex justify-between items-center gap-4">
                    <div>
                        <div class="text-sm font-bold text-white">${r.name} <span class="text-gold-500 text-xs">${'★'.repeat(Number(r.rating) || 5)}</span></div>
                        <div class="text-xs text-gray-400 mt-1">${r.comment}</div>
                    </div>
                    <button onclick="deleteDocItem('reviews', '${r.id}')" class="text-red-400 hover:text-red-300 p-2"><i class="fa-solid fa-trash"></i></button>
                </div>
            `).join('');
        }

        // Firestore CRUD Actions
        window.updateBookingStatus = async function(id, status) {
            if (db && currentUser && !id.startsWith('local-')) {
                await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'bookings', id), { status });
            } else {
                const idx = bookingsData.findIndex(b => b.id === id);
                if (idx > -1) bookingsData[idx].status = status;
                renderAdminBookings();
            }
            showToast('تم تحديث حالة الحجز إلى: ' + status);
        };

        window.deleteDocItem = async function(colName, id) {
            if (db && currentUser && !id.startsWith('def') && !id.startsWith('tm') && !id.startsWith('rv') && !id.startsWith('local-')) {
                await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', colName, id));
            } else {
                if (colName === 'portfolio') { portfolioData = portfolioData.filter(x => x.id !== id); renderPortfolio(); renderAdminPortfolio(); }
                if (colName === 'team') { teamData = teamData.filter(x => x.id !== id); renderTeam(); renderAdminTeam(); }
                if (colName === 'reviews') { reviewsData = reviewsData.filter(x => x.id !== id); renderReviews(); renderAdminReviews(); }
                if (colName === 'bookings') { bookingsData = bookingsData.filter(x => x.id !== id); renderAdminBookings(); }
            }
            showToast('تم الحذف بنجاح');
        };

        // Event Listeners Setup
        document.addEventListener('DOMContentLoaded', () => {
            renderPortfolio();
            renderTeam();
            renderReviews();
            initFirebase();

            // Mobile Menu
            document.getElementById('mobile-menu-btn').addEventListener('click', () => {
                document.getElementById('mobile-menu').classList.toggle('hidden');
            });

            // Portfolio Filter Buttons
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    document.querySelectorAll('.filter-btn').forEach(b => {
                        b.className = 'filter-btn px-5 py-2.5 rounded-full text-sm font-medium bg-obsidian-700 text-gray-300 hover:text-gold-500 border border-white/10 transition-all';
                    });
                    btn.className = 'filter-btn active px-5 py-2.5 rounded-full text-sm font-bold bg-gold-500 text-black transition-all';
                    activeFilter = btn.dataset.filter;
                    renderPortfolio();
                });
            });

            // Service Chip Selection
            document.querySelectorAll('.service-chip').forEach(chip => {
                chip.addEventListener('click', () => {
                    document.querySelectorAll('.service-chip').forEach(c => {
                        c.className = 'service-chip p-3 rounded-xl border border-white/10 bg-obsidian-700 text-gray-300 hover:border-gold-500/50 text-sm font-medium transition-all' + (c.dataset.service === 'فيديو سينمائي' ? ' col-span-2' : '');
                    });
                    chip.className = 'service-chip p-3 rounded-xl border border-gold-500 bg-gold-500/15 text-gold-400 text-sm font-bold transition-all' + (chip.dataset.service === 'فيديو سينمائي' ? ' col-span-2' : '');
                    document.getElementById('booking-service').value = chip.dataset.service;
                });
            });

            // Booking Form Submit
            document.getElementById('booking-form').addEventListener('submit', async (e) => {
                e.preventDefault();
                const booking = {
                    service: document.getElementById('booking-service').value,
                    name: document.getElementById('booking-name').value.trim(),
                    phone: document.getElementById('booking-phone').value.trim(),
                    date: document.getElementById('booking-date').value,
                    location: document.getElementById('booking-location').value.trim(),
                    notes: document.getElementById('booking-notes').value.trim(),
                    status: 'قيد الانتظار',
                    createdAt: Date.now()
                };

                if (db && currentUser) {
                    try {
                        await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'bookings'), booking);
                    } catch (err) {
                        console.error(err);
                    }
                } else {
                    bookingsData.unshift({ id: 'local-' + Date.now(), ...booking });
                }

                // Format WhatsApp Message
                const msg = `مرحباً *DUO PHOTOGRAPHY*، أود حجز جلسة تصوير:\n\n` +
                            `👤 *الاسم:* ${booking.name}\n` +
                            `📞 *الهاتف:* ${booking.phone}\n` +
                            `📸 *الخدمة:* ${booking.service}\n` +
                            `📅 *التاريخ:* ${booking.date}\n` +
                            `📍 *المكان:* ${booking.location}\n` +
                            `📝 *تفاصيل إضافية:* ${booking.notes || 'لا توجد'}`;

                const waUrl = `https://wa.me/213551812990?text=${encodeURIComponent(msg)}`;
                showToast('تم حفظ طلب الحجز! جاري تحويلك إلى واتساب...');
                e.target.reset();
                setTimeout(() => window.open(waUrl, '_blank'), 800);
            });

            // Review Form Submit
            document.getElementById('review-form').addEventListener('submit', async (e) => {
                e.preventDefault();
                const rev = {
                    name: document.getElementById('review-name').value.trim(),
                    rating: Number(document.getElementById('review-rating').value),
                    comment: document.getElementById('review-comment').value.trim(),
                    createdAt: Date.now()
                };

                if (db && currentUser) {
                    await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'reviews'), rev);
                } else {
                    reviewsData.unshift({ id: 'local-' + Date.now(), ...rev });
                    renderReviews();
                }
                showToast('شكراً لك! تم نشر تقييمك بنجاح');
                e.target.reset();
            });

            // Admin Login Submit
            document.getElementById('admin-login-form').addEventListener('submit', (e) => {
                e.preventDefault();
                isAdminLoggedIn = true;
                document.getElementById('admin-login-view').classList.add('hidden');
                document.getElementById('admin-dashboard-view').classList.remove('hidden');
                renderAdminBookings();
                renderAdminPortfolio();
                renderAdminTeam();
                renderAdminReviews();
                showToast('مرحباً بك في لوحة تحكم DUO PHOTOGRAPHY');
            });

            // Admin Add Portfolio
            document.getElementById('admin-add-portfolio-form').addEventListener('submit', async (e) => {
                e.preventDefault();
                const item = {
                    title: document.getElementById('new-photo-title').value.trim(),
                    category: document.getElementById('new-photo-category').value,
                    url: document.getElementById('new-photo-url').value.trim(),
                    createdAt: Date.now()
                };
                if (db && currentUser) {
                    await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'portfolio'), item);
                } else {
                    portfolioData.unshift({ id: 'local-' + Date.now(), ...item });
                    renderPortfolio();
                    renderAdminPortfolio();
                }
                showToast('تمت إضافة العمل للمعرض بنجاح');
                e.target.reset();
            });

            // Admin Add Team Member
            document.getElementById('admin-add-team-form').addEventListener('submit', async (e) => {
                e.preventDefault();
                const member = {
                    name: document.getElementById('new-member-name').value.trim(),
                    role: document.getElementById('new-member-role').value.trim(),
                    image: document.getElementById('new-member-img').value.trim(),
                    bio: document.getElementById('new-member-bio').value.trim()
                };
                if (db && currentUser) {
                    await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'team'), member);
                } else {
                    teamData.push({ id: 'local-' + Date.now(), ...member });
                    renderTeam();
                    renderAdminTeam();
                }
                showToast('تمت إضافة المصور إلى الفريق بنجاح');
                e.target.reset();
            });
        });
    </script>
</body>
</html>
```
