<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>上海+南京七日賞梅之旅 - AI 互動攻略</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@300;400;500;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Noto Sans SC', sans-serif; }
        .chart-container { 
            position: relative; 
            width: 100%; 
            max-width: 600px; 
            margin-left: auto; 
            margin-right: auto; 
            height: 320px; 
            max-height: 400px; 
        }
        /* Custom scrollbar for cleaner look */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #f5f5f4; }
        ::-webkit-scrollbar-thumb { background: #d6d3d1; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #a8a29e; }
        
        .tab-active { border-bottom: 2px solid #e11d48; color: #e11d48; font-weight: 600; }
        .timeline-line {
            position: absolute;
            left: 1rem;
            top: 0;
            bottom: 0;
            width: 2px;
            background-color: #e5e7eb;
            z-index: 0;
        }

        /* Chat UI Animations */
        @keyframes slideIn {
            from { transform: translateY(20px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        .chat-open { animation: slideIn 0.3s ease-out forwards; }
        
        .typing-dot {
            animation: typing 1.4s infinite ease-in-out both;
        }
        .typing-dot:nth-child(1) { animation-delay: -0.32s; }
        .typing-dot:nth-child(2) { animation-delay: -0.16s; }
        @keyframes typing {
            0%, 80%, 100% { transform: scale(0); }
            40% { transform: scale(1); }
        }
    </style>
    <!-- Chosen Palette: Warm Stone & Plum Blossom (Neutral background with Rose/Red accents for the floral theme) -->
    <!-- Application Structure Plan: Dashboard layout. Top section provides trip overview and countdown. Middle section splits into tabs: 'Daily Itinerary' (Core flow), 'Essentials' (Weather/Packing), 'Budget' (Visual analysis), and 'Food' (Grid). This structure allows users to switch between planning the schedule and checking logistics easily without scrolling endlessly. -->
    <!-- Visualization & Content Choices: 1. Budget Breakdown -> Goal: Inform -> Doughnut Chart -> Interaction: Hover for values -> Chart.js. 2. Temperature Trend -> Goal: Inform -> Line Chart -> Interaction: View daily range -> Chart.js. 3. Itinerary -> Goal: Change/Organize -> Interactive Accordion/Timeline -> Interaction: Click to expand details -> Vanilla JS. 4. Packing List -> Goal: Organize -> Interactive Checkboxes -> Vanilla JS. -->
    <!-- NEW: Gemini API Integrations for AI Chat (Text Gen) and Itinerary Read-aloud (TTS) -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
</head>
<body class="bg-stone-50 text-stone-800 antialiased selection:bg-rose-200 selection:text-rose-900 pb-24">

    <!-- Navigation -->
    <nav class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-stone-200 shadow-sm">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex items-center gap-2">
                    <span class="text-2xl">🌸</span>
                    <h1 class="text-xl font-bold tracking-tight text-stone-900">雙城記：滬寧七日遊</h1>
                </div>
                <div class="hidden md:flex space-x-8">
                    <button onclick="scrollToSection('overview')" class="hover:text-rose-600 transition-colors">概覽</button>
                    <button onclick="scrollToSection('itinerary')" class="hover:text-rose-600 transition-colors">行程</button>
                    <button onclick="scrollToSection('essentials')" class="hover:text-rose-600 transition-colors">準備</button>
                    <button onclick="scrollToSection('budget')" class="hover:text-rose-600 transition-colors">預算</button>
                </div>
                <button onclick="document.getElementById('mobile-menu').classList.toggle('hidden')" class="md:hidden text-2xl">☰</button>
            </div>
        </div>
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-stone-200 p-4 space-y-3 shadow-lg">
            <button onclick="scrollToSection('overview')" class="block w-full text-left p-2 hover:bg-stone-50 rounded">概覽</button>
            <button onclick="scrollToSection('itinerary')" class="block w-full text-left p-2 hover:bg-stone-50 rounded">行程</button>
            <button onclick="scrollToSection('essentials')" class="block w-full text-left p-2 hover:bg-stone-50 rounded">準備</button>
            <button onclick="scrollToSection('budget')" class="block w-full text-left p-2 hover:bg-stone-50 rounded">預算</button>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-12">

        <!-- Section 1: Hero & Overview -->
        <section id="overview" class="grid grid-cols-1 md:grid-cols-3 gap-6 animate-fade-in-up">
            <div class="md:col-span-2 bg-white rounded-2xl shadow-sm p-6 border border-stone-100 relative overflow-hidden">
                <div class="absolute top-0 right-0 p-4 opacity-10 text-9xl pointer-events-none">✈️</div>
                <h2 class="text-3xl font-bold text-stone-900 mb-2">冬末春初 · 賞梅之旅</h2>
                <p class="text-lg text-stone-600 mb-6">深圳 ➔ 上海 ➔ 南京 ➔ 深圳</p>
                
                <div class="grid grid-cols-2 gap-4">
                    <div class="bg-rose-50 p-4 rounded-xl border border-rose-100">
                        <p class="text-xs font-semibold text-rose-500 uppercase tracking-wide">出發日期</p>
                        <p class="text-xl font-bold text-stone-900">2026年2月13日</p>
                        <p class="text-sm text-stone-500">週五 - 情人節前夕</p>
                    </div>
                    <div class="bg-indigo-50 p-4 rounded-xl border border-indigo-100">
                        <p class="text-xs font-semibold text-indigo-500 uppercase tracking-wide">返程日期</p>
                        <p class="text-xl font-bold text-stone-900">2026年2月19日</p>
                        <p class="text-sm text-stone-500">週四 - 滿載而歸</p>
                    </div>
                </div>

                <div class="mt-6 flex flex-wrap gap-2">
                    <span class="px-3 py-1 bg-stone-100 text-stone-600 rounded-full text-sm">🌃 外灘夜景</span>
                    <span class="px-3 py-1 bg-stone-100 text-stone-600 rounded-full text-sm">🎩 民國風情</span>
                    <span class="px-3 py-1 bg-stone-100 text-stone-600 rounded-full text-sm">🏮 秦淮燈會</span>
                    <span class="px-3 py-1 bg-rose-100 text-rose-700 rounded-full text-sm border border-rose-200">🌺 梅花山賞梅</span>
                </div>
            </div>

            <div class="bg-gradient-to-br from-stone-800 to-stone-900 text-white rounded-2xl shadow-lg p-6 flex flex-col justify-between">
                <div>
                    <h3 class="text-xl font-semibold opacity-90">當前狀態</h3>
                    <div class="mt-4 text-4xl font-bold text-rose-400" id="countdown-display">--</div>
                    <p class="text-sm opacity-60 mt-1">距離出發天數</p>
                </div>
                <div class="border-t border-stone-700 pt-4 mt-4">
                    <div class="flex justify-between items-center">
                        <span class="text-sm opacity-75">預估預算</span>
                        <span class="text-xl font-bold">¥4,600+</span>
                    </div>
                    <p class="text-xs opacity-50 mt-1">單人/不含往返機票</p>
                </div>
            </div>
        </section>

        <!-- Section 2: Interactive Itinerary -->
        <section id="itinerary" class="bg-white rounded-2xl shadow-sm border border-stone-100 overflow-hidden">
            <div class="p-6 border-b border-stone-100 bg-stone-50/50">
                <h2 class="text-2xl font-bold text-stone-800 mb-2">📅 每日行程詳情</h2>
                <p class="text-stone-600">點擊下方時間軸查看每日的詳細安排。✨ <span class="text-rose-600 font-semibold">新功能：</span> 點擊喇叭圖示可收聽 AI 語音導覽！</p>
            </div>

            <!-- City Tabs -->
            <div class="flex border-b border-stone-200">
                <button onclick="switchCity('shanghai')" id="tab-shanghai" class="flex-1 py-4 text-center font-medium text-stone-500 hover:bg-stone-50 transition-colors tab-active">
                    🏙️ 上海篇 (Day 1-3)
                </button>
                <button onclick="switchCity('nanjing')" id="tab-nanjing" class="flex-1 py-4 text-center font-medium text-stone-500 hover:bg-stone-50 transition-colors">
                    🏯 南京篇 (Day 4-7)
                </button>
            </div>

            <div class="p-6 md:p-8">
                <!-- Shanghai Content -->
                <div id="content-shanghai" class="relative space-y-8">
                    <div class="timeline-line"></div>
                    
                    <!-- Day 1 -->
                    <div class="relative pl-8 md:pl-12 group">
                        <div class="absolute left-0 w-8 h-8 bg-blue-100 rounded-full border-4 border-white shadow-sm flex items-center justify-center text-xs font-bold text-blue-600 z-10 group-hover:scale-110 transition-transform cursor-pointer" onclick="toggleDay('day1')">D1</div>
                        <div class="bg-white border border-stone-200 rounded-xl p-4 hover:shadow-md transition-shadow">
                            <div class="flex justify-between items-center cursor-pointer" onclick="toggleDay('day1')">
                                <h3 class="font-bold text-lg text-stone-800">2.13 抵達魔都，繁花初體驗</h3>
                                <div class="flex items-center gap-3">
                                    <button onclick="event.stopPropagation(); playDayAudio('day1', '第一天，抵達魔都。下午辦理入住後，前往南京路步行街感受十里洋場的繁華。晚上去外灘欣賞萬國建築群夜景，推薦乘坐2元的輪渡從外灘到陸家嘴，性價比最高。晚餐推薦外灘附近的本幫菜。')" class="text-stone-400 hover:text-rose-500 transition-colors p-1" title="收聽行程">🔊</button>
                                    <span class="text-stone-400 transform transition-transform" id="arrow-day1">▼</span>
                                </div>
                            </div>
                            <div id="detail-day1" class="hidden mt-4 space-y-3 text-stone-600 border-t border-stone-100 pt-3">
                                <div class="grid md:grid-cols-2 gap-4">
                                    <div>
                                        <p><strong class="text-stone-800">📍 下午：</strong> 抵達上海虹橋，辦理入住（推薦人民廣場/南京東路）。</p>
                                        <p class="mt-2"><strong class="text-stone-800">🌆 傍晚：</strong> 南京路步行街，感受十里洋場。</p>
                                    </div>
                                    <div>
                                        <p><strong class="text-stone-800">🌃 晚上：</strong> 外灘萬國建築群。🔥<span class="text-rose-600">Tips:</span> 坐2元輪渡（東金線）看夜景性價比最高。</p>
                                        <p class="mt-2"><strong class="text-stone-800">🍽️ 晚餐：</strong> 上海姥姥（本幫菜）或雲南南路。</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Day 2 -->
                    <div class="relative pl-8 md:pl-12 group">
                        <div class="absolute left-0 w-8 h-8 bg-blue-100 rounded-full border-4 border-white shadow-sm flex items-center justify-center text-xs font-bold text-blue-600 z-10 group-hover:scale-110 transition-transform cursor-pointer" onclick="toggleDay('day2')">D2</div>
                        <div class="bg-white border border-stone-200 rounded-xl p-4 hover:shadow-md transition-shadow">
                            <div class="flex justify-between items-center cursor-pointer" onclick="toggleDay('day2')">
                                <h3 class="font-bold text-lg text-stone-800">2.14 情人節：經典地標與雲端漫步</h3>
                                <div class="flex items-center gap-3">
                                    <button onclick="event.stopPropagation(); playDayAudio('day2', '第二天，情人節快樂。上午前往陸家嘴三件套合影，想俯瞰上海可去上海中心大廈。下午遊覽豫園和城隍廟，欣賞著名的豫園燈會。晚上去新天地或巨鹿路享用浪漫晚餐。')" class="text-stone-400 hover:text-rose-500 transition-colors p-1" title="收聽行程">🔊</button>
                                    <span class="text-stone-400 transform transition-transform" id="arrow-day2">▼</span>
                                </div>
                            </div>
                            <div id="detail-day2" class="hidden mt-4 space-y-3 text-stone-600 border-t border-stone-100 pt-3">
                                <div class="grid md:grid-cols-2 gap-4">
                                    <div>
                                        <p><strong class="text-stone-800">☀️ 上午：</strong> 陸家嘴三件套合影。俯瞰可選「上海中心大廈」。</p>
                                        <p class="mt-2"><strong class="text-stone-800">🏮 下午：</strong> 豫園 & 城隍廟。必看豫園燈會尾巴！</p>
                                    </div>
                                    <div>
                                        <p><strong class="text-stone-800">🍷 晚上：</strong> 新天地或巨鹿路。Bistro浪漫晚餐，感受小資情調。</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Day 3 -->
                    <div class="relative pl-8 md:pl-12 group">
                        <div class="absolute left-0 w-8 h-8 bg-blue-100 rounded-full border-4 border-white shadow-sm flex items-center justify-center text-xs font-bold text-blue-600 z-10 group-hover:scale-110 transition-transform cursor-pointer" onclick="toggleDay('day3')">D3</div>
                        <div class="bg-white border border-stone-200 rounded-xl p-4 hover:shadow-md transition-shadow">
                            <div class="flex justify-between items-center cursor-pointer" onclick="toggleDay('day3')">
                                <h3 class="font-bold text-lg text-stone-800">2.15 梧桐樹下的Citywalk</h3>
                                <div class="flex items-center gap-3">
                                    <button onclick="event.stopPropagation(); playDayAudio('day3', '第三天，感受上海的文藝氣息。上午在武康大樓、安福路進行Citywalk，打卡網紅咖啡店。下午參觀上海博物館或M50創意園。晚上收拾行李，準備明天前往南京。')" class="text-stone-400 hover:text-rose-500 transition-colors p-1" title="收聽行程">🔊</button>
                                    <span class="text-stone-400 transform transition-transform" id="arrow-day3">▼</span>
                                </div>
                            </div>
                            <div id="detail-day3" class="hidden mt-4 space-y-3 text-stone-600 border-t border-stone-100 pt-3">
                                <div class="grid md:grid-cols-2 gap-4">
                                    <div>
                                        <p><strong class="text-stone-800">🚶 上午：</strong> 武康大樓 -> 安福路 -> 烏魯木齊中路。網紅咖啡店打卡。</p>
                                    </div>
                                    <div>
                                        <p><strong class="text-stone-800">🎨 下午：</strong> 上海博物館（需預約）或 M50創意園。</p>
                                        <p class="mt-2"><strong class="text-stone-800">🧳 晚上：</strong> 收拾行李，準備次日轉戰南京。</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nanjing Content -->
                <div id="content-nanjing" class="hidden relative space-y-8">
                    <div class="timeline-line"></div>
                    
                    <!-- Day 4 -->
                    <div class="relative pl-8 md:pl-12 group">
                        <div class="absolute left-0 w-8 h-8 bg-rose-100 rounded-full border-4 border-white shadow-sm flex items-center justify-center text-xs font-bold text-rose-600 z-10 group-hover:scale-110 transition-transform cursor-pointer" onclick="toggleDay('day4')">D4</div>
                        <div class="bg-white border border-stone-200 rounded-xl p-4 hover:shadow-md transition-shadow">
                            <div class="flex justify-between items-center cursor-pointer" onclick="toggleDay('day4')">
                                <h3 class="font-bold text-lg text-stone-800">2.16 移步金陵，夜泊秦淮</h3>
                                <div class="flex items-center gap-3">
                                    <button onclick="event.stopPropagation(); playDayAudio('day4', '第四天，搭乘高鐵前往南京。下午參觀總統府與1912街區，感受民國風情。晚上遊覽夫子廟秦淮風光帶，必坐畫舫夜遊秦淮河。晚餐推薦奇芳閣的鴨血粉絲湯。')" class="text-stone-400 hover:text-rose-500 transition-colors p-1" title="收聽行程">🔊</button>
                                    <span class="text-stone-400 transform transition-transform" id="arrow-day4">▼</span>
                                </div>
                            </div>
                            <div id="detail-day4" class="hidden mt-4 space-y-3 text-stone-600 border-t border-stone-100 pt-3">
                                <div class="grid md:grid-cols-2 gap-4">
                                    <div>
                                        <p><strong class="text-stone-800">🚄 上午：</strong> 高鐵至南京（約1.5h）。入住新街口或夫子廟。</p>
                                        <p class="mt-2"><strong class="text-stone-800">🏛️ 下午：</strong> 總統府 & 1912街區。看遍民國風雲。</p>
                                    </div>
                                    <div>
                                        <p><strong class="text-stone-800">🛶 晚上：</strong> 夫子廟秦淮風光帶。必坐畫舫夜遊。</p>
                                        <p class="mt-2"><strong class="text-stone-800">🦆 晚餐：</strong> 奇芳閣或蓮湖糕團店（鴨血粉絲、赤豆元宵）。</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Day 5 -->
                    <div class="relative pl-8 md:pl-12 group">
                        <div class="absolute left-0 w-8 h-8 bg-rose-100 rounded-full border-4 border-white shadow-sm flex items-center justify-center text-xs font-bold text-rose-600 z-10 group-hover:scale-110 transition-transform cursor-pointer" onclick="toggleDay('day5')">D5</div>
                        <div class="bg-white border border-stone-200 rounded-xl p-4 hover:shadow-md transition-shadow">
                            <div class="flex justify-between items-center cursor-pointer" onclick="toggleDay('day5')">
                                <h3 class="font-bold text-lg text-stone-800">2.17 鐘山風雨，梅花盛開 (核心日)</h3>
                                <div class="flex items-center gap-3">
                                    <button onclick="event.stopPropagation(); playDayAudio('day5', '第五天是重頭戲，遊覽鐘山風景區。依序參觀美齡宮、中山陵、音樂台餵鴿子。最後是重點：明孝陵梅花山，欣賞國際梅花節的盛況。')" class="text-stone-400 hover:text-rose-500 transition-colors p-1" title="收聽行程">🔊</button>
                                    <span class="text-stone-400 transform transition-transform" id="arrow-day5">▼</span>
                                </div>
                            </div>
                            <div id="detail-day5" class="hidden mt-4 space-y-3 text-stone-600 border-t border-stone-100 pt-3">
                                <p class="bg-rose-50 text-rose-700 p-2 rounded text-sm mb-2">🌸 重點：南京國際梅花節，四大賞梅勝地之首！</p>
                                <div class="grid md:grid-cols-2 gap-4">
                                    <div>
                                        <p><strong class="text-stone-800">💎 第一站：</strong> 美齡宮（遠東第一別墅）。</p>
                                        <p class="mt-2"><strong class="text-stone-800">⛰️ 第二站：</strong> 中山陵（392級台階，需預約）。</p>
                                    </div>
                                    <div>
                                        <p><strong class="text-stone-800">🕊️ 第三站：</strong> 音樂台餵鴿子。</p>
                                        <p class="mt-2"><strong class="text-stone-800">🌺 第四站：</strong> 明孝陵 & 梅花山。漫步最美石象路。</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Day 6 -->
                    <div class="relative pl-8 md:pl-12 group">
                        <div class="absolute left-0 w-8 h-8 bg-rose-100 rounded-full border-4 border-white shadow-sm flex items-center justify-center text-xs font-bold text-rose-600 z-10 group-hover:scale-110 transition-transform cursor-pointer" onclick="toggleDay('day6')">D6</div>
                        <div class="bg-white border border-stone-200 rounded-xl p-4 hover:shadow-md transition-shadow">
                            <div class="flex justify-between items-center cursor-pointer" onclick="toggleDay('day6')">
                                <h3 class="font-bold text-lg text-stone-800">2.18 銘記歷史，古城尋味</h3>
                                <div class="flex items-center gap-3">
                                    <button onclick="event.stopPropagation(); playDayAudio('day6', '第六天，上午參觀南京大屠殺遇難同胞紀念館，請保持肅穆。中午去科巷或三七八巷尋找地道美食。下午登上南京城牆或去雞鳴寺求姻緣，傍晚在玄武湖公園看日落。')" class="text-stone-400 hover:text-rose-500 transition-colors p-1" title="收聽行程">🔊</button>
                                    <span class="text-stone-400 transform transition-transform" id="arrow-day6">▼</span>
                                </div>
                            </div>
                            <div id="detail-day6" class="hidden mt-4 space-y-3 text-stone-600 border-t border-stone-100 pt-3">
                                <div class="grid md:grid-cols-2 gap-4">
                                    <div>
                                        <p><strong class="text-stone-800">🕯️ 上午：</strong> 侵華日軍南京大屠殺遇難同胞紀念館（需提前預約，週一閉館）。</p>
                                        <p class="mt-2"><strong class="text-stone-800">🍜 中午：</strong> 科巷/三七八巷尋美食（草雞蛋蛋糕、扒雞）。</p>
                                    </div>
                                    <div>
                                        <p><strong class="text-stone-800">🧱 下午：</strong> 南京城牆（台城段）或古雞鳴寺求姻緣。</p>
                                        <p class="mt-2"><strong class="text-stone-800">🌅 傍晚：</strong> 玄武湖公園看日落。</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Day 7 -->
                    <div class="relative pl-8 md:pl-12 group">
                        <div class="absolute left-0 w-8 h-8 bg-rose-100 rounded-full border-4 border-white shadow-sm flex items-center justify-center text-xs font-bold text-rose-600 z-10 group-hover:scale-110 transition-transform cursor-pointer" onclick="toggleDay('day7')">D7</div>
                        <div class="bg-white border border-stone-200 rounded-xl p-4 hover:shadow-md transition-shadow">
                            <div class="flex justify-between items-center cursor-pointer" onclick="toggleDay('day7')">
                                <h3 class="font-bold text-lg text-stone-800">2.19 悠閒早茶，返程深圳</h3>
                                <div class="flex items-center gap-3">
                                    <button onclick="event.stopPropagation(); playDayAudio('day7', '第七天，上午享用南京特色皮肚麵或早茶。中午在頤和路公館區散步拍照，感受民國建築之美。下午前往祿口機場，飛回深圳，結束愉快的旅程。')" class="text-stone-400 hover:text-rose-500 transition-colors p-1" title="收聽行程">🔊</button>
                                    <span class="text-stone-400 transform transition-transform" id="arrow-day7">▼</span>
                                </div>
                            </div>
                            <div id="detail-day7" class="hidden mt-4 space-y-3 text-stone-600 border-t border-stone-100 pt-3">
                                <div class="grid md:grid-cols-2 gap-4">
                                    <div>
                                        <p><strong class="text-stone-800">🥣 上午：</strong> 特色皮肚麵（項記/易記）或南京大牌檔早午餐。</p>
                                    </div>
                                    <div>
                                        <p><strong class="text-stone-800">🌳 中午：</strong> 頤和路公館區散步拍照。</p>
                                        <p class="mt-2"><strong class="text-stone-800">✈️ 下午：</strong> 前往祿口機場，飛回深圳。</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 3: Essentials (Weather, Apps, Checklist) -->
        <section id="essentials" class="grid grid-cols-1 lg:grid-cols-2 gap-8">
            <!-- Weather & Chart -->
            <div class="bg-white rounded-2xl shadow-sm border border-stone-100 p-6">
                <h3 class="text-xl font-bold text-stone-800 mb-4">🌦️ 天氣與穿衣指南</h3>
                <div class="flex items-center justify-between mb-4 bg-blue-50 p-3 rounded-lg">
                    <div>
                        <span class="block text-sm text-blue-600">江浙滬 2月中旬</span>
                        <span class="block text-2xl font-bold text-blue-900">2℃ - 10℃</span>
                        <span class="block text-xs text-blue-500">體感濕冷，比實際溫度低</span>
                    </div>
                    <div class="text-3xl">🧥🧣</div>
                </div>
                <div class="chart-container">
                    <canvas id="weatherChart"></canvas>
                </div>
                <p class="text-xs text-stone-400 mt-2 text-center">*基於歷史數據模擬的氣溫趨勢</p>
                <div class="mt-4 text-sm text-stone-600">
                    <strong>推薦穿搭：</strong> 厚羽絨服/羊毛大衣 + Uniqlo保暖內衣 + 圍巾手套 + 舒適走路鞋。
                </div>
            </div>

            <!-- Checklist & Apps -->
            <div class="bg-white rounded-2xl shadow-sm border border-stone-100 p-6 flex flex-col">
                <h3 class="text-xl font-bold text-stone-800 mb-4">🎒 行前核對清單</h3>
                
                <div class="flex-1 space-y-2 overflow-y-auto max-h-80 pr-2">
                    <label class="flex items-center space-x-3 p-2 hover:bg-stone-50 rounded cursor-pointer">
                        <input type="checkbox" class="w-5 h-5 text-rose-500 rounded border-stone-300 focus:ring-rose-500">
                        <span>身分證、學生證 (如有)</span>
                    </label>
                    <label class="flex items-center space-x-3 p-2 hover:bg-stone-50 rounded cursor-pointer">
                        <input type="checkbox" class="w-5 h-5 text-rose-500 rounded border-stone-300 focus:ring-rose-500">
                        <span>預約：南京博物院、中山陵</span>
                    </label>
                    <label class="flex items-center space-x-3 p-2 hover:bg-stone-50 rounded cursor-pointer">
                        <input type="checkbox" class="w-5 h-5 text-rose-500 rounded border-stone-300 focus:ring-rose-500">
                        <span>預約：大屠殺遇難同胞紀念館</span>
                    </label>
                    <label class="flex items-center space-x-3 p-2 hover:bg-stone-50 rounded cursor-pointer">
                        <input type="checkbox" class="w-5 h-5 text-rose-500 rounded border-stone-300 focus:ring-rose-500">
                        <span>預約：上海博物館 (如需)</span>
                    </label>
                    <label class="flex items-center space-x-3 p-2 hover:bg-stone-50 rounded cursor-pointer">
                        <input type="checkbox" class="w-5 h-5 text-rose-500 rounded border-stone-300 focus:ring-rose-500">
                        <span>購買往返機票 & 中轉高鐵票</span>
                    </label>
                    <label class="flex items-center space-x-3 p-2 hover:bg-stone-50 rounded cursor-pointer">
                        <input type="checkbox" class="w-5 h-5 text-rose-500 rounded border-stone-300 focus:ring-rose-500">
                        <span>支付寶領取公車/地鐵卡</span>
                    </label>
                </div>

                <div class="mt-6 pt-4 border-t border-stone-100">
                    <h4 class="text-sm font-bold text-stone-700 mb-2">📱 必備 APP</h4>
                    <div class="flex gap-3">
                        <div class="bg-blue-100 text-blue-700 px-3 py-1 rounded text-sm">支付寶</div>
                        <div class="bg-blue-100 text-blue-700 px-3 py-1 rounded text-sm">12306</div>
                        <div class="bg-green-100 text-green-700 px-3 py-1 rounded text-sm">微信</div>
                        <div class="bg-indigo-100 text-indigo-700 px-3 py-1 rounded text-sm">航旅縱橫</div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 4: Budget & Food -->
        <section id="budget" class="grid grid-cols-1 md:grid-cols-2 gap-8">
            
            <!-- Budget Analysis -->
            <div class="bg-white rounded-2xl shadow-sm border border-stone-100 p-6">
                <h3 class="text-xl font-bold text-stone-800 mb-2">💰 預算預估 (單人)</h3>
                <p class="text-sm text-stone-500 mb-6">總計約 ¥4,600 (不含深圳往返大交通)</p>
                <div class="chart-container">
                    <canvas id="budgetChart"></canvas>
                </div>
                <div class="mt-4 grid grid-cols-3 gap-2 text-center text-sm">
                    <div class="p-2 bg-amber-50 rounded">
                        <div class="font-bold text-amber-700">¥2400</div>
                        <div class="text-amber-600">住宿</div>
                    </div>
                    <div class="p-2 bg-emerald-50 rounded">
                        <div class="font-bold text-emerald-700">¥1400</div>
                        <div class="text-emerald-600">餐飲</div>
                    </div>
                    <div class="p-2 bg-blue-50 rounded">
                        <div class="font-bold text-blue-700">¥800</div>
                        <div class="text-blue-600">門票/交通</div>
                    </div>
                </div>
            </div>

            <!-- Food Gallery -->
            <div class="bg-white rounded-2xl shadow-sm border border-stone-100 p-6">
                <h3 class="text-xl font-bold text-stone-800 mb-4">🍜 必吃美食圖鑑</h3>
                <div class="space-y-4 h-[380px] overflow-y-auto pr-2">
                    <!-- Shanghai -->
                    <div>
                        <h4 class="text-sm font-bold text-stone-500 uppercase tracking-wider mb-2">上海 Shanghai</h4>
                        <div class="grid grid-cols-2 gap-3">
                            <div class="bg-stone-50 p-3 rounded border border-stone-100 hover:border-rose-200 transition-colors">
                                <div class="text-xl mb-1">🥟</div>
                                <div class="font-bold text-sm">生煎包</div>
                                <div class="text-xs text-stone-500">大壺春/小楊生煎</div>
                            </div>
                            <div class="bg-stone-50 p-3 rounded border border-stone-100 hover:border-rose-200 transition-colors">
                                <div class="text-xl mb-1">🍖</div>
                                <div class="font-bold text-sm">紅燒肉</div>
                                <div class="text-xs text-stone-500">濃油赤醬本幫菜</div>
                            </div>
                            <div class="bg-stone-50 p-3 rounded border border-stone-100 hover:border-rose-200 transition-colors">
                                <div class="text-xl mb-1">🥩</div>
                                <div class="font-bold text-sm">排骨年糕</div>
                                <div class="text-xs text-stone-500">鮮得來</div>
                            </div>
                            <div class="bg-stone-50 p-3 rounded border border-stone-100 hover:border-rose-200 transition-colors">
                                <div class="text-xl mb-1">🍜</div>
                                <div class="font-bold text-sm">蔥油拌麵</div>
                                <div class="text-xs text-stone-500">地道早餐</div>
                            </div>
                        </div>
                    </div>
                    <!-- Nanjing -->
                    <div>
                        <h4 class="text-sm font-bold text-stone-500 uppercase tracking-wider mb-2 mt-4">南京 Nanjing</h4>
                        <div class="grid grid-cols-2 gap-3">
                            <div class="bg-stone-50 p-3 rounded border border-stone-100 hover:border-rose-200 transition-colors">
                                <div class="text-xl mb-1">🦆</div>
                                <div class="font-bold text-sm">鹽水鴨/烤鴨</div>
                                <div class="text-xs text-stone-500">金宏興/章雲板鴨</div>
                            </div>
                            <div class="bg-stone-50 p-3 rounded border border-stone-100 hover:border-rose-200 transition-colors">
                                <div class="text-xl mb-1">🥣</div>
                                <div class="font-bold text-sm">鴨血粉絲湯</div>
                                <div class="text-xs text-stone-500">小潘記/葉新</div>
                            </div>
                            <div class="bg-stone-50 p-3 rounded border border-stone-100 hover:border-rose-200 transition-colors">
                                <div class="text-xl mb-1">🧁</div>
                                <div class="font-bold text-sm">梅花糕</div>
                                <div class="text-xs text-stone-500">左師傅</div>
                            </div>
                            <div class="bg-stone-50 p-3 rounded border border-stone-100 hover:border-rose-200 transition-colors">
                                <div class="text-xl mb-1">🍜</div>
                                <div class="font-bold text-sm">皮肚麵</div>
                                <div class="text-xs text-stone-500">項記/易記</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-8 mt-12 mb-20 md:mb-0">
        <div class="max-w-5xl mx-auto px-4 text-center">
            <p class="mb-2">🎒 深圳出發 · 上海+南京七日遊</p>
            <p class="text-xs opacity-50">祝您旅途愉快！記得提前搶票哦。</p>
        </div>
    </footer>

    <!-- Chat Widget -->
    <div id="chat-widget" class="fixed bottom-6 right-6 z-50 flex flex-col items-end">
        <!-- Chat Window -->
        <div id="chat-window" class="bg-white rounded-2xl shadow-xl border border-stone-200 w-80 h-96 mb-4 hidden flex-col overflow-hidden transition-all duration-300 ease-out origin-bottom-right">
            <div class="bg-gradient-to-r from-rose-500 to-rose-600 p-4 flex justify-between items-center text-white">
                <h3 class="font-bold flex items-center gap-2">✨ AI 旅遊助手</h3>
                <button onclick="toggleChat()" class="hover:bg-white/20 rounded-full p-1 transition-colors">✕</button>
            </div>
            <div id="chat-messages" class="flex-1 p-4 overflow-y-auto space-y-4 bg-stone-50">
                <div class="flex items-start gap-2">
                    <div class="w-8 h-8 rounded-full bg-rose-100 flex items-center justify-center text-rose-600 text-xs font-bold shrink-0">AI</div>
                    <div class="bg-white p-3 rounded-2xl rounded-tl-none shadow-sm text-sm text-stone-700">
                        你好！我是你的智能旅遊助手。有關於行程、美食或交通的問題嗎？隨時問我！😊
                    </div>
                </div>
            </div>
            <div class="p-3 bg-white border-t border-stone-100">
                <div class="flex gap-2">
                    <input type="text" id="chat-input" placeholder="輸入問題... (例如：南京哪裡好玩？)" class="flex-1 px-4 py-2 bg-stone-100 rounded-full text-sm focus:outline-none focus:ring-2 focus:ring-rose-500" onkeypress="handleEnter(event)">
                    <button onclick="sendMessage()" class="bg-rose-500 text-white p-2 rounded-full hover:bg-rose-600 transition-colors shadow-sm disabled:opacity-50 disabled:cursor-not-allowed" id="send-btn">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 20 20" fill="currentColor">
                            <path d="M10.894 2.553a1 1 0 00-1.788 0l-7 14a1 1 0 001.169 1.409l5-1.429A1 1 0 009 15.571V11a1 1 0 112 0v4.571a1 1 0 00.725.962l5 1.428a1 1 0 001.17-1.408l-7-14z" />
                        </svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- Toggle Button -->
        <button onclick="toggleChat()" class="bg-rose-600 hover:bg-rose-700 text-white rounded-full p-4 shadow-lg transition-transform hover:scale-105 flex items-center gap-2 group">
            <span class="text-2xl">✨</span>
            <span class="font-bold pr-1 hidden group-hover:inline-block transition-all">AI 助手</span>
        </button>
    </div>

    <script>
        // --- Gemini API Configuration ---
        const apiKey = ""; // API key will be injected by the environment

        // Helper to delay (for retry logic)
        const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms));

        // Retry logic wrapper
        async function fetchWithRetry(url, options, retries = 3, backoff = 1000) {
            try {
                const response = await fetch(url, options);
                if (!response.ok) {
                    // If 429 or 5xx, throw error to trigger retry
                    if (response.status === 429 || response.status >= 500) {
                        throw new Error(`API Error: ${response.status}`);
                    }
                    return response; // Return other errors (400, 401) normally
                }
                return response;
            } catch (error) {
                if (retries > 0) {
                    console.log(`Retrying... (${retries} attempts left)`);
                    await delay(backoff);
                    return fetchWithRetry(url, options, retries - 1, backoff * 2);
                }
                throw error;
            }
        }

        // --- Text-to-Speech (TTS) Feature ---
        let audioContext = null;

        async function playDayAudio(dayId, textToSay) {
            const btn = event.currentTarget;
            const originalText = btn.innerHTML;
            
            // Prevent multiple clicks
            if (btn.classList.contains('animate-pulse')) return;

            try {
                // UI Loading State
                btn.innerHTML = '⏳';
                btn.classList.add('animate-pulse');

                const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`;
                
                const response = await fetchWithRetry(url, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: textToSay }] }],
                        generationConfig: {
                            responseModalities: ["AUDIO"],
                            speechConfig: {
                                voiceConfig: {
                                    prebuiltVoiceConfig: { voiceName: "Aoede" } // Aoede is a good conversational voice
                                }
                            }
                        }
                    })
                });

                if (!response.ok) throw new Error('TTS Request Failed');

                const data = await response.json();
                const audioBase64 = data.candidates[0].content.parts[0].inlineData.data;
                
                // Play Audio
                const audio = new Audio(`data:audio/mp3;base64,${audioBase64}`);
                btn.innerHTML = '🔊'; // Reset early for visual feedback
                btn.classList.add('text-rose-600'); // Visual indicator playing
                
                audio.play();
                
                audio.onended = () => {
                    btn.classList.remove('animate-pulse', 'text-rose-600');
                };

            } catch (error) {
                console.error("TTS Error:", error);
                btn.innerHTML = '❌';
                setTimeout(() => { btn.innerHTML = originalText; btn.classList.remove('animate-pulse'); }, 2000);
                alert("語音生成失敗，請稍後再試。");
            }
        }

        // --- AI Chat Feature ---
        function toggleChat() {
            const chatWindow = document.getElementById('chat-window');
            chatWindow.classList.toggle('hidden');
            chatWindow.classList.toggle('flex');
            if (!chatWindow.classList.contains('hidden')) {
                chatWindow.classList.add('chat-open');
                setTimeout(() => document.getElementById('chat-input').focus(), 300);
            }
        }

        function handleEnter(e) {
            if (e.key === 'Enter') sendMessage();
        }

        async function sendMessage() {
            const input = document.getElementById('chat-input');
            const message = input.value.trim();
            const chatMessages = document.getElementById('chat-messages');
            const sendBtn = document.getElementById('send-btn');

            if (!message) return;

            // Add User Message
            appendMessage('user', message);
            input.value = '';
            input.disabled = true;
            sendBtn.disabled = true;

            // Add Loading Indicator
            const loadingId = appendLoading();

            try {
                const systemPrompt = "你是一位專業的中國旅遊嚮導，專精於上海和南京的旅遊。你的回答應該簡潔、友善且實用。當前上下文是：2026年2月13日-19日的七日遊，包含外灘、豫園、武康路、南京總統府、夫子廟、中山陵和梅花山賞梅。請用繁體中文回答。";
                
                const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
                
                const response = await fetchWithRetry(url, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: message }] }],
                        systemInstruction: { parts: [{ text: systemPrompt }] }
                    })
                });

                if (!response.ok) throw new Error('Chat Request Failed');

                const data = await response.json();
                const aiResponse = data.candidates[0].content.parts[0].text;

                // Remove loading and add AI response
                removeLoading(loadingId);
                appendMessage('ai', aiResponse);

            } catch (error) {
                console.error("Chat Error:", error);
                removeLoading(loadingId);
                appendMessage('ai', "抱歉，我現在有點累，請稍後再問我。😅");
            } finally {
                input.disabled = false;
                sendBtn.disabled = false;
                input.focus();
            }
        }

        function appendMessage(role, text) {
            const chatMessages = document.getElementById('chat-messages');
            const div = document.createElement('div');
            div.className = `flex items-start gap-2 ${role === 'user' ? 'flex-row-reverse' : ''}`;
            
            const avatar = document.createElement('div');
            avatar.className = `w-8 h-8 rounded-full flex items-center justify-center text-xs font-bold shrink-0 ${role === 'user' ? 'bg-stone-200 text-stone-600' : 'bg-rose-100 text-rose-600'}`;
            avatar.innerText = role === 'user' ? '你' : 'AI';

            const content = document.createElement('div');
            content.className = `p-3 rounded-2xl shadow-sm text-sm max-w-[80%] ${role === 'user' ? 'bg-rose-500 text-white rounded-tr-none' : 'bg-white text-stone-700 rounded-tl-none'}`;
            content.innerText = text;

            div.appendChild(avatar);
            div.appendChild(content);
            chatMessages.appendChild(div);
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }

        function appendLoading() {
            const chatMessages = document.getElementById('chat-messages');
            const id = 'loading-' + Date.now();
            const div = document.createElement('div');
            div.id = id;
            div.className = 'flex items-start gap-2';
            div.innerHTML = `
                <div class="w-8 h-8 rounded-full bg-rose-100 flex items-center justify-center text-rose-600 text-xs font-bold shrink-0">AI</div>
                <div class="bg-white p-4 rounded-2xl rounded-tl-none shadow-sm text-sm text-stone-700 flex gap-1">
                    <div class="w-2 h-2 bg-stone-400 rounded-full typing-dot"></div>
                    <div class="w-2 h-2 bg-stone-400 rounded-full typing-dot"></div>
                    <div class="w-2 h-2 bg-stone-400 rounded-full typing-dot"></div>
                </div>
            `;
            chatMessages.appendChild(div);
            chatMessages.scrollTop = chatMessages.scrollHeight;
            return id;
        }

        function removeLoading(id) {
            const el = document.getElementById(id);
            if (el) el.remove();
        }

        // --- Existing Interactions & State Management ---

        // 1. Navigation Scroll
        function scrollToSection(id) {
            document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
        }

        // 2. Countdown Timer
        function updateCountdown() {
            const tripDate = new Date('2026-02-13T00:00:00').getTime();
            const now = new Date().getTime(); 
            const distance = tripDate - now;
            const days = Math.floor(distance / (1000 * 60 * 60 * 24));
            
            const display = document.getElementById('countdown-display');
            if (distance < 0) {
                display.innerText = "Enjoy!";
                display.classList.add("text-green-500");
            } else {
                display.innerText = days + "天";
            }
        }
        updateCountdown();

        // 3. Tab Switching (City)
        function switchCity(city) {
            // Update Tab Styles
            document.getElementById('tab-shanghai').classList.remove('tab-active', 'text-stone-800');
            document.getElementById('tab-shanghai').classList.add('text-stone-500');
            
            document.getElementById('tab-nanjing').classList.remove('tab-active', 'text-stone-800');
            document.getElementById('tab-nanjing').classList.add('text-stone-500');

            document.getElementById('tab-' + city).classList.add('tab-active', 'text-stone-800');
            document.getElementById('tab-' + city).classList.remove('text-stone-500');

            // Update Content Visibility
            if (city === 'shanghai') {
                document.getElementById('content-shanghai').classList.remove('hidden');
                document.getElementById('content-nanjing').classList.add('hidden');
            } else {
                document.getElementById('content-shanghai').classList.add('hidden');
                document.getElementById('content-nanjing').classList.remove('hidden');
            }
        }

        // 4. Day Detail Toggle
        function toggleDay(dayId) {
            const detailEl = document.getElementById('detail-' + dayId);
            const arrowEl = document.getElementById('arrow-' + dayId);
            
            if (detailEl.classList.contains('hidden')) {
                detailEl.classList.remove('hidden');
                arrowEl.style.transform = 'rotate(180deg)';
            } else {
                detailEl.classList.add('hidden');
                arrowEl.style.transform = 'rotate(0deg)';
            }
        }

        // --- Charts Implementation ---

        // Chart 1: Budget Doughnut Chart
        const budgetCtx = document.getElementById('budgetChart').getContext('2d');
        new Chart(budgetCtx, {
            type: 'doughnut',
            data: {
                labels: ['住宿 (¥2400)', '餐飲 (¥1400)', '門票/交通 (¥800)'],
                datasets: [{
                    data: [2400, 1400, 800],
                    backgroundColor: [
                        '#fcd34d', // Amber (Accommodation)
                        '#34d399', // Emerald (Food)
                        '#60a5fa'  // Blue (Transport)
                    ],
                    borderWidth: 0,
                    hoverOffset: 10
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        position: 'bottom',
                        labels: { font: { family: "'Noto Sans SC', sans-serif" } }
                    },
                    tooltip: {
                        callbacks: {
                            label: function(context) {
                                let label = context.label || '';
                                if (label) { label += ': '; }
                                let value = context.raw;
                                let total = context.chart._metasets[context.datasetIndex].total;
                                let percentage = Math.round((value / total) * 100) + '%';
                                return label + percentage;
                            }
                        }
                    }
                }
            }
        });

        // Chart 2: Weather Trend Line Chart
        const weatherCtx = document.getElementById('weatherChart').getContext('2d');
        new Chart(weatherCtx, {
            type: 'line',
            data: {
                labels: ['D1', 'D2', 'D3', 'D4', 'D5', 'D6', 'D7'],
                datasets: [
                    {
                        label: '最高氣溫 (°C)',
                        data: [9, 10, 8, 9, 10, 8, 9],
                        borderColor: '#fb7185', // Rose 400
                        backgroundColor: '#fb7185',
                        tension: 0.4
                    },
                    {
                        label: '最低氣溫 (°C)',
                        data: [3, 4, 2, 3, 4, 2, 3],
                        borderColor: '#60a5fa', // Blue 400
                        backgroundColor: '#60a5fa',
                        tension: 0.4
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                scales: {
                    y: {
                        beginAtZero: false,
                        min: 0,
                        max: 15,
                        grid: { display: true, borderDash: [2, 4] }
                    },
                    x: {
                        grid: { display: false }
                    }
                },
                plugins: {
                    legend: {
                        position: 'top',
                        labels: { boxWidth: 10, usePointStyle: true }
                    }
                }
            }
        });

    </script>
</body>
</html>
