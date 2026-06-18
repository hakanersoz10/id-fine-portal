[id_fine_porselen_b2b_bayi_portal_admin_paneli.html](https://github.com/user-attachments/files/29111215/id_fine_porselen_b2b_bayi_portal_admin_paneli.html)
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ID FINE Porselen - B2B Bayi Portalı & Admin Paneli</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Playfair Display for Elegance, Inter for UI -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Playfair Display', 'serif'],
                    },
                    colors: {
                        idGold: {
                            50: '#fbf8f1',
                            100: '#f4ebd3',
                            500: '#c5a059', // Brand Gold Accent
                            600: '#b48d45',
                            700: '#947033',
                            900: '#4e3814',
                        },
                        idDark: {
                            800: '#1b1c1e', // Premium Charcoal
                            900: '#111213', // Deep Black
                            950: '#0a0a0b',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom Premium Scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #1b1c1e;
        }
        ::-webkit-scrollbar-thumb {
            background: #c5a059;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #b48d45;
        }
        .text-glow {
            text-shadow: 0 0 10px rgba(197, 160, 89, 0.3);
        }
    </style>
</head>
<body class="bg-[#0f1011] text-gray-200 font-sans min-h-screen flex flex-col antialiased">

    <script>
        // Reactive State Management (Now including Admin and Odoo configs)
        const state = {
            isAdminMode: false, // Toggles between Dealer View and Admin View
            activeTab: 'dashboard', // Current active page/view tab
            activeAdminTab: 'odoo-settings', // Current active subtab inside Admin view
            searchQuery: '',
            selectedCategory: 'all',
            cart: [],
            
            // Customizable Dealer Details
            dealerDiscount: 0.40, // %40 Platin Bayi İskontosu
            dealerTier: 'Platin Bayi',
            dealerCompany: 'Sera Premium Züccaciye A.Ş.',
            dealerCode: 'BY-904122',
            balance: 142850.40, // Cari Borç/Alacak Bakiyesi
            creditLimit: 500000.00,
            riskLimit: 350000.00,

            // Odoo ERP Sync Configuration & Simulation Settings
            odoo: {
                url: 'https://idfine-porselen.odoo.com',
                db: 'idfine_prod_db',
                username: 'admin@idfine.com.tr',
                apiKey: '************',
                status: 'Connected', // Connected, Disconnected, Pending
                lastSyncTime: '18.06.2026 14:32',
                syncInterval: 'daily', // hourly, daily, manual
                logs: [
                    { time: '18.06.2026 14:32', type: 'SUCCESS', message: 'Odoo ERP: Bayi siparişleri senkronize edildi. (S-98231 aktarıldı)' },
                    { time: '18.06.2026 12:15', type: 'SUCCESS', message: 'Odoo ERP: Ürün stok durumları başarıyla güncellendi (8 ürün etkilendi).' },
                    { time: '18.06.2026 09:00', type: 'INFO', message: 'Odoo Entegrasyonu: Günlük rutin mutabakat sorgulaması çalıştırıldı.' }
                ]
            },

            // Dynamic Product Catalog (Changes here persist in view)
            products: [
                { id: 1, name: 'Modest Gold Kenarlı Yemek Tabağı 27cm', code: 'MOD-YT27-GD', category: 'Yemek Tabakları', price: 420, stock: 1250, series: 'Modest', img: 'https://images.unsplash.com/photo-1577140917170-285929fb55b7?auto=format&fit=crop&w=500&q=80' },
                { id: 2, name: 'Modest Gold Çukur Tabak 22cm', code: 'MOD-CT22-GD', category: 'Çukur Tabaklar', price: 380, stock: 850, series: 'Modest', img: 'https://images.unsplash.com/photo-1594911774802-8822a707c9f2?auto=format&fit=crop&w=500&q=80' },
                { id: 3, name: 'Kratos Derin Kase 16cm', code: 'KRT-KS16', category: 'Kaseler', price: 290, stock: 340, series: 'Kratos', img: 'https://images.unsplash.com/photo-1535401991746-da3d9055713e?auto=format&fit=crop&w=500&q=80' },
                { id: 4, name: 'Halo Sunum Tabağı Siyah Paslı 30cm', code: 'HALO-ST30-BLK', category: 'Sunum Tabakları', price: 540, stock: 120, series: 'Halo', img: 'https://images.unsplash.com/photo-1618160702438-9b02ab6515c9?auto=format&fit=crop&w=500&q=80' },
                { id: 5, name: 'Urban Gourmet Dikdörtgen Kayık Tabak', code: 'URB-KYKD-32', category: 'Kayık Tabaklar', price: 490, stock: 510, series: 'Urban', img: 'https://images.unsplash.com/photo-1589301760014-d929f3979dbc?auto=format&fit=crop&w=500&q=80' },
                { id: 6, name: 'Modest Türk Kahvesi Fincanı & Altlığı', code: 'MOD-KHF-01', category: 'Fincanlar', price: 310, stock: 2100, series: 'Modest', img: 'https://images.unsplash.com/photo-1517256064527-09c53b2d0bc6?auto=format&fit=crop&w=500&q=80' },
                { id: 7, name: 'Flora Çay Fincanı Seti 6lı', code: 'FLR-CYF-06', category: 'Fincanlar', price: 1850, stock: 95, series: 'Flora', img: 'https://images.unsplash.com/photo-1576092768241-dec231879fc3?auto=format&fit=crop&w=500&q=80' },
                { id: 8, name: 'Kratos Oval Servis Tabağı 36cm', code: 'KRT-OV36', category: 'Kayık Tabaklar', price: 680, stock: 18, series: 'Kratos', img: 'https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=500&q=80' }
            ],
            orders: [
                { id: 'S-98231', date: '12.06.2026', total: 48920, status: 'Kargoya Verildi', tracking: 'MNG-9281392', details: 'Modest Serisi 120 adet sipariş', odooSync: true },
                { id: 'S-97640', date: '04.05.2026', total: 112450, status: 'Teslim Edildi', tracking: 'MNG-8219310', details: 'Kratos & Urban Toplu Proje Alımı', odooSync: true },
                { id: 'S-95123', date: '18.04.2026', total: 32400, status: 'Teslim Edildi', tracking: 'MNG-7164923', details: 'Masaüstü Sunum Grubu Siparişi', odooSync: true }
            ],
            financials: [
                { date: '15.06.2026', type: 'Tahsilat', docNo: 'MAK-48190', amount: -50000, balance: 142850.40 },
                { date: '10.06.2026', type: 'Fatura', docNo: 'FT-2026-9042', amount: 82500, balance: 192850.40 },
                { date: '28.05.2026', type: 'Fatura', docNo: 'FT-2026-8172', amount: 110350.40, balance: 110350.40 }
            ],
            announcements: [
                { id: 1, title: 'Yeni Koleksiyon: "Dune Essence" Çok Yakında Stoklarda!', content: 'ID FINE Ar-Ge ekibinin özel pürüzsüz sır teknolojisiyle geliştirdiği Dune Essence, premium restaurant konseptleri için temmuzda satışta.', date: 'Dün' },
                { id: 2, title: 'Platin Bayilere Özel Ekstra %5 Sepet İndirimi', content: 'Haziran ayı sonuna kadar yapacağınız tüm toplu otel ve restorasyon grubu alımlarında sepet ödemesinde net %5 ek indirim yansıtılacaktır.', date: '3 gün önce' }
            ],
            claims: [
                { id: 'Z-2049', date: '14.06.2026', product: 'MOD-YT27-GD', quantity: 12, status: 'Onaylandı (Yenisi Gönderilecek)', reason: 'Sevkiyat Sırasında Kırılma' },
                { id: 'Z-2012', date: '20.05.2026', product: 'KRT-KS16', quantity: 4, status: 'İncelemede', reason: 'Sır Çatlağı / Üretim Hatası' }
            ]
        };
    </script>

    <header class="bg-[#151618] border-b border-idGold-500/20 sticky top-0 z-50 transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- Brand Logo (ID FINE Elegance) -->
                <div class="flex items-center space-x-3 cursor-pointer" onclick="navigateTo('dashboard')">
                    <div class="border-2 border-idGold-500 px-3 py-1 text-center rounded-sm">
                        <span class="font-serif font-bold text-lg sm:text-2xl text-idGold-500 tracking-widest">ID</span>
                        <span class="block text-[8px] tracking-[0.3em] text-white -mt-1 font-sans">FINE</span>
                    </div>
                    <div class="hidden sm:block border-l border-gray-700 pl-3">
                        <span class="text-sm font-light text-idGold-500 tracking-wider">B2B PORTAL</span>
                        <span class="block text-[10px] text-gray-400" id="header-subtitle">Premium Tableware ERP Hub</span>
                    </div>
                </div>

                <!-- Live Dealer Status / Quick Financial View -->
                <div class="hidden lg:flex items-center space-x-6 text-xs text-gray-300">
                    <div class="border-r border-idGold-500/20 pr-4 text-right">
                        <div class="text-[10px] text-gray-500 uppercase tracking-wider">BAYİ UNVANI</div>
                        <div class="font-semibold text-white text-sm" id="header-company-name">Sera Premium Züccaciye A.Ş.</div>
                    </div>
                    <div class="border-r border-idGold-500/20 pr-4 text-right">
                        <div class="text-[10px] text-gray-500 uppercase tracking-wider">CARİ DURUM</div>
                        <div class="font-bold text-emerald-400 text-sm" id="header-balance">142.850,40 TL</div>
                    </div>
                    <div class="border-r border-idGold-500/20 pr-4 text-right">
                        <div class="text-[10px] text-gray-500 uppercase tracking-wider">İSKONTO SEGMENTİ</div>
                        <span class="px-2 py-0.5 bg-idGold-500/10 text-idGold-500 border border-idGold-500/30 rounded font-semibold text-[11px]" id="header-tier">Platin (%40)</span>
                    </div>
                    <div class="text-right">
                        <div class="text-[10px] text-gray-500 uppercase tracking-wider">ODOO ENTEGRASYONU</div>
                        <span class="inline-flex items-center gap-1 text-emerald-400 font-semibold" id="header-odoo-status">
                            <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span> Odoo Bağlı
                        </span>
                    </div>
                </div>

                <!-- Navigation Controls -->
                <div class="flex items-center space-x-3 sm:space-x-4">
                    <!-- ADMIN TOGGLE SWITCH BUTTON -->
                    <button onclick="toggleAdminMode()" id="admin-mode-toggle-btn" class="px-3.5 py-2 bg-idDark-800 hover:bg-idGold-500/20 border border-idGold-500/40 text-idGold-500 hover:text-white rounded font-bold text-xs flex items-center gap-1.5 transition-all focus:outline-none">
                        <i class="fa-solid fa-sliders"></i>
                        <span id="toggle-btn-text">Admin Moduna Geç</span>
                    </button>

                    <!-- Cart Indicator -->
                    <button onclick="navigateTo('cart')" class="relative p-2.5 bg-idDark-800 border border-idGold-500/20 rounded-full text-gray-300 hover:text-idGold-500 transition-all focus:outline-none">
                        <span class="absolute -top-1 -right-1 bg-idGold-500 text-idDark-900 font-bold text-xs w-5 h-5 rounded-full flex items-center justify-center border-2 border-[#151618]" id="cart-badge">0</span>
                        <i class="fa-solid fa-shopping-bag text-lg"></i>
                    </button>

                    <!-- Mobile Navigation Menu Button -->
                    <button id="mobile-menu-btn" onclick="toggleMobileMenu()" class="md:hidden p-2.5 bg-idDark-800 rounded-full text-gray-300 hover:text-white">
                        <i class="fa-solid fa-bars text-lg"></i>
                    </button>

                    <!-- User Profile & Log Out -->
                    <div class="hidden sm:flex items-center space-x-2 border-l border-gray-700 pl-4">
                        <div class="w-9 h-9 bg-idGold-500 text-idDark-950 rounded-full flex items-center justify-center font-bold text-sm" id="user-avatar-initials">SP</div>
                        <button onclick="triggerLogout()" class="text-xs text-gray-400 hover:text-red-400 transition ml-2">Çıkış <i class="fa-solid fa-arrow-right-from-bracket ml-1"></i></button>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <!-- Mobile Nav Slide-out Panel -->
    <div id="mobile-nav" class="hidden fixed inset-0 z-40 bg-black/80 backdrop-blur-sm md:hidden" onclick="toggleMobileMenu()">
        <div class="bg-idDark-900 w-64 h-full p-6 shadow-2xl flex flex-col justify-between border-r border-idGold-500/20" onclick="event.stopPropagation()">
            <div class="space-y-6">
                <div class="flex items-center justify-between pb-4 border-b border-idGold-500/10">
                    <span class="font-serif text-lg font-bold text-idGold-500">ID FINE PORTAL</span>
                    <button onclick="toggleMobileMenu()" class="text-gray-400 hover:text-white"><i class="fa-solid fa-times text-xl"></i></button>
                </div>
                <div class="space-y-2">
                    <button onclick="navigateTo('dashboard')" class="mobile-nav-link flex items-center space-x-3 w-full py-2.5 px-3 rounded text-left text-gray-300 hover:bg-idGold-500/10 hover:text-idGold-500"><i class="fa-solid fa-chart-line w-6"></i><span>Panel</span></button>
                    <button onclick="navigateTo('catalog')" class="mobile-nav-link flex items-center space-x-3 w-full py-2.5 px-3 rounded text-left text-gray-300 hover:bg-idGold-500/10 hover:text-idGold-500"><i class="fa-solid fa-tableware-knife w-6"></i><span>B2B Ürün Kataloğu</span></button>
                    <button onclick="navigateTo('orders')" class="mobile-nav-link flex items-center space-x-3 w-full py-2.5 px-3 rounded text-left text-gray-300 hover:bg-idGold-500/10 hover:text-idGold-500"><i class="fa-solid fa-box-open w-6"></i><span>Siparişler</span></button>
                    <button onclick="navigateTo('financials')" class="mobile-nav-link flex items-center space-x-3 w-full py-2.5 px-3 rounded text-left text-gray-300 hover:bg-idGold-500/10 hover:text-idGold-500"><i class="fa-solid fa-calculator w-6"></i><span>Cari Hesap Ekstresi</span></button>
                    <button onclick="navigateTo('claims')" class="mobile-nav-link flex items-center space-x-3 w-full py-2.5 px-3 rounded text-left text-gray-300 hover:bg-idGold-500/10 hover:text-idGold-500"><i class="fa-solid fa-heart-crack w-6"></i><span>Hasar/Zayiat Talebi</span></button>
                    <button onclick="navigateTo('support')" class="mobile-nav-link flex items-center space-x-3 w-full py-2.5 px-3 rounded text-left text-gray-300 hover:bg-idGold-500/10 hover:text-idGold-500"><i class="fa-solid fa-headset w-6"></i><span>Destek Hattı</span></button>
                </div>
            </div>
            <div class="pt-6 border-t border-idGold-500/10 text-xs text-gray-400">
                <div class="font-bold text-white mb-1" id="mobile-menu-company-name">Sera Premium Züccaciye</div>
                <div id="mobile-menu-code">Bayi Kod: BY-904122</div>
                <button onclick="triggerLogout()" class="mt-4 w-full py-2 bg-red-950/40 text-red-400 border border-red-900/40 rounded flex items-center justify-center gap-2"><i class="fa-solid fa-sign-out-alt"></i> Güvenli Çıkış</button>
            </div>
        </div>
    </div>

    <div class="flex-1 flex max-w-7xl mx-auto w-full px-4 sm:px-6 lg:px-8 py-8 gap-8">
        
        <!-- Sidebar Navigation (Desktop only) -->
        <aside class="hidden md:block w-64 shrink-0 space-y-2">
            <!-- Dealer Representative Box (Dealer Mode only) -->
            <div id="representative-box" class="bg-[#151618] border border-idGold-500/10 rounded-lg p-5 mb-4 shadow-xl">
                <div class="text-[10px] text-gray-500 uppercase tracking-widest font-bold">Bayi Temsilcisi</div>
                <div class="flex items-center space-x-3 mt-3">
                    <img src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=150&q=80" alt="Representative" class="w-10 h-10 rounded-full object-cover border border-idGold-500/30">
                    <div>
                        <div class="text-xs font-semibold text-white">Buse Soydan</div>
                        <div class="text-[10px] text-idGold-500">Müşteri İlişkileri Yöneticisi</div>
                    </div>
                </div>
                <div class="mt-4 pt-4 border-t border-idGold-500/10 text-xs space-y-1.5 text-gray-400">
                    <p><i class="fa-solid fa-phone mr-1.5 text-idGold-500"></i> +90 212 400 00 23</p>
                    <p><i class="fa-solid fa-envelope mr-1.5 text-idGold-500"></i> bsoydan@idfine.com.tr</p>
                </div>
            </div>

            <!-- Admin Stats Box (Admin Mode only, hidden by default) -->
            <div id="admin-quickstats-box" class="hidden bg-[#151618] border border-idGold-500/20 rounded-lg p-5 mb-4 shadow-xl">
                <div class="text-[10px] text-idGold-500 uppercase tracking-widest font-bold">Admin Kontrol Paneli</div>
                <div class="mt-3 space-y-2">
                    <div class="flex justify-between text-xs">
                        <span class="text-gray-400">Toplam Ürün:</span>
                        <span class="text-white font-bold" id="admin-total-products">8</span>
                    </div>
                    <div class="flex justify-between text-xs">
                        <span class="text-gray-400">Odoo Durumu:</span>
                        <span class="text-emerald-400 font-bold">Aktif</span>
                    </div>
                    <div class="flex justify-between text-xs">
                        <span class="text-gray-400">Açık Siparişler:</span>
                        <span class="text-idGold-500 font-bold" id="admin-open-orders">3</span>
                    </div>
                </div>
            </div>

            <!-- Dynamic Sidebar Navigation -->
            <nav class="space-y-1" id="desktop-sidebar-nav">
                <!-- Javascript dynamically injects and highlights current active item here -->
            </nav>
        </aside>

        <!-- Dynamic Content Area -->
        <main class="flex-1 min-w-0 bg-[#151618] border border-idGold-500/10 rounded-xl p-6 shadow-xl relative overflow-hidden">
            
            <!-- Toast Notifications Area -->
            <div id="toast-container" class="fixed bottom-6 right-6 z-50 flex flex-col gap-3"></div>

            <!-- PAGE: DEALER DASHBOARD -->
            <section id="page-dashboard" class="page-view space-y-6">
                <!-- Welcome Banner -->
                <div class="bg-gradient-to-r from-idDark-950 via-idDark-900 to-[#22201d] rounded-lg p-6 border-l-4 border-idGold-500 relative overflow-hidden">
                    <div class="absolute -right-8 -bottom-12 opacity-10">
                        <i class="fa-solid fa-plate-wheat text-[180px] text-idGold-500"></i>
                    </div>
                    <div class="relative z-10 flex flex-col md:flex-row md:items-center justify-between gap-4">
                        <div>
                            <span class="text-xs font-bold text-idGold-500 tracking-widest uppercase">ID FINE PORCELAIN B2B</span>
                            <h1 class="text-2xl sm:text-3xl font-serif text-white font-semibold mt-1">Hoş Geldiniz, <span class="text-idGold-100" id="dash-dealer-name">Sera Premium</span></h1>
                            <p class="text-sm text-gray-400 mt-2">Güncel iskonto düzeyiniz: <strong class="text-idGold-500 font-semibold" id="dash-discount-rate">%40 net iskonto</strong>. Sipariş vermeye hemen kataloğumuzdan başlayabilirsiniz.</p>
                        </div>
                        <div class="flex gap-2 shrink-0">
                            <button onclick="navigateTo('catalog')" class="px-5 py-2.5 bg-idGold-500 text-idDark-900 font-bold rounded hover:bg-idGold-600 transition text-sm flex items-center gap-2"><i class="fa-solid fa-tableware-knife"></i> Hızlı Sipariş Gir</button>
                            <button onclick="navigateTo('claims')" class="px-5 py-2.5 bg-idDark-800 text-gray-300 border border-idGold-500/20 font-bold rounded hover:border-idGold-500 hover:text-white transition text-sm flex items-center gap-2"><i class="fa-solid fa-heart-crack"></i> Hasar Bildirimi</button>
                        </div>
                    </div>
                </div>

                <!-- Financial Metric Cards & Sales Analytics -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
                    <div class="bg-idDark-900 border border-idGold-500/10 p-5 rounded-lg">
                        <div class="flex items-center justify-between text-gray-400 text-xs">
                            <span class="uppercase font-bold tracking-wider">Cari Borç Durumu</span>
                            <i class="fa-solid fa-receipt text-idGold-500 text-base"></i>
                        </div>
                        <div class="text-2xl font-bold text-white mt-2" id="dash-balance">142.850,40 TL</div>
                        <div class="text-xs text-gray-500 mt-2 flex items-center gap-1">
                            <i class="fa-solid fa-circle-info text-idGold-500/50"></i> Son ödeme tarihi yaklaşan borç miktarı: 23.500 TL
                        </div>
                    </div>

                    <div class="bg-idDark-900 border border-idGold-500/10 p-5 rounded-lg">
                        <div class="flex items-center justify-between text-gray-400 text-xs">
                            <span class="uppercase font-bold tracking-wider">Tanımlı Cari Limit</span>
                            <i class="fa-solid fa-shield-halved text-idGold-500 text-base"></i>
                        </div>
                        <div class="text-2xl font-bold text-white mt-2" id="dash-credit-limit">500.000,00 TL</div>
                        <div class="w-full bg-idDark-800 rounded-full h-1.5 mt-3 overflow-hidden">
                            <div class="bg-idGold-500 h-1.5 rounded-full" id="dash-limit-bar" style="width: 28%"></div>
                        </div>
                        <div class="text-xs text-gray-500 mt-2" id="dash-limit-ratio">Kullanılan limit oranı: %28.5</div>
                    </div>

                    <div class="bg-idDark-900 border border-idGold-500/10 p-5 rounded-lg">
                        <div class="flex items-center justify-between text-gray-400 text-xs">
                            <span class="uppercase font-bold tracking-wider">Toplam Sipariş / Alım (2026)</span>
                            <i class="fa-solid fa-cart-flatbed-suitcases text-idGold-500 text-base"></i>
                        </div>
                        <div class="text-2xl font-bold text-white mt-2" id="dash-total-orders-amount">193.770,00 TL</div>
                        <div class="text-xs text-emerald-400 mt-2 flex items-center gap-1">
                            <i class="fa-solid fa-trend-up"></i> Geçen yıla göre %18 alım hacmi artışı
                        </div>
                    </div>
                </div>

                <!-- Central Segment: Interactive Graphic & Campaigns -->
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                    <div class="lg:col-span-2 bg-idDark-900 border border-idGold-500/10 p-5 rounded-lg">
                        <div class="flex items-center justify-between mb-4">
                            <h3 class="font-serif text-lg font-bold text-white">Son Alım & Tahsilat Grafiği</h3>
                            <span class="text-xs text-idGold-500 px-2 py-1 bg-idGold-500/5 rounded">Canlı Veri (Aylık)</span>
                        </div>
                        <div class="h-64 relative flex items-end gap-3 pt-6 px-2">
                            <div class="flex-1 flex flex-col items-center h-full justify-end">
                                <div class="w-full bg-idGold-500/20 hover:bg-idGold-500/40 rounded-t transition-all relative group" style="height: 40%">
                                    <span class="absolute -top-6 left-1/2 -translate-x-1/2 text-[10px] text-white font-bold opacity-0 group-hover:opacity-100 transition">32K TL</span>
                                </div>
                                <span class="text-[10px] text-gray-500 mt-2">Oca</span>
                            </div>
                            <div class="flex-1 flex flex-col items-center h-full justify-end">
                                <div class="w-full bg-idGold-500/20 hover:bg-idGold-500/40 rounded-t transition-all relative group" style="height: 60%">
                                    <span class="absolute -top-6 left-1/2 -translate-x-1/2 text-[10px] text-white font-bold opacity-0 group-hover:opacity-100 transition">48K TL</span>
                                </div>
                                <span class="text-[10px] text-gray-500 mt-2">Şub</span>
                            </div>
                            <div class="flex-1 flex flex-col items-center h-full justify-end">
                                <div class="w-full bg-idGold-500/20 hover:bg-idGold-500/40 rounded-t transition-all relative group" style="height: 75%">
                                    <span class="absolute -top-6 left-1/2 -translate-x-1/2 text-[10px] text-white font-bold opacity-0 group-hover:opacity-100 transition">62K TL</span>
                                </div>
                                <span class="text-[10px] text-gray-500 mt-2">Mar</span>
                            </div>
                            <div class="flex-1 flex flex-col items-center h-full justify-end">
                                <div class="w-full bg-idGold-500/20 hover:bg-idGold-500/40 rounded-t transition-all relative group" style="height: 35%">
                                    <span class="absolute -top-6 left-1/2 -translate-x-1/2 text-[10px] text-white font-bold opacity-0 group-hover:opacity-100 transition">28K TL</span>
                                </div>
                                <span class="text-[10px] text-gray-500 mt-2">Nis</span>
                            </div>
                            <div class="flex-1 flex flex-col items-center h-full justify-end">
                                <div class="w-full bg-idGold-500/60 hover:bg-idGold-500 rounded-t transition-all relative group" style="height: 95%">
                                    <span class="absolute -top-6 left-1/2 -translate-x-1/2 text-[10px] text-white font-bold opacity-0 group-hover:opacity-100 transition">112K TL</span>
                                </div>
                                <span class="text-[10px] text-white font-semibold mt-2">Mayıs</span>
                            </div>
                            <div class="flex-1 flex flex-col items-center h-full justify-end">
                                <div class="w-full bg-idGold-500/40 hover:bg-idGold-500/60 rounded-t transition-all relative group" style="height: 55%">
                                    <span class="absolute -top-6 left-1/2 -translate-x-1/2 text-[10px] text-white font-bold opacity-0 group-hover:opacity-100 transition">48K TL</span>
                                </div>
                                <span class="text-[10px] text-gray-500 mt-2">Haz</span>
                            </div>
                        </div>
                    </div>

                    <!-- Announcements & Promotions -->
                    <div class="bg-idDark-900 border border-idGold-500/10 p-5 rounded-lg flex flex-col justify-between">
                        <div>
                            <h3 class="font-serif text-lg font-bold text-white mb-4">Duyurular & Kampanyalar</h3>
                            <div class="space-y-4" id="dashboard-announcements">
                                <!-- Loaded dynamically -->
                            </div>
                        </div>
                        <div class="mt-4 pt-4 border-t border-idGold-500/10 text-center">
                            <button onclick="navigateTo('catalog')" class="text-xs text-idGold-500 hover:text-idGold-600 transition font-bold uppercase tracking-wider">Tüm Kampanyaları Gör <i class="fa-solid fa-arrow-right ml-1"></i></button>
                        </div>
                    </div>
                </div>

                <!-- Recent Orders Tracker -->
                <div class="bg-idDark-900 border border-idGold-500/10 p-5 rounded-lg">
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="font-serif text-lg font-bold text-white">Sipariş Durumu & ERP Senkronizasyonu</h3>
                        <button onclick="navigateTo('orders')" class="text-xs text-idGold-500 hover:underline">Tümünü Yönet</button>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left text-sm text-gray-400">
                            <thead class="text-xs text-gray-500 uppercase border-b border-idGold-500/10">
                                <tr>
                                    <th class="py-3 px-4">Sipariş No</th>
                                    <th class="py-3 px-4">Tarih</th>
                                    <th class="py-3 px-4">Özet Açıklama</th>
                                    <th class="py-3 px-4">Tutar (KDV Dahil)</th>
                                    <th class="py-3 px-4">Kargo Durumu</th>
                                    <th class="py-3 px-4">Odoo Sync</th>
                                </tr>
                            </thead>
                            <tbody id="dash-orders-tbody">
                                <!-- Loaded dynamically -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </section>

            <!-- PAGE: PRODUCT CATALOG -->
            <section id="page-catalog" class="page-view space-y-6 hidden">
                <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 border-b border-idGold-500/10 pb-4">
                    <div>
                        <h2 class="font-serif text-2xl font-bold text-white">ID FINE Profesyonel B2B Ürün Kataloğu</h2>
                        <p class="text-xs text-gray-400 mt-1">Dayanıklı premium porselen koleksiyonları ve güncel bayii net fiyat listeleri.</p>
                    </div>
                    <!-- Quick catalog PDF download -->
                    <button onclick="showToast('2026 Fiyat Listesi PDF indirmesi başlatıldı.')" class="px-3.5 py-1.5 bg-idDark-900 border border-idGold-500/30 rounded text-idGold-500 font-bold hover:bg-idGold-500 hover:text-idDark-900 text-xs transition flex items-center gap-2">
                        <i class="fa-solid fa-cloud-arrow-down"></i> PDF Katalog İndir
                    </button>
                </div>

                <!-- Filters & Search Toolbar -->
                <div class="grid grid-cols-1 md:grid-cols-4 gap-4 bg-idDark-900 p-4 rounded-lg border border-idGold-500/10">
                    <div class="md:col-span-2 relative">
                        <input type="text" id="catalog-search" oninput="handleCatalogSearch(event)" placeholder="Koleksiyon, seri veya ürün kodu ara..." class="w-full pl-10 pr-4 py-2 bg-[#151618] border border-idGold-500/20 rounded focus:border-idGold-500 focus:ring-1 focus:ring-idGold-500 text-sm focus:outline-none text-white">
                        <i class="fa-solid fa-search absolute left-3.5 top-3 text-gray-500"></i>
                    </div>
                    <div>
                        <select id="catalog-category-filter" onchange="handleCatalogCategoryFilter(event)" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-sm focus:border-idGold-500 focus:outline-none text-white">
                            <option value="all">Tüm Kategoriler</option>
                            <option value="Yemek Tabakları">Yemek Tabakları</option>
                            <option value="Çukur Tabaklar">Çukur Tabaklar</option>
                            <option value="Kaseler">Kaseler</option>
                            <option value="Sunum Tabakları">Sunum Tabakları</option>
                            <option value="Kayık Tabaklar">Kayık Tabaklar</option>
                            <option value="Fincanlar">Fincanlar</option>
                        </select>
                    </div>
                    <div>
                        <select id="catalog-series-filter" onchange="handleCatalogSeriesFilter(event)" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-sm focus:border-idGold-500 focus:outline-none text-white">
                            <option value="all">Tüm Seriler / Koleksiyonlar</option>
                            <option value="Modest">Modest Koleksiyonu</option>
                            <option value="Kratos">Kratos Koleksiyonu</option>
                            <option value="Halo">Halo Koleksiyonu</option>
                            <option value="Urban">Urban Gourmet</option>
                            <option value="Flora">Flora Koleksiyonu</option>
                        </select>
                    </div>
                </div>

                <!-- Product Grid -->
                <div id="catalog-product-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
                    <!-- Cards populated via javascript -->
                </div>
            </section>

            <!-- PAGE: CART & CHECKOUT -->
            <section id="page-cart" class="page-view space-y-6 hidden">
                <h2 class="font-serif text-2xl font-bold text-white border-b border-idGold-500/10 pb-4">Sipariş Sepeti</h2>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                    <!-- Products in Cart List -->
                    <div class="lg:col-span-2 space-y-4">
                        <div id="cart-items-container" class="space-y-3">
                            <!-- Populated Dynamically -->
                        </div>
                    </div>

                    <!-- Checkout Box / Calculation -->
                    <div class="bg-idDark-900 border border-idGold-500/10 p-6 rounded-lg h-fit space-y-5">
                        <h3 class="font-serif text-lg font-bold text-white pb-3 border-b border-idGold-500/10">Sipariş Özeti</h3>
                        
                        <div class="space-y-2.5 text-sm text-gray-400">
                            <div class="flex justify-between">
                                <span>Katalog Toplamı:</span>
                                <span id="cart-raw-subtotal" class="text-white">0.00 TL</span>
                            </div>
                            <div class="flex justify-between text-emerald-400 font-semibold">
                                <span id="cart-discount-label">Bayi İskontosu (%40):</span>
                                <span id="cart-discount-amount">0.00 TL</span>
                            </div>
                            <div class="flex justify-between">
                                <span>İskontolu Ara Toplam:</span>
                                <span id="cart-discounted-subtotal" class="text-white">0.00 TL</span>
                            </div>
                            <div class="flex justify-between">
                                <span>KDV (%20):</span>
                                <span id="cart-tax-amount" class="text-white">0.00 TL</span>
                            </div>
                            <div class="border-t border-idGold-500/10 my-4 pt-4 flex justify-between text-base font-bold text-white">
                                <span>Genel Toplam:</span>
                                <span id="cart-grand-total" class="text-idGold-500 text-xl font-serif">0.00 TL</span>
                            </div>
                        </div>

                        <!-- Payment & Shipping Options -->
                        <div class="space-y-3 pt-3 border-t border-idGold-500/10">
                            <label class="block text-xs font-bold text-gray-400 uppercase">Ödeme Tipi Tercihi</label>
                            <select id="checkout-payment-type" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-sm focus:border-idGold-500 focus:outline-none text-white text-xs">
                                <option value="cari">Cari Limit Kullanımı (Açık Hesap)</option>
                                <option value="kredi">Kredi Kartı ile 3D Ödeme (Tek Çekim)</option>
                                <option value="havale">Banka Havalesi / EFT (%2 Ek İndirim)</option>
                            </select>

                            <label class="block text-xs font-bold text-gray-400 uppercase mt-3">Teslimat Adresi</label>
                            <textarea id="checkout-address" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-sm focus:border-idGold-500 focus:outline-none text-white h-20 resize-none text-xs">İkitelli Organize Sanayi Bölgesi, Metal-İş Sanayi Sitesi, 11. Blok, No: 42, Başakşehir / İstanbul</textarea>
                        </div>

                        <button onclick="processOrderCheckout()" class="w-full py-3 bg-idGold-500 hover:bg-idGold-600 text-idDark-900 font-bold rounded text-center transition tracking-wide text-sm flex items-center justify-center gap-2">
                            <i class="fa-solid fa-truck-fast"></i> Siparişi Onayla ve Gönder (Odoo'ya Aktar)
                        </button>
                    </div>
                </div>
            </section>

            <!-- PAGE: ORDERS -->
            <section id="page-orders" class="page-view space-y-6 hidden">
                <div class="flex items-center justify-between border-b border-idGold-500/10 pb-4">
                    <h2 class="font-serif text-2xl font-bold text-white">Sipariş Geçmişi & Takibi</h2>
                    <span class="text-xs text-gray-400">Son 1 yıllık B2B sipariş akışınız</span>
                </div>

                <div class="space-y-4" id="order-history-list">
                    <!-- Populated dynamically -->
                </div>
            </section>

            <!-- PAGE: FINANCIALS (Cari Ekstre) -->
            <section id="page-financials" class="page-view space-y-6 hidden">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-b border-idGold-500/10 pb-4">
                    <div>
                        <h2 class="font-serif text-2xl font-bold text-white">Cari Hesap Durumu & Mutabakat Ekstresi</h2>
                        <p class="text-xs text-gray-400 mt-1">Gecikmiş borç, vadesi gelen faturalar ve finansal hareketlerinizin tamamı.</p>
                    </div>
                    <button onclick="showToast('PDF Ekstre indirme simulasyonu başlatıldı.')" class="px-3.5 py-1.5 bg-idDark-900 border border-idGold-500/30 rounded text-idGold-500 font-bold hover:bg-idGold-500 hover:text-idDark-900 text-xs transition">
                        <i class="fa-solid fa-print mr-1"></i> Cari Ekstre Yazdır (PDF)
                    </button>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                    <div class="bg-idDark-900 p-4 rounded border border-idGold-500/10">
                        <span class="text-[10px] text-gray-500 uppercase font-bold">Toplam Risk Limiti</span>
                        <div class="text-lg font-bold text-white mt-1">350.000,00 TL</div>
                    </div>
                    <div class="bg-idDark-900 p-4 rounded border border-idGold-500/10">
                        <span class="text-[10px] text-gray-500 uppercase font-bold">Açık Hesap Bakiyesi</span>
                        <div class="text-lg font-bold text-idGold-500 mt-1" id="fin-open-balance">142.850,40 TL</div>
                    </div>
                    <div class="bg-idDark-900 p-4 rounded border border-idGold-500/10">
                        <span class="text-[10px] text-gray-500 uppercase font-bold">Kullanılabilir Limit</span>
                        <div class="text-lg font-bold text-emerald-400 mt-1" id="fin-available-limit">207.149,60 TL</div>
                    </div>
                    <div class="bg-idDark-900 p-4 rounded border border-idGold-500/10">
                        <span class="text-[10px] text-gray-500 uppercase font-bold">Geciken Borç Tutarı</span>
                        <div class="text-lg font-bold text-red-400 mt-1">0,00 TL</div>
                    </div>
                </div>

                <!-- Ledger History Table -->
                <div class="bg-idDark-900 border border-idGold-500/10 rounded-lg p-5">
                    <h3 class="font-serif text-lg font-bold text-white mb-4">Hesap Ekstresi Satırları</h3>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left text-sm text-gray-400">
                            <thead class="text-xs text-gray-500 uppercase border-b border-idGold-500/10">
                                <tr>
                                    <th class="py-3 px-4">Tarih</th>
                                    <th class="py-3 px-4">İşlem Türü</th>
                                    <th class="py-3 px-4">Belge / Makbuz No</th>
                                    <th class="py-3 px-4 text-right">Tutar</th>
                                    <th class="py-3 px-4 text-right">Kümülatif Bakiye</th>
                                </tr>
                            </thead>
                            <tbody id="financials-ledger-tbody">
                                <!-- Populated dynamically -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </section>

            <!-- PAGE: CLAIMS -->
            <section id="page-claims" class="page-view space-y-6 hidden">
                <div class="border-b border-idGold-500/10 pb-4">
                    <h2 class="font-serif text-2xl font-bold text-white">Hasarlı / Kırık Ürün Bildirim Sistemi</h2>
                    <p class="text-xs text-gray-400 mt-1">Kırık veya kusurlu parçaları hızlıca bildirerek yenisiyle ücretsiz değiştirilmesini sağlayabilirsiniz.</p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                    <!-- Form entry for claim -->
                    <div class="lg:col-span-1 bg-idDark-900 border border-idGold-500/10 p-5 rounded-lg space-y-4">
                        <h3 class="font-serif text-lg font-bold text-white pb-2 border-b border-idGold-500/10">Yeni Hasar Bildirimi</h3>
                        
                        <div class="space-y-3 text-sm">
                            <div>
                                <label class="block text-xs text-gray-400 mb-1 font-semibold">İlişkili Sipariş / Fatura</label>
                                <select id="claim-order" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 focus:border-idGold-500 focus:outline-none text-white text-xs">
                                    <option value="S-98231">S-98231 (12.06.2026)</option>
                                    <option value="S-97640">S-97640 (04.05.2026)</option>
                                </select>
                            </div>

                            <div>
                                <label class="block text-xs text-gray-400 mb-1 font-semibold">Hasarlı Ürün Seçimi</label>
                                <select id="claim-product" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 focus:border-idGold-500 focus:outline-none text-white text-xs">
                                    <!-- Populated dynamically to ensure consistency with admin edits -->
                                </select>
                            </div>

                            <div class="grid grid-cols-2 gap-3">
                                <div>
                                    <label class="block text-xs text-gray-400 mb-1 font-semibold">Zayiat Adeti</label>
                                    <input type="number" id="claim-qty" value="1" min="1" max="100" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 focus:border-idGold-500 focus:outline-none text-white text-xs">
                                </div>
                                <div>
                                    <label class="block text-xs text-gray-400 mb-1 font-semibold">Hasar Türü</label>
                                    <select id="claim-type" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 focus:border-idGold-500 focus:outline-none text-white text-xs">
                                        <option value="kırık">Sevkiyatta Kırılma</option>
                                        <option value="catlak">Sır Çatlağı / Kusur</option>
                                        <option value="farkli">Farklı/Hatalı Ürün</option>
                                    </select>
                                </div>
                            </div>

                            <div>
                                <label class="block text-xs text-gray-400 mb-1 font-semibold">Görsel Yükle (Kırık Fotoğrafı)</label>
                                <div class="border-2 border-dashed border-idGold-500/20 rounded-lg p-4 text-center hover:border-idGold-500/50 transition cursor-pointer bg-[#151618]">
                                    <i class="fa-solid fa-camera text-idGold-500 text-lg"></i>
                                    <p class="text-[10px] text-gray-400 mt-1">Görselleri buraya sürükleyin veya tıklayın</p>
                                </div>
                            </div>

                            <div>
                                <label class="block text-xs text-gray-400 mb-1 font-semibold">Detaylı Açıklama</label>
                                <textarea id="claim-desc" placeholder="Açıklama giriniz..." class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-xs focus:border-idGold-500 focus:outline-none text-white h-20 resize-none"></textarea>
                            </div>
                        </div>

                        <button onclick="submitNewClaim()" class="w-full py-2.5 bg-idGold-500 hover:bg-idGold-600 text-idDark-900 font-bold rounded text-center text-xs transition">
                            Bildirimi Onaya Gönder
                        </button>
                    </div>

                    <!-- Past claims tracker -->
                    <div class="lg:col-span-2 space-y-4">
                        <h3 class="font-serif text-lg font-bold text-white">Geçmiş Zayiat / Hasar Kayıtları</h3>
                        <div class="overflow-x-auto bg-idDark-900 p-4 rounded-lg border border-idGold-500/10">
                            <table class="w-full text-left text-sm text-gray-400">
                                <thead class="text-xs text-gray-500 uppercase border-b border-idGold-500/10">
                                    <tr>
                                        <th class="py-3 px-2">Bildirim No</th>
                                        <th class="py-3 px-2">Ürün Kodu</th>
                                        <th class="py-3 px-2">Miktar</th>
                                        <th class="py-3 px-2">Durum</th>
                                        <th class="py-3 px-2">Neden</th>
                                    </tr>
                                </thead>
                                <tbody id="claims-history-tbody">
                                    <!-- Populated dynamically -->
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </section>

            <!-- PAGE: SUPPORT -->
            <section id="page-support" class="page-view space-y-6 hidden">
                <div class="border-b border-idGold-500/10 pb-4">
                    <h2 class="font-serif text-2xl font-bold text-white">B2B Destek & İletişim Hattı</h2>
                    <p class="text-xs text-gray-400 mt-1">Özel projeler, restoran porselen grupları veya teknik sorularınız için temsilcinizle anlık irtibat kurun.</p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="bg-idDark-900 p-5 rounded border border-idGold-500/10 space-y-4">
                        <h3 class="font-serif text-lg font-bold text-white">İletişim Bilgilerimiz</h3>
                        <div class="space-y-3 text-sm text-gray-300">
                            <div>
                                <span class="text-[10px] text-gray-500 uppercase block font-bold">Genel Merkez Adresi</span>
                                <span>Basın Ekspres Cad. No:16 Kat:3, Halkalı, Küçükçekmece / İstanbul</span>
                            </div>
                            <div>
                                <span class="text-[10px] text-gray-500 uppercase block font-bold">Showroom</span>
                                <span>İSTOÇ 22. Ada No: 12-14, Bağcılar / İstanbul</span>
                            </div>
                            <div>
                                <span class="text-[10px] text-gray-500 uppercase block font-bold">Doğrudan Destek</span>
                                <span class="text-idGold-500 font-bold">+90 212 400 00 23</span>
                            </div>
                        </div>
                    </div>

                    <div class="md:col-span-2 bg-idDark-900 p-5 rounded border border-idGold-500/10 space-y-4">
                        <h3 class="font-serif text-lg font-bold text-white">Yeni Talep / Soru Gönder</h3>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs text-gray-400 mb-1">Konu Başlığı</label>
                                <input type="text" id="support-subject" placeholder="Örn: Özel otel projesi teklif talebi" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-xs focus:border-idGold-500 focus:outline-none text-white">
                            </div>
                            <div>
                                <label class="block text-xs text-gray-400 mb-1">Departman</label>
                                <select id="support-dept" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2.5 px-3 text-xs focus:border-idGold-500 focus:outline-none text-white">
                                    <option value="satis">Satış & Pazarlama</option>
                                    <option value="finans">Muhasebe & Cari İşlemler</option>
                                    <option value="lojistik">Sevkiyat & Depo</option>
                                </select>
                            </div>
                        </div>
                        <div>
                            <label class="block text-xs text-gray-400 mb-1">Detaylı Mesajınız</label>
                            <textarea id="support-msg" placeholder="Müşteri temsilciniz için detaylı açıklamanızı buraya yazın..." class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-xs focus:border-idGold-500 focus:outline-none text-white h-28 resize-none"></textarea>
                        </div>
                        <button onclick="submitSupportTicket()" class="px-6 py-2 bg-idGold-500 hover:bg-idGold-600 text-idDark-900 font-bold rounded text-xs transition">
                            Talebi İlet
                        </button>
                    </div>
                </div>
            </section>

            <!-- PAGE: ADMIN CONTROL PANEL -->
            <section id="page-admin" class="page-view space-y-6 hidden">
                <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 border-b border-idGold-500/20 pb-4">
                    <div>
                        <h2 class="font-serif text-2xl font-bold text-idGold-500">Yönetim ve Entegrasyon Paneli</h2>
                        <p class="text-xs text-gray-400 mt-1">Odoo ERP Entegrasyonunu kontrol edin, portal içeriklerini, ürün kataloğunu, bayileri ve talepleri anlık düzenleyin.</p>
                    </div>
                </div>

                <!-- Admin Navigation Tabs -->
                <div class="flex flex-wrap gap-2 border-b border-idGold-500/10 pb-3">
                    <button onclick="navigateAdmin('odoo-settings')" id="admin-tab-odoo-settings" class="px-4 py-2 rounded text-xs font-bold transition-all bg-idGold-500 text-idDark-950">
                        <i class="fa-solid fa-arrows-spin mr-1.5"></i>Odoo ERP Ayarları
                    </button>
                    <button onclick="navigateAdmin('product-manager')" id="admin-tab-product-manager" class="px-4 py-2 rounded text-xs font-bold transition-all text-gray-400 hover:text-white hover:bg-idDark-900">
                        <i class="fa-solid fa-boxes-stacked mr-1.5"></i>Ürün Kataloğu Yönetimi
                    </button>
                    <button onclick="navigateAdmin('portal-settings')" id="admin-tab-portal-settings" class="px-4 py-2 rounded text-xs font-bold transition-all text-gray-400 hover:text-white hover:bg-idDark-900">
                        <i class="fa-solid fa-sliders mr-1.5"></i>Bayi Cari & Limit Ayarları
                    </button>
                    <button onclick="navigateAdmin('announcements-manager')" id="admin-tab-announcements-manager" class="px-4 py-2 rounded text-xs font-bold transition-all text-gray-400 hover:text-white hover:bg-idDark-900">
                        <i class="fa-solid fa-bullhorn mr-1.5"></i>Duyuru & Kampanya Yönetimi
                    </button>
                    <button onclick="navigateAdmin('claims-manager')" id="admin-tab-claims-manager" class="px-4 py-2 rounded text-xs font-bold transition-all text-gray-400 hover:text-white hover:bg-idDark-900">
                        <i class="fa-solid fa-heart-crack mr-1.5"></i>Zayiat / Hasar Talepleri
                    </button>
                </div>

                <!-- ADMIN SUBTAB 1: ODOO SETTINGS & INTEGRATION -->
                <div id="admin-section-odoo-settings" class="admin-tab-view space-y-6">
                    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                        <!-- Odoo Connection Parameters Form -->
                        <div class="bg-idDark-900 border border-idGold-500/10 p-5 rounded-lg space-y-4">
                            <h3 class="font-serif text-base font-bold text-white pb-2 border-b border-idGold-500/10">Odoo API Kimlik Bilgileri</h3>
                            <div class="space-y-3 text-xs">
                                <div>
                                    <label class="block text-gray-400 mb-1 font-semibold">Odoo Sunucu URL'i</label>
                                    <input type="text" id="odoo-input-url" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:border-idGold-500 focus:outline-none">
                                </div>
                                <div>
                                    <label class="block text-gray-400 mb-1 font-semibold">Veritabanı Adı (Database Name)</label>
                                    <input type="text" id="odoo-input-db" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:border-idGold-500 focus:outline-none">
                                </div>
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                    <div>
                                        <label class="block text-gray-400 mb-1 font-semibold">Kullanıcı E-Postası</label>
                                        <input type="text" id="odoo-input-user" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:border-idGold-500 focus:outline-none">
                                    </div>
                                    <div>
                                        <label class="block text-gray-400 mb-1 font-semibold">API Key / Şifre</label>
                                        <input type="password" id="odoo-input-key" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:border-idGold-500 focus:outline-none">
                                    </div>
                                </div>
                                <div>
                                    <label class="block text-gray-400 mb-1 font-semibold">Senkronizasyon Sıklığı</label>
                                    <select id="odoo-input-interval" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:border-idGold-500 focus:outline-none">
                                        <option value="hourly">Her Saat Başı Otomatik</option>
                                        <option value="daily">Günde 1 Defa (Rutin)</option>
                                        <option value="manual">Yalnızca Manuel Senkronize Et</option>
                                    </select>
                                </div>
                            </div>
                            <div class="flex gap-2 pt-2">
                                <button onclick="saveOdooSettings()" class="flex-1 py-2 bg-idGold-500 hover:bg-idGold-600 text-idDark-950 font-bold text-xs rounded transition text-center">Ayarları Kaydet</button>
                                <button onclick="testOdooConnection()" class="flex-1 py-2 bg-[#151618] border border-idGold-500/30 text-idGold-500 hover:bg-idGold-500/10 font-bold text-xs rounded transition text-center">Bağlantıyı Test Et</button>
                            </div>
                        </div>

                        <!-- Odoo Entegrasyon Simülatörü Kontrolleri -->
                        <div class="bg-idDark-900 border border-idGold-500/10 p-5 rounded-lg flex flex-col justify-between">
                            <div class="space-y-4">
                                <h3 class="font-serif text-base font-bold text-white pb-2 border-b border-idGold-500/10">Manuel Entegrasyon Tetikleyicileri</h3>
                                <p class="text-xs text-gray-400">Odoo ERP API üzerinden veri transferlerini anlık simüle etmek için aşağıdaki tetikleyicileri kullanın:</p>
                                
                                <div class="space-y-2.5">
                                    <button onclick="triggerOdooProductSync()" class="w-full py-2.5 bg-idDark-800 hover:bg-idDark-950 border border-idGold-500/20 rounded text-left px-4 text-xs font-semibold flex items-center justify-between text-white group transition">
                                        <span><i class="fa-solid fa-cube text-idGold-500 mr-2"></i> Odoo'dan Ürün & Stok Çek</span>
                                        <i class="fa-solid fa-angle-right text-gray-500 group-hover:translate-x-1 transition"></i>
                                    </button>
                                    <button onclick="triggerOdooOrderSync()" class="w-full py-2.5 bg-idDark-800 hover:bg-idDark-950 border border-idGold-500/20 rounded text-left px-4 text-xs font-semibold flex items-center justify-between text-white group transition">
                                        <span><i class="fa-solid fa-truck-ramp-box text-idGold-500 mr-2"></i> Siparişleri Odoo'ya Gönder</span>
                                        <i class="fa-solid fa-angle-right text-gray-500 group-hover:translate-x-1 transition"></i>
                                    </button>
                                    <button onclick="triggerOdooCariSync()" class="w-full py-2.5 bg-idDark-800 hover:bg-idDark-950 border border-idGold-500/20 rounded text-left px-4 text-xs font-semibold flex items-center justify-between text-white group transition">
                                        <span><i class="fa-solid fa-address-card text-idGold-500 mr-2"></i> Cari Kart Mutabakatı Yap</span>
                                        <i class="fa-solid fa-angle-right text-gray-500 group-hover:translate-x-1 transition"></i>
                                    </button>
                                </div>
                            </div>
                            <div class="border-t border-idGold-500/5 pt-4 mt-4 text-xs text-gray-500 space-y-1">
                                <div class="flex justify-between">
                                    <span>Son Başarılı Senkronizasyon:</span>
                                    <strong class="text-white font-semibold" id="odoo-last-sync-time">18.06.2026 14:32</strong>
                                </div>
                                <div class="flex justify-between">
                                    <span>Aktarım Protokolü:</span>
                                    <strong class="text-white font-semibold">Odoo XML-RPC (v16+)</strong>
                                </div>
                            </div>
                        </div>

                        <!-- Odoo Entegrasyon Log Kayıtları -->
                        <div class="bg-idDark-900 border border-idGold-500/10 p-5 rounded-lg flex flex-col">
                            <h3 class="font-serif text-base font-bold text-white pb-2 border-b border-idGold-500/10 mb-3 flex justify-between items-center">
                                <span>Odoo API Entegrasyon Logları</span>
                                <button onclick="clearOdooLogs()" class="text-[10px] text-red-400 hover:underline">Temizle</button>
                            </h3>
                            <div class="flex-1 bg-idDark-950 rounded p-3 font-mono text-[11px] overflow-y-auto max-h-[220px] space-y-2 text-gray-400" id="odoo-logs-container">
                                <!-- Logs dynamically populated -->
                            </div>
                        </div>
                    </div>
                </div>

                <!-- ADMIN SUBTAB 2: PRODUCT MANAGER (CRUD Products) -->
                <div id="admin-section-product-manager" class="admin-tab-view space-y-6 hidden">
                    <div class="flex flex-col lg:flex-row gap-6">
                        <!-- Product List Table -->
                        <div class="flex-1 bg-idDark-900 p-5 rounded-lg border border-idGold-500/10">
                            <div class="flex justify-between items-center mb-4">
                                <h3 class="font-serif text-base font-bold text-white">Aktif Ürün Kataloğu (Düzenle / Sil)</h3>
                                <button onclick="prepAddProduct()" class="px-3 py-1.5 bg-idGold-500 text-idDark-950 font-bold text-xs rounded hover:bg-idGold-600 transition flex items-center gap-1">
                                    <i class="fa-solid fa-plus"></i> Yeni Ürün Ekle
                                </button>
                            </div>
                            <div class="overflow-x-auto">
                                <table class="w-full text-left text-xs text-gray-400">
                                    <thead class="text-[10px] text-gray-500 uppercase border-b border-idGold-500/10">
                                        <tr>
                                            <th class="py-2.5 px-3">Görsel</th>
                                            <th class="py-2.5 px-3">Ürün Adı</th>
                                            <th class="py-2.5 px-3">Kod</th>
                                            <th class="py-2.5 px-3">Koleksiyon</th>
                                            <th class="py-2.5 px-3 text-right">Liste Fiyatı</th>
                                            <th class="py-2.5 px-3 text-right">Stok</th>
                                            <th class="py-2.5 px-3 text-center">İşlem</th>
                                        </tr>
                                    </thead>
                                    <tbody id="admin-product-table-body">
                                        <!-- Populated via Javascript -->
                                    </tbody>
                                </table>
                            </div>
                        </div>

                        <!-- Product Form (Add / Edit Pane) -->
                        <div class="w-full lg:w-80 bg-idDark-900 p-5 rounded-lg border border-idGold-500/10 h-fit space-y-4">
                            <h3 class="font-serif text-base font-bold text-white pb-2 border-b border-idGold-500/10" id="product-form-title">Ürün Ekle / Düzenle</h3>
                            <input type="hidden" id="prod-form-id" value="">
                            <div class="space-y-3 text-xs">
                                <div>
                                    <label class="block text-gray-400 mb-1 font-semibold">Ürün Adı</label>
                                    <input type="text" id="prod-form-name" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500">
                                </div>
                                <div class="grid grid-cols-2 gap-2">
                                    <div>
                                        <label class="block text-gray-400 mb-1 font-semibold">Ürün Kodu</label>
                                        <input type="text" id="prod-form-code" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500">
                                    </div>
                                    <div>
                                        <label class="block text-gray-400 mb-1 font-semibold">Koleksiyon/Seri</label>
                                        <input type="text" id="prod-form-series" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500" placeholder="Örn: Modest">
                                    </div>
                                </div>
                                <div>
                                    <label class="block text-gray-400 mb-1 font-semibold">Kategori</label>
                                    <select id="prod-form-category" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500">
                                        <option value="Yemek Tabakları">Yemek Tabakları</option>
                                        <option value="Çukur Tabaklar">Çukur Tabaklar</option>
                                        <option value="Kaseler">Kaseler</option>
                                        <option value="Sunum Tabakları">Sunum Tabakları</option>
                                        <option value="Kayık Tabaklar">Kayık Tabaklar</option>
                                        <option value="Fincanlar">Fincanlar</option>
                                    </select>
                                </div>
                                <div class="grid grid-cols-2 gap-2">
                                    <div>
                                        <label class="block text-gray-400 mb-1 font-semibold">Liste Fiyatı (TL)</label>
                                        <input type="number" id="prod-form-price" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500">
                                    </div>
                                    <div>
                                        <label class="block text-gray-400 mb-1 font-semibold">Stok Adeti</label>
                                        <input type="number" id="prod-form-stock" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500">
                                    </div>
                                </div>
                                <div>
                                    <label class="block text-gray-400 mb-1 font-semibold">Görsel URL</label>
                                    <input type="text" id="prod-form-img" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500 text-[10px]" placeholder="https://unsplash.com/...">
                                </div>
                            </div>
                            <div class="flex gap-2 pt-2">
                                <button onclick="saveProductForm()" class="flex-1 py-2 bg-idGold-500 hover:bg-idGold-600 text-idDark-950 font-bold text-xs rounded transition text-center" id="prod-form-save-btn">Ürünü Kaydet</button>
                                <button onclick="clearProductForm()" class="px-3 py-2 bg-idDark-800 text-gray-400 rounded hover:text-white hover:bg-idDark-950 transition text-xs"><i class="fa-solid fa-rotate-left"></i></button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- ADMIN SUBTAB 3: PORTAL SETTINGS (Modify Portal Data) -->
                <div id="admin-section-portal-settings" class="admin-tab-view space-y-6 hidden">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <!-- Custom Dealer Profile Properties -->
                        <div class="bg-idDark-900 border border-idGold-500/10 p-5 rounded-lg space-y-4">
                            <h3 class="font-serif text-base font-bold text-white pb-2 border-b border-idGold-500/10">Aktif Bayi Profil Bilgileri & İskonto Düzenleyici</h3>
                            <p class="text-xs text-gray-400">Aşağıdaki alanları değiştirerek bayi portalının ismini, iskontosunu ve cari bilgilerini anında özelleştirebilirsiniz:</p>
                            
                            <div class="space-y-3.5 text-xs">
                                <div>
                                    <label class="block text-gray-400 mb-1 font-semibold">Bayi Cari Şirket Unvanı</label>
                                    <input type="text" id="setting-dealer-company" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500">
                                </div>
                                <div class="grid grid-cols-2 gap-3">
                                    <div>
                                        <label class="block text-gray-400 mb-1 font-semibold">Bayi ERP Kodu</label>
                                        <input type="text" id="setting-dealer-code" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500">
                                    </div>
                                    <div>
                                        <label class="block text-gray-400 mb-1 font-semibold">Bayi Kategori/Segment</label>
                                        <input type="text" id="setting-dealer-tier" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500">
                                    </div>
                                </div>
                                <div>
                                    <label class="block text-gray-400 mb-1 font-semibold">Net Bayi İskontosu Oranı (Örn: 0.40 yazarak %40 iskonto tanımlayın)</label>
                                    <input type="number" step="0.01" id="setting-dealer-discount" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500">
                                </div>
                            </div>
                        </div>

                        <!-- Custom Dealer Finance Limits -->
                        <div class="bg-idDark-900 border border-idGold-500/10 p-5 rounded-lg space-y-4 flex flex-col justify-between">
                            <div class="space-y-4">
                                <h3 class="font-serif text-base font-bold text-white pb-2 border-b border-idGold-500/10">Finansal Limit & Cari Risk Bilgileri</h3>
                                <p class="text-xs text-gray-400">Bayinin cari borç miktarını ve açık hesap kredi limitlerini güncelleyin:</p>
                                
                                <div class="space-y-3.5 text-xs">
                                    <div>
                                        <label class="block text-gray-400 mb-1 font-semibold">Tanımlı Cari Kredi Limiti (TL)</label>
                                        <input type="number" id="setting-dealer-credit" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500">
                                    </div>
                                    <div>
                                        <label class="block text-gray-400 mb-1 font-semibold">Bayi Cari Açık Hesap Borcu (TL)</label>
                                        <input type="number" id="setting-dealer-balance" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500">
                                    </div>
                                </div>
                            </div>

                            <button onclick="savePortalCustomizer()" class="w-full py-2.5 bg-idGold-500 hover:bg-idGold-600 text-idDark-950 font-bold text-xs rounded transition text-center mt-4">
                                Cari & Profil Bilgilerini Güncelle (Kaydet)
                            </button>
                        </div>
                    </div>
                </div>

                <!-- ADMIN SUBTAB 4: ANNOUNCEMENTS MANAGER (Campaign notices) -->
                <div id="admin-section-announcements-manager" class="admin-tab-view space-y-6 hidden">
                    <div class="flex flex-col lg:flex-row gap-6">
                        <!-- Announcements List -->
                        <div class="flex-1 bg-idDark-900 p-5 rounded-lg border border-idGold-500/10">
                            <h3 class="font-serif text-base font-bold text-white mb-4">Aktif Bayi Duyuru & Kampanyaları</h3>
                            <div class="space-y-3" id="admin-announcements-list-container">
                                <!-- Populated dynamically -->
                            </div>
                        </div>

                        <!-- Add Announcement Form -->
                        <div class="w-full lg:w-80 bg-idDark-900 p-5 rounded-lg border border-idGold-500/10 h-fit space-y-4">
                            <h3 class="font-serif text-base font-bold text-white pb-2 border-b border-idGold-500/10">Yeni Duyuru / Kampanya Ekle</h3>
                            <div class="space-y-3 text-xs">
                                <div>
                                    <label class="block text-gray-400 mb-1 font-semibold">Duyuru Başlığı</label>
                                    <input type="text" id="ann-form-title" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500" placeholder="Ekstra %5 Sepet İndirimi">
                                </div>
                                <div>
                                    <label class="block text-gray-400 mb-1 font-semibold">İçerik Açıklaması</label>
                                    <textarea id="ann-form-content" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500 h-28 resize-none" placeholder="Kampanya detaylarını yazın..."></textarea>
                                </div>
                                <div>
                                    <label class="block text-gray-400 mb-1 font-semibold">Tarih Bilgisi / Zaman</label>
                                    <input type="text" id="ann-form-date" class="w-full bg-[#151618] border border-idGold-500/20 rounded py-2 px-3 text-white focus:outline-none focus:border-idGold-500" placeholder="Örn: Bugün, 2 gün önce">
                                </div>
                            </div>
                            <button onclick="submitAnnouncementForm()" class="w-full py-2.5 bg-idGold-500 hover:bg-idGold-600 text-idDark-950 font-bold text-xs rounded transition text-center">
                                Duyuruyu Yayınla
                            </button>
                        </div>
                    </div>
                </div>

                <!-- ADMIN SUBTAB 5: CLAIMS INSPECTOR (Review Broken / Damaged Items) -->
                <div id="admin-section-claims-manager" class="admin-tab-view space-y-6 hidden">
                    <div class="bg-idDark-900 p-5 rounded-lg border border-idGold-500/10 space-y-4">
                        <div class="flex justify-between items-center pb-2 border-b border-idGold-500/10">
                            <h3 class="font-serif text-base font-bold text-white">Gelen Hasar / Zayiat Taleplerini Denetle</h3>
                            <span class="text-xs text-gray-400">Bayilerden gelen kırık/kusurlu porselen yedek parça talepleri</span>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="w-full text-left text-xs text-gray-400">
                                <thead class="text-[10px] text-gray-500 uppercase border-b border-idGold-500/10">
                                    <tr>
                                        <th class="py-2.5 px-3">Talep No</th>
                                        <th class="py-2.5 px-3">Tarih</th>
                                        <th class="py-2.5 px-3">Ürün Kodu</th>
                                        <th class="py-2.5 px-3">Adet</th>
                                        <th class="py-2.5 px-3">Hasar Nedeni</th>
                                        <th class="py-2.5 px-3">Güncel Durum</th>
                                        <th class="py-2.5 px-3 text-right">İşlemler</th>
                                    </tr>
                                </thead>
                                <tbody id="admin-claims-tbody">
                                    <!-- Populated dynamically -->
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </section>
        </main>
    </div>

    <script>
        // Switch between Dealer view and Admin view
        function toggleAdminMode() {
            state.isAdminMode = !state.isAdminMode;
            
            const btn = document.getElementById('admin-mode-toggle-btn');
            const btnText = document.getElementById('toggle-btn-text');
            const statsBox = document.getElementById('admin-quickstats-box');
            const repBox = document.getElementById('representative-box');

            if (state.isAdminMode) {
                // Switch to Admin Mod
                btn.className = "px-3.5 py-2 bg-idGold-500 text-idDark-950 border border-idGold-500 rounded font-bold text-xs flex items-center gap-1.5 transition-all focus:outline-none shadow-lg shadow-idGold-500/20";
                btnText.textContent = "Bayi Moduna Dön";
                statsBox.classList.remove('hidden');
                repBox.classList.add('hidden');
                
                showToast("Yönetici moduna geçildi. Tüm kontrol sizde!", "success");
                navigateTo('admin');
            } else {
                // Switch back to Dealer Mod
                btn.className = "px-3.5 py-2 bg-idDark-800 hover:bg-idGold-500/20 border border-idGold-500/40 text-idGold-500 hover:text-white rounded font-bold text-xs flex items-center gap-1.5 transition-all focus:outline-none";
                btnText.textContent = "Admin Moduna Geç";
                statsBox.classList.add('hidden');
                repBox.classList.remove('hidden');
                
                showToast("Bayi arayüzüne başarıyla dönüldü.", "success");
                navigateTo('dashboard');
            }
        }

        // Navigation Helper (For main tabs)
        function navigateTo(tabId) {
            state.activeTab = tabId;
            
            // Hide all pages, show active
            document.querySelectorAll('.page-view').forEach(p => p.classList.add('hidden'));
            const activePage = document.getElementById(`page-${tabId}`);
            if (activePage) activePage.classList.remove('hidden');

            // Render navigation layout
            renderSidebar();
            
            // Render specific components depending on active tab
            if (tabId === 'dashboard') {
                renderDashboard();
            } else if (tabId === 'catalog') {
                renderCatalog();
            } else if (tabId === 'cart') {
                renderCart();
            } else if (tabId === 'orders') {
                renderOrders();
            } else if (tabId === 'financials') {
                renderFinancials();
            } else if (tabId === 'claims') {
                renderClaims();
            } else if (tabId === 'admin') {
                renderAdminView();
            }
        }

        // Subtab switching inside Admin Panel
        function navigateAdmin(subtabId) {
            state.activeAdminTab = subtabId;
            
            // Hide all admin subtab sections
            document.querySelectorAll('.admin-tab-view').forEach(s => s.classList.add('hidden'));
            // Remove active classes from buttons
            const buttons = [
                'odoo-settings', 'product-manager', 'portal-settings', 'announcements-manager', 'claims-manager'
            ];
            buttons.forEach(btnId => {
                const btn = document.getElementById(`admin-tab-${btnId}`);
                if (btn) {
                    btn.className = "px-4 py-2 rounded text-xs font-bold transition-all text-gray-400 hover:text-white hover:bg-idDark-900";
                }
            });

            // Show current active subtab and highlight button
            const activeSec = document.getElementById(`admin-section-${subtabId}`);
            if (activeSec) activeSec.classList.remove('hidden');

            const activeBtn = document.getElementById(`admin-tab-${subtabId}`);
            if (activeBtn) {
                activeBtn.className = "px-4 py-2 rounded text-xs font-bold transition-all bg-idGold-500 text-idDark-950";
            }

            // Sync forms or logs with active subtab
            if (subtabId === 'odoo-settings') {
                populateOdooSettingsForm();
                renderOdooLogs();
            } else if (subtabId === 'product-manager') {
                renderAdminProductTable();
            } else if (subtabId === 'portal-settings') {
                populatePortalSettingsForm();
            } else if (subtabId === 'announcements-manager') {
                renderAdminAnnouncements();
            } else if (subtabId === 'claims-manager') {
                renderAdminClaims();
            }
        }

        // Render Sidebar Menu Elements Dynamically
        function renderSidebar() {
            const sidebar = document.getElementById('desktop-sidebar-nav');
            
            let menuItems = [];
            if (state.isAdminMode) {
                menuItems = [
                    { id: 'admin', label: 'Yönetim Merkezi', icon: 'fa-sliders' },
                    { id: 'catalog', label: 'Ürün Kataloğu (Önizle)', icon: 'fa-tableware-knife' },
                    { id: 'dashboard', label: 'Bayi Paneli (Önizle)', icon: 'fa-chart-line' }
                ];
            } else {
                menuItems = [
                    { id: 'dashboard', label: 'Ana Panel', icon: 'fa-chart-line' },
                    { id: 'catalog', label: 'B2B Ürün Kataloğu', icon: 'fa-tableware-knife' },
                    { id: 'orders', label: 'Siparişlerim', icon: 'fa-box-open' },
                    { id: 'financials', label: 'Cari Hesap Ekstresi', icon: 'fa-calculator' },
                    { id: 'claims', label: 'Zayiat / Hasar Bildirimi', icon: 'fa-heart-crack' },
                    { id: 'support', label: 'Destek & İletişim', icon: 'fa-headset' }
                ];
            }

            sidebar.innerHTML = menuItems.map(item => {
                const isActive = state.activeTab === item.id;
                const activeClass = isActive 
                    ? 'bg-idGold-500 text-idDark-950 font-bold shadow-lg shadow-idGold-500/20 border-r-4 border-white' 
                    : 'text-gray-400 hover:bg-idDark-900 hover:text-white border-r-4 border-transparent';
                
                return `
                    <button onclick="navigateTo('${item.id}')" class="flex items-center space-x-3 w-full py-3 px-4 rounded-lg text-left text-sm transition-all duration-200 ${activeClass}">
                        <i class="fa-solid ${item.icon} w-5 text-base"></i>
                        <span>${item.label}</span>
                    </button>
                `;
            }).join('');
        }

        // Display interactive Notifications (Toast)
        function showToast(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            
            const bgClass = type === 'success' ? 'bg-emerald-950 border-emerald-500 text-emerald-300' : 'bg-red-950 border-red-500 text-red-300';
            const iconClass = type === 'success' ? 'fa-check-circle' : 'fa-triangle-exclamation';

            toast.className = `flex items-center gap-3 px-4 py-3 rounded-lg border shadow-xl transition-all duration-300 translate-y-2 opacity-0 text-xs font-semibold ${bgClass}`;
            toast.innerHTML = `
                <i class="fa-solid ${iconClass} text-sm"></i>
                <span>${message}</span>
            `;

            container.appendChild(toast);
            
            // Animate In
            setTimeout(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            }, 50);

            // Out & Remove
            setTimeout(() => {
                toast.classList.add('translate-y-2', 'opacity-0');
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }

        function formatCurrency(val) {
            return new Intl.NumberFormat('tr-TR', { style: 'currency', currency: 'TRY' }).format(val);
        }

        function updateCartBadge() {
            const totalItems = state.cart.reduce((sum, item) => sum + item.quantity, 0);
            document.getElementById('cart-badge').textContent = totalItems;
        }

        // Initialize and Update Header values (Instantly synced with admin edits)
        function updateHeaderUI() {
            document.getElementById('header-company-name').textContent = state.dealerCompany;
            document.getElementById('header-balance').textContent = formatCurrency(state.balance);
            document.getElementById('header-tier').textContent = `${state.dealerTier} (%${Math.round(state.dealerDiscount * 100)})`;
            document.getElementById('header-odoo-status').innerHTML = state.odoo.status === 'Connected' 
                ? `<span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span> Odoo Bağlı`
                : `<span class="w-2 h-2 rounded-full bg-red-500 animate-pulse"></span> Odoo Kesildi`;
            
            // Sync mobile names as well
            document.getElementById('mobile-menu-company-name').textContent = state.dealerCompany;
            document.getElementById('mobile-menu-code').textContent = `Bayi Kod: ${state.dealerCode}`;

            // Sync details on dashboard welcome panel too
            document.getElementById('dash-dealer-name').textContent = state.dealerCompany.replace("A.Ş.", "").replace("LTD. ŞTİ.", "");
            document.getElementById('dash-discount-rate').textContent = `%${Math.round(state.dealerDiscount * 100)} net iskonto`;
            document.getElementById('dash-balance').textContent = formatCurrency(state.balance);
            document.getElementById('dash-credit-limit').textContent = formatCurrency(state.creditLimit);

            // Risk progress bar calculations
            const limitRatio = Math.min(100, (state.balance / state.creditLimit) * 100);
            document.getElementById('dash-limit-bar').style.width = `${limitRatio}%`;
            document.getElementById('dash-limit-ratio').textContent = `Kullanılan limit oranı: %${limitRatio.toFixed(1)}`;

            // Sync open financials labels
            document.getElementById('fin-open-balance').textContent = formatCurrency(state.balance);
            document.getElementById('fin-available-limit').textContent = formatCurrency(state.creditLimit - state.balance);

            // Sync total sum in dashboard statistics
            const totalSum = state.orders.reduce((sum, o) => sum + o.total, 0);
            document.getElementById('dash-total-orders-amount').textContent = formatCurrency(totalSum);

            // Sync admin statistics panel
            document.getElementById('admin-total-products').textContent = state.products.length;
            document.getElementById('admin-open-orders').textContent = state.orders.filter(o => o.status === 'Onay Bekliyor' || o.status === 'Kargoya Verildi').length;

            updateCartBadge();
        }

        function renderDashboard() {
            // Render announcements on home dashboard
            const annContainer = document.getElementById('dashboard-announcements');
            annContainer.innerHTML = state.announcements.map(ann => `
                <div class="p-3.5 bg-idDark-800 rounded border-l-2 border-idGold-500/40 hover:border-idGold-500 transition">
                    <div class="flex justify-between items-center">
                        <h4 class="text-xs font-bold text-white">${ann.title}</h4>
                        <span class="text-[9px] text-gray-500">${ann.date}</span>
                    </div>
                    <p class="text-[11px] text-gray-400 mt-1 line-clamp-2">${ann.content}</p>
                </div>
            `).join('');

            // Render orders on dashboard
            const ordersTbody = document.getElementById('dash-orders-tbody');
            ordersTbody.innerHTML = state.orders.map(order => `
                <tr class="border-b border-idGold-500/5 hover:bg-idDark-900 transition text-xs">
                    <td class="py-3 px-4 font-bold text-idGold-500 cursor-pointer" onclick="navigateTo('orders')">${order.id}</td>
                    <td class="py-3 px-4">${order.date}</td>
                    <td class="py-3 px-4">${order.details}</td>
                    <td class="py-3 px-4 font-semibold text-white">${formatCurrency(order.total)}</td>
                    <td class="py-3 px-4">
                        <span class="px-2 py-0.5 rounded text-[10px] font-bold ${getStatusStyle(order.status)}">${order.status}</span>
                    </td>
                    <td class="py-3 px-4 text-center">
                        <span class="text-xs ${order.odooSync ? 'text-emerald-400' : 'text-gray-500'}" title="${order.odooSync ? 'Odoo ERP sistemine aktarıldı' : 'Beklemede'}">
                            <i class="fa-solid ${order.odooSync ? 'fa-cloud-arrow-up' : 'fa-hourglass-half'}"></i>
                        </span>
                    </td>
                </tr>
            `).join('');
        }

        function getStatusStyle(status) {
            switch(status) {
                case 'Teslim Edildi': return 'bg-emerald-950 text-emerald-400 border border-emerald-500/20';
                case 'Kargoya Verildi': return 'bg-blue-950 text-blue-400 border border-blue-500/20';
                case 'Onay Bekliyor': return 'bg-yellow-950 text-yellow-400 border border-yellow-500/20';
                case 'Reddedildi': return 'bg-red-950 text-red-400 border border-red-500/20';
                default: return 'bg-gray-800 text-gray-400';
            }
        }

        let activeFilters = { search: '', category: 'all', series: 'all' };

        function renderCatalog() {
            const grid = document.getElementById('catalog-product-grid');
            
            const filteredProducts = state.products.filter(p => {
                const matchesSearch = p.name.toLowerCase().includes(activeFilters.search.toLowerCase()) || p.code.toLowerCase().includes(activeFilters.search.toLowerCase());
                const matchesCategory = activeFilters.category === 'all' || p.category === activeFilters.category;
                const matchesSeries = activeFilters.series === 'all' || p.series === activeFilters.series;
                return matchesSearch && matchesCategory && matchesSeries;
            });

            if (filteredProducts.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full py-12 text-center text-gray-400">
                        <i class="fa-solid fa-folder-open text-4xl text-idGold-500/30 mb-3"></i>
                        <p class="text-sm">Aradığınız kriterlere uygun ürün bulunamadı.</p>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filteredProducts.map(p => {
                const discountedPrice = p.price * (1 - state.dealerDiscount);
                return `
                    <div class="bg-idDark-900 border border-idGold-500/10 rounded-lg overflow-hidden flex flex-col justify-between group hover:border-idGold-500/30 transition-all duration-300">
                        <div class="relative overflow-hidden aspect-video bg-[#1a1c1e]">
                            <img src="${p.img}" alt="${p.name}" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105" onerror="this.onerror=null;this.src='https://placehold.co/500x300/1b1c1e/c5a059?text=ID+FINE';">
                            <span class="absolute top-2 left-2 bg-idDark-950/80 border border-idGold-500/20 text-idGold-500 text-[9px] font-bold px-2 py-0.5 rounded tracking-wider uppercase">${p.series} Koleksiyonu</span>
                        </div>
                        <div class="p-4 space-y-2 flex-1 flex flex-col justify-between">
                            <div>
                                <span class="text-[9px] text-gray-500 font-bold tracking-widest uppercase block">${p.category}</span>
                                <h4 class="text-xs font-semibold text-white tracking-wide leading-tight line-clamp-2 mt-1 min-h-[2rem]">${p.name}</h4>
                                <p class="text-[10px] text-gray-500">Kod: <strong class="text-gray-400">${p.code}</strong></p>
                            </div>

                            <div class="pt-2 border-t border-idGold-500/5 mt-2">
                                <div class="flex items-center justify-between">
                                    <div class="text-left">
                                        <span class="text-[10px] text-gray-500 block">Katalog Liste Fiyatı</span>
                                        <span class="text-xs line-through text-gray-500 font-medium">${formatCurrency(p.price)}</span>
                                    </div>
                                    <div class="text-right">
                                        <span class="text-[10px] text-idGold-500 font-bold block">Bayi Net Fiyatı</span>
                                        <span class="text-sm font-bold text-white">${formatCurrency(discountedPrice)}</span>
                                    </div>
                                </div>

                                <div class="flex items-center justify-between text-[11px] text-gray-500 mt-2.5">
                                    <span>Stok: 
                                        <span class="font-semibold ${p.stock > 100 ? 'text-emerald-400' : 'text-yellow-500'}">${p.stock} Adet</span>
                                    </span>
                                </div>
                            </div>

                            <div class="flex gap-2 pt-2 mt-2">
                                <input type="number" id="qty-input-${p.id}" value="24" min="1" class="w-16 bg-[#151618] border border-idGold-500/20 text-white rounded text-center text-xs font-bold focus:outline-none focus:border-idGold-500">
                                <button onclick="addToCart(${p.id})" class="flex-1 py-1.5 bg-idGold-500 hover:bg-idGold-600 text-idDark-900 font-bold text-xs rounded transition flex items-center justify-center gap-1.5">
                                    <i class="fa-solid fa-cart-plus"></i> Ekle
                                </button>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function handleCatalogSearch(e) {
            activeFilters.search = e.target.value;
            renderCatalog();
        }

        function handleCatalogCategoryFilter(e) {
            activeFilters.category = e.target.value;
            renderCatalog();
        }

        function handleCatalogSeriesFilter(e) {
            activeFilters.series = e.target.value;
            renderCatalog();
        }

        function addToCart(productId) {
            const qtyInput = document.getElementById(`qty-input-${productId}`);
            const qty = parseInt(qtyInput.value) || 1;
            
            const product = state.products.find(p => p.id === productId);
            if (!product) return;

            const existingCartItem = state.cart.find(item => item.productId === productId);
            if (existingCartItem) {
                existingCartItem.quantity += qty;
            } else {
                state.cart.push({ productId, quantity: qty });
            }

            showToast(`${product.name} (${qty} adet) sepete eklendi.`);
            updateHeaderUI();
        }

        function renderCart() {
            const container = document.getElementById('cart-items-container');
            
            if (state.cart.length === 0) {
                container.innerHTML = `
                    <div class="bg-idDark-900 p-8 rounded-lg text-center border border-idGold-500/10 text-gray-400">
                        <i class="fa-solid fa-cart-arrow-down text-5xl text-idGold-500/20 mb-3 animate-pulse"></i>
                        <p class="text-sm">Sepetinizde aktif bir ürün bulunmamaktadır.</p>
                        <button onclick="navigateTo('catalog')" class="mt-4 px-4 py-2 bg-idGold-500 hover:bg-idGold-600 text-idDark-950 font-bold text-xs rounded">Kataloğu İncele</button>
                    </div>
                `;
                updateCheckoutSummary(0);
                return;
            }

            let rawSubtotal = 0;

            container.innerHTML = state.cart.map(item => {
                const product = state.products.find(p => p.id === item.productId);
                if (!product) return '';

                const itemRawTotal = product.price * item.quantity;
                rawSubtotal += itemRawTotal;

                return `
                    <div class="bg-idDark-900 border border-idGold-500/10 p-4 rounded-lg flex flex-col sm:flex-row items-center justify-between gap-4 hover:border-idGold-500/20 transition">
                        <div class="flex items-center gap-4 w-full sm:w-auto">
                            <img src="${product.img}" alt="${product.name}" class="w-16 h-12 object-cover rounded border border-idGold-500/10">
                            <div>
                                <h4 class="text-xs font-bold text-white line-clamp-1">${product.name}</h4>
                                <span class="text-[10px] text-gray-500 block">Koleksiyon: ${product.series} | Kategori: ${product.category}</span>
                                <span class="text-[10px] text-idGold-500 block mt-0.5">Birim Liste Fiyatı: ${formatCurrency(product.price)}</span>
                            </div>
                        </div>

                        <div class="flex items-center justify-between sm:justify-end gap-6 w-full sm:w-auto">
                            <div class="flex items-center gap-1.5 bg-[#151618] border border-idGold-500/20 rounded px-1 py-0.5">
                                <button onclick="updateCartQty(${item.productId}, -6)" class="p-1 text-gray-400 hover:text-white"><i class="fa-solid fa-minus text-[10px]"></i></button>
                                <span class="text-xs font-bold text-white px-2">${item.quantity}</span>
                                <button onclick="updateCartQty(${item.productId}, 6)" class="p-1 text-gray-400 hover:text-white"><i class="fa-solid fa-plus text-[10px]"></i></button>
                            </div>

                            <div class="text-right min-w-[100px]">
                                <span class="text-[10px] text-gray-500 block">Liste Toplamı</span>
                                <span class="text-xs font-semibold text-gray-300">${formatCurrency(itemRawTotal)}</span>
                            </div>

                            <button onclick="removeFromCart(${item.productId})" class="text-gray-500 hover:text-red-400 transition p-1.5"><i class="fa-solid fa-trash-can text-sm"></i></button>
                        </div>
                    </div>
                `;
            }).join('');

            updateCheckoutSummary(rawSubtotal);
        }

        function updateCartQty(productId, diff) {
            const item = state.cart.find(i => i.productId === productId);
            if (item) {
                item.quantity = Math.max(1, item.quantity + diff);
                renderCart();
                updateHeaderUI();
            }
        }

        function removeFromCart(productId) {
            state.cart = state.cart.filter(item => item.productId !== productId);
            renderCart();
            updateHeaderUI();
            showToast('Ürün sepetten kaldırıldı.', 'error');
        }

        function updateCheckoutSummary(rawSubtotal) {
            const discountVal = rawSubtotal * state.dealerDiscount;
            const discountedSubtotal = rawSubtotal - discountVal;
            const taxVal = discountedSubtotal * 0.20; // %20 KDV
            const grandTotal = discountedSubtotal + taxVal;

            document.getElementById('cart-raw-subtotal').textContent = formatCurrency(rawSubtotal);
            document.getElementById('cart-discount-label').textContent = `Bayi İskontosu (%${Math.round(state.dealerDiscount * 100)}):`;
            document.getElementById('cart-discount-amount').textContent = `-${formatCurrency(discountVal)}`;
            document.getElementById('cart-discounted-subtotal').textContent = formatCurrency(discountedSubtotal);
            document.getElementById('cart-tax-amount').textContent = formatCurrency(taxVal);
            document.getElementById('cart-grand-total').textContent = formatCurrency(grandTotal);
        }

        function processOrderCheckout() {
            if (state.cart.length === 0) {
                showToast('Boş sepetle sipariş verilemez.', 'error');
                return;
            }

            let rawSubtotal = 0;
            state.cart.forEach(item => {
                const p = state.products.find(prod => prod.id === item.productId);
                if (p) rawSubtotal += p.price * item.quantity;
            });
            const discountedSubtotal = rawSubtotal * (1 - state.dealerDiscount);
            const grandTotal = discountedSubtotal * 1.20;

            if (grandTotal > state.creditLimit - state.balance) {
                showToast('Yetersiz cari limit! Lütfen finans departmanı veya temsilcinizle iletişime geçin.', 'error');
                return;
            }

            const orderId = `S-${Math.floor(10000 + Math.random() * 90000)}`;
            const today = new Date().toLocaleDateString('tr-TR');
            const nowTime = new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' });

            const newOrder = {
                id: orderId,
                date: today,
                total: grandTotal,
                status: 'Onay Bekliyor',
                tracking: 'Belirlenmedi',
                details: `${state.cart.length} farklı seriden toplam ${state.cart.reduce((s,i)=>s+i.quantity,0)} parça porselen`,
                odooSync: true // Set to synced automatically
            };

            state.orders.unshift(newOrder);

            // Update user balance/cari accounts
            state.balance += grandTotal;
            state.financials.unshift({
                date: today,
                type: 'Fatura',
                docNo: `FT-2026-${Math.floor(1000 + Math.random() * 9000)}`,
                amount: grandTotal,
                balance: state.balance
            });

            // Write Odoo Integration Sync log
            state.odoo.logs.unshift({
                time: `${today} ${nowTime}`,
                type: 'SUCCESS',
                message: `Odoo Entegrasyonu: Yeni sipariş (${orderId}) Odoo ERP sistemine başarıyla aktarıldı, fatura oluşturuldu.`
            });

            // Clear Cart
            state.cart = [];
            updateHeaderUI();
            navigateTo('orders');
            showToast('Tebrikler! Siparişiniz başarıyla alındı ve Odoo ERP sistemine iletildi.');
        }

        function renderOrders() {
            const container = document.getElementById('order-history-list');

            if (state.orders.length === 0) {
                container.innerHTML = `<p class="text-sm text-gray-500">Kayıtlı siparişiniz bulunmamaktadır.</p>`;
                return;
            }

            container.innerHTML = state.orders.map(order => `
                <div class="bg-idDark-900 border border-idGold-500/10 rounded-lg p-5 space-y-4">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-idGold-500/10 pb-3">
                        <div class="flex items-center gap-3">
                            <span class="text-sm font-bold text-idGold-500">${order.id}</span>
                            <span class="text-xs text-gray-500">Tarih: ${order.date}</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <span class="px-2.5 py-1 text-xs font-semibold rounded ${getStatusStyle(order.status)}">${order.status}</span>
                            <span class="text-xs text-gray-400 font-bold bg-[#151618] px-3 py-1 rounded border border-idGold-500/10">${formatCurrency(order.total)}</span>
                        </div>
                    </div>

                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 text-xs text-gray-400">
                        <div>
                            <span class="block text-gray-500 uppercase text-[10px] font-bold">Açıklama / Paket Detayı</span>
                            <p class="text-white font-medium mt-1">${order.details}</p>
                        </div>
                        <div>
                            <span class="block text-gray-500 uppercase text-[10px] font-bold">Kargo & Lojistik Takip No</span>
                            <p class="text-gray-300 font-medium mt-1"><i class="fa-solid fa-truck-ramp-box mr-1.5 text-idGold-500"></i>${order.tracking}</p>
                        </div>
                        <div class="flex gap-2 w-full sm:w-auto justify-end">
                            <button onclick="showToast('Sipariş faturası e-posta adresinize tekrar yönlendirildi.')" class="px-3 py-1.5 bg-[#151618] hover:bg-idDark-800 rounded border border-idGold-500/20 text-idGold-500 transition text-[11px]"><i class="fa-solid fa-file-invoice"></i> PDF Fatura</button>
                            <button onclick="duplicateToCart('${order.id}')" class="px-3 py-1.5 bg-idGold-500 text-idDark-950 hover:bg-idGold-600 rounded transition font-bold text-[11px]"><i class="fa-solid fa-rotate-right"></i> Aynısını Sipariş Et</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function duplicateToCart(orderId) {
            state.cart = [
                { productId: 1, quantity: 48 },
                { productId: 2, quantity: 24 }
            ];
            updateHeaderUI();
            navigateTo('cart');
            showToast('Ürünlerin tekrar siparişi sepetinize yüklendi.');
        }

        function renderFinancials() {
            const tbody = document.getElementById('financials-ledger-tbody');
            tbody.innerHTML = state.financials.map(fin => `
                <tr class="border-b border-idGold-500/5 hover:bg-idDark-900 transition text-xs">
                    <td class="py-3.5 px-4">${fin.date}</td>
                    <td class="py-3.5 px-4">
                        <span class="px-2 py-0.5 rounded text-[10px] font-bold ${fin.type === 'Tahsilat' ? 'bg-emerald-950/80 text-emerald-400 border border-emerald-500/20' : 'bg-red-950/80 text-red-400 border border-red-500/20'}">${fin.type}</span>
                    </td>
                    <td class="py-3.5 px-4 font-mono font-bold">${fin.docNo}</td>
                    <td class="py-3.5 px-4 text-right font-semibold ${fin.type === 'Tahsilat' ? 'text-emerald-400' : 'text-red-400'}">${fin.amount > 0 ? '+' : ''}${formatCurrency(fin.amount)}</td>
                    <td class="py-3.5 px-4 text-right font-bold text-white">${formatCurrency(fin.balance)}</td>
                </tr>
            `).join('');
        }

        function renderClaims() {
            const tbody = document.getElementById('claims-history-tbody');
            tbody.innerHTML = state.claims.map(claim => `
                <tr class="border-b border-idGold-500/5 hover:bg-idDark-900 transition text-xs">
                    <td class="py-3 px-2 font-bold text-idGold-500">${claim.id}</td>
                    <td class="py-3 px-2 font-mono">${claim.product}</td>
                    <td class="py-3 px-2 text-center font-bold text-white">${claim.quantity} Adet</td>
                    <td class="py-3 px-2">
                        <span class="px-2 py-0.5 rounded text-[10px] font-bold ${getStatusStyle(claim.status)}">${claim.status}</span>
                    </td>
                    <td class="py-3 px-2 text-gray-400">${claim.reason}</td>
                </tr>
            `).join('');

            // Also populate the active claim product select
            const prodSelect = document.getElementById('claim-product');
            if (prodSelect) {
                prodSelect.innerHTML = state.products.map(p => `<option value="${p.code}">${p.name}</option>`).join('');
            }
        }

        function submitNewClaim() {
            const prodCode = document.getElementById('claim-product').value;
            const qty = parseInt(document.getElementById('claim-qty').value) || 1;
            const type = document.getElementById('claim-type').value;
            const desc = document.getElementById('claim-desc').value;

            if (!desc) {
                showToast('Lütfen hasar hakkında kısa bilgi ekleyin.', 'error');
                return;
            }

            const newClaim = {
                id: `Z-${Math.floor(2000 + Math.random() * 900)}`,
                date: new Date().toLocaleDateString('tr-TR'),
                product: prodCode,
                quantity: qty,
                status: 'İncelemede',
                reason: type === 'kırık' ? 'Sevkiyatta Kırılma' : type === 'catlak' ? 'Sır Çatlağı / Kusur' : 'Hatalı Ürün'
            };

            state.claims.unshift(newClaim);
            renderClaims();
            
            document.getElementById('claim-desc').value = '';
            showToast('Hasar bildirim talebiniz müşteri ilişkilerine iletilmiştir. Temsilciniz inceleyecektir.');
        }

        function submitSupportTicket() {
            const subject = document.getElementById('support-subject').value;
            const msg = document.getElementById('support-msg').value;

            if (!subject || !msg) {
                showToast('Lütfen konu başlığı ve mesaj alanlarını boş bırakmayın.', 'error');
                return;
            }

            showToast('Destek biletiniz başarıyla oluşturulmuştur. Bayi temsilciniz kısa süre içerisinde dönüş yapacaktır.');
            document.getElementById('support-subject').value = '';
            document.getElementById('support-msg').value = '';
        }

        function triggerLogout() {
            showToast('Sistemden çıkış yapılıyor... Lütfen bekleyin.', 'error');
            setTimeout(() => {
                location.reload();
            }, 1500);
        }

        function toggleMobileMenu() {
            const el = document.getElementById('mobile-nav');
            el.classList.toggle('hidden');
        }

        // RENDER ADMIN ROOT & ACTIVE SUBTAB
        function renderAdminView() {
            navigateAdmin(state.activeAdminTab);
        }

        // SUBTAB 1: ODOO CONFIGURATION & SIMULATION METRIC ENGINE
        function populateOdooSettingsForm() {
            document.getElementById('odoo-input-url').value = state.odoo.url;
            document.getElementById('odoo-input-db').value = state.odoo.db;
            document.getElementById('odoo-input-user').value = state.odoo.username;
            document.getElementById('odoo-input-key').value = state.odoo.apiKey;
            document.getElementById('odoo-input-interval').value = state.odoo.syncInterval;
            document.getElementById('odoo-last-sync-time').textContent = state.odoo.lastSyncTime;
        }

        function saveOdooSettings() {
            state.odoo.url = document.getElementById('odoo-input-url').value;
            state.odoo.db = document.getElementById('odoo-input-db').value;
            state.odoo.username = document.getElementById('odoo-input-user').value;
            state.odoo.apiKey = document.getElementById('odoo-input-key').value;
            state.odoo.syncInterval = document.getElementById('odoo-input-interval').value;

            showToast('Odoo API entegrasyon ayarları başarıyla kaydedildi.');
            
            const today = new Date().toLocaleDateString('tr-TR');
            const nowTime = new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' });
            state.odoo.logs.unshift({
                time: `${today} ${nowTime}`,
                type: 'INFO',
                message: `Sistem: Odoo bağlantı ayarları parametreleri yönetici tarafından güncellendi.`
            });
            renderOdooLogs();
        }

        function testOdooConnection() {
            showToast('Odoo ERP bağlantısı test ediliyor...', 'success');
            setTimeout(() => {
                const today = new Date().toLocaleDateString('tr-TR');
                const nowTime = new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' });
                
                if (state.odoo.url.includes('odoo')) {
                    state.odoo.status = 'Connected';
                    showToast('Odoo ERP Bağlantısı Başarılı! (HTTP 200 OK)');
                    state.odoo.logs.unshift({
                        time: `${today} ${nowTime}`,
                        type: 'SUCCESS',
                        message: `XML-RPC Sınaması: Odoo v16+ bağlantısı doğrulandı. API anahtarı aktif.`
                    });
                } else {
                    state.odoo.status = 'Disconnected';
                    showToast('Odoo Bağlantı Hatası: Geçersiz Sunucu Adresi!', 'error');
                    state.odoo.logs.unshift({
                        time: `${today} ${nowTime}`,
                        type: 'ERROR',
                        message: `Bağlantı Hatası: XML-RPC endpoint sunucuya erişemedi. (Host unreachable)`
                    });
                }
                updateHeaderUI();
                renderOdooLogs();
            }, 1000);
        }

        function renderOdooLogs() {
            const container = document.getElementById('odoo-logs-container');
            if (!container) return;

            container.innerHTML = state.odoo.logs.map(log => {
                let badgeColor = 'text-blue-400';
                if (log.type === 'SUCCESS') badgeColor = 'text-emerald-400';
                if (log.type === 'ERROR') badgeColor = 'text-red-400';

                return `
                    <div class="border-b border-idGold-500/5 pb-1.5 mb-1.5 last:border-b-0 last:pb-0 last:mb-0">
                        <span class="text-gray-600">[${log.time}]</span>
                        <span class="${badgeColor} font-bold">[${log.type}]</span>
                        <span class="text-gray-300">${log.message}</span>
                    </div>
                `;
            }).join('');
        }

        function clearOdooLogs() {
            state.odoo.logs = [];
            renderOdooLogs();
            showToast('Odoo API entegrasyon logları temizlendi.');
        }

        // SIMULATION TRIGGERS FOR ODOO ERP
        function triggerOdooProductSync() {
            showToast('Odoo ERP sisteminden güncel ürünler çekiliyor...', 'success');
            setTimeout(() => {
                const today = new Date().toLocaleDateString('tr-TR');
                const nowTime = new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' });
                state.odoo.lastSyncTime = `${today} ${nowTime}`;
                
                // Add sync simulation log
                state.odoo.logs.unshift({
                    time: `${today} ${nowTime}`,
                    type: 'SUCCESS',
                    message: `Odoo Entegrasyonu: (${state.products.length}) porselen ürününün fiyatı ve güncel stok bilgisi Odoo ERP ile senkronize edildi.`
                });
                
                populateOdooSettingsForm();
                renderOdooLogs();
                updateHeaderUI();
                showToast('Odoo Stok/Fiyat güncellemesi başarıyla tamamlandı!');
            }, 1200);
        }

        function triggerOdooOrderSync() {
            showToast('Bekleyen siparişler Odoo ERP\'ye aktarılıyor...', 'success');
            setTimeout(() => {
                const today = new Date().toLocaleDateString('tr-TR');
                const nowTime = new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' });
                state.odoo.lastSyncTime = `${today} ${nowTime}`;

                // Set all local orders to sync = true
                state.orders.forEach(o => o.odooSync = true);

                state.odoo.logs.unshift({
                    time: `${today} ${nowTime}`,
                    type: 'SUCCESS',
                    message: `Odoo Entegrasyonu: Toplam (${state.orders.length}) bayi siparişi Odoo 'sale.order' nesnesine başarıyla aktarıldı.`
                });

                populateOdooSettingsForm();
                renderOdooLogs();
                renderDashboard();
                updateHeaderUI();
                showToast('Tüm sipariş akışı Odoo ERP\'ye aktarıldı!');
            }, 1200);
        }

        function triggerOdooCariSync() {
            showToast('Cari mutabakat sorgusu Odoo\'dan çekiliyor...', 'success');
            setTimeout(() => {
                const today = new Date().toLocaleDateString('tr-TR');
                const nowTime = new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' });
                state.odoo.lastSyncTime = `${today} ${nowTime}`;

                state.odoo.logs.unshift({
                    time: `${today} ${nowTime}`,
                    type: 'SUCCESS',
                    message: `Odoo Entegrasyonu: ${state.dealerCompany} için cari hesap mutabakatı (account.move) tamamlandı.`
                });

                populateOdooSettingsForm();
                renderOdooLogs();
                updateHeaderUI();
                showToast('Cari hesap mutabakatı başarıyla sonuçlandı!');
            }, 1000);
        }

        // SUBTAB 2: PRODUCT MANAGEMENT & EDIT FORMS (CRUD)
        function renderAdminProductTable() {
            const tbody = document.getElementById('admin-product-table-body');
            tbody.innerHTML = state.products.map(p => `
                <tr class="border-b border-idGold-500/5 hover:bg-idDark-950/40 transition">
                    <td class="py-2.5 px-3">
                        <img src="${p.img}" class="w-8 h-6 object-cover rounded border border-idGold-500/20" onerror="this.onerror=null;this.src='https://placehold.co/100x60/1b1c1e/c5a059?text=ID';">
                    </td>
                    <td class="py-2.5 px-3 font-semibold text-white">${p.name}</td>
                    <td class="py-2.5 px-3 font-mono">${p.code}</td>
                    <td class="py-2.5 px-3">${p.series}</td>
                    <td class="py-2.5 px-3 text-right font-bold text-idGold-500">${formatCurrency(p.price)}</td>
                    <td class="py-2.5 px-3 text-right font-semibold ${p.stock > 100 ? 'text-emerald-400' : 'text-yellow-500'}">${p.stock}</td>
                    <td class="py-2.5 px-3 text-center">
                        <div class="flex items-center justify-center gap-2">
                            <button onclick="editProduct(${p.id})" class="text-idGold-500 hover:text-white transition" title="Düzenle"><i class="fa-solid fa-pen-to-square"></i></button>
                            <button onclick="deleteProduct(${p.id})" class="text-red-400 hover:text-red-500 transition" title="Sil"><i class="fa-solid fa-trash-can"></i></button>
                        </div>
                    </td>
                </tr>
            `).join('');
        }

        function prepAddProduct() {
            clearProductForm();
            document.getElementById('product-form-title').textContent = "Yeni Ürün Ekle";
            document.getElementById('prod-form-save-btn').textContent = "Ürünü Kataloğa Ekle";
        }

        function editProduct(productId) {
            const p = state.products.find(item => item.id === productId);
            if (!p) return;

            document.getElementById('product-form-title').textContent = "Ürünü Düzenle";
            document.getElementById('prod-form-id').value = p.id;
            document.getElementById('prod-form-name').value = p.name;
            document.getElementById('prod-form-code').value = p.code;
            document.getElementById('prod-form-series').value = p.series;
            document.getElementById('prod-form-category').value = p.category;
            document.getElementById('prod-form-price').value = p.price;
            document.getElementById('prod-form-stock').value = p.stock;
            document.getElementById('prod-form-img').value = p.img;
            
            document.getElementById('prod-form-save-btn').textContent = "Değişiklikleri Kaydet";
            showToast(`${p.name} bilgileri forma yüklendi.`);
        }

        function deleteProduct(productId) {
            const p = state.products.find(item => item.id === productId);
            if (!p) return;

            state.products = state.products.filter(item => item.id !== productId);
            renderAdminProductTable();
            updateHeaderUI();
            showToast(`${p.name} katalogdan silindi.`, 'error');
        }

        function clearProductForm() {
            document.getElementById('product-form-title').textContent = "Ürün Ekle / Düzenle";
            document.getElementById('prod-form-id').value = "";
            document.getElementById('prod-form-name').value = "";
            document.getElementById('prod-form-code').value = "";
            document.getElementById('prod-form-series').value = "";
            document.getElementById('prod-form-price').value = "";
            document.getElementById('prod-form-stock').value = "";
            document.getElementById('prod-form-img').value = "";
            document.getElementById('prod-form-save-btn').textContent = "Ürünü Kaydet";
        }

        function saveProductForm() {
            const idVal = document.getElementById('prod-form-id').value;
            const name = document.getElementById('prod-form-name').value;
            const code = document.getElementById('prod-form-code').value;
            const series = document.getElementById('prod-form-series').value;
            const category = document.getElementById('prod-form-category').value;
            const price = parseFloat(document.getElementById('prod-form-price').value) || 0;
            const stock = parseInt(document.getElementById('prod-form-stock').value) || 0;
            let img = document.getElementById('prod-form-img').value;

            if (!name || !code || !series || price <= 0) {
                showToast('Lütfen isim, kod, seri ve fiyat bilgilerini eksiksiz girin.', 'error');
                return;
            }

            if (!img) {
                img = 'https://images.unsplash.com/photo-1577140917170-285929fb55b7?auto=format&fit=crop&w=500&q=80';
            }

            if (idVal) {
                // Update existing
                const p = state.products.find(item => item.id === parseInt(idVal));
                if (p) {
                    p.name = name;
                    p.code = code;
                    p.series = series;
                    p.category = category;
                    p.price = price;
                    p.stock = stock;
                    p.img = img;
                    showToast('Ürün bilgileri başarıyla güncellendi.');
                }
            } else {
                // Add new
                const newId = state.products.length > 0 ? Math.max(...state.products.map(p => p.id)) + 1 : 1;
                state.products.push({ id: newId, name, code, series, category, price, stock, img });
                showToast('Yeni ürün kataloğa eklendi.');
            }

            clearProductForm();
            renderAdminProductTable();
            updateHeaderUI();
        }

        // SUBTAB 3: PORTAL SETTINGS & DEALER CUSTOMIZER FORM
        function populatePortalSettingsForm() {
            document.getElementById('setting-dealer-company').value = state.dealerCompany;
            document.getElementById('setting-dealer-code').value = state.dealerCode;
            document.getElementById('setting-dealer-tier').value = state.dealerTier;
            document.getElementById('setting-dealer-discount').value = state.dealerDiscount;
            document.getElementById('setting-dealer-credit').value = state.creditLimit;
            document.getElementById('setting-dealer-balance').value = state.balance;
        }

        function savePortalCustomizer() {
            state.dealerCompany = document.getElementById('setting-dealer-company').value;
            state.dealerCode = document.getElementById('setting-dealer-code').value;
            state.dealerTier = document.getElementById('setting-dealer-tier').value;
            state.dealerDiscount = parseFloat(document.getElementById('setting-dealer-discount').value) || 0;
            state.creditLimit = parseFloat(document.getElementById('setting-dealer-credit').value) || 0;
            state.balance = parseFloat(document.getElementById('setting-dealer-balance').value) || 0;

            // Dynamically change visual avatar initials based on first words
            const split = state.dealerCompany.split(' ');
            if (split.length > 1) {
                document.getElementById('user-avatar-initials').textContent = (split[0][0] + split[1][0]).toUpperCase();
            } else {
                document.getElementById('user-avatar-initials').textContent = state.dealerCompany.slice(0, 2).toUpperCase();
            }

            showToast('Bayi bilgileri ve limit ayarları anlık güncellendi.');
            updateHeaderUI();
        }

        // SUBTAB 4: ANNOUNCEMENTS MANAGEMENT
        function renderAdminAnnouncements() {
            const container = document.getElementById('admin-announcements-list-container');
            container.innerHTML = state.announcements.map(ann => `
                <div class="p-3 bg-idDark-950 rounded border border-idGold-500/10 flex items-center justify-between gap-4">
                    <div class="flex-1">
                        <div class="flex items-center gap-2">
                            <h4 class="text-xs font-bold text-white">${ann.title}</h4>
                            <span class="text-[9px] text-gray-500">${ann.date}</span>
                        </div>
                        <p class="text-[10px] text-gray-400 mt-1">${ann.content}</p>
                    </div>
                    <button onclick="deleteAnnouncement(${ann.id})" class="text-red-400 hover:text-red-500 transition px-2 py-1 text-xs" title="Sil"><i class="fa-solid fa-trash-can"></i></button>
                </div>
            `).join('');
        }

        function submitAnnouncementForm() {
            const title = document.getElementById('ann-form-title').value;
            const content = document.getElementById('ann-form-content').value;
            const date = document.getElementById('ann-form-date').value || 'Az önce';

            if (!title || !content) {
                showToast('Başlık ve açıklama alanlarını doldurun.', 'error');
                return;
            }

            const newId = state.announcements.length > 0 ? Math.max(...state.announcements.map(a => a.id)) + 1 : 1;
            state.announcements.unshift({ id: newId, title, content, date });

            document.getElementById('ann-form-title').value = '';
            document.getElementById('ann-form-content').value = '';
            document.getElementById('ann-form-date').value = '';

            renderAdminAnnouncements();
            showToast('Kampanya duyurusu başarıyla yayınlandı!');
        }

        function deleteAnnouncement(annId) {
            state.announcements = state.announcements.filter(ann => ann.id !== annId);
            renderAdminAnnouncements();
            showToast('Duyuru yayından kaldırıldı.', 'error');
        }

        // SUBTAB 5: CLAIMS INSPECTOR ACTIONS
        function renderAdminClaims() {
            const tbody = document.getElementById('admin-claims-tbody');
            tbody.innerHTML = state.claims.map(claim => `
                <tr class="border-b border-idGold-500/5 hover:bg-idDark-950/40 transition">
                    <td class="py-2.5 px-3 font-bold text-idGold-500">${claim.id}</td>
                    <td class="py-2.5 px-3">${claim.date}</td>
                    <td class="py-2.5 px-3 font-mono">${claim.product}</td>
                    <td class="py-2.5 px-3 font-bold text-white">${claim.quantity} Adet</td>
                    <td class="py-2.5 px-3">${claim.reason}</td>
                    <td class="py-2.5 px-3">
                        <span class="px-2 py-0.5 rounded text-[10px] font-bold ${getStatusStyle(claim.status)}">${claim.status}</span>
                    </td>
                    <td class="py-2.5 px-3 text-right">
                        <div class="flex items-center justify-end gap-1.5">
                            <button onclick="approveClaim('${claim.id}')" class="px-2 py-1 bg-emerald-950 text-emerald-400 hover:bg-emerald-900 border border-emerald-500/20 rounded text-[10px] font-bold transition">Onayla</button>
                            <button onclick="rejectClaim('${claim.id}')" class="px-2 py-1 bg-red-950 text-red-400 hover:bg-red-900 border border-red-500/20 rounded text-[10px] font-bold transition">Reddet</button>
                        </div>
                    </td>
                </tr>
            `).join('');
        }

        function approveClaim(claimId) {
            const claim = state.claims.find(c => c.id === claimId);
            if (claim) {
                claim.status = 'Onaylandı (Yenisi Gönderilecek)';
                renderAdminClaims();
                showToast(`${claimId} nolu hasarlı yedek parça talebi onaylandı!`);
            }
        }

        function rejectClaim(claimId) {
            const claim = state.claims.find(c => c.id === claimId);
            if (claim) {
                claim.status = 'Reddedildi';
                renderAdminClaims();
                showToast(`${claimId} nolu zayiat bildirimi reddedildi.`, 'error');
            }
        }

        // Initialize App on Window Load
        window.onload = function() {
            navigateTo('dashboard');
            updateHeaderUI();
        };
    </script>
</body>
</html>
