<!DOCTYPE html>
<html lang="vi" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AquaSTEMLab | Vòng Tuần Hoàn Cá & Rau Má Trong Dạy Học STEM</title>
    
    <!-- Google Fonts: Be Vietnam Pro & Space Grotesk -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <!-- Cấu hình bảng màu Đen - Hồng sang trọng & Font chữ -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        obsidian: '#0a0a0c',
                        charcoal: '#141418',
                        charcoalLight: '#1c1c22',
                        pinkNeon: '#ff2a85',
                        pinkRose: '#ff5ca0',
                        pinkBlush: '#ffb3d1',
                    },
                    fontFamily: {
                        display: ['"Space Grotesk"', '"Be Vietnam Pro"', 'sans-serif'],
                        sans: ['"Be Vietnam Pro"', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <style>
        /* Hiệu ứng kính mờ Đen - Hồng cho thanh điều hướng */
        .glass-nav {
            background: rgba(10, 10, 12, 0.78);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border-bottom: 1px solid rgba(255, 42, 133, 0.18);
        }

        /* Hiệu ứng xuất hiện mượt mà khi cuộn trang */
        .reveal {
            opacity: 0;
            transform: translateY(28px);
            transition: all 0.85s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }
        .delay-100 { transition-delay: 100ms; }
        .delay-200 { transition-delay: 200ms; }
        .delay-300 { transition-delay: 300ms; }

        /* Hiệu ứng zoom ảnh */
        .img-zoom-container {
            overflow: hidden;
        }
        .img-zoom-container img {
            transition: transform 0.8s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .img-zoom-container:hover img {
            transform: scale(1.06);
        }

        /* Hiệu ứng phát sáng hồng neon */
        .pink-glow {
            box-shadow: 0 0 30px rgba(255, 42, 133, 0.22);
        }

        /* Tùy chỉnh thanh trượt Range Input màu hồng */
        input[type="range"] {
            -webkit-appearance: none;
            appearance: none;
            background: #23232b;
            height: 8px;
            border-radius: 999px;
            outline: none;
        }
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 22px;
            height: 22px;
            border-radius: 50%;
            background: #ff2a85;
            cursor: pointer;
            border: 3px solid #ffb3d1;
            box-shadow: 0 0 15px rgba(255, 42, 133, 0.8);
            transition: transform 0.2s ease;
        }
        input[type="range"]::-webkit-slider-thumb:hover {
            transform: scale(1.15);
        }
    </style>
</head>
<body class="bg-obsidian text-white font-sans antialiased selection:bg-pinkNeon selection:text-white overflow-x-hidden">

    <!-- ==================== 1. NAVBAR KÍNH MỜ CỐ ĐỊNH ==================== -->
    <header id="navbar" class="fixed top-0 left-0 right-0 z-50 transition-all duration-300 glass-nav">
        <div class="max-w-7xl mx-auto px-6 lg:px-10 h-20 flex items-center justify-between">
            <!-- Logo AquaSTEMLab -->
            <a href="#hero" class="flex items-center gap-3 group">
                <div class="w-10 h-10 rounded-xl border border-pinkNeon/60 flex items-center justify-center bg-charcoal group-hover:bg-pinkNeon transition-all duration-300 pink-glow">
                    <i data-lucide="flask-conical" class="w-5 h-5 text-pinkNeon group-hover:text-white transition-colors"></i>
                </div>
                <div>
                    <span class="font-display text-xl sm:text-2xl font-bold tracking-tight text-white">Aqua<span class="text-pinkNeon">STEM</span>Lab</span>
                    <p class="text-[9px] uppercase tracking-[0.24em] text-pinkBlush/70 -mt-1">Bio-Cycle Education</p>
                </div>
            </a>

            <!-- Menu Desktop -->
            <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-white/80">
                <a href="#overview" class="hover:text-pinkNeon transition-colors">Tổng quan STEM</a>
                <a href="#cycle" class="hover:text-pinkNeon transition-colors">Vòng tuần hoàn Cá & Rau má</a>
                <a href="#stem-subjects" class="hover:text-pinkNeon transition-colors">Ứng dụng Dạy học</a>
                <a href="#simulator" class="hover:text-pinkNeon transition-colors">Phòng thí nghiệm ảo</a>
            </nav>

            <!-- CTA Button & Mobile Menu Button -->
            <div class="flex items-center gap-3">
                <button onclick="openLessonModal()" class="hidden sm:inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-pinkNeon text-white font-semibold text-xs uppercase tracking-wider hover:bg-pinkRose transition-all shadow-lg shadow-pinkNeon/30">
                    <i data-lucide="book-open-check" class="w-4 h-4"></i>
                    <span>Tải Giáo án / Mô phỏng</span>
                </button>
                <button id="mobile-menu-btn" class="md:hidden text-white p-2 rounded-xl hover:bg-white/10 transition-colors" aria-label="Mở menu">
                    <i data-lucide="menu" class="w-6 h-6"></i>
                </button>
            </div>
        </div>

        <!-- Menu Mobile -->
        <div id="mobile-menu" class="hidden md:hidden bg-charcoal/95 backdrop-blur-xl border-t border-pinkNeon/25 px-6 py-6 space-y-4">
            <a href="#overview" class="block text-white/90 hover:text-pinkNeon py-2 text-base font-medium mobile-link">Tổng quan STEM</a>
            <a href="#cycle" class="block text-white/90 hover:text-pinkNeon py-2 text-base font-medium mobile-link">Vòng tuần hoàn Cá & Rau má</a>
            <a href="#stem-subjects" class="block text-white/90 hover:text-pinkNeon py-2 text-base font-medium mobile-link">Ứng dụng Dạy học</a>
            <a href="#simulator" class="block text-white/90 hover:text-pinkNeon py-2 text-base font-medium mobile-link">Phòng thí nghiệm ảo</a>
            <button onclick="openLessonModal()" class="w-full mt-2 py-3 rounded-full bg-pinkNeon text-white font-semibold text-xs uppercase tracking-wider shadow-lg shadow-pinkNeon/25">
                Tải Giáo án / Mô phỏng
            </button>
        </div>
    </header>

    <!-- ==================== 2. HERO SECTION ==================== -->
    <section id="hero" class="relative min-h-screen flex items-center justify-center overflow-hidden bg-obsidian pt-20">
        <!-- Ảnh nền phòng thí nghiệm thực vật hiện đại -->
        <img 
            src="https://images.unsplash.com/photo-1530836369250-ef72a3f5cda8?auto=format&fit=crop&w=2070&q=85" 
            alt="Phòng thí nghiệm thủy canh và hệ sinh thái AquaSTEMLab"
            onerror="this.src='https://placehold.co/1920x1080/0a0a0c/ff2a85?text=AquaSTEMLab+Bio+Cycle'"
            class="absolute inset-0 w-full h-full object-cover opacity-30 scale-105"
        >
        <!-- Lớp phủ gradient Đen - Hồng -->
        <div class="absolute inset-0 bg-gradient-to-b from-obsidian/90 via-obsidian/70 to-obsidian"></div>
        <div class="absolute top-1/3 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[540px] h-[540px] bg-pinkNeon/15 rounded-full blur-[130px] pointer-events-none"></div>

        <!-- Nội dung chính Hero -->
        <div class="relative z-10 max-w-5xl mx-auto px-6 text-center">
            <div class="inline-flex items-center gap-2.5 px-4 py-1.5 rounded-full border border-pinkNeon/40 bg-charcoal/80 backdrop-blur-md text-pinkBlush text-xs font-semibold uppercase tracking-[0.2em] mb-8 reveal active">
                <span class="w-2 h-2 rounded-full bg-pinkNeon animate-ping"></span>
                <span>MÔ HÌNH GIÁO DỤC STEM THỰC HÀNH</span>
            </div>

            <h1 class="font-display text-4xl sm:text-6xl lg:text-7xl font-bold text-white leading-[1.12] tracking-tight mb-6 reveal active delay-100">
                Vòng Tuần Hoàn Sinh Thái <br>
                <span class="text-transparent bg-clip-text bg-gradient-to-r from-pinkBlush via-pinkNeon to-pinkRose">Cá & Rau Má</span> Trong Dạy Học
            </h1>

            <p class="max-w-2xl mx-auto text-base sm:text-lg text-white/75 font-light leading-relaxed mb-10 reveal active delay-200">
                Khám phá sự cộng sinh kỳ diệu giữa <strong class="text-pinkBlush font-medium">Cá nước ngọt</strong>, <strong class="text-pinkBlush font-medium">Hệ vi sinh Nitrat hóa</strong> và cây <strong class="text-pinkBlush font-medium">Rau má (<em>Centella asiatica</em>)</strong> — mô hình học tập trực quan kết nối Sinh học, Hóa học, Công nghệ và Toán học ngay tại lớp học.
            </p>

            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 reveal active delay-300">
                <a href="#cycle" class="w-full sm:w-auto px-8 py-4 rounded-full bg-pinkNeon text-white font-semibold text-sm uppercase tracking-wider hover:bg-pinkRose transition-all shadow-xl shadow-pinkNeon/30 flex items-center justify-center gap-2">
                    <span>Khám Phá Chu Trình 3 Bước</span>
                    <i data-lucide="arrow-down" class="w-4 h-4"></i>
                </a>
                <a href="#simulator" class="w-full sm:w-auto px-8 py-4 rounded-full border border-pinkNeon/40 bg-charcoal/70 backdrop-blur-md text-pinkBlush font-semibold text-sm uppercase tracking-wider hover:bg-pinkNeon/15 hover:border-pinkNeon transition-all flex items-center justify-center gap-2">
                    <i data-lucide="sliders" class="w-4 h-4 text-pinkNeon"></i>
                    <span>Chạy Mô Phỏng Lớp Học</span>
                </a>
            </div>
        </div>
    </section>

    <!-- ==================== 3. TỔNG QUAN STEM ==================== -->
    <section id="overview" class="py-20 lg:py-28 px-6 lg:px-10 max-w-7xl mx-auto border-t border-white/5">
        <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 reveal">
                <p class="text-pinkNeon font-semibold text-xs uppercase tracking-[0.25em] mb-3">Tại Sao Chọn Cá & Rau Má?</p>
                <h2 class="font-display text-3xl sm:text-5xl font-bold text-white leading-tight mb-6">
                    Phòng Thí Nghiệm Sống Thu Nhỏ Ngay Trong Trường Học
                </h2>
                <p class="text-white/75 leading-relaxed mb-6">
                    <strong class="text-pinkBlush">Rau má (<em>Centella asiatica</em>)</strong> là loài thực vật bản địa quen thuộc với học sinh Việt Nam, có bộ rễ chùm phát triển mạnh, khả năng hấp thụ Nitrat vượt trội, chịu bóng bán phần tốt và ít sâu bệnh — lý tưởng cho các mô hình Aquaponics quy mô bàn học.
                </p>
                <div class="grid sm:grid-cols-2 gap-4 pt-2">
                    <div class="bg-charcoal border border-pinkNeon/20 rounded-2xl p-4 flex items-start gap-3">
                        <div class="w-10 h-10 rounded-xl bg-pinkNeon/15 flex items-center justify-center text-pinkNeon shrink-0">
                            <i data-lucide="sprout" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <h4 class="font-semibold text-sm text-white">Rau má sinh trưởng nhanh</h4>
                            <p class="text-xs text-white/60 mt-1">Thu hoạch sau 25–30 ngày, dễ quan sát sự phát triển rễ và lá.</p>
                        </div>
                    </div>
                    <div class="bg-charcoal border border-pinkNeon/20 rounded-2xl p-4 flex items-start gap-3">
                        <div class="w-10 h-10 rounded-xl bg-pinkNeon/15 flex items-center justify-center text-pinkNeon shrink-0">
                            <i data-lucide="graduation-cap" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <h4 class="font-semibold text-sm text-white">Chuẩn chương trình GDPT</h4>
                            <p class="text-xs text-white/60 mt-1">Trực quan hóa chu trình Nitơ, trao đổi chất và cân bằng hệ sinh thái.</p>
                        </div>
                    </div>
                </div>
            </div>

            <div class="lg:col-span-6 reveal delay-200">
                <div class="relative rounded-3xl img-zoom-container border border-pinkNeon/30 bg-charcoal pink-glow">
                    <img 
                        src="https://images.unsplash.com/photo-1558449028-b53a39d100fc?auto=format&fit=crop&w=1200&q=85" 
                        alt="Cây rau xanh phát triển trong hệ thống thủy canh tuần hoàn"
                        onerror="this.src='https://placehold.co/800x550/141418/ff2a85?text=Centella+Asiatica+Aquaponics'"
                        class="w-full h-[360px] sm:h-[420px] object-cover opacity-90"
                    >
                    <div class="absolute inset-0 bg-gradient-to-t from-obsidian via-transparent to-transparent"></div>
                    <div class="absolute bottom-5 left-5 right-5 bg-charcoal/90 backdrop-blur-md border border-pinkNeon/35 rounded-2xl p-4 flex items-center justify-between">
                        <div>
                            <span class="text-[11px] uppercase tracking-widest text-pinkNeon font-semibold">Đối tượng nghiên cứu</span>
                            <p class="font-display text-base sm:text-lg font-bold text-white">Cá Nước Ngọt + Vi Sinh + Rau Má</p>
                        </div>
                        <span class="px-3 py-1 rounded-full bg-pinkNeon/20 text-pinkBlush text-xs font-semibold border border-pinkNeon/40">100% Khép kín</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== 4. VÒNG TUẦN HOÀN CÁ & RAU MÁ (TƯƠNG TÁC 3 BƯỚC) ==================== -->
    <section id="cycle" class="py-24 bg-charcoal/40 border-y border-white/5 px-6 lg:px-10">
        <div class="max-w-7xl mx-auto">
            <div class="text-center max-w-2xl mx-auto mb-16 reveal">
                <p class="text-pinkNeon font-semibold text-xs uppercase tracking-[0.25em] mb-3">Cơ Chế Sinh Hóa Học</p>
                <h2 class="font-display text-3xl sm:text-5xl font-bold text-white mb-4">Vòng Tuần Hoàn Cá & Rau Má</h2>
                <p class="text-white/70 text-sm sm:text-base">Nhấn chọn từng mắt xích bên dưới để xem phương trình hóa học, vai trò sinh học và các chỉ số kỹ thuật chuẩn trong giảng dạy.</p>
            </div>

            <!-- 3 Nút/Thẻ Giai Đoạn -->
            <div class="grid md:grid-cols-3 gap-6 relative mb-10">
                <!-- Đường nối trang trí trên desktop -->
                <div class="hidden md:block absolute top-1/2 left-12 right-12 h-0.5 bg-gradient-to-r from-pinkNeon/20 via-pinkNeon to-pinkNeon/20 -z-10"></div>

                <!-- Bước 1: Bể nuôi Cá -->
                <div onclick="selectCycleStage(1)" id="stage-card-1" class="stage-card cursor-pointer bg-charcoal rounded-3xl overflow-hidden border-2 border-pinkNeon pink-glow transition-all duration-300 reveal">
                    <div class="h-48 img-zoom-container relative">
                        <img 
                            src="https://images.unsplash.com/photo-1522069169874-c58ec4b76be5?auto=format&fit=crop&w=900&q=80" 
                            alt="Bể nuôi cá rô phi, cá trê, cá bảy màu"
                            onerror="this.src='https://placehold.co/600x400/141418/ff2a85?text=Buoc+1+Be+Nuoi+Ca'"
                            class="w-full h-full object-cover"
                        >
                        <div class="absolute inset-0 bg-gradient-to-t from-charcoal via-transparent to-transparent"></div>
                        <span class="absolute top-4 left-4 font-display text-sm font-bold text-white bg-pinkNeon px-3.5 py-1 rounded-full shadow-lg">Bước 01</span>
                    </div>
                    <div class="p-6">
                        <div class="flex items-center gap-2.5 mb-2">
                            <i data-lucide="fish" class="w-5 h-5 text-pinkNeon"></i>
                            <h3 class="font-display text-xl font-bold text-white">Bể Nuôi Cá</h3>
                        </div>
                        <p class="text-white/65 text-xs sm:text-sm leading-relaxed">
                            Cá Rô Phi, Cá Trê hoặc Cá Bảy Màu tiêu hóa thức ăn và bài tiết chất thải giàu <span class="text-pinkBlush font-semibold">Amoniac (NH₃ / NH₄⁺)</span> vào nước.
                        </p>
                    </div>
                </div>

                <!-- Bước 2: Hệ vi sinh Nitrat hóa -->
                <div onclick="selectCycleStage(2)" id="stage-card-2" class="stage-card cursor-pointer bg-charcoal rounded-3xl overflow-hidden border-2 border-white/10 hover:border-pinkNeon/50 transition-all duration-300 reveal delay-100">
                    <div class="h-48 img-zoom-container relative">
                        <img 
                            src="https://images.unsplash.com/photo-1518531933037-91b2f5f229cc?auto=format&fit=crop&w=900&q=80" 
                            alt="Hệ vi sinh Nitrat hóa Nitrosomonas và Nitrobacter"
                            onerror="this.src='https://placehold.co/600x400/141418/ff2a85?text=Buoc+2+He+Vi+Sinh'"
                            class="w-full h-full object-cover"
                        >
                        <div class="absolute inset-0 bg-gradient-to-t from-charcoal via-transparent to-transparent"></div>
                        <span class="absolute top-4 left-4 font-display text-sm font-bold text-pinkBlush bg-obsidian/90 border border-pinkNeon/50 px-3.5 py-1 rounded-full">Bước 02</span>
                    </div>
                    <div class="p-6">
                        <div class="flex items-center gap-2.5 mb-2">
                            <i data-lucide="microscope" class="w-5 h-5 text-pinkNeon"></i>
                            <h3 class="font-display text-xl font-bold text-white">Hệ Vi Sinh Nitrat Hóa</h3>
                        </div>
                        <p class="text-white/65 text-xs sm:text-sm leading-relaxed">
                            Vi khuẩn <em class="text-pinkBlush">Nitrosomonas</em> & <em class="text-pinkBlush">Nitrobacter</em> oxy hóa NH₃ độc hại thành Nitrit (NO₂⁻) rồi thành <span class="text-pinkBlush font-semibold">Nitrat (NO₃⁻)</span>.
                        </p>
                    </div>
                </div>

                <!-- Bước 3: Khay trồng Rau má -->
                <div onclick="selectCycleStage(3)" id="stage-card-3" class="stage-card cursor-pointer bg-charcoal rounded-3xl overflow-hidden border-2 border-white/10 hover:border-pinkNeon/50 transition-all duration-300 reveal delay-200">
                    <div class="h-48 img-zoom-container relative">
                        <img 
                            src="https://images.unsplash.com/photo-1591857177580-dc82b9ac4e1e?auto=format&fit=crop&w=900&q=80" 
                            alt="Khay trồng rau má Centella asiatica lọc sạch nước"
                            onerror="this.src='https://placehold.co/600x400/141418/ff2a85?text=Buoc+3+Khay+Rau+Ma'"
                            class="w-full h-full object-cover"
                        >
                        <div class="absolute inset-0 bg-gradient-to-t from-charcoal via-transparent to-transparent"></div>
                        <span class="absolute top-4 left-4 font-display text-sm font-bold text-pinkBlush bg-obsidian/90 border border-pinkNeon/50 px-3.5 py-1 rounded-full">Bước 03</span>
                    </div>
                    <div class="p-6">
                        <div class="flex items-center gap-2.5 mb-2">
                            <i data-lucide="leaf" class="w-5 h-5 text-pinkNeon"></i>
                            <h3 class="font-display text-xl font-bold text-white">Khay Trồng Rau Má</h3>
                        </div>
                        <p class="text-white/65 text-xs sm:text-sm leading-relaxed">
                            Rễ <strong class="text-pinkBlush">Rau má (<em>Centella asiatica</em>)</strong> hấp thụ ion NO₃⁻ để tổng hợp protein, đồng thời lọc sạch nước trả về bể cá.
                        </p>
                    </div>
                </div>
            </div>

            <!-- Bảng Phân Tích Chi Tiết Tương Tác (Phương trình hóa học, Vai trò sinh học, Chỉ số môi trường) -->
            <div id="cycle-detail-panel" class="bg-charcoal border border-pinkNeon/40 rounded-3xl p-6 sm:p-10 shadow-2xl pink-glow reveal">
                <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 pb-6 mb-6 border-b border-white/10">
                    <div>
                        <span id="panel-badge" class="inline-block text-xs font-bold uppercase tracking-widest text-pinkNeon mb-1">Giai đoạn 01 / 03 — Khởi nguồn dinh dưỡng</span>
                        <h3 id="panel-title" class="font-display text-2xl sm:text-3xl font-bold text-white">Bể Nuôi Cá (Cá Rô Phi / Cá Trê / Cá Bảy Màu)</h3>
                    </div>
                    <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-obsidian border border-pinkNeon/30 text-xs text-pinkBlush">
                        <i data-lucide="refresh-ccw" class="w-4 h-4 text-pinkNeon"></i>
                        <span>Dòng chảy tuần hoàn liên tục</span>
                    </div>
                </div>

                <div class="grid lg:grid-cols-12 gap-6">
                    <!-- Phương trình hóa học -->
                    <div class="lg:col-span-4 bg-obsidian/90 border border-pinkNeon/25 rounded-2xl p-5">
                        <div class="flex items-center gap-2 text-pinkNeon text-xs font-bold uppercase tracking-wider mb-3">
                            <i data-lucide="atom" class="w-4 h-4"></i>
                            <span>Phương Trình Hóa Sinh</span>
                        </div>
                        <p id="panel-equation" class="font-display text-base sm:text-lg font-semibold text-pinkBlush bg-charcoal px-4 py-3 rounded-xl border border-white/5 mb-3">
                            Protein (Thức ăn) → NH₃ + NH₄⁺ + CO₂
                        </p>
                        <p id="panel-equation-note" class="text-xs text-white/65 leading-relaxed">
                            Khoảng 70–80% Nitơ trong thức ăn được cá bài tiết qua mang và chất thải dưới dạng Amoniac tự do (NH₃) và ion Amoni (NH₄⁺).
                        </p>
                    </div>

                    <!-- Vai trò sinh học & Giảng dạy -->
                    <div class="lg:col-span-5 bg-obsidian/90 border border-pinkNeon/25 rounded-2xl p-5">
                        <div class="flex items-center gap-2 text-pinkNeon text-xs font-bold uppercase tracking-wider mb-3">
                            <i data-lucide="dna" class="w-4 h-4"></i>
                            <span>Vai Trò Sinh Học & Điểm Nhấn Bài Giảng</span>
                        </div>
                        <p id="panel-biology" class="text-sm text-white/85 leading-relaxed">
                            Học sinh quan sát tập tính hô hấp, tiêu hóa của cá nước ngọt (như cá Bảy màu cho bể mini hoặc cá Rô phi cho bể lớn) và hiểu được vì sao nồng độ NH₃ cao lại gây độc cho mang cá nếu không có hệ lọc sinh học.
                        </p>
                    </div>

                    <!-- Chỉ số kỹ thuật chuẩn -->
                    <div class="lg:col-span-3 bg-obsidian/90 border border-pinkNeon/25 rounded-2xl p-5 flex flex-col justify-between">
                        <div class="flex items-center gap-2 text-pinkNeon text-xs font-bold uppercase tracking-wider mb-3">
                            <i data-lucide="activity" class="w-4 h-4"></i>
                            <span>Chỉ Số Lý Tưởng</span>
                        </div>
                        <div class="space-y-2.5 text-xs">
                            <div class="flex justify-between items-center py-1.5 border-b border-white/10">
                                <span class="text-white/60">Độ pH nước:</span>
                                <span id="panel-ph" class="font-display font-bold text-pinkBlush">6.8 – 7.2</span>
                            </div>
                            <div class="flex justify-between items-center py-1.5 border-b border-white/10">
                                <span class="text-white/60">Oxy hòa tan (DO):</span>
                                <span id="panel-do" class="font-display font-bold text-pinkBlush">&gt; 5.0 mg/L</span>
                            </div>
                            <div class="flex justify-between items-center py-1.5">
                                <span class="text-white/60">Nhiệt độ:</span>
                                <span id="panel-temp" class="font-display font-bold text-pinkBlush">25°C – 28°C</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== 5. ỨNG DỤNG TRONG DẠY HỌC LIÊN MÔN STEM ==================== -->
    <section id="stem-subjects" class="py-24 px-6 lg:px-10 max-w-7xl mx-auto">
        <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6 reveal">
            <div class="max-w-2xl">
                <p class="text-pinkNeon font-semibold text-xs uppercase tracking-[0.25em] mb-3">Tích Hợp Liên Môn</p>
                <h2 class="font-display text-3xl sm:text-5xl font-bold text-white leading-tight">Ứng Dụng Trong Dạy Học <span class="text-pinkNeon">S-T-E-M</span></h2>
            </div>
            <p class="text-white/65 max-w-md text-sm leading-relaxed">
                Một mô hình thực hành duy nhất nhưng bao quát trọn vẹn 4 trụ cột kiến thức giúp học sinh phát triển tư duy hệ thống và giải quyết vấn đề thực tiễn.
            </p>
        </div>

        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <!-- S - Science -->
            <div class="group bg-charcoal border border-white/10 hover:border-pinkNeon rounded-3xl p-7 transition-all duration-300 hover:-translate-y-2 reveal">
                <div class="flex items-center justify-between mb-6">
                    <div class="w-12 h-12 rounded-2xl bg-pinkNeon/15 border border-pinkNeon/30 flex items-center justify-center text-pinkNeon group-hover:bg-pinkNeon group-hover:text-white transition-colors">
                        <i data-lucide="flask-round" class="w-6 h-6"></i>
                    </div>
                    <span class="font-display text-3xl font-bold text-white/15 group-hover:text-pinkNeon/40 transition-colors">S</span>
                </div>
                <h3 class="font-display text-xl font-bold text-white mb-2">Science (Khoa Học)</h3>
                <p class="text-pinkBlush text-xs font-medium mb-3">Sinh học & Hóa học</p>
                <p class="text-white/65 text-sm leading-relaxed">
                    Khảo sát chu trình chuyển hóa Nitơ (NH₃ → NO₂⁻ → NO₃⁻), quá trình quang hợp của rau má, cân bằng độ pH và mối quan hệ cộng sinh trong quần xã.
                </p>
            </div>

            <!-- T - Technology -->
            <div class="group bg-charcoal border border-white/10 hover:border-pinkNeon rounded-3xl p-7 transition-all duration-300 hover:-translate-y-2 reveal delay-100">
                <div class="flex items-center justify-between mb-6">
                    <div class="w-12 h-12 rounded-2xl bg-pinkNeon/15 border border-pinkNeon/30 flex items-center justify-center text-pinkNeon group-hover:bg-pinkNeon group-hover:text-white transition-colors">
                        <i data-lucide="cpu" class="w-6 h-6"></i>
                    </div>
                    <span class="font-display text-3xl font-bold text-white/15 group-hover:text-pinkNeon/40 transition-colors">T</span>
                </div>
                <h3 class="font-display text-xl font-bold text-white mb-2">Technology (Công Nghệ)</h3>
                <p class="text-pinkBlush text-xs font-medium mb-3">Cảm biến IoT & Tự động hóa</p>
                <p class="text-white/65 text-sm leading-relaxed">
                    Ứng dụng vi điều khiển ESP32/Arduino kết nối cảm biến đo nhiệt độ nước, TDS, mực nước và lập trình hẹn giờ bật/tắt máy bơm chìm, đèn LED quang phổ.
                </p>
            </div>

            <!-- E - Engineering -->
            <div class="group bg-charcoal border border-white/10 hover:border-pinkNeon rounded-3xl p-7 transition-all duration-300 hover:-translate-y-2 reveal delay-200">
                <div class="flex items-center justify-between mb-6">
                    <div class="w-12 h-12 rounded-2xl bg-pinkNeon/15 border border-pinkNeon/30 flex items-center justify-center text-pinkNeon group-hover:bg-pinkNeon group-hover:text-white transition-colors">
                        <i data-lucide="wrench" class="w-6 h-6"></i>
                    </div>
                    <span class="font-display text-3xl font-bold text-white/15 group-hover:text-pinkNeon/40 transition-colors">E</span>
                </div>
                <h3 class="font-display text-xl font-bold text-white mb-2">Engineering (Kỹ Thuật)</h3>
                <p class="text-pinkBlush text-xs font-medium mb-3">Thiết kế hệ lọc & Siphon</p>
                <p class="text-white/65 text-sm leading-relaxed">
                    Thiết kế bản vẽ 3D khung giàn, chế tạo bộ lọc cơ học lắng cặn, lắp đặt van xả tràn tự động Bell Siphon dựa trên nguyên lý áp suất chất lỏng.
                </p>
            </div>

            <!-- M - Mathematics -->
            <div class="group bg-charcoal border border-white/10 hover:border-pinkNeon rounded-3xl p-7 transition-all duration-300 hover:-translate-y-2 reveal delay-300">
                <div class="flex items-center justify-between mb-6">
                    <div class="w-12 h-12 rounded-2xl bg-pinkNeon/15 border border-pinkNeon/30 flex items-center justify-center text-pinkNeon group-hover:bg-pinkNeon group-hover:text-white transition-colors">
                        <i data-lucide="calculator" class="w-6 h-6"></i>
                    </div>
                    <span class="font-display text-3xl font-bold text-white/15 group-hover:text-pinkNeon/40 transition-colors">M</span>
                </div>
                <h3 class="font-display text-xl font-bold text-white mb-2">Mathematics (Toán Học)</h3>
                <p class="text-pinkBlush text-xs font-medium mb-3">Tối ưu mật độ & Thống kê</p>
                <p class="text-white/65 text-sm leading-relaxed">
                    Tính toán thể tích bể nuôi, mật độ thả cá tối ưu, tỷ lệ diện tích khay trồng rau má tương ứng và vẽ đồ thị tăng trưởng chiều cao cây theo tuần.
                </p>
            </div>
        </div>
    </section>

    <!-- ==================== 6. PHÒNG THÍ NGHIỆM ẢO & PHIẾU HỌC TẬP ==================== -->
    <section id="simulator" class="py-24 bg-charcoal/50 border-t border-white/5 px-6 lg:px-10">
        <div class="max-w-6xl mx-auto">
            <div class="text-center max-w-2xl mx-auto mb-14 reveal">
                <p class="text-pinkNeon font-semibold text-xs uppercase tracking-[0.25em] mb-3">Thực Hành Tương Tác</p>
                <h2 class="font-display text-3xl sm:text-5xl font-bold text-white mb-4">Phòng Thí Nghiệm Ảo Lớp Học</h2>
                <p class="text-white/70 text-sm sm:text-base">Học sinh điều chỉnh <strong class="text-pinkBlush">Số lượng cá</strong> để tính toán tự động lượng Amoniac sinh ra, lượng Nitrat chuyển hóa và diện tích khay trồng Rau má cần thiết để cân bằng hệ sinh thái.</p>
            </div>

            <div class="bg-charcoal border border-pinkNeon/35 rounded-3xl p-6 sm:p-10 shadow-2xl pink-glow reveal">
                <!-- Thanh điều khiển Slider -->
                <div class="bg-obsidian border border-white/10 rounded-2xl p-6 mb-8">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
                        <label for="fish-slider" class="font-display text-lg font-bold text-white flex items-center gap-2">
                            <i data-lucide="fish" class="w-5 h-5 text-pinkNeon"></i>
                            <span>Số lượng cá trong bể thực hành (Cá Rô Phi / Bảy Màu cỡ trung):</span>
                        </label>
                        <div class="inline-flex items-baseline gap-1.5 bg-pinkNeon/15 border border-pinkNeon/40 px-4 py-1.5 rounded-full">
                            <span id="fish-count-display" class="font-display text-2xl font-bold text-pinkNeon">20</span>
                            <span class="text-xs text-pinkBlush uppercase font-semibold">con cá</span>
                        </div>
                    </div>

                    <input type="range" id="fish-slider" min="5" max="60" value="20" step="1" class="w-full">
                    
                    <div class="flex justify-between text-[11px] text-white/45 mt-2 font-medium">
                        <span>5 con (Bể để bàn 20L)</span>
                        <span>30 con (Bể lớp học 120L)</span>
                        <span>60 con (Hệ thống vườn trường 250L)</span>
                    </div>
                </div>

                <!-- 4 Chỉ số đầu ra thời gian thực -->
                <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-5 mb-8">
                    <!-- Chỉ số 1: Amoniac -->
                    <div class="bg-obsidian border border-white/10 rounded-2xl p-5">
                        <p class="text-xs text-white/55 uppercase tracking-wider mb-1">Amoniac thải ra / ngày</p>
                        <div class="flex items-baseline gap-1.5">
                            <span id="sim-ammonia" class="font-display text-3xl font-bold text-white">1.20</span>
                            <span class="text-xs text-pinkNeon font-semibold">g NH₃/ngày</span>
                        </div>
                        <p class="text-[11px] text-white/50 mt-2">Nguồn nguyên liệu đầu vào cho vi khuẩn</p>
                    </div>

                    <!-- Chỉ số 2: Nitrat đầu ra -->
                    <div class="bg-obsidian border border-white/10 rounded-2xl p-5">
                        <p class="text-xs text-white/55 uppercase tracking-wider mb-1">Nitrat (NO₃⁻) tạo thành</p>
                        <div class="flex items-baseline gap-1.5">
                            <span id="sim-nitrate" class="font-display text-3xl font-bold text-pinkBlush">4.32</span>
                            <span class="text-xs text-pinkNeon font-semibold">g NO₃⁻/ngày</span>
                        </div>
                        <p class="text-[11px] text-white/50 mt-2">Phân đạm hữu cơ tinh khiết cho rau má</p>
                    </div>

                    <!-- Chỉ số 3: Diện tích trồng Rau má tối ưu -->
                    <div class="bg-obsidian border border-pinkNeon/40 rounded-2xl p-5">
                        <p class="text-xs text-pinkBlush uppercase tracking-wider mb-1 font-semibold">Diện tích Rau má tối ưu</p>
                        <div class="flex items-baseline gap-1.5">
                            <span id="sim-area" class="font-display text-3xl font-bold text-pinkNeon">0.40</span>
                            <span class="text-xs text-white font-semibold">m² khay trồng</span>
                        </div>
                        <p class="text-[11px] text-white/60 mt-2">Tương đương <span id="sim-pots" class="text-pinkBlush font-semibold">16</span> rọ trồng rau má</p>
                    </div>

                    <!-- Chỉ số 4: Sản lượng Rau má thu hoạch -->
                    <div class="bg-obsidian border border-white/10 rounded-2xl p-5">
                        <p class="text-xs text-white/55 uppercase tracking-wider mb-1">Năng suất Rau má / tháng</p>
                        <div class="flex items-baseline gap-1.5">
                            <span id="sim-yield" class="font-display text-3xl font-bold text-white">1.40</span>
                            <span class="text-xs text-pinkNeon font-semibold">kg rau tươi</span>
                        </div>
                        <p class="text-[11px] text-white/50 mt-2">Thu hoạch sau chu kỳ 28 ngày</p>
                    </div>
                </div>

                <!-- Nhận xét cân bằng sinh thái & Nút mở Giáo án STEM -->
                <div class="flex flex-col md:flex-row items-center justify-between gap-4 bg-obsidian/80 border border-pinkNeon/25 rounded-2xl p-5">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-full bg-pinkNeon/20 border border-pinkNeon flex items-center justify-center shrink-0">
                            <i data-lucide="check-circle-2" class="w-5 h-5 text-pinkNeon"></i>
                        </div>
                        <p id="sim-status-text" class="text-xs sm:text-sm text-white/85">
                            <strong class="text-pinkBlush">Trạng thái cân bằng tối ưu:</strong> Với 20 con cá và 0.40 m² rau má, nồng độ Nitrat được hấp thụ hết 96%, nước hoàn lưu đạt chuẩn an toàn.
                        </p>
                    </div>
                    <button onclick="openLessonModal()" class="w-full md:w-auto shrink-0 px-6 py-3 rounded-full bg-pinkNeon text-white font-semibold text-xs uppercase tracking-wider hover:bg-pinkRose transition-all shadow-lg shadow-pinkNeon/25 flex items-center justify-center gap-2">
                        <i data-lucide="file-text" class="w-4 h-4"></i>
                        <span>Xem Giáo Án STEM 45 Phút</span>
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== 7. FOOTER ĐEN - HỒNG ==================== -->
    <footer class="bg-obsidian text-white border-t border-pinkNeon/20 pt-16 pb-10">
        <div class="max-w-7xl mx-auto px-6 lg:px-10">
            <div class="grid md:grid-cols-12 gap-10 pb-12 border-b border-white/10">
                <div class="md:col-span-6">
                    <div class="flex items-center gap-3 mb-4">
                        <div class="w-10 h-10 rounded-xl border border-pinkNeon/60 flex items-center justify-center bg-charcoal">
                            <i data-lucide="flask-conical" class="w-5 h-5 text-pinkNeon"></i>
                        </div>
                        <span class="font-display text-2xl font-bold tracking-tight">Aqua<span class="text-pinkNeon">STEM</span>Lab</span>
                    </div>
                    <p class="text-white/60 text-sm leading-relaxed max-w-md">
                        Nền tảng học liệu số và mô hình thực hành giáo dục STEM liên môn về hệ sinh thái tuần hoàn khép kín giữa Cá nước ngọt và Rau má (<em>Centella asiatica</em>).
                    </p>
                </div>

                <div class="md:col-span-3">
                    <h4 class="font-display text-sm font-bold uppercase tracking-wider text-pinkNeon mb-4">Nội Dung Bài Học</h4>
                    <ul class="space-y-2.5 text-sm text-white/65">
                        <li><a href="#overview" class="hover:text-pinkBlush transition-colors">Tổng quan mô hình STEM</a></li>
                        <li><a href="#cycle" class="hover:text-pinkBlush transition-colors">Vòng tuần hoàn Cá & Rau má</a></li>
                        <li><a href="#stem-subjects" class="hover:text-pinkBlush transition-colors">Tích hợp S-T-E-M</a></li>
                        <li><a href="#simulator" class="hover:text-pinkBlush transition-colors">Phòng thí nghiệm ảo</a></li>
                    </ul>
                </div>

                <div class="md:col-span-3">
                    <h4 class="font-display text-sm font-bold uppercase tracking-wider text-pinkNeon mb-4">Tài Nguyên Giáo Viên</h4>
                    <button onclick="openLessonModal()" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-charcoal border border-pinkNeon/40 text-pinkBlush text-xs font-semibold hover:bg-pinkNeon hover:text-white transition-all">
                        <i data-lucide="copy" class="w-4 h-4"></i>
                        <span>Sao chép Giáo án mẫu</span>
                    </button>
                    <p class="text-xs text-white/45 mt-4">Phù hợp cho THCS & THPT (Môn KHTN, Sinh học, Công nghệ).</p>
                </div>
            </div>

            <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-white/45">
                <p>© 2026 AquaSTEMLab. Thiết kế phục vụ đổi mới giáo dục STEM.</p>
                <p class="text-pinkBlush/70">Black & Pink Bio-Education Edition</p>
            </div>
        </div>
    </footer>

    <!-- ==================== MODAL GIÁO ÁN THỰC HÀNH STEM 45 PHÚT ==================== -->
    <div id="lesson-modal" class="fixed inset-0 z-[100] hidden items-center justify-center bg-obsidian/85 backdrop-blur-md p-4">
        <div class="bg-charcoal text-white rounded-3xl max-w-2xl w-full max-h-[88vh] flex flex-col border border-pinkNeon/40 shadow-2xl pink-glow">
            <!-- Header Modal -->
            <div class="p-6 sm:p-7 border-b border-white/10 flex items-center justify-between">
                <div>
                    <span class="text-[11px] font-bold uppercase tracking-widest text-pinkNeon">Phiếu Hướng Dẫn Giảng Dạy</span>
                    <h3 class="font-display text-xl sm:text-2xl font-bold text-white mt-0.5">Giáo Án Thực Hành STEM (45 Phút)</h3>
                </div>
                <button onclick="closeLessonModal()" class="text-white/60 hover:text-white p-2 rounded-full hover:bg-white/10 transition-colors" aria-label="Đóng giáo án">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <!-- Nội dung Giáo án có thể cuộn -->
            <div id="lesson-plan-content" class="p-6 sm:p-7 overflow-y-auto space-y-5 text-sm text-white/80 leading-relaxed">
                <div class="bg-obsidian border border-pinkNeon/25 rounded-2xl p-4">
                    <p class="font-bold text-pinkBlush mb-1">Chủ đề: Thiết kế & Vận hành Vòng tuần hoàn Cá – Rau má (Aquaponics Mini)</p>
                    <p class="text-xs text-white/60">Đối tượng: Học sinh THCS / THPT | Thời lượng: 1 tiết (45 phút)</p>
                </div>

                <div>
                    <h4 class="font-display font-bold text-pinkNeon mb-1.5">I. Mục tiêu bài học (Chuẩn STEM)</h4>
                    <ul class="list-disc list-inside space-y-1 text-white/75 text-xs sm:text-sm">
                        <li><strong>Khoa học:</strong> Trình bày được quá trình chuyển hóa NH₃ → NO₂⁻ → NO₃⁻ nhờ vi khuẩn Nitrat hóa và cơ chế hấp thụ khoáng của rễ cây Rau má.</li>
                        <li><strong>Công nghệ & Kỹ thuật:</strong> Lắp ráp hoàn chỉnh hệ thống bơm tuần hoàn khép kín từ bể cá lên khay trồng rau má.</li>
                        <li><strong>Toán học:</strong> Tính toán được tỷ lệ số lượng cá và diện tích khay rau má dựa trên công cụ mô phỏng AquaSTEMLab.</li>
                    </ul>
                </div>

                <div>
                    <h4 class="font-display font-bold text-pinkNeon mb-1.5">II. Tiến trình tổ chức hoạt động (45 phút)</h4>
                    <div class="space-y-2.5 text-xs sm:text-sm">
                        <div class="bg-obsidian/70 p-3.5 rounded-xl border border-white/5">
                            <strong class="text-white">Hoạt động 1 (10 phút) – Đặt vấn đề:</strong> Quan sát bể cá đục nước và đặt câu hỏi: <em>“Làm thế nào để biến chất thải của cá thành nguồn dinh dưỡng nuôi rau má mà không cần thay nước?”</em>
                        </div>
                        <div class="bg-obsidian/70 p-3.5 rounded-xl border border-white/5">
                            <strong class="text-white">Hoạt động 2 (15 phút) – Nghiên cứu kiến thức nền:</strong> Thảo luận nhóm về 3 mắt xích (Cá – Vi sinh – Rau má) và thực hành tính toán thông số trên Phòng thí nghiệm ảo.
                        </div>
                        <div class="bg-obsidian/70 p-3.5 rounded-xl border border-white/5">
                            <strong class="text-white">Hoạt động 3 (15 phút) – Lắp ráp & Kiểm thử:</strong> Các nhóm lắp đặt giá thể vi sinh, đặt cây rau má con vào rọ thủy canh và vận hành dòng chảy.
                        </div>
                        <div class="bg-obsidian/70 p-3.5 rounded-xl border border-white/5">
                            <strong class="text-white">Hoạt động 4 (5 phút) – Đánh giá & Giao nhiệm vụ:</strong> Đo pH ban đầu và lập bảng theo dõi chiều cao lá rau má trong 4 tuần.
                        </div>
                    </div>
                </div>
            </div>

            <!-- Footer Modal với nút Copy sử dụng document.execCommand -->
            <div class="p-5 sm:p-6 border-t border-white/10 flex flex-col sm:flex-row items-center justify-between gap-3 bg-obsidian/60 rounded-b-3xl">
                <span id="copy-feedback" class="text-xs text-pinkBlush font-medium hidden">✓ Đã sao chép toàn bộ nội dung giáo án vào bộ nhớ tạm!</span>
                <div class="flex items-center gap-3 w-full sm:w-auto justify-end ml-auto">
                    <button onclick="copyLessonPlan()" class="px-5 py-2.5 rounded-full bg-pinkNeon text-white font-semibold text-xs uppercase tracking-wider hover:bg-pinkRose transition-all flex items-center gap-2">
                        <i data-lucide="copy" class="w-4 h-4"></i>
                        <span>Sao Chép Giáo Án</span>
                    </button>
                    <button onclick="closeLessonModal()" class="px-5 py-2.5 rounded-full border border-white/20 text-white/80 hover:text-white text-xs font-semibold uppercase tracking-wider">
                        Đóng
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== JAVASCRIPT TƯƠNG TÁC ==================== -->
    <script>
        // Khởi tạo biểu tượng Lucide
        lucide.createIcons();

        // 1. Mobile Menu Toggle
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        const mobileLinks = document.querySelectorAll('.mobile-link');

        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        mobileLinks.forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
            });
        });

        // 2. Scroll Reveal Animation
        const revealElements = document.querySelectorAll('.reveal');
        const revealObserver = new IntersectionObserver((entries, observer) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                    observer.unobserve(entry.target);
                }
            });
        }, {
            threshold: 0.12,
            rootMargin: '0px 0px -30px 0px'
        });

        revealElements.forEach(el => revealObserver.observe(el));

        // 3. Dữ liệu tương tác Vòng tuần hoàn Cá & Rau má (3 Giai đoạn)
        const cycleData = {
            1: {
                badge: 'Giai đoạn 01 / 03 — Khởi nguồn dinh dưỡng',
                title: 'Bể Nuôi Cá (Cá Rô Phi / Cá Trê / Cá Bảy Màu)',
                equation: 'Protein (Thức ăn) → NH₃ + NH₄⁺ + CO₂',
                equationNote: 'Khoảng 70–80% Nitơ trong thức ăn được cá bài tiết qua mang và chất thải dưới dạng Amoniac tự do (NH₃) và ion Amoni (NH₄⁺).',
                biology: 'Học sinh quan sát tập tính hô hấp, tiêu hóa của cá nước ngọt (như cá Bảy màu cho bể mini hoặc cá Rô phi cho bể lớn) và hiểu được vì sao nồng độ NH₃ cao lại gây độc cho mang cá nếu không có hệ lọc sinh học.',
                ph: '6.8 – 7.2',
                do: '> 5.0 mg/L',
                temp: '25°C – 28°C'
            },
            2: {
                badge: 'Giai đoạn 02 / 03 — Chuyển hóa sinh hóa học',
                title: 'Hệ Vi Sinh Nitrat Hóa (Nitrosomonas & Nitrobacter)',
                equation: '2NH₄⁺ + 3O₂ → 2NO₂⁻  |  2NO₂⁻ + O₂ → 2NO₃⁻',
                equationNote: 'Quá trình oxy hóa hiếu khí diễn ra qua 2 nấc liên tiếp trên bề mặt giá thể lọc sinh học (hạt Kaldnes / sỏi nhẹ).',
                biology: 'Vi khuẩn Nitrosomonas chuyển hóa Amoniac (độc) thành Nitrit (NO₂⁻), sau đó vi khuẩn Nitrobacter tiếp tục oxy hóa Nitrit thành Nitrat (NO₃⁻) — dạng phân đạm vô cơ an toàn và dễ hấp thụ nhất đối với thực vật.',
                ph: '7.0 – 7.5',
                do: '> 6.0 mg/L',
                temp: '24°C – 30°C'
            },
            3: {
                badge: 'Giai đoạn 03 / 03 — Hấp thụ & Thanh lọc nước',
                title: 'Khay Trồng Rau Má (Centella asiatica)',
                equation: 'NO₃⁻ + CO₂ + H₂O (Ánh sáng) → Sinh khối Rau má + O₂',
                equationNote: 'Bộ rễ chùm của rau má hấp thụ trực tiếp ion NO₃⁻ hòa tan trong nước để tổng hợp axit amin và diệp lục.',
                biology: 'Rau má (Centella asiatica) phát triển mạnh trong môi trường bán thủy canh, hấp thụ đến 95% lượng Nitrat dư thừa, giúp dòng nước hồi lưu về bể cá luôn trong sạch và ổn định độ pH tự nhiên.',
                ph: '6.2 – 6.8',
                do: '> 5.5 mg/L',
                temp: '22°C – 28°C'
            }
        };

        function selectCycleStage(stage) {
            for (let i = 1; i <= 3; i++) {
                const card = document.getElementById(`stage-card-${i}`);
                if (i === stage) {
                    card.classList.add('border-pinkNeon', 'pink-glow');
                    card.classList.remove('border-white/10');
                } else {
                    card.classList.remove('border-pinkNeon', 'pink-glow');
                    card.classList.add('border-white/10');
                }
            }

            const data = cycleData[stage];
            document.getElementById('panel-badge').textContent = data.badge;
            document.getElementById('panel-title').textContent = data.title;
            document.getElementById('panel-equation').textContent = data.equation;
            document.getElementById('panel-equation-note').textContent = data.equationNote;
            document.getElementById('panel-biology').textContent = data.biology;
            document.getElementById('panel-ph').textContent = data.ph;
            document.getElementById('panel-do').textContent = data.do;
            document.getElementById('panel-temp').textContent = data.temp;
        }

        // 4. Phòng thí nghiệm ảo: Tính toán thời gian thực theo Số lượng cá
        const fishSlider = document.getElementById('fish-slider');
        const fishCountDisplay = document.getElementById('fish-count-display');
        const simAmmonia = document.getElementById('sim-ammonia');
        const simNitrate = document.getElementById('sim-nitrate');
        const simArea = document.getElementById('sim-area');
        const simPots = document.getElementById('sim-pots');
        const simYield = document.getElementById('sim-yield');
        const simStatusText = document.getElementById('sim-status-text');

        function updateSimulation() {
            const fishCount = parseInt(fishSlider.value, 10);
            fishCountDisplay.textContent = fishCount;

            // Công thức mô phỏng giáo dục STEM:
            // - Mỗi cá cỡ trung thải ~0.06g NH3/ngày
            // - Tỷ lệ chuyển hóa khối lượng NH3 -> NO3- xấp xỉ 3.6 lần
            // - Mỗi 10 con cá cần ~0.20 m² khay rau má (tương đương 8 rọ trồng)
            // - Mỗi 0.20 m² rau má cho thu hoạch ~0.70 kg/tháng
            const ammonia = (fishCount * 0.06).toFixed(2);
            const nitrate = (ammonia * 3.6).toFixed(2);
            const area = (fishCount * 0.02).toFixed(2);
            const pots = Math.round(area * 40);
            const monthlyYield = (area * 3.5).toFixed(2);

            simAmmonia.textContent = ammonia;
            simNitrate.textContent = nitrate;
            simArea.textContent = area;
            simPots.textContent = pots;
            simYield.textContent = monthlyYield;

            simStatusText.innerHTML = `<strong class="text-pinkBlush">Trạng thái cân bằng tối ưu:</strong> Với ${fishCount} con cá và ${area} m² rau má (${pots} rọ), nồng độ Nitrat được hấp thụ hết 96%, nước hoàn lưu đạt chuẩn an toàn.`;
        }

        fishSlider.addEventListener('input', updateSimulation);

        // 5. Quản lý Modal Giáo án STEM & Sao chép văn bản an toàn
        const lessonModal = document.getElementById('lesson-modal');
        const copyFeedback = document.getElementById('copy-feedback');

        function openLessonModal() {
            copyFeedback.classList.add('hidden');
            lessonModal.classList.remove('hidden');
            lessonModal.classList.add('flex');
        }

        function closeLessonModal() {
            lessonModal.classList.add('hidden');
            lessonModal.classList.remove('flex');
        }

        lessonModal.addEventListener('click', (e) => {
            if (e.target === lessonModal) closeLessonModal();
        });

        function copyLessonPlan() {
            const contentText = document.getElementById('lesson-plan-content').innerText;
            const tempTextArea = document.createElement('textarea');
            tempTextArea.value = contentText;
            document.body.appendChild(tempTextArea);
            tempTextArea.select();
            try {
                document.execCommand('copy');
                copyFeedback.classList.remove('hidden');
            } catch (err) {
                console.error('Không thể sao chép:', err);
            }
            document.body.removeChild(tempTextArea);
        }
    </script>
</body>
</html>
