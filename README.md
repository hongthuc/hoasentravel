<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Hoa Sen Travel - Thuê Xe Tự Lái & Xe Dịch Vụ Đà Nẵng - Hội An | hoasentravel.com</title>
    <meta name="description" content="Hoa Sen Travel (hoasentravel.com) - Dịch vụ thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, thuê xe có tài xế 4-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng - Hội An - Bà Nà - Huế. Hotline: 0395.994.055.">

    <!-- Ảnh thumbnail logo trang web khi chia sẻ link trên Facebook, Zalo, Messenger -->
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1WOjBmDEekTrNuItt58t3jQ0U4SvJjn5Y&sz=w256">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://hoasentravel.com/">
    <meta property="og:title" content="Hoa Sen Travel - Thuê Xe Tự Lái & Xe Du Lịch Đà Nẵng - Hội An">
    <meta property="og:description" content="Thuê xe tự lái 4-7 chỗ, xe điện VinFast, xe có tài xế, Limousine, đưa đón sân bay Đà Nẵng - Hội An. Địa chỉ: 19 Trần Phú, Hội An, Đà Nẵng. Hotline: 0395.994.055.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1WOjBmDEekTrNuItt58t3jQ0U4SvJjn5Y&sz=w1000">
    <meta property="og:image:alt" content="Logo Hoa Sen Travel">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1WOjBmDEekTrNuItt58t3jQ0U4SvJjn5Y&sz=w1000">

    <!-- Font Inter chuẩn giao diện Flatsome tiếng Việt -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome 6 cho icon gọn gàng -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                    },
                    colors: {
                        lotus: {
                            50: '#fdf2f7',
                            100: '#fce7f0',
                            200: '#fad0e3',
                            500: '#d81b60',
                            600: '#be185d',
                            700: '#9d174d',
                            800: '#831843',
                            900: '#5e1131',
                        },
                        gold: {
                            400: '#fbbf24',
                            500: '#f59e0b',
                            600: '#d97706',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền ngang và lệch trang trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            margin: 0;
            padding: 0;
            font-family: 'Inter', sans-serif;
            color: #333333;
            background-color: #ffffff;
            scroll-behavior: smooth;
        }

        /* Khung bao chuẩn 98% chiều ngang trên máy tính, 100% có lề gọn trên điện thoại */
        .flatsome-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .flatsome-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Chuẩn tiêu đề danh mục Flatsome */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #ececec;
            margin-bottom: 16px;
            padding-bottom: 8px;
        }
        .flatsome-section-title h2 {
            position: relative;
            font-size: 15px;
            font-weight: 700;
            text-transform: uppercase;
            color: #be185d;
            margin: 0;
            padding-bottom: 8px;
            margin-bottom: -10px;
            border-bottom: 2px solid #be185d;
            letter-spacing: 0.02em;
        }
        @media (min-width: 768px) {
            .flatsome-section-title h2 {
                font-size: 17px;
            }
        }

        /* Menu dropdown Flatsome trên máy tính */
        .nav-item-dropdown {
            position: relative;
        }
        .nav-dropdown-panel {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: opacity 0.2s ease, transform 0.2s ease, visibility 0.2s ease;
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 245px;
            background: #ffffff;
            border: 1px solid #ececec;
            border-top: 2px solid #be185d;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
            z-index: 60;
            border-radius: 0 0 6px 6px;
            padding: 6px 0;
        }
        .nav-item-dropdown:hover .nav-dropdown-panel,
        .nav-item-dropdown:focus-within .nav-dropdown-panel {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Banner chuẩn kích thước 300x250 trên điện thoại và 1920x1000 trên máy tính */
        .hero-banner-wrapper {
            width: 100%;
            max-width: 100%;
            overflow: hidden;
            position: relative;
            border-radius: 8px;
            background-color: #2b0a1a;
        }
        .hero-banner-viewport {
            width: 100%;
            aspect-ratio: 300 / 250;
            min-height: 250px;
            position: relative;
            overflow: hidden;
        }
        @media (min-width: 768px) {
            .hero-banner-viewport {
                aspect-ratio: 1920 / 1000;
                min-height: auto;
            }
        }
        .hero-slides-track {
            display: flex;
            width: 200%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .hero-slide {
            width: 50%;
            height: 100%;
            position: relative;
            flex-shrink: 0;
            overflow: hidden;
            display: flex;
            align-items: center;
        }

        /* Ảnh sản phẩm đồng đều chuẩn Flatsome */
        .product-thumb-box {
            position: relative;
            width: 100%;
            aspect-ratio: 4 / 3;
            overflow: hidden;
            background-color: #f8f9fa;
            border-radius: 6px 6px 0 0;
        }
        .product-thumb-box img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.35s ease;
        }
        .product-card:hover .product-thumb-box img {
            transform: scale(1.05);
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền, không mất chữ */
        .flatsome-product-title {
            font-size: 12px;
            line-height: 1.4;
            font-weight: 600;
            color: #2c3e50;
            word-break: break-word;
            overflow-wrap: anywhere;
        }
        @media (min-width: 768px) {
            .flatsome-product-title {
                font-size: 13px;
            }
        }

        /* Nhãn % giảm giá ở góc trái bên trên chuẩn Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: #be185d;
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            padding: 3px 7px;
            border-radius: 4px;
            line-height: 1.2;
            box-shadow: 0 2px 6px rgba(190, 24, 93, 0.3);
        }

        /* Hiệu ứng nhịp nhẹ cho nút liên hệ nổi */
        @keyframes softPulse {
            0% { box-shadow: 0 0 0 0 rgba(190, 24, 93, 0.45); }
            70% { box-shadow: 0 0 0 10px rgba(190, 24, 93, 0); }
            100% { box-shadow: 0 0 0 0 rgba(190, 24, 93, 0); }
        }
        .pulse-hotline {
            animation: softPulse 2.2s infinite;
        }

        /* Thanh cuộn ngang mượt cho tab lọc trên di động */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-gray-800 antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME ==================== -->
    <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút gọi ngay tránh tràn viền) -->
    <!-- Hàng dưới: Thanh danh mục nằm gọn trên 1 hàng máy tính, không xuống dòng tên danh mục -->
    <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm border-b border-gray-100 w-full">
        <!-- Hàng trên của Header -->
        <div class="flatsome-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-4">
                <!-- Nút Menu Mobile (chỉ hiện trên màn hình nhỏ) -->
                <button type="button" id="mobile-menu-open-btn" aria-label="Mở danh mục"
                    class="lg:hidden flex items-center justify-center w-9 h-9 rounded-md border border-gray-200 text-lotus-700 hover:bg-lotus-50 shrink-0">
                    <i class="fa-solid fa-bars text-base"></i>
                </button>

                <!-- Logo Hoa Sen Travel chỉnh gọn nhỏ -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group" onclick="resetCategoryFilter()">
                    <img id="brand-logo-img"
                        src="https://drive.google.com/thumbnail?id=1WOjBmDEekTrNuItt58t3jQ0U4SvJjn5Y&sz=w400"
                        alt="Logo Hoa Sen Travel"
                        onerror="handleDriveImgError(this, '1WOjBmDEekTrNuItt58t3jQ0U4SvJjn5Y', 'HOA SEN')"
                        class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] sm:max-w-[135px] object-contain rounded">
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm md:text-base font-extrabold text-lotus-700 tracking-tight">HOA SEN TRAVEL</span>
                        <span class="text-[10px] text-gray-500 font-medium">hoasentravel.com</span>
                    </div>
                </a>

                <!-- Ô tìm kiếm chuẩn Flatsome ở hàng trên -->
                <div class="flex-1 max-w-xl relative">
                    <form id="header-search-form" class="flex items-center w-full" onsubmit="handleSearchSubmit(event)">
                        <input type="text" id="header-search-input"
                            placeholder="Tìm xe tự lái, xe 7 chỗ, VinFast, sân bay..."
                            autocomplete="off"
                            class="w-full h-9 md:h-10 pl-3 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:border-lotus-600 focus:bg-white transition">
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-0 top-0 h-9 md:h-10 w-9 md:w-10 flex items-center justify-center rounded-r-full bg-lotus-600 text-white hover:bg-lotus-700 transition">
                            <i class="fa-solid fa-magnifying-glass text-xs sm:text-sm"></i>
                        </button>
                    </form>
                    <!-- Hộp gợi ý tìm kiếm nhanh -->
                    <div id="search-suggestions" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-gray-200 rounded-lg shadow-xl z-50 max-h-72 overflow-y-auto"></div>
                </div>

                <!-- Nút Giỏ hàng chuẩn Flatsome ở hàng trên -->
                <button type="button" id="open-cart-btn"
                    class="flex items-center gap-1.5 sm:gap-2 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-full border border-lotus-200 bg-lotus-50 text-lotus-700 hover:bg-lotus-600 hover:text-white transition shrink-0">
                    <div class="relative">
                        <i class="fa-solid fa-bag-shopping text-sm sm:text-base"></i>
                        <span id="cart-count-badge"
                            class="absolute -top-2 -right-2.5 min-w-[17px] h-[17px] px-1 rounded-full bg-lotus-600 text-white text-[10px] font-bold flex items-center justify-center border border-white">0</span>
                    </div>
                    <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
                </button>
            </div>
        </div>

        <!-- Hàng dưới của Header: Thanh danh mục máy tính nằm gọn trên 1 hàng, không xuống dòng tên danh mục -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-lotus-700 text-white w-full">
            <div class="flatsome-container">
                <ul class="flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-2 py-0 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-normal">
                    <li class="shrink-0">
                        <a href="#trang-chu" onclick="resetCategoryFilter()"
                            class="block whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 hover:bg-lotus-800 transition">
                            Trang chủ
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu"
                            class="block whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 hover:bg-lotus-800 transition">
                            Giới thiệu
                        </a>
                    </li>

                    <!-- Danh mục Thuê xe tự lái -->
                    <li class="nav-item-dropdown shrink-0">
                        <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('all')"
                            class="flex items-center gap-1 whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 hover:bg-lotus-800 transition">
                            <span>Thuê xe tự lái</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown-panel text-gray-700 normal-case font-medium text-[13px]">
                            <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('4-cho')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe 4 chỗ tự lái</a>
                            <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('5-cho')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe 5 chỗ tự lái</a>
                            <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('7-cho')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe 7 chỗ tự lái</a>
                            <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('xe-dien')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
                            <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('hop-so')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe số sàn / Số tự động</a>
                        </div>
                    </li>

                    <!-- Danh mục Thuê xe có tài xế -->
                    <li class="nav-item-dropdown shrink-0">
                        <a href="#thue-xe-co-tai"
                            class="flex items-center gap-1 whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 hover:bg-lotus-800 transition">
                            <span>Thuê xe có tài xế</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown-panel text-gray-700 normal-case font-medium text-[13px]">
                            <a href="#thue-xe-co-tai" onclick="highlightProductById('ct-4cho')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe 4 chỗ có tài</a>
                            <a href="#thue-xe-co-tai" onclick="highlightProductById('ct-7cho')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe 7 chỗ có tài</a>
                            <a href="#thue-xe-co-tai" onclick="highlightProductById('ct-16cho')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe 16 chỗ</a>
                            <a href="#thue-xe-co-tai" onclick="highlightProductById('ct-29cho')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe 29 chỗ</a>
                            <a href="#thue-xe-co-tai" onclick="highlightProductById('ct-limousine')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe Limousine cao cấp</a>
                        </div>
                    </li>

                    <!-- Danh mục Dịch vụ & Tuyến điểm -->
                    <li class="nav-item-dropdown shrink-0">
                        <a href="#dich-vu-tuyen-diem"
                            class="flex items-center gap-1 whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 hover:bg-lotus-800 transition">
                            <span>Dịch vụ &amp; Tuyến điểm</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown-panel text-gray-700 normal-case font-medium text-[13px]">
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProductById('dv-sanbay')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Đưa đón sân bay Đà Nẵng</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProductById('dv-hoian')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe đi Hội An – Cù Lao Chàm</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProductById('dv-bana')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProductById('dv-hue')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe đi Huế – Lăng Cô</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProductById('dv-cuoi')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe cưới hỏi / Sự kiện</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProductById('dv-thang')" class="block px-4 py-2 hover:bg-lotus-50 hover:text-lotus-700 whitespace-nowrap">Thuê xe theo tháng</a>
                        </div>
                    </li>

                    <li class="shrink-0">
                        <a href="#bang-gia" class="block whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 hover:bg-lotus-800 transition">Bảng giá</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="block whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 hover:bg-lotus-800 transition">Tin tức</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="block whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 hover:bg-lotus-800 transition">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn gọn trên điện thoại & tablet nhỏ -->
        <div class="lg:hidden bg-lotus-700 text-white border-t border-lotus-600/40 w-full">
            <div class="flex items-center gap-1 overflow-x-auto no-scrollbar px-2 py-1.5 text-[11px] font-semibold uppercase">
                <a href="#trang-chu" onclick="resetCategoryFilter()" class="whitespace-nowrap px-2.5 py-1 rounded bg-lotus-800/70">Trang chủ</a>
                <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('all')" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-lotus-800">Thuê xe tự lái</a>
                <a href="#thue-xe-co-tai" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-lotus-800">Xe có tài xế</a>
                <a href="#dich-vu-tuyen-diem" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-lotus-800">Dịch vụ &amp; Tuyến điểm</a>
                <a href="#bang-gia" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-lotus-800">Bảng giá</a>
                <a href="#tin-tuc" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-lotus-800">Tin tức</a>
                <a href="#lien-he" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-lotus-800">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MENU TRƯỢT TRÊN ĐIỆN THOẠI (OFF-CANVAS) ==================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-[70] hidden transition-opacity" onclick="closeMobileDrawer()"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 h-full w-[285px] max-w-[85vw] bg-white z-[80] transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 border-b border-gray-200 bg-lotus-700 text-white">
            <span class="font-bold text-sm uppercase tracking-wide">Danh mục Hoa Sen Travel</span>
            <button type="button" onclick="closeMobileDrawer()" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-lotus-800">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto divide-y divide-gray-100 text-sm">
            <a href="#trang-chu" onclick="resetCategoryFilter(); closeMobileDrawer();" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-lotus-50 hover:text-lotus-700">Trang chủ</a>
            <a href="#gioi-thieu" onclick="closeMobileDrawer();" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-lotus-50 hover:text-lotus-700">Giới thiệu</a>

            <!-- Accordion Thuê xe tự lái -->
            <div>
                <button type="button" onclick="toggleMobileSubmenu('sub-tulai', this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:bg-lotus-50">
                    <span>Thuê xe tự lái</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-500 transition-transform"></i>
                </button>
                <div id="sub-tulai" class="hidden bg-gray-50 pl-6 pr-4 py-1 text-[13px] space-y-1">
                    <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('4-cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe 4 chỗ tự lái</a>
                    <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('5-cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe 5 chỗ tự lái</a>
                    <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('7-cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe 7 chỗ tự lái</a>
                    <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('xe-dien'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe điện (VinFast VF5, VF6, VF7...)</a>
                    <a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('hop-so'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe số sàn / Số tự động</a>
                </div>
            </div>

            <!-- Accordion Thuê xe có tài xế -->
            <div>
                <button type="button" onclick="toggleMobileSubmenu('sub-cotai', this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:bg-lotus-50">
                    <span>Thuê xe có tài xế</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-500 transition-transform"></i>
                </button>
                <div id="sub-cotai" class="hidden bg-gray-50 pl-6 pr-4 py-1 text-[13px] space-y-1">
                    <a href="#thue-xe-co-tai" onclick="highlightProductById('ct-4cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe 4 chỗ có tài</a>
                    <a href="#thue-xe-co-tai" onclick="highlightProductById('ct-7cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe 7 chỗ có tài</a>
                    <a href="#thue-xe-co-tai" onclick="highlightProductById('ct-16cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe 16 chỗ</a>
                    <a href="#thue-xe-co-tai" onclick="highlightProductById('ct-29cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe 29 chỗ</a>
                    <a href="#thue-xe-co-tai" onclick="highlightProductById('ct-limousine'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe Limousine cao cấp</a>
                </div>
            </div>

            <!-- Accordion Dịch vụ & Tuyến điểm -->
            <div>
                <button type="button" onclick="toggleMobileSubmenu('sub-dichvu', this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:bg-lotus-50">
                    <span>Dịch vụ &amp; Tuyến điểm</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-500 transition-transform"></i>
                </button>
                <div id="sub-dichvu" class="hidden bg-gray-50 pl-6 pr-4 py-1 text-[13px] space-y-1">
                    <a href="#dich-vu-tuyen-diem" onclick="highlightProductById('dv-sanbay'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Đưa đón sân bay Đà Nẵng</a>
                    <a href="#dich-vu-tuyen-diem" onclick="highlightProductById('dv-hoian'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe đi Hội An – Cù Lao Chàm</a>
                    <a href="#dich-vu-tuyen-diem" onclick="highlightProductById('dv-bana'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                    <a href="#dich-vu-tuyen-diem" onclick="highlightProductById('dv-hue'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe đi Huế – Lăng Cô</a>
                    <a href="#dich-vu-tuyen-diem" onclick="highlightProductById('dv-cuoi'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe cưới hỏi / Sự kiện</a>
                    <a href="#dich-vu-tuyen-diem" onclick="highlightProductById('dv-thang'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-lotus-700">• Thuê xe theo tháng</a>
                </div>
            </div>

            <a href="#bang-gia" onclick="closeMobileDrawer();" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-lotus-50 hover:text-lotus-700">Bảng giá</a>
            <a href="#tin-tuc" onclick="closeMobileDrawer();" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-lotus-50 hover:text-lotus-700">Tin tức</a>
            <a href="#lien-he" onclick="closeMobileDrawer();" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-lotus-50 hover:text-lotus-700">Liên hệ</a>
        </div>
        <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
            <p class="font-bold text-lotus-700">Hoa Sen Travel</p>
            <p><i class="fa-solid fa-location-dot mr-1.5 text-lotus-600"></i>19 Trần Phú, Hội An, Đà Nẵng</p>
            <p><i class="fa-solid fa-phone mr-1.5 text-lotus-600"></i>Hotline: 0395.994.055</p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG CHÍNH TRANG CHỦ ==================== -->
    <main id="trang-chu" class="w-full pb-12">

        <!-- ==================== UX BUILDER SECTION 1: 2 BANNER TỰ TRƯỢT 3 GIÂY ==================== -->
        <!-- Tỷ lệ máy tính: 1920 x 1000 px | Tỷ lệ điện thoại: 300 x 250 px | Chữ nổi bật, cách xa viền -->
        <section class="flatsome-container pt-2.5 md:pt-3 pb-4 md:pb-6">
            <div class="hero-banner-wrapper shadow-md">
                <div class="hero-banner-viewport">
                    <div id="hero-slides-track" class="hero-slides-track">

                        <!-- BANNER 1: THUÊ XE TỰ LÁI & XE ĐIỆN ĐÀ NẴNG - HỘI AN -->
                        <div class="hero-slide">
                            <img src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1600"
                                alt="Banner Thuê Xe Tự Lái Hoa Sen Travel Đà Nẵng Hội An"
                                onerror="handleDriveImgError(this, '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T', 'HOA SEN TRAVEL')"
                                class="absolute inset-0 w-full h-full object-cover object-center">
                            <!-- Lớp phủ tối chuyển sắc giúp chữ cực kỳ nổi bật -->
                            <div class="absolute inset-0 bg-gradient-to-r from-[#280716]/90 via-[#4a0e29]/75 to-[#1a0510]/55"></div>
                            <!-- Vùng an toàn chữ cách xa 4 viền banner trên cả điện thoại và máy tính -->
                            <div class="relative z-10 w-full h-full flex flex-col justify-center px-8 py-6 sm:px-14 sm:py-10 md:px-24 md:py-14 lg:px-32 lg:py-20">
                                <div class="max-w-2xl space-y-2 sm:space-y-3 md:space-y-5">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.16em] text-gold-400">
                                        HOA SEN TRAVEL • HOASENTRAVEL.COM
                                    </p>
                                    <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight drop-shadow">
                                        THUÊ XE TỰ LÁI &amp; XE ĐIỆN ĐỜI MỚI ĐÀ NẴNG – HỘI AN
                                    </h1>
                                    <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-gray-100 leading-relaxed max-w-xl">
                                        Đầy đủ dòng xe 4 – 5 – 7 chỗ, VinFast VF5, VF6, VF7 sạch sẽ, thủ tục nhanh gọn, giao xe tận nơi 24/7.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#thue-xe-tu-lai"
                                            class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-md bg-lotus-600 hover:bg-lotus-500 text-white text-[11px] sm:text-xs md:text-sm font-bold shadow transition">
                                            <span>Xem bảng xe ngay</span>
                                            <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                        </a>
                                        <a href="#form-bao-gia"
                                            class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-md bg-white/15 hover:bg-white/25 border border-white/60 text-white text-[11px] sm:text-xs md:text-sm font-semibold backdrop-blur-sm transition">
                                            Nhận báo giá nhanh
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2: THUÊ XE CÓ TÀI XẾ & TUYẾN ĐIỂM DU LỊCH MIỀN TRUNG -->
                        <div class="hero-slide">
                            <img src="https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1600"
                                alt="Banner Xe Có Tài Xế & Limousine Hoa Sen Travel"
                                onerror="handleDriveImgError(this, '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG', 'XE DU LỊCH MIỀN TRUNG')"
                                class="absolute inset-0 w-full h-full object-cover object-center">
                            <div class="absolute inset-0 bg-gradient-to-r from-[#1f0613]/90 via-[#5a1030]/75 to-[#180710]/55"></div>
                            <!-- Vùng an toàn chữ cách xa 4 viền banner trên cả điện thoại và máy tính -->
                            <div class="relative z-10 w-full h-full flex flex-col justify-center px-8 py-6 sm:px-14 sm:py-10 md:px-24 md:py-14 lg:px-32 lg:py-20">
                                <div class="max-w-2xl space-y-2 sm:space-y-3 md:space-y-5">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.16em] text-gold-400">
                                        ĐƯA ĐÓN SÂN BAY &amp; DU LỊCH TRỌN GÓI
                                    </p>
                                    <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight drop-shadow">
                                        XE CÓ TÀI XẾ 4 – 29 CHỖ &amp; LIMOUSINE CAO CẤP
                                    </h2>
                                    <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-gray-100 leading-relaxed max-w-xl">
                                        Chuyên tuyến Sân bay Đà Nẵng, Hội An, Cù Lao Chàm, Bà Nà Hills, Huế – Lăng Cô. Tài xế lịch sự, đúng giờ.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#dich-vu-tuyen-diem"
                                            class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-md bg-gold-500 hover:bg-gold-600 text-gray-900 text-[11px] sm:text-xs md:text-sm font-bold shadow transition">
                                            <span>Xem tuyến du lịch</span>
                                            <i class="fa-solid fa-route text-[10px]"></i>
                                        </a>
                                        <a href="#bang-gia"
                                            class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-md bg-white/15 hover:bg-white/25 border border-white/60 text-white text-[11px] sm:text-xs md:text-sm font-semibold backdrop-blur-sm transition">
                                            Xem bảng giá
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Nút điều hướng trượt trái / phải -->
                    <button type="button" onclick="prevBannerSlide()" aria-label="Banner trước"
                        class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-lotus-600 text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                    </button>
                    <button type="button" onclick="nextBannerSlide()" aria-label="Banner tiếp theo"
                        class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-lotus-600 text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                    </button>

                    <!-- Chấm chỉ báo vị trí slide -->
                    <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToBannerSlide(0)" id="banner-dot-0" aria-label="Slide 1"
                            class="w-6 h-1.5 rounded-full bg-white transition-all"></button>
                        <button type="button" onclick="goToBannerSlide(1)" id="banner-dot-1" aria-label="Slide 2"
                            class="w-2.5 h-1.5 rounded-full bg-white/50 transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== KHU VỰC HIỂN THỊ KẾT QUẢ TÌM KIẾM (ẨN MẶC ĐỊNH) ==================== -->
        <section id="search-results-section" class="hidden flatsome-container pb-6">
            <div class="bg-lotus-50/60 border border-lotus-100 rounded-lg p-3 sm:p-4">
                <div class="flex items-center justify-between gap-2 mb-3">
                    <h2 id="search-results-heading" class="text-sm sm:text-base font-bold text-lotus-800">Kết quả tìm kiếm</h2>
                    <button type="button" onclick="clearSearchResults()" class="text-xs font-semibold text-lotus-700 hover:underline">
                        <i class="fa-solid fa-xmark mr-1"></i>Đóng tìm kiếm
                    </button>
                </div>
                <div id="search-results-grid" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- ==================== UX BUILDER SECTION 2: DANH MỤC THUÊ XE TỰ LÁI ==================== -->
        <section id="thue-xe-tu-lai" class="flatsome-container py-4 md:py-6 scroll-mt-24">
            <div class="flatsome-section-title">
                <h2>Thuê xe tự lái</h2>
                <span class="text-[11px] sm:text-xs text-gray-500 hidden sm:inline">Giao xe tận nơi Đà Nẵng – Hội An</span>
            </div>

            <!-- Thanh lọc danh mục con gọn gàng, không xuống dòng tên tab -->
            <div id="self-drive-tabs" class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-3 mb-2">
                <button type="button" data-tab="all" onclick="selectSelfDriveTab('all')"
                    class="self-drive-tab whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold border transition bg-lotus-600 text-white border-lotus-600">
                    Tất cả xe tự lái
                </button>
                <button type="button" data-tab="4-cho" onclick="selectSelfDriveTab('4-cho')"
                    class="self-drive-tab whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold border transition bg-white text-gray-700 border-gray-300 hover:border-lotus-500 hover:text-lotus-700">
                    Thuê xe 4 chỗ tự lái
                </button>
                <button type="button" data-tab="5-cho" onclick="selectSelfDriveTab('5-cho')"
                    class="self-drive-tab whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold border transition bg-white text-gray-700 border-gray-300 hover:border-lotus-500 hover:text-lotus-700">
                    Thuê xe 5 chỗ tự lái
                </button>
                <button type="button" data-tab="7-cho" onclick="selectSelfDriveTab('7-cho')"
                    class="self-drive-tab whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold border transition bg-white text-gray-700 border-gray-300 hover:border-lotus-500 hover:text-lotus-700">
                    Thuê xe 7 chỗ tự lái
                </button>
                <button type="button" data-tab="xe-dien" onclick="selectSelfDriveTab('xe-dien')"
                    class="self-drive-tab whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold border transition bg-white text-gray-700 border-gray-300 hover:border-lotus-500 hover:text-lotus-700">
                    Thuê xe điện VinFast
                </button>
                <button type="button" data-tab="hop-so" onclick="selectSelfDriveTab('hop-so')"
                    class="self-drive-tab whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold border transition bg-white text-gray-700 border-gray-300 hover:border-lotus-500 hover:text-lotus-700">
                    Thuê xe số sàn / Số tự động
                </button>
            </div>

            <!-- Thanh lọc phụ Số tự động / Số sàn khi chọn tab hộp số -->
            <div id="transmission-subfilter" class="hidden flex items-center gap-2 mb-4 text-xs">
                <span class="text-gray-500 font-medium">Lọc hộp số:</span>
                <button type="button" onclick="renderSelfDriveProducts('hop-so', 'all')" class="px-2.5 py-1 rounded bg-lotus-100 text-lotus-800 font-semibold">Tất cả</button>
                <button type="button" onclick="renderSelfDriveProducts('hop-so', 'AT')" class="px-2.5 py-1 rounded bg-gray-100 hover:bg-lotus-100 text-gray-700 font-medium">Số tự động (AT)</button>
                <button type="button" onclick="renderSelfDriveProducts('hop-so', 'MT')" class="px-2.5 py-1 rounded bg-gray-100 hover:bg-lotus-100 text-gray-700 font-medium">Số sàn (MT)</button>
            </div>

            <!-- Lưới sản phẩm Thuê xe tự lái: 2 cột trên điện thoại, 4 cột trên máy tính -->
            <div id="self-drive-container" class="space-y-6"></div>
        </section>

        <!-- ==================== UX BUILDER SECTION 3: THUÊ XE CÓ TÀI XẾ ==================== -->
        <section id="thue-xe-co-tai" class="bg-gray-50/80 py-6 md:py-8 border-y border-gray-100 scroll-mt-24">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2>Thuê xe có tài xế</h2>
                    <span class="text-[11px] sm:text-xs text-gray-500 hidden sm:inline">Tài xế kinh nghiệm, phục vụ tận tâm 24/7</span>
                </div>
                <!-- 2 cột điện thoại, 5 cột máy tính lớn (hoặc 4-5 cột gọn) -->
                <div id="chauffeur-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- ==================== UX BUILDER SECTION 4: DỊCH VỤ & TUYẾN ĐIỂM ==================== -->
        <section id="dich-vu-tuyen-diem" class="flatsome-container py-6 md:py-8 scroll-mt-24">
            <div class="flatsome-section-title">
                <h2>Dịch vụ &amp; Tuyến điểm</h2>
                <span class="text-[11px] sm:text-xs text-gray-500 hidden sm:inline">Trọn gói giá tốt không phát sinh chi phí</span>
            </div>
            <!-- 2 cột điện thoại, 3 cột máy tính (6 dịch vụ chia 2 hàng cực đều) -->
            <div id="services-grid" class="grid grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- ==================== UX BUILDER SECTION 5: GIỚI THIỆU HOA SEN TRAVEL ==================== -->
        <section id="gioi-thieu" class="bg-lotus-50/50 border-y border-lotus-100 py-6 md:py-8 scroll-mt-24">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2>Giới thiệu Hoa Sen Travel</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
                    <div class="lg:col-span-7 space-y-3 text-xs sm:text-sm text-gray-700 leading-relaxed">
                        <p class="font-bold text-lotus-800 text-sm sm:text-base">
                            Hoa Sen Travel – Đơn vị cho thuê xe tự lái &amp; xe du lịch uy tín hàng đầu tại Hội An – Đà Nẵng
                        </p>
                        <p>
                            Với trụ sở tọa lạc tại <strong>19 Trần Phú, Hội An, Đà Nẵng</strong>, <strong>Hoa Sen Travel (hoasentravel.com)</strong> chuyên cung cấp đa dạng giải pháp di chuyển từ xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast đời mới đến dịch vụ xe có tài xế 4 – 29 chỗ và Limousine hạng sang.
                        </p>
                        <p>
                            Chúng tôi phục vụ liên tục 24/7 cho các chuyến đưa đón sân bay Đà Nẵng, tham quan Phố cổ Hội An, Cù Lao Chàm, Bà Nà Hills, Núi Thần Tài, Cố đô Huế – Lăng Cô, xe cưới hỏi sự kiện và hợp đồng thuê xe theo tháng. Đội ngũ tài xế thân thiện, am hiểu cung đường miền Trung và giao tiếp tiếng Anh tốt, được đông đảo du khách trong nước và quốc tế đánh giá 5 sao.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
                            <div class="bg-white rounded-md p-3 border border-lotus-100 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-lotus-700">100%</div>
                                <div class="text-[11px] text-gray-600 mt-0.5">Xe đời mới, sạch sẽ</div>
                            </div>
                            <div class="bg-white rounded-md p-3 border border-lotus-100 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-lotus-700">24/7</div>
                                <div class="text-[11px] text-gray-600 mt-0.5">Hỗ trợ &amp; giao xe nhanh</div>
                            </div>
                            <div class="bg-white rounded-md p-3 border border-lotus-100 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-lotus-700">5.0 ★</div>
                                <div class="text-[11px] text-gray-600 mt-0.5">Khách hàng đánh giá</div>
                            </div>
                            <div class="bg-white rounded-md p-3 border border-lotus-100 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-lotus-700">0đ</div>
                                <div class="text-[11px] text-gray-600 mt-0.5">Không phí ẩn phát sinh</div>
                            </div>
                        </div>
                    </div>
                    <div class="lg:col-span-5">
                        <div class="grid grid-cols-2 gap-2.5">
                            <img src="https://drive.google.com/thumbnail?id=1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs&sz=w800"
                                alt="Đưa đón sân bay Đà Nẵng Hoa Sen Travel"
                                onerror="handleDriveImgError(this, '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs', 'Sân Bay Đà Nẵng')"
                                class="w-full aspect-[4/3] object-cover rounded-lg shadow-sm border border-white">
                            <img src="https://drive.google.com/thumbnail?id=1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo&sz=w800"
                                alt="Xe du lịch Hội An Cù Lao Chàm"
                                onerror="handleDriveImgError(this, '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo', 'Hội An')"
                                class="w-full aspect-[4/3] object-cover rounded-lg shadow-sm border border-white">
                            <img src="https://drive.google.com/thumbnail?id=1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5&sz=w800"
                                alt="Xe đi Bà Nà Hills Núi Thần Tài"
                                onerror="handleDriveImgError(this, '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5', 'Bà Nà Hills')"
                                class="w-full aspect-[4/3] object-cover rounded-lg shadow-sm border border-white">
                            <img src="https://drive.google.com/thumbnail?id=1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy&sz=w800"
                                alt="Xe đi Huế Lăng Cô"
                                onerror="handleDriveImgError(this, '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy', 'Huế - Lăng Cô')"
                                class="w-full aspect-[4/3] object-cover rounded-lg shadow-sm border border-white">
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== UX BUILDER SECTION 6: BẢNG GIÁ THAM KHẢO ==================== -->
        <section id="bang-gia" class="flatsome-container py-6 md:py-8 scroll-mt-24">
            <div class="flatsome-section-title">
                <h2>Bảng giá thuê xe tham khảo</h2>
                <span class="text-[11px] sm:text-xs text-gray-500 hidden sm:inline">Liên hệ 0395.994.055 để nhận ưu đãi theo ngày</span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
                <!-- Bảng giá thuê xe tự lái -->
                <div class="border border-gray-200 rounded-lg overflow-hidden bg-white shadow-sm">
                    <div class="bg-lotus-700 text-white px-4 py-2.5 font-bold text-xs sm:text-sm uppercase">
                        Bảng giá thuê xe tự lái (VNĐ / Ngày)
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left text-xs sm:text-sm">
                            <thead class="bg-gray-50 text-gray-700 border-b border-gray-200">
                                <tr>
                                    <th class="px-3 py-2.5 font-semibold">Loại xe / Dòng xe</th>
                                    <th class="px-3 py-2.5 font-semibold text-right">Giá gốc</th>
                                    <th class="px-3 py-2.5 font-semibold text-right text-lotus-700">Giá ưu đãi</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-gray-100">
                                <tr class="hover:bg-lotus-50/40">
                                    <td class="px-3 py-2.5 font-medium">Xe 4 chỗ (Vios, Cerato, Mazda 3, Elantra)</td>
                                    <td class="px-3 py-2.5 text-right text-gray-400 line-through">800.000₫</td>
                                    <td class="px-3 py-2.5 text-right font-bold text-lotus-700">680.000₫</td>
                                </tr>
                                <tr class="hover:bg-lotus-50/40">
                                    <td class="px-3 py-2.5 font-medium">Xe 5 chỗ SUV (Sonet, CX-3, CX-5, Peugeot 3008)</td>
                                    <td class="px-3 py-2.5 text-right text-gray-400 line-through">1.050.000₫</td>
                                    <td class="px-3 py-2.5 text-right font-bold text-lotus-700">890.000₫</td>
                                </tr>
                                <tr class="hover:bg-lotus-50/40">
                                    <td class="px-3 py-2.5 font-medium">Xe 7 chỗ (Xpander, Sorento, Sedona, Carnival)</td>
                                    <td class="px-3 py-2.5 text-right text-gray-400 line-through">1.200.000₫</td>
                                    <td class="px-3 py-2.5 text-right font-bold text-lotus-700">990.000₫</td>
                                </tr>
                                <tr class="hover:bg-lotus-50/40">
                                    <td class="px-3 py-2.5 font-medium">Xe điện VinFast (VF5, VF6, VF7)</td>
                                    <td class="px-3 py-2.5 text-right text-gray-400 line-through">850.000₫</td>
                                    <td class="px-3 py-2.5 text-right font-bold text-lotus-700">720.000₫</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- Bảng giá tuyến điểm có tài xế -->
                <div class="border border-gray-200 rounded-lg overflow-hidden bg-white shadow-sm">
                    <div class="bg-lotus-700 text-white px-4 py-2.5 font-bold text-xs sm:text-sm uppercase">
                        Bảng giá đưa đón tuyến điểm có tài xế (Trọn gói)
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left text-xs sm:text-sm">
                            <thead class="bg-gray-50 text-gray-700 border-b border-gray-200">
                                <tr>
                                    <th class="px-3 py-2.5 font-semibold">Tuyến đường phổ biến</th>
                                    <th class="px-3 py-2.5 font-semibold text-right">Xe 4 chỗ</th>
                                    <th class="px-3 py-2.5 font-semibold text-right text-lotus-700">Xe 7 chỗ</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-gray-100">
                                <tr class="hover:bg-lotus-50/40">
                                    <td class="px-3 py-2.5 font-medium">Sân bay Đà Nẵng ⇄ Hội An (1 chiều)</td>
                                    <td class="px-3 py-2.5 text-right font-semibold">250.000₫</td>
                                    <td class="px-3 py-2.5 text-right font-bold text-lotus-700">320.000₫</td>
                                </tr>
                                <tr class="hover:bg-lotus-50/40">
                                    <td class="px-3 py-2.5 font-medium">Đà Nẵng / Hội An ⇄ Bà Nà Hills (2 chiều)</td>
                                    <td class="px-3 py-2.5 text-right font-semibold">750.000₫</td>
                                    <td class="px-3 py-2.5 text-right font-bold text-lotus-700">900.000₫</td>
                                </tr>
                                <tr class="hover:bg-lotus-50/40">
                                    <td class="px-3 py-2.5 font-medium">Hội An ⇄ Cảng Cửa Đại đi Cù Lao Chàm</td>
                                    <td class="px-3 py-2.5 text-right font-semibold">200.000₫</td>
                                    <td class="px-3 py-2.5 text-right font-bold text-lotus-700">250.000₫</td>
                                </tr>
                                <tr class="hover:bg-lotus-50/40">
                                    <td class="px-3 py-2.5 font-medium">Đà Nẵng / Hội An ⇄ Huế – Lăng Cô (Trong ngày)</td>
                                    <td class="px-3 py-2.5 text-right font-semibold">1.450.000₫</td>
                                    <td class="px-3 py-2.5 text-right font-bold text-lotus-700">1.750.000₫</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== UX BUILDER SECTION 7: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ ==================== -->
        <section id="tin-tuc" class="bg-gray-50/80 border-y border-gray-100 py-6 md:py-8 scroll-mt-24">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2>Tin tức &amp; Cẩm nang du lịch</h2>
                    <span class="text-[11px] sm:text-xs text-gray-500 hidden sm:inline">Kinh nghiệm thuê xe &amp; khám phá miền Trung</span>
                </div>
                <div id="articles-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- ==================== UX BUILDER SECTION 8: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
        <section id="form-bao-gia" class="flatsome-container py-6 md:py-8 scroll-mt-24">
            <div class="flatsome-section-title">
                <h2>Form yêu cầu đặt xe &amp; Báo giá nhanh</h2>
            </div>

            <div class="bg-white border border-gray-200 rounded-lg shadow-sm overflow-hidden">
                <div class="grid grid-cols-1 lg:grid-cols-12">
                    <!-- Cột thông tin hỗ trợ bên trái -->
                    <div class="lg:col-span-5 bg-gradient-to-br from-lotus-800 to-lotus-600 text-white p-5 sm:p-7 flex flex-col justify-between space-y-5">
                        <div class="space-y-3">
                            <h3 class="text-lg sm:text-xl font-bold leading-snug">Nhận báo giá chính xác chỉ sau 3 phút</h3>
                            <p class="text-xs sm:text-sm text-lotus-100 leading-relaxed">
                                Điền thông tin lịch trình của bạn, đội ngũ điều hành <strong>Hoa Sen Travel</strong> sẽ kiểm tra xe trống và gửi báo giá trọn gói tốt nhất qua Zalo hoặc điện thoại.
                            </p>
                        </div>
                        <div class="space-y-2.5 text-xs sm:text-sm border-t border-white/20 pt-4">
                            <div class="flex items-start gap-2.5">
                                <i class="fa-solid fa-location-dot mt-0.5 text-gold-400"></i>
                                <span><strong>Địa chỉ:</strong> 19 Trần Phú, Hội An, Đà Nẵng</span>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <i class="fa-solid fa-phone text-gold-400"></i>
                                <span><strong>Hotline / Zalo:</strong> <a href="tel:0395994055" class="underline font-bold">0395.994.055</a></span>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <i class="fa-solid fa-globe text-gold-400"></i>
                                <span><strong>Website:</strong> hoasentravel.com</span>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <i class="fa-solid fa-clock text-gold-400"></i>
                                <span><strong>Giờ phục vụ:</strong> Mở cửa 24/24 tất cả các ngày</span>
                            </div>
                        </div>
                    </div>

                    <!-- Cột biểu mẫu bên phải -->
                    <form id="quote-request-form" onsubmit="handleQuoteSubmit(event)" class="lg:col-span-7 p-5 sm:p-7 space-y-4">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                <input type="text" id="q-name" required placeholder="Nhập họ tên của bạn"
                                    class="w-full h-10 px-3 text-sm border border-gray-300 rounded-md focus:outline-none focus:border-lotus-600">
                            </div>
                            <div>
                                <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                <input type="tel" id="q-phone" required placeholder="VD: 0395.994.055"
                                    class="w-full h-10 px-3 text-sm border border-gray-300 rounded-md focus:outline-none focus:border-lotus-600">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1">Chọn dịch vụ / Loại xe *</label>
                                <select id="q-service" required
                                    class="w-full h-10 px-3 text-sm border border-gray-300 rounded-md bg-white focus:outline-none focus:border-lotus-600">
                                    <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái</option>
                                    <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái</option>
                                    <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái</option>
                                    <option value="Thuê xe điện VinFast (VF5, VF6, VF7)">Thuê xe điện VinFast (VF5, VF6, VF7)</option>
                                    <option value="Thuê xe có tài xế (4 - 7 - 16 - 29 chỗ)">Thuê xe có tài xế (4 - 7 - 16 - 29 chỗ)</option>
                                    <option value="Thuê xe Limousine cao cấp">Thuê xe Limousine cao cấp</option>
                                    <option value="Đưa đón sân bay Đà Nẵng">Đưa đón sân bay Đà Nẵng</option>
                                    <option value="Thuê xe đi Hội An - Bà Nà - Huế">Thuê xe đi Hội An - Bà Nà - Huế</option>
                                    <option value="Thuê xe cưới hỏi / Theo tháng">Thuê xe cưới hỏi / Theo tháng</option>
                                </select>
                            </div>
                            <div>
                                <label for="q-date" class="block text-xs font-semibold text-gray-700 mb-1">Ngày nhận xe / Khởi hành</label>
                                <input type="date" id="q-date"
                                    class="w-full h-10 px-3 text-sm border border-gray-300 rounded-md focus:outline-none focus:border-lotus-600">
                            </div>
                        </div>

                        <div>
                            <label for="q-route" class="block text-xs font-semibold text-gray-700 mb-1">Điểm đón &amp; Lịch trình dự kiến</label>
                            <textarea id="q-route" rows="3" placeholder="VD: Đón tại sân bay Đà Nẵng lúc 9h, đi Hội An 2 ngày, cần xe 7 chỗ..."
                                class="w-full p-3 text-sm border border-gray-300 rounded-md focus:outline-none focus:border-lotus-600"></textarea>
                        </div>

                        <div class="flex flex-wrap items-center justify-between gap-3 pt-1">
                            <p class="text-[11px] text-gray-500">Cam kết bảo mật thông tin, báo giá nhanh chóng.</p>
                            <button type="submit"
                                class="w-full sm:w-auto px-6 py-2.5 rounded-md bg-lotus-600 hover:bg-lotus-700 text-white text-sm font-bold shadow-sm transition">
                                <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </section>

        <!-- ==================== UX BUILDER SECTION 9: GOOGLE MAP & FANPAGE TRÊN TRANG CHỦ ==================== -->
        <section id="lien-he" class="bg-gray-50 border-t border-gray-200 py-6 md:py-8 scroll-mt-24">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2>Bản đồ chỉ đường &amp; Fanpage chính thức</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                    <!-- Google Map nhúng trực tiếp ngoài trang chủ -->
                    <div class="lg:col-span-7 bg-white border border-gray-200 rounded-lg overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-2.5 bg-gray-100 border-b border-gray-200 flex items-center justify-between gap-2">
                            <span class="text-xs sm:text-sm font-bold text-gray-800">
                                <i class="fa-solid fa-map-location-dot text-lotus-600 mr-1.5"></i>19 Trần Phú, Hội An, Đà Nẵng
                            </span>
                            <a href="https://maps.google.com/?q=19+Trần+Phú,+Hội+An,+Đà+Nẵng" target="_blank" rel="noopener noreferrer"
                                class="text-[11px] sm:text-xs font-semibold text-lotus-700 hover:underline whitespace-nowrap">
                                Mở Google Maps <i class="fa-solid fa-up-right-from-square ml-0.5 text-[10px]"></i>
                            </a>
                        </div>
                        <div class="w-full h-[320px] sm:h-[360px] flex-1">
                            <iframe
                                title="Bản đồ Hoa Sen Travel - 19 Trần Phú, Hội An, Đà Nẵng"
                                src="https://maps.google.com/maps?q=19%20Tr%E1%BA%A7n%20Ph%C3%BA,%20H%E1%BB%99i%20An,%20Qu%E1%BA%A3ng%20Nam&t=&z=15&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade">
                            </iframe>
                        </div>
                    </div>

                    <!-- Fanpage Facebook nhúng trực tiếp ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white border border-gray-200 rounded-lg overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-2.5 bg-[#1877f2] text-white flex items-center justify-between gap-2">
                            <span class="text-xs sm:text-sm font-bold flex items-center gap-1.5">
                                <i class="fa-brands fa-facebook text-base"></i>Fanpage Hoa Sen Travel
                            </span>
                            <a href="https://www.facebook.com/hoasentravel.xedichvu?locale=vi_VN" target="_blank" rel="noopener noreferrer"
                                class="text-[11px] bg-white text-[#1877f2] font-bold px-2.5 py-1 rounded hover:bg-gray-100 transition whitespace-nowrap">
                                Theo dõi trang
                            </a>
                        </div>
                        <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between gap-3">
                            <!-- Facebook Page Plugin chính thức -->
                            <div class="w-full overflow-hidden rounded border border-gray-100 bg-gray-50 flex justify-center">
                                <iframe
                                    title="Fanpage Hoa Sen Travel Facebook"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fhoasentravel.xedichvu&tabs=timeline&width=420&height=260&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    width="420"
                                    height="260"
                                    style="border:none;overflow:hidden;max-width:100%;"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                                </iframe>
                            </div>
                            <!-- Thẻ thông tin Fanpage trực quan luôn hiển thị rõ ràng -->
                            <div class="flex items-center justify-between gap-3 bg-lotus-50/70 border border-lotus-100 rounded-md p-2.5">
                                <div class="flex items-center gap-2.5 min-w-0">
                                    <img src="https://drive.google.com/thumbnail?id=1WOjBmDEekTrNuItt58t3jQ0U4SvJjn5Y&sz=w200"
                                        alt="Avatar Fanpage Hoa Sen Travel"
                                        onerror="handleDriveImgError(this, '1WOjBmDEekTrNuItt58t3jQ0U4SvJjn5Y', 'HST')"
                                        class="w-10 h-10 rounded-full object-contain bg-white border border-lotus-200 p-0.5 shrink-0">
                                    <div class="min-w-0">
                                        <p class="text-xs font-bold text-gray-900 truncate">Hoa Sen Travel - Xe Dịch Vụ</p>
                                        <p class="text-[11px] text-gray-600 truncate">fb.com/hoasentravel.xedichvu</p>
                                    </div>
                                </div>
                                <a href="https://www.facebook.com/hoasentravel.xedichvu?locale=vi_VN" target="_blank" rel="noopener noreferrer"
                                    class="px-3 py-1.5 rounded bg-[#1877f2] hover:bg-blue-700 text-white text-xs font-semibold whitespace-nowrap shrink-0 transition">
                                    Nhắn tin
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-[#231019] text-gray-300 pt-8 pb-20 md:pb-8 w-full">
        <div class="flatsome-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-6 border-b border-white/10 text-xs sm:text-sm">
                <!-- Cột 1: Thương hiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img src="https://drive.google.com/thumbnail?id=1WOjBmDEekTrNuItt58t3jQ0U4SvJjn5Y&sz=w300"
                            alt="Logo Hoa Sen Travel"
                            onerror="handleDriveImgError(this, '1WOjBmDEekTrNuItt58t3jQ0U4SvJjn5Y', 'HOA SEN')"
                            class="h-10 w-auto bg-white rounded p-1 object-contain">
                        <div>
                            <div class="text-white font-extrabold text-sm">HOA SEN TRAVEL</div>
                            <div class="text-[11px] text-lotus-200">hoasentravel.com</div>
                        </div>
                    </div>
                    <p class="text-xs text-gray-400 leading-relaxed">
                        Chuyên dịch vụ thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, thuê xe có tài xế 4-29 chỗ, Limousine và đưa đón sân bay Đà Nẵng – Hội An – Huế uy tín.
                    </p>
                </div>

                <!-- Cột 2: Liên hệ -->
                <div class="space-y-2">
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider pb-1 border-b border-lotus-600 inline-block">Thông tin liên hệ</h4>
                    <p class="text-xs"><i class="fa-solid fa-location-dot text-lotus-500 mr-2"></i>19 Trần Phú, Hội An, Đà Nẵng</p>
                    <p class="text-xs"><i class="fa-solid fa-phone text-lotus-500 mr-2"></i>Hotline: <a href="tel:0395994055" class="text-white font-semibold hover:text-lotus-200">0395.994.055</a></p>
                    <p class="text-xs"><i class="fa-solid fa-globe text-lotus-500 mr-2"></i>Website: hoasentravel.com</p>
                    <p class="text-xs"><i class="fa-brands fa-facebook text-lotus-500 mr-2"></i><a href="https://www.facebook.com/hoasentravel.xedichvu?locale=vi_VN" target="_blank" rel="noopener noreferrer" class="hover:text-white">Fanpage Hoa Sen Travel</a></p>
                </div>

                <!-- Cột 3: Danh mục nhanh -->
                <div class="space-y-2">
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider pb-1 border-b border-lotus-600 inline-block">Danh mục dịch vụ</h4>
                    <ul class="space-y-1.5 text-xs">
                        <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('4-cho')" class="hover:text-white transition">Thuê xe 4 chỗ – 5 chỗ tự lái</a></li>
                        <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('7-cho')" class="hover:text-white transition">Thuê xe 7 chỗ tự lái</a></li>
                        <li><a href="#thue-xe-tu-lai" onclick="selectSelfDriveTab('xe-dien')" class="hover:text-white transition">Thuê xe điện VinFast</a></li>
                        <li><a href="#thue-xe-co-tai" class="hover:text-white transition">Thuê xe có tài xế &amp; Limousine</a></li>
                        <li><a href="#dich-vu-tuyen-diem" class="hover:text-white transition">Đưa đón sân bay Đà Nẵng</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Cam kết -->
                <div class="space-y-2">
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider pb-1 border-b border-lotus-600 inline-block">Chính sách &amp; Hỗ trợ</h4>
                    <ul class="space-y-1.5 text-xs text-gray-400">
                        <li>• Thủ tục thuê xe tự lái đơn giản, nhanh gọn</li>
                        <li>• Giao nhận xe tận nơi sân bay, khách sạn</li>
                        <li>• Hợp đồng rõ ràng, xuất hóa đơn VAT</li>
                        <li>• Hỗ trợ kỹ thuật và đổi xe 24/7</li>
                    </ul>
                </div>
            </div>

            <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-400">
                <p>© 2026 <strong>Hoa Sen Travel (hoasentravel.com)</strong>. Bản quyền thuộc về Hoa Sen Travel.</p>
                <p>Địa chỉ: 19 Trần Phú, Hội An, Đà Nẵng • Hotline: 0395.994.055</p>
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE ==================== -->
    <!-- Tương thích hoàn hảo trên máy tính (cột nổi góc phải) và điện thoại (thanh gọn đáy màn hình) -->
    <!-- Giao diện Máy tính -->
    <div class="hidden md:flex fixed right-4 bottom-5 z-40 flex-col gap-2.5 items-end">
        <a href="https://zalo.me/0395994055" target="_blank" rel="noopener noreferrer"
            class="flex items-center gap-2 pl-3 pr-3.5 py-2 rounded-full bg-[#0068ff] hover:bg-[#0054d1] text-white shadow-lg transition transform hover:-translate-y-0.5">
            <span class="w-7 h-7 rounded-full bg-white text-[#0068ff] font-extrabold text-[11px] flex items-center justify-center">Zalo</span>
            <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>
        <a href="https://www.facebook.com/hoasentravel.xedichvu?locale=vi_VN" target="_blank" rel="noopener noreferrer"
            class="flex items-center gap-2 pl-3 pr-3.5 py-2 rounded-full bg-[#1877f2] hover:bg-[#1360c7] text-white shadow-lg transition transform hover:-translate-y-0.5">
            <span class="w-7 h-7 rounded-full bg-white text-[#1877f2] flex items-center justify-center"><i class="fa-brands fa-facebook-f text-sm"></i></span>
            <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>
        <a href="tel:0395994055"
            class="pulse-hotline flex items-center gap-2 pl-3 pr-4 py-2 rounded-full bg-lotus-600 hover:bg-lotus-700 text-white shadow-lg transition transform hover:-translate-y-0.5">
            <span class="w-7 h-7 rounded-full bg-white text-lotus-600 flex items-center justify-center"><i class="fa-solid fa-phone-volume text-sm"></i></span>
            <span class="text-xs font-bold whitespace-nowrap">0395.994.055</span>
        </a>
    </div>

    <!-- Giao diện Điện thoại: Thanh liên hệ nổi gọn đẹp không tràn viền -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-gray-200 shadow-[0_-4px_12px_rgba(0,0,0,0.08)] px-2 py-1.5">
        <div class="grid grid-cols-3 gap-1.5">
            <a href="https://zalo.me/0395994055" target="_blank" rel="noopener noreferrer"
                class="flex items-center justify-center gap-1.5 py-2 rounded-md bg-[#0068ff] text-white text-xs font-bold">
                <span class="font-extrabold text-[11px] bg-white text-[#0068ff] px-1 rounded">Z</span>
                <span>Zalo</span>
            </a>
            <a href="https://www.facebook.com/hoasentravel.xedichvu?locale=vi_VN" target="_blank" rel="noopener noreferrer"
                class="flex items-center justify-center gap-1.5 py-2 rounded-md bg-[#1877f2] text-white text-xs font-bold">
                <i class="fa-brands fa-facebook-f text-xs"></i>
                <span>Facebook</span>
            </a>
            <a href="tel:0395994055"
                class="flex items-center justify-center gap-1.5 py-2 rounded-md bg-lotus-600 text-white text-xs font-bold">
                <i class="fa-solid fa-phone text-xs"></i>
                <span>Hotline</span>
            </a>
        </div>
    </div>

    <!-- ==================== NGĂN KÉO GIỎ HÀNG CHUẨN FLATSOME ==================== -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-[75] hidden" onclick="closeCartDrawer()"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 h-full w-[340px] max-w-[92vw] bg-white z-[85] transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 bg-lotus-700 text-white">
            <h3 class="font-bold text-sm uppercase tracking-wide"><i class="fa-solid fa-bag-shopping mr-2"></i>Giỏ đặt xe của bạn</h3>
            <button type="button" onclick="closeCartDrawer()" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full hover:bg-lotus-800 flex items-center justify-center">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>
        <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm font-bold">
                <span class="text-gray-700">Tạm tính:</span>
                <span id="cart-total-price" class="text-lotus-700 text-base">0₫</span>
            </div>
            <button type="button" onclick="checkoutFromCart()"
                class="w-full py-2.5 rounded-md bg-lotus-600 hover:bg-lotus-700 text-white text-sm font-bold transition">
                Gửi yêu cầu đặt xe ngay
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL CHI TIẾT XE / DỊCH VỤ (QUICK VIEW FLATSOME) ==================== -->
    <div id="product-modal" class="fixed inset-0 bg-black/60 z-[90] hidden items-center justify-center p-3 sm:p-4" onclick="if(event.target===this) closeProductModal()">
        <div class="bg-white rounded-lg max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeProductModal()" aria-label="Đóng"
                class="absolute top-2.5 right-2.5 z-10 w-8 h-8 rounded-full bg-white/90 hover:bg-lotus-600 hover:text-white text-gray-700 shadow flex items-center justify-center transition">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="product-modal-body" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== MODAL ĐỌC BÀI VIẾT TIN TỨC ==================== -->
    <div id="article-modal" class="fixed inset-0 bg-black/60 z-[90] hidden items-center justify-center p-3 sm:p-4" onclick="if(event.target===this) closeArticleModal()">
        <div class="bg-white rounded-lg max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeArticleModal()" aria-label="Đóng bài viết"
                class="absolute top-2.5 right-2.5 z-10 w-8 h-8 rounded-full bg-white/90 hover:bg-lotus-600 hover:text-white text-gray-700 shadow flex items-center justify-center transition">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="article-modal-body" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
    <div id="toast-box" class="fixed top-16 right-3 z-[100] hidden max-w-xs bg-gray-900 text-white text-xs sm:text-sm px-4 py-3 rounded-lg shadow-xl border-l-4 border-lotus-500"></div>

    <!-- ==================== JAVASCRIPT QUẢN LÝ DỮ LIỆU & TƯƠNG TÁC ==================== -->
    <script>
        /**
         * Hàm tạo URL ảnh Google Drive tối ưu hiển thị nhanh và có cơ chế dự phòng đa tầng
         */
        function getDriveImgUrl(id, size = 'w800') {
            return `https://drive.google.com/thumbnail?id=${id}&sz=${size}`;
        }

        function handleDriveImgError(imgEl, driveId, label) {
            const step = Number(imgEl.dataset.errStep || 0);
            if (step === 0) {
                imgEl.dataset.errStep = '1';
                imgEl.src = `https://lh3.googleusercontent.com/d/${driveId}=w800`;
            } else if (step === 1) {
                imgEl.dataset.errStep = '2';
                imgEl.src = `https://placehold.co/600x450/fce7f0/be185d?text=${encodeURIComponent(label || 'Hoa Sen Travel')}`;
            }
        }

        /**
         * Định dạng tiền tệ chuẩn Việt Nam (Flatsome WooCommerce)
         */
        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + '₫';
        }

        /**
         * Toàn bộ dữ liệu sản phẩm & dịch vụ theo đúng danh mục, tên xe và ảnh thực tế người dùng cung cấp
         */
        const PRODUCTS = [
            // --- THUÊ XE 4 CHỖ TỰ LÁI ---
            {
                id: 'tl-vios-2021',
                name: 'XE VIOS 2021 AT',
                group: 'tu-lai',
                subCategory: '4-cho',
                subCategoryLabel: 'Thuê xe 4 chỗ tự lái',
                transmission: 'AT',
                transmissionLabel: 'Số tự động (AT) / Có hỗ trợ số sàn',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                originalPrice: 800000,
                salePrice: 680000,
                unit: '/ngày',
                discount: 15,
                seats: '4 chỗ (Sedan)',
                fuel: 'Xăng - Tiết kiệm nhiên liệu',
                desc: 'Toyota Vios 2021 số tự động đời mới, điều hòa mát sâu, cốp rộng rãi, vận hành êm ái phù hợp đi công tác hoặc du lịch gia đình quanh Đà Nẵng – Hội An.'
            },
            {
                id: 'tl-cerato-2020',
                name: 'XE KIA CERATO 2020 AT',
                group: 'tu-lai',
                subCategory: '4-cho',
                subCategoryLabel: 'Thuê xe 4 chỗ tự lái',
                transmission: 'AT',
                transmissionLabel: 'Số tự động (AT)',
                driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
                originalPrice: 850000,
                salePrice: 720000,
                unit: '/ngày',
                discount: 15,
                seats: '4 chỗ (Sedan hạng C)',
                fuel: 'Xăng - 1.6L',
                desc: 'Kia Cerato 2020 AT thiết kế thể thao trẻ trung, nội thất ghế da cao cấp, màn hình giải trí và camera lùi sắc nét, mang lại trải nghiệm lái đầm chắc.'
            },
            {
                id: 'tl-mazda3-2019',
                name: 'XE MAZDA 3 2019',
                group: 'tu-lai',
                subCategory: '4-cho',
                subCategoryLabel: 'Thuê xe 4 chỗ tự lái',
                transmission: 'AT',
                transmissionLabel: 'Số tự động (AT)',
                driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
                originalPrice: 850000,
                salePrice: 730000,
                unit: '/ngày',
                discount: 14,
                seats: '4 chỗ (Sedan)',
                fuel: 'Xăng - SkyActiv',
                desc: 'Mazda 3 2019 kiểu dáng Kodo sang trọng, cửa sổ trời thoáng đãng, tiết kiệm xăng vượt trội trên mọi cung đường ven biển Đà Nẵng – Hội An.'
            },
            {
                id: 'tl-elantra-2020',
                name: 'XE ELANTRA 2020 AT',
                group: 'tu-lai',
                subCategory: '4-cho',
                subCategoryLabel: 'Thuê xe 4 chỗ tự lái',
                transmission: 'AT',
                transmissionLabel: 'Số tự động (AT)',
                driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
                originalPrice: 850000,
                salePrice: 720000,
                unit: '/ngày',
                discount: 15,
                seats: '4 chỗ (Sedan hạng C)',
                fuel: 'Xăng',
                desc: 'Hyundai Elantra 2020 AT khoang hành khách rộng rãi, cách âm tốt, trang bị 3 chế độ lái linh hoạt, xe được bảo dưỡng định kỳ sạch sẽ trước khi giao.'
            },

            // --- THUÊ XE 5 CHỖ TỰ LÁI ---
            {
                id: 'tl-peugeot-3008',
                name: 'XE PEUGEOT 3008 2020',
                group: 'tu-lai',
                subCategory: '5-cho',
                subCategoryLabel: 'Thuê xe 5 chỗ tự lái',
                transmission: 'AT',
                transmissionLabel: 'Số tự động (AT)',
                driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
                originalPrice: 1250000,
                salePrice: 1050000,
                unit: '/ngày',
                discount: 16,
                seats: '5 chỗ (SUV Châu Âu)',
                fuel: 'Xăng Turbo',
                desc: 'Peugeot 3008 2020 SUV gầm cao phong cách Pháp sang trọng, khoang lái i-Cockpit hiện đại, cửa sổ trời toàn cảnh Panorama lý tưởng cho chuyến du lịch đẳng cấp.'
            },
            {
                id: 'tl-cx5-2021',
                name: 'XE CX5 2021',
                group: 'tu-lai',
                subCategory: '5-cho',
                subCategoryLabel: 'Thuê xe 5 chỗ tự lái',
                transmission: 'AT',
                transmissionLabel: 'Số tự động (AT)',
                driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
                originalPrice: 1150000,
                salePrice: 980000,
                unit: '/ngày',
                discount: 15,
                seats: '5 chỗ (SUV)',
                fuel: 'Xăng - 2.0L',
                desc: 'Mazda CX-5 2021 gầm cao êm ái, cốp điện tiện lợi, hệ thống an toàn chủ động, vượt đèo Hải Vân đi Huế – Lăng Cô cực kỳ mượt mà.'
            },
            {
                id: 'tl-cx3-2023',
                name: 'XE MAZDA CX-3 2023',
                group: 'tu-lai',
                subCategory: '5-cho',
                subCategoryLabel: 'Thuê xe 5 chỗ tự lái',
                transmission: 'AT',
                transmissionLabel: 'Số tự động (AT)',
                driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
                originalPrice: 1000000,
                salePrice: 860000,
                unit: '/ngày',
                discount: 14,
                seats: '5 chỗ (Crossover)',
                fuel: 'Xăng - 1.5L',
                desc: 'Mazda CX-3 đời 2023 mới tinh, kích thước nhỏ gọn linh hoạt trong phố cổ Hội An, tích hợp màn hình HUD và Apple CarPlay/Android Auto.'
            },
            {
                id: 'tl-sonet-2023',
                name: 'XE KIA SONET 2023',
                group: 'tu-lai',
                subCategory: '5-cho',
                subCategoryLabel: 'Thuê xe 5 chỗ tự lái',
                transmission: 'AT',
                transmissionLabel: 'Số tự động (AT)',
                driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
                originalPrice: 950000,
                salePrice: 820000,
                unit: '/ngày',
                discount: 14,
                seats: '5 chỗ (SUV đô thị)',
                fuel: 'Xăng - 1.5L',
                desc: 'Kia Sonet 2023 gầm cao thời trang, dễ lái cho cả nam và nữ, tiết kiệm nhiên liệu và đầy đủ trang bị giải trí tiện nghi.'
            },

            // --- THUÊ XE 7 CHỖ TỰ LÁI ---
            {
                id: 'tl-sedona-2019',
                name: 'XE SEDONA 2019',
                group: 'tu-lai',
                subCategory: '7-cho',
                subCategoryLabel: 'Thuê xe 7 chỗ tự lái',
                transmission: 'AT',
                transmissionLabel: 'Số tự động (AT)',
                driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
                originalPrice: 1450000,
                salePrice: 1250000,
                unit: '/ngày',
                discount: 14,
                seats: '7 chỗ (MPV cỡ lớn)',
                fuel: 'Dầu Diesel tiết kiệm',
                desc: 'Kia Sedona 2019 cửa lùa điện tự động, khoang ghế thương gia siêu rộng, khoang hành lý chứa thoải mái 6-7 vali lớn cho cả gia đình.'
            },
            {
                id: 'tl-xpander-2022',
                name: 'XE XPANDER 2022 AT',
                group: 'tu-lai',
                subCategory: '7-cho',
                subCategoryLabel: 'Thuê xe 7 chỗ tự lái',
                transmission: 'MT',
                transmissionLabel: 'Số tự động (AT) & Có bản số sàn (MT)',
                driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
                originalPrice: 1050000,
                salePrice: 900000,
                unit: '/ngày',
                discount: 14,
                seats: '7 chỗ (MPV)',
                fuel: 'Xăng - Siêu tiết kiệm',
                desc: 'Mitsubishi Xpander 2022 AT gầm cao 225mm, điều hòa 2 giàn lạnh sâu, là mẫu xe 7 chỗ được gia đình thuê nhiều nhất tại Đà Nẵng – Hội An.'
            },
            {
                id: 'tl-carnival-2022',
                name: 'XE CARNIVAL 2022',
                group: 'tu-lai',
                subCategory: '7-cho',
                subCategoryLabel: 'Thuê xe 7 chỗ tự lái',
                transmission: 'AT',
                transmissionLabel: 'Số tự động (AT)',
                driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
                originalPrice: 2000000,
                salePrice: 1750000,
                unit: '/ngày',
                discount: 13,
                seats: '7 chỗ (SUV đô thị hạng sang)',
                fuel: 'Dầu Diesel 2.2L',
                desc: 'Kia Carnival 2022 đẳng cấp hạng thương gia, ghế ngồi êm ái rộng rãi, cửa lùa điện thông minh, phù hợp đón tiếp đối tác và du lịch gia đình cao cấp.'
            },
            {
                id: 'tl-sorento-2021',
                name: 'XE KIA SORENTO 2021',
                group: 'tu-lai',
                subCategory: '7-cho',
                subCategoryLabel: 'Thuê xe 7 chỗ tự lái',
                transmission: 'AT',
                transmissionLabel: 'Số tự động (AT)',
                driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
                originalPrice: 1400000,
                salePrice: 1190000,
                unit: '/ngày',
                discount: 15,
                seats: '7 chỗ (SUV)',
                fuel: 'Dầu / Xăng',
                desc: 'Kia Sorento 2021 thế hệ mới ngoại hình mạnh mẽ, trang bị camera 360 độ, cửa sổ trời Panorama và nội thất da cao cấp.'
            },

            // --- THUÊ XE ĐIỆN VINFAST ---
            {
                id: 'tl-vf5',
                name: 'Vinfast VF5',
                group: 'tu-lai',
                subCategory: 'xe-dien',
                subCategoryLabel: 'Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)',
                transmission: 'AT',
                transmissionLabel: 'Xe điện tự động',
                driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
                originalPrice: 800000,
                salePrice: 690000,
                unit: '/ngày',
                discount: 14,
                seats: '5 chỗ (SUV điện đô thị)',
                fuel: 'Thuần điện VinFast',
                desc: 'VinFast VF5 vận hành êm ái không tiếng ồn, không mùi xăng, cực kỳ tiết kiệm chi phí di chuyển trong thành phố Đà Nẵng và Hội An.'
            },
            {
                id: 'tl-vf6',
                name: 'Vinfast VF6',
                group: 'tu-lai',
                subCategory: 'xe-dien',
                subCategoryLabel: 'Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)',
                transmission: 'AT',
                transmissionLabel: 'Xe điện tự động',
                driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
                originalPrice: 1050000,
                salePrice: 890000,
                unit: '/ngày',
                discount: 15,
                seats: '5 chỗ (SUV điện hạng B)',
                fuel: 'Thuần điện VinFast',
                desc: 'VinFast VF6 thiết kế hiện đại, tăng tốc mượt mà, trợ lý ảo tiếng Việt thông minh, mạng lưới trạm sạc phủ khắp Đà Nẵng – Hội An – Huế.'
            },
            {
                id: 'tl-vf7',
                name: 'Vinfast VF7',
                group: 'tu-lai',
                subCategory: 'xe-dien',
                subCategoryLabel: 'Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)',
                transmission: 'AT',
                transmissionLabel: 'Xe điện tự động',
                driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
                originalPrice: 1350000,
                salePrice: 1150000,
                unit: '/ngày',
                discount: 15,
                seats: '5 chỗ (SUV điện hạng C)',
                fuel: 'Thuần điện VinFast',
                desc: 'VinFast VF7 thiết kế tương lai đầy cuốn hút, trần kính toàn cảnh thoáng rộng, công nghệ hỗ trợ lái ADAS tiên tiến mang lại hành trình an toàn tuyệt đối.'
            },

            // --- THUÊ XE CÓ TÀI XẾ ---
            {
                id: 'ct-4cho',
                name: 'Thuê xe 4 chỗ có tài',
                group: 'co-tai',
                subCategory: 'co-tai',
                subCategoryLabel: 'Thuê xe có tài xế',
                driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
                originalPrice: 1100000,
                salePrice: 950000,
                unit: '/ngày',
                discount: 14,
                seats: '4 chỗ kèm tài xế',
                fuel: 'Đã gồm xăng & phí cầu đường',
                desc: 'Dịch vụ xe 4 chỗ có tài xế (Vios, Accent, Cerato, Mazda 3) đời mới, tài xế lịch sự, đúng giờ, hỗ trợ đưa đón tận khách sạn.'
            },
            {
                id: 'ct-7cho',
                name: 'Thuê xe 7 chỗ có tài',
                group: 'co-tai',
                subCategory: 'co-tai',
                subCategoryLabel: 'Thuê xe có tài xế',
                driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
                originalPrice: 1350000,
                salePrice: 1150000,
                unit: '/ngày',
                discount: 15,
                seats: '7 chỗ kèm tài xế',
                fuel: 'Đã gồm nhiên liệu & tài xế',
                desc: 'Xe 7 chỗ (Xpander, Innova, Fortuner, Sedona, Carnival) kèm tài xế chuyên nghiệp, không gian rộng rãi cho nhóm bạn và gia đình.'
            },
            {
                id: 'ct-16cho',
                name: 'Thuê xe 16 chỗ',
                group: 'co-tai',
                subCategory: 'co-tai',
                subCategoryLabel: 'Thuê xe có tài xế',
                driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
                originalPrice: 1850000,
                salePrice: 1590000,
                unit: '/ngày',
                discount: 14,
                seats: '16 chỗ (Ford Transit / Solati)',
                fuel: 'Trọn gói tài xế & nhiên liệu',
                desc: 'Xe 16 chỗ Ford Transit & Hyundai Solati đời mới, ghế ngả êm ái, khoang hành lý rộng, phục vụ đoàn du lịch và công ty.'
            },
            {
                id: 'ct-29cho',
                name: 'Thuê xe 29 chỗ',
                group: 'co-tai',
                subCategory: 'co-tai',
                subCategoryLabel: 'Thuê xe có tài xế',
                driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
                originalPrice: 2800000,
                salePrice: 2450000,
                unit: '/ngày',
                discount: 13,
                seats: '29 chỗ (Thaco / Universe Mini)',
                fuel: 'Trọn gói tài xế & nhiên liệu',
                desc: 'Xe du lịch 29 chỗ bầu hơi êm ái, micro karaoke, điều hòa mát lạnh, thích hợp cho tour đoàn, hội nghị và sự kiện.'
            },
            {
                id: 'ct-limousine',
                name: 'Thuê xe Limousine cao cấp',
                group: 'co-tai',
                subCategory: 'co-tai',
                subCategoryLabel: 'Thuê xe có tài xế',
                driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
                originalPrice: 3200000,
                salePrice: 2790000,
                unit: '/ngày',
                discount: 13,
                seats: '9 - 11 chỗ Limousine VIP',
                fuel: 'Trọn gói tài xế VIP',
                desc: 'Xe Limousine DCar hạng thương gia trang bị ghế massage, TV màn hình lớn, Wi-Fi tốc độ cao, cổng sạc USB từng ghế.'
            },

            // --- DỊCH VỤ & TUYẾN ĐIỂM ---
            {
                id: 'dv-sanbay',
                name: 'Đưa đón sân bay Đà Nẵng',
                group: 'dich-vu',
                subCategory: 'dich-vu',
                subCategoryLabel: 'Dịch vụ & Tuyến điểm',
                driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
                originalPrice: 300000,
                salePrice: 250000,
                unit: '/chuyến',
                discount: 17,
                seats: 'Xe riêng 4 - 7 - 16 chỗ',
                fuel: 'Trọn gói đón tận cửa ga',
                desc: 'Dịch vụ đưa đón sân bay Đà Nẵng ⇄ Hội An / Trung tâm Đà Nẵng 24/7. Tài xế cầm bảng tên đón tận sảnh, theo dõi giờ bay miễn phí chờ.'
            },
            {
                id: 'dv-hoian',
                name: 'Thuê xe đi Hội An – Cù Lao Chàm',
                group: 'dich-vu',
                subCategory: 'dich-vu',
                subCategoryLabel: 'Dịch vụ & Tuyến điểm',
                driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
                originalPrice: 650000,
                salePrice: 550000,
                unit: '/chuyến',
                discount: 15,
                seats: 'Xe riêng 4 - 7 - 16 chỗ',
                fuel: 'Trọn gói đi về trong ngày',
                desc: 'Đưa đón tham quan Phố cổ Hội An, Rừng dừa Bảy Mẫu, Cảng Cửa Đại đi đảo Cù Lao Chàm. Chủ động giờ giấc, không ghép khách.'
            },
            {
                id: 'dv-bana',
                name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
                group: 'dich-vu',
                subCategory: 'dich-vu',
                subCategoryLabel: 'Dịch vụ & Tuyến điểm',
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                originalPrice: 880000,
                salePrice: 750000,
                unit: '/2 chiều',
                discount: 15,
                seats: 'Xe riêng 4 - 7 - 16 chỗ',
                fuel: 'Trọn gói chờ đón tận nơi',
                desc: 'Đưa đón tận cổng Khu du lịch Sun World Bà Nà Hills & Công viên Suối khoáng nóng Núi Thần Tài. Hỗ trợ đặt vé cáp treo giá tốt.'
            },
            {
                id: 'dv-hue',
                name: 'Thuê xe đi Huế – Lăng Cô',
                group: 'dich-vu',
                subCategory: 'dich-vu',
                subCategoryLabel: 'Dịch vụ & Tuyến điểm',
                driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
                originalPrice: 1700000,
                salePrice: 1450000,
                unit: '/ngày',
                discount: 15,
                seats: 'Xe riêng 4 - 7 - 16 chỗ',
                fuel: 'Trọn gói qua Đèo Hải Vân / Hầm',
                desc: 'Hành trình khám phá Đèo Hải Vân, Vịnh Lăng Cô, Đầm Lập An, Đại Nội Huế, Chùa Thiên Mụ, Lăng Khải Định bằng xe riêng thoải mái.'
            },
            {
                id: 'dv-cuoi',
                name: 'Thuê xe cưới hỏi / Sự kiện',
                group: 'dich-vu',
                subCategory: 'dich-vu',
                subCategoryLabel: 'Dịch vụ & Tuyến điểm',
                driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
                originalPrice: 1800000,
                salePrice: 1500000,
                unit: '/gói',
                discount: 17,
                seats: 'Xe hoa 4 chỗ & đoàn 7-29 chỗ',
                fuel: 'Bao gồm trang trí cơ bản',
                desc: 'Cung cấp xe hoa sang trọng đời mới và đoàn xe đưa đón họ hàng 7-16-29 chỗ cho lễ cưới hỏi, hội nghị, sự kiện tại Đà Nẵng – Hội An.'
            },
            {
                id: 'dv-thang',
                name: 'Thuê xe theo tháng',
                group: 'dich-vu',
                subCategory: 'dich-vu',
                subCategoryLabel: 'Dịch vụ & Tuyến điểm',
                driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
                originalPrice: 16500000,
                salePrice: 14500000,
                unit: '/tháng',
                discount: 12,
                seats: '4 - 7 - 16 chỗ (Tự lái / Có tài)',
                fuel: 'Hợp đồng linh hoạt, VAT',
                desc: 'Gói thuê xe theo tháng giá ưu đãi dành cho doanh nghiệp, chuyên gia nước ngoài và cá nhân công tác dài hạn tại Đà Nẵng – Quảng Nam.'
            }
        ];

        /**
         * Danh mục các bài viết trang chủ
         */
        const ARTICLES = [
            {
                id: 'art-1',
                title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng – Hội An tiết kiệm và an toàn nhất',
                date: '15/12/2026',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                excerpt: 'Tổng hợp thủ tục thuê xe tự lái nhanh gọn, cách kiểm tra xe khi bàn giao và những cung đường đẹp nhất nối liền Đà Nẵng – Hội An.',
                content: 'Thuê xe tự lái tại Đà Nẵng – Hội An giúp bạn hoàn toàn chủ động về thời gian và lịch trình tham quan. Tại Hoa Sen Travel, thủ tục vô cùng đơn giản chỉ cần CCCD gắn chip và GPLX hạng B1/B2. Trước khi nhận xe, nhân viên sẽ bàn giao biên bản rõ ràng, quay video tình trạng xe minh bạch để khách hàng an tâm trên suốt hành trình.'
            },
            {
                id: 'art-2',
                title: 'Lịch trình du lịch Hội An – Bà Nà Hills – Huế 3 ngày 2 đêm bằng xe riêng',
                date: '10/12/2026',
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                excerpt: 'Gợi ý lịch trình chuẩn đẹp cho gia đình kết hợp xe có tài xế Hoa Sen Travel: đi Cầu Vàng Bà Nà, ngắm phố cổ Hội An và vượt đèo Hải Vân ra Huế.',
                content: 'Ngày 1: Đón sân bay Đà Nẵng, tham quan Ngũ Hành Sơn và nhận phòng Hội An, dạo phố đèn lồng buổi tối. Ngày 2: Xe riêng đón đi Bà Nà Hills trọn ngày, check-in Cầu Vàng và Làng Pháp. Ngày 3: Xuất phát sớm qua Đèo Hải Vân, dừng chụp ảnh tại Vịnh Lăng Cô và khám phá Đại Nội Huế trước khi trở về.'
            },
            {
                id: 'art-3',
                title: 'Có nên thuê xe điện VinFast VF5, VF6, VF7 đi du lịch miền Trung?',
                date: '05/12/2026',
                driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
                excerpt: 'Đánh giá thực tế chi phí vận hành, độ êm ái và hệ thống trạm sạc VinFast dày đặc từ Đà Nẵng đến Hội An và Lăng Cô.',
                content: 'Xe điện VinFast VF5, VF6, VF7 đang trở thành xu hướng được nhiều du khách lựa chọn nhờ cảm giác lái mượt mà, cabin yên tĩnh và đặc biệt không mùi xăng gây say xe. Hiện tại hệ thống trạm sạc nhanh VinFast đã phủ dày đặc tại trung tâm Đà Nẵng, bãi biển Mỹ Khê và Phố cổ Hội An, giúp bạn di chuyển hoàn toàn thoải mái.'
            },
            {
                id: 'art-4',
                title: 'Bảng giá & lưu ý khi đặt xe đưa đón sân bay Đà Nẵng đi Hội An 24/7',
                date: '01/12/2026',
                driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
                excerpt: 'Cách đặt xe riêng đón tận cửa ga sân bay Đà Nẵng chỉ từ 250.000₫/chuyến, không chờ đợi, không phát sinh phụ phí ban đêm.',
                content: 'Khoảng cách từ Sân bay Quốc tế Đà Nẵng về trung tâm Hội An khoảng 30km (45 phút di chuyển). Đặt trước xe riêng tại Hoa Sen Travel giúp bạn tiết kiệm đến 30% so với taxi thông thường. Tài xế luôn cập nhật mã chuyến bay, hỗ trợ hành lý và phục vụ cả những chuyến bay sáng sớm 4h00 hoặc đêm muộn.'
            }
        ];

        // Trạng thái ứng dụng
        let activeSelfDriveTab = 'all';
        let cart = [];
        let currentBannerIdx = 0;
        let bannerTimer = null;

        /**
         * Tạo HTML cho 1 thẻ sản phẩm chuẩn Flatsome
         * - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền
         * - % giảm giá ở góc trái bên trên
         * - Giá gốc gạch ngang + giá giảm nổi bật
         */
        function createFlatsomeProductCard(p) {
            return `
                <article id="card-${p.id}" class="product-card bg-white border border-gray-200/90 rounded-md overflow-hidden hover:shadow-md transition flex flex-col justify-between">
                    <div>
                        <div class="product-thumb-box cursor-pointer" onclick="openProductModal('${p.id}')">
                            <span class="flatsome-sale-badge">-${p.discount}%</span>
                            <img src="${getDriveImgUrl(p.driveId, 'w800')}"
                                alt="${p.name}"
                                loading="lazy"
                                onerror="handleDriveImgError(this, '${p.driveId}', '${p.name}')">
                        </div>
                        <div class="p-2.5 sm:p-3 text-center space-y-1">
                            <p class="text-[10px] text-gray-400 uppercase tracking-wide truncate">${p.subCategoryLabel}</p>
                            <h3 class="flatsome-product-title cursor-pointer hover:text-lotus-700 transition" onclick="openProductModal('${p.id}')">
                                ${p.name}
                            </h3>
                            <div class="flex flex-wrap items-baseline justify-center gap-x-1.5 gap-y-0.5 pt-0.5">
                                <span class="text-[11px] text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                                <span class="text-[12.5px] sm:text-[13.5px] font-bold text-lotus-700">${formatVND(p.salePrice)}<span class="text-[10px] font-normal text-gray-500">${p.unit}</span></span>
                            </div>
                        </div>
                    </div>
                    <div class="px-2.5 pb-2.5 sm:px-3 sm:pb-3 pt-1 flex items-center gap-1.5">
                        <button type="button" onclick="addToCart('${p.id}')"
                            class="flex-1 py-1.5 px-2 rounded bg-lotus-600 hover:bg-lotus-700 text-white text-[11px] font-semibold transition text-center whitespace-nowrap">
                            <i class="fa-solid fa-cart-plus mr-1 text-[10px]"></i>Đặt xe
                        </button>
                        <button type="button" onclick="openProductModal('${p.id}')"
                            class="py-1.5 px-2 rounded border border-gray-300 hover:border-lotus-600 hover:text-lotus-700 text-gray-600 text-[11px] font-medium transition whitespace-nowrap">
                            Chi tiết
                        </button>
                    </div>
                </article>
            `;
        }

        /**
         * Hiển thị danh mục Thuê xe tự lái theo nhóm con gọn đẹp
         */
        function renderSelfDriveProducts(tab = 'all', transmissionFilter = 'all') {
            const container = document.getElementById('self-drive-container');
            const subFilterBox = document.getElementById('transmission-subfilter');
            const selfDriveItems = PRODUCTS.filter(p => p.group === 'tu-lai');

            if (tab === 'hop-so') {
                subFilterBox.classList.remove('hidden');
                const filtered = selfDriveItems.filter(p => {
                    if (transmissionFilter === 'all') return true;
                    return p.transmission === transmissionFilter;
                });
                container.innerHTML = `
                    <div>
                        <h3 class="text-xs sm:text-sm font-bold text-gray-700 uppercase mb-2.5 flex items-center gap-1.5">
                            <span class="w-1.5 h-4 bg-lotus-600 rounded-sm inline-block"></span>
                            Thuê xe số sàn / Số tự động (${filtered.length} xe)
                        </h3>
                        <div class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4">
                            ${filtered.map(createFlatsomeProductCard).join('')}
                        </div>
                    </div>
                `;
                return;
            }

            subFilterBox.classList.add('hidden');

            if (tab === 'all') {
                // Hiển thị rõ ràng từng nhóm con chuẩn Flatsome UX Builder
                const sections = [
                    { key: '4-cho', title: 'Thuê xe 4 chỗ tự lái' },
                    { key: '5-cho', title: 'Thuê xe 5 chỗ tự lái' },
                    { key: '7-cho', title: 'Thuê xe 7 chỗ tự lái' },
                    { key: 'xe-dien', title: 'Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)' }
                ];
                container.innerHTML = sections.map(sec => {
                    const list = selfDriveItems.filter(p => p.subCategory === sec.key);
                    return `
                        <div class="pt-1">
                            <div class="flex items-center justify-between mb-2.5">
                                <h3 class="text-xs sm:text-sm font-bold text-gray-800 uppercase flex items-center gap-1.5">
                                    <span class="w-1.5 h-4 bg-lotus-600 rounded-sm inline-block"></span>
                                    ${sec.title}
                                </h3>
                                <button type="button" onclick="selectSelfDriveTab('${sec.key}')" class="text-[11px] font-semibold text-lotus-700 hover:underline whitespace-nowrap">
                                    Xem riêng mục này →
                                </button>
                            </div>
                            <div class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4">
                                ${list.map(createFlatsomeProductCard).join('')}
                            </div>
                        </div>
                    `;
                }).join('');
            } else {
                const filtered = selfDriveItems.filter(p => p.subCategory === tab);
                const label = filtered[0] ? filtered[0].subCategoryLabel : 'Thuê xe tự lái';
                container.innerHTML = `
                    <div>
                        <h3 class="text-xs sm:text-sm font-bold text-gray-800 uppercase mb-2.5 flex items-center gap-1.5">
                            <span class="w-1.5 h-4 bg-lotus-600 rounded-sm inline-block"></span>
                            ${label}
                        </h3>
                        <div class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4">
                            ${filtered.map(createFlatsomeProductCard).join('')}
                        </div>
                    </div>
                `;
            }
        }

        function selectSelfDriveTab(tab) {
            activeSelfDriveTab = tab;
            document.querySelectorAll('.self-drive-tab').forEach(btn => {
                const isActive = btn.dataset.tab === tab;
                btn.className = isActive
                    ? 'self-drive-tab whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold border transition bg-lotus-600 text-white border-lotus-600'
                    : 'self-drive-tab whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold border transition bg-white text-gray-700 border-gray-300 hover:border-lotus-500 hover:text-lotus-700';
            });
            renderSelfDriveProducts(tab);
        }

        function resetCategoryFilter() {
            clearSearchResults();
            selectSelfDriveTab('all');
        }

        /**
         * Hiển thị danh mục Thuê xe có tài xế & Dịch vụ Tuyến điểm
         */
        function renderChauffeurAndServices() {
            const chauffeurItems = PRODUCTS.filter(p => p.group === 'co-tai');
            document.getElementById('chauffeur-grid').innerHTML = chauffeurItems.map(createFlatsomeProductCard).join('');

            const serviceItems = PRODUCTS.filter(p => p.group === 'dich-vu');
            document.getElementById('services-grid').innerHTML = serviceItems.map(createFlatsomeProductCard).join('');
        }

        /**
         * Hiển thị danh mục Bài viết trang chủ
         */
        function renderArticles() {
            const grid = document.getElementById('articles-grid');
            grid.innerHTML = ARTICLES.map(a => `
                <article class="bg-white border border-gray-200 rounded-md overflow-hidden hover:shadow-md transition flex flex-col cursor-pointer" onclick="openArticleModal('${a.id}')">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
                        <img src="${getDriveImgUrl(a.driveId, 'w600')}"
                            alt="${a.title}"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '${a.driveId}', 'Tin tức')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-3 sm:p-3.5 flex-1 flex flex-col justify-between space-y-2">
                        <div class="space-y-1.5">
                            <span class="text-[10px] text-gray-400 font-medium"><i class="fa-regular fa-calendar mr-1"></i>${a.date}</span>
                            <h3 class="text-xs sm:text-[13px] font-bold text-gray-800 leading-snug hover:text-lotus-700 transition">
                                ${a.title}
                            </h3>
                            <p class="text-[11px] sm:text-xs text-gray-600 line-clamp-2 leading-relaxed">${a.excerpt}</p>
                        </div>
                        <span class="inline-flex items-center text-[11px] font-semibold text-lotus-700 pt-1">
                            Đọc tiếp <i class="fa-solid fa-arrow-right ml-1 text-[9px]"></i>
                        </span>
                    </div>
                </article>
            `).join('');
        }

        /**
         * Làm nổi bật thẻ xe khi chọn trực tiếp từ menu con
         */
        function highlightProductById(productId) {
            setTimeout(() => {
                const el = document.getElementById('card-' + productId);
                if (el) {
                    el.scrollIntoView({ behavior: 'smooth', block: 'center' });
                    el.classList.add('ring-2', 'ring-lotus-600');
                    setTimeout(() => el.classList.remove('ring-2', 'ring-lotus-600'), 2200);
                }
            }, 150);
        }

        /**
         * Banner tự trượt 3 giây (3000ms)
         */
        function updateBannerTransform() {
            const track = document.getElementById('hero-slides-track');
            track.style.transform = `translateX(-${currentBannerIdx * 50}%)`;
            [0, 1].forEach(i => {
                const dot = document.getElementById('banner-dot-' + i);
                if (dot) {
                    dot.className = i === currentBannerIdx
                        ? 'w-6 h-1.5 rounded-full bg-white transition-all'
                        : 'w-2.5 h-1.5 rounded-full bg-white/50 transition-all';
                }
            });
        }

        function nextBannerSlide() {
            currentBannerIdx = (currentBannerIdx + 1) % 2;
            updateBannerTransform();
            restartBannerAutoSlide();
        }

        function prevBannerSlide() {
            currentBannerIdx = (currentBannerIdx + 1) % 2;
            updateBannerTransform();
            restartBannerAutoSlide();
        }

        function goToBannerSlide(idx) {
            currentBannerIdx = idx;
            updateBannerTransform();
            restartBannerAutoSlide();
        }

        function restartBannerAutoSlide() {
            if (bannerTimer) clearInterval(bannerTimer);
            bannerTimer = setInterval(() => {
                currentBannerIdx = (currentBannerIdx + 1) % 2;
                updateBannerTransform();
            }, 3000);
        }

        /**
         * Tìm kiếm nhanh ngay trên thanh Header
         */
        function normalizeText(str) {
            return (str || '').toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '');
        }

        function searchProducts(keyword) {
            const q = normalizeText(keyword.trim());
            if (!q) return [];
            return PRODUCTS.filter(p =>
                normalizeText(p.name).includes(q) ||
                normalizeText(p.subCategoryLabel).includes(q) ||
                normalizeText(p.desc).includes(q)
            );
        }

        const searchInput = document.getElementById('header-search-input');
        const suggestionsBox = document.getElementById('search-suggestions');

        searchInput.addEventListener('input', function () {
            const val = this.value.trim();
            if (!val) {
                suggestionsBox.classList.add('hidden');
                suggestionsBox.innerHTML = '';
                return;
            }
            const matches = searchProducts(val).slice(0, 6);
            if (matches.length === 0) {
                suggestionsBox.innerHTML = `<div class="p-3 text-xs text-gray-500 text-center">Không tìm thấy xe phù hợp với "${val}"</div>`;
            } else {
                suggestionsBox.innerHTML = matches.map(p => `
                    <button type="button" onclick="openProductModal('${p.id}'); document.getElementById('search-suggestions').classList.add('hidden');"
                        class="w-full flex items-center gap-2.5 p-2.5 hover:bg-lotus-50 text-left border-b border-gray-100 last:border-0">
                        <img src="${getDriveImgUrl(p.driveId, 'w200')}" alt="${p.name}"
                            onerror="handleDriveImgError(this, '${p.driveId}', '${p.name}')"
                            class="w-12 h-9 object-cover rounded shrink-0">
                        <div class="min-w-0 flex-1">
                            <p class="text-xs font-semibold text-gray-800 truncate">${p.name}</p>
                            <p class="text-[11px] text-lotus-700 font-bold">${formatVND(p.salePrice)}${p.unit}</p>
                        </div>
                    </button>
                `).join('');
            }
            suggestionsBox.classList.remove('hidden');
        });

        document.addEventListener('click', function (e) {
            if (!e.target.closest('#header-search-form') && !e.target.closest('#search-suggestions')) {
                suggestionsBox.classList.add('hidden');
            }
        });

        function handleSearchSubmit(e) {
            e.preventDefault();
            const keyword = searchInput.value.trim();
            suggestionsBox.classList.add('hidden');
            if (!keyword) {
                clearSearchResults();
                return;
            }
            const matches = searchProducts(keyword);
            const section = document.getElementById('search-results-section');
            const heading = document.getElementById('search-results-heading');
            const grid = document.getElementById('search-results-grid');

            heading.textContent = `Kết quả tìm kiếm cho "${keyword}" (${matches.length} kết quả)`;
            if (matches.length === 0) {
                grid.innerHTML = `<p class="col-span-full text-xs sm:text-sm text-gray-600 py-4 text-center">Chưa có dòng xe khớp từ khóa này. Vui lòng liên hệ Hotline 0395.994.055 để được hỗ trợ ngay.</p>`;
            } else {
                grid.innerHTML = matches.map(createFlatsomeProductCard).join('');
            }
            section.classList.remove('hidden');
            section.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        function clearSearchResults() {
            document.getElementById('search-results-section').classList.add('hidden');
            searchInput.value = '';
        }

        /**
         * Giỏ hàng đặt xe (Flatsome Cart Drawer)
         */
        function addToCart(productId) {
            const prod = PRODUCTS.find(p => p.id === productId);
            if (!prod) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...prod, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${prod.name}" vào giỏ đặt xe!`);
        }

        function changeCartQty(productId, delta) {
            const idx = cart.findIndex(item => item.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function removeFromCart(productId) {
            cart = cart.filter(item => item.id !== productId);
            updateCartUI();
        }

        function updateCartUI() {
            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalMoney = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);
            document.getElementById('cart-count-badge').textContent = totalQty;
            document.getElementById('cart-total-price').textContent = formatVND(totalMoney);

            const listEl = document.getElementById('cart-items-list');
            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-12 text-gray-400 space-y-2">
                        <i class="fa-solid fa-car-side text-3xl opacity-40"></i>
                        <p class="text-xs sm:text-sm">Chưa có xe nào trong giỏ đặt xe.</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex gap-2.5 p-2.5 border border-gray-200 rounded-md bg-white">
                    <img src="${getDriveImgUrl(item.driveId, 'w200')}" alt="${item.name}"
                        onerror="handleDriveImgError(this, '${item.driveId}', '${item.name}')"
                        class="w-16 h-12 object-cover rounded shrink-0">
                    <div class="flex-1 min-w-0">
                        <h4 class="text-xs font-bold text-gray-800 truncate">${item.name}</h4>
                        <p class="text-[11px] text-lotus-700 font-semibold">${formatVND(item.salePrice)}${item.unit}</p>
                        <div class="flex items-center justify-between mt-1.5">
                            <div class="flex items-center border border-gray-300 rounded overflow-hidden text-xs">
                                <button type="button" onclick="changeCartQty('${item.id}', -1)" class="px-2 py-0.5 hover:bg-gray-100">-</button>
                                <span class="px-2 py-0.5 font-semibold">${item.qty}</span>
                                <button type="button" onclick="changeCartQty('${item.id}', 1)" class="px-2 py-0.5 hover:bg-gray-100">+</button>
                            </div>
                            <button type="button" onclick="removeFromCart('${item.id}')" class="text-gray-400 hover:text-red-600 text-xs">
                                <i class="fa-solid fa-trash-can"></i>
                            </button>
                        </div>
                    </div>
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
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 xe hoặc dịch vụ trước khi gửi yêu cầu.');
                return;
            }
            const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
            closeCartDrawer();
            const routeBox = document.getElementById('q-route');
            routeBox.value = `Yêu cầu đặt từ giỏ hàng: ${summary}.`;
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách xe vào Form báo giá, vui lòng nhập SĐT để hoàn tất!');
        }

        /**
         * Modal chi tiết xe & dịch vụ
         */
        function openProductModal(productId) {
            const p = PRODUCTS.find(item => item.id === productId);
            if (!p) return;
            const body = document.getElementById('product-modal-body');
            body.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                    <div class="relative rounded-md overflow-hidden border border-gray-200">
                        <span class="flatsome-sale-badge">-${p.discount}%</span>
                        <img src="${getDriveImgUrl(p.driveId, 'w1000')}" alt="${p.name}"
                            onerror="handleDriveImgError(this, '${p.driveId}', '${p.name}')"
                            class="w-full aspect-[4/3] object-cover">
                    </div>
                    <div class="space-y-3">
                        <p class="text-[11px] font-semibold text-lotus-600 uppercase">${p.subCategoryLabel}</p>
                        <h3 class="text-base sm:text-lg font-extrabold text-gray-900 leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-xs text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                            <span class="text-lg font-extrabold text-lotus-700">${formatVND(p.salePrice)}<span class="text-xs font-normal text-gray-500">${p.unit}</span></span>
                        </div>
                        <div class="bg-gray-50 rounded-md p-3 text-xs space-y-1.5 border border-gray-100">
                            <p><strong>Loại xe:</strong> ${p.seats}</p>
                            ${p.transmissionLabel ? `<p><strong>Hộp số:</strong> ${p.transmissionLabel}</p>` : ''}
                            <p><strong>Nhiên liệu / Gói:</strong> ${p.fuel}</p>
                        </div>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <button type="button" onclick="addToCart('${p.id}'); closeProductModal(); openCartDrawer();"
                                class="flex-1 py-2.5 px-4 rounded-md bg-lotus-600 hover:bg-lotus-700 text-white text-xs sm:text-sm font-bold transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ đặt xe
                            </button>
                            <a href="tel:0395994055"
                                class="py-2.5 px-4 rounded-md border border-lotus-600 text-lotus-700 hover:bg-lotus-50 text-xs sm:text-sm font-bold transition">
                                <i class="fa-solid fa-phone mr-1"></i>0395.994.055
                            </a>
                        </div>
                    </div>
                </div>
            `;
            const modal = document.getElementById('product-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeProductModal() {
            const modal = document.getElementById('product-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /**
         * Modal đọc bài viết tin tức
         */
        function openArticleModal(articleId) {
            const a = ARTICLES.find(item => item.id === articleId);
            if (!a) return;
            document.getElementById('article-modal-body').innerHTML = `
                <div class="space-y-3.5">
                    <img src="${getDriveImgUrl(a.driveId, 'w1000')}" alt="${a.title}"
                        onerror="handleDriveImgError(this, '${a.driveId}', 'Tin tức')"
                        class="w-full aspect-[16/9] object-cover rounded-md">
                    <span class="text-xs text-gray-500"><i class="fa-regular fa-calendar mr-1"></i>${a.date} • Hoa Sen Travel</span>
                    <h3 class="text-base sm:text-xl font-extrabold text-gray-900 leading-snug">${a.title}</h3>
                    <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">${a.content}</p>
                    <div class="pt-3 border-t border-gray-100 flex flex-wrap items-center justify-between gap-2">
                        <span class="text-xs text-gray-600">Cần tư vấn đặt xe ngay? Gọi <strong>0395.994.055</strong></span>
                        <a href="#form-bao-gia" onclick="closeArticleModal()"
                            class="px-4 py-2 rounded bg-lotus-600 text-white text-xs font-bold hover:bg-lotus-700">
                            Nhận báo giá
                        </a>
                    </div>
                </div>
            `;
            const modal = document.getElementById('article-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal() {
            const modal = document.getElementById('article-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /**
         * Xử lý gửi form yêu cầu & báo giá trang chủ
         */
        function handleQuoteSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('q-name').value.trim();
            const phone = document.getElementById('q-phone').value.trim();
            const service = document.getElementById('q-service').value;
            if (!name || !phone) {
                showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại.');
                return;
            }
            showToast(`Cảm ơn ${name}! Hoa Sen Travel đã nhận yêu cầu "${service}" và sẽ gọi lại số ${phone} trong ít phút.`);
            e.target.reset();
        }

        /**
         * Điều khiển Menu điện thoại
         */
        function openMobileDrawer() {
            document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
            document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
        }

        function closeMobileDrawer() {
            document.getElementById('mobile-drawer-overlay').classList.add('hidden');
            document.getElementById('mobile-drawer').classList.add('-translate-x-full');
        }

        function toggleMobileSubmenu(id, btn) {
            const el = document.getElementById(id);
            const icon = btn.querySelector('i');
            el.classList.toggle('hidden');
            icon.classList.toggle('rotate-180');
        }

        /**
         * Thông báo Toast thay thế alert()
         */
        let toastTimer = null;
        function showToast(message) {
            const box = document.getElementById('toast-box');
            box.textContent = message;
            box.classList.remove('hidden');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => box.classList.add('hidden'), 4200);
        }

        /**
         * Khởi tạo toàn bộ giao diện khi tải trang
         */
        window.addEventListener('DOMContentLoaded', () => {
            renderSelfDriveProducts('all');
            renderChauffeurAndServices();
            renderArticles();
            updateCartUI();
            restartBannerAutoSlide();

            document.getElementById('mobile-menu-open-btn').addEventListener('click', openMobileDrawer);
            document.getElementById('open-cart-btn').addEventListener('click', openCartDrawer);
        });
    </script>
</body>
</html>
