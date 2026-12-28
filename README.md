<!DOCTYPE html>
<html lang="vi" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Trường THPT Lê Duẩn – Nơi Gửi Gắm 3 Năm Thanh Xuân</title>
    <!-- Favicon Logo Trường THPT Lê Duẩn -->
    <link rel="icon" type="image/jpeg" href="GEM_PHOTO_81B78B6B-FA87-4034-BDCD-7A6EC8D5F08B_L0_001_recent_photo_5C9F3BD4-506F-47CC-AA3A-DC929FE6D7A8.jpg">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        school: {
                            50: '#eff6ff',
                            100: '#dbeafe',
                            200: '#bfdbfe',
                            500: '#2563eb',
                            600: '#1d4ed8',
                            700: '#1e40af',
                            800: '#1e3a8a',
                            900: '#172554',
                        },
                        youth: {
                            green: '#10b981',
                            gold: '#f59e0b',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Tùy chỉnh thanh cuộn */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #93c5fd;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #3b82f6;
        }
        .glass-nav {
            background: rgba(255, 255, 255, 0.92);
            backdrop-filter: blur(10px);
        }
        .hero-overlay {
            background: linear-gradient(to bottom, rgba(23, 37, 84, 0.65), rgba(30, 64, 175, 0.75));
        }
        .card-hover {
            transition: transform 0.25s ease, box-shadow 0.25s ease;
        }
        .card-hover:hover {
            transform: translateY(-4px);
            box-shadow: 0 12px 24px -8px rgba(30, 64, 175, 0.18);
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased">

    <!-- Thanh thông báo Toast (thay thế alert) -->
    <div id="toast-container" class="fixed top-20 right-4 z-[100] flex flex-col gap-2 max-w-sm w-full pointer-events-none"></div>

    <!-- Thanh điều hướng (Navbar) -->
    <header class="fixed top-0 left-0 right-0 z-50 glass-nav border-b border-blue-100 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <!-- Logo & Tên trường -->
                <a href="#home" onclick="switchView('index')" class="flex items-center gap-3 group">
                    <div class="w-11 h-11 rounded-full bg-white p-0.5 shadow-md ring-2 ring-school-100 group-hover:scale-105 transition overflow-hidden shrink-0">
                        <img src="GEM_PHOTO_81B78B6B-FA87-4034-BDCD-7A6EC8D5F08B_L0_001_recent_photo_5C9F3BD4-506F-47CC-AA3A-DC929FE6D7A8.jpg"
                             onerror="this.src='https://placehold.co/100x100/1e40af/ffffff?text=LD'"
                             alt="Logo Trường THPT Lê Duẩn Tây Ninh"
                             class="w-full h-full object-contain rounded-full">
                    </div>
                    <div>
                        <div class="font-bold text-school-800 text-sm sm:text-base leading-tight">THPT LÊ DUẨN</div>
                        <div class="text-[11px] text-slate-500 font-medium">Tây Ninh • Ký ức Thanh xuân</div>
                    </div>
                </a>

                <!-- Menu Desktop -->
                <nav class="hidden md:flex items-center gap-1 lg:gap-2">
                    <a href="#home" onclick="switchView('index')" class="nav-link px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-school-700 hover:bg-school-50 transition">Trang chủ</a>
                    <a href="#about" onclick="switchView('index')" class="nav-link px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-school-700 hover:bg-school-50 transition">Giới thiệu</a>
                    <a href="#activities" onclick="switchView('index')" class="nav-link px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-school-700 hover:bg-school-50 transition">Học tập & Ngoại khóa</a>
                    <a href="#forum" onclick="switchView('index')" class="nav-link px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-school-700 hover:bg-school-50 transition">Diễn đàn chia sẻ</a>
                </nav>

                <!-- Nút Admin & Mobile menu button -->
                <div class="flex items-center gap-2">
                    <button id="btn-switch-admin" onclick="openAdminGate()" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-school-700 text-white hover:bg-school-800 shadow-sm transition cursor-pointer">
                        <i class="fa-solid fa-shield-halved"></i>
                        <span id="admin-btn-text">Trang Admin</span>
                    </button>
                    <button id="mobile-menu-btn" onclick="toggleMobileMenu()" class="md:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-100">
                        <i class="fa-solid fa-bars text-xl"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-slate-100 px-4 pt-2 pb-4 space-y-1 shadow-lg">
            <a href="#home" onclick="switchView('index'); toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-sm font-medium text-slate-700 hover:bg-school-50 hover:text-school-700">Trang chủ</a>
            <a href="#about" onclick="switchView('index'); toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-sm font-medium text-slate-700 hover:bg-school-50 hover:text-school-700">Giới thiệu</a>
            <a href="#activities" onclick="switchView('index'); toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-sm font-medium text-slate-700 hover:bg-school-50 hover:text-school-700">Học tập & Ngoại khóa</a>
            <a href="#forum" onclick="switchView('index'); toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg text-sm font-medium text-slate-700 hover:bg-school-50 hover:text-school-700">Diễn đàn chia sẻ (Index)</a>
        </div>
    </header>

    <!-- ========================================================= -->
    <!-- CHẾ ĐỘ 1: TRANG INDEX CÔNG KHAI                           -->
    <!-- ========================================================= -->
    <main id="index-view" class="pt-16">

        <!-- 1. HERO BANNER (Ảnh toàn cảnh sân trường) -->
        <section id="home" class="relative min-h-[78vh] flex items-center justify-center overflow-hidden">
            <img src="GEM_PHOTO_5B9CDFF6-656D-4872-9C6E-297CC63F9E01_L0_001_AFE5DFFA-42FB-4E30-BF70-45E61670F1B3_IMG_8539.jpeg"
                 onerror="this.src='https://placehold.co/1600x900/1e40af/ffffff?text=Toan+canh+san+truong+THPT+Le+Duan'"
                 alt="Toàn cảnh sân trường THPT Lê Duẩn Tây Ninh"
                 class="absolute inset-0 w-full h-full object-cover object-center scale-105">
            <div class="hero-overlay absolute inset-0"></div>

            <div class="relative z-10 max-w-4xl mx-auto px-4 sm:px-6 text-center text-white py-16">
                <!-- Logo Trường nổi bật ở Hero Banner -->
                <div class="mx-auto mb-5 w-24 h-24 sm:w-28 sm:h-28 rounded-full bg-white p-1.5 shadow-2xl ring-4 ring-white/40 hover:scale-105 transition duration-300 cursor-pointer"
                     onclick="openLightbox('GEM_PHOTO_81B78B6B-FA87-4034-BDCD-7A6EC8D5F08B_L0_001_recent_photo_5C9F3BD4-506F-47CC-AA3A-DC929FE6D7A8.jpg', 'Logo chính thức của Trường THPT Lê Duẩn – Tây Ninh.')">
                    <img src="GEM_PHOTO_81B78B6B-FA87-4034-BDCD-7A6EC8D5F08B_L0_001_recent_photo_5C9F3BD4-506F-47CC-AA3A-DC929FE6D7A8.jpg"
                         onerror="this.src='https://placehold.co/200x200/1e40af/ffffff?text=THPT+Le+Duan'"
                         alt="Logo chính thức Trường THPT Lê Duẩn Tây Ninh"
                         class="w-full h-full object-contain rounded-full">
                </div>

                <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/15 backdrop-blur-md border border-white/25 text-xs sm:text-sm font-medium mb-6 text-amber-200">
                    <i class="fa-solid fa-sparkles"></i>
                    <span>Chào mừng đến với ngôi nhà chung Tây Ninh</span>
                </div>
                <h1 class="text-3xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight leading-tight mb-5 drop-shadow">
                    Trường THPT Lê Duẩn<br>
                    <span class="text-amber-300">Nơi Gửi Gắm 3 Năm Thanh Xuân</span>
                </h1>
                <p class="text-base sm:text-lg text-blue-100 max-w-2xl mx-auto mb-8 leading-relaxed">
                    Lưu giữ trọn vẹn từng buổi chào cờ đầu tuần, những tiết học miệt mài, tiếng cười rộn rã của bạn bè và nhiệt huyết tuổi trẻ dưới mái trường thân yêu.
                </p>
                <div class="flex flex-col sm:flex-row items-center justify-center gap-3 sm:gap-4">
                    <a href="#about" class="w-full sm:w-auto px-7 py-3.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-school-900 font-bold shadow-lg transition flex items-center justify-center gap-2">
                        <i class="fa-solid fa-school"></i>
                        <span>Khám phá ngôi trường</span>
                    </a>
                    <a href="#forum" class="w-full sm:w-auto px-7 py-3.5 rounded-xl bg-white/15 hover:bg-white/25 backdrop-blur-md border border-white/40 text-white font-semibold transition flex items-center justify-center gap-2">
                        <i class="fa-solid fa-pen-to-square"></i>
                        <span>Đăng bài chia sẻ kỷ niệm</span>
                    </a>
                </div>
            </div>

            <!-- Nút phóng to ảnh nền -->
            <button onclick="openLightbox('GEM_PHOTO_5B9CDFF6-656D-4872-9C6E-297CC63F9E01_L0_001_AFE5DFFA-42FB-4E30-BF70-45E61670F1B3_IMG_8539.jpeg', 'Toàn cảnh sân trường THPT Lê Duẩn trong buổi sinh hoạt dưới cờ đầu tuần đầy trang nghiêm.')"
                    class="absolute bottom-5 right-5 z-10 px-3.5 py-2 rounded-lg bg-black/40 hover:bg-black/60 backdrop-blur text-white text-xs font-medium flex items-center gap-2 transition">
                <i class="fa-solid fa-expand"></i>
                <span class="hidden sm:inline">Xem ảnh gốc</span>
            </button>
        </section>

        <!-- Thanh số liệu nổi bật -->
        <section class="max-w-6xl mx-auto px-4 sm:px-6 -mt-10 relative z-20">
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5 bg-white rounded-2xl shadow-xl border border-blue-50 p-5 sm:p-6">
                <div class="text-center p-2">
                    <div class="text-2xl sm:text-3xl font-extrabold text-school-700">3 Năm</div>
                    <div class="text-xs sm:text-sm text-slate-500 mt-1">Thanh xuân gắn bó</div>
                </div>
                <div class="text-center p-2 border-l border-slate-100">
                    <div class="text-2xl sm:text-3xl font-extrabold text-youth-green">1000+</div>
                    <div class="text-xs sm:text-sm text-slate-500 mt-1">Học sinh năng động</div>
                </div>
                <div class="text-center p-2 lg:border-l border-slate-100">
                    <div class="text-2xl sm:text-3xl font-extrabold text-youth-gold">44 Năm</div>
                    <div class="text-xs sm:text-sm text-slate-500 mt-1">Truyền thống 20/11</div>
                </div>
                <div class="text-center p-2 border-l border-slate-100">
                    <div class="text-2xl sm:text-3xl font-extrabold text-school-600" id="hero-post-count">0</div>
                    <div class="text-xs sm:text-sm text-slate-500 mt-1">Bài chia sẻ kỷ niệm</div>
                </div>
            </div>
        </section>

        <!-- 2. PHẦN GIỚI THIỆU CHI TIẾT VỀ NGÔI TRƯỜNG -->
        <section id="about" class="py-16 sm:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid lg:grid-cols-2 gap-10 lg:gap-14 items-center">
                <!-- Cột hình ảnh -->
                <div class="relative group cursor-pointer"
                     onclick="openLightbox('GEM_PHOTO_9314363B-411A-44BE-89A5-E87FCC16F6C1_L0_001_9875E536-F295-4B0C-BC7B-D4801C324C68_IMG_8540.jpeg', 'Dãy phòng học 3 tầng khang trang với khẩu hiệu: Vì lợi ích mười năm thì phải trồng cây, vì lợi ích trăm năm thì phải trồng người.')">
                    <div class="absolute -inset-2 bg-gradient-to-tr from-school-200 to-blue-50 rounded-3xl -rotate-1 group-hover:rotate-0 transition"></div>
                    <div class="relative rounded-2xl overflow-hidden shadow-lg border border-white">
                        <img src="GEM_PHOTO_9314363B-411A-44BE-89A5-E87FCC16F6C1_L0_001_9875E536-F295-4B0C-BC7B-D4801C324C68_IMG_8540.jpeg"
                             onerror="this.src='https://placehold.co/800x600/1d4ed8/ffffff?text=Day+phong+hoc+THPT+Le+Duan'"
                             alt="Dãy phòng học 3 tầng Trường THPT Lê Duẩn"
                             class="w-full h-auto object-cover group-hover:scale-105 transition duration-500">
                        <div class="absolute bottom-0 inset-x-0 bg-gradient-to-t from-school-900/90 to-transparent p-4 text-white">
                            <p class="text-xs sm:text-sm font-medium italic">
                                <i class="fa-solid fa-quote-left text-amber-300 mr-1.5"></i>
                                Vì lợi ích mười năm thì phải trồng cây, vì lợi ích trăm năm thì phải trồng người.
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Cột nội dung -->
                <div>
                    <span class="inline-block px-3 py-1 rounded-full bg-school-100 text-school-700 text-xs font-bold uppercase tracking-wider mb-3">Về mái trường của chúng em</span>
                    <h2 class="text-2xl sm:text-4xl font-extrabold text-school-900 mb-5 leading-snug">
                        3 Năm Thanh Xuân Dưới Mái Trường THPT Lê Duẩn
                    </h2>
                    <div class="space-y-4 text-slate-600 leading-relaxed text-sm sm:text-base">
                        <p>
                            Nằm trên mảnh đất Tây Ninh đầy nắng và gió, <strong>Trường THPT Lê Duẩn</strong> hiện lên với dãy phòng học 3 tầng khang trang màu trắng tinh khôi, sân trường lát gạch rợp bóng cây xanh mát và bầu không khí thân thương, gần gũi.
                        </p>
                        <p>
                            Suốt 3 năm học gắn bó, nơi đây không chỉ là nơi truyền đạt tri thức mà còn là ngôi nhà thứ hai chứng kiến biết bao kỷ niệm đẹp đẽ nhất của tuổi học trò. Từ những buổi chào cờ đầu tuần nghiêm trang dưới lá cờ Tổ quốc, những giờ học miệt mài trước kỳ thi, đến những tràng pháo tay cổ vũ hết mình trong các hội thao.
                        </p>
                        <p>
                            Dưới sự dìu dắt tận tâm của thầy cô giáo và tình bạn trong sáng giữa các thành viên, mỗi ngày đến trường tại THPT Lê Duẩn đều là một ngày vui và đáng nhớ.
                        </p>
                    </div>

                    <div class="grid sm:grid-cols-2 gap-4 mt-7">
                        <div class="flex items-start gap-3 p-4 rounded-xl bg-blue-50/70 border border-blue-100">
                            <div class="w-9 h-9 rounded-lg bg-school-600 text-white flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-chalkboard-user"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-school-900 text-sm">Tình Thầy Trò Ấm Áp</h4>
                                <p class="text-xs text-slate-600 mt-1">Thầy cô luôn tận tình dìu dắt, truyền cảm hứng học tập mỗi ngày.</p>
                            </div>
                        </div>
                        <div class="flex items-start gap-3 p-4 rounded-xl bg-emerald-50/70 border border-emerald-100">
                            <div class="w-9 h-9 rounded-lg bg-youth-green text-white flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-people-group"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-emerald-900 text-sm">Tập Thể Đoàn Kết</h4>
                                <p class="text-xs text-slate-600 mt-1">Sẻ chia, gắn bó trong học tập lẫn các hoạt động phong trào.</p>
                            </div>
                        </div>
                    </div>
                </div>
            <div class="grid md:grid-cols-2 gap-6 lg:gap-8">
                <!-- Thẻ 1: Văn nghệ - Giai Điệu Tuổi Hồng (gồm 2 ảnh: Trao giải & Biểu diễn buổi tối) -->
                <article class="bg-white rounded-2xl overflow-hidden shadow-md border border-slate-100 card-hover flex flex-col">
                    <div class="grid grid-cols-2 gap-1 bg-slate-100">
                        <div class="relative aspect-[4/3] overflow-hidden cursor-pointer group"
                             onclick="openLightbox('GEM_PHOTO_BA27B9A7-B293-47BB-8CA0-7B61F60EC050_L0_001_3B3DCF56-30B6-448E-B733-65D478983590_IMG_8538.jpeg', 'Lễ trao giải Hội thi Giai Điệu Tuổi Hồng chào mừng kỷ niệm 44 năm Ngày Nhà giáo Việt Nam (20/11/1982 – 20/11/2026).')">
                            <img src="GEM_PHOTO_BA27B9A7-B293-47BB-8CA0-7B61F60EC050_L0_001_3B3DCF56-30B6-448E-B733-65D478983590_IMG_8538.jpeg"
                                 onerror="this.src='https://placehold.co/600x450/2563eb/ffffff?text=Trao+giai+20-11'"
                                 alt="Lễ trao giải Hội thi Giai Điệu Tuổi Hồng 20/11"
                                 class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                            <span class="absolute top-2.5 left-2.5 px-2 py-0.5 rounded-md bg-school-700/90 text-white text-[11px] font-semibold">Trao giải 20/11</span>
                        </div>
                        <div class="relative aspect-[4/3] overflow-hidden cursor-pointer group"
                             onclick="openLightbox('GEM_PHOTO_A82BFBB1-5CDA-4B90-9B4F-25104E33C57A_L0_001_recent_photo_59CE7E59-BA78-4690-AC61-C3BEB86BB5E2.jpg', 'Bộ ảnh ghép 3 tiết mục biểu diễn văn nghệ rực rỡ trên sân khấu Hội thi Giai Điệu Tuổi Hồng buổi tối.')">
                            <img src="GEM_PHOTO_A82BFBB1-5CDA-4B90-9B4F-25104E33C57A_L0_001_recent_photo_59CE7E59-BA78-4690-AC61-C3BEB86BB5E2.jpg"
                                 onerror="this.src='https://placehold.co/600x450/db2777/ffffff?text=Bieu+dien+van+nghe'"
                                 alt="3 tiết mục biểu diễn văn nghệ Hội thi Giai Điệu Tuổi Hồng"
                                 class="w-full h-full object-cover object-top group-hover:scale-105 transition duration-500">
                            <span class="absolute top-2.5 right-2.5 px-2 py-0.5 rounded-md bg-rose-600/90 text-white text-[11px] font-semibold">Đêm diễn</span>
                        </div>
                    </div>
                    <div class="p-5 flex-1 flex flex-col">
                        <h3 class="font-bold text-lg text-school-900 mb-2">Văn Nghệ: Hội Thi "Giai Điệu Tuổi Hồng"</h3>
                        <p class="text-sm text-slate-600 leading-relaxed flex-1">
                            Sân khấu rực rỡ sắc xanh chào mừng kỷ niệm 44 năm Ngày Nhà giáo Việt Nam (20/11/1982 – 20/11/2026). Từ khoảnh khắc trao giải đầy tự hào đến 3 tiết mục múa hát buổi tối lộng lẫy ánh đèn, tất cả đều là lời tri ân sâu sắc gửi đến thầy cô.
                        </p>
                    </div>
                </article>

                <!-- Thẻ 2: Thể dục thể thao & Hội khỏe (gồm 2 ảnh: Nhà thi đấu & Kéo co) -->
                <article class="bg-white rounded-2xl overflow-hidden shadow-md border border-slate-100 card-hover flex flex-col">
                    <div class="grid grid-cols-2 gap-1 bg-slate-100">
                        <div class="relative aspect-[4/3] overflow-hidden cursor-pointer group"
                             onclick="openLightbox('GEM_PHOTO_82CBE9E8-C0B8-4A1C-8F06-24A990EAED65_L0_001_B6BA5804-4C87-420F-A066-026ECE9094AD_IMG_8541.jpeg', 'Đội hình thi đấu thể thao năng động của Trường THPT Lê Duẩn tại nhà thi đấu đa năng.')">
                            <img src="GEM_PHOTO_82CBE9E8-C0B8-4A1C-8F06-24A990EAED65_L0_001_B6BA5804-4C87-420F-A066-026ECE9094AD_IMG_8541.jpeg"
                                 onerror="this.src='https://placehold.co/600x450/0284c7/ffffff?text=Doi+tuyen+the+thao'"
                                 alt="Đội tuyển thể thao học đường tại nhà thi đấu đa năng"
                                 class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                            <span class="absolute top-2.5 left-2.5 px-2 py-0.5 rounded-md bg-youth-green/90 text-white text-[11px] font-semibold">Nhà thi đấu</span>
                        </div>
                        <div class="relative aspect-[4/3] overflow-hidden cursor-pointer group"
                             onclick="openLightbox('GEM_PHOTO_1C1EF7E9-438A-4645-9D98-D7918139E6FA_L0_001_6B0936CA-3E05-4210-8287-A9DD0FEA15C6_IMG_8542.jpeg', 'Học sinh hào hứng thi đấu kéo co ngoài sân trường dưới sự cổ vũ nhiệt tình của bạn bè.')">
                            <img src="GEM_PHOTO_1C1EF7E9-438A-4645-9D98-D7918139E6FA_L0_001_6B0936CA-3E05-4210-8287-A9DD0FEA15C6_IMG_8542.jpeg"
                                 onerror="this.src='https://placehold.co/600x450/f59e0b/ffffff?text=Hoi+thao+keo+co'"
                                 alt="Hội thao kéo co sôi nổi"
                                 class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                            <span class="absolute top-2.5 right-2.5 px-2 py-0.5 rounded-md bg-amber-500/95 text-white text-[11px] font-semibold">Kéo co</span>
                        </div>
                    </div>
                    <div class="p-5 flex-1 flex flex-col">
                        <h3 class="font-bold text-lg text-school-900 mb-2">Thể Dục Thể Thao & Hội Khỏe</h3>
                        <p class="text-sm text-slate-600 leading-relaxed flex-1">
                            Đội hình thi đấu năng động trong nhà thi đấu đa năng cùng những trận kéo co bùng nổ ngoài sân trường dưới sự cổ vũ nhiệt tình – minh chứng rõ nét cho tinh thần thể thao cao thượng và sức mạnh đoàn kết của tập thể lớp.
                        </p>
                    </div>
                </article>
            </div>
        </section>

        <!-- 4.5. BỘ SƯU TẬP 7 KHOẢNH KHẮC (GALLERY TỔNG HỢP) -->
        <section id="gallery" class="py-14 bg-white border-t border-slate-100">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col sm:flex-row sm:items-end justify-between mb-8 gap-3">
                    <div>
                        <span class="inline-block px-3 py-1 rounded-full bg-school-100 text-school-700 text-xs font-bold uppercase tracking-wider mb-2">Bộ sưu tập ảnh thật</span>
                        <h2 class="text-2xl sm:text-3xl font-extrabold text-school-900">7 Khoảnh Khắc Đáng Nhớ</h2>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-500"><i class="fa-solid fa-magnifying-glass-plus mr-1 text-school-600"></i>Bấm vào bất kỳ ảnh nào để phóng to xem chi tiết</p>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4">
                    <div onclick="openLightbox('GEM_PHOTO_5B9CDFF6-656D-4872-9C6E-297CC63F9E01_L0_001_AFE5DFFA-42FB-4E30-BF70-45E61670F1B3_IMG_8539.jpeg', 'Toàn cảnh sân trường nhìn từ sân khấu với hàng trăm học sinh áo trắng, rợp bóng cây xanh.')"
                         class="relative aspect-[4/3] rounded-xl overflow-hidden cursor-pointer group shadow-sm border border-slate-100">
                        <img src="GEM_PHOTO_5B9CDFF6-656D-4872-9C6E-297CC63F9E01_L0_001_AFE5DFFA-42FB-4E30-BF70-45E61670F1B3_IMG_8539.jpeg" alt="Toàn cảnh sân trường" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                        <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/75 to-transparent p-2.5 text-white text-[11px] font-medium">Toàn cảnh sân trường</div>
                    </div>

                    <div onclick="openLightbox('GEM_PHOTO_9314363B-411A-44BE-89A5-E87FCC16F6C1_L0_001_9875E536-F295-4B0C-BC7B-D4801C324C68_IMG_8540.jpeg', 'Buổi sinh hoạt dưới cờ trước dãy phòng học và khẩu hiệu Vì lợi ích mười năm thì phải trồng cây, vì lợi ích trăm năm thì phải trồng người.')"
                         class="relative aspect-[4/3] rounded-xl overflow-hidden cursor-pointer group shadow-sm border border-slate-100">
                        <img src="GEM_PHOTO_9314363B-411A-44BE-89A5-E87FCC16F6C1_L0_001_9875E536-F295-4B0C-BC7B-D4801C324C68_IMG_8540.jpeg" alt="Sinh hoạt dưới cờ" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                        <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/75 to-transparent p-2.5 text-white text-[11px] font-medium">Sinh hoạt dưới cờ</div>
                    </div>

                    <div onclick="openLightbox('GEM_PHOTO_A5A3FB94-7676-473B-8BED-9DBE58D186D9_L0_001_733FDCCA-9EEC-46DC-B1BA-D60E7AF34070_IMG_8537.jpeg', 'Chương trình hướng nghiệp Cùng bạn chọn ngành nghề trong kỷ nguyên số - Năm học 2026-2027.')"
                         class="relative aspect-[4/3] rounded-xl overflow-hidden cursor-pointer group shadow-sm border border-slate-100">
                        <img src="GEM_PHOTO_A5A3FB94-7676-473B-8BED-9DBE58D186D9_L0_001_733FDCCA-9EEC-46DC-B1BA-D60E7AF34070_IMG_8537.jpeg" alt="Hướng nghiệp khối 12" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                        <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/75 to-transparent p-2.5 text-white text-[11px] font-medium">Hướng nghiệp 2026–2027</div>
                    </div>

                    <div onclick="openLightbox('GEM_PHOTO_BA27B9A7-B293-47BB-8CA0-7B61F60EC050_L0_001_3B3DCF56-30B6-448E-B733-65D478983590_IMG_8538.jpeg', 'Lễ trao giải Hội thi Giai Điệu Tuổi Hồng chào mừng ngày Nhà giáo Việt Nam 20/11.')"
                         class="relative aspect-[4/3] rounded-xl overflow-hidden cursor-pointer group shadow-sm border border-slate-100">
                        <img src="GEM_PHOTO_BA27B9A7-B293-47BB-8CA0-7B61F60EC050_L0_001_3B3DCF56-30B6-448E-B733-65D478983590_IMG_8538.jpeg" alt="Trao giải Giai Điệu Tuổi Hồng" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                        <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/75 to-transparent p-2.5 text-white text-[11px] font-medium">Trao giải 20/11</div>
                    </div>

                    <div onclick="openLightbox('GEM_PHOTO_A82BFBB1-5CDA-4B90-9B4F-25104E33C57A_L0_001_recent_photo_59CE7E59-BA78-4690-AC61-C3BEB86BB5E2.jpg', 'Bộ ảnh ghép 3 tiết mục biểu diễn văn nghệ rực rỡ trên sân khấu Hội thi Giai Điệu Tuổi Hồng buổi tối.')"
                         class="relative aspect-[4/3] rounded-xl overflow-hidden cursor-pointer group shadow-sm border border-slate-100">
                        <img src="GEM_PHOTO_A82BFBB1-5CDA-4B90-9B4F-25104E33C57A_L0_001_recent_photo_59CE7E59-BA78-4690-AC61-C3BEB86BB5E2.jpg" alt="Biểu diễn văn nghệ buổi tối" class="w-full h-full object-cover object-top group-hover:scale-110 transition duration-500">
                        <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/75 to-transparent p-2.5 text-white text-[11px] font-medium">Biểu diễn văn nghệ tối</div>
                    </div>

                    <div onclick="openLightbox('GEM_PHOTO_82CBE9E8-C0B8-4A1C-8F06-24A990EAED65_L0_001_B6BA5804-4C87-420F-A066-026ECE9094AD_IMG_8541.jpeg', 'Đội hình thi đấu thể thao năng động trong nhà thi đấu đa năng.')"
                         class="relative aspect-[4/3] rounded-xl overflow-hidden cursor-pointer group shadow-sm border border-slate-100">
                        <img src="GEM_PHOTO_82CBE9E8-C0B8-4A1C-8F06-24A990EAED65_L0_001_B6BA5804-4C87-420F-A066-026ECE9094AD_IMG_8541.jpeg" alt="Đội hình nhà thi đấu" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                        <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/75 to-transparent p-2.5 text-white text-[11px] font-medium">Đội tuyển nhà thi đấu</div>
                    </div>

                    <div onclick="openLightbox('GEM_PHOTO_1C1EF7E9-438A-4645-9D98-D7918139E6FA_L0_001_6B0936CA-3E05-4210-8287-A9DD0FEA15C6_IMG_8542.jpeg', 'Học sinh hào hứng thi đấu kéo co ngoài sân trường dưới sự cổ vũ nhiệt tình.')"
                         class="relative aspect-[4/3] rounded-xl overflow-hidden cursor-pointer group shadow-sm border border-slate-100 sm:col-span-2 lg:col-span-2">
                        <img src="GEM_PHOTO_1C1EF7E9-438A-4645-9D98-D7918139E6FA_L0_001_6B0936CA-3E05-4210-8287-A9DD0FEA15C6_IMG_8542.jpeg" alt="Thi đấu kéo co" class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                        <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/75 to-transparent p-2.5 text-white text-[11px] font-medium">Hội thao kéo co sân trường</div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 5. DIỄN ĐÀN CHIA SẺ (INDEX - AI CŨNG CÓ THỂ ĐĂNG BÀI) -->
        <section id="forum" class="py-16 bg-slate-100/80 border-t border-slate-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-2xl mx-auto mb-10">
                    <span class="inline-block px-3 py-1 rounded-full bg-school-100 text-school-700 text-xs font-bold uppercase tracking-wider mb-2">Diễn đàn Index</span>
                    <h2 class="text-2xl sm:text-4xl font-extrabold text-school-900 mb-2">Góc Chia Sẻ Kỷ Niệm</h2>
                    <p class="text-slate-600 text-sm sm:text-base">Bất kỳ ai cũng có thể gửi gắm câu chuyện, lời chúc hoặc kỷ niệm về 3 năm học tại THPT Lê Duẩn.</p>
                </div>

                <div class="grid lg:grid-cols-12 gap-8 items-start">
                    <!-- FORM ĐĂNG BÀI -->
                    <div class="lg:col-span-5 bg-white rounded-2xl shadow-md border border-blue-100 p-6 sticky top-24">
                        <h3 class="text-lg font-bold text-school-900 mb-4 flex items-center gap-2">
                            <i class="fa-solid fa-feather-pointed text-school-600"></i>
                            <span>Viết bài chia sẻ mới</span>
                        </h3>

                        <form id="post-form" onsubmit="handleCreatePost(event)" class="space-y-4">
                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Tên người đăng / Lớp <span class="text-red-500">*</span></label>
                                <input id="post-author" type="text" required placeholder="Ví dụ: An – 12A4"
                                       class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-school-600 focus:ring-2 focus:ring-school-100 outline-none text-sm transition">
                            </div>

                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Chủ đề</label>
                                <select id="post-category" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-school-600 focus:ring-2 focus:ring-school-100 outline-none text-sm bg-white">
                                    <option value="Kỷ niệm">Kỷ niệm</option>
                                    <option value="Học tập">Học tập</option>
                                    <option value="Ngoại khóa">Ngoại khóa</option>
                                    <option value="Hỏi đáp">Hỏi đáp</option>
                                </select>
                            </div>

                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Tiêu đề bài viết <span class="text-red-500">*</span></label>
                                <input id="post-title" type="text" required placeholder="Nhập tiêu đề thật cảm xúc..."
                                       class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-school-600 focus:ring-2 focus:ring-school-100 outline-none text-sm transition">
                            </div>

                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Nội dung chia sẻ <span class="text-red-500">*</span></label>
                                <textarea id="post-content" rows="4" required placeholder="Kể về một kỷ niệm đáng nhớ của bạn dưới mái trường THPT Lê Duẩn..."
                                          class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-school-600 focus:ring-2 focus:ring-school-100 outline-none text-sm transition resize-none"></textarea>
                            </div>

                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Đính kèm ảnh (tùy chọn)</label>
                                <select id="post-preset-img" onchange="onSelectPresetImage(this.value)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-school-600 outline-none text-sm bg-white mb-2">
                                    <option value="">-- Chọn nhanh từ 7 ảnh thật của trường --</option>
                                    <option value="GEM_PHOTO_5B9CDFF6-656D-4872-9C6E-297CC63F9E01_L0_001_AFE5DFFA-42FB-4E30-BF70-45E61670F1B3_IMG_8539.jpeg">Toàn cảnh sân trường chào cờ</option>
                                    <option value="GEM_PHOTO_9314363B-411A-44BE-89A5-E87FCC16F6C1_L0_001_9875E536-F295-4B0C-BC7B-D4801C324C68_IMG_8540.jpeg">Sinh hoạt dưới cờ & Dãy phòng học</option>
                                    <option value="GEM_PHOTO_A5A3FB94-7676-473B-8BED-9DBE58D186D9_L0_001_733FDCCA-9EEC-46DC-B1BA-D60E7AF34070_IMG_8537.jpeg">Hướng nghiệp Kỷ nguyên số 2026–2027</option>
                                    <option value="GEM_PHOTO_BA27B9A7-B293-47BB-8CA0-7B61F60EC050_L0_001_3B3DCF56-30B6-448E-B733-65D478983590_IMG_8538.jpeg">Trao giải Giai Điệu Tuổi Hồng 20/11</option>
                                    <option value="GEM_PHOTO_A82BFBB1-5CDA-4B90-9B4F-25104E33C57A_L0_001_recent_photo_59CE7E59-BA78-4690-AC61-C3BEB86BB5E2.jpg">Biểu diễn văn nghệ Giai Điệu Tuổi Hồng (tối)</option>
                                    <option value="GEM_PHOTO_82CBE9E8-C0B8-4A1C-8F06-24A990EAED65_L0_001_B6BA5804-4C87-420F-A066-026ECE9094AD_IMG_8541.jpeg">Đội tuyển nhà thi đấu đa năng</option>
                                    <option value="GEM_PHOTO_1C1EF7E9-438A-4645-9D98-D7918139E6FA_L0_001_6B0936CA-3E05-4210-8287-A9DD0FEA15C6_IMG_8542.jpeg">Hội thao kéo co ngoài sân trường</option>
                                </select>
                                <input id="post-image-url" type="url" placeholder="Hoặc dán đường dẫn ảnh (https://...)"
                                       class="w-full px-3.5 py-2 rounded-xl border border-slate-300 focus:border-school-600 outline-none text-xs transition">
                            </div>

                            <button id="submit-post-btn" type="submit"
                                    class="w-full py-3 rounded-xl bg-school-700 hover:bg-school-800 text-white font-bold text-sm shadow-md transition flex items-center justify-center gap-2 cursor-pointer">
                                <i class="fa-solid fa-paper-plane"></i>
                                <span>Đăng bài lên diễn đàn</span>
                            </button>
                        </form>
                    </div>

                    <!-- DANH SÁCH BÀI VIẾT -->
                    <div class="lg:col-span-7 space-y-5">
                        <!-- Thanh tìm kiếm & Lọc chủ đề -->
                        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200 flex flex-col sm:flex-row gap-3 items-stretch sm:items-center justify-between">
                            <div class="relative flex-1">
                                <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                                <input id="search-input" type="text" oninput="renderPosts()" placeholder="Tìm theo tiêu đề, nội dung hoặc tên người đăng..."
                                       class="w-full pl-9 pr-3 py-2 rounded-xl bg-slate-50 border border-slate-200 focus:border-school-500 outline-none text-sm">
                            </div>
                            <div class="flex flex-wrap gap-1.5" id="filter-chips">
                                <button onclick="setFilterCategory('Tất cả')" class="filter-chip px-3 py-1.5 rounded-lg text-xs font-semibold bg-school-700 text-white transition" data-cat="Tất cả">Tất cả</button>
                                <button onclick="setFilterCategory('Kỷ niệm')" class="filter-chip px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-600 hover:bg-school-50 transition" data-cat="Kỷ niệm">Kỷ niệm</button>
                                <button onclick="setFilterCategory('Học tập')" class="filter-chip px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-600 hover:bg-school-50 transition" data-cat="Học tập">Học tập</button>
                                <button onclick="setFilterCategory('Ngoại khóa')" class="filter-chip px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-600 hover:bg-school-50 transition" data-cat="Ngoại khóa">Ngoại khóa</button>
                            </div>
                        </div>

                        <!-- Container chứa bài viết -->
                        <div id="posts-feed" class="space-y-5">
                            <!-- Sẽ được render bằng JavaScript -->
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Footer -->
        <footer class="bg-school-900 text-blue-100 py-10">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4">
                <div class="flex items-center gap-3">
                    <div class="w-11 h-11 rounded-full bg-white p-0.5 shadow-md ring-2 ring-white/25 overflow-hidden shrink-0">
                        <img src="GEM_PHOTO_81B78B6B-FA87-4034-BDCD-7A6EC8D5F08B_L0_001_recent_photo_5C9F3BD4-506F-47CC-AA3A-DC929FE6D7A8.jpg"
                             onerror="this.src='https://placehold.co/100x100/1e40af/ffffff?text=LD'"
                             alt="Logo Trường THPT Lê Duẩn"
                             class="w-full h-full object-contain rounded-full">
                    </div>
                    <div>
                        <div class="font-bold text-white text-sm">Trường THPT Lê Duẩn – Tây Ninh</div>
                        <div class="text-xs text-blue-200/80">Nơi lưu giữ kỷ niệm 3 năm thanh xuân</div>
                    </div>
                </div>
                <div class="text-xs text-blue-200/80 text-center sm:text-right">
                    © 2026 THPT Lê Duẩn • Thiết kế dành cho cộng đồng học sinh & cựu học sinh.
                </div>
            </div>
        </footer>
    </main>

    <!-- ========================================================= -->
    <!-- CHẾ ĐỘ 2: TRANG ADMIN (BẢNG ĐIỀU PHỐI & QUẢN LÝ BÀI ĐĂNG) -->
    <!-- ========================================================= -->
    <section id="admin-view" class="hidden pt-20 pb-16 min-h-screen bg-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <!-- Header Admin -->
            <div class="bg-white rounded-2xl shadow-sm border border-blue-100 p-6 mb-6 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
                <div>
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-bold mb-2">
                        <i class="fa-solid fa-shield-halved"></i>
                        <span>Bảng điều phối Quản trị viên</span>
                    </div>
                    <h1 class="text-2xl font-extrabold text-school-900">Quản Lý Bài Đăng Diễn Đàn</h1>
                    <p class="text-sm text-slate-500 mt-0.5">Khi bạn xóa một bài đăng tại đây, bài viết sẽ biến mất ngay lập tức trên trang Index công khai.</p>
                </div>
                <div class="flex items-center gap-2">
                    <button onclick="logoutAdmin()" class="px-4 py-2.5 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-800 text-sm font-semibold transition flex items-center gap-2 cursor-pointer">
                        <i class="fa-solid fa-right-from-bracket"></i>
                        <span>Đăng xuất về Index</span>
                    </button>
                </div>
            </div>

            <!-- Thống kê nhanh -->
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-6">
                <div class="bg-white rounded-2xl p-5 shadow-sm border border-slate-100 flex items-center gap-4">
                    <div class="w-12 h-12 rounded-xl bg-school-100 text-school-700 flex items-center justify-center text-xl">
                        <i class="fa-solid fa-newspaper"></i>
                    </div>
                    <div>
                        <div class="text-xs text-slate-500 font-medium">Tổng số bài đăng</div>
                        <div id="admin-stat-total" class="text-2xl font-extrabold text-school-900">0</div>
                    </div>
                </div>
                <div class="bg-white rounded-2xl p-5 shadow-sm border border-slate-100 flex items-center gap-4">
                    <div class="w-12 h-12 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center text-xl">
                        <i class="fa-solid fa-clock"></i>
                    </div>
                    <div>
                        <div class="text-xs text-slate-500 font-medium">Bài mới hôm nay</div>
                        <div id="admin-stat-today" class="text-2xl font-extrabold text-emerald-700">0</div>
                    </div>
                </div>
                <div class="bg-white rounded-2xl p-5 shadow-sm border border-slate-100 flex items-center gap-4">
                    <div class="w-12 h-12 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center text-xl">
                        <i class="fa-solid fa-heart"></i>
                    </div>
                    <div>
                        <div class="text-xs text-slate-500 font-medium">Tổng lượt yêu thích</div>
                        <div id="admin-stat-likes" class="text-2xl font-extrabold text-rose-600">0</div>
                    </div>
                </div>
            </div>

            <!-- Bảng danh sách bài đăng -->
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
                <div class="px-6 py-4 border-b border-slate-100 flex items-center justify-between">
                    <h2 class="font-bold text-slate-800 text-base">Tất cả bài viết trên hệ thống</h2>
                    <span class="text-xs text-slate-500" id="admin-table-count">0 bài viết</span>
                </div>
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-slate-50 text-slate-600 text-xs uppercase tracking-wider border-b border-slate-200">
                                <th class="px-6 py-3.5 font-semibold">Tiêu đề & Nội dung</th>
                                <th class="px-4 py-3.5 font-semibold whitespace-nowrap">Tác giả</th>
                                <th class="px-4 py-3.5 font-semibold whitespace-nowrap">Chủ đề</th>
                                <th class="px-4 py-3.5 font-semibold whitespace-nowrap">Thời gian</th>
                                <th class="px-4 py-3.5 font-semibold text-center whitespace-nowrap">Tim</th>
                                <th class="px-6 py-3.5 font-semibold text-right whitespace-nowrap">Thao tác</th>
                            </tr>
                        </thead>
                        <tbody id="admin-posts-tbody" class="divide-y divide-slate-100 text-sm">
                            <!-- Render bởi JS -->
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </section>

    <!-- ========================================================= -->
    <!-- MODAL: ĐĂNG NHẬP ADMIN                                    -->
    <!-- ========================================================= -->
    <div id="admin-login-modal" class="hidden fixed inset-0 z-[90] bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl shadow-2xl max-w-md w-full p-6 sm:p-7 relative">
            <button onclick="closeAdminLoginModal()" class="absolute top-4 right-4 text-slate-400 hover:text-slate-600 p-1">
                <i class="fa-solid fa-xmark text-xl"></i>
            </button>
            <div class="w-12 h-12 rounded-2xl bg-school-100 text-school-700 flex items-center justify-center text-xl mb-4">
                <i class="fa-solid fa-lock"></i>
            </div>
            <h3 class="text-xl font-extrabold text-school-900">Đăng nhập Quản trị viên</h3>
            <p class="text-sm text-slate-500 mt-1 mb-4">Vui lòng nhập mật khẩu quản trị để vào bảng điều phối và xóa bài đăng.</p>

            <div class="bg-amber-50 border border-amber-200 rounded-xl p-3 text-xs text-amber-800 mb-4 flex items-center gap-2">
                <i class="fa-solid fa-circle-info"></i>
                <span>Mật khẩu demo trải nghiệm: <strong class="font-mono text-sm">admin123</strong></span>
            </div>

            <form onsubmit="handleAdminLogin(event)" class="space-y-4">
                <input id="admin-password-input" type="password" required placeholder="Nhập mật khẩu admin..."
                       class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:border-school-600 focus:ring-2 focus:ring-school-100 outline-none text-sm">
                <button type="submit" class="w-full py-2.5 rounded-xl bg-school-700 hover:bg-school-800 text-white font-bold text-sm transition cursor-pointer">
                    Xác nhận đăng nhập
                </button>
            </form>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- MODAL: XÁC NHẬN XÓA BÀI ĐĂNG                              -->
    <!-- ========================================================= -->
    <div id="delete-confirm-modal" class="hidden fixed inset-0 z-[95] bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl shadow-2xl max-w-sm w-full p-6 text-center">
            <div class="w-12 h-12 rounded-full bg-red-100 text-red-600 flex items-center justify-center text-xl mx-auto mb-4">
                <i class="fa-solid fa-trash-can"></i>
            </div>
            <h3 class="text-lg font-bold text-slate-900 mb-2">Xác nhận xóa bài viết?</h3>
            <p class="text-sm text-slate-500 mb-6">Bài viết sẽ bị xóa vĩnh viễn khỏi cả trang Admin và trang Index công khai.</p>
            <div class="flex items-center justify-center gap-3">
                <button onclick="closeDeleteModal()" class="flex-1 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm transition cursor-pointer">Hủy</button>
                <button onclick="confirmDeletePost()" class="flex-1 py-2.5 rounded-xl bg-red-600 hover:bg-red-700 text-white font-semibold text-sm transition cursor-pointer">Xóa ngay</button>
            </div>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- MODAL: PHÓNG TO ẢNH (LIGHTBOX)                            -->
    <!-- ========================================================= -->
    <div id="lightbox-modal" onclick="closeLightbox()" class="hidden fixed inset-0 z-[95] bg-black/90 backdrop-blur-sm flex items-center justify-center p-4">
        <button onclick="closeLightbox()" class="absolute top-4 right-4 text-white/80 hover:text-white p-2 text-2xl">
            <i class="fa-solid fa-xmark"></i>
        </button>
        <div class="max-w-5xl w-full flex flex-col items-center" onclick="event.stopPropagation()">
            <img id="lightbox-img" src="" alt="Ảnh phóng to" class="max-h-[80vh] w-auto rounded-xl shadow-2xl object-contain">
            <p id="lightbox-caption" class="text-white/90 text-sm text-center mt-4 max-w-2xl bg-black/40 px-4 py-2 rounded-lg"></p>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- FIREBASE & LOGIC ỨNG DỤNG                                 -->
    <!-- ========================================================= -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, doc, addDoc, updateDoc, deleteDoc, onSnapshot, increment, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Dữ liệu bài viết mẫu ban đầu gắn liền với THPT Lê Duẩn và ảnh thật
        const SAMPLE_POSTS = [
            {
                author: "Minh Anh – 12A4",
                category: "Học tập",
                title: "Buổi hướng nghiệp đáng nhớ cùng tập thể lớp 12A4 & 12A5",
                content: "Hôm nay được tham gia chương trình 'Cùng bạn chọn ngành nghề trong kỷ nguyên số (2026–2027)' tại trường mình, nghe các thầy cô chia sẻ về ngành học thời đại AI mà thấy háo hức và có thêm động lực ôn thi đại học hơn hẳn!",
                imageUrl: "GEM_PHOTO_A5A3FB94-7676-473B-8BED-9DBE58D186D9_L0_001_733FDCCA-9EEC-46DC-B1BA-D60E7AF34070_IMG_8537.jpeg",
                likes: 24,
                createdAtMs: Date.now() - 1000 * 60 * 60 * 2
            },
            {
                author: "Gia Bảo – 12A2",
                category: "Ngoại khóa",
                title: "Hết mình cùng hội thao kéo co năm cuối cấp!",
                content: "Cả lớp hò hét đến khàn cả giọng nhưng vui không thể tả. 3 năm thanh xuân tại THPT Lê Duẩn chắc chắn sẽ mãi nhớ những khoảnh khắc đoàn kết hết mình như thế này trên sân trường gạch đỏ.",
                imageUrl: "GEM_PHOTO_1C1EF7E9-438A-4645-9D98-D7918139E6FA_L0_001_6B0936CA-3E05-4210-8287-A9DD0FEA15C6_IMG_8542.jpeg",
                likes: 38,
                createdAtMs: Date.now() - 1000 * 60 * 60 * 12
            },
            {
                author: "Thảo Vy – Cựu học sinh",
                category: "Kỷ niệm",
                title: "Nhớ sân khấu Giai Điệu Tuổi Hồng ngày 20/11",
                content: "Nhìn lại tấm ảnh kỷ niệm 44 năm Ngày Nhà giáo Việt Nam tại sân trường, vẫn thấy rưng rưng nhớ tiếng hát, nhớ dãy phòng học 3 tầng trắng và lời dặn dò của thầy cô.",
                imageUrl: "GEM_PHOTO_BA27B9A7-B293-47BB-8CA0-7B61F60EC050_L0_001_3B3DCF56-30B6-448E-B733-65D478983590_IMG_8538.jpeg",
                likes: 45,
                createdAtMs: Date.now() - 1000 * 60 * 60 * 28
            }
        ];

        // Trạng thái toàn cục
        let db = null;
        let auth = null;
        let currentUser = null;
        let appId = typeof __app_id !== 'undefined' ? __app_id : 'thpt-le-duan-default';
        let useFirebase = false;

        let allPosts = [];
        let activeCategory = 'Tất cả';
        let isAdminLoggedIn = false;
        let postIdToDelete = null;

        // Khởi tạo Firebase an toàn
        async function initApp() {
            try {
                if (typeof __firebase_config !== 'undefined' && __firebase_config) {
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

                    useFirebase = true;
                    listenToPosts();
                } else {
                    // Dự phòng in-memory nếu chạy ngoài môi trường Firebase
                    useFirebase = false;
                    allPosts = SAMPLE_POSTS.map((p, idx) => ({ id: 'local-' + (idx + 1), ...p }));
                    refreshUI();
                }
            } catch (err) {
                console.error("Lỗi khởi tạo Firebase, chuyển sang chế độ bộ nhớ tạm:", err);
                useFirebase = false;
                allPosts = SAMPLE_POSTS.map((p, idx) => ({ id: 'local-' + (idx + 1), ...p }));
                refreshUI();
            }
        }

        // Lắng nghe dữ liệu thời gian thực từ Firestore (tuân thủ STRICT PATH & không dùng query phức tạp)
        function listenToPosts() {
            if (!currentUser || !db) return;
            const postsCol = collection(db, 'artifacts', appId, 'public', 'data', 'posts');

            onSnapshot(postsCol, async (snapshot) => {
                if (snapshot.empty) {
                    // Seed dữ liệu mẫu lần đầu tiên
                    try {
                        for (const p of SAMPLE_POSTS) {
                            await addDoc(postsCol, {
                                author: p.author,
                                category: p.category,
                                title: p.title,
                                content: p.content,
                                imageUrl: p.imageUrl,
                                likes: p.likes,
                                createdAtMs: p.createdAtMs,
                                createdAt: serverTimestamp()
                            });
                        }
                    } catch (seedErr) {
                        console.error("Lỗi tạo bài mẫu:", seedErr);
                    }
                    return;
                }

                const fetched = [];
                snapshot.forEach((docSnap) => {
                    fetched.push({ id: docSnap.id, ...docSnap.data() });
                });

                // Sắp xếp mới nhất lên đầu bằng JS (không dùng orderBy trong Firestore)
                fetched.sort((a, b) => (b.createdAtMs || 0) - (a.createdAtMs || 0));
                allPosts = fetched;
                refreshUI();
            }, (error) => {
                console.error("Lỗi lắng nghe bài đăng:", error);
                showToast("Không thể đồng bộ dữ liệu bài viết.", "error");
            });
        }

        // Cập nhật toàn bộ giao diện (Index & Admin)
        function refreshUI() {
            renderPosts();
            renderAdminTable();
            updateStats();
        }

        // Cập nhật thống kê
        function updateStats() {
            const total = allPosts.length;
            const totalLikes = allPosts.reduce((sum, p) => sum + (Number(p.likes) || 0), 0);

            const startOfToday = new Date();
            startOfToday.setHours(0, 0, 0, 0);
            const todayCount = allPosts.filter(p => (p.createdAtMs || 0) >= startOfToday.getTime()).length;

            document.getElementById('hero-post-count').textContent = total;
            document.getElementById('admin-stat-total').textContent = total;
            document.getElementById('admin-stat-today').textContent = todayCount;
            document.getElementById('admin-stat-likes').textContent = totalLikes;
            document.getElementById('admin-table-count').textContent = `${total} bài viết`;
        }

        // Render danh sách bài viết trên trang Index
        window.renderPosts = function() {
            const feed = document.getElementById('posts-feed');
            const keyword = (document.getElementById('search-input').value || '').toLowerCase().trim();

            const filtered = allPosts.filter(p => {
                const matchCat = activeCategory === 'Tất cả' || p.category === activeCategory;
                const matchKey = !keyword ||
                    (p.title || '').toLowerCase().includes(keyword) ||
                    (p.content || '').toLowerCase().includes(keyword) ||
                    (p.author || '').toLowerCase().includes(keyword);
                return matchCat && matchKey;
            });

            if (filtered.length === 0) {
                feed.innerHTML = `
                    <div class="bg-white rounded-2xl p-10 text-center border border-slate-200">
                        <i class="fa-regular fa-face-smile text-4xl text-slate-300 mb-3"></i>
                        <p class="text-slate-600 font-medium">Chưa có bài viết nào phù hợp.</p>
                        <p class="text-xs text-slate-400 mt-1">Hãy là người đầu tiên chia sẻ kỷ niệm về THPT Lê Duẩn nhé!</p>
                    </div>
                `;
                return;
            }

            feed.innerHTML = filtered.map(post => {
                const badgeColor = getCategoryBadgeClass(post.category);
                const dateStr = formatRelativeTime(post.createdAtMs);
                const safeTitle = escapeHtml(post.title || '');
                const safeAuthor = escapeHtml(post.author || 'Ẩn danh');
                const safeContent = escapeHtml(post.content || '').replace(/\n/g, '<br>');
                const safeImg = post.imageUrl ? escapeHtml(post.imageUrl) : '';

                return `
                    <article class="bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden card-hover">
                        <div class="p-5 sm:p-6">
                            <div class="flex items-start justify-between gap-3 mb-3">
                                <div class="flex items-center gap-3">
                                    <div class="w-10 h-10 rounded-full bg-gradient-to-br from-school-600 to-school-400 text-white font-bold flex items-center justify-center text-sm shrink-0">
                                        ${safeAuthor.charAt(0).toUpperCase()}
                                    </div>
                                    <div>
                                        <div class="font-bold text-slate-900 text-sm">${safeAuthor}</div>
                                        <div class="text-xs text-slate-400">${dateStr}</div>
                                    </div>
                                </div>
                                <span class="px-2.5 py-1 rounded-lg text-xs font-semibold ${badgeColor}">${escapeHtml(post.category || 'Kỷ niệm')}</span>
                            </div>

                            <h3 class="text-lg font-bold text-school-900 mb-2">${safeTitle}</h3>
                            <p class="text-sm text-slate-600 leading-relaxed mb-4">${safeContent}</p>

                            ${safeImg ? `
                                <div class="rounded-xl overflow-hidden border border-slate-100 mb-4 cursor-pointer group"
                                     onclick="openLightbox('${safeImg}', '${safeTitle.replace(/'/g, "\\'")}')">
                                    <img src="${safeImg}"
                                         onerror="this.style.display='none'"
                                         alt="${safeTitle}"
                                         class="w-full max-h-80 object-cover group-hover:scale-105 transition duration-500">
                                </div>
                            ` : ''}

                            <div class="flex items-center justify-between pt-3 border-t border-slate-100">
                                <button onclick="handleLikePost('${post.id}')"
                                        class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-600 text-xs font-bold transition cursor-pointer">
                                    <i class="fa-solid fa-heart"></i>
                                    <span>Thả tim (${Number(post.likes) || 0})</span>
                                </button>
                                <span class="text-xs text-slate-400">
                                    <i class="fa-solid fa-school mr-1"></i> THPT Lê Duẩn
                                </span>
                            </div>
                        </div>
                    </article>
                `;
            }).join('');
        };

        // Render bảng quản lý trên trang Admin
        function renderAdminTable() {
            const tbody = document.getElementById('admin-posts-tbody');
            if (allPosts.length === 0) {
                tbody.innerHTML = `<tr><td colspan="6" class="px-6 py-10 text-center text-slate-400">Hiện chưa có bài đăng nào trong hệ thống.</td></tr>`;
                return;
            }

            tbody.innerHTML = allPosts.map(post => {
                const safeTitle = escapeHtml(post.title || '');
                const safeContent = escapeHtml((post.content || '').slice(0, 75)) + ((post.content || '').length > 75 ? '...' : '');
                const safeAuthor = escapeHtml(post.author || 'Ẩn danh');
                const badgeColor = getCategoryBadgeClass(post.category);
                const dateStr = formatRelativeTime(post.createdAtMs);

                return `
                    <tr class="hover:bg-slate-50 transition">
                        <td class="px-6 py-4 max-w-xs">
                            <div class="font-bold text-slate-900 truncate">${safeTitle}</div>
                            <div class="text-xs text-slate-500 truncate mt-0.5">${safeContent}</div>
                        </td>
                        <td class="px-4 py-4 font-medium text-slate-700 whitespace-nowrap">${safeAuthor}</td>
                        <td class="px-4 py-4 whitespace-nowrap">
                            <span class="px-2 py-0.5 rounded-md text-xs font-semibold ${badgeColor}">${escapeHtml(post.category || 'Kỷ niệm')}</span>
                        </td>
                        <td class="px-4 py-4 text-xs text-slate-500 whitespace-nowrap">${dateStr}</td>
                        <td class="px-4 py-4 text-center font-semibold text-rose-600 whitespace-nowrap">
                            <i class="fa-solid fa-heart mr-1"></i>${Number(post.likes) || 0}
                        </td>
                        <td class="px-6 py-4 text-right whitespace-nowrap">
                            <button onclick="openDeleteModal('${post.id}')"
                                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-red-50 hover:bg-red-600 text-red-600 hover:text-white text-xs font-bold transition cursor-pointer">
                                <i class="fa-solid fa-trash"></i>
                                <span>Xóa</span>
                            </button>
                        </td>
                    </tr>
                `;
            }).join('');
        }

        // Xử lý đăng bài mới
        window.handleCreatePost = async function(e) {
            e.preventDefault();
            const btn = document.getElementById('submit-post-btn');
            const author = document.getElementById('post-author').value.trim();
            const category = document.getElementById('post-category').value;
            const title = document.getElementById('post-title').value.trim();
            const content = document.getElementById('post-content').value.trim();
            const presetImg = document.getElementById('post-preset-img').value;
            const urlImg = document.getElementById('post-image-url').value.trim();
            const imageUrl = urlImg || presetImg || '';

            if (!author || !title || !content) return;

            btn.disabled = true;
            btn.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i><span>Đang đăng...</span>`;

            const newPostData = {
                author,
                category,
                title,
                content,
                imageUrl,
                likes: 0,
                createdAtMs: Date.now()
            };

            try {
                if (useFirebase && db && currentUser) {
                    const postsCol = collection(db, 'artifacts', appId, 'public', 'data', 'posts');
                    await addDoc(postsCol, {
                        ...newPostData,
                        createdAt: serverTimestamp()
                    });
                } else {
                    allPosts.unshift({ id: 'local-' + Date.now(), ...newPostData });
                    refreshUI();
                }

                document.getElementById('post-form').reset();
                showToast("Đăng bài chia sẻ thành công!", "success");
            } catch (err) {
                console.error("Lỗi đăng bài:", err);
                showToast("Có lỗi xảy ra khi đăng bài.", "error");
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i class="fa-solid fa-paper-plane"></i><span>Đăng bài lên diễn đàn</span>`;
            }
        };

        // Xử lý thả tim
        window.handleLikePost = async function(postId) {
            try {
                if (useFirebase && db && currentUser) {
                    const postRef = doc(db, 'artifacts', appId, 'public', 'data', 'posts', postId);
                    await updateDoc(postRef, { likes: increment(1) });
                } else {
                    const p = allPosts.find(item => item.id === postId);
                    if (p) {
                        p.likes = (Number(p.likes) || 0) + 1;
                        refreshUI();
                    }
                }
            } catch (err) {
                console.error("Lỗi thả tim:", err);
            }
        };

        // Chọn ảnh nhanh từ dropdown
        window.onSelectPresetImage = function(val) {
            if (val) {
                document.getElementById('post-image-url').value = '';
            }
        };

        // Lọc theo chủ đề
        window.setFilterCategory = function(cat) {
            activeCategory = cat;
            document.querySelectorAll('.filter-chip').forEach(btn => {
                if (btn.getAttribute('data-cat') === cat) {
                    btn.className = 'filter-chip px-3 py-1.5 rounded-lg text-xs font-semibold bg-school-700 text-white transition';
                } else {
                    btn.className = 'filter-chip px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-600 hover:bg-school-50 transition';
                }
            });
            renderPosts();
        };

        // Xác nhận xóa bài viết (Admin)
        window.openDeleteModal = function(postId) {
            postIdToDelete = postId;
            document.getElementById('delete-confirm-modal').classList.remove('hidden');
        };

        window.closeDeleteModal = function() {
            postIdToDelete = null;
            document.getElementById('delete-confirm-modal').classList.add('hidden');
        };

        window.confirmDeletePost = async function() {
            if (!postIdToDelete) return;
            const targetId = postIdToDelete;
            closeDeleteModal();

            try {
                if (useFirebase && db && currentUser) {
                    const postRef = doc(db, 'artifacts', appId, 'public', 'data', 'posts', targetId);
                    await deleteDoc(postRef);
                } else {
                    allPosts = allPosts.filter(p => p.id !== targetId);
                    refreshUI();
                }
                showToast("Đã xóa bài viết khỏi hệ thống.", "success");
            } catch (err) {
                console.error("Lỗi xóa bài:", err);
                showToast("Không thể xóa bài viết.", "error");
            }
        };

        // Chuyển đổi giữa Index & Admin
        window.switchView = function(view) {
            const indexView = document.getElementById('index-view');
            const adminView = document.getElementById('admin-view');
            const adminBtnText = document.getElementById('admin-btn-text');

            if (view === 'admin') {
                indexView.classList.add('hidden');
                adminView.classList.remove('hidden');
                adminBtnText.textContent = 'Đang ở Admin';
                window.scrollTo({ top: 0, behavior: 'smooth' });
            } else {
                adminView.classList.add('hidden');
                indexView.classList.remove('hidden');
                adminBtnText.textContent = 'Trang Admin';
            }
        };

        window.openAdminGate = function() {
            if (isAdminLoggedIn) {
                switchView('admin');
            } else {
                document.getElementById('admin-password-input').value = '';
                document.getElementById('admin-login-modal').classList.remove('hidden');
            }
        };

        window.closeAdminLoginModal = function() {
            document.getElementById('admin-login-modal').classList.add('hidden');
        };

        window.handleAdminLogin = function(e) {
            e.preventDefault();
            const pw = document.getElementById('admin-password-input').value;
            if (pw === 'admin123') {
                isAdminLoggedIn = true;
                closeAdminLoginModal();
                switchView('admin');
                showToast("Đăng nhập Quản trị viên thành công!", "success");
            } else {
                showToast("Mật khẩu không đúng. Gợi ý demo: admin123", "error");
            }
        };

        window.logoutAdmin = function() {
            isAdminLoggedIn = false;
            switchView('index');
            showToast("Đã đăng xuất khỏi trang Admin.", "info");
        };

        // Mobile menu
        window.toggleMobileMenu = function() {
            document.getElementById('mobile-menu').classList.toggle('hidden');
        };

        // Lightbox
        window.openLightbox = function(src, caption) {
            document.getElementById('lightbox-img').src = src;
            document.getElementById('lightbox-caption').textContent = caption || '';
            document.getElementById('lightbox-modal').classList.remove('hidden');
        };

        window.closeLightbox = function() {
            document.getElementById('lightbox-modal').classList.add('hidden');
        };

        // Tiện ích
        function getCategoryBadgeClass(cat) {
            switch (cat) {
                case 'Học tập': return 'bg-emerald-100 text-emerald-700';
                case 'Ngoại khóa': return 'bg-amber-100 text-amber-800';
                case 'Hỏi đáp': return 'bg-purple-100 text-purple-700';
                default: return 'bg-school-100 text-school-700';
            }
        }

        function formatRelativeTime(ms) {
            if (!ms) return 'Vừa xong';
            const diffSec = Math.floor((Date.now() - ms) / 1000);
            if (diffSec < 60) return 'Vừa xong';
            const diffMin = Math.floor(diffSec / 60);
            if (diffMin < 60) return `${diffMin} phút trước`;
            const diffHour = Math.floor(diffMin / 60);
            if (diffHour < 24) return `${diffHour} giờ trước`;
            const d = new Date(ms);
            return d.toLocaleDateString('vi-VN');
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        function showToast(msg, type = 'info') {
            const container = document.getElementById('toast-container');
            const colors = type === 'success' ? 'bg-emerald-600 text-white'
                : type === 'error' ? 'bg-red-600 text-white'
                : 'bg-school-800 text-white';

            const el = document.createElement('div');
            el.className = `${colors} px-4 py-3 rounded-xl shadow-lg text-sm font-medium flex items-center gap-2 pointer-events-auto transition opacity-100`;
            el.innerHTML = `<i class="fa-solid ${type === 'success' ? 'fa-circle-check' : type === 'error' ? 'fa-circle-exclamation' : 'fa-circle-info'}"></i><span>${escapeHtml(msg)}</span>`;
            container.appendChild(el);

            setTimeout(() => {
                el.style.opacity = '0';
                setTimeout(() => el.remove(), 300);
            }, 3000);
        }

        // Khởi chạy ứng dụng
        initApp();
    </script>
</body>
</html>
