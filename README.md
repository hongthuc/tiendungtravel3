<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tiến Dũng Travel - Xe Hội An Đà Nẵng | CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL</title>
    <meta name="description" content="CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL - Dịch vụ thuê xe du lịch Hội An đi Đà Nẵng, Bà Nà, Mỹ Sơn, Vinpearl, Tam Kỳ giá rẻ, xe đời mới 4-7-16 chỗ. Hotline: 0905 494 974.">

    <!-- THUMBNAIL LOGO KHI CHIA SẺ LINK TRANG WEB (OPEN GRAPH & TWITTER CARD) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://tiendungtravel.com/">
    <meta property="og:site_name" content="Tiến Dũng Travel">
    <meta property="og:title" content="CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL - tiendungtravel.com">
    <meta property="og:description" content="Dịch vụ xe du lịch Hội An - Đà Nẵng trọn gói, uy tín, 10 năm kinh nghiệm. Đưa đón sân bay, Bà Nà, Mỹ Sơn, Vinpearl, Tam Kỳ. Gọi ngay: 0905 494 974.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv">
    <meta property="og:image:secure_url" content="https://drive.google.com/thumbnail?id=1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv&sz=w1000">
    <meta property="og:image:alt" content="Logo Tiến Dũng Travel">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Tiến Dũng Travel - Xe Du Lịch Hội An Đà Nẵng">
    <meta name="twitter:description" content="Thuê xe 4 chỗ, 7 chỗ, 16 chỗ Hội An - Đà Nẵng giá tốt nhất. Hotline: 0905 494 974.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv&sz=w256">

    <!-- TAILWIND CSS & FONT INTER & FONT AWESOME ICONS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <!-- CẤU HÌNH MÀU SẮC & BỐ CỤC CHUẨN FLATSOME -->
    <style>
        /* Biến màu đồng bộ theo tông màu Logo Tiến Dũng Travel - dễ tùy chỉnh lại trên Flatsome */
        :root {
            --brand-primary: #0b4f8a;       /* Xanh dương đậm thương hiệu */
            --brand-primary-dark: #073763;  /* Xanh đậm hover / footer */
            --brand-secondary: #e67e22;     /* Cam vàng nổi bật nút đặt xe / điểm nhấn */
            --brand-secondary-dark: #cf6d17;
            --brand-accent: #16a34a;        /* Xanh nút gọi điện */
            --bg-light: #f5f7fa;
            --text-main: #222222;
            --text-muted: #555555;
            --border-color: #e5e7eb;
        }

        /* Chống tràn viền & lệch phải tuyệt đối trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            color: var(--text-main);
            background-color: #ffffff;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
            text-rendering: optimizeLegibility;
        }

        /* Chiều ngang giao diện rộng tối đa 98% trên máy tính và không tràn viền */
        .td-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 768px) {
            .td-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        @media (min-width: 1024px) {
            .td-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Các lớp màu thương hiệu chuẩn theo logo (khắc phục lỗi nền trong suốt làm mờ chữ) */
        .bg-brand {
            background-color: var(--brand-primary);
        }
        .bg-brand-dark,
        .hover\:bg-brand-dark:hover {
            background-color: var(--brand-primary-dark);
        }
        .text-brand,
        .hover\:text-brand:hover {
            color: var(--brand-primary);
        }
        .bg-accent {
            background-color: var(--brand-secondary);
        }
        button.bg-accent:hover,
        a.bg-accent:hover {
            background-color: var(--brand-secondary-dark);
        }
        .text-accent {
            color: var(--brand-secondary);
        }

        /* Tiêu đề mục chuẩn Flatsome */
        .flatsome-title-wrap {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 14px;
            margin-bottom: 1.5rem;
        }
        .flatsome-title-wrap::before,
        .flatsome-title-wrap::after {
            content: "";
            flex: 1;
            height: 2px;
            background: #e2e8f0;
            max-width: 180px;
        }
        .flatsome-title {
            font-size: 1.25rem;
            font-weight: 800;
            color: var(--brand-primary);
            text-transform: uppercase;
            text-align: center;
            letter-spacing: 0.02em;
            line-height: 1.3;
        }
        @media (min-width: 768px) {
            .flatsome-title {
                font-size: 1.5rem;
            }
        }

        /* Thanh danh mục máy tính: chữ nhỏ gọn, viết liền trên 1 hàng, tuyệt đối không xuống dòng trong tên danh mục */
        .desktop-nav-list {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 4px;
            list-style: none;
            margin: 0;
            padding: 0;
        }
        .desktop-nav-item {
            position: relative;
        }
        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            white-space: nowrap;
            font-size: 12.5px;
            font-weight: 700;
            text-transform: uppercase;
            color: #ffffff;
            padding: 11px 12px;
            letter-spacing: 0.01em;
            transition: background-color 0.2s ease, color 0.2s ease;
            text-decoration: none;
            cursor: pointer;
        }
        @media (min-width: 1280px) {
            .desktop-nav-link {
                font-size: 13px;
                padding: 12px 16px;
            }
        }
        .desktop-nav-link:hover,
        .desktop-nav-item:hover > .desktop-nav-link {
            background-color: var(--brand-secondary);
            color: #ffffff;
        }

        /* Dropdown menu Flatsome */
        .desktop-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 225px;
            background: #ffffff;
            border: 1px solid #e2e8f0;
            border-top: 3px solid var(--brand-secondary);
            border-radius: 0 0 8px 8px;
            box-shadow: 0 12px 28px rgba(0, 0, 0, 0.14);
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            z-index: 60;
            padding: 6px 0;
        }
        .desktop-nav-item:hover .desktop-dropdown,
        .desktop-nav-item:focus-within .desktop-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .desktop-dropdown a {
            display: block;
            padding: 9px 16px;
            font-size: 13px;
            font-weight: 600;
            color: #1f2937;
            white-space: nowrap;
            text-decoration: none;
            transition: background-color 0.15s ease, color 0.15s ease;
        }
        .desktop-dropdown a:hover {
            background-color: #f1f5f9;
            color: var(--brand-primary);
        }

        /* Slider tự trượt 3 giây hiển thị full ảnh không bị cắt trên máy tính & điện thoại */
        .banner-slider-track {
            display: flex;
            align-items: center;
            transition: transform 0.6s cubic-bezier(0.25, 0.8, 0.25, 1);
            width: 100%;
        }
        .banner-slide {
            min-width: 100%;
            width: 100%;
            flex-shrink: 0;
        }
        .banner-slide img {
            width: 100%;
            height: auto;
            display: block;
            object-fit: contain;
        }

        /* Card tuyến xe: 2 cột trên điện thoại, tên không tràn & không mất chữ */
        .route-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 10px;
        }
        @media (min-width: 768px) {
            .route-grid {
                grid-template-columns: repeat(3, minmax(0, 1fr));
                gap: 18px;
            }
        }
        @media (min-width: 1024px) {
            .route-grid {
                grid-template-columns: repeat(4, minmax(0, 1fr));
                gap: 20px;
            }
        }
        @media (min-width: 1280px) {
            .route-grid {
                grid-template-columns: repeat(5, minmax(0, 1fr));
                gap: 18px;
            }
        }

        .route-card {
            background: #ffffff;
            border: 1px solid #e5e7eb;
            border-radius: 10px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            min-width: 0;
        }
        .route-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 24px rgba(11, 79, 138, 0.12);
        }
        .route-title {
            font-weight: 700;
            color: var(--brand-primary);
            line-height: 1.35;
            word-break: break-word;
            overflow-wrap: break-word;
            hyphens: auto;
        }

        /* Hiệu ứng nhịp tim cho nút liên hệ nổi bật */
        @keyframes pulseRing {
            0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(22, 163, 74, 0.55); }
            70% { transform: scale(1); box-shadow: 0 0 0 12px rgba(22, 163, 74, 0); }
            100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(22, 163, 74, 0); }
        }
        .pulse-hotline {
            animation: pulseRing 2s infinite;
        }

        /* Khoảng đệm dưới trên mobile để thanh liên hệ cố định không che chân trang */
        @media (max-width: 767px) {
            body {
                padding-bottom: 64px;
            }
        }

        /* Tùy chỉnh thanh cuộn nhẹ cho menu mobile ngang nếu cần */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-slate-800">

    <!-- =========================================================
         HEADER CHUẨN FLATSOME (2 HÀNG)
         Hàng 1: Logo gọn nhỏ, nút tìm kiếm & giỏ hàng (KHÔNG có nút gọi ngay)
         Hàng 2: Thanh danh mục nằm gọn trên 1 hàng (không xuống dòng tên)
    ========================================================== -->
    <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- HÀNG TRÊN: LOGO, TÌM KIẾM VÀ GIỎ HÀNG -->
        <div class="td-container py-2.5 flex items-center justify-between gap-3">
            <!-- Nút menu mobile (chỉ hiển thị trên điện thoại / tablet nhỏ) -->
            <button id="mobile-menu-open" type="button" aria-label="Mở danh mục"
                class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand hover:bg-slate-100 shrink-0">
                <i class="fa-solid fa-bars text-lg"></i>
            </button>

            <!-- Logo gọn nhỏ + tên thương hiệu -->
            <a href="#trang-chu" class="flex items-center gap-2.5 min-w-0 shrink">
                <img src="https://lh3.googleusercontent.com/d/1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv"
                     data-drive-id="1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv"
                     onerror="handleDriveImgError(this, 'Logo Tiến Dũng Travel')"
                     alt="Logo Tiến Dũng Travel"
                     class="h-10 sm:h-12 w-auto max-w-[140px] object-contain rounded shrink-0">
                <div class="hidden sm:flex flex-col leading-tight min-w-0">
                    <span class="font-extrabold text-sm md:text-base text-brand tracking-tight truncate">TIẾN DŨNG TRAVEL</span>
                    <span class="text-[11px] text-slate-500 font-medium truncate">tiendungtravel.com</span>
                </div>
            </a>

            <!-- Khung tìm kiếm nhanh trên máy tính -->
            <div class="hidden md:flex flex-1 max-w-md mx-4">
                <form id="header-search-form" class="w-full relative flex items-center">
                    <input id="header-search-input" type="text"
                           placeholder="Tìm tuyến xe (Đà Nẵng, Hội An, Bà Nà, Mỹ Sơn...)"
                           class="w-full pl-4 pr-10 py-2 text-sm bg-slate-100 border border-slate-200 rounded-full focus:outline-none focus:bg-white focus:border-[#0b4f8a] transition">
                    <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-1.5 w-8 h-8 rounded-full bg-brand text-white flex items-center justify-center hover:opacity-90">
                        <i class="fa-solid fa-magnifying-glass text-xs"></i>
                    </button>
                </form>
            </div>

            <!-- Cụm nút Tìm kiếm (mobile) và Giỏ hàng (không có nút gọi ngay trên header) -->
            <div class="flex items-center gap-2 shrink-0">
                <!-- Nút mở tìm kiếm trên mobile -->
                <button id="mobile-search-toggle" type="button" aria-label="Tìm kiếm tuyến xe"
                        class="md:hidden w-10 h-10 rounded-full bg-slate-100 text-brand flex items-center justify-center hover:bg-slate-200 transition">
                    <i class="fa-solid fa-magnifying-glass text-sm"></i>
                </button>

                <!-- Nút giỏ hàng / giỏ chuyến xe -->
                <button id="cart-open-btn" type="button" aria-label="Giỏ chuyến xe"
                        class="relative flex items-center gap-2 px-3 py-2 rounded-full border border-slate-200 bg-slate-50 hover:bg-slate-100 text-brand font-semibold text-xs sm:text-sm transition">
                    <i class="fa-solid fa-cart-shopping text-base"></i>
                    <span class="hidden sm:inline">Giỏ đặt xe</span>
                    <span id="cart-badge"
                          class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 rounded-full bg-accent text-white text-[11px] font-bold">0</span>
                </button>
            </div>
        </div>

        <!-- Thanh tìm kiếm trượt xuống trên mobile -->
        <div id="mobile-search-bar" class="hidden md:hidden border-t border-slate-200 bg-slate-50 px-3 py-2.5">
            <form id="mobile-search-form" class="flex items-center gap-2">
                <input id="mobile-search-input" type="text"
                       placeholder="Nhập tuyến xe cần tìm..."
                       class="flex-1 px-3.5 py-2 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                <button type="submit" class="px-4 py-2 rounded-lg bg-brand text-white text-sm font-semibold">
                    Tìm
                </button>
            </form>
        </div>

        <!-- HÀNG DƯỚI: DANH MỤC TRANG WEB (MÁY TÍNH - VIẾT LIỀN TRÊN 1 HÀNG, NHỎ GỌN) -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand w-full">
            <div class="td-container">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item">
                        <a href="#trang-chu" class="desktop-nav-link">TRANG CHỦ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cac-tuyen-xe" onclick="filterRoutes('all')" class="desktop-nav-link">CÁC TUYẾN XE</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cac-tuyen-xe" onclick="filterRoutes('hoian')" class="desktop-nav-link">
                            THUÊ XE TẠI HỘI AN <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-da-nang')">Xe Hội An đi Đà Nẵng</a>
                            <a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-my-son')">Xe Hội An đi Mỹ Sơn</a>
                            <a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-ba-na')">Xe Hội An đi Bà Nà</a>
                            <a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-vinpearl')">Xe Hội An đi Vinpearl</a>
                            <a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-tam-ky')">Xe Hội An đi Tam Kỳ</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cac-tuyen-xe" onclick="filterRoutes('danang')" class="desktop-nav-link">
                            THUÊ XE TẠI ĐÀ NẴNG <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-hoi-an')">Xe Đà Nẵng đi Hội An</a>
                            <a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-my-son')">Xe Đà Nẵng đi Mỹ Sơn</a>
                            <a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-ba-na')">Xe Đà Nẵng đi Bà Nà</a>
                            <a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-vinpearl')">Xe Đà Nẵng đi Vinpearl</a>
                            <a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-tam-ky')">Xe Đà Nẵng đi Tam Kỳ</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#dat-xe-ngay" class="desktop-nav-link">ĐẶT XE TRỰC TUYẾN</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#van-phong-dai-dien" class="desktop-nav-link">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục nhanh gọn cho điện thoại (cuộn ngang mượt mà, không xuống dòng) -->
        <div class="lg:hidden bg-brand text-white border-t border-white/15">
            <div class="flex items-center gap-1 overflow-x-auto no-scrollbar px-2 py-1.5">
                <a href="#trang-chu" class="whitespace-nowrap text-[11px] font-bold uppercase px-2.5 py-1.5 rounded hover:bg-white/15">Trang chủ</a>
                <a href="#cac-tuyen-xe" onclick="filterRoutes('all')" class="whitespace-nowrap text-[11px] font-bold uppercase px-2.5 py-1.5 rounded hover:bg-white/15">Các tuyến xe</a>
                <a href="#cac-tuyen-xe" onclick="filterRoutes('hoian')" class="whitespace-nowrap text-[11px] font-bold uppercase px-2.5 py-1.5 rounded hover:bg-white/15">Thuê xe tại Hội An</a>
                <a href="#cac-tuyen-xe" onclick="filterRoutes('danang')" class="whitespace-nowrap text-[11px] font-bold uppercase px-2.5 py-1.5 rounded hover:bg-white/15">Thuê xe tại Đà Nẵng</a>
                <a href="#dat-xe-ngay" class="whitespace-nowrap text-[11px] font-bold uppercase px-2.5 py-1.5 rounded hover:bg-white/15">Đặt xe trực tuyến</a>
                <a href="#van-phong-dai-dien" class="whitespace-nowrap text-[11px] font-bold uppercase px-2.5 py-1.5 rounded hover:bg-white/15">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- =========================================================
         OFF-CANVAS MOBILE MENU (CHUẨN FLATSOME)
    ========================================================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-[70] hidden transition-opacity"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 h-full w-[82%] max-w-[320px] bg-white z-[80] shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 bg-brand text-white">
            <span class="font-bold text-sm uppercase tracking-wide">Danh Mục Website</span>
            <button id="mobile-menu-close" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-lg hover:bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto py-2">
            <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-3 text-sm font-bold text-slate-800 border-b border-slate-100 hover:bg-slate-50">TRANG CHỦ</a>
            <a href="#cac-tuyen-xe" onclick="filterRoutes('all'); closeMobileMenu();" class="block px-4 py-3 text-sm font-bold text-slate-800 border-b border-slate-100 hover:bg-slate-50">CÁC TUYẾN XE</a>

            <!-- Submenu Hội An -->
            <div class="border-b border-slate-100">
                <button type="button" onclick="toggleMobileSubmenu('sub-hoian', this)"
                        class="w-full flex items-center justify-between px-4 py-3 text-sm font-bold text-slate-800 hover:bg-slate-50">
                    <span>THUÊ XE TẠI HỘI AN</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div id="sub-hoian" class="hidden bg-slate-50 pl-6 pr-4 py-1 space-y-1">
                    <a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-da-nang'); closeMobileMenu();" class="block py-2 text-xs font-semibold text-slate-700 hover:text-brand">+ Xe Hội An đi Đà Nẵng</a>
                    <a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-my-son'); closeMobileMenu();" class="block py-2 text-xs font-semibold text-slate-700 hover:text-brand">+ Xe Hội An đi Mỹ Sơn</a>
                    <a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-ba-na'); closeMobileMenu();" class="block py-2 text-xs font-semibold text-slate-700 hover:text-brand">+ Xe Hội An đi Bà Nà</a>
                    <a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-vinpearl'); closeMobileMenu();" class="block py-2 text-xs font-semibold text-slate-700 hover:text-brand">+ Xe Hội An đi Vinpearl</a>
                    <a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-tam-ky'); closeMobileMenu();" class="block py-2 text-xs font-semibold text-slate-700 hover:text-brand">+ Xe Hội An đi Tam Kỳ</a>
                </div>
            </div>

            <!-- Submenu Đà Nẵng -->
            <div class="border-b border-slate-100">
                <button type="button" onclick="toggleMobileSubmenu('sub-danang', this)"
                        class="w-full flex items-center justify-between px-4 py-3 text-sm font-bold text-slate-800 hover:bg-slate-50">
                    <span>THUÊ XE TẠI ĐÀ NẴNG</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div id="sub-danang" class="hidden bg-slate-50 pl-6 pr-4 py-1 space-y-1">
                    <a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-hoi-an'); closeMobileMenu();" class="block py-2 text-xs font-semibold text-slate-700 hover:text-brand">+ Xe Đà Nẵng đi Hội An</a>
                    <a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-my-son'); closeMobileMenu();" class="block py-2 text-xs font-semibold text-slate-700 hover:text-brand">+ Xe Đà Nẵng đi Mỹ Sơn</a>
                    <a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-ba-na'); closeMobileMenu();" class="block py-2 text-xs font-semibold text-slate-700 hover:text-brand">+ Xe Đà Nẵng đi Bà Nà</a>
                    <a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-vinpearl'); closeMobileMenu();" class="block py-2 text-xs font-semibold text-slate-700 hover:text-brand">+ Xe Đà Nẵng đi Vinpearl</a>
                    <a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-tam-ky'); closeMobileMenu();" class="block py-2 text-xs font-semibold text-slate-700 hover:text-brand">+ Xe Đà Nẵng đi Tam Kỳ</a>
                </div>
            </div>

            <a href="#dat-xe-ngay" onclick="closeMobileMenu()" class="block px-4 py-3 text-sm font-bold text-slate-800 border-b border-slate-100 hover:bg-slate-50">ĐẶT XE TRỰC TUYẾN</a>
            <a href="#bai-viet" onclick="closeMobileMenu()" class="block px-4 py-3 text-sm font-bold text-slate-800 border-b border-slate-100 hover:bg-slate-50">BÀI VIẾT DU LỊCH</a>
            <a href="#bao-gia-nhanh" onclick="closeMobileMenu()" class="block px-4 py-3 text-sm font-bold text-slate-800 border-b border-slate-100 hover:bg-slate-50">YÊU CẦU BÁO GIÁ</a>
            <a href="#van-phong-dai-dien" onclick="closeMobileMenu()" class="block px-4 py-3 text-sm font-bold text-slate-800 border-b border-slate-100 hover:bg-slate-50">LIÊN HỆ</a>
        </div>
        <div class="p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
            <p class="font-bold text-brand">TIẾN DŨNG TRAVEL</p>
            <p><i class="fa-solid fa-phone mr-1.5 text-accent"></i> 0905 494 974</p>
            <p><i class="fa-solid fa-location-dot mr-1.5 text-accent"></i> Trần Hưng Đạo, Hội An, Đà Nẵng</p>
        </div>
    </aside>

    <!-- =========================================================
         NỘI DUNG TRANG CHỦ TỪ TRÊN XUỐNG DƯỚI (FLATSOME UXBUILDER)
    ========================================================== -->
    <main id="trang-chu" class="w-full">

        <!-- MỤC 1: ẢNH ĐẦU TRANG -->
        <section class="w-full pt-3 pb-2">
            <div class="td-container">
                <div class="w-full overflow-hidden rounded-xl border border-slate-200 shadow-sm bg-slate-100">
                    <img src="https://lh3.googleusercontent.com/d/18zSy-hQSwU2CYMpSru7My2nPPUM5WM_X"
                         data-drive-id="18zSy-hQSwU2CYMpSru7My2nPPUM5WM_X"
                         onerror="handleDriveImgError(this, 'Tiến Dũng Travel - Xe Du Lịch Hội An Đà Nẵng')"
                         alt="Tiến Dũng Travel - Dịch vụ xe du lịch Hội An Đà Nẵng"
                         class="w-full h-auto block">
                </div>
            </div>
        </section>

        <!-- MỤC 2: 2 BANNER TỰ TRƯỢT 3 GIÂY - FULL CHIỀU NGANG TRÊN MÁY TÍNH, HIỂN THỊ TRỌN VẸN ẢNH -->
        <section class="w-full py-3">
            <div class="w-full px-2.5 lg:px-0">
                <div id="hero-slider" class="relative w-full overflow-hidden rounded-xl lg:rounded-none border border-slate-200 lg:border-x-0 shadow-sm bg-slate-100">
                    <div id="banner-track" class="banner-slider-track">
                        <!-- Banner 1 -->
                        <div class="banner-slide">
                            <img src="https://lh3.googleusercontent.com/d/1lts5XOFM3Vtd2iHQWZMHekDKmw94h-BC"
                                 data-drive-id="1lts5XOFM3Vtd2iHQWZMHekDKmw94h-BC"
                                 onerror="handleDriveImgError(this, 'Banner 1 - Tiến Dũng Travel')"
                                 alt="Banner dịch vụ xe du lịch Tiến Dũng Travel 1"
                                 class="w-full h-auto block">
                        </div>
                        <!-- Banner 2 -->
                        <div class="banner-slide">
                            <img src="https://lh3.googleusercontent.com/d/1bpqTCfnIUVtjSfDssA9Ogk1Lh-qnaTpB"
                                 data-drive-id="1bpqTCfnIUVtjSfDssA9Ogk1Lh-qnaTpB"
                                 onerror="handleDriveImgError(this, 'Banner 2 - Tiến Dũng Travel')"
                                 alt="Banner dịch vụ xe du lịch Tiến Dũng Travel 2"
                                 class="w-full h-auto block">
                        </div>
                    </div>

                    <!-- Nút chuyển trái / phải -->
                    <button id="banner-prev" type="button" aria-label="Banner trước"
                            class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 w-8 h-8 sm:w-11 sm:h-11 rounded-full bg-black/45 hover:bg-black/70 text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-left text-xs sm:text-base"></i>
                    </button>
                    <button id="banner-next" type="button" aria-label="Banner tiếp theo"
                            class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 w-8 h-8 sm:w-11 sm:h-11 rounded-full bg-black/45 hover:bg-black/70 text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-right text-xs sm:text-base"></i>
                    </button>
                </div>

                <!-- Chấm chỉ báo slide đặt gọn bên dưới để không che chữ/nút trên ảnh banner -->
                <div class="flex items-center justify-center gap-2 mt-2.5">
                    <button type="button" onclick="goToSlide(0)" aria-label="Slide 1"
                            class="banner-dot w-6 h-2.5 rounded-full bg-brand transition-all"></button>
                    <button type="button" onclick="goToSlide(1)" aria-label="Slide 2"
                            class="banner-dot w-2.5 h-2.5 rounded-full bg-slate-300 transition-all"></button>
                </div>
            </div>

            <!-- Thanh giới thiệu 3 dòng xe đời mới giống web mẫu Flatsome -->
            <div class="td-container">
                <div class="grid grid-cols-1 md:grid-cols-3 gap-3 mt-4">
                    <div class="flex items-center gap-3.5 p-3.5 rounded-xl bg-slate-50 border border-slate-200">
                        <div class="w-11 h-11 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-car-side text-lg"></i>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-sm font-bold text-brand uppercase">SEDAN 4 - 5 CHỖ</h3>
                            <p class="text-xs text-slate-600 mt-0.5">Tối đa 4 khách: Kia Cerato, Toyota Vios, Elantra, Accent...</p>
                        </div>
                    </div>
                    <div class="flex items-center gap-3.5 p-3.5 rounded-xl bg-slate-50 border border-slate-200">
                        <div class="w-11 h-11 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-car text-lg"></i>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-sm font-bold text-brand uppercase">SUV 7 CHỖ</h3>
                            <p class="text-xs text-slate-600 mt-0.5">Tối đa 6 khách: Fortuner, Innova, Xpander, Carnival...</p>
                        </div>
                    </div>
                    <div class="flex items-center gap-3.5 p-3.5 rounded-xl bg-slate-50 border border-slate-200">
                        <div class="w-11 h-11 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-van-shuttle text-lg"></i>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-sm font-bold text-brand uppercase">VAN 16 CHỖ</h3>
                            <p class="text-xs text-slate-600 mt-0.5">Tối đa 15 khách: Ford Transit, Hyundai Solati đời mới...</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- MỤC 3: XE HỘI AN ĐI ĐÀ NẴNG (ĐÓN TẠI HỘI AN ĐI SÂN BAY, GA TÀU, KHÁCH SẠN TẠI ĐÀ NẴNG + NÚT GỌI NGAY & ĐẶT XE) -->
        <section class="w-full py-5 bg-slate-50 border-y border-slate-100">
            <div class="td-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="lg:col-span-6">
                        <img src="https://lh3.googleusercontent.com/d/1DiVQzrpVYGQ2-iGNAisbg1Omu1rpcxUx"
                             data-drive-id="1DiVQzrpVYGQ2-iGNAisbg1Omu1rpcxUx"
                             onerror="handleDriveImgError(this, 'Xe Hội An đi Đà Nẵng')"
                             alt="Xe Hội An đi Đà Nẵng - Tiến Dũng Travel"
                             class="w-full h-64 sm:h-80 lg:h-[360px] object-cover block">
                    </div>
                    <div class="lg:col-span-6 p-5 sm:p-8 flex flex-col justify-center">
                        <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand uppercase leading-snug">
                            XE HỘI AN ĐI ĐÀ NẴNG
                        </h2>
                        <p class="text-slate-600 text-sm sm:text-base mt-3 leading-relaxed">
                            Đón tại Hội An đi sân bay, ga tàu, khách sạn tại Đà Nẵng. Xe đời mới sạch sẽ, đưa đón tận nơi đúng giờ, phục vụ 24/7 không phát sinh chi phí.
                        </p>
                        <div class="mt-4 flex items-baseline gap-2">
                            <span class="text-sm text-slate-500 font-medium">Giá xe trọn gói chỉ từ:</span>
                            <span class="text-2xl sm:text-3xl font-extrabold text-accent">220.000 vnđ</span>
                        </div>
                        <div class="mt-5 flex flex-wrap gap-3">
                            <a href="tel:0905494974"
                               class="flex-1 sm:flex-none inline-flex items-center justify-center gap-2 px-6 py-3 rounded-lg bg-[#16a34a] hover:bg-[#15803d] text-white font-bold text-sm uppercase shadow-sm transition">
                                <i class="fa-solid fa-phone-volume"></i> GỌI NGAY
                            </a>
                            <button type="button" onclick="prefillBooking('Hội An', 'Sân bay / Khách sạn Đà Nẵng')"
                                    class="flex-1 sm:flex-none inline-flex items-center justify-center gap-2 px-6 py-3 rounded-lg bg-accent text-white font-bold text-sm uppercase shadow-sm transition">
                                <i class="fa-solid fa-calendar-check"></i> ĐẶT XE
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- MỤC 4: XE ĐÀ NẴNG ĐI BÀ NÀ -->
        <section class="w-full py-5">
            <div class="td-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="lg:col-span-6 p-5 sm:p-8 order-2 lg:order-1 flex flex-col justify-center">
                        <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand uppercase leading-snug">
                            XE ĐÀ NẴNG ĐI BÀ NÀ
                        </h2>
                        <p class="text-slate-600 text-sm sm:text-base mt-3 leading-relaxed">
                            Dịch vụ thuê xe riêng đón tại sân bay, ga tàu, khách sạn Đà Nẵng đi khu du lịch Bà Nà Hills 1 chiều hoặc 2 chiều. Tài xế vui vẻ, am hiểu đường xá, thời gian chờ linh hoạt theo lịch trình của Quý khách.
                        </p>
                        <div class="mt-4 flex items-baseline gap-2">
                            <span class="text-sm text-slate-500 font-medium">Giá xe trọn gói chỉ từ:</span>
                            <span class="text-2xl sm:text-3xl font-extrabold text-accent">300.000 vnđ</span>
                        </div>
                        <div class="mt-5 flex flex-wrap gap-3">
                            <a href="tel:0905494974"
                               class="flex-1 sm:flex-none inline-flex items-center justify-center gap-2 px-6 py-3 rounded-lg bg-[#16a34a] hover:bg-[#15803d] text-white font-bold text-sm uppercase shadow-sm transition">
                                <i class="fa-solid fa-phone-volume"></i> GỌI NGAY
                            </a>
                            <button type="button" onclick="prefillBooking('Đà Nẵng', 'Bà Nà Hills')"
                                    class="flex-1 sm:flex-none inline-flex items-center justify-center gap-2 px-6 py-3 rounded-lg bg-accent text-white font-bold text-sm uppercase shadow-sm transition">
                                <i class="fa-solid fa-calendar-check"></i> ĐẶT XE
                            </button>
                        </div>
                    </div>
                    <div class="lg:col-span-6 order-1 lg:order-2">
                        <img src="https://lh3.googleusercontent.com/d/1l4ZnbW-SRCAPYTGxsq4mT6Tac1ZF040Y"
                             data-drive-id="1l4ZnbW-SRCAPYTGxsq4mT6Tac1ZF040Y"
                             onerror="handleDriveImgError(this, 'Xe Đà Nẵng đi Bà Nà')"
                             alt="Xe Đà Nẵng đi Bà Nà - Tiến Dũng Travel"
                             class="w-full h-64 sm:h-80 lg:h-[360px] object-cover block">
                    </div>
                </div>
            </div>
        </section>

        <!-- MỤC 5: CÁC TUYẾN XE CHÍNH (10 TUYẾN - CHIA 2 CỘT TRÊN ĐIỆN THOẠI, KHÔNG NHÃN DÁN, TÊN KHÔNG TRÀN) -->
        <section id="cac-tuyen-xe" class="w-full py-8 bg-slate-50 border-t border-slate-200">
            <div class="td-container">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title">CÁC TUYẾN XE CHÍNH</h2>
                </div>

                <!-- Bộ lọc nhanh gọn giống Flatsome Tab -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-5">
                    <button type="button" data-filter="all" onclick="filterRoutes('all')"
                            class="route-filter-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-bold bg-brand text-white transition">
                        Tất cả tuyến xe (10)
                    </button>
                    <button type="button" data-filter="hoian" onclick="filterRoutes('hoian')"
                            class="route-filter-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-bold bg-white text-slate-700 border border-slate-200 hover:border-[#0b4f8a] transition">
                        Thuê xe tại Hội An (5)
                    </button>
                    <button type="button" data-filter="danang" onclick="filterRoutes('danang')"
                            class="route-filter-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-bold bg-white text-slate-700 border border-slate-200 hover:border-[#0b4f8a] transition">
                        Thuê xe tại Đà Nẵng (5)
                    </button>
                </div>

                <!-- Thông báo tìm kiếm nếu đang lọc bằng từ khóa -->
                <div id="search-status-bar" class="hidden mb-4 flex items-center justify-between bg-blue-50 border border-blue-200 text-brand px-4 py-2.5 rounded-lg text-sm">
                    <span id="search-status-text"></span>
                    <button type="button" onclick="resetSearch()" class="font-bold underline ml-3">Xem tất cả</button>
                </div>

                <!-- Lưới 10 tuyến xe chính (2 cột trên điện thoại, 3-5 cột trên tablet/máy tính) -->
                <div id="routes-container" class="route-grid">
                    <!-- Được render tự động từ dữ liệu 10 tuyến xe chính -->
                </div>
            </div>
        </section>

        <!-- MỤC 6: ĐẶT XE NGAY (FORM ĐẶT XE TRỰC TUYẾN ĐẦY ĐỦ TRƯỜNG THEO YÊU CẦU) -->
        <section id="dat-xe-ngay" class="w-full py-10 bg-white border-t border-slate-200">
            <div class="td-container">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title">ĐẶT XE NGAY</h2>
                </div>
                <p class="text-center text-sm text-slate-600 max-w-2xl mx-auto mb-6">
                    Điền thông tin chuyến đi của Quý khách bên dưới. Tổng đài <strong>Tiến Dũng Travel</strong> sẽ liên hệ xác nhận trong vòng 5 phút.
                </p>

                <div class="max-w-4xl mx-auto bg-slate-50 border border-slate-200 rounded-2xl p-4 sm:p-7 shadow-sm">
                    <form id="booking-form" class="space-y-4">
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                            <div>
                                <label for="bk-name" class="block text-xs font-bold uppercase text-slate-700 mb-1.5">Tên của bạn <span class="text-red-500">*</span></label>
                                <input id="bk-name" type="text" required placeholder="Nhập họ và tên..."
                                       class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                            </div>
                            <div>
                                <label for="bk-phone" class="block text-xs font-bold uppercase text-slate-700 mb-1.5">Số điện thoại <span class="text-red-500">*</span></label>
                                <input id="bk-phone" type="tel" required placeholder="Ví dụ: 0905 494 974"
                                       class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                            </div>
                            <div>
                                <label for="bk-email" class="block text-xs font-bold uppercase text-slate-700 mb-1.5">Email của bạn (nếu có)</label>
                                <input id="bk-email" type="email" placeholder="example@gmail.com"
                                       class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div>
                                <label for="bk-pickup" class="block text-xs font-bold uppercase text-slate-700 mb-1.5">Nơi cần đón <span class="text-red-500">*</span></label>
                                <input id="bk-pickup" type="text" required placeholder="Ví dụ: sân bay Đà Nẵng"
                                       class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                            </div>
                            <div>
                                <label for="bk-dropoff" class="block text-xs font-bold uppercase text-slate-700 mb-1.5">Nơi cần đến <span class="text-red-500">*</span></label>
                                <input id="bk-dropoff" type="text" required placeholder="Ví dụ: Hội An"
                                       class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 md:grid-cols-12 gap-4">
                            <!-- Chọn loại xe: 4 chỗ, 7 chỗ, 16 chỗ -->
                            <div class="md:col-span-4">
                                <label for="bk-car-type" class="block text-xs font-bold uppercase text-slate-700 mb-1.5">Chọn loại xe</label>
                                <select id="bk-car-type"
                                        class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                                    <option value="4 chỗ">Xe 4 chỗ (Sedan)</option>
                                    <option value="7 chỗ">Xe 7 chỗ (SUV / MPV)</option>
                                    <option value="16 chỗ">Xe 16 chỗ (Van Du Lịch)</option>
                                </select>
                            </div>

                            <!-- Ngày -->
                            <div class="md:col-span-4">
                                <label for="bk-date" class="block text-xs font-bold uppercase text-slate-700 mb-1.5">Ngày đón <span class="text-red-500">*</span></label>
                                <input id="bk-date" type="date" required
                                       class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                            </div>

                            <!-- Giờ & Phút -->
                            <div class="md:col-span-2">
                                <label for="bk-hour" class="block text-xs font-bold uppercase text-slate-700 mb-1.5">Giờ</label>
                                <select id="bk-hour"
                                        class="w-full px-3 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                                </select>
                            </div>
                            <div class="md:col-span-2">
                                <label for="bk-minute" class="block text-xs font-bold uppercase text-slate-700 mb-1.5">Phút</label>
                                <select id="bk-minute"
                                        class="w-full px-3 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                                </select>
                            </div>
                        </div>

                        <div>
                            <label for="bk-note" class="block text-xs font-bold uppercase text-slate-700 mb-1.5">Nội dung</label>
                            <textarea id="bk-note" rows="3" placeholder="Mã chuyến bay, số lượng hành khách, yêu cầu ghế trẻ em hoặc ghi chú thêm..."
                                      class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]"></textarea>
                        </div>

                        <div class="flex flex-col sm:flex-row items-center justify-between gap-3 pt-1">
                            <p class="text-xs text-slate-500">
                                <i class="fa-solid fa-shield-halved text-brand mr-1"></i>
                                Thông tin của Quý khách được bảo mật tuyệt đối theo chính sách của Tiến Dũng Travel.
                            </p>
                            <button type="submit"
                                    class="w-full sm:w-auto px-8 py-3 rounded-lg bg-accent text-white font-extrabold text-sm uppercase tracking-wide shadow-md transition">
                                <i class="fa-solid fa-paper-plane mr-2"></i>Đặt xe ngay
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </section>

        <!-- MỤC 7: 10 NĂM KINH NGHIỆM -->
        <section class="w-full py-10 bg-slate-50 border-t border-slate-200">
            <div class="td-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="lg:col-span-6">
                        <img src="https://lh3.googleusercontent.com/d/1jM_wqqPOiN9Rzu3pZG_uQPSnup74fcsh"
                             data-drive-id="1jM_wqqPOiN9Rzu3pZG_uQPSnup74fcsh"
                             onerror="handleDriveImgError(this, '10 Năm Kinh Nghiệm - Tiến Dũng Travel')"
                             alt="10 năm kinh nghiệm - Tiến Dũng Travel"
                             class="w-full h-64 sm:h-80 lg:h-[380px] object-cover block">
                    </div>
                    <div class="lg:col-span-6 p-5 sm:p-8">
                        <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand uppercase">
                            10 NĂM KINH NGHIỆM
                        </h2>
                        <div class="w-14 h-1 bg-accent rounded-full my-3"></div>
                        <p class="text-sm text-slate-600 mb-4 leading-relaxed">
                            <strong>CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL</strong> tự hào là đơn vị vận tải hành khách du lịch hàng đầu tại Hội An và Đà Nẵng, mang đến sự an tâm trên từng cây số:
                        </p>
                        <ul class="space-y-3 text-sm text-slate-700">
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-accent mt-1 shrink-0"></i>
                                <span>Xe đời mới, chất lượng cao, luôn sạch sẽ – Giá rẻ nhất tại Hội An và Đà Nẵng.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-accent mt-1 shrink-0"></i>
                                <span>Đội ngũ lái xe lịch sự, thân thiện, nhiều năm kinh nghiệm – Luôn đúng nơi, đúng hẹn.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-accent mt-1 shrink-0"></i>
                                <span>Phục vụ liên tục 24/7, kể cả các ngày Lễ, Tết và đón chuyến bay đêm.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-accent mt-1 shrink-0"></i>
                                <span>Chấp nhận thanh toán linh hoạt bằng tiền mặt, chuyển khoản ngân hàng và thẻ tín dụng.</span>
                            </li>
                        </ul>
                        <div class="mt-6">
                            <a href="tel:0905494974"
                               class="inline-flex items-center gap-2 px-6 py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-sm font-bold transition">
                                <i class="fa-solid fa-headset"></i> Tư vấn miễn phí: 0905 494 974
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- MỤC 8: DỊCH VỤ XE -->
        <section id="dich-vu-xe" class="w-full py-10 bg-white border-t border-slate-200">
            <div class="td-container">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title">DỊCH VỤ XE</h2>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
                    <div class="p-5 rounded-xl bg-slate-50 border border-slate-200 hover:border-[#0b4f8a] transition">
                        <div class="flex items-center gap-3 mb-2">
                            <span class="w-10 h-10 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-plane-arrival"></i>
                            </span>
                            <h3 class="font-bold text-sm sm:text-base text-brand">Xe Hội An đi Đà Nẵng / Xe Đà Nẵng đi Hội An</h3>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            Đưa đón sân bay Đà Nẵng, ga tàu, khách sạn trung tâm về phố cổ Hội An và ngược lại. Giá trọn gói chỉ từ 220.000 vnđ.
                        </p>
                    </div>

                    <div class="p-5 rounded-xl bg-slate-50 border border-slate-200 hover:border-[#0b4f8a] transition">
                        <div class="flex items-center gap-3 mb-2">
                            <span class="w-10 h-10 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-landmark"></i>
                            </span>
                            <h3 class="font-bold text-sm sm:text-base text-brand">Xe Hội An, Đà Nẵng đi Thánh Địa Mỹ Sơn</h3>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            Xe riêng đưa đón 2 chiều tham quan di sản văn hóa thế giới Thánh Địa Mỹ Sơn, thời gian chờ linh hoạt 2-3 giờ.
                        </p>
                    </div>

                    <div class="p-5 rounded-xl bg-slate-50 border border-slate-200 hover:border-[#0b4f8a] transition">
                        <div class="flex items-center gap-3 mb-2">
                            <span class="w-10 h-10 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-mountain-sun"></i>
                            </span>
                            <h3 class="font-bold text-sm sm:text-base text-brand">Xe Hội An, Đà Nẵng đi Bà Nà Hill / Núi Thần Tài</h3>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            Phục vụ xe 4-7-16 chỗ đi Bà Nà Hills Cầu Vàng, Công viên suối khoáng nóng Núi Thần Tài 1 chiều hoặc trọn gói ngày.
                        </p>
                    </div>

                    <div class="p-5 rounded-xl bg-slate-50 border border-slate-200 hover:border-[#0b4f8a] transition">
                        <div class="flex items-center gap-3 mb-2">
                            <span class="w-10 h-10 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-ferris-wheel"></i>
                            </span>
                            <h3 class="font-bold text-sm sm:text-base text-brand">Xe Hội An, Đà Nẵng đi Vinpearl Nam Hội An</h3>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            Đưa đón tận cổng VinWonders & River Safari Nam Hội An với mức giá cực ưu đãi chỉ từ 200.000 vnđ từ Hội An.
                        </p>
                    </div>

                    <div class="p-5 rounded-xl bg-slate-50 border border-slate-200 hover:border-[#0b4f8a] transition">
                        <div class="flex items-center gap-3 mb-2">
                            <span class="w-10 h-10 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-map-location-dot"></i>
                            </span>
                            <h3 class="font-bold text-sm sm:text-base text-brand">Xe Hội An, Đà Nẵng đi Huế / Huế City Tour</h3>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            Xe du lịch qua đèo Hải Vân, Vịnh Lăng Cô, Đầm Lập An đi cố đô Huế. Hỗ trợ dừng chụp ảnh miễn phí dọc đường.
                        </p>
                    </div>

                    <div class="p-5 rounded-xl bg-slate-50 border border-slate-200 hover:border-[#0b4f8a] transition">
                        <div class="flex items-center gap-3 mb-2">
                            <span class="w-10 h-10 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-road"></i>
                            </span>
                            <h3 class="font-bold text-sm sm:text-base text-brand">Xe Hội An, Đà Nẵng đi Tam Kỳ, Quảng Ngãi</h3>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            Đưa đón công tác, về quê, đi sân bay Chu Lai, cảng Sa Kỳ đi Lý Sơn với dòng xe rộng rãi, điều hòa mát lạnh.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ -->
        <section id="bao-gia-nhanh" class="w-full py-10 bg-brand text-white">
            <div class="td-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-5 space-y-3">
                        <h2 class="text-2xl sm:text-3xl font-extrabold uppercase leading-tight">
                            YÊU CẦU &amp; BÁO GIÁ NHANH
                        </h2>
                        <div class="w-14 h-1 bg-accent rounded-full"></div>
                        <p class="text-sm text-blue-100 leading-relaxed">
                            Quý khách cần thuê xe hợp đồng nhiều ngày, tour gia đình, xe đưa đón đoàn công ty hoặc lịch trình riêng? Hãy để lại yêu cầu để nhận báo giá trọn gói tốt nhất từ Tiến Dũng Travel.
                        </p>
                        <div class="pt-2 space-y-2 text-sm">
                            <p class="flex items-center gap-2"><i class="fa-solid fa-check text-amber-400"></i> Báo giá minh bạch, không phí ẩn</p>
                            <p class="flex items-center gap-2"><i class="fa-solid fa-check text-amber-400"></i> Xuất hóa đơn VAT công ty đầy đủ (MST: 4001344113)</p>
                            <p class="flex items-center gap-2"><i class="fa-solid fa-check text-amber-400"></i> Hỗ trợ tư vấn 24/7 qua Hotline &amp; Zalo: <strong>0905 494 974</strong></p>
                        </div>
                    </div>

                    <div class="lg:col-span-7 bg-white text-slate-800 rounded-2xl p-5 sm:p-6 shadow-lg">
                        <form id="quote-form" class="space-y-3.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qt-name" class="block text-xs font-bold uppercase text-slate-700 mb-1">Họ tên / Tên đơn vị <span class="text-red-500">*</span></label>
                                    <input id="qt-name" type="text" required placeholder="Nhập tên của bạn..."
                                           class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                                </div>
                                <div>
                                    <label for="qt-phone" class="block text-xs font-bold uppercase text-slate-700 mb-1">Số điện thoại / Zalo <span class="text-red-500">*</span></label>
                                    <input id="qt-phone" type="tel" required placeholder="Nhập số điện thoại nhận báo giá..."
                                           class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qt-service" class="block text-xs font-bold uppercase text-slate-700 mb-1">Loại dịch vụ yêu cầu</label>
                                    <select id="qt-service"
                                            class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                                        <option value="Đưa đón sân bay / 1 chiều">Đưa đón sân bay / 1 chiều</option>
                                        <option value="Thuê xe 2 chiều trong ngày">Thuê xe 2 chiều trong ngày</option>
                                        <option value="Tour trọn gói Đà Nẵng - Hội An - Huế">Tour trọn gói Đà Nẵng - Hội An - Huế</option>
                                        <option value="Thuê xe hợp đồng công ty / dài ngày">Thuê xe hợp đồng công ty / dài ngày</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="qt-seats" class="block text-xs font-bold uppercase text-slate-700 mb-1">Dòng xe &amp; số khách</label>
                                    <select id="qt-seats"
                                            class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]">
                                        <option value="Xe 4 chỗ (1-4 khách)">Xe 4 chỗ (1 - 4 khách)</option>
                                        <option value="Xe 7 chỗ (5-6 khách)">Xe 7 chỗ (5 - 6 khách)</option>
                                        <option value="Xe 16 chỗ (7-15 khách)">Xe 16 chỗ (7 - 15 khách)</option>
                                        <option value="Nhiều xe / Đoàn lớn">Nhiều xe / Đoàn lớn</option>
                                    </select>
                                </div>
                            </div>

                            <div>
                                <label for="qt-detail" class="block text-xs font-bold uppercase text-slate-700 mb-1">Lịch trình dự kiến &amp; yêu cầu báo giá</label>
                                <textarea id="qt-detail" rows="2" placeholder="Ví dụ: Cần báo giá xe 7 chỗ đi Hội An - Bà Nà - Sân bay Đà Nẵng ngày 15/12..."
                                          class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b4f8a]"></textarea>
                            </div>

                            <button type="submit"
                                    class="w-full py-3 rounded-lg bg-accent text-white font-extrabold text-sm uppercase tracking-wide shadow transition">
                                <i class="fa-solid fa-file-invoice-dollar mr-2"></i>Gửi yêu cầu nhận báo giá ngay
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- DANH MỤC CÁC BÀI VIẾT TRANG CHỦ -->
        <section id="bai-viet" class="w-full py-10 bg-slate-50 border-t border-slate-200">
            <div class="td-container">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title">BÀI VIẾT &amp; CẨM NANG DU LỊCH</h2>
                </div>

                <div id="articles-container" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                    <!-- Render tự động các bài viết du lịch hữu ích -->
                </div>
            </div>
        </section>

        <!-- MỤC 9: VĂN PHÒNG ĐẠI DIỆN, GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ -->
        <section id="van-phong-dai-dien" class="w-full py-10 bg-white border-t border-slate-200">
            <div class="td-container">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title">VĂN PHÒNG ĐẠI DIỆN &amp; FANPAGE</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
                    <!-- Cột 1: Thông tin văn phòng đại diện -->
                    <div class="lg:col-span-4 bg-slate-50 border border-slate-200 rounded-xl p-5 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center gap-3 mb-4 pb-3 border-b border-slate-200">
                                <img src="https://lh3.googleusercontent.com/d/1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv"
                                     data-drive-id="1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv"
                                     onerror="handleDriveImgError(this, 'Tiến Dũng Travel')"
                                     alt="Logo Tiến Dũng Travel"
                                     class="h-11 w-auto object-contain rounded">
                                <div class="min-w-0">
                                    <h3 class="font-extrabold text-sm text-brand leading-snug">CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL</h3>
                                    <p class="text-xs text-slate-500">MST: 4001344113</p>
                                </div>
                            </div>
                            <ul class="space-y-3 text-sm text-slate-700">
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-location-dot text-accent mt-1 w-4 text-center shrink-0"></i>
                                    <span><strong>Địa chỉ:</strong> Trần Hưng Đạo, Hội An, Đà Nẵng</span>
                                </li>
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-phone text-accent mt-1 w-4 text-center shrink-0"></i>
                                    <span><strong>Hotline 24/7:</strong> <a href="tel:0905494974" class="font-bold text-brand hover:underline">0905 494 974</a></span>
                                </li>
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-globe text-accent mt-1 w-4 text-center shrink-0"></i>
                                    <span><strong>Website:</strong> <a href="https://tiendungtravel.com" class="font-semibold text-brand hover:underline">tiendungtravel.com</a></span>
                                </li>
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-clock text-accent mt-1 w-4 text-center shrink-0"></i>
                                    <span><strong>Thời gian phục vụ:</strong> 24/7 (Kể cả Lễ, Tết)</span>
                                </li>
                            </ul>
                        </div>

                        <div class="mt-5 pt-4 border-t border-slate-200 flex flex-wrap gap-2">
                            <a href="tel:0905494974" class="flex-1 text-center py-2.5 px-3 rounded-lg bg-[#16a34a] text-white text-xs font-bold hover:opacity-90">
                                <i class="fa-solid fa-phone mr-1"></i> Gọi 0905 494 974
                            </a>
                            <a href="https://zalo.me/0905494974" target="_blank" rel="noopener noreferrer"
                               class="flex-1 text-center py-2.5 px-3 rounded-lg bg-[#0068ff] text-white text-xs font-bold hover:opacity-90">
                                <i class="fa-solid fa-comment-dots mr-1"></i> Nhắn Zalo
                            </a>
                        </div>
                    </div>

                    <!-- Cột 2: Bản đồ Google Map đưa ra ngoài trang chủ -->
                    <div class="lg:col-span-4 bg-slate-50 border border-slate-200 rounded-xl overflow-hidden flex flex-col">
                        <div class="px-4 py-2.5 bg-brand text-white text-xs font-bold uppercase flex items-center justify-between">
                            <span><i class="fa-solid fa-map-location-dot mr-1.5"></i>Bản đồ Google Map</span>
                            <a href="https://maps.google.com/?q=Tr%E1%BA%A7n+H%C6%B0ng+%C4%90%E1%BA%A1o,+H%E1%BB%99i+An" target="_blank" rel="noopener noreferrer"
                               class="underline text-[11px] font-medium text-blue-100 hover:text-white">Chỉ đường</a>
                        </div>
                        <div class="flex-1 min-h-[270px] w-full bg-slate-200">
                            <iframe title="Bản đồ Văn phòng Tiến Dũng Travel - Trần Hưng Đạo, Hội An"
                                    src="https://maps.google.com/maps?q=Tr%E1%BA%A7n+H%C6%B0ng+%C4%90%E1%BA%A1o,+H%E1%BB%99i+An&t=&z=15&ie=UTF8&iwloc=&output=embed"
                                    class="w-full h-full min-h-[270px] border-0 block"
                                    loading="lazy"
                                    referrerpolicy="no-referrer-when-downgrade"></iframe>
                        </div>
                    </div>

                    <!-- Cột 3: Fanpage Facebook chính thức đưa ra ngoài trang chủ -->
                    <div class="lg:col-span-4 bg-slate-50 border border-slate-200 rounded-xl overflow-hidden flex flex-col">
                        <div class="px-4 py-2.5 bg-[#1877f2] text-white text-xs font-bold uppercase flex items-center justify-between">
                            <span><i class="fa-brands fa-facebook mr-1.5"></i>Fanpage Tiến Dũng Travel</span>
                            <a href="https://www.facebook.com/profile.php?id=100087913218298" target="_blank" rel="noopener noreferrer"
                               class="underline text-[11px] font-medium text-blue-100 hover:text-white">Mở Facebook</a>
                        </div>
                        <div class="p-3 flex-1 flex flex-col justify-between gap-3">
                            <!-- Khung nhúng Fanpage Facebook chuẩn -->
                            <div class="w-full overflow-hidden rounded-lg bg-white border border-slate-200">
                                <iframe title="Fanpage Facebook Tiến Dũng Travel"
                                        src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100087913218298&tabs=timeline&width=340&height=210&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                        class="w-full h-[210px] border-0 block"
                                        scrolling="no"
                                        frameborder="0"
                                        allowfullscreen="true"
                                        allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"></iframe>
                            </div>
                            <!-- Thẻ liên kết trực tiếp Fanpage (đảm bảo luôn hiển thị rõ ràng trên mọi trình duyệt) -->
                            <a href="https://www.facebook.com/profile.php?id=100087913218298" target="_blank" rel="noopener noreferrer"
                               class="flex items-center justify-between p-2.5 rounded-lg bg-white border border-slate-200 hover:border-[#1877f2] transition">
                                <div class="flex items-center gap-2.5 min-w-0">
                                    <span class="w-9 h-9 rounded-full bg-[#1877f2] text-white flex items-center justify-center shrink-0">
                                        <i class="fa-brands fa-facebook-f"></i>
                                    </span>
                                    <div class="min-w-0">
                                        <p class="text-xs font-bold text-slate-800 truncate">Tiến Dũng Travel - Xe Hội An Đà Nẵng</p>
                                        <p class="text-[11px] text-slate-500 truncate">Theo dõi ưu đãi &amp; hình ảnh xe mới nhất</p>
                                    </div>
                                </div>
                                <span class="px-2.5 py-1 rounded bg-[#1877f2] text-white text-[11px] font-bold shrink-0">Truy cập</span>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME
    ========================================================== -->
    <footer class="w-full bg-brand-dark text-blue-100 pt-10 pb-6 mt-4">
        <div class="td-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-8 border-b border-white/15">
                <!-- Cột 1: Giới thiệu công ty -->
                <div>
                    <h4 class="text-white font-extrabold text-sm uppercase mb-3">TIẾN DŨNG TRAVEL</h4>
                    <p class="text-xs leading-relaxed text-blue-100/90 mb-3">
                        CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL chuyên cung cấp dịch vụ thuê xe du lịch 4 chỗ, 7 chỗ, 16 chỗ đời mới tại Hội An và Đà Nẵng với giá trọn gói tốt nhất.
                    </p>
                    <p class="text-xs"><i class="fa-solid fa-location-dot text-amber-400 mr-1.5"></i>Trần Hưng Đạo, Hội An, Đà Nẵng</p>
                    <p class="text-xs mt-1.5"><i class="fa-solid fa-phone text-amber-400 mr-1.5"></i>Hotline: <a href="tel:0905494974" class="text-white font-bold">0905 494 974</a></p>
                    <p class="text-xs mt-1.5"><i class="fa-solid fa-globe text-amber-400 mr-1.5"></i>Website: tiendungtravel.com</p>
                </div>

                <!-- Cột 2: Thuê xe tại Hội An -->
                <div>
                    <h4 class="text-white font-extrabold text-sm uppercase mb-3">THUÊ XE TẠI HỘI AN</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-da-nang')" class="hover:text-amber-300 transition">Xe Hội An đi Đà Nẵng</a></li>
                        <li><a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-my-son')" class="hover:text-amber-300 transition">Xe Hội An đi Mỹ Sơn</a></li>
                        <li><a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-ba-na')" class="hover:text-amber-300 transition">Xe Hội An đi Bà Nà</a></li>
                        <li><a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-vinpearl')" class="hover:text-amber-300 transition">Xe Hội An đi Vinpearl</a></li>
                        <li><a href="#cac-tuyen-xe" onclick="openRouteBySlug('hoi-an-tam-ky')" class="hover:text-amber-300 transition">Xe Hội An đi Tam Kỳ</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Thuê xe tại Đà Nẵng -->
                <div>
                    <h4 class="text-white font-extrabold text-sm uppercase mb-3">THUÊ XE TẠI ĐÀ NẴNG</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-hoi-an')" class="hover:text-amber-300 transition">Xe Đà Nẵng đi Hội An</a></li>
                        <li><a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-my-son')" class="hover:text-amber-300 transition">Xe Đà Nẵng đi Mỹ Sơn</a></li>
                        <li><a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-ba-na')" class="hover:text-amber-300 transition">Xe Đà Nẵng đi Bà Nà</a></li>
                        <li><a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-vinpearl')" class="hover:text-amber-300 transition">Xe Đà Nẵng đi Vinpearl</a></li>
                        <li><a href="#cac-tuyen-xe" onclick="openRouteBySlug('da-nang-tam-ky')" class="hover:text-amber-300 transition">Xe Đà Nẵng đi Tam Kỳ</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Liên kết nhanh -->
                <div>
                    <h4 class="text-white font-extrabold text-sm uppercase mb-3">HỖ TRỢ KHÁCH HÀNG</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#dat-xe-ngay" class="hover:text-amber-300 transition">Đặt xe trực tuyến</a></li>
                        <li><a href="#bao-gia-nhanh" class="hover:text-amber-300 transition">Yêu cầu &amp; Báo giá nhanh</a></li>
                        <li><a href="#bai-viet" class="hover:text-amber-300 transition">Cẩm nang du lịch</a></li>
                        <li><a href="#van-phong-dai-dien" class="hover:text-amber-300 transition">Văn phòng đại diện &amp; Bản đồ</a></li>
                        <li><a href="https://www.facebook.com/profile.php?id=100087913218298" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300 transition">Fanpage Tiến Dũng Travel</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-blue-200/80 text-center sm:text-left">
                <p>Copyright 2026 © <strong>CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL</strong> (tiendungtravel.com)</p>
                <p>Hotline 24/7: <a href="tel:0905494974" class="text-white font-bold">0905.494.974</a></p>
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
         Tương thích tối ưu cả trên máy tính và điện thoại
    ========================================================== -->
    <!-- Phiên bản Máy Tính / Tablet: Nổi bật góc dưới bên phải -->
    <div class="hidden md:flex fixed bottom-6 right-5 z-50 flex-col gap-3 items-end">
        <a href="https://www.facebook.com/profile.php?id=100087913218298" target="_blank" rel="noopener noreferrer"
           class="group flex items-center gap-2.5 bg-[#1877f2] hover:bg-[#145dbf] text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition">
            <i class="fa-brands fa-facebook-f text-base w-5 text-center"></i>
            <span class="text-xs font-bold uppercase tracking-wide">Facebook</span>
        </a>
        <a href="https://zalo.me/0905494974" target="_blank" rel="noopener noreferrer"
           class="group flex items-center gap-2.5 bg-[#0068ff] hover:bg-[#0052cc] text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition">
            <span class="font-extrabold text-xs bg-white text-[#0068ff] rounded-full w-6 h-6 flex items-center justify-center">Zalo</span>
            <span class="text-xs font-bold uppercase tracking-wide">Chat Zalo</span>
        </a>
        <a href="tel:0905494974"
           class="pulse-hotline flex items-center gap-2.5 bg-[#16a34a] hover:bg-[#15803d] text-white pl-3.5 pr-4 py-3 rounded-full shadow-xl transition">
            <i class="fa-solid fa-phone-volume text-base w-5 text-center"></i>
            <span class="text-sm font-extrabold">0905.494.974</span>
        </a>
    </div>

    <!-- Phiên bản Điện Thoại: Thanh liên hệ cố định dưới đáy màn hình, dễ bấm bằng ngón tay -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 shadow-[0_-4px_14px_rgba(0,0,0,0.1)] grid grid-cols-3 gap-1.5 p-2">
        <a href="tel:0905494974"
           class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#16a34a] text-white font-bold text-xs shadow-sm">
            <i class="fa-solid fa-phone-volume"></i>
            <span>Hotline</span>
        </a>
        <a href="https://zalo.me/0905494974" target="_blank" rel="noopener noreferrer"
           class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#0068ff] text-white font-bold text-xs shadow-sm">
            <i class="fa-solid fa-comment-dots"></i>
            <span>Zalo</span>
        </a>
        <a href="https://www.facebook.com/profile.php?id=100087913218298" target="_blank" rel="noopener noreferrer"
           class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#1877f2] text-white font-bold text-xs shadow-sm">
            <i class="fa-brands fa-facebook-f"></i>
            <span>Facebook</span>
        </a>
    </div>

    <!-- =========================================================
         MODAL CHI TIẾT TUYẾN XE (KHI BẤM "XEM CHI TIẾT")
    ========================================================== -->
    <div id="route-modal" class="fixed inset-0 z-[90] hidden items-center justify-center p-3 sm:p-5 bg-black/60">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200">
            <div class="flex items-center justify-between px-5 py-3.5 bg-brand text-white sticky top-0 z-10">
                <h3 id="modal-route-title" class="font-extrabold text-sm sm:text-base uppercase pr-3">Chi tiết tuyến xe</h3>
                <button type="button" onclick="closeRouteModal()" aria-label="Đóng"
                        class="w-8 h-8 rounded-full hover:bg-white/20 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>
            <div class="p-4 sm:p-6 space-y-4">
                <img id="modal-route-img" src="" alt="" class="w-full h-52 sm:h-64 object-cover rounded-xl border border-slate-200">
                <div class="flex flex-wrap items-center justify-between gap-2">
                    <span id="modal-route-cat" class="text-xs font-bold uppercase text-brand bg-blue-50 px-3 py-1 rounded-full"></span>
                    <span id="modal-route-price" class="text-lg sm:text-xl font-extrabold text-accent"></span>
                </div>
                <p id="modal-route-desc" class="text-sm text-slate-600 leading-relaxed"></p>

                <!-- Bảng giá tham khảo 4 - 7 - 16 chỗ -->
                <div class="bg-slate-50 rounded-xl border border-slate-200 p-3.5">
                    <h4 class="text-xs font-bold uppercase text-brand mb-2.5">Bảng giá trọn gói theo loại xe</h4>
                    <div id="modal-price-table" class="grid grid-cols-3 gap-2 text-center"></div>
                </div>

                <div class="text-xs text-slate-600 space-y-1">
                    <p><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Đã bao gồm xăng dầu, phí cầu đường, phí sân bay.</p>
                    <p><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Xe riêng đời mới, không ghép khách, tài xế đón tận nơi.</p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 pt-2">
                    <a href="tel:0905494974"
                       class="py-2.5 px-4 rounded-lg bg-[#16a34a] text-white font-bold text-xs sm:text-sm text-center hover:opacity-90">
                        <i class="fa-solid fa-phone mr-1.5"></i>0905.494.974
                    </a>
                    <button id="modal-add-cart-btn" type="button"
                            class="py-2.5 px-4 rounded-lg bg-brand text-white font-bold text-xs sm:text-sm hover:opacity-90">
                        <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ
                    </button>
                    <button id="modal-book-now-btn" type="button"
                            class="py-2.5 px-4 rounded-lg bg-accent text-white font-bold text-xs sm:text-sm hover:opacity-90">
                        <i class="fa-solid fa-calendar-check mr-1.5"></i>Đặt tuyến này
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- =========================================================
         MODAL ĐỌC BÀI VIẾT TRANG CHỦ
    ========================================================== -->
    <div id="article-modal" class="fixed inset-0 z-[90] hidden items-center justify-center p-3 sm:p-5 bg-black/60">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl border border-slate-200">
            <div class="flex items-center justify-between px-5 py-3.5 bg-brand text-white sticky top-0 z-10">
                <h3 id="modal-article-title" class="font-bold text-sm sm:text-base pr-3">Bài viết</h3>
                <button type="button" onclick="closeArticleModal()" aria-label="Đóng"
                        class="w-8 h-8 rounded-full hover:bg-white/20 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>
            <div class="p-5 space-y-4">
                <img id="modal-article-img" src="" alt="" class="w-full h-52 sm:h-64 object-cover rounded-xl">
                <div id="modal-article-content" class="text-sm text-slate-700 leading-relaxed space-y-3"></div>
                <div class="pt-3 border-t border-slate-200 flex flex-wrap gap-2 justify-end">
                    <a href="tel:0905494974" class="px-4 py-2 rounded-lg bg-[#16a34a] text-white text-xs font-bold">Gọi tư vấn: 0905.494.974</a>
                    <button type="button" onclick="closeArticleModal(); document.getElementById('dat-xe-ngay').scrollIntoView({behavior:'smooth'});"
                            class="px-4 py-2 rounded-lg bg-accent text-white text-xs font-bold">Đặt xe ngay</button>
                </div>
            </div>
        </div>
    </div>

    <!-- =========================================================
         NGĂN KÉO GIỎ HÀNG (GIỎ CHUYẾN XE - CHUẨN FLATSOME)
    ========================================================== -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-[85] hidden"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 h-full w-[88%] max-w-[360px] bg-white z-[95] shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand text-white">
            <h3 class="font-bold text-sm uppercase"><i class="fa-solid fa-cart-shopping mr-2"></i>Giỏ đặt xe của bạn</h3>
            <button id="cart-close-btn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-lg hover:bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>
        <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Danh sách chuyến xe đã thêm -->
        </div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-slate-600">Tạm tính (từ):</span>
                <span id="cart-total-price" class="font-extrabold text-lg text-accent">0 vnđ</span>
            </div>
            <button type="button" onclick="checkoutFromCart()"
                    class="w-full py-2.5 rounded-lg bg-accent text-white font-bold text-sm uppercase shadow transition">
                Điền nhanh vào form đặt xe
            </button>
        </div>
    </aside>

    <!-- =========================================================
         HỘP THÔNG BÁO TÙY CHỈNH (THAY THẾ HOÀN TOÀN ALERT)
    ========================================================== -->
    <div id="notice-modal" class="fixed inset-0 z-[100] hidden items-center justify-center p-4 bg-black/55">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl text-center space-y-4 border border-slate-200">
            <div class="w-14 h-14 mx-auto rounded-full bg-green-100 text-green-600 flex items-center justify-center">
                <i class="fa-solid fa-circle-check text-3xl"></i>
            </div>
            <h3 id="notice-title" class="text-lg font-extrabold text-brand">Gửi yêu cầu thành công!</h3>
            <p id="notice-message" class="text-sm text-slate-600 leading-relaxed"></p>
            <div class="flex flex-wrap gap-2 justify-center pt-1">
                <a href="tel:0905494974" class="px-4 py-2.5 rounded-lg bg-[#16a34a] text-white text-xs font-bold">
                    <i class="fa-solid fa-phone mr-1"></i>Gọi ngay 0905.494.974
                </a>
                <button type="button" onclick="closeNoticeModal()" class="px-5 py-2.5 rounded-lg bg-brand text-white text-xs font-bold">
                    Đóng lại
                </button>
            </div>
        </div>
    </div>

    <!-- =========================================================
         JAVASCRIPT ĐIỀU KHIỂN TOÀN BỘ TÍNH NĂNG TRANG WEB
    ========================================================== -->
    <script>
        /* -------------------------------------------------------
           1. HÀM XỬ LÝ FALLBACK ẢNH GOOGLE DRIVE (ĐẢM BẢO HIỂN THỊ)
        -------------------------------------------------------- */
        function handleDriveImgError(imgEl, fallbackTitle) {
            try {
                const driveId = imgEl.getAttribute('data-drive-id');
                const step = parseInt(imgEl.getAttribute('data-fallback-step') || '0', 10);

                if (step === 0 && driveId) {
                    imgEl.setAttribute('data-fallback-step', '1');
                    imgEl.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1200';
                } else if (step === 1 && driveId) {
                    imgEl.setAttribute('data-fallback-step', '2');
                    imgEl.src = 'https://drive.google.com/uc?export=view&id=' + driveId;
                } else {
                    imgEl.onerror = null;
                    const text = encodeURIComponent(fallbackTitle || 'Tien Dung Travel');
                    imgEl.src = 'https://placehold.co/800x520/0b4f8a/ffffff?text=' + text;
                }
            } catch (e) {
                imgEl.onerror = null;
            }
        }

        /* -------------------------------------------------------
           2. DỮ LIỆU 10 TUYẾN XE CHÍNH (ĐÚNG ẢNH, TÊN, GIÁ YÊU CẦU)
        -------------------------------------------------------- */
        const ROUTES_DATA = [
            {
                slug: 'hoi-an-tam-ky',
                title: 'XE HỘI AN ĐI TAM KỲ',
                category: 'hoian',
                categoryLabel: 'Thuê xe tại Hội An',
                driveId: '1EWEX8EmK4IU0IFHSkeTtuHn9UltnyRhG',
                priceNumber: 600000,
                priceText: '600.000 vnđ',
                prices: { s4: '600.000đ', s7: '750.000đ', s16: '1.100.000đ' },
                pickup: 'Hội An',
                dropoff: 'Tam Kỳ',
                desc: 'Xe đón tận nơi tại phố cổ Hội An, khách sạn hoặc nhà riêng đi trung tâm TP. Tam Kỳ, sân bay Chu Lai. Xe đời mới, giá trọn gói.'
            },
            {
                slug: 'da-nang-vinpearl',
                title: 'XE ĐÀ NẴNG ĐI VINPEARL',
                category: 'danang',
                categoryLabel: 'Thuê xe tại Đà Nẵng',
                driveId: '1XsJIitd43PtDjezp3wKl2nxl_SN8fXS2',
                priceNumber: 400000,
                priceText: '400.000 vnđ',
                prices: { s4: '400.000đ', s7: '500.000đ', s16: '800.000đ' },
                pickup: 'Đà Nẵng',
                dropoff: 'Vinpearl Nam Hội An',
                desc: 'Xe đón tại sân bay Đà Nẵng, ga tàu hoặc khách sạn Đà Nẵng đi VinWonders & River Safari Nam Hội An trọn gói 1 chiều hoặc 2 chiều.'
            },
            {
                slug: 'hoi-an-ba-na',
                title: 'XE HỘI AN ĐI BÀ NÀ',
                category: 'hoian',
                categoryLabel: 'Thuê xe tại Hội An',
                driveId: '1ljWbq4ogwoMNuY_76zEdESgRcCXsIYYG',
                priceNumber: 500000,
                priceText: '500.000 vnđ',
                prices: { s4: '500.000đ', s7: '600.000đ', s16: '950.000đ' },
                pickup: 'Hội An',
                dropoff: 'Bà Nà Hills',
                desc: 'Xe riêng từ Hội An đi khu du lịch Bà Nà Hills Cầu Vàng. Hỗ trợ đợi khứ hồi linh hoạt cả ngày với chi phí tiết kiệm nhất.'
            },
            {
                slug: 'hoi-an-da-nang',
                title: 'XE HỘI AN ĐI ĐÀ NẴNG',
                category: 'hoian',
                categoryLabel: 'Thuê xe tại Hội An',
                driveId: '1mOsFfE4EGEnmyPsZ8hABkHkEcVUfQL9W',
                priceNumber: 220000,
                priceText: '220.000 vnđ',
                prices: { s4: '220.000đ', s7: '280.000đ', s16: '480.000đ' },
                pickup: 'Hội An',
                dropoff: 'Sân bay / Khách sạn Đà Nẵng',
                desc: 'Đón tận cửa khách sạn, homestay Hội An đi sân bay quốc tế Đà Nẵng, nhà ga hoặc trung tâm thành phố Đà Nẵng đúng giờ 24/7.'
            },
            {
                slug: 'da-nang-tam-ky',
                title: 'XE ĐÀ NẴNG ĐI TAM KỲ',
                category: 'danang',
                categoryLabel: 'Thuê xe tại Đà Nẵng',
                driveId: '1od4usFrIlAUrNgyqBWGY01Wn8Tw9ICpf',
                priceNumber: 800000,
                priceText: '800.000 vnđ',
                prices: { s4: '800.000đ', s7: '950.000đ', s16: '1.350.000đ' },
                pickup: 'Đà Nẵng',
                dropoff: 'Tam Kỳ',
                desc: 'Dịch vụ xe du lịch đưa đón từ Đà Nẵng đi Tam Kỳ, Núi Thành, sân bay Chu Lai bằng xe 4-7-16 chỗ cao cấp, đi cao tốc nhanh chóng.'
            },
            {
                slug: 'hoi-an-my-son',
                title: 'XE HỘI AN ĐI MỸ SƠN',
                category: 'hoian',
                categoryLabel: 'Thuê xe tại Hội An',
                driveId: '1H8HjCIy03vF5_EsgfHubSlkHDoROxawC',
                priceNumber: 600000,
                priceText: '600.000 vnđ',
                prices: { s4: '600.000đ', s7: '700.000đ', s16: '1.050.000đ' },
                pickup: 'Hội An',
                dropoff: 'Thánh Địa Mỹ Sơn',
                desc: 'Thuê xe riêng từ Hội An đi Thánh Địa Mỹ Sơn 2 chiều, tài xế chờ đón thoải mái từ 2 - 3 tiếng, không phát sinh phụ phí.'
            },
            {
                slug: 'da-nang-my-son',
                title: 'XE ĐÀ NẴNG ĐI MỸ SƠN',
                category: 'danang',
                categoryLabel: 'Thuê xe tại Đà Nẵng',
                driveId: '1N8X9PJncnPGAFyEoC6LmZP42ACELiMNh',
                priceNumber: 800000,
                priceText: '800.000 vnđ',
                prices: { s4: '800.000đ', s7: '950.000đ', s16: '1.350.000đ' },
                pickup: 'Đà Nẵng',
                dropoff: 'Thánh Địa Mỹ Sơn',
                desc: 'Xe đón tận khách sạn hoặc sân bay Đà Nẵng đi tham quan khu đền tháp Thánh Địa Mỹ Sơn, có thể kết hợp ghé phố cổ Hội An.'
            },
            {
                slug: 'da-nang-ba-na',
                title: 'XE ĐÀ NẴNG ĐI BÀ NÀ',
                category: 'danang',
                categoryLabel: 'Thuê xe tại Đà Nẵng',
                driveId: '1HAHyxkg0v8JsOrAA33m-nBZKWMyydni5',
                priceNumber: 300000,
                priceText: '300.000 vnđ',
                prices: { s4: '300.000đ', s7: '380.000đ', s16: '650.000đ' },
                pickup: 'Đà Nẵng',
                dropoff: 'Bà Nà Hills',
                desc: 'Xe đón tại sân bay, ga tàu, khách sạn trung tâm Đà Nẵng đi Bà Nà Hills. Hỗ trợ đặt vé cáp treo và chờ đón khứ hồi giá tốt.'
            },
            {
                slug: 'hoi-an-vinpearl',
                title: 'XE HỘI AN ĐI VINPEARL',
                category: 'hoian',
                categoryLabel: 'Thuê xe tại Hội An',
                driveId: '1mcbE2J7yuGYMrzG6N4iApCbW56WAsaiA',
                priceNumber: 200000,
                priceText: '200.000 vnđ',
                prices: { s4: '200.000đ', s7: '250.000đ', s16: '450.000đ' },
                pickup: 'Hội An',
                dropoff: 'Vinpearl Nam Hội An',
                desc: 'Đưa đón từ trung tâm phố cổ Hội An, bãi biển An Bàng, Cửa Đại đi VinWonders Nam Hội An nhanh chóng, giá rẻ chỉ từ 200.000 vnđ.'
            },
            {
                slug: 'da-nang-hoi-an',
                title: 'XE ĐÀ NẴNG ĐI HỘI AN',
                category: 'danang',
                categoryLabel: 'Thuê xe tại Đà Nẵng',
                driveId: '1HdEO7wtzC4UGBlo0H3hk_lgoVDZG9gIT',
                priceNumber: 220000,
                priceText: '220.000 vnđ',
                prices: { s4: '220.000đ', s7: '280.000đ', s16: '480.000đ' },
                pickup: 'Sân bay / Khách sạn Đà Nẵng',
                dropoff: 'Hội An',
                desc: 'Xe đón tại sân bay Đà Nẵng, ga tàu hoặc khách sạn trung tâm Đà Nẵng đi Hội An. Có bảng tên đón tại ga đến, không tính phí chờ.'
            }
        ];

        /* -------------------------------------------------------
           3. DỮ LIỆU BÀI VIẾT TRANG CHỦ
        -------------------------------------------------------- */
        const ARTICLES_DATA = [
            {
                id: 1,
                title: 'Kinh nghiệm đặt xe sân bay Đà Nẵng đi Hội An giá rẻ, không bị chặt chém',
                date: 'Cẩm nang di chuyển',
                driveId: '1HdEO7wtzC4UGBlo0H3hk_lgoVDZG9gIT',
                excerpt: 'Tổng hợp mẹo đặt xe riêng 4-7-16 chỗ từ sân bay Đà Nẵng về Hội An trọn gói chỉ từ 220.000đ, đón tận ga đến.',
                content: `
                    <p>Quãng đường từ sân bay quốc tế Đà Nẵng về phố cổ Hội An dài khoảng 28km, mất khoảng 40 - 45 phút di chuyển bằng ô tô. Đặt xe riêng trọn gói trước khi bay là lựa chọn an toàn và tiết kiệm nhất cho gia đình có nhiều hành lý.</p>
                    <p><strong>Tại sao nên chọn Tiến Dũng Travel?</strong></p>
                    <ul class="list-disc pl-5 space-y-1.5">
                        <li>Giá công khai trọn gói từ 220.000 vnđ (xe 4 chỗ), không tăng giá giờ cao điểm hay ngày mưa.</li>
                        <li>Tài xế theo dõi giờ hạ cánh thực tế, miễn phí thời gian chờ nếu chuyến bay delay.</li>
                        <li>Xe đời mới sạch sẽ, điều hòa mát lạnh, tài xế người địa phương thân thiện.</li>
                    </ul>
                `
            },
            {
                id: 2,
                title: 'Lịch trình tham quan Bà Nà Hills 1 ngày tự túc từ Đà Nẵng & Hội An',
                date: 'Kinh nghiệm du lịch',
                driveId: '1HAHyxkg0v8JsOrAA33m-nBZKWMyydni5',
                excerpt: 'Gợi ý khung giờ đi cáp treo đẹp nhất để check-in Cầu Vàng, Làng Pháp và lựa chọn thuê xe khứ hồi tiết kiệm.',
                content: `
                    <p>Để tận hưởng trọn vẹn vẻ đẹp của Bà Nà Hills mà không phải xếp hàng lâu, Quý khách nên khởi hành lúc 07:30 sáng từ Đà Nẵng hoặc 07:00 sáng từ Hội An.</p>
                    <p>Thuê xe 2 chiều tại Tiến Dũng Travel giúp Quý khách chủ động hoàn toàn thời gian vui chơi, gửi đồ thoải mái trên xe và tài xế luôn chờ sẵn ngay cổng đón khi Quý khách xuống cáp treo.</p>
                `
            },
            {
                id: 3,
                title: 'Khám phá Thánh Địa Mỹ Sơn: Đi giờ nào đẹp và thuê xe hết bao nhiêu?',
                date: 'Điểm đến nổi bật',
                driveId: '1H8HjCIy03vF5_EsgfHubSlkHDoROxawC',
                excerpt: 'Thánh Địa Mỹ Sơn cách Hội An 40km. Xem ngay lịch biểu diễn múa Chăm và bảng giá thuê xe 2 chiều trọn gói.',
                content: `
                    <p>Thánh Địa Mỹ Sơn là quần thể đền tháp Chăm Pa cổ kính được UNESCO công nhận là Di sản Văn hóa Thế giới. Khung giờ lý tưởng nhất để tham quan là buổi sáng sớm (07:30 - 10:30) khi nắng còn dịu và kịp xem show múa Apsara đặc sắc.</p>
                    <p>Tiến Dũng Travel cung cấp dịch vụ xe riêng 2 chiều từ Hội An chỉ từ 600.000 vnđ và từ Đà Nẵng chỉ từ 800.000 vnđ, thời gian chờ linh hoạt.</p>
                `
            },
            {
                id: 4,
                title: 'Vui chơi VinWonders & River Safari Nam Hội An cho gia đình có trẻ nhỏ',
                date: 'Du lịch gia đình',
                driveId: '1mcbE2J7yuGYMrzG6N4iApCbW56WAsaiA',
                excerpt: 'Trải nghiệm du thuyền trên sông ngắm thú hoang dã, công viên nước và phố cổ ven sông chỉ cách Hội An 15km.',
                content: `
                    <p>Vinpearl Nam Hội An (VinWonders) là tổ hợp vui chơi giải trí hàng đầu miền Trung với River Safari du khảo bằng thuyền độc đáo, Đảo Văn Hóa Dân Gian và Công viên nước hiện đại.</p>
                    <p>Chỉ từ 200.000 vnđ xuất phát từ Hội An hoặc 400.000 vnđ từ Đà Nẵng, Tiến Dũng Travel đưa đón gia đình bạn tận cổng khu vui chơi an toàn và nhanh chóng.</p>
                `
            }
        ];

        /* -------------------------------------------------------
           4. RENDER 10 TUYẾN XE CHÍNH (2 CỘT TRÊN MOBILE, KHÔNG TRÀN CHỮ)
        -------------------------------------------------------- */
        let activeFilter = 'all';
        let activeSearchQuery = '';
        let cartItems = [];

        function formatVND(num) {
            return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + ' vnđ';
        }

        function renderRoutes() {
            const container = document.getElementById('routes-container');
            if (!container) return;

            const filtered = ROUTES_DATA.filter(route => {
                const matchCat = activeFilter === 'all' || route.category === activeFilter;
                const q = activeSearchQuery.trim().toLowerCase();
                const matchQuery = !q ||
                    route.title.toLowerCase().includes(q) ||
                    route.desc.toLowerCase().includes(q) ||
                    route.categoryLabel.toLowerCase().includes(q);
                return matchCat && matchQuery;
            });

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="col-span-full text-center py-10 bg-white rounded-xl border border-slate-200">
                        <p class="text-slate-600 text-sm mb-3">Không tìm thấy tuyến xe phù hợp với từ khóa "<strong>${escapeHtml(activeSearchQuery)}</strong>".</p>
                        <button type="button" onclick="resetSearch()" class="px-4 py-2 rounded-lg bg-brand text-white text-xs font-bold">Xem tất cả tuyến xe</button>
                    </div>`;
                return;
            }

            container.innerHTML = filtered.map(route => `
                <article class="route-card">
                    <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden cursor-pointer" onclick="openRouteBySlug('${route.slug}')">
                        <img src="https://lh3.googleusercontent.com/d/${route.driveId}"
                             data-drive-id="${route.driveId}"
                             onerror="handleDriveImgError(this, '${route.title}')"
                             alt="${route.title}"
                             loading="lazy"
                             class="w-full h-full object-cover hover:scale-105 transition duration-300 block">
                    </div>

                    <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
                        <div class="space-y-1">
                            <p class="text-[10px] sm:text-[11px] font-semibold uppercase text-slate-500">${route.categoryLabel}</p>
                            <h3 onclick="openRouteBySlug('${route.slug}')"
                                class="route-title text-[12.5px] sm:text-sm cursor-pointer hover:text-[#e67e22] transition">
                                ${route.title}
                            </h3>
                            <p class="text-xs sm:text-sm font-extrabold text-accent">
                                Giá từ: ${route.priceText}
                            </p>
                            <p class="hidden sm:block text-xs text-slate-600 leading-relaxed line-clamp-2">
                                ${route.desc}
                            </p>
                        </div>

                        <!-- 2 nút giống web mẫu: Nút gọi 0905.494.974 và Xem chi tiết -->
                        <div class="flex flex-col gap-1.5 pt-1.5 border-t border-slate-100">
                            <a href="tel:0905494974"
                               class="w-full inline-flex items-center justify-center gap-1 py-1.5 sm:py-2 px-2 rounded-lg bg-[#16a34a] hover:bg-[#15803d] text-white font-bold text-[11px] sm:text-xs transition">
                                <i class="fa-solid fa-phone text-[10px]"></i>
                                <span>0905.494.974</span>
                            </a>
                            <button type="button" onclick="openRouteBySlug('${route.slug}')"
                                    class="w-full inline-flex items-center justify-center gap-1 py-1.5 sm:py-2 px-2 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-[11px] sm:text-xs transition">
                                <span>Xem chi tiết</span>
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function filterRoutes(cat) {
            activeFilter = cat;
            document.querySelectorAll('.route-filter-btn').forEach(btn => {
                const isTarget = btn.getAttribute('data-filter') === cat;
                btn.className = isTarget
                    ? 'route-filter-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-bold bg-brand text-white transition'
                    : 'route-filter-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-bold bg-white text-slate-700 border border-slate-200 hover:border-[#0b4f8a] transition';
            });
            renderRoutes();
        }

        /* -------------------------------------------------------
           5. RENDER BÀI VIẾT TRANG CHỦ
        -------------------------------------------------------- */
        function renderArticles() {
            const container = document.getElementById('articles-container');
            if (!container) return;

            container.innerHTML = ARTICLES_DATA.map(art => `
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] bg-slate-100 overflow-hidden cursor-pointer" onclick="openArticleModal(${art.id})">
                        <img src="https://lh3.googleusercontent.com/d/${art.driveId}"
                             data-drive-id="${art.driveId}"
                             onerror="handleDriveImgError(this, '${art.title}')"
                             alt="${art.title}"
                             loading="lazy"
                             class="w-full h-full object-cover hover:scale-105 transition duration-300 block">
                    </div>
                    <div class="p-4 flex-1 flex flex-col justify-between">
                        <div>
                            <span class="text-[11px] font-bold uppercase text-accent">${art.date}</span>
                            <h3 onclick="openArticleModal(${art.id})"
                                class="text-sm font-bold text-brand mt-1 leading-snug cursor-pointer hover:underline">
                                ${art.title}
                            </h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                ${art.excerpt}
                            </p>
                        </div>
                        <button type="button" onclick="openArticleModal(${art.id})"
                                class="mt-3 self-start text-xs font-bold text-brand hover:text-[#e67e22] inline-flex items-center gap-1">
                            Đọc tiếp <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </button>
                    </div>
                </article>
            `).join('');
        }

        /* -------------------------------------------------------
           6. SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY (HỖ TRỢ VUỐT MOBILE)
        -------------------------------------------------------- */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderInterval = null;

        function updateSliderUI() {
            const track = document.getElementById('banner-track');
            if (!track) return;
            track.style.transform = `translateX(-${currentSlide * 100}%)`;
            document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
                dot.className = idx === currentSlide
                    ? 'banner-dot w-6 h-2.5 rounded-full bg-brand transition-all'
                    : 'banner-dot w-2.5 h-2.5 rounded-full bg-slate-300 transition-all';
            });
        }

        function goToSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            updateSliderUI();
            restartAutoSlide();
        }

        function restartAutoSlide() {
            if (sliderInterval) clearInterval(sliderInterval);
            sliderInterval = setInterval(() => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateSliderUI();
            }, 3000);
        }

        /* -------------------------------------------------------
           7. MODAL CHI TIẾT TUYẾN XE & BÀI VIẾT
        -------------------------------------------------------- */
        function openRouteBySlug(slug) {
            const route = ROUTES_DATA.find(r => r.slug === slug);
            if (!route) return;

            const modal = document.getElementById('route-modal');
            const img = document.getElementById('modal-route-img');
            img.setAttribute('data-drive-id', route.driveId);
            img.removeAttribute('data-fallback-step');
            img.src = `https://lh3.googleusercontent.com/d/${route.driveId}`;
            img.onerror = function() { handleDriveImgError(this, route.title); };
            img.alt = route.title;

            document.getElementById('modal-route-title').textContent = route.title;
            document.getElementById('modal-route-cat').textContent = route.categoryLabel;
            document.getElementById('modal-route-price').textContent = 'Giá xe từ: ' + route.priceText;
            document.getElementById('modal-route-desc').textContent = route.desc;

            document.getElementById('modal-price-table').innerHTML = `
                <div class="bg-white p-2.5 rounded-lg border border-slate-200">
                    <p class="text-[11px] text-slate-500 font-semibold">Xe 4 chỗ</p>
                    <p class="text-sm font-extrabold text-brand mt-0.5">${route.prices.s4}</p>
                </div>
                <div class="bg-white p-2.5 rounded-lg border border-slate-200">
                    <p class="text-[11px] text-slate-500 font-semibold">Xe 7 chỗ</p>
                    <p class="text-sm font-extrabold text-brand mt-0.5">${route.prices.s7}</p>
                </div>
                <div class="bg-white p-2.5 rounded-lg border border-slate-200">
                    <p class="text-[11px] text-slate-500 font-semibold">Xe 16 chỗ</p>
                    <p class="text-sm font-extrabold text-brand mt-0.5">${route.prices.s16}</p>
                </div>
            `;

            document.getElementById('modal-add-cart-btn').onclick = function() {
                addToCart(route);
                closeRouteModal();
                openCartDrawer();
            };
            document.getElementById('modal-book-now-btn').onclick = function() {
                closeRouteModal();
                prefillBooking(route.pickup, route.dropoff);
            };

            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeRouteModal() {
            const modal = document.getElementById('route-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openArticleModal(id) {
            const art = ARTICLES_DATA.find(a => a.id === id);
            if (!art) return;
            const modal = document.getElementById('article-modal');
            const img = document.getElementById('modal-article-img');
            img.setAttribute('data-drive-id', art.driveId);
            img.removeAttribute('data-fallback-step');
            img.src = `https://lh3.googleusercontent.com/d/${art.driveId}`;
            img.onerror = function() { handleDriveImgError(this, art.title); };
            img.alt = art.title;

            document.getElementById('modal-article-title').textContent = art.title;
            document.getElementById('modal-article-content').innerHTML = art.content;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal() {
            const modal = document.getElementById('article-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* -------------------------------------------------------
           8. GIỎ HÀNG (GIỎ CHUYẾN XE) & ĐIỀN NHANH FORM ĐẶT XE
        -------------------------------------------------------- */
        function addToCart(route) {
            const existing = cartItems.find(item => item.slug === route.slug);
            if (existing) {
                existing.qty += 1;
            } else {
                cartItems.push({ ...route, qty: 1 });
            }
            renderCart();
        }

        function removeFromCart(slug) {
            cartItems = cartItems.filter(item => item.slug !== slug);
            renderCart();
        }

        function renderCart() {
            const badge = document.getElementById('cart-badge');
            const list = document.getElementById('cart-items-list');
            const totalEl = document.getElementById('cart-total-price');

            const totalQty = cartItems.reduce((sum, item) => sum + item.qty, 0);
            const totalMoney = cartItems.reduce((sum, item) => sum + item.priceNumber * item.qty, 0);

            badge.textContent = totalQty;
            totalEl.textContent = formatVND(totalMoney);

            if (cartItems.length === 0) {
                list.innerHTML = `
                    <div class="text-center py-10 text-slate-500 text-sm">
                        <i class="fa-solid fa-car-side text-3xl text-slate-300 mb-2 block"></i>
                        Chưa có tuyến xe nào trong giỏ.<br>Hãy chọn "Xem chi tiết" để thêm chuyến xe!
                    </div>`;
                return;
            }

            list.innerHTML = cartItems.map(item => `
                <div class="flex items-center gap-3 p-2.5 rounded-xl bg-slate-50 border border-slate-200">
                    <img src="https://lh3.googleusercontent.com/d/${item.driveId}"
                         data-drive-id="${item.driveId}"
                         onerror="handleDriveImgError(this, '${item.title}')"
                         class="w-16 h-14 rounded-lg object-cover shrink-0">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-bold text-brand leading-snug">${item.title}</p>
                        <p class="text-xs text-accent font-bold mt-0.5">${item.priceText} x ${item.qty}</p>
                    </div>
                    <button type="button" onclick="removeFromCart('${item.slug}')" aria-label="Xóa"
                            class="w-7 h-7 rounded-full text-slate-400 hover:text-red-500 hover:bg-red-50 flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-trash-can text-xs"></i>
                    </button>
                </div>
            `).join('');
        }

        function openCartDrawer() {
            document.getElementById('cart-overlay').classList.remove('hidden');
            document.getElementById('cart-drawer').classList.remove('translate-x-full');
        }

        function closeCartDrawer() {
            document.getElementById('cart-overlay').classList.add('hidden');
            document.getElementById('cart-drawer').classList.add('translate-x-full');
        }

        function checkoutFromCart() {
            closeCartDrawer();
            if (cartItems.length > 0) {
                const first = cartItems[0];
                const summary = cartItems.map(i => `${i.title} (SL: ${i.qty})`).join(', ');
                document.getElementById('bk-pickup').value = first.pickup;
                document.getElementById('bk-dropoff').value = first.dropoff;
                document.getElementById('bk-note').value = 'Các tuyến đã chọn: ' + summary;
            }
            document.getElementById('dat-xe-ngay').scrollIntoView({ behavior: 'smooth' });
        }

        function prefillBooking(pickup, dropoff) {
            document.getElementById('bk-pickup').value = pickup || '';
            document.getElementById('bk-dropoff').value = dropoff || '';
            document.getElementById('dat-xe-ngay').scrollIntoView({ behavior: 'smooth' });
            setTimeout(() => document.getElementById('bk-name').focus(), 450);
        }

        /* -------------------------------------------------------
           9. MENU MOBILE, TÌM KIẾM & HỘP THÔNG BÁO
        -------------------------------------------------------- */
        function openMobileMenu() {
            document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
            document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
        }

        function closeMobileMenu() {
            document.getElementById('mobile-drawer-overlay').classList.add('hidden');
            document.getElementById('mobile-drawer').classList.add('-translate-x-full');
        }

        function toggleMobileSubmenu(id, btn) {
            const sub = document.getElementById(id);
            const icon = btn.querySelector('i');
            sub.classList.toggle('hidden');
            if (icon) icon.classList.toggle('rotate-180');
        }

        function executeSearch(query) {
            activeSearchQuery = (query || '').trim();
            const statusBar = document.getElementById('search-status-bar');
            const statusText = document.getElementById('search-status-text');

            if (activeSearchQuery) {
                activeFilter = 'all';
                statusBar.classList.remove('hidden');
                statusText.innerHTML = `Kết quả tìm kiếm cho: <strong>"${escapeHtml(activeSearchQuery)}"</strong>`;
            } else {
                statusBar.classList.add('hidden');
            }
            renderRoutes();
            document.getElementById('cac-tuyen-xe').scrollIntoView({ behavior: 'smooth' });
        }

        function resetSearch() {
            activeSearchQuery = '';
            document.getElementById('header-search-input').value = '';
            document.getElementById('mobile-search-input').value = '';
            document.getElementById('search-status-bar').classList.add('hidden');
            filterRoutes('all');
        }

        function showNoticeModal(title, message) {
            document.getElementById('notice-title').textContent = title;
            document.getElementById('notice-message').textContent = message;
            const modal = document.getElementById('notice-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeNoticeModal() {
            const modal = document.getElementById('notice-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        /* -------------------------------------------------------
           10. KHỞI TẠO KHI TẢI TRANG
        -------------------------------------------------------- */
        window.addEventListener('DOMContentLoaded', function() {
            // Tạo danh sách giờ (00h - 23h) và phút (00 - 55) cho form đặt xe
            const hourSelect = document.getElementById('bk-hour');
            const minSelect = document.getElementById('bk-minute');
            for (let h = 0; h < 24; h++) {
                const hh = String(h).padStart(2, '0');
                const opt = document.createElement('option');
                opt.value = hh + ' giờ';
                opt.textContent = hh + ' giờ';
                if (h === 8) opt.selected = true;
                hourSelect.appendChild(opt);
            }
            for (let m = 0; m < 60; m += 5) {
                const mm = String(m).padStart(2, '0');
                const opt = document.createElement('option');
                opt.value = mm + ' phút';
                opt.textContent = mm + ' phút';
                minSelect.appendChild(opt);
            }

            // Đặt ngày mặc định là hôm nay
            const today = new Date().toISOString().split('T')[0];
            const dateInput = document.getElementById('bk-date');
            if (dateInput) {
                dateInput.value = today;
                dateInput.min = today;
            }

            // Render dữ liệu chính
            renderRoutes();
            renderArticles();
            renderCart();

            // Khởi động banner tự trượt 3 giây + sự kiện vuốt cảm ứng mobile
            updateSliderUI();
            restartAutoSlide();

            document.getElementById('banner-prev').addEventListener('click', () => goToSlide(currentSlide - 1));
            document.getElementById('banner-next').addEventListener('click', () => goToSlide(currentSlide + 1));

            const sliderEl = document.getElementById('hero-slider');
            let touchStartX = 0;
            sliderEl.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            sliderEl.addEventListener('touchend', (e) => {
                const diff = touchStartX - e.changedTouches[0].screenX;
                if (Math.abs(diff) > 40) {
                    goToSlide(diff > 0 ? currentSlide + 1 : currentSlide - 1);
                }
            }, { passive: true });

            // Sự kiện menu mobile & tìm kiếm & giỏ hàng
            document.getElementById('mobile-menu-open').addEventListener('click', openMobileMenu);
            document.getElementById('mobile-menu-close').addEventListener('click', closeMobileMenu);
            document.getElementById('mobile-drawer-overlay').addEventListener('click', closeMobileMenu);

            document.getElementById('mobile-search-toggle').addEventListener('click', () => {
                const bar = document.getElementById('mobile-search-bar');
                bar.classList.toggle('hidden');
                if (!bar.classList.contains('hidden')) {
                    document.getElementById('mobile-search-input').focus();
                }
            });

            document.getElementById('header-search-form').addEventListener('submit', (e) => {
                e.preventDefault();
                executeSearch(document.getElementById('header-search-input').value);
            });
            document.getElementById('mobile-search-form').addEventListener('submit', (e) => {
                e.preventDefault();
                executeSearch(document.getElementById('mobile-search-input').value);
            });

            document.getElementById('cart-open-btn').addEventListener('click', openCartDrawer);
            document.getElementById('cart-close-btn').addEventListener('click', closeCartDrawer);
            document.getElementById('cart-overlay').addEventListener('click', closeCartDrawer);

            // Đóng modal khi bấm ra nền ngoài
            document.getElementById('route-modal').addEventListener('click', (e) => {
                if (e.target.id === 'route-modal') closeRouteModal();
            });
            document.getElementById('article-modal').addEventListener('click', (e) => {
                if (e.target.id === 'article-modal') closeArticleModal();
            });
            document.getElementById('notice-modal').addEventListener('click', (e) => {
                if (e.target.id === 'notice-modal') closeNoticeModal();
            });

            // Xử lý gửi Form Đặt Xe Ngay
            document.getElementById('booking-form').addEventListener('submit', function(e) {
                e.preventDefault();
                const name = document.getElementById('bk-name').value.trim();
                const phone = document.getElementById('bk-phone').value.trim();
                const pickup = document.getElementById('bk-pickup').value.trim();
                const dropoff = document.getElementById('bk-dropoff').value.trim();
                const carType = document.getElementById('bk-car-type').value;
                const date = document.getElementById('bk-date').value;
                const hour = document.getElementById('bk-hour').value;
                const minute = document.getElementById('bk-minute').value;

                showNoticeModal(
                    'Đặt xe thành công!',
                    `Cảm ơn Quý khách ${name} (${phone}) đã đặt xe ${carType} từ "${pickup}" đến "${dropoff}" lúc ${hour} ${minute} ngày ${date}. Tổng đài Tiến Dũng Travel (0905.494.974) sẽ liên hệ xác nhận trong ít phút!`
                );
                this.reset();
                document.getElementById('bk-date').value = today;
            });

            // Xử lý gửi Form Yêu Cầu & Báo Giá
            document.getElementById('quote-form').addEventListener('submit', function(e) {
                e.preventDefault();
                const name = document.getElementById('qt-name').value.trim();
                const phone = document.getElementById('qt-phone').value.trim();
                const service = document.getElementById('qt-service').value;
                const seats = document.getElementById('qt-seats').value;

                showNoticeModal(
                    'Đã tiếp nhận yêu cầu báo giá!',
                    `Cảm ơn ${name} (${phone}). Yêu cầu báo giá dịch vụ "${service}" (${seats}) đã được gửi đến Tiến Dũng Travel. Chúng tôi sẽ gửi báo giá tốt nhất qua Zalo/SĐT của bạn ngay!`
                );
                this.reset();
            });
        });
    </script>
</body>
</html>
