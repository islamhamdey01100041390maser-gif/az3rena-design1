<!DOCTYPE html>
<html lang="ar" dir="rtl" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ازعرينا ديزاين | az3rena design - إبداع بصري يخطف العين</title>
    
    <!-- Google Fonts: Cairo, Tajawal & Orbitron for English Neon Accents -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&family=Orbitron:wght@600;800;900&family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
    
    <!-- Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        cairo: ['Cairo', 'sans-serif'],
                        tajawal: ['Tajawal', 'sans-serif'],
                        orbitron: ['Orbitron', 'sans-serif'],
                    },
                    colors: {
                        obsidian: '#06070d',
                        cardDark: '#0d101d',
                        cyanNeon: '#00f0ff',
                        purpleNeon: '#b829ff',
                        magentaNeon: '#ff007f',
                    },
                    animation: {
                        'float': 'float 6s ease-in-out infinite',
                        'float-delayed': 'float 7s ease-in-out 2s infinite',
                        'pulse-glow': 'pulseGlow 3s infinite',
                        'gradient-x': 'gradientX 8s ease infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0px) rotate(0deg)' },
                            '50%': { transform: 'translateY(-15px) rotate(1.5deg)' },
                        },
                        pulseGlow: {
                            '0%, 100%': { opacity: 0.7, transform: 'scale(1)' },
                            '50%': { opacity: 1, transform: 'scale(1.03)' },
                        },
                        gradientX: {
                            '0%, 100%': { 'background-size': '200% 200%', 'background-position': 'left center' },
                            '50%': { 'background-size': '200% 200%', 'background-position': 'right center' },
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom Scrollbar & Neon Utilities */
        body {
            background-color: #06070d;
            color: #f8fafc;
            font-family: 'Cairo', sans-serif;
            overflow-x: hidden;
        }

        /* Cyberpunk Grid Background */
        .cyber-grid {
            background-image: 
                linear-gradient(to right, rgba(0, 240, 255, 0.04) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(184, 41, 255, 0.04) 1px, transparent 1px);
            background-size: 45px 45px;
        }

        /* Glassmorphism */
        .glass-panel {
            background: rgba(13, 16, 29, 0.75);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }

        .glass-card {
            background: linear-gradient(145deg, rgba(19, 23, 41, 0.85), rgba(10, 12, 22, 0.95));
            backdrop-filter: blur(12px);
            border: 1px solid rgba(0, 240, 255, 0.14);
            transition: all 0.35s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .glass-card:hover {
            border-color: rgba(0, 240, 255, 0.55);
            box-shadow: 0 12px 35px -8px rgba(0, 240, 255, 0.22), 0 0 20px rgba(184, 41, 255, 0.15);
            transform: translateY(-6px);
        }

        /* Neon Text & Borders */
        .text-neon-gradient {
            background: linear-gradient(90deg, #00f0ff, #b829ff, #ff007f);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .btn-neon-primary {
            background: linear-gradient(135deg, #00f0ff 0%, #7000ff 50%, #ff007f 100%);
            background-size: 200% auto;
            transition: all 0.4s ease;
            box-shadow: 0 0 22px rgba(0, 240, 255, 0.35);
        }

        .btn-neon-primary:hover {
            background-position: right center;
            box-shadow: 0 0 32px rgba(255, 0, 127, 0.55);
            transform: translateY(-2px);
        }

        /* Scroll Reveal Animation */
        .reveal {
            opacity: 0;
            transform: translateY(28px);
            transition: all 0.75s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Custom Form Radio Cards */
        input[type="radio"]:checked + .radio-card {
            border-color: #00f0ff;
            background: linear-gradient(145deg, rgba(0, 240, 255, 0.14), rgba(184, 41, 255, 0.12));
            box-shadow: 0 0 20px rgba(0, 240, 255, 0.2);
        }
    </style>
</head>
<body class="cyber-grid selection:bg-cyanNeon selection:text-obsidian">

    <!-- Ambient Neon Orbs -->
    <div class="fixed top-[-10%] right-[-5%] w-[450px] h-[450px] rounded-full bg-purpleNeon/15 blur-[130px] pointer-events-none z-0"></div>
    <div class="fixed bottom-[-10%] left-[-5%] w-[500px] h-[500px] rounded-full bg-cyanNeon/10 blur-[140px] pointer-events-none z-0"></div>

    <!-- ==========================================
         1. STICKY GLASSMORPHIC NAVIGATION BAR
    =========================================== -->
    <header id="navbar" class="fixed top-0 inset-x-0 z-50 glass-panel border-b border-white/10 transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                
                <!-- Brand Logo -->
                <a href="#home" class="flex items-center gap-3 group">
                    <div class="relative w-11 h-11 rounded-xl bg-gradient-to-tr from-cyanNeon via-purpleNeon to-magentaNeon p-[2px] shadow-lg shadow-cyanNeon/20 group-hover:rotate-6 transition-transform">
                        <div class="w-full h-full bg-obsidian rounded-[10px] flex items-center justify-center">
                            <span class="font-orbitron font-black text-lg text-transparent bg-clip-text bg-gradient-to-r from-cyanNeon to-magentaNeon">AZ</span>
                        </div>
                    </div>
                    <div class="flex flex-col">
                        <span class="text-lg sm:text-xl font-black tracking-tight text-white leading-none">
                            ازعرينا <span class="text-cyanNeon">ديزاين</span>
                        </span>
                        <span class="font-orbitron text-[10px] sm:text-xs tracking-widest text-purple-300 uppercase mt-0.5">
                            az3rena design
                        </span>
                    </div>
                </a>

                <!-- Desktop Navigation Links -->
                <nav class="hidden lg:flex items-center gap-7 text-sm font-bold text-slate-300">
                    <a href="#home" class="hover:text-cyanNeon transition-colors py-2">الرئيسية</a>
                    <a href="#portfolio" class="hover:text-cyanNeon transition-colors py-2">أعمالنا</a>
                    <a href="#services" class="hover:text-cyanNeon transition-colors py-2">خدماتنا والباقات</a>
                    <a href="#order" class="hover:text-cyanNeon transition-colors py-2">اطلب تصميمك</a>
                    <a href="#contact" class="hover:text-cyanNeon transition-colors py-2">تواصل معنا</a>
                </nav>

                <!-- Direct WhatsApp CTA & Mobile Toggle -->
                <div class="flex items-center gap-3">
                    <a href="https://wa.me/201100041390?text=%D8%A3%D9%87%D9%84%D8%A7%D9%8B%20az3rena%20design%D8%8C%20%D8%B9%D8%A7%D9%88%D8%B2%20%D8%A3%D8%B3%D8%AA%D9%81%D8%B3%D8%B1%20%D8%B9%D9%86%20%D8%AA%D8%B5%D9%85%D9%8A%D9%85%20%D8%AC%D8%AF%D9%8A%D8%AF" 
                       target="_blank" 
                       rel="noopener noreferrer"
                       class="hidden sm:inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-500/15 border border-emerald-400/40 text-emerald-300 hover:bg-emerald-500 hover:text-obsidian font-bold text-sm transition-all shadow-lg shadow-emerald-500/10">
                        <i class="fa-brands fa-whatsapp text-lg"></i>
                        <span>واتساب مباشر</span>
                    </a>

                    <!-- Mobile Menu Button -->
                    <button id="mobile-menu-btn" aria-label="القائمة" class="lg:hidden p-2.5 rounded-xl bg-white/5 border border-white/10 text-cyanNeon hover:bg-white/10 transition">
                        <i class="fa-solid fa-bars-staggered text-xl"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Dropdown Drawer -->
        <div id="mobile-menu" class="hidden lg:hidden glass-panel border-t border-white/10 px-4 pt-3 pb-6 space-y-2">
            <a href="#home" class="mobile-link block px-4 py-3 rounded-xl text-base font-bold text-white hover:bg-cyanNeon/10 hover:text-cyanNeon">الرئيسية</a>
            <a href="#portfolio" class="mobile-link block px-4 py-3 rounded-xl text-base font-bold text-slate-200 hover:bg-cyanNeon/10 hover:text-cyanNeon">أعمالنا</a>
            <a href="#services" class="mobile-link block px-4 py-3 rounded-xl text-base font-bold text-slate-200 hover:bg-cyanNeon/10 hover:text-cyanNeon">خدماتنا والباقات</a>
            <a href="#order" class="mobile-link block px-4 py-3 rounded-xl text-base font-bold text-slate-200 hover:bg-cyanNeon/10 hover:text-cyanNeon">اطلب تصميمك</a>
            <a href="#contact" class="mobile-link block px-4 py-3 rounded-xl text-base font-bold text-slate-200 hover:bg-cyanNeon/10 hover:text-cyanNeon">تواصل معنا</a>
            <div class="pt-2">
                <a href="https://wa.me/201100041390" target="_blank" class="w-full flex items-center justify-center gap-2 py-3 rounded-xl bg-emerald-500 text-obsidian font-extrabold text-sm">
                    <i class="fa-brands fa-whatsapp text-lg"></i>
                    <span>تواصل واتساب الآن (01100041390)</span>
                </a>
            </div>
        </div>
    </header>

    <!-- ==========================================
         2. HERO SECTION
    =========================================== -->
    <section id="home" class="relative pt-32 pb-20 lg:pt-40 lg:pb-28 overflow-hidden z-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                
                <!-- Hero Text Column -->
                <div class="lg:col-span-7 text-center lg:text-right space-y-6">
                    <!-- Top Badge -->
                    <div class="inline-flex items-center gap-2.5 px-4 py-2 rounded-full bg-purpleNeon/15 border border-purpleNeon/40 text-purple-200 text-xs sm:text-sm font-bold shadow-lg">
                        <span class="w-2.5 h-2.5 rounded-full bg-cyanNeon animate-ping"></span>
                        <span>وكالة التصميم والإبداع البصري الأولى في مصر • AZ3RENA EGYPT</span>
                    </div>

                    <!-- Main Bold Headline -->
                    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black leading-[1.2] tracking-tight text-white">
                        بنحول خيالك <br class="hidden sm:block">
                        <span class="text-neon-gradient animate-gradient-x">لواقع بصري يخطف العين</span>
                    </h1>

                    <!-- Dynamic Typed Role Ticker -->
                    <div class="flex items-center justify-center lg:justify-start gap-2 text-lg sm:text-xl font-bold text-cyanNeon">
                        <i class="fa-solid fa-wand-magic-sparkles"></i>
                        <span>متخصصون في:</span>
                        <span id="typed-specialty" class="text-white border-b-2 border-magentaNeon pb-0.5">بوسترات الحفلات والمهرجانات</span>
                    </div>

                    <!-- Subheadline -->
                    <p class="text-slate-300 text-base sm:text-lg leading-relaxed max-w-2xl mx-auto lg:mx-0 font-tajawal">
                        في <strong class="text-white">ازعرينا ديزاين (az3rena design)</strong> بنصنع هوية بصرية متكاملة تخلي براندك أو حفلتك في حتة تانية خالص. من بوسترات النجوم والمهرجانات واليفط التجارية الضخمة، لحد حملات السوشيال ميديا ودمج الصور الاحترافي بتقنيات الذكاء الاصطناعي <span class="text-cyanNeon font-bold">AI Compositing</span>.
                    </p>

                    <!-- CTA Buttons -->
                    <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-3">
                        <a href="#order" class="w-full sm:w-auto px-8 py-4 rounded-2xl btn-neon-primary text-white font-extrabold text-base flex items-center justify-center gap-3">
                            <span>ابدأ تصميمك الآن</span>
                            <i class="fa-solid fa-rocket"></i>
                        </a>
                        <a href="#portfolio" class="w-full sm:w-auto px-8 py-4 rounded-2xl glass-panel border border-cyanNeon/40 hover:border-cyanNeon text-cyanNeon hover:bg-cyanNeon/10 font-extrabold text-base flex items-center justify-center gap-3 transition-all">
                            <i class="fa-solid fa-layer-group"></i>
                            <span>شاهد سابقة الأعمال</span>
                        </a>
                    </div>
                </div>

                <!-- Hero Floating Visual Showcase Cards -->
                <div class="lg:col-span-5 relative">
                    <div class="relative mx-auto max-w-md">
                        <!-- Main Glowing Showcase Card -->
                        <div class="glass-card rounded-3xl p-4 sm:p-5 relative z-10 animate-float shadow-2xl">
                            <div class="relative rounded-2xl overflow-hidden aspect-[4/5] bg-gradient-to-br from-[#16082f] via-[#09192f] to-[#260622] border border-white/10 p-6 flex flex-col justify-between">
                                <!-- Decorative Neon Rings -->
                                <div class="absolute -top-12 -left-12 w-44 h-44 rounded-full border-[14px] border-cyanNeon/20"></div>
                                <div class="absolute -bottom-16 -right-12 w-52 h-52 rounded-full bg-gradient-to-tr from-magentaNeon/30 to-purpleNeon/30 blur-xl"></div>
                                
                                <!-- Top Poster Header -->
                                <div class="flex items-center justify-between relative z-10">
                                    <span class="px-3 py-1 rounded-full bg-cyanNeon/20 border border-cyanNeon/50 text-cyanNeon text-xs font-orbitron font-bold">VIP EDITION 2026</span>
                                    <span class="text-xs text-slate-300 font-bold"><i class="fa-solid fa-fire text-amber-400"></i> TRENDING</span>
                                </div>

                                <!-- Center Abstract Graphic Artwork -->
                                <div class="my-auto text-center relative z-10 space-y-3">
                                    <div class="w-24 h-24 mx-auto rounded-2xl bg-gradient-to-tr from-cyanNeon via-purpleNeon to-magentaNeon p-1 rotate-12 shadow-lg shadow-purpleNeon/40">
                                        <div class="w-full h-full bg-obsidian rounded-xl flex items-center justify-center -rotate-12">
                                            <i class="fa-solid fa-crown text-4xl text-neon-gradient"></i>
                                        </div>
                                    </div>
                                    <h3 class="font-orbitron text-2xl sm:text-3xl font-black tracking-wider text-white">AZ3RENA</h3>
                                    <p class="text-sm font-bold text-cyanNeon tracking-widest">VISUAL ART & BRANDING</p>
                                </div>

                                <!-- Bottom Poster Footer -->
                                <div class="glass-panel rounded-xl p-3 flex items-center justify-between relative z-10">
                                    <div>
                                        <p class="text-xs text-slate-400">جودة طباعة وسوشيال</p>
                                        <p class="text-sm font-extrabold text-white">4K ULTRA HD • AI FUSION</p>
                                    </div>
                                    <div class="w-9 h-9 rounded-lg bg-cyanNeon text-obsidian flex items-center justify-center font-black">
                                        <i class="fa-solid fa-bolt"></i>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Floating Badge Top-Right -->
                        <div class="hidden sm:flex items-center gap-3 glass-panel px-4 py-3 rounded-2xl border border-cyanNeon/40 shadow-xl absolute -top-5 -right-6 z-20 animate-float-delayed">
                            <div class="w-10 h-10 rounded-xl bg-cyanNeon/20 text-cyanNeon flex items-center justify-center text-lg">
                                <i class="fa-solid fa-wand-magic-sparkles"></i>
                            </div>
                            <div>
                                <p class="text-xs text-slate-400">تعديل ودمج احترافي</p>
                                <p class="text-sm font-extrabold text-white">AI Visual Art</p>
                            </div>
                        </div>

                        <!-- Floating Badge Bottom-Left -->
                        <div class="hidden sm:flex items-center gap-3 glass-panel px-4 py-3 rounded-2xl border border-magentaNeon/40 shadow-xl absolute -bottom-5 -left-6 z-20 animate-float">
                            <div class="w-10 h-10 rounded-xl bg-magentaNeon/20 text-magentaNeon flex items-center justify-center text-lg">
                                <i class="fa-solid fa-award"></i>
                            </div>
                            <div>
                                <p class="text-xs text-slate-400">تسليم فوري</p>
                                <p class="text-sm font-extrabold text-white">خلال 24 ساعة</p>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- ==========================================
         6. SOCIAL PROOF / STATS COUNTER BAR
    =========================================== -->
    <section class="relative z-10 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="glass-panel rounded-3xl p-6 sm:p-8 border border-white/10 shadow-2xl grid grid-cols-1 md:grid-cols-3 gap-6 text-center divide-y md:divide-y-0 md:divide-x md:divide-x-reverse divide-white/10">
                
                <div class="pt-2 md:pt-0 reveal">
                    <div class="text-3xl sm:text-4xl font-black text-cyanNeon font-orbitron mb-1">
                        +<span class="counter" data-target="500">0</span>
                    </div>
                    <p class="text-base sm:text-lg font-bold text-white">تصميم وبوستر احترافي</p>
                    <p class="text-xs text-slate-400 mt-1">حفلات، مهرجانات، وبراندات تجارية</p>
                </div>

                <div class="pt-6 md:pt-0 reveal">
                    <div class="text-3xl sm:text-4xl font-black text-purpleNeon font-orbitron mb-1">
                        +<span class="counter" data-target="120">0</span>
                    </div>
                    <p class="text-base sm:text-lg font-bold text-white">عميل وبراند ومصنع</p>
                    <p class="text-xs text-slate-400 mt-1">ثقة مستمرة في جميع محافظات مصر</p>
                </div>

                <div class="pt-6 md:pt-0 reveal">
                    <div class="text-3xl sm:text-4xl font-black text-magentaNeon font-orbitron mb-1">
                        <span class="counter" data-target="100">0</span>%
                    </div>
                    <p class="text-base sm:text-lg font-bold text-white">تسليم سريع واحترافية</p>
                    <p class="text-xs text-slate-400 mt-1">التزام تام بالمواعيد وأعلى دقة طباعة</p>
                </div>

            </div>
        </div>
    </section>

    <!-- ==========================================
         3. INTERACTIVE PORTFOLIO GALLERY
    =========================================== -->
    <section id="portfolio" class="relative z-10 py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            
            <!-- Section Header -->
            <div class="text-center max-w-3xl mx-auto mb-12 reveal">
                <span class="text-cyanNeon font-bold text-sm tracking-wider uppercase">معرض الإبداع البصري</span>
                <h2 class="text-3xl sm:text-4xl lg:text-5xl font-black text-white mt-2">
                    أعمال تتكلم عن <span class="text-neon-gradient">قوة التفاصيل</span>
                </h2>
                <p class="text-slate-400 mt-3 text-base sm:text-lg">
                    اختار القسم وشوف نماذج حية من شغلنا في اليفط التجارية، بوسترات المهرجانات، وحملات السوشيال ميديا. اضغط على أي تصميم لمعاينته بالكامل.
                </p>
            </div>

            <!-- Filter Tabs -->
            <div class="flex flex-wrap items-center justify-center gap-2.5 sm:gap-3 mb-12 reveal" id="portfolio-filters">
                <button data-filter="all" class="filter-btn active px-5 py-2.5 rounded-xl font-bold text-sm transition-all bg-cyanNeon text-obsidian shadow-lg shadow-cyanNeon/30">
                    الكل
                </button>
                <button data-filter="events" class="filter-btn px-5 py-2.5 rounded-xl font-bold text-sm transition-all glass-panel text-slate-300 hover:text-cyanNeon hover:border-cyanNeon/50">
                    بوسترات حفلات وأفراح
                </button>
                <button data-filter="signage" class="filter-btn px-5 py-2.5 rounded-xl font-bold text-sm transition-all glass-panel text-slate-300 hover:text-cyanNeon hover:border-cyanNeon/50">
                    يفط ومحلات تجارية
                </button>
                <button data-filter="social" class="filter-btn px-5 py-2.5 rounded-xl font-bold text-sm transition-all glass-panel text-slate-300 hover:text-cyanNeon hover:border-cyanNeon/50">
                    سوشيال ميديا وهوية بصرية
                </button>
                <button data-filter="ai" class="filter-btn px-5 py-2.5 rounded-xl font-bold text-sm transition-all glass-panel text-slate-300 hover:text-cyanNeon hover:border-cyanNeon/50">
                    دمج وتعديل صور AI
                </button>
            </div>

            <!-- Portfolio Grid (Populated & Interactive) -->
            <div id="portfolio-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-7">
                <!-- Cards rendered dynamically via JS for clean lightbox integration -->
            </div>

        </div>
    </section>

    <!-- ==========================================
         4. SERVICES & PRICING PACKAGES
    =========================================== -->
    <section id="services" class="relative z-10 py-20 lg:py-28 bg-gradient-to-b from-transparent via-cardDark/50 to-transparent">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            
            <!-- Section Header -->
            <div class="text-center max-w-3xl mx-auto mb-16 reveal">
                <span class="text-purpleNeon font-bold text-sm tracking-wider uppercase">باقات مصممة لنجاحك</span>
                <h2 class="text-3xl sm:text-4xl lg:text-5xl font-black text-white mt-2">
                    خدماتنا و<span class="text-neon-gradient">باقات التصميم</span>
                </h2>
                <p class="text-slate-400 mt-3 text-base sm:text-lg">
                    سواء كنت بتجهز لحفلة كبيرة، بتفتح محل جديد، أو عاوز تسيطر على السوشيال ميديا.. اختر الباقة المناسبة وابدأ فوراً.
                </p>
            </div>

            <!-- Packages Grid -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8 items-stretch">
                
                <!-- Package 1: Social Media -->
                <div class="glass-card rounded-3xl p-7 sm:p-8 flex flex-col justify-between reveal">
                    <div>
                        <div class="flex items-center justify-between mb-6">
                            <div class="w-14 h-14 rounded-2xl bg-cyanNeon/15 border border-cyanNeon/40 flex items-center justify-center text-cyanNeon text-2xl">
                                <i class="fa-solid fa-hashtag"></i>
                            </div>
                            <span class="px-3 py-1 rounded-full bg-white/5 text-slate-300 text-xs font-bold">الأكثر مرونة</span>
                        </div>
                        <h3 class="text-2xl font-black text-white mb-2">باقة السوشيال ميديا</h3>
                        <p class="text-slate-400 text-sm mb-6">مثالية للصفحات التجارية، المتاجر الإلكترونية، والعروض الأسبوعية.</p>
                        
                        <div class="mb-6 pb-6 border-b border-white/10">
                            <span class="text-xs text-slate-400 block">تبدأ من</span>
                            <div class="flex items-baseline gap-1 mt-1">
                                <span class="text-4xl font-black text-cyanNeon font-orbitron">750</span>
                                <span class="text-base font-bold text-slate-300">جنيه مصري</span>
                            </div>
                        </div>

                        <ul class="space-y-3.5 text-sm text-slate-200 mb-8">
                            <li class="flex items-center gap-3">
                                <i class="fa-solid fa-circle-check text-cyanNeon"></i>
                                <span>5 تصميمات سوشيال ميديا احترافية (بوست + ستوري)</span>
                            </li>
                            <li class="flex items-center gap-3">
                                <i class="fa-solid fa-circle-check text-cyanNeon"></i>
                                <span>تناسق ألوان وهوية بصرية موحدة لصفحتك</span>
                            </li>
                            <li class="flex items-center gap-3">
                                <i class="fa-solid fa-circle-check text-cyanNeon"></i>
                                <span>تعديل مجاني على كل تصميم حتى الرضا التام</span>
                            </li>
                            <li class="flex items-center gap-3">
                                <i class="fa-solid fa-circle-check text-cyanNeon"></i>
                                <span>تسليم بجودة عالية جاهزة للنشر الفوري</span>
                            </li>
                        </ul>
                    </div>

                    <button onclick="selectPackage('باقة السوشيال ميديا (5 تصميمات)', 'سوشيال ميديا')" 
                            class="w-full py-3.5 rounded-xl bg-cyanNeon/15 hover:bg-cyanNeon text-cyanNeon hover:text-obsidian border border-cyanNeon/50 font-extrabold text-sm transition-all flex items-center justify-center gap-2">
                        <span>اطلب الباقة الآن</span>
                        <i class="fa-solid fa-arrow-left"></i>
                    </button>
                </div>

                <!-- Package 2: Events & Festivals (Featured) -->
                <div class="glass-card rounded-3xl p-7 sm:p-8 flex flex-col justify-between relative border-2 border-purpleNeon shadow-2xl shadow-purpleNeon/20 lg:-translate-y-4 reveal">
                    <div class="absolute -top-4 left-1/2 -translate-x-1/2 px-4 py-1 rounded-full bg-gradient-to-r from-cyanNeon via-purpleNeon to-magentaNeon text-white text-xs font-extrabold tracking-wide shadow-lg">
                        الأكثر طلباً في مصر 🔥
                    </div>

                    <div>
                        <div class="flex items-center justify-between mb-6">
                            <div class="w-14 h-14 rounded-2xl bg-purpleNeon/20 border border-purpleNeon/50 flex items-center justify-center text-purpleNeon text-2xl">
                                <i class="fa-solid fa-music"></i>
                            </div>
                            <span class="px-3 py-1 rounded-full bg-purpleNeon/20 text-purple-200 text-xs font-bold">VIP EVENTS</span>
                        </div>
                        <h3 class="text-2xl font-black text-white mb-2">باقة الحفلات والـ Events</h3>
                        <p class="text-slate-400 text-sm mb-6">مخصصة لمنظمي الحفلات، نجوم المهرجانات، الأفراح، وأعياد الميلاد VIP.</p>
                        
                        <div class="mb-6 pb-6 border-b border-white/10">
                            <span class="text-xs text-slate-400 block">تبدأ من</span>
                            <div class="flex items-baseline gap-1 mt-1">
                                <span class="text-4xl font-black text-neon-gradient font-orbitron">950</span>
                                <span class="text-base font-bold text-slate-300">جنيه مصري</span>
                            </div>
                        </div>

                        <ul class="space-y-3.5 text-sm text-slate-200 mb-8">
                            <li class="flex items-center gap-3">
                                <i class="fa-solid fa-circle-check text-magentaNeon"></i>
                                <span>بوستر رئيسي سينمائي بتأثيرات إضاءة ونيون 3D</span>
                            </li>
                            <li class="flex items-center gap-3">
                                <i class="fa-solid fa-circle-check text-magentaNeon"></i>
                                <span>قص ودمج صور النجوم باحترافية عالية + AI Retouch</span>
                            </li>
                            <li class="flex items-center gap-3">
                                <i class="fa-solid fa-circle-check text-magentaNeon"></i>
                                <span>نسخة ستوري إنستجرام وواتساب + كوفر فيسبوك</span>
                            </li>
                            <li class="flex items-center gap-3">
                                <i class="fa-solid fa-circle-check text-magentaNeon"></i>
                                <span>نسخة طباعة كبيرة للبنرات والشاشات العملاقة</span>
                            </li>
                        </ul>
                    </div>

                    <button onclick="selectPackage('باقة الحفلات والـ Events VIP', 'بوستر حفلة / مهرجان')" 
                            class="w-full py-4 rounded-xl btn-neon-primary text-white font-extrabold text-sm transition-all flex items-center justify-center gap-2">
                        <span>اطلب باقة الحفلات</span>
                        <i class="fa-solid fa-fire"></i>
                    </button>
                </div>

                <!-- Package 3: Commercial Branding & Signage -->
                <div class="glass-card rounded-3xl p-7 sm:p-8 flex flex-col justify-between reveal">
                    <div>
                        <div class="flex items-center justify-between mb-6">
                            <div class="w-14 h-14 rounded-2xl bg-magentaNeon/15 border border-magentaNeon/40 flex items-center justify-center text-magentaNeon text-2xl">
                                <i class="fa-solid fa-store"></i>
                            </div>
                            <span class="px-3 py-1 rounded-full bg-white/5 text-slate-300 text-xs font-bold">للشركات والمحلات</span>
                        </div>
                        <h3 class="text-2xl font-black text-white mb-2">باقة الهوية التجارية واليفط</h3>
                        <p class="text-slate-400 text-sm mb-6">تأسيس بصري كامل للمحلات، المصانع، والشركات الناشئة بأعلى معايير الطباعة.</p>
                        
                        <div class="mb-6 pb-6 border-b border-white/10">
                            <span class="text-xs text-slate-400 block">تبدأ من</span>
                            <div class="flex items-baseline gap-1 mt-1">
                                <span class="text-4xl font-black text-magentaNeon font-orbitron">1400</span>
                                <span class="text-base font-bold text-slate-300">جنيه مصري</span>
                            </div>
                        </div>

                        <ul class="space-y-3.5 text-sm text-slate-200 mb-8">
                            <li class="flex items-center gap-3">
                                <i class="fa-solid fa-circle-check text-purpleNeon"></i>
                                <span>تصميم لوجو (شعار) تجاري مميز + دليل الألوان</span>
                            </li>
                            <li class="flex items-center gap-3">
                                <i class="fa-solid fa-circle-check text-purpleNeon"></i>
                                <span>تصميم يافطة الواجهة الرئيسية بمقاسات الطباعة CMYK</span>
                            </li>
                            <li class="flex items-center gap-3">
                                <i class="fa-solid fa-circle-check text-purpleNeon"></i>
                                <span>تصميم كارت شخصي + فلاير دعائي أو منيو</span>
                            </li>
                            <li class="flex items-center gap-3">
                                <i class="fa-solid fa-circle-check text-purpleNeon"></i>
                                <span>تسليم ملفات المصدر المفتوحة (PSD / AI / PDF)</span>
                            </li>
                        </ul>
                    </div>

                    <button onclick="selectPackage('باقة الهوية التجارية واليفط', 'يافطة محل / شركة')" 
                            class="w-full py-3.5 rounded-xl bg-magentaNeon/15 hover:bg-magentaNeon text-magentaNeon hover:text-white border border-magentaNeon/50 font-extrabold text-sm transition-all flex items-center justify-center gap-2">
                        <span>اطلب باقة الهوية</span>
                        <i class="fa-solid fa-arrow-left"></i>
                    </button>
                </div>

            </div>
        </div>
    </section>

    <!-- ==========================================
         5. INTERACTIVE ORDER & INSTANT PRICE ESTIMATOR
    =========================================== -->
    <section id="order" class="relative z-10 py-20 lg:py-28">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            
            <div class="glass-panel rounded-[2rem] border border-cyanNeon/25 p-6 sm:p-10 lg:p-12 shadow-2xl relative overflow-hidden reveal">
                <!-- Background Accent -->
                <div class="absolute top-0 left-0 w-72 h-72 bg-cyanNeon/10 rounded-full blur-[100px] pointer-events-none"></div>

                <div class="text-center max-w-2xl mx-auto mb-10">
                    <span class="px-3.5 py-1 rounded-full bg-cyanNeon/15 text-cyanNeon text-xs font-extrabold">حاسبة التكلفة الفورية</span>
                    <h2 class="text-3xl sm:text-4xl font-black text-white mt-3">
                        اطلب <span class="text-neon-gradient">تصميمك الآن</span>
                    </h2>
                    <p class="text-slate-400 text-sm sm:text-base mt-2">
                        حدد مواصفات تصميمك وشوف السعر التقديري فوراً، وابعت تفاصيل طلبك بضغطة زر على واتساب az3rena design.
                    </p>
                </div>

                <form id="custom-order-form" class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                    
                    <!-- Left/Main Configuration Controls (7 cols) -->
                    <div class="lg:col-span-7 space-y-6">
                        
                        <!-- Client Name & Phone -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-sm font-bold text-slate-200 mb-2">الاسم أو اسم البراند *</label>
                                <input type="text" id="client-name" required placeholder="مثال: اسلام فون / مصنع اس آر" 
                                       class="w-full px-4 py-3.5 rounded-xl bg-obsidian/90 border border-white/15 focus:border-cyanNeon focus:outline-none text-white text-sm transition">
                            </div>
                            <div>
                                <label class="block text-sm font-bold text-slate-200 mb-2">رقم الواتساب للتواصل *</label>
                                <input type="tel" id="client-phone" required placeholder="010xxxxxxxx" 
                                       class="w-full px-4 py-3.5 rounded-xl bg-obsidian/90 border border-white/15 focus:border-cyanNeon focus:outline-none text-white text-sm transition text-left" dir="ltr">
                            </div>
                        </div>

                        <!-- Design Type Selector -->
                        <div>
                            <label class="block text-sm font-bold text-slate-200 mb-3">1. اختر نوع التصميم المطلوب:</label>
                            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
                                <label class="cursor-pointer">
                                    <input type="radio" name="designType" value="بوستر حفلة / مهرجان" data-price="350" class="sr-only" checked>
                                    <div class="radio-card rounded-xl p-3.5 border border-white/10 bg-obsidian/70 text-center transition">
                                        <i class="fa-solid fa-music text-purpleNeon text-xl mb-1.5"></i>
                                        <p class="text-xs font-bold text-white">بوستر حفلة</p>
                                        <span class="text-[11px] text-cyanNeon font-orbitron">350 EGP</span>
                                    </div>
                                </label>

                                <label class="cursor-pointer">
                                    <input type="radio" name="designType" value="يافطة محل / شركة" data-price="450" class="sr-only">
                                    <div class="radio-card rounded-xl p-3.5 border border-white/10 bg-obsidian/70 text-center transition">
                                        <i class="fa-solid fa-shop text-cyanNeon text-xl mb-1.5"></i>
                                        <p class="text-xs font-bold text-white">يافطة تجارية</p>
                                        <span class="text-[11px] text-cyanNeon font-orbitron">450 EGP</span>
                                    </div>
                                </label>

                                <label class="cursor-pointer">
                                    <input type="radio" name="designType" value="سوشيال ميديا" data-price="250" class="sr-only">
                                    <div class="radio-card rounded-xl p-3.5 border border-white/10 bg-obsidian/70 text-center transition">
                                        <i class="fa-solid fa-share-nodes text-magentaNeon text-xl mb-1.5"></i>
                                        <p class="text-xs font-bold text-white">سوشيال ميديا</p>
                                        <span class="text-[11px] text-cyanNeon font-orbitron">250 EGP</span>
                                    </div>
                                </label>

                                <label class="cursor-pointer">
                                    <input type="radio" name="designType" value="دمج صور AI / لوجو" data-price="400" class="sr-only">
                                    <div class="radio-card rounded-xl p-3.5 border border-white/10 bg-obsidian/70 text-center transition">
                                        <i class="fa-solid fa-wand-magic-sparkles text-amber-400 text-xl mb-1.5"></i>
                                        <p class="text-xs font-bold text-white">دمج AI / لوجو</p>
                                        <span class="text-[11px] text-cyanNeon font-orbitron">400 EGP</span>
                                    </div>
                                </label>
                            </div>
                        </div>

                        <!-- Size / Format & Urgency -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-sm font-bold text-slate-200 mb-2">2. المقاس / الاستخدام:</label>
                                <select id="design-size" class="w-full px-4 py-3.5 rounded-xl bg-obsidian/90 border border-white/15 focus:border-cyanNeon focus:outline-none text-white text-sm">
                                    <option value="سوشيال ميديا (1080x1350 / Story)" data-extra="0">سوشيال ميديا (فيسبوك / إنستجرام)</option>
                                    <option value="طباعة بنر / يافطة مقاس كبير CMYK" data-extra="150">طباعة بنر / يافطة كبيرة (+150 ج)</option>
                                    <option value="مقاس مزدوج (سوشيال + طباعة + ملف مفتوح)" data-extra="250">شامل (سوشيال + طباعة + PSD) (+250 ج)</option>
                                </select>
                            </div>

                            <div>
                                <label class="block text-sm font-bold text-slate-200 mb-2">3. سرعة التسليم:</label>
                                <select id="design-urgency" class="w-full px-4 py-3.5 rounded-xl bg-obsidian/90 border border-white/15 focus:border-cyanNeon focus:outline-none text-white text-sm">
                                    <option value="عادي (خلال 48 ساعة)" data-extra="0">تسليم عادي (48 ساعة)</option>
                                    <option value="مستعجل VIP (خلال 24 ساعة)" data-extra="150">مستعجل VIP خلال 24 ساعة (+150 ج)</option>
                                    <option value="فوري طوارئ (نفس اليوم)" data-extra="300">فوري نفس اليوم 🔥 (+300 ج)</option>
                                </select>
                            </div>
                        </div>

                        <!-- Project Notes / Selected Package -->
                        <div>
                            <label class="block text-sm font-bold text-slate-200 mb-2">تفاصيل الفكرة أو الكلام المطلوب في التصميم:</label>
                            <textarea id="design-notes" rows="3" placeholder="اكتب اسم الحفلة أو المحل، الألوان المفضلة، أو أي تفاصيل حابب تضيفها..." 
                                      class="w-full px-4 py-3 rounded-xl bg-obsidian/90 border border-white/15 focus:border-cyanNeon focus:outline-none text-white text-sm"></textarea>
                        </div>

                    </div>

                    <!-- Right Live Summary & Action Card (5 cols) -->
                    <div class="lg:col-span-5 glass-card rounded-2xl p-6 border border-purpleNeon/40 space-y-5">
                        <div class="flex items-center justify-between border-b border-white/10 pb-4">
                            <h3 class="text-lg font-black text-white">ملخص طلبك التقديري</h3>
                            <span class="px-2.5 py-1 rounded-lg bg-emerald-500/20 text-emerald-300 text-xs font-bold">خصم متاح للكميات</span>
                        </div>

                        <div class="space-y-3 text-sm">
                            <div class="flex justify-between text-slate-300">
                                <span>نوع التصميم:</span>
                                <span id="summary-type" class="font-bold text-white">بوستر حفلة / مهرجان</span>
                            </div>
                            <div class="flex justify-between text-slate-300">
                                <span>المقاس والصيغة:</span>
                                <span id="summary-size" class="font-bold text-cyanNeon text-left max-w-[180px] truncate">سوشيال ميديا</span>
                            </div>
                            <div class="flex justify-between text-slate-300">
                                <span>موعد التسليم:</span>
                                <span id="summary-urgency" class="font-bold text-purple-300">عادي (48 ساعة)</span>
                            </div>
                        </div>

                        <div class="p-4 rounded-xl bg-obsidian/90 border border-cyanNeon/30 flex items-center justify-between">
                            <div>
                                <span class="text-xs text-slate-400 block">التكلفة التقديرية</span>
                                <span class="text-[11px] text-slate-500">الدفع فودافون كاش أو إنستاباي</span>
                            </div>
                            <div class="text-left">
                                <span id="estimated-price" class="text-3xl font-black text-neon-gradient font-orbitron">350</span>
                                <span class="text-sm font-bold text-white mr-1">ج.م</span>
                            </div>
                        </div>

                        <div class="space-y-3 pt-2">
                            <button type="submit" class="w-full py-4 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-obsidian font-black text-base transition-all shadow-lg shadow-emerald-500/25 flex items-center justify-center gap-2.5">
                                <i class="fa-brands fa-whatsapp text-xl"></i>
                                <span>إرسال الطلب عبر واتساب الآن</span>
                            </button>
                            
                            <button type="button" id="instant-confirm-btn" class="w-full py-3 rounded-xl bg-white/5 hover:bg-white/10 border border-white/15 text-slate-200 font-bold text-sm transition flex items-center justify-center gap-2">
                                <i class="fa-solid fa-receipt text-cyanNeon"></i>
                                <span>معاينة كود الطلب الفوري</span>
                            </button>
                        </div>
                    </div>

                </form>
            </div>

        </div>
    </section>

    <!-- ==========================================
         FOOTER & SOCIAL LINKS (AZ3RENA EGYPT)
    =========================================== -->
    <footer id="contact" class="relative z-10 border-t border-white/10 bg-[#04050a] pt-16 pb-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-white/10">
                
                <!-- Brand Column -->
                <div class="lg:col-span-2 space-y-4">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-cyanNeon to-magentaNeon flex items-center justify-center font-orbitron font-black text-obsidian text-lg">
                            AZ
                        </div>
                        <div>
                            <h3 class="text-xl font-black text-white">ازعرينا ديزاين | <span class="text-cyanNeon font-orbitron text-base">az3rena design</span></h3>
                            <p class="text-xs text-purple-300">ازعرينا مصر • للإعلان والتصميم الجرافيكي المتكامل</p>
                        </div>
                    </div>
                    <p class="text-slate-400 text-sm leading-relaxed max-w-md">
                        نبتكر تصاميم جرافيك تخلي مشروعك أو حفلتك في الصدارة. خبرة في تصميم اليفط التجارية العملاقة، بوسترات المهرجانات والنجوم، الهويات البصرية، ودمج الصور الاحترافي بالذكاء الاصطناعي.
                    </p>
                    <!-- Social Media Icons -->
                    <div class="flex items-center gap-3 pt-2">
                        <a href="https://wa.me/201100041390" target="_blank" aria-label="WhatsApp" class="w-10 h-10 rounded-xl glass-panel hover:bg-emerald-500 hover:text-obsidian text-emerald-400 flex items-center justify-center transition">
                            <i class="fa-brands fa-whatsapp text-lg"></i>
                        </a>
                        <a href="#contact" aria-label="Facebook" class="w-10 h-10 rounded-xl glass-panel hover:bg-cyanNeon hover:text-obsidian text-cyanNeon flex items-center justify-center transition">
                            <i class="fa-brands fa-facebook-f text-lg"></i>
                        </a>
                        <a href="#contact" aria-label="Instagram" class="w-10 h-10 rounded-xl glass-panel hover:bg-magentaNeon hover:text-white text-magentaNeon flex items-center justify-center transition">
                            <i class="fa-brands fa-instagram text-lg"></i>
                        </a>
                        <a href="#contact" aria-label="TikTok" class="w-10 h-10 rounded-xl glass-panel hover:bg-purpleNeon hover:text-white text-purpleNeon flex items-center justify-center transition">
                            <i class="fa-brands fa-tiktok text-lg"></i>
                        </a>
                        <a href="#contact" aria-label="Behance" class="w-10 h-10 rounded-xl glass-panel hover:bg-blue-500 hover:text-white text-blue-400 flex items-center justify-center transition">
                            <i class="fa-brands fa-behance text-lg"></i>
                        </a>
                    </div>
                </div>

                <!-- Quick Links -->
                <div>
                    <h4 class="text-base font-extrabold text-white mb-4">روابط سريعة</h4>
                    <ul class="space-y-2.5 text-sm text-slate-400">
                        <li><a href="#home" class="hover:text-cyanNeon transition">الرئيسية</a></li>
                        <li><a href="#portfolio" class="hover:text-cyanNeon transition">معرض الأعمال</a></li>
                        <li><a href="#services" class="hover:text-cyanNeon transition">باقات الأسعار</a></li>
                        <li><a href="#order" class="hover:text-cyanNeon transition">حاسبة تكلفة التصميم</a></li>
                    </ul>
                </div>

                <!-- Direct Contact Info -->
                <div>
                    <h4 class="text-base font-extrabold text-white mb-4">تواصل مع ازعرينا مصر</h4>
                    <ul class="space-y-3 text-sm text-slate-400">
                        <li class="flex items-center gap-2.5">
                            <i class="fa-brands fa-whatsapp text-emerald-400 text-base"></i>
                            <a href="https://wa.me/201100041390" target="_blank" class="hover:text-emerald-400 transition font-orbitron tracking-wider text-white font-bold" dir="ltr">0110 004 1390</a>
                        </li>
                        <li class="flex items-center gap-2.5">
                            <i class="fa-solid fa-phone text-cyanNeon"></i>
                            <a href="tel:+201100041390" class="hover:text-cyanNeon transition font-orbitron tracking-wider text-slate-300" dir="ltr">01100041390</a>
                        </li>
                        <li class="flex items-center gap-2.5">
                            <i class="fa-solid fa-location-dot text-cyanNeon"></i>
                            <span>القاهرة والجيزة - خدمة أونلاين لكل مصر والوطن العربي</span>
                        </li>
                        <li class="flex items-center gap-2.5">
                            <i class="fa-solid fa-clock text-purpleNeon"></i>
                            <span>متاحون يومياً: 12 ظهراً - 2 صباحاً</span>
                        </li>
                        <li class="flex items-center gap-2.5">
                            <i class="fa-solid fa-wallet text-magentaNeon"></i>
                            <span>فودافون كاش / إنستاباي: <span class="font-orbitron text-slate-200" dir="ltr">01100041390</span></span>
                        </li>
                    </ul>
                </div>

            </div>

            <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
                <p>© 2026 جميع الحقوق محفوظة لـ <strong class="text-slate-300">ازعرينا ديزاين | az3rena design</strong>.</p>
                <p class="font-orbitron tracking-wider text-slate-400">CRAFTED WITH NEON PRECISION IN EGYPT</p>
            </div>
        </div>
    </footer>

    <!-- ==========================================
         LIGHTBOX MODAL FOR PORTFOLIO PREVIEW
    =========================================== -->
    <div id="lightbox-modal" class="fixed inset-0 z-[60] hidden items-center justify-center p-4 bg-black/85 backdrop-blur-md">
        <div class="glass-panel border border-cyanNeon/40 rounded-3xl max-w-3xl w-full overflow-hidden shadow-2xl relative animate-[fadeIn_0.25s_ease]">
            <!-- Close Button -->
            <button id="close-lightbox" aria-label="إغلاق" class="absolute top-4 left-4 z-20 w-10 h-10 rounded-full bg-obsidian/90 border border-white/20 text-white hover:text-cyanNeon hover:border-cyanNeon flex items-center justify-center transition">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>

            <div class="grid grid-cols-1 md:grid-cols-12">
                <!-- Artwork Visual Preview -->
                <div id="lightbox-visual" class="md:col-span-7 min-h-[300px] sm:min-h-[380px] flex items-center justify-center p-6 bg-obsidian">
                    <!-- Injected SVG/CSS Mockup -->
                </div>

                <!-- Project Details -->
                <div class="md:col-span-5 p-6 sm:p-7 flex flex-col justify-between bg-cardDark">
                    <div>
                        <span id="lightbox-category" class="px-3 py-1 rounded-full bg-cyanNeon/15 text-cyanNeon text-xs font-bold"></span>
                        <h3 id="lightbox-title" class="text-2xl font-black text-white mt-3"></h3>
                        <p id="lightbox-desc" class="text-slate-300 text-sm leading-relaxed mt-3"></p>
                        
                        <div class="mt-5 pt-4 border-t border-white/10 space-y-2 text-xs text-slate-400">
                            <div class="flex justify-between">
                                <span>العميل:</span>
                                <span id="lightbox-client" class="text-white font-bold"></span>
                            </div>
                            <div class="flex justify-between">
                                <span>الأدوات المستخدمة:</span>
                                <span id="lightbox-tools" class="text-cyanNeon font-orbitron font-bold"></span>
                            </div>
                        </div>
                    </div>

                    <button id="lightbox-order-btn" class="mt-6 w-full py-3.5 rounded-xl btn-neon-primary text-white font-extrabold text-sm flex items-center justify-center gap-2">
                        <span>اطلب تصميم مشابه</span>
                        <i class="fa-solid fa-wand-magic-sparkles"></i>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ==========================================
         INSTANT CONFIRMATION / TOAST MESSAGE BOX
    =========================================== -->
    <div id="confirmation-modal" class="fixed inset-0 z-[70] hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="glass-panel border border-emerald-400/50 rounded-3xl max-w-md w-full p-6 sm:p-8 text-center space-y-4 shadow-2xl">
            <div class="w-16 h-16 mx-auto rounded-2xl bg-emerald-500/20 border border-emerald-400 text-emerald-400 flex items-center justify-center text-3xl">
                <i class="fa-solid fa-check-double"></i>
            </div>
            <h3 class="text-2xl font-black text-white">تم تجهيز كود طلبك بنجاح!</h3>
            <p class="text-slate-300 text-sm">
                رقم المرجع: <span id="order-ref-code" class="font-orbitron font-bold text-cyanNeon">AZ-2026</span>
            </p>
            <div id="order-summary-box" class="p-4 rounded-xl bg-obsidian/90 border border-white/10 text-right text-xs text-slate-300 space-y-1.5 font-tajawal">
                <!-- Dynamic Order Text -->
            </div>
            <div class="flex flex-col sm:flex-row gap-3 pt-2">
                <a id="modal-wa-link" href="#" target="_blank" class="flex-1 py-3 rounded-xl bg-emerald-500 text-obsidian font-extrabold text-sm flex items-center justify-center gap-2">
                    <i class="fa-brands fa-whatsapp text-lg"></i>
                    <span>إرسال للواتساب</span>
                </a>
                <button onclick="closeConfirmModal()" class="py-3 px-5 rounded-xl bg-white/10 text-white font-bold text-sm hover:bg-white/20">
                    إغلاق
                </button>
            </div>
        </div>
    </div>

    <!-- ==========================================
         JAVASCRIPT LOGIC & INTERACTIVITY
    =========================================== -->
    <script>
        // 1. Portfolio Data with Rich Custom CSS/SVG Visual Mockups
        const portfolioItems = [
            {
                id: 1,
                category: 'signage',
                categoryLabel: 'يفط ومحلات تجارية',
                title: 'يافطة واجهة "اسلام فون"',
                client: 'اسلام فون للهواتف الذكية',
                tools: 'Illustrator • Photoshop • CMYK',
                desc: 'تصميم يافطة واجهة كلادينج مضيئة لمحل "اسلام فون" بتباين ألوان عالي يجذب الانتباه ليلاً ونهاراً مع إبراز خدمات البيع والصيانة.',
                renderArt: () => `
                    <div class="w-full h-full rounded-2xl bg-gradient-to-br from-[#041e3a] via-[#093666] to-[#021024] border-2 border-cyanNeon/50 p-5 flex flex-col justify-between relative overflow-hidden shadow-inner">
                        <div class="absolute -right-8 -top-8 w-32 h-32 rounded-full bg-cyanNeon/20 blur-xl"></div>
                        <div class="flex justify-between items-center z-10">
                            <span class="px-2.5 py-0.5 rounded bg-amber-400 text-obsidian font-black text-[10px]">ضمان & صيانة فورية</span>
                            <i class="fa-solid fa-mobile-screen-button text-cyanNeon text-2xl"></i>
                        </div>
                        <div class="my-auto text-center z-10">
                            <p class="text-xs text-cyanNeon font-bold tracking-widest mb-1">عالم الهواتف الذكية والإكسسوار</p>
                            <h4 class="text-3xl sm:text-4xl font-black text-white drop-shadow-[0_2px_12px_rgba(0,240,255,0.6)]">إسلام فون</h4>
                            <p class="font-orbitron text-xs text-amber-300 tracking-[0.25em] mt-1">ISLAM PHONE STORE</p>
                        </div>
                        <div class="flex justify-between items-center text-[11px] text-slate-200 border-t border-white/15 pt-2 z-10">
                            <span>بيع • شراء • استبدال</span>
                            <span class="text-cyanNeon font-bold font-orbitron" dir="ltr">01100041390</span>
                        </div>
                    </div>
                `
            },
            {
                id: 2,
                category: 'signage',
                categoryLabel: 'يفط ومحلات تجارية',
                title: 'هوية ويافطة "مصنع اس آر"',
                client: 'مصنع اس آر للصناعات الهندسية',
                tools: 'CorelDraw • AutoCAD • 3D Mockup',
                desc: 'تصميم يافطة صناعية وهوية بصرية متكاملة لمصنع اس آر للصناعات الهندسية والمعدنية بطابع هندسي صلب واحترافي.',
                renderArt: () => `
                    <div class="w-full h-full rounded-2xl bg-gradient-to-br from-[#1b1d24] via-[#2b303c] to-[#111318] border-2 border-amber-500/50 p-5 flex flex-col justify-between relative overflow-hidden">
                        <div class="absolute inset-0 opacity-15" style="background-image: radial-gradient(#f59e0b 1px, transparent 1px); background-size: 14px 14px;"></div>
                        <div class="flex items-center justify-between z-10">
                            <div class="w-10 h-10 rounded-lg bg-amber-500 text-obsidian font-orbitron font-black flex items-center justify-center text-lg">SR</div>
                            <span class="text-[11px] font-bold text-amber-400 border border-amber-400/40 px-2.5 py-0.5 rounded">ISO CERTIFIED</span>
                        </div>
                        <div class="my-auto text-center z-10">
                            <h4 class="text-2xl sm:text-3xl font-black text-white">مصنع <span class="text-amber-400">اس آر</span></h4>
                            <p class="text-sm font-bold text-slate-200 mt-1">للصناعات الهندسية وتشكيل المعادن</p>
                            <p class="font-orbitron text-[10px] text-slate-400 tracking-widest mt-1">SR ENGINEERING INDUSTRIES</p>
                        </div>
                        <div class="bg-amber-500/15 border border-amber-500/30 rounded-lg px-3 py-1.5 text-center text-[11px] text-amber-200 font-bold z-10">
                            دقة التنفيذ • جودة الخامات • التزام بالمواعيد
                        </div>
                    </div>
                `
            },
            {
                id: 3,
                category: 'events',
                categoryLabel: 'بوسترات حفلات وأفراح',
                title: 'بوستر مهرجان ليلة النجوم 2026',
                client: 'شركة تنظيم حفلات القاهرة',
                tools: 'Photoshop • Lightroom • AI Glow',
                desc: 'بوستر دعائي لحفلة كبرى بطابع سايبر بانك نيون وإضاءات ليزر متداخلة مع معالجة احترافية لصور النجوم.',
                renderArt: () => `
                    <div class="w-full h-full rounded-2xl bg-gradient-to-tr from-[#1f0438] via-[#4a065c] to-[#0a1938] border-2 border-magentaNeon/60 p-5 flex flex-col justify-between relative overflow-hidden">
                        <div class="absolute -bottom-10 left-1/2 -translate-x-1/2 w-48 h-48 rounded-full bg-magentaNeon/40 blur-2xl"></div>
                        <div class="flex justify-between items-center z-10">
                            <span class="px-2.5 py-0.5 rounded-full bg-magentaNeon text-white font-bold text-[10px]">LIVE CONCERT</span>
                            <i class="fa-solid fa-headphones-simple text-cyanNeon text-xl"></i>
                        </div>
                        <div class="my-auto text-center z-10 space-y-1">
                            <p class="font-orbitron text-xs text-cyanNeon tracking-widest">CAIRO MEGA NIGHT</p>
                            <h4 class="text-3xl font-black text-white drop-shadow-[0_0_15px_rgba(255,0,127,0.8)]">مهرجان الصيف</h4>
                            <p class="text-xs text-purple-200 font-bold">بمشاركة أقوى نجوم الغناء والـ DJ</p>
                        </div>
                        <div class="flex justify-between items-center glass-panel px-3 py-1.5 rounded-lg text-[11px] z-10">
                            <span class="text-amber-300 font-bold"><i class="fa-solid fa-ticket"></i> تذاكر VIP</span>
                            <span class="text-white font-orbitron">FRIDAY 9 PM</span>
                        </div>
                    </div>
                `
            },
            {
                id: 4,
                category: 'events',
                categoryLabel: 'بوسترات حفلات وأفراح',
                title: 'بوستر عيد ميلاد & تهنئة VIP',
                client: 'طلبات الأفراد والمناسبات',
                tools: 'Photoshop • 3D Typography',
                desc: 'تصميم تهنئة عيد ميلاد ملكي بتأثيرات ذهبية ونيون مع دمج احترافي لصورة صاحب المناسبة.',
                renderArt: () => `
                    <div class="w-full h-full rounded-2xl bg-gradient-to-b from-[#170b2e] via-[#0e0a1f] to-[#261405] border-2 border-amber-300/50 p-5 flex flex-col justify-between relative overflow-hidden">
                        <div class="text-center z-10">
                            <span class="text-amber-300 text-xs font-orbitron tracking-[0.3em]">SPECIAL CELEBRATION</span>
                        </div>
                        <div class="my-auto text-center z-10 space-y-2">
                            <div class="w-16 h-16 mx-auto rounded-full bg-gradient-to-tr from-amber-500 to-yellow-200 p-0.5 shadow-lg shadow-amber-500/30">
                                <div class="w-full h-full rounded-full bg-obsidian flex items-center justify-center text-amber-300 text-2xl">
                                    <i class="fa-solid fa-cake-candles"></i>
                                </div>
                            </div>
                            <h4 class="text-2xl font-black text-transparent bg-clip-text bg-gradient-to-r from-amber-200 via-yellow-400 to-amber-500">
                                عيد ميلاد سعيد VIP
                            </h4>
                            <p class="text-xs text-slate-300">تصميم خاص بأعلى جودة للستوري والطباعة</p>
                        </div>
                        <div class="text-center text-[10px] font-orbitron text-amber-300/80 z-10">
                            AZ3RENA ROYAL STUDIO
                        </div>
                    </div>
                `
            },
            {
                id: 5,
                category: 'social',
                categoryLabel: 'سوشيال ميديا وهوية بصرية',
                title: 'حملة إعلانية لمطعم برجر ومشويات',
                client: 'برجر هاوس مصر',
                tools: 'Photoshop • Color Grading',
                desc: 'تصميم بوست سوشيال ميديا شهي بعناصر طائرة وإضاءة درامية ترفع معدل التفاعل والطلبات الأونلاين.',
                renderArt: () => `
                    <div class="w-full h-full rounded-2xl bg-gradient-to-br from-[#3b0909] via-[#1f0606] to-[#3d1d04] border-2 border-orange-500/50 p-5 flex flex-col justify-between relative overflow-hidden">
                        <div class="flex justify-between items-center z-10">
                            <span class="px-2.5 py-0.5 rounded-full bg-orange-500 text-white font-black text-[10px]">خصم 30%</span>
                            <i class="fa-solid fa-burger text-amber-400 text-2xl"></i>
                        </div>
                        <div class="my-auto text-center z-10">
                            <h4 class="text-3xl font-black text-white">الطعم الأصلي</h4>
                            <p class="text-sm font-extrabold text-amber-400 mt-1">اطلب بوكس السعادة الآن</p>
                        </div>
                        <div class="bg-orange-500 text-obsidian font-black text-xs py-1.5 rounded-lg text-center z-10">
                            دليفري سريع لباب البيت 🛵
                        </div>
                    </div>
                `
            },
            {
                id: 6,
                category: 'ai',
                categoryLabel: 'دمج وتعديل صور AI',
                title: 'دمج خيالي سينمائي AI Manipulation',
                client: 'صناع المحتوى واليوتيوبرز',
                tools: 'Photoshop • Generative AI • Relight',
                desc: 'دمج صور شخصية مع بيئات خيالية مستقبلية وإعادة توزيع الإضاءة والظلال بدقة سينمائية مذهلة.',
                renderArt: () => `
                    <div class="w-full h-full rounded-2xl bg-gradient-to-tr from-[#031d26] via-[#150836] to-[#042b29] border-2 border-cyanNeon/60 p-5 flex flex-col justify-between relative overflow-hidden">
                        <div class="flex justify-between items-center z-10">
                            <span class="px-2.5 py-0.5 rounded bg-cyanNeon/20 text-cyanNeon font-orbitron font-bold text-[10px]">AI FUSION</span>
                            <i class="fa-solid fa-brain text-purpleNeon text-xl"></i>
                        </div>
                        <div class="my-auto text-center z-10 space-y-1">
                            <h4 class="text-2xl font-black text-white">خيال بلا حدود</h4>
                            <p class="text-xs text-cyanNeon font-bold">دمج احترافي + تحسين جودة 4K</p>
                        </div>
                        <div class="flex justify-center gap-2 text-[10px] font-orbitron text-slate-300 z-10">
                            <span class="px-2 py-0.5 rounded bg-white/10">RELIGHT</span>
                            <span class="px-2 py-0.5 rounded bg-white/10">8K UPSCALE</span>
                        </div>
                    </div>
                `
            }
        ];

        // Render Portfolio Cards
        const portfolioGrid = document.getElementById('portfolio-grid');

        function renderPortfolio(filter = 'all') {
            portfolioGrid.innerHTML = '';
            const filtered = filter === 'all' 
                ? portfolioItems 
                : portfolioItems.filter(item => item.category === filter);

            filtered.forEach(item => {
                const card = document.createElement('div');
                card.className = 'glass-card rounded-3xl overflow-hidden flex flex-col justify-between group cursor-pointer';
                card.innerHTML = `
                    <div class="p-4 pb-0">
                        <div class="h-56 w-full rounded-2xl overflow-hidden relative group-hover:scale-[1.02] transition-transform duration-500">
                            ${item.renderArt()}
                            <div class="absolute inset-0 bg-obsidian/60 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                                <span class="px-4 py-2 rounded-xl bg-cyanNeon text-obsidian font-extrabold text-xs flex items-center gap-2 shadow-lg">
                                    <i class="fa-solid fa-eye"></i>
                                    <span>معاينة التفاصيل</span>
                                </span>
                            </div>
                        </div>
                    </div>
                    <div class="p-6">
                        <div class="flex items-center justify-between gap-2 mb-2">
                            <span class="text-xs font-bold text-cyanNeon">${item.categoryLabel}</span>
                            <span class="text-[11px] text-slate-400 font-orbitron">${item.tools.split('•')[0]}</span>
                        </div>
                        <h3 class="text-xl font-black text-white group-hover:text-cyanNeon transition-colors">${item.title}</h3>
                        <p class="text-slate-400 text-xs mt-2 line-clamp-2 leading-relaxed">${item.desc}</p>
                    </div>
                `;
                card.addEventListener('click', () => openLightbox(item));
                portfolioGrid.appendChild(card);
            });
        }

        // Initial Render
        renderPortfolio('all');

        // Filter Tab Click Handlers
        const filterBtns = document.querySelectorAll('.filter-btn');
        filterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                filterBtns.forEach(b => {
                    b.classList.remove('active', 'bg-cyanNeon', 'text-obsidian', 'shadow-lg', 'shadow-cyanNeon/30');
                    b.classList.add('glass-panel', 'text-slate-300');
                });
                btn.classList.add('active', 'bg-cyanNeon', 'text-obsidian', 'shadow-lg', 'shadow-cyanNeon/30');
                btn.classList.remove('glass-panel', 'text-slate-300');
                renderPortfolio(btn.dataset.filter);
            });
        });

        // 2. Lightbox Modal Logic
        const lightboxModal = document.getElementById('lightbox-modal');
        const closeLightboxBtn = document.getElementById('close-lightbox');
        let currentLightboxTitle = '';

        function openLightbox(item) {
            currentLightboxTitle = item.title;
            document.getElementById('lightbox-visual').innerHTML = `<div class="w-full h-72 sm:h-80">${item.renderArt()}</div>`;
            document.getElementById('lightbox-category').textContent = item.categoryLabel;
            document.getElementById('lightbox-title').textContent = item.title;
            document.getElementById('lightbox-desc').textContent = item.desc;
            document.getElementById('lightbox-client').textContent = item.client;
            document.getElementById('lightbox-tools').textContent = item.tools;

            lightboxModal.classList.remove('hidden');
            lightboxModal.classList.add('flex');
        }

        closeLightboxBtn.addEventListener('click', () => {
            lightboxModal.classList.add('hidden');
            lightboxModal.classList.remove('flex');
        });

        lightboxModal.addEventListener('click', (e) => {
            if (e.target === lightboxModal) {
                lightboxModal.classList.add('hidden');
                lightboxModal.classList.remove('flex');
            }
        });

        document.getElementById('lightbox-order-btn').addEventListener('click', () => {
            lightboxModal.classList.add('hidden');
            lightboxModal.classList.remove('flex');
            document.getElementById('design-notes').value = `عاوز تصميم بنفس ستايل: ${currentLightboxTitle}`;
            document.getElementById('order').scrollIntoView({ behavior: 'smooth' });
        });

        // 3. Package Selection Helper -> Scrolls & Pre-fills Order Form
        function selectPackage(packageName, radioMatch) {
            const notesField = document.getElementById('design-notes');
            notesField.value = `حجز باقة: ${packageName} - برجاء التواصل لتفاصيل التنفيذ.`;
            
            const radios = document.querySelectorAll('input[name="designType"]');
            radios.forEach(r => {
                if (r.value.includes(radioMatch)) {
                    r.checked = true;
                }
            });
            calculateEstimate();
            document.getElementById('order').scrollIntoView({ behavior: 'smooth' });
        }

        // 4. Instant Price Estimator & WhatsApp Order Form
        const typeRadios = document.querySelectorAll('input[name="designType"]');
        const sizeSelect = document.getElementById('design-size');
        const urgencySelect = document.getElementById('design-urgency');
        const priceDisplay = document.getElementById('estimated-price');
        const summaryType = document.getElementById('summary-type');
        const summarySize = document.getElementById('summary-size');
        const summaryUrgency = document.getElementById('summary-urgency');

        function calculateEstimate() {
            const selectedType = document.querySelector('input[name="designType"]:checked');
            const basePrice = parseInt(selectedType.dataset.price || 350, 10);
            const sizeExtra = parseInt(sizeSelect.options[sizeSelect.selectedIndex].dataset.extra || 0, 10);
            const urgencyExtra = parseInt(urgencySelect.options[urgencySelect.selectedIndex].dataset.extra || 0, 10);

            const total = basePrice + sizeExtra + urgencyExtra;

            priceDisplay.textContent = total;
            summaryType.textContent = selectedType.value;
            summarySize.textContent = sizeSelect.value.split('(')[0].trim();
            summaryUrgency.textContent = urgencySelect.value.split('(')[0].trim();

            return {
                type: selectedType.value,
                size: sizeSelect.value,
                urgency: urgencySelect.value,
                total: total
            };
        }

        typeRadios.forEach(r => r.addEventListener('change', calculateEstimate));
        sizeSelect.addEventListener('change', calculateEstimate);
        urgencySelect.addEventListener('change', calculateEstimate);

        function buildWhatsAppURL() {
            const name = document.getElementById('client-name').value.trim() || 'عميل جديد';
            const phone = document.getElementById('client-phone').value.trim() || 'غير محدد';
            const notes = document.getElementById('design-notes').value.trim() || 'لا توجد ملاحظات إضافية';
            const est = calculateEstimate();

            const message = `أهلاً az3rena design 🎨\n` +
                `طلب تصميم جديد من الموقع:\n` +
                `• الاسم/البراند: ${name}\n` +
                `• رقم التواصل: ${phone}\n` +
                `• نوع التصميم: ${est.type}\n` +
                `• المقاس: ${est.size}\n` +
                `• التسليم: ${est.urgency}\n` +
                `• التكلفة التقديرية: ${est.total} جنيه مصري\n` +
                `• التفاصيل: ${notes}`;

            return `https://wa.me/201100041390?text=${encodeURIComponent(message)}`;
        }

        document.getElementById('custom-order-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const waUrl = buildWhatsAppURL();
            window.open(waUrl, '_blank', 'noopener,noreferrer');
        });

        // Instant Confirmation Modal Preview
        const confirmModal = document.getElementById('confirmation-modal');
        document.getElementById('instant-confirm-btn').addEventListener('click', () => {
            const name = document.getElementById('client-name').value.trim() || 'عميل ازعرينا VIP';
            const est = calculateEstimate();
            const randomCode = 'AZ-' + Math.floor(1000 + Math.random() * 9000);

            document.getElementById('order-ref-code').textContent = randomCode;
            document.getElementById('order-summary-box').innerHTML = `
                <p><strong>العميل:</strong> ${name}</p>
                <p><strong>الخدمة:</strong> ${est.type}</p>
                <p><strong>المقاس:</strong> ${est.size}</p>
                <p><strong>موعد التسليم:</strong> ${est.urgency}</p>
                <p class="text-cyanNeon font-bold pt-1">الإجمالي التقديري: ${est.total} جنيه مصري</p>
            `;
            document.getElementById('modal-wa-link').href = buildWhatsAppURL();
            confirmModal.classList.remove('hidden');
            confirmModal.classList.add('flex');
        });

        function closeConfirmModal() {
            confirmModal.classList.add('hidden');
            confirmModal.classList.remove('flex');
        }

        // 5. Dynamic Hero Specialty Rotator
        const specialties = [
            'بوسترات الحفلات والمهرجانات',
            'يفط المحلات والشركات والواجهات',
            'حملات السوشيال ميديا الإبداعية',
            'دمج وتعديل الصور بالذكاء الاصطناعي AI',
            'الهويات البصرية واللوجوهات التجارية'
        ];
        let specIndex = 0;
        const specEl = document.getElementById('typed-specialty');
        setInterval(() => {
            specIndex = (specIndex + 1) % specialties.length;
            specEl.style.opacity = 0;
            setTimeout(() => {
                specEl.textContent = specialties[specIndex];
                specEl.style.opacity = 1;
            }, 250);
        }, 3000);
        specEl.style.transition = 'opacity 0.25s ease';

        // 6. Mobile Navigation Drawer Toggle
        const mobileBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        mobileBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });
        document.querySelectorAll('.mobile-link').forEach(link => {
            link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
        });

        // 7. Scroll Reveal & Animated Stats Counters
        const revealElements = document.querySelectorAll('.reveal');
        const counters = document.querySelectorAll('.counter');
        let countersStarted = false;

        function handleScrollAnimations() {
            const triggerBottom = window.innerHeight * 0.9;
            revealElements.forEach(el => {
                const top = el.getBoundingClientRect().top;
                if (top < triggerBottom) {
                    el.classList.add('active');
                }
            });

            // Trigger Counters when visible
            if (!countersStarted && counters.length > 0) {
                const firstCounterTop = counters[0].getBoundingClientRect().top;
                if (firstCounterTop < triggerBottom) {
                    countersStarted = true;
                    counters.forEach(counter => {
                        const target = +counter.dataset.target;
                        const increment = Math.ceil(target / 45);
                        let current = 0;
                        const updateCounter = () => {
                            current += increment;
                            if (current < target) {
                                counter.textContent = current;
                                requestAnimationFrame(updateCounter);
                            } else {
                                counter.textContent = target;
                            }
                        };
                        updateCounter();
                    });
                }
            }
        }

        window.addEventListener('scroll', handleScrollAnimations);
        window.addEventListener('load', handleScrollAnimations);
    </script>
</body>
</html>
