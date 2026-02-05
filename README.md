<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ORANGO</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;600;700;800&family=Poppins:wght@700;800;900&display=swap');
        
        body {
            font-family: 'Noto Sans KR', sans-serif;
        }
        
        /* 페이지 전환 */
        .page {
            display: none;
        }
        
        .page.active {
            display: block;
        }
        
        /* 탭 전환 애니메이션 */
        .tab-content {
            display: none;
            animation: fadeIn 0.3s ease;
        }
        
        .tab-content.active {
            display: block;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        /* 탭 인디케이터 */
        .tab-indicator {
            position: absolute;
            bottom: 0;
            height: 3px;
            background: linear-gradient(90deg, #ff6b35, #ff8c42);
            transition: all 0.3s ease;
            border-radius: 3px 3px 0 0;
        }
        
        .category-tab {
            scroll-behavior: smooth;
            -webkit-overflow-scrolling: touch;
            scrollbar-width: none;
            -ms-overflow-style: none;
        }
        
        .category-tab::-webkit-scrollbar {
            display: none;
        }
        
        .category-tab-wrapper {
            position: relative;
        }
        
        .category-tab-wrapper::after {
            content: '';
            position: absolute;
            right: 0;
            top: 0;
            bottom: 0;
            width: 40px;
            background: linear-gradient(to right, transparent, white);
            pointer-events: none;
        }
        
        .product-card {
            transition: all 0.2s;
        }
        
        .product-card:active {
            transform: scale(0.98);
        }
        
        .product-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 12px 24px rgba(0, 0, 0, 0.1);
        }
        
        .liked {
            animation: likeAnimation 0.5s ease;
        }
        
        @keyframes likeAnimation {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.3); }
        }
        
        .tab-active {
            border-bottom: 2px solid #f97316;
            color: #f97316;
        }
        
        .modal {
            display: none;
            animation: fadeIn 0.2s ease;
        }
        
        .modal.active {
            display: flex;
        }
        
        .modal-content {
            animation: slideUp 0.3s ease;
        }
        
        @keyframes slideUp {
            from { transform: translateY(100%); }
            to { transform: translateY(0); }
        }
        
        .header-shadow {
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
        }
        
        /* 쇼케이스 스타일 */
        .showcase-item {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            transition: transform 0.3s ease, opacity 0.3s ease;
        }
        
        .showcase-item:not(:first-child) {
            transform: translateY(100%);
            opacity: 0;
        }
        
        /* 다크모드 */
        body.dark-mode {
            background-color: #1a1a1a;
            color: #ffffff;
        }
        
        .dark-mode .bg-white {
            background-color: #2a2a2a !important;
            color: #ffffff;
        }
        
        .dark-mode .text-gray-900 { color: #ffffff; }
        .dark-mode .text-gray-600 { color: #b1b1b1; }
        .dark-mode .border { border-color: #404040; }
        /* 다크모드 토글 스위치 */
        #darkModeToggle:checked + label {
            background-color: #ff6b35;
        }
        
        #darkModeToggle:checked + label .dark-mode-slider {
            transform: translateX(1.5rem);
        }
        
        .dark-mode-label {
            transition: background-color 0.2s;
        }
        
        .dark-mode-slider {
            transition: transform 0.2s;
        }
        
        /* 로딩 스피너 */
        .loading-spinner {
            border: 3px solid #f3f3f3;
            border-top: 3px solid #ff6b35;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        /* 애니메이션 */
        .fade-in { animation: fadeIn 0.5s ease-in; }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .social-btn {
            transition: all 0.2s ease;
        }
        
        .social-btn:active {
            transform: scale(0.98);
        }
        
        .gradient-orango {
            background: linear-gradient(135deg, #ff6b35 0%, #ff8c42 100%);
        }
        
        .text-orango {
            color: #ff6b35;
        }

        /* UX 개선 - 버튼 클릭 효과 */
        .btn-press { transition: transform 0.1s; }
        .btn-press:active { transform: scale(0.95); }

        /* 카드 호버 */
        .card-hover { transition: all 0.3s ease; }
        .card-hover:hover {
            transform: translateY(-4px);
            box-shadow: 0 12px 24px rgba(0, 0, 0, 0.15);
        }

        /* 하트 애니메이션 */
        .heart-pop { animation: heartPop 0.3s ease-out; }
        @keyframes heartPop {
            0% { transform: scale(1); }
            50% { transform: scale(1.3); }
            100% { transform: scale(1); }
        }

        /* 리플 효과 */
        .ripple { position: relative; overflow: hidden; }
        .ripple::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            border-radius: 50%;
            background: rgba(255, 107, 53, 0.3);
            transform: translate(-50%, -50%);
            transition: width 0.6s, height 0.6s;
        }
        .ripple:active::after {
            width: 300px;
            height: 300px;
        }

        /* 스켈레톤 로딩 */
        .skeleton {
            background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
            background-size: 200% 100%;
            animation: skeleton-loading 1.5s infinite;
            border-radius: 8px;
        }
        @keyframes skeleton-loading {
            0% { background-position: 200% 0; }
            100% { background-position: -200% 0; }
        }

        /* 플로팅 */
        .floating { animation: floating 3s ease-in-out infinite; }
        @keyframes floating {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        /* 스크롤 페이드 */
        .scroll-fade {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.6s, transform 0.6s;
        }
        .scroll-fade.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body class="bg-gray-50">

    <!-- 🔐 로그인 페이지 -->
    <div id="loginPage" class="page active">
        <!-- 로고 섹션 -->
        <div class="pt-12 pb-8 text-center">
            <div class="flex items-center justify-center gap-2 mb-2">
                <div class="text-5xl">🍊</div>
            </div>
            <h1 class="text-5xl font-bold mb-2" style="background: linear-gradient(135deg, #ff6b35 0%, #ff8c42 50%, #ffa94d 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;">
                ORANGO
            </h1>
            <p class="text-gray-600 text-sm">나만의 상점, 새로운 발견</p>
        </div>

        <!-- 메인 컨테이너 -->
        <div class="max-w-md mx-auto px-6">
            <!-- 탭 헤더 -->
            <div class="bg-white rounded-2xl shadow-sm overflow-hidden mb-6">
                <div class="relative flex">
                    <!-- 탭 인디케이터 -->
                    <div id="loginTabIndicator" class="tab-indicator" style="left: 0; width: 50%;"></div>
                    
                    <!-- 구매자 탭 -->
                    <button 
                        onclick="switchLoginTab('buyer')" 
                        id="buyerTab"
                        class="flex-1 py-4 font-bold text-gray-900 relative z-10 transition"
                    >
                        구매자
                    </button>
                    
                    <!-- 판매자 탭 -->
                    <button 
                        onclick="switchLoginTab('seller')" 
                        id="sellerTab"
                        class="flex-1 py-4 font-bold text-gray-400 relative z-10 transition"
                    >
                        판매자
                    </button>
                </div>
            </div>

            <!-- 구매자 로그인 -->
            <div id="buyerContent" class="tab-content active">
                <div class="bg-white rounded-2xl shadow-sm p-6 mb-6">
                    <h2 class="text-xl font-bold mb-2">쇼핑 시작하기</h2>
                    <p class="text-gray-600 text-sm mb-6">ORANGO에서 특별한 상품을 만나보세요</p>
                    
                    <!-- 소셜 로그인 버튼들 -->
                    <div class="space-y-3">
                        <!-- 카카오 로그인 -->
                        <button onclick="loginWith('kakao', 'buyer')" class="social-btn w-full py-4 bg-[#FEE500] text-[#000000] rounded-xl font-semibold flex items-center justify-center gap-3 shadow-sm hover:shadow-md">
                            <svg class="w-6 h-6" viewBox="0 0 24 24" fill="currentColor">
                                <path d="M12 3C6.477 3 2 6.477 2 10.5c0 2.442 1.492 4.64 3.84 6.11-.157.547-.994 3.444-1.058 3.688-.08.303.11.298.256.216.128-.072 2.542-1.726 3.464-2.35.816.172 1.677.266 2.498.266 5.523 0 10-3.477 10-7.5S17.523 3 12 3z"/>
                            </svg>
                            카카오로 계속하기
                        </button>

                        <!-- 구글 로그인 -->
                        <button onclick="loginWith('google', 'buyer')" class="social-btn w-full py-4 bg-white border-2 border-gray-200 text-gray-700 rounded-xl font-semibold flex items-center justify-center gap-3 hover:border-gray-300">
                            <svg class="w-6 h-6" viewBox="0 0 24 24">
                                <path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/>
                                <path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/>
                                <path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/>
                                <path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/>
                            </svg>
                            Google로 계속하기
                        </button>

                        <!-- 애플 로그인 -->
                        <button onclick="loginWith('apple', 'buyer')" class="social-btn w-full py-4 bg-black text-white rounded-xl font-semibold flex items-center justify-center gap-3">
                            <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M17.05 20.28c-.98.95-2.05.8-3.08.35-1.09-.46-2.09-.48-3.24 0-1.44.62-2.2.44-3.06-.35C2.79 15.25 3.51 7.59 9.05 7.31c1.35.07 2.29.74 3.08.8 1.18-.24 2.31-.93 3.57-.84 1.51.12 2.65.72 3.4 1.8-3.12 1.87-2.38 5.98.48 7.13-.57 1.5-1.31 2.99-2.54 4.09l.01-.01zM12.03 7.25c-.15-2.23 1.66-4.07 3.74-4.25.29 2.58-2.34 4.5-3.74 4.25z"/>
                            </svg>
                            Apple로 계속하기
                        </button>
                    </div>

                    <!-- 약관 동의 -->
                    <div class="mt-6 text-center">
                        <p class="text-xs text-gray-500">
                            로그인 시 ORANGO의 <a href="#" class="text-orango underline">이용약관</a> 및 <a href="#" class="text-orango underline">개인정보처리방침</a>에 동의하게 됩니다.
                        </p>
                    </div>
                </div>

                <!-- 판매자 전환 안내 -->
                <div class="text-center">
                    <p class="text-gray-600 text-sm">
                        상품을 판매하고 싶으신가요?
                        <button onclick="switchLoginTab('seller')" class="text-orango font-semibold ml-1">
                            판매자로 시작하기 →
                        </button>
                    </p>
                </div>
            </div>

            <!-- 판매자 로그인 -->
            <div id="sellerContent" class="tab-content">
                <div class="bg-white rounded-2xl shadow-sm p-6 mb-6">
                    <h2 class="text-xl font-bold mb-2">내 상점 시작하기</h2>
                    <p class="text-gray-600 text-sm mb-6">3분 만에 판매를 시작할 수 있어요</p>
                    
                    <!-- 소셜 로그인 버튼들 -->
                    <div class="space-y-3">
                        <!-- 카카오 로그인 -->
                        <button onclick="loginWith('kakao', 'seller')" class="social-btn w-full py-4 bg-[#FEE500] text-[#000000] rounded-xl font-semibold flex items-center justify-center gap-3 shadow-sm hover:shadow-md">
                            <svg class="w-6 h-6" viewBox="0 0 24 24" fill="currentColor">
                                <path d="M12 3C6.477 3 2 6.477 2 10.5c0 2.442 1.492 4.64 3.84 6.11-.157.547-.994 3.444-1.058 3.688-.08.303.11.298.256.216.128-.072 2.542-1.726 3.464-2.35.816.172 1.677.266 2.498.266 5.523 0 10-3.477 10-7.5S17.523 3 12 3z"/>
                            </svg>
                            카카오로 계속하기
                        </button>

                        <!-- 구글 로그인 -->
                        <button onclick="loginWith('google', 'seller')" class="social-btn w-full py-4 bg-white border-2 border-gray-200 text-gray-700 rounded-xl font-semibold flex items-center justify-center gap-3 hover:border-gray-300">
                            <svg class="w-6 h-6" viewBox="0 0 24 24">
                                <path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/>
                                <path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/>
                                <path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/>
                                <path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/>
                            </svg>
                            Google로 계속하기
                        </button>

                        <!-- 애플 로그인 -->
                        <button onclick="loginWith('apple', 'seller')" class="social-btn w-full py-4 bg-black text-white rounded-xl font-semibold flex items-center justify-center gap-3">
                            <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M17.05 20.28c-.98.95-2.05.8-3.08.35-1.09-.46-2.09-.48-3.24 0-1.44.62-2.2.44-3.06-.35C2.79 15.25 3.51 7.59 9.05 7.31c1.35.07 2.29.74 3.08.8 1.18-.24 2.31-.93 3.57-.84 1.51.12 2.65.72 3.4 1.8-3.12 1.87-2.38 5.98.48 7.13-.57 1.5-1.31 2.99-2.54 4.09l.01-.01zM12.03 7.25c-.15-2.23 1.66-4.07 3.74-4.25.29 2.58-2.34 4.5-3.74 4.25z"/>
                            </svg>
                            Apple로 계속하기
                        </button>
                    </div>

                    <!-- 약관 동의 -->
                    <div class="mt-6 text-center">
                        <p class="text-xs text-gray-500">
                            로그인 시 ORANGO의 <a href="#" class="text-orango underline">이용약관</a>, <a href="#" class="text-orango underline">개인정보처리방침</a> 및 <a href="#" class="text-orango underline">판매자 약관</a>에 동의하게 됩니다.
                        </p>
                    </div>
                </div>

                <!-- 판매자 혜택 안내 -->
                <div class="bg-gradient-to-br from-orange-50 to-orange-100 rounded-2xl p-6 mb-6">
                    <h3 class="font-bold text-gray-900 mb-3 flex items-center gap-2">
                        🎁 판매자 혜택
                    </h3>
                    <ul class="space-y-2 text-sm text-gray-700">
                        <li class="flex items-start gap-2">
                            <span class="text-orango">✓</span>
                            <span>수수료 5% (업계 최저 수준)</span>
                        </li>
                        <li class="flex items-start gap-2">
                            <span class="text-orango">✓</span>
                            <span>3분 안에 판매 시작</span>
                        </li>
                        <li class="flex items-start gap-2">
                            <span class="text-orango">✓</span>
                            <span>피드 노출로 신규 고객 발견</span>
                        </li>
                        <li class="flex items-start gap-2">
                            <span class="text-orango">✓</span>
                            <span>복잡한 설정 없이 간편하게</span>
                        </li>
                    </ul>
                </div>

                <!-- 구매자 전환 안내 -->
                <div class="text-center">
                    <p class="text-gray-600 text-sm">
                        쇼핑을 하고 싶으신가요?
                        <button onclick="switchLoginTab('buyer')" class="text-orango font-semibold ml-1">
                            구매자로 시작하기 →
                        </button>
                    </p>
                </div>
            </div>
        </div>

        <!-- 하단 여백 -->
        <div class="h-20"></div>
    </div>

    <!-- 📱 피드 페이지 -->
    <div id="feedPage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white border-b sticky top-0 z-20">
            <div class="max-w-2xl mx-auto px-4 py-3 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <span class="text-3xl">🍊</span>
                    <h1 class="text-3xl font-bold" style="background: linear-gradient(135deg, #ff6b35 0%, #ff8c42 50%, #ffa94d 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;">
                        ORANGO
                    </h1>
                </div>
                <button onclick="goToSearchPage()" class="p-2 hover:bg-gray-100 rounded-full transition">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
                    </svg>
                </button>
            </div>
            
            <!-- 카테고리 탭 -->
            <div class="category-tab-wrapper border-t border-gray-100">
                <div class="category-tab flex gap-6 px-4 overflow-x-auto">
                    <button onclick="filterCategory('all')" class="tab-active py-3 px-4 font-medium text-sm whitespace-nowrap transition flex-shrink-0 min-w-[80px]" data-category="all">전체</button>
                    <button onclick="filterCategory('fashion')" class="py-3 px-4 text-gray-600 font-medium text-sm whitespace-nowrap transition hover:text-gray-900 flex-shrink-0 min-w-[80px]" data-category="fashion">패션</button>
                    <button onclick="filterCategory('beauty')" class="py-3 px-4 text-gray-600 font-medium text-sm whitespace-nowrap transition hover:text-gray-900 flex-shrink-0 min-w-[80px]" data-category="beauty">뷰티</button>
                    <button onclick="filterCategory('accessory')" class="py-3 px-4 text-gray-600 font-medium text-sm whitespace-nowrap transition hover:text-gray-900 flex-shrink-0 min-w-[100px]" data-category="accessory">액세서리</button>
                    <button onclick="filterCategory('food')" class="py-3 px-4 text-gray-600 font-medium text-sm whitespace-nowrap transition hover:text-gray-900 flex-shrink-0 min-w-[80px]" data-category="food">푸드</button>
                    <button onclick="filterCategory('etc')" class="py-3 px-4 text-gray-600 font-medium text-sm whitespace-nowrap transition hover:text-gray-900 flex-shrink-0 min-w-[80px]" data-category="etc">기타</button>
                </div>
            </div>
        </header>

        <!-- 피드 -->
        <main id="feedContainer" class="max-w-2xl mx-auto pb-20"></main>

        <!-- 하단 네비게이션 -->
        <nav class="fixed bottom-0 left-0 right-0 bg-white border-t z-20">
            <div class="max-w-2xl mx-auto px-4 py-3 flex justify-around items-center">
                <button onclick="goToFeed()" class="flex flex-col items-center gap-1 text-orange-600">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 20 20">
                        <path d="M10.707 2.293a1 1 0 00-1.414 0l-7 7a1 1 0 001.414 1.414L4 10.414V17a1 1 0 001 1h2a1 1 0 001-1v-2a1 1 0 011-1h2a1 1 0 011 1v2a1 1 0 001 1h2a1 1 0 001-1v-6.586l.293.293a1 1 0 001.414-1.414l-7-7z"></path>
                    </svg>
                    <span class="text-xs font-medium">피드</span>
                </button>
                <button onclick="goToExplorePage()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2V6zM14 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2V6zM4 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2v-2zM14 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2v-2z"></path>
                    </svg>
                    <span class="text-xs font-medium">탐색</span>
                </button>
                <button onclick="goToShowcasePage()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"></path>
                    </svg>
                    <span class="text-xs font-medium">쇼케이스</span>
                </button>
                <button onclick="goToMyPage()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
                    </svg>
                    <span class="text-xs font-medium">MY</span>
                </button>
            </div>
        </nav>
    </div>

    <!-- 🏪 판매자 페이지 -->
    <div id="storePage" class="page">
        <!-- 상단 헤더 -->
        <header id="storeHeader" class="bg-white sticky top-0 z-20 transition-shadow">
            <div class="max-w-4xl mx-auto px-4 py-2 flex items-center justify-between">
                <!-- 뒤로가기 -->
                <button onclick="goBackToFeed()" class="p-2 -ml-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                
                <!-- 공유 버튼 -->
                <button onclick="shareStore()" class="p-2 -mr-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8.684 13.342C8.886 12.938 9 12.482 9 12c0-.482-.114-.938-.316-1.342m0 2.684a3 3 0 110-2.684m0 2.684l6.632 3.316m-6.632-6l6.632-3.316m0 0a3 3 0 105.367-2.684 3 3 0 00-5.367 2.684zm0 9.316a3 3 0 105.368 2.684 3 3 0 00-5.368-2.684z"></path>
                    </svg>
                </button>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 pb-24">
            <!-- 판매자 프로필 섹션 -->
            <section id="profileSection" class="bg-white rounded-2xl p-6 mb-6 mt-4"></section>

            <!-- 공지사항 -->
            <section id="noticeSection" class="bg-orange-50 border border-orange-200 rounded-xl p-4 mb-6"></section>

            <!-- 상품 목록 -->
            <section>
                <h2 class="text-xl font-bold mb-4">상품</h2>
                <div id="productsGrid" class="grid grid-cols-2 gap-4"></div>
            </section>

            <!-- 후기 섹션 -->
            <section class="mt-8">
                <h2 class="text-xl font-bold mb-4">구매 후기</h2>
                
                <div class="space-y-3">
                    <div class="bg-white rounded-xl p-4">
                        <div class="flex items-center gap-2 mb-2">
                            <div class="flex text-yellow-400 text-sm">★★★★★</div>
                            <span class="text-xs text-gray-500">2024.02.01</span>
                        </div>
                        <p class="text-sm text-gray-700 mb-2">반지 너무 예뻐요! 데일리로 착용하기 딱 좋아요 💕</p>
                        <p class="text-xs text-gray-500">구**님</p>
                    </div>

                    <div class="bg-white rounded-xl p-4">
                        <div class="flex items-center gap-2 mb-2">
                            <div class="flex text-yellow-400 text-sm">★★★★★</div>
                            <span class="text-xs text-gray-500">2024.01.28</span>
                        </div>
                        <p class="text-sm text-gray-700 mb-2">배송도 빠르고 포장도 정성스러워요. 재구매 의사 100%!</p>
                        <p class="text-xs text-gray-500">김**님</p>
                    </div>
                </div>
            </section>

            <!-- 정책 섹션 -->
            <section class="mt-8 bg-gray-100 rounded-xl p-4">
                <h3 class="font-semibold text-sm mb-3">배송/교환/환불 안내</h3>
                <div class="space-y-2 text-xs text-gray-600">
                    <p>• 배송: 결제 후 1-3일 이내 출고 (주말/공휴일 제외)</p>
                    <p>• 배송비: 3,000원 (30,000원 이상 무료)</p>
                    <p>• 교환/환불: 상품 수령 후 7일 이내 가능</p>
                    <p>• 단순 변심 시 반품 배송비는 고객 부담</p>
                </div>
            </section>
        </main>

        <!-- 하단 고정 버튼 -->
        <footer class="fixed bottom-0 left-0 right-0 bg-white border-t p-4 z-10">
            <div class="max-w-4xl mx-auto flex gap-3">
                <button onclick="contactSeller()" class="flex-1 py-3 border-2 border-gray-300 text-gray-700 font-semibold rounded-xl hover:bg-gray-50 active:scale-[0.98] transition">
                    문의하기
                </button>
                <button onclick="alert('장바구니 기능은 준비 중입니다!')" class="flex-1 py-3 bg-gradient-to-r from-orange-500 to-orange-600 text-white font-semibold rounded-xl hover:from-orange-600 hover:to-orange-700 active:scale-[0.98] transition shadow-lg">
                    전체 구매
                </button>
            </div>
        </footer>
    </div>

    <!-- 💳 결제 페이지 -->
    <div id="checkoutPage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
                <button onclick="closeCheckout()" class="p-2 -ml-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                <h2 class="text-lg font-bold">주문/결제</h2>
                <div class="w-10"></div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 pb-32">
            <!-- 주문 상품 -->
            <section class="bg-white rounded-2xl p-6 mb-4 mt-4">
                <h3 class="font-bold text-lg mb-4">주문 상품</h3>
                <div id="checkoutProduct" class="flex gap-4">
                    <!-- 동적으로 채워짐 -->
                </div>
            </section>

            <!-- 배송 정보 -->
            <section class="bg-white rounded-2xl p-6 mb-4">
                <h3 class="font-bold text-lg mb-4">배송 정보</h3>
                <div class="space-y-3">
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">받는 분</label>
                        <input type="text" id="buyerName" placeholder="이름을 입력하세요" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">연락처</label>
                        <input type="tel" id="buyerPhone" placeholder="010-0000-0000" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">우편번호</label>
                        <div class="flex gap-2">
                            <input type="text" id="zipcode" placeholder="우편번호" class="flex-1 px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500" readonly>
                            <button onclick="searchZipcode()" class="px-6 py-3 bg-gray-100 text-gray-700 font-semibold rounded-xl hover:bg-gray-200 transition whitespace-nowrap">
                                주소 검색
                            </button>
                        </div>
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">주소</label>
                        <input type="text" id="address" placeholder="주소" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500 mb-2" readonly>
                        <input type="text" id="addressDetail" placeholder="상세 주소를 입력하세요" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">배송 메모 (선택)</label>
                        <textarea id="deliveryMemo" placeholder="배송 시 요청사항을 입력하세요" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500 h-24 resize-none"></textarea>
                    </div>
                </div>
            </section>

            <!-- 결제 수단 -->
            <section class="bg-white rounded-2xl p-6 mb-4">
                <h3 class="font-bold text-lg mb-4">결제 수단</h3>
                <div class="space-y-2">
                    <label class="flex items-center p-4 border-2 border-orange-600 rounded-xl cursor-pointer bg-orange-50">
                        <input type="radio" name="paymentMethod" value="card" class="w-5 h-5 text-orange-600" checked>
                        <span class="ml-3 font-semibold">신용/체크카드</span>
                    </label>
                    <label class="flex items-center p-4 border-2 border-gray-200 rounded-xl cursor-pointer hover:border-gray-300">
                        <input type="radio" name="paymentMethod" value="transfer" class="w-5 h-5 text-orange-600">
                        <span class="ml-3 font-semibold">무통장입금</span>
                    </label>
                    <label class="flex items-center p-4 border-2 border-gray-200 rounded-xl cursor-pointer hover:border-gray-300">
                        <input type="radio" name="paymentMethod" value="kakaopay" class="w-5 h-5 text-orange-600">
                        <span class="ml-3 font-semibold flex items-center gap-2">
                            <span>카카오페이</span>
                        </span>
                    </label>
                    <label class="flex items-center p-4 border-2 border-gray-200 rounded-xl cursor-pointer hover:border-gray-300">
                        <input type="radio" name="paymentMethod" value="naverpay" class="w-5 h-5 text-orange-600">
                        <span class="ml-3 font-semibold">네이버페이</span>
                    </label>
                </div>
            </section>

            <!-- 최종 결제 금액 -->
            <section class="bg-white rounded-2xl p-6 mb-4">
                <h3 class="font-bold text-lg mb-4">최종 결제 금액</h3>
                <div class="space-y-2 text-sm">
                    <div class="flex justify-between">
                        <span class="text-gray-600">상품 금액</span>
                        <span id="productAmount" class="font-semibold">0원</span>
                    </div>
                    <div class="flex justify-between">
                        <span class="text-gray-600">배송비</span>
                        <span id="shippingFee" class="font-semibold">3,000원</span>
                    </div>
                    <div class="border-t pt-3 mt-3">
                        <div class="flex justify-between items-center">
                            <span class="text-lg font-bold">총 결제 금액</span>
                            <span id="totalAmount" class="text-2xl font-bold text-orange-600">0원</span>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 약관 동의 -->
            <section class="bg-white rounded-2xl p-6">
                <div class="space-y-3">
                    <label class="flex items-start gap-3 cursor-pointer">
                        <input type="checkbox" id="agreeAll" onchange="toggleAllAgree()" class="w-5 h-5 mt-0.5 text-orange-600 rounded">
                        <span class="font-bold">전체 동의</span>
                    </label>
                    <div class="border-t pt-3 space-y-2">
                        <label class="flex items-start gap-3 cursor-pointer text-sm">
                            <input type="checkbox" class="agree-item w-4 h-4 mt-0.5 text-orange-600 rounded" onchange="updateAgreeAll()">
                            <span>[필수] 개인정보 수집 및 이용 동의</span>
                        </label>
                        <label class="flex items-start gap-3 cursor-pointer text-sm">
                            <input type="checkbox" class="agree-item w-4 h-4 mt-0.5 text-orange-600 rounded" onchange="updateAgreeAll()">
                            <span>[필수] 전자금융거래 이용약관 동의</span>
                        </label>
                        <label class="flex items-start gap-3 cursor-pointer text-sm">
                            <input type="checkbox" class="agree-item w-4 h-4 mt-0.5 text-orange-600 rounded" onchange="updateAgreeAll()">
                            <span>[필수] 구매조건 확인 및 결제진행 동의</span>
                        </label>
                    </div>
                </div>
            </section>
        </main>

        <!-- 하단 고정 결제 버튼 -->
        <footer class="fixed bottom-0 left-0 right-0 bg-white border-t p-4 z-10">
            <div class="max-w-4xl mx-auto">
                <button onclick="processPayment()" class="w-full py-4 bg-gradient-to-r from-orange-500 to-orange-600 text-white font-bold rounded-xl hover:from-orange-600 hover:to-orange-700 active:scale-[0.98] transition shadow-lg text-lg">
                    <span id="paymentButtonText">결제하기</span>
                </button>
            </div>
        </footer>
    </div>

    <!-- 👤 MY 페이지 (구매자) -->
    <div id="myPage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-2xl mx-auto px-4 py-3 flex items-center justify-between">
                <h2 class="text-xl font-bold text-center flex-1">MY</h2>
                <button onclick="goToNotifications()" class="p-2 relative">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"></path>
                    </svg>
                    <span id="notificationBadge" class="hidden absolute top-1 right-1 w-2 h-2 bg-orange-600 rounded-full"></span>
                </button>
            </div>
        </header>

        <main class="max-w-2xl mx-auto pb-20">
            <!-- 프로필 섹션 -->
            <section class="bg-gradient-to-br from-orange-500 to-orange-600 p-6 text-white">
                <div class="flex items-center gap-4 mb-4">
                    <div class="w-20 h-20 rounded-full bg-white/20 flex items-center justify-center text-4xl backdrop-blur-sm">
                        👤
                    </div>
                    <div>
                        <p class="text-2xl font-bold mb-1">김오렌지</p>
                        <p class="text-orange-100 text-sm"><a href="/cdn-cgi/l/email-protection" class="__cf_email__" data-cfemail="147b66757a737154716c75796478713a777b79">[email&#160;protected]</a></p>
                    </div>
                </div>
                <div class="flex gap-4 bg-white/10 rounded-xl p-4 backdrop-blur-sm">
                    <div class="flex-1 text-center">
                        <p class="text-2xl font-bold">0</p>
                        <p class="text-xs text-orange-100 mt-1">쿠폰</p>
                    </div>
                    <div class="flex-1 text-center border-l border-white/20">
                        <p class="text-2xl font-bold">0</p>
                        <p class="text-xs text-orange-100 mt-1">포인트</p>
                    </div>
                    <div class="flex-1 text-center border-l border-white/20">
                        <p class="text-2xl font-bold">12</p>
                        <p class="text-xs text-orange-100 mt-1">찜</p>
                    </div>
                </div>
            </section>

            <!-- 주문/배송 -->
            <section class="bg-white px-4 py-5 mb-2">
                <div class="flex items-center justify-between mb-4">
                    <h3 class="font-bold text-lg">주문/배송</h3>
                    <button onclick="goToOrders()" class="text-sm text-gray-500">전체보기 →</button>
                </div>
                <div class="grid grid-cols-4 gap-4">
                    <button class="flex flex-col items-center gap-2 p-3 rounded-xl hover:bg-gray-50 active:scale-95 transition">
                        <div class="w-12 h-12 bg-orange-100 rounded-full flex items-center justify-center text-2xl relative">
                            📦
                            <span class="absolute -top-1 -right-1 w-5 h-5 bg-orange-600 text-white text-xs rounded-full flex items-center justify-center">0</span>
                        </div>
                        <span class="text-xs text-gray-700">결제완료</span>
                    </button>
                    <button class="flex flex-col items-center gap-2 p-3 rounded-xl hover:bg-gray-50 active:scale-95 transition">
                        <div class="w-12 h-12 bg-orange-100 rounded-full flex items-center justify-center text-2xl relative">
                            🚚
                            <span class="absolute -top-1 -right-1 w-5 h-5 bg-orange-600 text-white text-xs rounded-full flex items-center justify-center">0</span>
                        </div>
                        <span class="text-xs text-gray-700">배송중</span>
                    </button>
                    <button class="flex flex-col items-center gap-2 p-3 rounded-xl hover:bg-gray-50 active:scale-95 transition">
                        <div class="w-12 h-12 bg-orange-100 rounded-full flex items-center justify-center text-2xl relative">
                            ✅
                            <span class="absolute -top-1 -right-1 w-5 h-5 bg-orange-600 text-white text-xs rounded-full flex items-center justify-center">0</span>
                        </div>
                        <span class="text-xs text-gray-700">배송완료</span>
                    </button>
                    <button class="flex flex-col items-center gap-2 p-3 rounded-xl hover:bg-gray-50 active:scale-95 transition">
                        <div class="w-12 h-12 bg-orange-100 rounded-full flex items-center justify-center text-2xl relative">
                            ⭐
                            <span class="absolute -top-1 -right-1 w-5 h-5 bg-orange-600 text-white text-xs rounded-full flex items-center justify-center">0</span>
                        </div>
                        <span class="text-xs text-gray-700">리뷰작성</span>
                    </button>
                </div>
            </section>

            <!-- 나의 쇼핑 -->
            <section class="bg-white px-4 py-5 mb-2">
                <h3 class="font-bold text-lg mb-3">나의 쇼핑</h3>
                <div class="space-y-1">
                    <button onclick="openCouponPage()" class="w-full flex items-center justify-between py-3 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-xl">🎫</span>
                            <span class="font-medium">쿠폰 & 포인트</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <span class="text-sm text-orange-600 font-semibold">2,500P</span>
                            <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                            </svg>
                        </div>
                    </button>
                    <button onclick="goToCart()" class="w-full flex items-center justify-between py-3 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-xl">🛒</span>
                            <span class="font-medium">장바구니</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <span id="cartCount" class="text-sm text-orange-600 font-semibold">0개</span>
                            <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                            </svg>
                        </div>
                    </button>
                    <button onclick="goToLikes()" class="w-full flex items-center justify-between py-3 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-xl">❤️</span>
                            <span class="font-medium">찜한 상품</span>
                        </div>
                        <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                        </svg>
                    </button>
                    <button onclick="alert('최근 본 상품 페이지 (준비 중)')" class="w-full flex items-center justify-between py-3 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-xl">👀</span>
                            <span class="font-medium">최근 본 상품</span>
                        </div>
                        <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                        </svg>
                    </button>
                    <button onclick="alert('팔로잉 페이지 (준비 중)')" class="w-full flex items-center justify-between py-3 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-xl">👥</span>
                            <span class="font-medium">팔로잉</span>
                        </div>
                        <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                        </svg>
                    </button>
                </div>
            </section>

            <!-- 혜택 -->
            <section class="bg-white px-4 py-5 mb-2">
                <h3 class="font-bold text-lg mb-3">혜택</h3>
                <div class="space-y-1">
                    <button onclick="alert('쿠폰함 (준비 중)')" class="w-full flex items-center justify-between py-3 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-xl">🎫</span>
                            <span class="font-medium">쿠폰함</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <span class="text-sm text-orange-600 font-semibold">0개</span>
                            <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                            </svg>
                        </div>
                    </button>
                    <button onclick="alert('포인트 (준비 중)')" class="w-full flex items-center justify-between py-3 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-xl">🪙</span>
                            <span class="font-medium">포인트</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <span class="text-sm text-orange-600 font-semibold">0P</span>
                            <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                            </svg>
                        </div>
                    </button>
                </div>
            </section>

            <!-- 설정 -->
            <section class="bg-white px-4 py-5 mb-2">
                <h3 class="font-bold text-lg mb-3">설정</h3>
                <div class="space-y-1">
                    <!-- 다크모드 토글 -->
                    <button onclick="toggleDarkModeUI()" class="w-full flex items-center justify-between py-3 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-xl">🌙</span>
                            <span class="font-medium">다크 모드</span>
                        </div>
                        <div class="relative inline-block w-12 h-6 transition duration-200 ease-in-out">
                            <input type="checkbox" id="darkModeToggle" class="sr-only" onchange="toggleDarkMode()">
                            <label for="darkModeToggle" class="block overflow-hidden h-6 rounded-full bg-gray-300 cursor-pointer dark-mode-label">
                                <span class="block h-6 w-6 rounded-full bg-white shadow transform transition-transform duration-200 ease-in-out dark-mode-slider"></span>
                            </label>
                        </div>
                    </button>
                    
                    <button onclick="alert('프로필 수정 (준비 중)')" class="w-full flex items-center justify-between py-3 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-xl">✏️</span>
                            <span class="font-medium">프로필 수정</span>
                        </div>
                        <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                        </svg>
                    </button>
                    <button onclick="alert('알림 설정 (준비 중)')" class="w-full flex items-center justify-between py-3 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-xl">🔔</span>
                            <span class="font-medium">알림 설정</span>
                        </div>
                        <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                        </svg>
                    </button>
                    <button onclick="alert('고객센터 (준비 중)')" class="w-full flex items-center justify-between py-3 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-xl">💬</span>
                            <span class="font-medium">고객센터</span>
                        </div>
                        <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                        </svg>
                    </button>
                    
                    <!-- 온보딩 다시 보기 -->
                    <button onclick="resetOnboarding()" class="w-full flex items-center justify-between py-3 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-xl">🎓</span>
                            <span class="font-medium">튜토리얼 다시 보기</span>
                        </div>
                        <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                        </svg>
                    </button>
                </div>
            </section>

            <!-- 로그아웃 -->
            <section class="px-4 py-5">
                <button onclick="logout()" class="w-full py-4 border-2 border-gray-300 text-gray-700 font-semibold rounded-xl hover:bg-gray-50 active:scale-[0.98] transition">
                    로그아웃
                </button>
            </section>

            <!-- 앱 정보 -->
            <section class="px-4 py-5 text-center text-sm text-gray-500">
                <p class="mb-1">ORANGO v1.0.0</p>
                <div class="flex items-center justify-center gap-3">
                    <button class="hover:text-gray-700">이용약관</button>
                    <span>|</span>
                    <button class="hover:text-gray-700">개인정보처리방침</button>
                </div>
            </section>
        </main>

        <!-- 하단 네비게이션 -->
        <nav class="fixed bottom-0 left-0 right-0 bg-white border-t z-20">
            <div class="max-w-2xl mx-auto px-4 py-3 flex justify-around items-center">
                <button onclick="goToFeed()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
                    </svg>
                    <span class="text-xs font-medium">피드</span>
                </button>
                <button onclick="goToExplorePage()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2V6zM14 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2V6zM4 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2v-2zM14 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2v-2z"></path>
                    </svg>
                    <span class="text-xs font-medium">탐색</span>
                </button>
                <button onclick="goToShowcasePage()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"></path>
                    </svg>
                    <span class="text-xs font-medium">쇼케이스</span>
                </button>
                <button class="flex flex-col items-center gap-1 text-orange-600">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
                    </svg>
                    <span class="text-xs font-medium">MY</span>
                </button>
            </div>
        </nav>
    </div>

    <!-- 🔍 검색 페이지 -->
    <div id="searchPage" class="page">
        <!-- 상단 검색 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-2xl mx-auto px-4 py-3 flex items-center gap-3">
                <button onclick="closeSearch()" class="p-1 -ml-1">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                <div class="flex-1 relative">
                    <input 
                        type="text" 
                        id="searchInput" 
                        placeholder="상품, 판매자 검색" 
                        class="w-full pl-10 pr-4 py-2.5 bg-gray-100 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500"
                        onkeyup="handleSearch(event)"
                    >
                    <svg class="w-5 h-5 text-gray-400 absolute left-3 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
                    </svg>
                </div>
            </div>
        </header>

        <main class="max-w-2xl mx-auto pb-20">
            <!-- 최근 검색어 -->
            <section id="recentSearchSection" class="px-4 py-5">
                <div class="flex items-center justify-between mb-3">
                    <h3 class="font-bold text-sm text-gray-900">최근 검색어</h3>
                    <button onclick="clearRecentSearch()" class="text-xs text-gray-500">전체 삭제</button>
                </div>
                <div id="recentSearchList" class="flex flex-wrap gap-2">
                    <button class="px-4 py-2 bg-gray-100 rounded-full text-sm hover:bg-gray-200 transition">반지</button>
                    <button class="px-4 py-2 bg-gray-100 rounded-full text-sm hover:bg-gray-200 transition">립밤</button>
                    <button class="px-4 py-2 bg-gray-100 rounded-full text-sm hover:bg-gray-200 transition">목걸이</button>
                </div>
            </section>

            <!-- 인기 검색어 -->
            <section class="px-4 py-5 bg-white">
                <h3 class="font-bold text-sm text-gray-900 mb-3">인기 검색어</h3>
                <div class="space-y-3">
                    <button onclick="searchKeyword('실버 반지')" class="w-full flex items-center justify-between py-2 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-orange-600 font-bold text-sm w-5">1</span>
                            <span class="font-medium">실버 반지</span>
                        </div>
                        <span class="text-xs text-green-600">🔥</span>
                    </button>
                    <button onclick="searchKeyword('수제 립밤')" class="w-full flex items-center justify-between py-2 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-orange-600 font-bold text-sm w-5">2</span>
                            <span class="font-medium">수제 립밤</span>
                        </div>
                        <span class="text-xs text-green-600">🔥</span>
                    </button>
                    <button onclick="searchKeyword('진주 목걸이')" class="w-full flex items-center justify-between py-2 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-orange-600 font-bold text-sm w-5">3</span>
                            <span class="font-medium">진주 목걸이</span>
                        </div>
                        <span class="text-xs text-gray-400">-</span>
                    </button>
                    <button onclick="searchKeyword('오버핏 티셔츠')" class="w-full flex items-center justify-between py-2 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-gray-600 font-bold text-sm w-5">4</span>
                            <span class="font-medium">오버핏 티셔츠</span>
                        </div>
                        <span class="text-xs text-gray-400">-</span>
                    </button>
                    <button onclick="searchKeyword('골드 귀걸이')" class="w-full flex items-center justify-between py-2 hover:bg-gray-50 rounded-lg px-2 transition">
                        <div class="flex items-center gap-3">
                            <span class="text-gray-600 font-bold text-sm w-5">5</span>
                            <span class="font-medium">골드 귀걸이</span>
                        </div>
                        <span class="text-xs text-red-500">▲</span>
                    </button>
                </div>
            </section>

            <!-- 검색 결과 (검색 후 표시) -->
            <section id="searchResultSection" class="hidden px-4 py-5">
                <div class="flex items-center justify-between mb-4">
                    <h3 class="font-bold text-lg">검색 결과</h3>
                    <p id="searchResultCount" class="text-sm text-gray-500"></p>
                </div>
                <div id="searchResultList" class="grid grid-cols-2 gap-4">
                    <!-- 검색 결과 동적 생성 -->
                </div>
            </section>
        </main>

        <!-- 하단 네비게이션 -->
        <nav class="fixed bottom-0 left-0 right-0 bg-white border-t z-20">
            <div class="max-w-2xl mx-auto px-4 py-3 flex justify-around items-center">
                <button onclick="goToFeed()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
                    </svg>
                    <span class="text-xs font-medium">피드</span>
                </button>
                <button onclick="goToExplorePage()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2V6zM14 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2V6zM4 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2v-2zM14 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2v-2z"></path>
                    </svg>
                    <span class="text-xs font-medium">탐색</span>
                </button>
                <button onclick="goToShowcasePage()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"></path>
                    </svg>
                    <span class="text-xs font-medium">쇼케이스</span>
                </button>
                <button onclick="goToMyPage()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
                    </svg>
                    <span class="text-xs font-medium">MY</span>
                </button>
            </div>
        </nav>
    </div>

    <!-- 🌐 탐색 페이지 -->
    <div id="explorePage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-2xl mx-auto px-4 py-3 flex items-center justify-between">
                <h2 class="text-xl font-bold">탐색</h2>
                <button onclick="goToSearchPage()" class="p-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
                    </svg>
                </button>
            </div>
        </header>

        <main class="max-w-2xl mx-auto pb-20">
            <!-- 카테고리 그리드 -->
            <section class="px-4 py-5">
                <h3 class="font-bold text-lg mb-4">카테고리</h3>
                <div class="grid grid-cols-3 gap-4">
                    <button onclick="exploreCategoryFilter('fashion')" class="flex flex-col items-center gap-3 p-4 bg-white rounded-xl hover:shadow-md active:scale-95 transition">
                        <div class="w-16 h-16 bg-gradient-to-br from-blue-100 to-blue-200 rounded-2xl flex items-center justify-center text-3xl">
                            👕
                        </div>
                        <span class="font-semibold text-sm">패션</span>
                    </button>
                    <button onclick="exploreCategoryFilter('beauty')" class="flex flex-col items-center gap-3 p-4 bg-white rounded-xl hover:shadow-md active:scale-95 transition">
                        <div class="w-16 h-16 bg-gradient-to-br from-pink-100 to-pink-200 rounded-2xl flex items-center justify-center text-3xl">
                            💄
                        </div>
                        <span class="font-semibold text-sm">뷰티</span>
                    </button>
                    <button onclick="exploreCategoryFilter('accessory')" class="flex flex-col items-center gap-3 p-4 bg-white rounded-xl hover:shadow-md active:scale-95 transition">
                        <div class="w-16 h-16 bg-gradient-to-br from-purple-100 to-purple-200 rounded-2xl flex items-center justify-center text-3xl">
                            💍
                        </div>
                        <span class="font-semibold text-sm">액세서리</span>
                    </button>
                    <button onclick="exploreCategoryFilter('food')" class="flex flex-col items-center gap-3 p-4 bg-white rounded-xl hover:shadow-md active:scale-95 transition">
                        <div class="w-16 h-16 bg-gradient-to-br from-orange-100 to-orange-200 rounded-2xl flex items-center justify-center text-3xl">
                            🍰
                        </div>
                        <span class="font-semibold text-sm">푸드</span>
                    </button>
                    <button onclick="exploreCategoryFilter('handmade')" class="flex flex-col items-center gap-3 p-4 bg-white rounded-xl hover:shadow-md active:scale-95 transition">
                        <div class="w-16 h-16 bg-gradient-to-br from-yellow-100 to-yellow-200 rounded-2xl flex items-center justify-center text-3xl">
                            ✂️
                        </div>
                        <span class="font-semibold text-sm">핸드메이드</span>
                    </button>
                    <button onclick="exploreCategoryFilter('vintage')" class="flex flex-col items-center gap-3 p-4 bg-white rounded-xl hover:shadow-md active:scale-95 transition">
                        <div class="w-16 h-16 bg-gradient-to-br from-amber-100 to-amber-200 rounded-2xl flex items-center justify-center text-3xl">
                            📻
                        </div>
                        <span class="font-semibold text-sm">빈티지</span>
                    </button>
                    <button onclick="exploreCategoryFilter('wellness')" class="flex flex-col items-center gap-3 p-4 bg-white rounded-xl hover:shadow-md active:scale-95 transition">
                        <div class="w-16 h-16 bg-gradient-to-br from-green-100 to-green-200 rounded-2xl flex items-center justify-center text-3xl">
                            🧘
                        </div>
                        <span class="font-semibold text-sm">웰니스</span>
                    </button>
                    <button onclick="exploreCategoryFilter('home')" class="flex flex-col items-center gap-3 p-4 bg-white rounded-xl hover:shadow-md active:scale-95 transition">
                        <div class="w-16 h-16 bg-gradient-to-br from-teal-100 to-teal-200 rounded-2xl flex items-center justify-center text-3xl">
                            🏠
                        </div>
                        <span class="font-semibold text-sm">홈데코</span>
                    </button>
                    <button onclick="exploreCategoryFilter('pet')" class="flex flex-col items-center gap-3 p-4 bg-white rounded-xl hover:shadow-md active:scale-95 transition">
                        <div class="w-16 h-16 bg-gradient-to-br from-rose-100 to-rose-200 rounded-2xl flex items-center justify-center text-3xl">
                            🐕
                        </div>
                        <span class="font-semibold text-sm">반려동물</span>
                    </button>
                </div>
            </section>

            <!-- 인기 판매자 -->
            <section class="px-4 py-5 bg-white mt-2">
                <h3 class="font-bold text-lg mb-4">인기 판매자</h3>
                <div class="space-y-3">
                    <button onclick="goToSellerPage('minzi_shop')" class="w-full flex items-center gap-3 p-3 hover:bg-gray-50 rounded-xl transition">
                        <div class="w-14 h-14 rounded-full bg-gradient-to-br from-pink-500 to-purple-600 flex items-center justify-center text-2xl flex-shrink-0">
                            💍
                        </div>
                        <div class="flex-1 text-left">
                            <p class="font-semibold">민지의 액세서리</p>
                            <p class="text-sm text-gray-500">@minzi_shop</p>
                        </div>
                        <button class="px-4 py-1.5 text-sm font-semibold text-orange-600 border border-orange-600 rounded-lg">
                            팔로우
                        </button>
                    </button>
                    <button onclick="goToSellerPage('beauty_jane')" class="w-full flex items-center gap-3 p-3 hover:bg-gray-50 rounded-xl transition">
                        <div class="w-14 h-14 rounded-full bg-gradient-to-br from-yellow-500 to-orange-600 flex items-center justify-center text-2xl flex-shrink-0">
                            🧴
                        </div>
                        <div class="flex-1 text-left">
                            <p class="font-semibold">제인의 뷰티</p>
                            <p class="text-sm text-gray-500">@beauty_jane</p>
                        </div>
                        <button class="px-4 py-1.5 text-sm font-semibold text-orange-600 border border-orange-600 rounded-lg">
                            팔로우
                        </button>
                    </button>
                    <button onclick="goToSellerPage('pearl_necklace')" class="w-full flex items-center gap-3 p-3 hover:bg-gray-50 rounded-xl transition">
                        <div class="w-14 h-14 rounded-full bg-gradient-to-br from-blue-500 to-indigo-600 flex items-center justify-center text-2xl flex-shrink-0">
                            📿
                        </div>
                        <div class="flex-1 text-left">
                            <p class="font-semibold">진주 목걸이 공방</p>
                            <p class="text-sm text-gray-500">@pearl_necklace</p>
                        </div>
                        <button class="px-4 py-1.5 text-sm font-semibold text-orange-600 border border-orange-600 rounded-lg">
                            팔로우
                        </button>
                    </button>
                </div>
            </section>

            <!-- 추천 해시태그 -->
            <section class="px-4 py-5">
                <h3 class="font-bold text-lg mb-4">인기 해시태그</h3>
                <div class="flex flex-wrap gap-2">
                    <button onclick="searchKeyword('#반지')" class="px-4 py-2 bg-orange-100 text-orange-700 rounded-full text-sm font-semibold hover:bg-orange-200 transition">#반지</button>
                    <button onclick="searchKeyword('#실버')" class="px-4 py-2 bg-orange-100 text-orange-700 rounded-full text-sm font-semibold hover:bg-orange-200 transition">#실버</button>
                    <button onclick="searchKeyword('#립밤')" class="px-4 py-2 bg-orange-100 text-orange-700 rounded-full text-sm font-semibold hover:bg-orange-200 transition">#립밤</button>
                    <button onclick="searchKeyword('#수제')" class="px-4 py-2 bg-orange-100 text-orange-700 rounded-full text-sm font-semibold hover:bg-orange-200 transition">#수제</button>
                    <button onclick="searchKeyword('#데일리')" class="px-4 py-2 bg-orange-100 text-orange-700 rounded-full text-sm font-semibold hover:bg-orange-200 transition">#데일리</button>
                    <button onclick="searchKeyword('#목걸이')" class="px-4 py-2 bg-orange-100 text-orange-700 rounded-full text-sm font-semibold hover:bg-orange-200 transition">#목걸이</button>
                    <button onclick="searchKeyword('#진주')" class="px-4 py-2 bg-orange-100 text-orange-700 rounded-full text-sm font-semibold hover:bg-orange-200 transition">#진주</button>
                    <button onclick="searchKeyword('#핸드메이드')" class="px-4 py-2 bg-orange-100 text-orange-700 rounded-full text-sm font-semibold hover:bg-orange-200 transition">#핸드메이드</button>
                </div>
            </section>
        </main>

        <!-- 하단 네비게이션 -->
        <nav class="fixed bottom-0 left-0 right-0 bg-white border-t z-20">
            <div class="max-w-2xl mx-auto px-4 py-3 flex justify-around items-center">
                <button onclick="goToFeed()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
                    </svg>
                    <span class="text-xs font-medium">피드</span>
                </button>
                <button class="flex flex-col items-center gap-1 text-orange-600">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M4 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2V6zM14 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2V6zM4 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2v-2zM14 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2v-2z"></path>
                    </svg>
                    <span class="text-xs font-medium">탐색</span>
                </button>
                <button onclick="goToShowcasePage()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"></path>
                    </svg>
                    <span class="text-xs font-medium">쇼케이스</span>
                </button>
                <button onclick="goToMyPage()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
                    </svg>
                    <span class="text-xs font-medium">MY</span>
                </button>
            </div>
        </nav>
    </div>

    <!-- 🎬 쇼케이스 페이지 -->
    <div id="showcasePage" class="page">
        <!-- 상단 헤더 (반투명) -->
        <header class="absolute top-0 left-0 right-0 z-30 bg-gradient-to-b from-black/50 to-transparent">
            <div class="max-w-2xl mx-auto px-4 py-3">
                <h2 class="text-xl font-bold text-center text-white">쇼케이스</h2>
            </div>
        </header>

        <!-- 스와이프 가능한 비디오 컨테이너 -->
        <main id="showcaseContainer" class="max-w-2xl mx-auto bg-black h-screen overflow-hidden">
            <!-- 비디오들이 동적으로 생성됨 -->
        </main>

        <!-- 하단 네비게이션 -->
        <nav class="fixed bottom-0 left-0 right-0 bg-white border-t z-20">
            <div class="max-w-2xl mx-auto px-4 py-3 flex justify-around items-center">
                <button onclick="goToFeed()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
                    </svg>
                    <span class="text-xs font-medium">피드</span>
                </button>
                <button onclick="goToExplorePage()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2V6zM14 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2V6zM4 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2v-2zM14 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2v-2z"></path>
                    </svg>
                    <span class="text-xs font-medium">탐색</span>
                </button>
                <button class="flex flex-col items-center gap-1 text-orange-600">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M19.615 3.184c-3.604-.246-11.631-.245-15.23 0-3.897.266-4.356 2.62-4.385 8.816.029 6.185.484 8.549 4.385 8.816 3.6.245 11.626.246 15.23 0 3.897-.266 4.356-2.62 4.385-8.816-.029-6.185-.484-8.549-4.385-8.816zm-10.615 12.816v-8l8 3.993-8 4.007z"></path>
                    </svg>
                    <span class="text-xs font-medium">쇼케이스</span>
                </button>
                <button onclick="goToMyPage()" class="flex flex-col items-center gap-1 text-gray-400">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
                    </svg>
                    <span class="text-xs font-medium">MY</span>
                </button>
            </div>
        </nav>
    </div>

    <!-- 🛒 장바구니 페이지 -->
    <div id="cartPage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
                <button onclick="closeCart()" class="p-2 -ml-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                <h2 class="text-lg font-bold">장바구니</h2>
                <div class="w-10"></div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 pb-32">
            <!-- 장바구니 목록 -->
            <section id="cartItems" class="py-4">
                <!-- 동적으로 생성 -->
            </section>

            <!-- 빈 장바구니 -->
            <div id="emptyCart" class="hidden py-20 text-center">
                <div class="text-6xl mb-4">🛒</div>
                <p class="text-lg font-semibold text-gray-700 mb-2">장바구니가 비어있어요</p>
                <p class="text-sm text-gray-500 mb-6">마음에 드는 상품을 담아보세요!</p>
                <button onclick="goToFeed()" class="px-6 py-3 bg-orange-600 text-white font-semibold rounded-xl hover:bg-orange-700 transition">
                    쇼핑 계속하기
                </button>
            </div>
        </main>

        <!-- 하단 고정 주문 요약 -->
        <footer id="cartFooter" class="hidden fixed bottom-0 left-0 right-0 bg-white border-t p-4 z-10">
            <div class="max-w-4xl mx-auto">
                <div class="flex items-center justify-between mb-3">
                    <span class="text-gray-600">총 상품 금액</span>
                    <span id="cartTotalAmount" class="text-xl font-bold text-gray-900">0원</span>
                </div>
                <button onclick="checkoutFromCart()" class="w-full py-4 bg-gradient-to-r from-orange-500 to-orange-600 text-white font-bold rounded-xl hover:from-orange-600 hover:to-orange-700 active:scale-[0.98] transition shadow-lg">
                    주문하기
                </button>
            </div>
        </footer>
    </div>

    <!-- ❤️ 찜 목록 페이지 -->
    <div id="likesPage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
                <button onclick="closeLikes()" class="p-2 -ml-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                <h2 class="text-lg font-bold">찜한 상품</h2>
                <div class="w-10"></div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 pb-20">
            <!-- 찜 알림 설정 -->
            <section class="py-4">
                <div class="bg-gradient-to-r from-pink-50 to-purple-50 border border-pink-200 rounded-2xl p-5 mb-4">
                    <h3 class="font-bold mb-3 flex items-center gap-2">
                        <span>🔔</span>
                        <span>알림 받기</span>
                    </h3>
                    <div class="space-y-2">
                        <label class="flex items-center gap-3 cursor-pointer">
                            <input type="checkbox" class="w-5 h-5 text-orange-600 rounded" checked>
                            <div class="flex-1">
                                <p class="text-sm font-semibold text-gray-900">가격 인하 알림</p>
                                <p class="text-xs text-gray-500">찜한 상품 가격이 떨어지면 알려드려요</p>
                            </div>
                        </label>
                        <label class="flex items-center gap-3 cursor-pointer">
                            <input type="checkbox" class="w-5 h-5 text-orange-600 rounded" checked>
                            <div class="flex-1">
                                <p class="text-sm font-semibold text-gray-900">재입고 알림</p>
                                <p class="text-xs text-gray-500">품절 상품이 재입고되면 알려드려요</p>
                            </div>
                        </label>
                    </div>
                </div>

                <!-- 인기 상품 -->
                <div class="bg-orange-50 border border-orange-200 rounded-2xl p-5 mb-4">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="font-bold flex items-center gap-2">
                            <span>🔥</span>
                            <span>찜한 상품 중 가장 인기있는 상품</span>
                        </h3>
                    </div>
                    <div class="flex items-center gap-3 bg-white rounded-xl p-3 cursor-pointer hover:shadow-md transition" onclick="alert('상품 상세로 이동')">
                        <div class="w-16 h-16 rounded-lg bg-gradient-to-br from-stone-200 to-neutral-300 flex items-center justify-center text-2xl flex-shrink-0">
                            🛋️
                        </div>
                        <div class="flex-1">
                            <p class="font-semibold text-sm mb-1">모던 패브릭 소파</p>
                            <p class="text-xs text-gray-500 mb-2">👀 오늘 32명이 함께 봤어요</p>
                            <p class="font-bold text-orange-600">389,000원</p>
                        </div>
                        <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                        </svg>
                    </div>
                </div>
            </section>

            <!-- 찜 목록 -->
            <section id="likesList" class="py-4 grid grid-cols-2 gap-4">
                <!-- 동적으로 생성 -->
            </section>

            <!-- 빈 찜 목록 -->
            <div id="emptyLikes" class="hidden py-20 text-center">
                <div class="text-6xl mb-4">❤️</div>
                <p class="text-lg font-semibold text-gray-700 mb-2">찜한 상품이 없어요</p>
                <p class="text-sm text-gray-500 mb-6">마음에 드는 상품에 하트를 눌러보세요!</p>
                <button onclick="goToFeed()" class="px-6 py-3 bg-orange-600 text-white font-semibold rounded-xl hover:bg-orange-700 transition">
                    쇼핑하러 가기
                </button>
            </div>
        </main>
    </div>

    <!-- 🎨 판매자 대시보드 -->
    <div id="sellerDashboard" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-gradient-to-r from-orange-500 to-orange-600 sticky top-0 z-20">
            <div class="max-w-6xl mx-auto px-4 py-4">
                <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                        <div class="text-3xl">🎨</div>
                        <div>
                            <h1 class="text-white text-xl font-bold">판매자 센터</h1>
                            <p class="text-orange-100 text-xs">내 브랜드를 성장시키세요</p>
                        </div>
                    </div>
                    <button onclick="logoutSeller()" class="text-white hover:text-orange-100 transition">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"></path>
                        </svg>
                    </button>
                </div>
            </div>
        </header>

        <main class="max-w-6xl mx-auto px-4 pb-20">
            <!-- 브랜드 스냅샷 -->
            <section class="py-6">
                <div class="bg-white rounded-2xl shadow-lg overflow-hidden">
                    <!-- 브랜드 헤더 -->
                    <div class="bg-gradient-to-br from-pink-500 to-purple-600 p-6 text-white">
                        <div class="flex items-start justify-between mb-4">
                            <div class="flex items-center gap-4">
                                <div class="w-20 h-20 rounded-2xl bg-white/20 backdrop-blur-sm flex items-center justify-center text-4xl">
                                    💍
                                </div>
                                <div>
                                    <h2 class="text-2xl font-bold mb-1">민지의 액세서리</h2>
                                    <p class="text-sm text-white/80">@minzi_shop</p>
                                </div>
                            </div>
                            <button onclick="openBrandSettings()" class="px-4 py-2 bg-white/20 backdrop-blur-sm rounded-lg text-sm font-semibold hover:bg-white/30 transition">
                                브랜드 편집
                            </button>
                        </div>
                        
                        <!-- 주요 지표 -->
                        <div class="grid grid-cols-4 gap-4">
                            <div class="bg-white/10 backdrop-blur-sm rounded-xl p-4 text-center">
                                <p class="text-3xl font-bold">1,234</p>
                                <p class="text-xs text-white/80 mt-1">팔로워</p>
                                <p class="text-xs text-green-300 mt-1">↑ 12%</p>
                            </div>
                            <div class="bg-white/10 backdrop-blur-sm rounded-xl p-4 text-center">
                                <p class="text-3xl font-bold">5.6k</p>
                                <p class="text-xs text-white/80 mt-1">조회수</p>
                                <p class="text-xs text-green-300 mt-1">↑ 23%</p>
                            </div>
                            <div class="bg-white/10 backdrop-blur-sm rounded-xl p-4 text-center">
                                <p class="text-3xl font-bold">892</p>
                                <p class="text-xs text-white/80 mt-1">좋아요</p>
                                <p class="text-xs text-green-300 mt-1">↑ 8%</p>
                            </div>
                            <div class="bg-white/10 backdrop-blur-sm rounded-xl p-4 text-center">
                                <p class="text-3xl font-bold">4.2</p>
                                <p class="text-xs text-white/80 mt-1">평점</p>
                                <p class="text-xs text-white/60 mt-1">89개 리뷰</p>
                            </div>
                        </div>
                    </div>

                    <!-- 빠른 액션 -->
                    <div class="p-6 grid grid-cols-4 gap-4">
                        <button onclick="openShowcaseManager()" class="flex flex-col items-center gap-2 p-4 rounded-xl hover:bg-gray-50 transition group">
                            <div class="w-12 h-12 bg-gradient-to-br from-orange-400 to-orange-500 rounded-xl flex items-center justify-center text-white text-2xl group-hover:scale-110 transition">
                                🎬
                            </div>
                            <span class="text-sm font-semibold">쇼케이스</span>
                        </button>
                        <button onclick="openProductManager()" class="flex flex-col items-center gap-2 p-4 rounded-xl hover:bg-gray-50 transition group">
                            <div class="w-12 h-12 bg-gradient-to-br from-blue-400 to-blue-500 rounded-xl flex items-center justify-center text-white text-2xl group-hover:scale-110 transition">
                                📦
                            </div>
                            <span class="text-sm font-semibold">상품 관리</span>
                        </button>
                        <button onclick="openOrderManager()" class="flex flex-col items-center gap-2 p-4 rounded-xl hover:bg-gray-50 transition group">
                            <div class="w-12 h-12 bg-gradient-to-br from-green-400 to-green-500 rounded-xl flex items-center justify-center text-white text-2xl group-hover:scale-110 transition">
                                🛒
                            </div>
                            <span class="text-sm font-semibold">주문 처리</span>
                        </button>
                        <button onclick="openCustomerManager()" class="flex flex-col items-center gap-2 p-4 rounded-xl hover:bg-gray-50 transition group">
                            <div class="w-12 h-12 bg-gradient-to-br from-purple-400 to-purple-500 rounded-xl flex items-center justify-center text-white text-2xl group-hover:scale-110 transition">
                                👥
                            </div>
                            <span class="text-sm font-semibold">고객 관계</span>
                        </button>
                    </div>
                </div>
            </section>

            <!-- 쇼케이스 성과 -->
            <section class="py-6">
                <div class="flex items-center justify-between mb-4">
                    <h3 class="text-xl font-bold">쇼케이스 성과</h3>
                    <button onclick="openShowcaseManager()" class="text-sm text-orange-600 font-semibold">전체보기 →</button>
                </div>
                <div class="bg-white rounded-2xl shadow-lg p-6">
                    <div class="grid grid-cols-3 gap-6">
                        <div>
                            <p class="text-sm text-gray-500 mb-2">총 조회수</p>
                            <p class="text-3xl font-bold text-gray-900 mb-1">5,643</p>
                            <div class="flex items-center gap-2">
                                <div class="flex-1 bg-gray-200 rounded-full h-2 overflow-hidden">
                                    <div class="bg-gradient-to-r from-orange-400 to-orange-500 h-full" style="width: 78%"></div>
                                </div>
                                <span class="text-xs text-green-600 font-semibold">+23%</span>
                            </div>
                        </div>
                        <div>
                            <p class="text-sm text-gray-500 mb-2">완주율</p>
                            <p class="text-3xl font-bold text-gray-900 mb-1">67%</p>
                            <div class="flex items-center gap-2">
                                <div class="flex-1 bg-gray-200 rounded-full h-2 overflow-hidden">
                                    <div class="bg-gradient-to-r from-blue-400 to-blue-500 h-full" style="width: 67%"></div>
                                </div>
                                <span class="text-xs text-green-600 font-semibold">+5%</span>
                            </div>
                        </div>
                        <div>
                            <p class="text-sm text-gray-500 mb-2">전환율</p>
                            <p class="text-3xl font-bold text-gray-900 mb-1">12.3%</p>
                            <div class="flex items-center gap-2">
                                <div class="flex-1 bg-gray-200 rounded-full h-2 overflow-hidden">
                                    <div class="bg-gradient-to-r from-green-400 to-green-500 h-full" style="width: 12%"></div>
                                </div>
                                <span class="text-xs text-green-600 font-semibold">+2%</span>
                            </div>
                        </div>
                    </div>

                    <!-- 최근 쇼케이스 -->
                    <div class="mt-6 pt-6 border-t">
                        <p class="text-sm font-semibold mb-4">최근 쇼케이스</p>
                        <div class="grid grid-cols-3 gap-4">
                            <div class="relative aspect-[9/16] rounded-xl overflow-hidden group cursor-pointer">
                                <div class="absolute inset-0 bg-gradient-to-br from-pink-500 to-purple-600 flex items-center justify-center">
                                    <div class="text-6xl">💍</div>
                                </div>
                                <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition flex items-center justify-center">
                                    <svg class="w-12 h-12 text-white" fill="currentColor" viewBox="0 0 20 20">
                                        <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd"></path>
                                    </svg>
                                </div>
                                <div class="absolute bottom-2 left-2 right-2">
                                    <p class="text-white text-xs font-semibold mb-1">브랜드 소개</p>
                                    <p class="text-white/80 text-xs">조회 2.3k</p>
                                </div>
                            </div>
                            <div class="border-2 border-dashed border-gray-300 rounded-xl aspect-[9/16] flex flex-col items-center justify-center gap-2 hover:border-orange-500 hover:bg-orange-50 cursor-pointer transition">
                                <svg class="w-12 h-12 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path>
                                </svg>
                                <p class="text-sm font-semibold text-gray-600">쇼케이스 추가</p>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 브랜드 성장 & 매출 -->
            <section class="grid grid-cols-2 gap-6 py-6">
                <!-- 브랜드 성장 -->
                <div class="bg-white rounded-2xl shadow-lg p-6">
                    <h3 class="text-lg font-bold mb-4">브랜드 성장</h3>
                    <div class="space-y-4">
                        <div>
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-sm text-gray-600">팔로워 증가</span>
                                <span class="text-sm font-bold text-green-600">+156 (이번 주)</span>
                            </div>
                            <div class="bg-gray-100 rounded-full h-2 overflow-hidden">
                                <div class="bg-gradient-to-r from-purple-400 to-purple-500 h-full" style="width: 65%"></div>
                            </div>
                        </div>
                        <div>
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-sm text-gray-600">좋아요</span>
                                <span class="text-sm font-bold text-green-600">+892</span>
                            </div>
                            <div class="bg-gray-100 rounded-full h-2 overflow-hidden">
                                <div class="bg-gradient-to-r from-pink-400 to-pink-500 h-full" style="width: 78%"></div>
                            </div>
                        </div>
                        <div>
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-sm text-gray-600">댓글/반응</span>
                                <span class="text-sm font-bold text-green-600">+234</span>
                            </div>
                            <div class="bg-gray-100 rounded-full h-2 overflow-hidden">
                                <div class="bg-gradient-to-r from-blue-400 to-blue-500 h-full" style="width: 45%"></div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 매출 현황 -->
                <div class="bg-white rounded-2xl shadow-lg p-6">
                    <h3 class="text-lg font-bold mb-4">매출 현황</h3>
                    <div class="space-y-4">
                        <div>
                            <p class="text-sm text-gray-600 mb-1">이번 달 매출</p>
                            <p class="text-3xl font-bold text-gray-900">₩2,450,000</p>
                            <p class="text-sm text-green-600 font-semibold mt-1">↑ 18% vs 지난달</p>
                        </div>
                        <div class="grid grid-cols-2 gap-4 pt-4 border-t">
                            <div>
                                <p class="text-sm text-gray-600 mb-1">주문 건수</p>
                                <p class="text-xl font-bold text-gray-900">89건</p>
                            </div>
                            <div>
                                <p class="text-sm text-gray-600 mb-1">평균 객단가</p>
                                <p class="text-xl font-bold text-gray-900">₩27,528</p>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 최근 활동 -->
            <section class="py-6">
                <h3 class="text-xl font-bold mb-4">최근 활동</h3>
                <div class="bg-white rounded-2xl shadow-lg divide-y">
                    <div class="p-4 hover:bg-gray-50 transition">
                        <div class="flex items-start gap-3">
                            <div class="w-10 h-10 rounded-full bg-pink-100 flex items-center justify-center flex-shrink-0">
                                <span class="text-xl">❤️</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-semibold text-sm mb-1">새로운 좋아요 12개</p>
                                <p class="text-xs text-gray-500">실버 반지 세트 상품이 인기있어요!</p>
                                <p class="text-xs text-gray-400 mt-1">3분 전</p>
                            </div>
                        </div>
                    </div>
                    <div class="p-4 hover:bg-gray-50 transition">
                        <div class="flex items-start gap-3">
                            <div class="w-10 h-10 rounded-full bg-purple-100 flex items-center justify-center flex-shrink-0">
                                <span class="text-xl">👤</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-semibold text-sm mb-1">새로운 팔로워 5명</p>
                                <p class="text-xs text-gray-500">브랜드가 성장하고 있어요!</p>
                                <p class="text-xs text-gray-400 mt-1">1시간 전</p>
                            </div>
                        </div>
                    </div>
                    <div class="p-4 hover:bg-gray-50 transition">
                        <div class="flex items-start gap-3">
                            <div class="w-10 h-10 rounded-full bg-green-100 flex items-center justify-center flex-shrink-0">
                                <span class="text-xl">💬</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-semibold text-sm mb-1">새 댓글 3개</p>
                                <p class="text-xs text-gray-500">"디자인이 정말 예뻐요!"</p>
                                <p class="text-xs text-gray-400 mt-1">2시간 전</p>
                            </div>
                        </div>
                    </div>
                </div>
            </section>
        </main>
    </div>

    <!-- 🎨 브랜드 홈페이지 빌더 -->
    <div id="brandBuilder" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-30 border-b shadow-sm">
            <div class="px-4 py-3 flex items-center justify-between">
                <div class="flex items-center gap-3">
                    <button onclick="closeBrandBuilder()" class="p-2 hover:bg-gray-100 rounded-lg">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                        </svg>
                    </button>
                    <div>
                        <h2 class="font-bold text-lg">브랜드 홈 꾸미기</h2>
                        <p class="text-xs text-gray-500">나만의 브랜드 페이지를 만들어보세요</p>
                    </div>
                </div>
                <div class="flex items-center gap-2">
                    <button onclick="previewBrandPage()" class="px-4 py-2 border border-gray-300 rounded-lg text-sm font-semibold hover:bg-gray-50">
                        미리보기
                    </button>
                    <button onclick="saveBrandPage()" class="px-4 py-2 bg-orange-600 text-white rounded-lg text-sm font-semibold hover:bg-orange-700">
                        저장
                    </button>
                </div>
            </div>
        </header>

        <div class="flex h-screen">
            <!-- 좌측: 편집 패널 -->
            <aside class="w-80 bg-white border-r overflow-y-auto pb-20">
                <!-- 템플릿 선택 -->
                <section class="p-4 border-b">
                    <h3 class="font-bold mb-3 flex items-center gap-2">
                        <span>📐</span>
                        <span>템플릿</span>
                    </h3>
                    <div class="grid grid-cols-2 gap-2">
                        <button onclick="selectTemplate('minimal')" class="template-btn p-3 border-2 rounded-lg hover:border-orange-500 transition" data-template="minimal">
                            <div class="aspect-video bg-gray-100 rounded mb-2 flex items-center justify-center text-2xl">🎨</div>
                            <p class="text-xs font-semibold text-center">미니멀</p>
                        </button>
                        <button onclick="selectTemplate('luxury')" class="template-btn p-3 border-2 rounded-lg hover:border-orange-500 transition" data-template="luxury">
                            <div class="aspect-video bg-gradient-to-br from-amber-100 to-amber-200 rounded mb-2 flex items-center justify-center text-2xl">💎</div>
                            <p class="text-xs font-semibold text-center">럭셔리</p>
                        </button>
                        <button onclick="selectTemplate('colorful')" class="template-btn p-3 border-2 rounded-lg hover:border-orange-500 transition" data-template="colorful">
                            <div class="aspect-video bg-gradient-to-br from-pink-200 via-purple-200 to-blue-200 rounded mb-2 flex items-center justify-center text-2xl">🌈</div>
                            <p class="text-xs font-semibold text-center">컬러풀</p>
                        </button>
                        <button onclick="selectTemplate('dark')" class="template-btn p-3 border-2 rounded-lg hover:border-orange-500 transition" data-template="dark">
                            <div class="aspect-video bg-gray-900 rounded mb-2 flex items-center justify-center text-2xl">🖤</div>
                            <p class="text-xs font-semibold text-center">다크</p>
                        </button>
                    </div>
                </section>

                <!-- 컬러 테마 -->
                <section class="p-4 border-b">
                    <h3 class="font-bold mb-3 flex items-center gap-2">
                        <span>🎨</span>
                        <span>컬러 테마</span>
                    </h3>
                    <div class="grid grid-cols-4 gap-2">
                        <button onclick="selectColor('pink')" class="w-12 h-12 rounded-lg bg-gradient-to-br from-pink-400 to-pink-600 hover:scale-110 transition"></button>
                        <button onclick="selectColor('purple')" class="w-12 h-12 rounded-lg bg-gradient-to-br from-purple-400 to-purple-600 hover:scale-110 transition"></button>
                        <button onclick="selectColor('blue')" class="w-12 h-12 rounded-lg bg-gradient-to-br from-blue-400 to-blue-600 hover:scale-110 transition"></button>
                        <button onclick="selectColor('green')" class="w-12 h-12 rounded-lg bg-gradient-to-br from-green-400 to-green-600 hover:scale-110 transition"></button>
                        <button onclick="selectColor('orange')" class="w-12 h-12 rounded-lg bg-gradient-to-br from-orange-400 to-orange-600 hover:scale-110 transition"></button>
                        <button onclick="selectColor('red')" class="w-12 h-12 rounded-lg bg-gradient-to-br from-red-400 to-red-600 hover:scale-110 transition"></button>
                        <button onclick="selectColor('gray')" class="w-12 h-12 rounded-lg bg-gradient-to-br from-gray-400 to-gray-600 hover:scale-110 transition"></button>
                        <button onclick="selectColor('black')" class="w-12 h-12 rounded-lg bg-gradient-to-br from-gray-800 to-black hover:scale-110 transition"></button>
                    </div>
                </section>

                <!-- 폰트 선택 -->
                <section class="p-4 border-b">
                    <h3 class="font-bold mb-3 flex items-center gap-2">
                        <span>✏️</span>
                        <span>폰트</span>
                    </h3>
                    <div class="space-y-2">
                        <button onclick="selectFont('gothic')" class="w-full p-3 border-2 rounded-lg text-left hover:border-orange-500 transition font-sans">
                            고딕 (모던)
                        </button>
                        <button onclick="selectFont('serif')" class="w-full p-3 border-2 rounded-lg text-left hover:border-orange-500 transition font-serif">
                            명조 (클래식)
                        </button>
                        <button onclick="selectFont('cursive')" class="w-full p-3 border-2 rounded-lg text-left hover:border-orange-500 transition" style="font-family: cursive;">
                            손글씨 (감성)
                        </button>
                    </div>
                </section>

                <!-- 섹션 추가 -->
                <section class="p-4">
                    <h3 class="font-bold mb-3 flex items-center gap-2">
                        <span>➕</span>
                        <span>섹션 추가</span>
                    </h3>
                    <div class="space-y-2">
                        <button onclick="addSection('hero')" class="w-full p-3 bg-white border-2 border-dashed border-gray-300 rounded-lg text-left hover:border-orange-500 hover:bg-orange-50 transition">
                            <p class="font-semibold text-sm">🖼️ 히어로 배너</p>
                            <p class="text-xs text-gray-500">대표 이미지 + 캐치프레이즈</p>
                        </button>
                        <button onclick="addSection('story')" class="w-full p-3 bg-white border-2 border-dashed border-gray-300 rounded-lg text-left hover:border-orange-500 hover:bg-orange-50 transition">
                            <p class="font-semibold text-sm">📖 브랜드 스토리</p>
                            <p class="text-xs text-gray-500">브랜드 소개 텍스트</p>
                        </button>
                        <button onclick="addSection('showcase')" class="w-full p-3 bg-white border-2 border-dashed border-gray-300 rounded-lg text-left hover:border-orange-500 hover:bg-orange-50 transition">
                            <p class="font-semibold text-sm">🎬 쇼케이스 영상</p>
                            <p class="text-xs text-gray-500">1분 소개 비디오</p>
                        </button>
                        <button onclick="addSection('products')" class="w-full p-3 bg-white border-2 border-dashed border-gray-300 rounded-lg text-left hover:border-orange-500 hover:bg-orange-50 transition">
                            <p class="font-semibold text-sm">📦 베스트 상품</p>
                            <p class="text-xs text-gray-500">인기 상품 그리드</p>
                        </button>
                        <button onclick="addSection('instagram')" class="w-full p-3 bg-white border-2 border-dashed border-gray-300 rounded-lg text-left hover:border-orange-500 hover:bg-orange-50 transition">
                            <p class="font-semibold text-sm">📷 인스타그램</p>
                            <p class="text-xs text-gray-500">SNS 피드 연동</p>
                        </button>
                        <button onclick="addSection('reviews')" class="w-full p-3 bg-white border-2 border-dashed border-gray-300 rounded-lg text-left hover:border-orange-500 hover:bg-orange-50 transition">
                            <p class="font-semibold text-sm">⭐ 고객 후기</p>
                            <p class="text-xs text-gray-500">리뷰 카드</p>
                        </button>
                        <button onclick="addSection('contact')" class="w-full p-3 bg-white border-2 border-dashed border-gray-300 rounded-lg text-left hover:border-orange-500 hover:bg-orange-50 transition">
                            <p class="font-semibold text-sm">📞 연락처</p>
                            <p class="text-xs text-gray-500">SNS 링크 + 정보</p>
                        </button>
                    </div>
                </section>
            </aside>

            <!-- 우측: 미리보기 -->
            <main class="flex-1 bg-gray-100 overflow-y-auto pb-20">
                <!-- 디바이스 미리보기 선택 -->
                <div class="sticky top-0 bg-white border-b z-10 px-8 py-4 flex items-center justify-center gap-4">
                    <button onclick="setPreviewDevice('mobile')" class="preview-device-btn px-4 py-2 rounded-lg border-2 hover:border-orange-500 transition" data-device="mobile">
                        📱 모바일
                    </button>
                    <button onclick="setPreviewDevice('tablet')" class="preview-device-btn px-4 py-2 rounded-lg border-2 hover:border-orange-500 transition" data-device="tablet">
                        📱 태블릿
                    </button>
                    <button onclick="setPreviewDevice('desktop')" class="preview-device-btn px-4 py-2 rounded-lg border-2 border-orange-500 bg-orange-50" data-device="desktop">
                        💻 데스크톱
                    </button>
                </div>

                <div class="p-8">
                    <div id="previewContainer" class="mx-auto transition-all duration-300" style="max-width: 1024px;">
                        <div class="bg-white rounded-lg shadow-lg overflow-hidden">
                            <!-- 미리보기 영역 -->
                            <div id="brandPreview" class="min-h-screen">
                                <!-- 기본 미리보기 -->
                                <div class="p-20 text-center text-gray-400">
                                    <div class="text-6xl mb-4">🎨</div>
                                    <p class="text-lg font-semibold mb-2">브랜드 홈페이지를 꾸며보세요</p>
                                    <p class="text-sm">왼쪽에서 템플릿과 섹션을 선택하세요</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </main>
        </div>
    </div>

    <!-- 섹션 편집 모달 -->
    <div id="sectionEditModal" class="modal fixed inset-0 bg-black bg-opacity-50 z-50 items-center justify-center p-4">
        <div class="modal-content bg-white rounded-2xl max-w-2xl w-full max-h-[80vh] overflow-y-auto">
            <div class="sticky top-0 bg-white border-b px-6 py-4 flex items-center justify-between rounded-t-2xl">
                <h3 class="text-lg font-bold">섹션 편집</h3>
                <button onclick="closeSectionEditModal()" class="p-1">
                    <svg class="w-6 h-6 text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>
            
            <div id="sectionEditContent" class="p-6">
                <!-- 동적으로 생성 -->
            </div>

            <div class="sticky bottom-0 bg-white border-t px-6 py-4 flex gap-3 rounded-b-2xl">
                <button onclick="closeSectionEditModal()" class="flex-1 py-3 border-2 border-gray-300 rounded-xl font-semibold hover:bg-gray-50">
                    취소
                </button>
                <button onclick="saveSectionEdit()" class="flex-1 py-3 bg-orange-600 text-white rounded-xl font-semibold hover:bg-orange-700">
                    저장
                </button>
            </div>
        </div>
    </div>

    <!-- 🏠 브랜드 홈페이지 (고객 뷰) -->
    <div id="brandHomePage" class="page">
        <!-- 동적으로 생성됨 -->
    </div>

    <!-- 📦 상품 등록 페이지 -->
    <div id="productRegisterPage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
                <button onclick="closeProductRegister()" class="p-2 -ml-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                <h2 class="text-lg font-bold">상품 등록</h2>
                <button onclick="submitProduct()" class="text-orange-600 font-semibold">완료</button>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 pb-32">
            <form id="productRegisterForm" class="py-6 space-y-8">
                <!-- 상품 이미지 -->
                <section>
                    <h3 class="font-bold text-lg mb-4">상품 이미지</h3>
                    <div class="grid grid-cols-4 gap-4">
                        <div class="aspect-square border-2 border-dashed border-gray-300 rounded-xl flex flex-col items-center justify-center cursor-pointer hover:border-orange-500 hover:bg-orange-50 transition">
                            <svg class="w-12 h-12 text-gray-400 mb-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path>
                            </svg>
                            <p class="text-sm text-gray-500">사진 추가</p>
                            <p class="text-xs text-gray-400 mt-1">최대 10장</p>
                        </div>
                        <div id="imagePreview1" class="aspect-square bg-gray-100 rounded-xl flex items-center justify-center hidden">
                            <span class="text-4xl">🖼️</span>
                        </div>
                        <div id="imagePreview2" class="aspect-square bg-gray-100 rounded-xl flex items-center justify-center hidden">
                            <span class="text-4xl">🖼️</span>
                        </div>
                        <div id="imagePreview3" class="aspect-square bg-gray-100 rounded-xl flex items-center justify-center hidden">
                            <span class="text-4xl">🖼️</span>
                        </div>
                    </div>
                    <p class="text-xs text-gray-500 mt-2">* 첫 번째 이미지가 대표 이미지로 사용됩니다</p>
                </section>

                <!-- 기본 정보 -->
                <section>
                    <h3 class="font-bold text-lg mb-4">기본 정보</h3>
                    <div class="space-y-4">
                        <div>
                            <label class="block text-sm font-semibold mb-2">상품명 *</label>
                            <input type="text" id="productName" placeholder="예) 실버 반지 세트" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500" required>
                        </div>
                        
                        <div>
                            <label class="block text-sm font-semibold mb-2">카테고리 *</label>
                            <select id="productCategory" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500" required>
                                <option value="">카테고리 선택</option>
                                <option value="fashion">패션/의류</option>
                                <option value="beauty">뷰티</option>
                                <option value="accessory">액세서리</option>
                                <option value="home">홈/리빙</option>
                                <option value="food">식품</option>
                                <option value="digital">디지털</option>
                                <option value="sports">스포츠</option>
                                <option value="book">도서</option>
                                <option value="etc">기타</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-sm font-semibold mb-2">가격 *</label>
                            <div class="relative">
                                <input type="number" id="productPrice" placeholder="29900" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500" required>
                                <span class="absolute right-4 top-1/2 -translate-y-1/2 text-gray-500">원</span>
                            </div>
                        </div>

                        <div>
                            <label class="block text-sm font-semibold mb-2">할인가</label>
                            <div class="relative">
                                <input type="number" id="productDiscount" placeholder="할인가 (선택)">
                                <span class="absolute right-4 top-1/2 -translate-y-1/2 text-gray-500">원</span>
                            </div>
                            <p class="text-xs text-gray-500 mt-1">* 할인가를 입력하면 할인율이 자동 계산됩니다</p>
                        </div>

                        <div>
                            <label class="block text-sm font-semibold mb-2">재고 수량 *</label>
                            <input type="number" id="productStock" placeholder="100" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500" required>
                        </div>
                    </div>
                </section>

                <!-- 상세 설명 -->
                <section>
                    <h3 class="font-bold text-lg mb-4">상세 설명</h3>
                    <textarea id="productDescription" rows="8" placeholder="상품에 대해 자세히 설명해주세요&#10;&#10;• 소재 및 재질&#10;• 크기 및 사이즈&#10;• 제조사 정보&#10;• 사용 방법&#10;• 주의사항" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500 resize-none"></textarea>
                </section>

                <!-- 배송 정보 -->
                <section>
                    <h3 class="font-bold text-lg mb-4">배송 정보</h3>
                    <div class="space-y-4">
                        <div>
                            <label class="block text-sm font-semibold mb-2">배송 방법</label>
                            <select id="shippingMethod" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500">
                                <option value="standard">일반 배송</option>
                                <option value="fast">빠른 배송</option>
                                <option value="direct">직접 전달</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-sm font-semibold mb-2">배송비</label>
                            <div class="space-y-2">
                                <label class="flex items-center gap-2">
                                    <input type="radio" name="shippingFee" value="free" checked class="w-4 h-4 text-orange-600">
                                    <span>무료 배송</span>
                                </label>
                                <label class="flex items-center gap-2">
                                    <input type="radio" name="shippingFee" value="paid" class="w-4 h-4 text-orange-600">
                                    <span>유료 배송</span>
                                    <input type="number" id="shippingFeeAmount" placeholder="3000" class="ml-2 px-3 py-2 border rounded-lg w-32" disabled>
                                    <span>원</span>
                                </label>
                                <label class="flex items-center gap-2">
                                    <input type="radio" name="shippingFee" value="conditional" class="w-4 h-4 text-orange-600">
                                    <span>조건부 무료</span>
                                    <input type="number" id="freeShippingMin" placeholder="30000" class="ml-2 px-3 py-2 border rounded-lg w-32" disabled>
                                    <span>원 이상</span>
                                </label>
                            </div>
                        </div>

                        <div>
                            <label class="block text-sm font-semibold mb-2">배송 예상 기간</label>
                            <input type="text" id="deliveryTime" placeholder="예) 영업일 기준 3-5일" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500">
                        </div>
                    </div>
                </section>

                <!-- 옵션 설정 -->
                <section>
                    <h3 class="font-bold text-lg mb-4">옵션 설정</h3>
                    <div class="space-y-4">
                        <div>
                            <label class="flex items-center gap-2 mb-3">
                                <input type="checkbox" id="hasOptions" class="w-4 h-4 text-orange-600">
                                <span class="font-semibold">옵션 사용</span>
                            </label>
                            <div id="optionsContainer" class="hidden space-y-3">
                                <div class="flex gap-2">
                                    <input type="text" placeholder="옵션명 (예: 색상)" class="flex-1 px-4 py-2 border rounded-lg">
                                    <input type="text" placeholder="옵션값 (예: 블랙, 화이트)" class="flex-1 px-4 py-2 border rounded-lg">
                                    <button type="button" class="px-4 py-2 bg-gray-200 rounded-lg hover:bg-gray-300">
                                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                                        </svg>
                                    </button>
                                </div>
                                <button type="button" class="text-sm text-orange-600 font-semibold">+ 옵션 추가</button>
                            </div>
                        </div>
                    </div>
                </section>

                <!-- 태그 -->
                <section>
                    <h3 class="font-bold text-lg mb-4">태그</h3>
                    <div>
                        <input type="text" id="productTags" placeholder="#수제 #액세서리 #선물추천 (띄어쓰기로 구분)" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500">
                        <p class="text-xs text-gray-500 mt-2">* 태그를 입력하면 검색에서 더 잘 노출됩니다</p>
                    </div>
                </section>

                <!-- 이모지 선택 -->
                <section>
                    <h3 class="font-bold text-lg mb-4">대표 이모지 *</h3>
                    <div class="grid grid-cols-8 gap-3">
                        <button type="button" onclick="selectEmoji('💍')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">💍</button>
                        <button type="button" onclick="selectEmoji('📿')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">📿</button>
                        <button type="button" onclick="selectEmoji('👂')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">👂</button>
                        <button type="button" onclick="selectEmoji('💄')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">💄</button>
                        <button type="button" onclick="selectEmoji('👕')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">👕</button>
                        <button type="button" onclick="selectEmoji('👗')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">👗</button>
                        <button type="button" onclick="selectEmoji('👜')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">👜</button>
                        <button type="button" onclick="selectEmoji('🎨')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">🎨</button>
                        <button type="button" onclick="selectEmoji('🏠')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">🏠</button>
                        <button type="button" onclick="selectEmoji('🍰')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">🍰</button>
                        <button type="button" onclick="selectEmoji('📚')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">📚</button>
                        <button type="button" onclick="selectEmoji('⚽')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">⚽</button>
                        <button type="button" onclick="selectEmoji('🎮')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">🎮</button>
                        <button type="button" onclick="selectEmoji('📱')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">📱</button>
                        <button type="button" onclick="selectEmoji('💻')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">💻</button>
                        <button type="button" onclick="selectEmoji('✨')" class="aspect-square border-2 rounded-xl text-4xl hover:border-orange-500 hover:bg-orange-50 transition">✨</button>
                    </div>
                    <input type="hidden" id="selectedEmoji" value="💍">
                    <p class="text-sm text-gray-600 mt-3">선택: <span id="emojiDisplay" class="text-3xl">💍</span></p>
                </section>

                <!-- 그라디언트 색상 -->
                <section>
                    <h3 class="font-bold text-lg mb-4">배경 색상 *</h3>
                    <div class="grid grid-cols-4 gap-3">
                        <button type="button" onclick="selectGradient('from-pink-200 to-purple-200')" class="aspect-square bg-gradient-to-br from-pink-200 to-purple-200 rounded-xl hover:scale-110 transition border-2"></button>
                        <button type="button" onclick="selectGradient('from-blue-200 to-indigo-200')" class="aspect-square bg-gradient-to-br from-blue-200 to-indigo-200 rounded-xl hover:scale-110 transition border-2"></button>
                        <button type="button" onclick="selectGradient('from-yellow-200 to-orange-200')" class="aspect-square bg-gradient-to-br from-yellow-200 to-orange-200 rounded-xl hover:scale-110 transition border-2"></button>
                        <button type="button" onclick="selectGradient('from-green-200 to-teal-200')" class="aspect-square bg-gradient-to-br from-green-200 to-teal-200 rounded-xl hover:scale-110 transition border-2"></button>
                        <button type="button" onclick="selectGradient('from-red-200 to-pink-200')" class="aspect-square bg-gradient-to-br from-red-200 to-pink-200 rounded-xl hover:scale-110 transition border-2"></button>
                        <button type="button" onclick="selectGradient('from-purple-200 to-blue-200')" class="aspect-square bg-gradient-to-br from-purple-200 to-blue-200 rounded-xl hover:scale-110 transition border-2"></button>
                        <button type="button" onclick="selectGradient('from-amber-200 to-orange-200')" class="aspect-square bg-gradient-to-br from-amber-200 to-orange-200 rounded-xl hover:scale-110 transition border-2"></button>
                        <button type="button" onclick="selectGradient('from-cyan-200 to-blue-200')" class="aspect-square bg-gradient-to-br from-cyan-200 to-blue-200 rounded-xl hover:scale-110 transition border-2"></button>
                    </div>
                    <input type="hidden" id="selectedGradient" value="from-pink-200 to-purple-200">
                </section>
            </form>
        </main>

        <!-- 하단 고정 버튼 -->
        <footer class="fixed bottom-0 left-0 right-0 bg-white border-t p-4 z-10">
            <div class="max-w-4xl mx-auto flex gap-3">
                <button onclick="saveAsDraft()" class="flex-1 py-4 border-2 border-gray-300 rounded-xl font-bold hover:bg-gray-50">
                    임시 저장
                </button>
                <button onclick="submitProduct()" class="flex-1 py-4 bg-gradient-to-r from-orange-500 to-orange-600 text-white font-bold rounded-xl hover:from-orange-600 hover:to-orange-700 shadow-lg">
                    상품 등록하기
                </button>
            </div>
        </footer>
    </div>

    <!-- ⭐ 리뷰 작성 페이지 -->
    <div id="reviewWritePage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
                <button onclick="closeReviewWrite()" class="p-2 -ml-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                <h2 class="text-lg font-bold">리뷰 작성</h2>
                <button onclick="submitReview()" class="text-orange-600 font-semibold">완료</button>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 pb-32">
            <!-- 상품 정보 -->
            <section class="py-4 border-b">
                <div class="flex gap-4">
                    <div class="w-20 h-20 rounded-xl bg-gradient-to-br from-pink-200 to-purple-200 flex items-center justify-center text-3xl">
                        💍
                    </div>
                    <div class="flex-1">
                        <p class="font-semibold mb-1">실버 반지 세트</p>
                        <p class="text-sm text-gray-500">민지의 액세서리</p>
                    </div>
                </div>
            </section>

            <!-- 별점 -->
            <section class="py-6">
                <h3 class="font-bold text-lg mb-4 text-center">상품은 어떠셨나요?</h3>
                <div class="flex justify-center gap-2 mb-2">
                    <button onclick="setRating(1)" class="star-btn text-5xl" data-rating="1">⭐</button>
                    <button onclick="setRating(2)" class="star-btn text-5xl" data-rating="2">⭐</button>
                    <button onclick="setRating(3)" class="star-btn text-5xl" data-rating="3">⭐</button>
                    <button onclick="setRating(4)" class="star-btn text-5xl" data-rating="4">⭐</button>
                    <button onclick="setRating(5)" class="star-btn text-5xl" data-rating="5">⭐</button>
                </div>
                <p id="ratingText" class="text-center text-gray-500 text-sm">별점을 선택해주세요</p>
                <input type="hidden" id="reviewRating" value="0">
            </section>

            <!-- 사진 업로드 -->
            <section class="py-6 border-t">
                <div class="flex items-center justify-between mb-3">
                    <h3 class="font-bold">사진 추가</h3>
                    <span class="text-xs bg-orange-100 text-orange-600 px-2 py-1 rounded-full font-semibold">+500P 적립!</span>
                </div>
                <p class="text-sm text-gray-500 mb-3">📸 사진 리뷰 작성 시 포인트 2배 적립!</p>
                <div class="grid grid-cols-5 gap-3">
                    <div class="aspect-square border-2 border-dashed border-gray-300 rounded-xl flex flex-col items-center justify-center cursor-pointer hover:border-orange-500 hover:bg-orange-50">
                        <svg class="w-8 h-8 text-gray-400 mb-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path>
                        </svg>
                        <p class="text-xs text-gray-500">사진</p>
                    </div>
                </div>
            </section>

            <!-- 리뷰 내용 -->
            <section class="py-6 border-t">
                <h3 class="font-bold mb-3">리뷰 작성</h3>
                <textarea id="reviewContent" rows="8" placeholder="상품에 대한 솔직한 후기를 남겨주세요&#10;&#10;• 상품의 품질은 어땠나요?&#10;• 사이즈나 색상은 만족스러우신가요?&#10;• 다른 분들께 추천하고 싶으신가요?" class="w-full px-4 py-3 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500 resize-none"></textarea>
                <p class="text-xs text-gray-500 mt-2">최소 10자 이상 작성해주세요</p>
            </section>
        </main>

        <!-- 하단 고정 버튼 -->
        <footer class="fixed bottom-0 left-0 right-0 bg-white border-t p-4 z-10">
            <div class="max-w-4xl mx-auto">
                <button onclick="submitReview()" class="w-full py-4 bg-gradient-to-r from-orange-500 to-orange-600 text-white font-bold rounded-xl hover:from-orange-600 hover:to-orange-700 shadow-lg">
                    리뷰 등록하기
                </button>
            </div>
        </footer>
    </div>

    <!-- 💬 DM (다이렉트 메시지) 페이지 -->
    <div id="dmPage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
                <button onclick="closeDM()" class="p-2 -ml-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full bg-gradient-to-br from-pink-500 to-purple-600 flex items-center justify-center text-xl">
                        💍
                    </div>
                    <div>
                        <h2 class="font-bold">민지의 액세서리</h2>
                        <p class="text-xs text-gray-500">@minzi_shop</p>
                    </div>
                </div>
                <div class="w-10"></div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto h-screen pb-32 overflow-y-auto">
            <!-- 날짜 구분 -->
            <div class="text-center py-4">
                <span class="px-3 py-1 bg-gray-200 rounded-full text-xs text-gray-600">2024년 2월 4일</span>
            </div>

            <!-- 메시지 -->
            <div class="px-4 space-y-4">
                <!-- 상대방 메시지 -->
                <div class="flex gap-2 items-start">
                    <div class="w-8 h-8 rounded-full bg-gradient-to-br from-pink-500 to-purple-600 flex items-center justify-center text-sm flex-shrink-0">
                        💍
                    </div>
                    <div class="flex-1">
                        <div class="bg-gray-100 rounded-2xl rounded-tl-none px-4 py-3 inline-block max-w-xs">
                            <p class="text-sm">안녕하세요! 문의 주셔서 감사합니다 😊</p>
                        </div>
                        <p class="text-xs text-gray-400 mt-1 ml-2">오후 2:30</p>
                    </div>
                </div>

                <!-- 내 메시지 -->
                <div class="flex gap-2 items-start justify-end">
                    <div class="flex-1 text-right">
                        <div class="bg-orange-600 text-white rounded-2xl rounded-tr-none px-4 py-3 inline-block max-w-xs">
                            <p class="text-sm">실버 반지 사이즈 조절 가능한가요?</p>
                        </div>
                        <p class="text-xs text-gray-400 mt-1 mr-2">오후 2:35</p>
                    </div>
                </div>

                <div class="flex gap-2 items-start">
                    <div class="w-8 h-8 rounded-full bg-gradient-to-br from-pink-500 to-purple-600 flex items-center justify-center text-sm flex-shrink-0">
                        💍
                    </div>
                    <div class="flex-1">
                        <div class="bg-gray-100 rounded-2xl rounded-tl-none px-4 py-3 inline-block max-w-xs">
                            <p class="text-sm">네! 프리 사이즈로 조절 가능합니다 ✨</p>
                        </div>
                        <p class="text-xs text-gray-400 mt-1 ml-2">오후 2:36</p>
                    </div>
                </div>
            </div>
        </main>

        <!-- 하단 고정 입력창 -->
        <footer class="fixed bottom-0 left-0 right-0 bg-white border-t p-4 z-10">
            <div class="max-w-4xl mx-auto flex gap-2">
                <input type="text" id="dmInput" placeholder="메시지를 입력하세요..." class="flex-1 px-4 py-3 bg-gray-100 rounded-full focus:outline-none focus:ring-2 focus:ring-orange-500">
                <button onclick="sendDM()" class="w-12 h-12 bg-orange-600 text-white rounded-full flex items-center justify-center hover:bg-orange-700">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"></path>
                    </svg>
                </button>
            </div>
        </footer>
    </div>

    <!-- 📊 판매자 주문 관리 페이지 -->
    <div id="sellerOrdersPage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
                <button onclick="closeSellerOrders()" class="p-2 -ml-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                <h2 class="text-lg font-bold">주문 관리</h2>
                <div class="w-10"></div>
            </div>
        </header>

        <!-- 탭 -->
        <div class="bg-white border-b sticky top-14 z-10">
            <div class="max-w-4xl mx-auto px-4 flex">
                <button onclick="filterSellerOrders('new')" class="seller-order-tab flex-1 py-3 text-sm font-semibold border-b-2 border-orange-600 text-orange-600" data-tab="new">
                    신규 주문 <span class="ml-1 px-2 py-0.5 bg-orange-100 text-orange-600 rounded-full text-xs">3</span>
                </button>
                <button onclick="filterSellerOrders('shipping')" class="seller-order-tab flex-1 py-3 text-sm font-semibold text-gray-500" data-tab="shipping">
                    배송중
                </button>
                <button onclick="filterSellerOrders('completed')" class="seller-order-tab flex-1 py-3 text-sm font-semibold text-gray-500" data-tab="completed">
                    완료
                </button>
            </div>
        </div>

        <main class="max-w-4xl mx-auto px-4 pb-20">
            <!-- 주문 목록 -->
            <div id="sellerOrdersList" class="py-4 space-y-4">
                <!-- 신규 주문 -->
                <div class="bg-white rounded-xl border-2 border-orange-200 p-4">
                    <div class="flex items-center justify-between mb-4">
                        <div>
                            <span class="px-3 py-1 bg-orange-100 text-orange-600 text-xs font-bold rounded-full">신규 주문</span>
                            <p class="text-xs text-gray-500 mt-2">주문번호: ORG1707034800000</p>
                        </div>
                        <p class="text-sm text-gray-500">1시간 전</p>
                    </div>

                    <div class="flex gap-3 mb-4">
                        <div class="w-16 h-16 rounded-lg bg-gradient-to-br from-pink-200 to-purple-200 flex items-center justify-center text-2xl">
                            💍
                        </div>
                        <div class="flex-1">
                            <p class="font-semibold mb-1">실버 반지 세트</p>
                            <p class="text-sm text-gray-600">수량: 2개</p>
                            <p class="text-sm font-bold text-gray-900 mt-1">59,800원</p>
                        </div>
                    </div>

                    <div class="border-t pt-3 mb-4">
                        <p class="text-sm text-gray-600 mb-1">구매자: 김OO</p>
                        <p class="text-sm text-gray-600">배송지: 서울시 강남구 ***</p>
                    </div>

                    <div class="flex gap-2">
                        <button onclick="changeOrderStatus('ORG1707034800000', 'shipping')" class="flex-1 py-2 bg-orange-600 text-white font-semibold rounded-lg hover:bg-orange-700">
                            배송 시작
                        </button>
                        <button class="px-4 py-2 border-2 border-gray-300 rounded-lg hover:bg-gray-50">
                            상세
                        </button>
                    </div>
                </div>

                <!-- 배송중 주문 -->
                <div class="bg-white rounded-xl border p-4">
                    <div class="flex items-center justify-between mb-4">
                        <div>
                            <span class="px-3 py-1 bg-blue-100 text-blue-600 text-xs font-bold rounded-full">배송중</span>
                            <p class="text-xs text-gray-500 mt-2">주문번호: ORG1707020400000</p>
                        </div>
                        <p class="text-sm text-gray-500">어제</p>
                    </div>

                    <div class="flex gap-3 mb-4">
                        <div class="w-16 h-16 rounded-lg bg-gradient-to-br from-blue-200 to-indigo-200 flex items-center justify-center text-2xl">
                            📿
                        </div>
                        <div class="flex-1">
                            <p class="font-semibold mb-1">진주 목걸이</p>
                            <p class="text-sm text-gray-600">수량: 1개</p>
                            <p class="text-sm font-bold text-gray-900 mt-1">45,000원</p>
                        </div>
                    </div>

                    <div class="flex gap-2">
                        <button onclick="changeOrderStatus('ORG1707020400000', 'completed')" class="flex-1 py-2 bg-green-600 text-white font-semibold rounded-lg hover:bg-green-700">
                            배송 완료
                        </button>
                        <button class="px-4 py-2 border-2 border-gray-300 rounded-lg hover:bg-gray-50">
                            상세
                        </button>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <!-- 📊 판매 통계 페이지 -->
    <div id="salesStatsPage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
                <button onclick="closeSalesStats()" class="p-2 -ml-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                <h2 class="text-lg font-bold">판매 통계</h2>
                <div class="w-10"></div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 pb-20">
            <!-- 기간 선택 -->
            <div class="py-4 flex gap-2">
                <button onclick="changePeriod('day')" class="period-btn px-4 py-2 bg-orange-600 text-white rounded-lg font-semibold" data-period="day">일간</button>
                <button onclick="changePeriod('week')" class="period-btn px-4 py-2 bg-gray-200 text-gray-700 rounded-lg font-semibold" data-period="week">주간</button>
                <button onclick="changePeriod('month')" class="period-btn px-4 py-2 bg-gray-200 text-gray-700 rounded-lg font-semibold" data-period="month">월간</button>
            </div>

            <!-- 매출 요약 -->
            <section class="bg-gradient-to-br from-orange-500 to-orange-600 rounded-2xl p-6 text-white mb-6">
                <p class="text-sm opacity-90 mb-2">이번 달 매출</p>
                <p class="text-4xl font-bold mb-4">₩2,450,000</p>
                <div class="grid grid-cols-3 gap-4">
                    <div>
                        <p class="text-xs opacity-80">주문</p>
                        <p class="text-2xl font-bold">89건</p>
                    </div>
                    <div>
                        <p class="text-xs opacity-80">방문자</p>
                        <p class="text-2xl font-bold">1,234명</p>
                    </div>
                    <div>
                        <p class="text-xs opacity-80">전환율</p>
                        <p class="text-2xl font-bold">7.2%</p>
                    </div>
                </div>
            </section>

            <!-- 매출 그래프 -->
            <section class="bg-white rounded-2xl border p-6 mb-6">
                <h3 class="font-bold mb-4">매출 추이</h3>
                <div class="h-48 flex items-end justify-between gap-2">
                    <div class="flex-1 bg-gradient-to-t from-orange-200 to-orange-400 rounded-t-lg" style="height: 60%"></div>
                    <div class="flex-1 bg-gradient-to-t from-orange-200 to-orange-400 rounded-t-lg" style="height: 75%"></div>
                    <div class="flex-1 bg-gradient-to-t from-orange-200 to-orange-400 rounded-t-lg" style="height: 45%"></div>
                    <div class="flex-1 bg-gradient-to-t from-orange-200 to-orange-400 rounded-t-lg" style="height: 90%"></div>
                    <div class="flex-1 bg-gradient-to-t from-orange-200 to-orange-400 rounded-t-lg" style="height: 100%"></div>
                    <div class="flex-1 bg-gradient-to-t from-orange-200 to-orange-400 rounded-t-lg" style="height: 55%"></div>
                    <div class="flex-1 bg-gradient-to-t from-orange-200 to-orange-400 rounded-t-lg" style="height: 70%"></div>
                </div>
                <div class="flex justify-between text-xs text-gray-500 mt-2">
                    <span>월</span>
                    <span>화</span>
                    <span>수</span>
                    <span>목</span>
                    <span>금</span>
                    <span>토</span>
                    <span>일</span>
                </div>
            </section>

            <!-- 인기 상품 -->
            <section class="bg-white rounded-2xl border p-6">
                <h3 class="font-bold mb-4">인기 상품 TOP 3</h3>
                <div class="space-y-4">
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 rounded-lg bg-gradient-to-br from-pink-200 to-purple-200 flex items-center justify-center text-2xl">
                            💍
                        </div>
                        <div class="flex-1">
                            <p class="font-semibold">실버 반지 세트</p>
                            <p class="text-sm text-gray-500">판매: 45개</p>
                        </div>
                        <p class="font-bold text-orange-600">1위</p>
                    </div>
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 rounded-lg bg-gradient-to-br from-blue-200 to-indigo-200 flex items-center justify-center text-2xl">
                            📿
                        </div>
                        <div class="flex-1">
                            <p class="font-semibold">진주 목걸이</p>
                            <p class="text-sm text-gray-500">판매: 32개</p>
                        </div>
                        <p class="font-bold text-gray-600">2위</p>
                    </div>
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 rounded-lg bg-gradient-to-br from-yellow-200 to-orange-200 flex items-center justify-center text-2xl">
                            👂
                        </div>
                        <div class="flex-1">
                            <p class="font-semibold">골드 귀걸이</p>
                            <p class="text-sm text-gray-500">판매: 28개</p>
                        </div>
                        <p class="font-bold text-gray-600">3위</p>
                    </div>
                </div>
            </section>
        </main>
    </div>

    <!-- 💰 쿠폰/포인트 페이지 -->
    <div id="couponPage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
                <button onclick="closeCouponPage()" class="p-2 -ml-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                <h2 class="text-lg font-bold">쿠폰 & 포인트</h2>
                <div class="w-10"></div>
            </div>
        </header>

        <!-- 탭 -->
        <div class="bg-white border-b sticky top-14 z-10">
            <div class="max-w-4xl mx-auto px-4 flex">
                <button onclick="switchCouponTab('coupon')" class="coupon-tab flex-1 py-3 text-sm font-semibold border-b-2 border-orange-600 text-orange-600" data-tab="coupon">
                    쿠폰
                </button>
                <button onclick="switchCouponTab('point')" class="coupon-tab flex-1 py-3 text-sm font-semibold text-gray-500" data-tab="point">
                    포인트
                </button>
            </div>
        </div>

        <main class="max-w-4xl mx-auto px-4 pb-20">
            <!-- 쿠폰 탭 -->
            <div id="couponTabContent" class="py-4">
                <!-- 쿠폰 등록 -->
                <section class="bg-gradient-to-r from-orange-500 to-orange-600 rounded-2xl p-6 mb-6 text-white">
                    <h3 class="font-bold text-lg mb-3">쿠폰 등록하기</h3>
                    <div class="flex gap-2">
                        <input type="text" id="couponCodeInput" placeholder="쿠폰 코드를 입력하세요" class="flex-1 px-4 py-3 rounded-xl text-gray-900 focus:outline-none focus:ring-2 focus:ring-white">
                        <button onclick="registerCoupon()" class="px-6 py-3 bg-white text-orange-600 rounded-xl font-bold hover:bg-gray-100 transition">
                            등록
                        </button>
                    </div>
                    <p class="text-sm text-orange-100 mt-3">💡 쿠폰 코드는 대소문자를 구분합니다</p>
                </section>

                <!-- 사용 가능한 쿠폰 -->
                <section class="mb-6">
                    <h3 class="font-bold text-lg mb-4">사용 가능한 쿠폰 <span id="availableCouponCount" class="text-orange-600">3</span>장</h3>
                    <div id="availableCouponList" class="space-y-3">
                        <!-- 쿠폰 카드들 -->
                    </div>
                </section>

                <!-- 사용 완료 쿠폰 -->
                <section>
                    <h3 class="font-bold text-lg mb-4 text-gray-500">사용 완료</h3>
                    <div id="usedCouponList" class="space-y-3">
                        <!-- 사용된 쿠폰들 -->
                    </div>
                </section>
            </div>

            <!-- 포인트 탭 -->
            <div id="pointTabContent" class="py-4 hidden">
                <!-- 포인트 잔액 -->
                <section class="bg-gradient-to-br from-purple-500 to-pink-500 rounded-2xl p-6 mb-6 text-white">
                    <p class="text-sm opacity-90 mb-2">내 포인트</p>
                    <p class="text-4xl font-bold mb-4"><span id="currentPoints">2,500</span>P</p>
                    <div class="flex gap-3">
                        <div class="flex-1 bg-white/20 rounded-xl p-3">
                            <p class="text-xs opacity-80">이번 달 적립</p>
                            <p class="text-xl font-bold">+850P</p>
                        </div>
                        <div class="flex-1 bg-white/20 rounded-xl p-3">
                            <p class="text-xs opacity-80">이번 달 사용</p>
                            <p class="text-xl font-bold">-350P</p>
                        </div>
                    </div>
                </section>

                <!-- 포인트 적립 방법 -->
                <section class="bg-orange-50 border border-orange-200 rounded-2xl p-5 mb-6">
                    <h3 class="font-bold mb-3 flex items-center gap-2">
                        <span>💰</span>
                        <span>포인트 적립 방법</span>
                    </h3>
                    <div class="space-y-2 text-sm">
                        <div class="flex items-center justify-between py-2">
                            <span class="text-gray-700">구매 금액의 1% 적립</span>
                            <span class="text-orange-600 font-semibold">최대 5,000P</span>
                        </div>
                        <div class="flex items-center justify-between py-2">
                            <span class="text-gray-700">리뷰 작성</span>
                            <span class="text-orange-600 font-semibold">+500P</span>
                        </div>
                        <div class="flex items-center justify-between py-2">
                            <span class="text-gray-700">친구 추천</span>
                            <span class="text-orange-600 font-semibold">+1,000P</span>
                        </div>
                        <div class="flex items-center justify-between py-2">
                            <span class="text-gray-700">출석 체크 (7일)</span>
                            <span class="text-orange-600 font-semibold">+100P</span>
                        </div>
                    </div>
                </section>

                <!-- 포인트 히스토리 -->
                <section>
                    <h3 class="font-bold text-lg mb-4">포인트 히스토리</h3>
                    <div id="pointHistoryList" class="space-y-2">
                        <!-- 포인트 히스토리 -->
                    </div>
                </section>
            </div>
        </main>
    </div>

    <!-- 👥 팔로잉/팔로워 페이지 -->
    <div id="followPage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
                <button onclick="closeFollow()" class="p-2 -ml-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                <h2 class="text-lg font-bold">팔로우</h2>
                <div class="w-10"></div>
            </div>
        </header>

        <!-- 탭 -->
        <div class="bg-white border-b sticky top-14 z-10">
            <div class="max-w-4xl mx-auto px-4 flex">
                <button onclick="switchFollowTab('followers')" class="follow-tab flex-1 py-3 text-sm font-semibold border-b-2 border-orange-600 text-orange-600" data-tab="followers">
                    팔로워 <span class="ml-1">234</span>
                </button>
                <button onclick="switchFollowTab('following')" class="follow-tab flex-1 py-3 text-sm font-semibold text-gray-500" data-tab="following">
                    팔로잉 <span class="ml-1">56</span>
                </button>
            </div>
        </div>

        <main class="max-w-4xl mx-auto px-4 pb-20">
            <div id="followList" class="py-4 space-y-3">
                <!-- 팔로워/팔로잉 목록 -->
                <div class="flex items-center gap-3 p-3 hover:bg-gray-50 rounded-xl">
                    <div class="w-12 h-12 rounded-full bg-gradient-to-br from-pink-500 to-purple-600 flex items-center justify-center text-xl">
                        💍
                    </div>
                    <div class="flex-1">
                        <p class="font-semibold">민지의 액세서리</p>
                        <p class="text-sm text-gray-500">@minzi_shop</p>
                    </div>
                    <button onclick="toggleFollow('minzi_shop')" class="px-4 py-2 bg-orange-600 text-white text-sm font-semibold rounded-lg hover:bg-orange-700">
                        팔로잉
                    </button>
                </div>

                <div class="flex items-center gap-3 p-3 hover:bg-gray-50 rounded-xl">
                    <div class="w-12 h-12 rounded-full bg-gradient-to-br from-yellow-500 to-orange-600 flex items-center justify-center text-xl">
                        🧴
                    </div>
                    <div class="flex-1">
                        <p class="font-semibold">제인의 뷰티</p>
                        <p class="text-sm text-gray-500">@beauty_jane</p>
                    </div>
                    <button onclick="toggleFollow('beauty_jane')" class="px-4 py-2 border-2 border-gray-300 text-gray-700 text-sm font-semibold rounded-lg hover:bg-gray-50">
                        팔로우
                    </button>
                </div>

                <div class="flex items-center gap-3 p-3 hover:bg-gray-50 rounded-xl">
                    <div class="w-12 h-12 rounded-full bg-gradient-to-br from-blue-500 to-indigo-600 flex items-center justify-center text-xl">
                        📿
                    </div>
                    <div class="flex-1">
                        <p class="font-semibold">진주 목걸이 공방</p>
                        <p class="text-sm text-gray-500">@pearl_necklace</p>
                    </div>
                    <button onclick="toggleFollow('pearl_necklace')" class="px-4 py-2 bg-orange-600 text-white text-sm font-semibold rounded-lg hover:bg-orange-700">
                        팔로잉
                    </button>
                </div>
            </div>
        </main>
    </div>

    <!-- 💬 댓글 모달 (하단 시트) -->
    <div id="commentModal" class="modal fixed inset-0 z-50" style="background: rgba(0,0,0,0);">
        <div class="absolute inset-0" onclick="closeCommentModal()" style="background: rgba(0,0,0,0.5);"></div>
        <div id="commentSheet" class="absolute bottom-0 left-0 right-0 bg-white rounded-t-3xl shadow-2xl transform translate-y-full transition-transform duration-300" style="max-height: 85vh;">
            <!-- 드래그 핸들 -->
            <div class="flex justify-center py-3 cursor-grab active:cursor-grabbing" id="commentDragHandle">
                <div class="w-12 h-1.5 bg-gray-300 rounded-full"></div>
            </div>

            <!-- 헤더 -->
            <header class="px-5 pb-3 border-b">
                <div class="flex items-center justify-between">
                    <h3 class="font-bold text-lg">댓글 <span id="commentModalCount" class="text-gray-400">0</span></h3>
                    <button onclick="closeCommentModal()" class="p-2 hover:bg-gray-100 rounded-full transition">
                        <svg class="w-5 h-5 text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                        </svg>
                    </button>
                </div>
            </header>

            <!-- 댓글 목록 -->
            <div id="commentModalList" class="overflow-y-auto px-5 py-4" style="max-height: calc(85vh - 150px);">
                <!-- 댓글이 여기에 표시됩니다 -->
            </div>

            <!-- 댓글 입력 (하단 고정) -->
            <footer class="border-t bg-white px-5 py-3 sticky bottom-0">
                <div class="flex gap-2 items-center">
                    <div class="w-8 h-8 rounded-full bg-gradient-to-br from-orange-400 to-orange-500 flex items-center justify-center text-white font-bold text-sm flex-shrink-0">
                        나
                    </div>
                    <input type="text" id="commentModalInput" placeholder="댓글을 입력하세요..." class="flex-1 px-4 py-2.5 bg-gray-100 rounded-full text-sm focus:outline-none focus:ring-2 focus:ring-orange-500">
                    <button onclick="addCommentFromModal()" class="px-5 py-2.5 bg-orange-600 text-white rounded-full font-semibold text-sm hover:bg-orange-700 transition">
                        등록
                    </button>
                </div>
            </footer>
        </div>
    </div>

    <!-- 🔔 알림 페이지 -->
    <div id="notificationsPage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
                <button onclick="closeNotifications()" class="p-2 -ml-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                <h2 class="text-lg font-bold">알림</h2>
                <button onclick="clearAllNotifications()" class="text-sm text-gray-500">모두 삭제</button>
            </div>
        </header>

        <main class="max-w-4xl mx-auto pb-20">
            <!-- 알림 목록 -->
            <section id="notificationsList" class="divide-y">
                <!-- 동적으로 생성 -->
            </section>

            <!-- 빈 알림 -->
            <div id="emptyNotifications" class="hidden py-20 text-center px-4">
                <div class="text-6xl mb-4">🔔</div>
                <p class="text-lg font-semibold text-gray-700 mb-2">알림이 없어요</p>
                <p class="text-sm text-gray-500 mb-6">새로운 소식이 있으면 알려드릴게요!</p>
            </div>
        </main>
    </div>

    <!-- 📋 주문 내역 페이지 -->
    <div id="ordersPage" class="page">
        <!-- 상단 헤더 -->
        <header class="bg-white sticky top-0 z-20 border-b">
            <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
                <button onclick="closeOrders()" class="p-2 -ml-2">
                    <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                </button>
                <h2 class="text-lg font-bold">주문 내역</h2>
                <div class="w-10"></div>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 pb-20">
            <!-- 주문 목록 -->
            <section id="ordersList" class="py-4">
                <!-- 동적으로 생성 -->
            </section>

            <!-- 빈 주문 내역 -->
            <div id="emptyOrders" class="hidden py-20 text-center">
                <div class="text-6xl mb-4">📦</div>
                <p class="text-lg font-semibold text-gray-700 mb-2">주문 내역이 없어요</p>
                <p class="text-sm text-gray-500 mb-6">첫 주문을 시작해보세요!</p>
                <button onclick="goToFeed()" class="px-6 py-3 bg-orange-600 text-white font-semibold rounded-xl hover:bg-orange-700 transition">
                    쇼핑 시작하기
                </button>
            </div>
        </main>
    </div>

    <!-- 댓글 모달 -->
    <div id="commentModal" class="modal fixed inset-0 bg-black bg-opacity-50 z-50 items-end justify-center">
        <div class="modal-content bg-white rounded-t-3xl max-w-2xl w-full max-h-[70vh] overflow-y-auto">
            <div class="sticky top-0 bg-white border-b px-6 py-4 flex items-center justify-between">
                <h3 class="text-lg font-bold">댓글</h3>
                <button onclick="closeCommentModal()" class="p-1">
                    <svg class="w-6 h-6 text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>
            
            <div id="commentContent" class="p-6">
                <!-- 댓글 목록 -->
                <div class="space-y-4 mb-6">
                    <div class="flex gap-3">
                        <div class="w-10 h-10 rounded-full bg-gray-200 flex-shrink-0"></div>
                        <div class="flex-1">
                            <p class="font-semibold text-sm">user123</p>
                            <p class="text-sm text-gray-700 mt-1">정말 예쁘네요! 구매하고 싶어요 💕</p>
                            <div class="flex items-center gap-3 mt-2 text-xs text-gray-500">
                                <span>2시간 전</span>
                                <button class="hover:text-gray-700">답글</button>
                            </div>
                        </div>
                    </div>
                    <div class="flex gap-3">
                        <div class="w-10 h-10 rounded-full bg-gray-200 flex-shrink-0"></div>
                        <div class="flex-1">
                            <p class="font-semibold text-sm">shopping_lover</p>
                            <p class="text-sm text-gray-700 mt-1">가격대가 어떻게 되나요?</p>
                            <div class="flex items-center gap-3 mt-2 text-xs text-gray-500">
                                <span>5시간 전</span>
                                <button class="hover:text-gray-700">답글</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- 댓글 입력 -->
            <div class="sticky bottom-0 bg-white border-t p-4">
                <div class="flex gap-2">
                    <input type="text" placeholder="댓글을 입력하세요..." class="flex-1 px-4 py-2 bg-gray-100 rounded-full focus:outline-none focus:ring-2 focus:ring-orange-500">
                    <button class="px-6 py-2 bg-orange-600 text-white font-semibold rounded-full hover:bg-orange-700">
                        게시
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- 상품 상세 모달 -->
    <div id="productModal" class="modal fixed inset-0 bg-black bg-opacity-50 z-50 items-end justify-center p-4">
        <div class="modal-content bg-white rounded-t-3xl max-w-2xl w-full max-h-[85vh] overflow-y-auto">
            <div class="sticky top-0 bg-white border-b px-6 py-4 flex items-center justify-between">
                <h3 class="text-lg font-bold">상품 상세</h3>
                <button onclick="closeProductModal()" class="p-1">
                    <svg class="w-6 h-6 text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>
            
            <div id="modalContent" class="p-6"></div>
        </div>
    </div>

    <script data-cfasync="false" src="/cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js"></script><script>
        // ========== 데이터 ==========
        const products = [
            {
                id: 1,
                seller: { username: 'modern_living', name: '모던리빙', avatar: '🛋️', avatarBg: 'from-slate-500 to-gray-600' },
                image: { 
                    url: 'https://images.unsplash.com/photo-1555041469-a586c61ea9bc?w=800&h=800&fit=crop',
                    emoji: '🛋️', 
                    gradient: 'from-stone-200 to-neutral-300' 
                },
                title: '모던 패브릭 소파',
                price: 389000,
                likes: 156,
                comments: 34,
                category: 'home',
                tags: ['#소파', '#모던', '#거실'],
                isLiked: false
            },
            {
                id: 2,
                seller: { username: 'wood_craft', name: '우드크래프트', avatar: '🪵', avatarBg: 'from-amber-600 to-orange-700' },
                image: { 
                    url: 'https://images.unsplash.com/photo-1503602642458-232111445657?w=800&h=800&fit=crop',
                    emoji: '🪑', 
                    gradient: 'from-amber-100 to-yellow-200' 
                },
                title: '원목 다이닝 체어',
                price: 125000,
                likes: 243,
                comments: 52,
                category: 'home',
                tags: ['#의자', '#원목', '#북유럽'],
                isLiked: false
            },
            {
                id: 3,
                seller: { username: 'minimal_home', name: '미니멀홈', avatar: '🏠', avatarBg: 'from-teal-500 to-cyan-600' },
                image: { 
                    url: 'https://images.unsplash.com/photo-1485955900006-10f4d324d411?w=800&h=800&fit=crop',
                    emoji: '🪴', 
                    gradient: 'from-green-200 to-emerald-300' 
                },
                title: '세라믹 화분 세트',
                price: 45000,
                likes: 328,
                comments: 67,
                category: 'home',
                tags: ['#화분', '#세라믹', '#인테리어'],
                isLiked: false
            },
            {
                id: 4,
                seller: { username: 'light_studio', name: '라이트스튜디오', avatar: '💡', avatarBg: 'from-yellow-500 to-amber-600' },
                image: { 
                    url: 'https://images.unsplash.com/photo-1507473885765-e6ed057f782c?w=800&h=800&fit=crop',
                    emoji: '💡', 
                    gradient: 'from-yellow-100 to-amber-200' 
                },
                title: '무드등 플로어 램프',
                price: 89000,
                likes: 192,
                comments: 28,
                category: 'home',
                tags: ['#조명', '#무드등', '#감성'],
                isLiked: false
            },
            {
                id: 5,
                seller: { username: 'ceramic_studio', name: '세라믹스튜디오', avatar: '🏺', avatarBg: 'from-rose-500 to-pink-600' },
                image: { 
                    url: 'https://images.unsplash.com/photo-1578500494198-246f612d3b3d?w=800&h=800&fit=crop',
                    emoji: '🏺', 
                    gradient: 'from-rose-100 to-pink-200' 
                },
                title: '핸드메이드 세라믹 화병',
                price: 52000,
                likes: 267,
                comments: 41,
                category: 'home',
                tags: ['#화병', '#세라믹', '#수제'],
                isLiked: false
            },
            {
                id: 6,
                seller: { username: 'textile_house', name: '텍스타일하우스', avatar: '🧶', avatarBg: 'from-indigo-500 to-purple-600' },
                image: { 
                    url: 'https://images.unsplash.com/photo-1522771739844-6a9f6d5f14af?w=800&h=800&fit=crop',
                    emoji: '🛏️', 
                    gradient: 'from-indigo-100 to-purple-200' 
                },
                title: '린넨 침구 세트',
                price: 78000,
                likes: 184,
                comments: 39,
                category: 'home',
                tags: ['#침구', '#린넨', '#침실'],
                isLiked: false
            }
        ];

        const sellers = {
            'modern_living': {
                username: 'modern_living',
                name: '모던리빙',
                avatar: '🛋️',
                avatarBg: 'from-slate-500 to-gray-600',
                bio: '공간을 완성하는 모던 퍼니처 🛋️\n감각적인 디자인과 실용성을 담았습니다',
                followers: '3.2k',
                sales: 892,
                rating: 4.9,
                instagram: 'modern_living',
                notice: {
                    title: '🎉 신규 입점 기념 할인',
                    content: '소파/테이블 15% 할인 + 무료배송 (3월 15일까지)'
                }
            },
            'wood_craft': {
                username: 'wood_craft',
                name: '우드크래프트',
                avatar: '🪵',
                avatarBg: 'from-amber-600 to-orange-700',
                bio: '자연을 담은 원목 가구 🪵\n장인이 직접 제작하는 수제 가구',
                followers: '2.8k',
                sales: 654,
                rating: 4.8,
                instagram: 'wood_craft_kr',
                notice: {
                    title: '📦 주문 제작 안내',
                    content: '모든 제품은 주문 후 7-10일 소요됩니다'
                }
            },
            'minimal_home': {
                username: 'minimal_home',
                name: '미니멀홈',
                avatar: '🏠',
                avatarBg: 'from-teal-500 to-cyan-600',
                bio: '공간에 여백을 더하는 미니멀 디자인 🏠\n심플한 라이프스타일을 제안합니다',
                followers: '4.1k',
                sales: 1243,
                rating: 4.9,
                instagram: 'minimal_home',
                notice: {
                    title: '🌿 신제품 출시',
                    content: '봄맞이 화분 컬렉션 공개!'
                }
            },
            'light_studio': {
                username: 'light_studio',
                name: '라이트스튜디오',
                avatar: '💡',
                avatarBg: 'from-yellow-500 to-amber-600',
                bio: '빛으로 공간을 디자인하다 💡\n감성 조명 전문 브랜드',
                followers: '1.9k',
                sales: 567,
                rating: 4.7,
                instagram: 'light_studio',
                notice: {
                    title: '✨ 시즌 오프 세일',
                    content: '조명 전 품목 20-30% 할인 중'
                }
            },
            'minzi_shop': {
                username: 'minzi_shop',
                name: '민지의 액세서리',
                avatar: '💍',
                avatarBg: 'from-pink-500 to-purple-600',
                bio: '일상을 빛내는 미니멀 액세서리 💍\n하나하나 정성스럽게 제작하고 있어요',
                followers: '2.4k',
                sales: 487,
                rating: 4.8,
                instagram: 'minzi_shop',
                notice: {
                    title: '🎉 오픈 기념 할인 중!',
                    content: '전 상품 20% 할인 + 무료배송 (2월 28일까지)'
                }
            },
            'beauty_jane': {
                username: 'beauty_jane',
                name: '제인의 뷰티',
                avatar: '🧴',
                avatarBg: 'from-yellow-500 to-orange-600',
                bio: '자연주의 수제 뷰티 제품 🌿\n피부에 좋은 천연 성분만 사용해요',
                followers: '3.1k',
                sales: 612,
                rating: 4.9,
                instagram: 'beauty_jane',
                notice: {
                    title: '🎁 신규 상품 출시!',
                    content: '라벤더 립밤 신제품 20% 할인'
                }
            },
            'pearl_necklace': {
                username: 'pearl_necklace',
                name: '진주 목걸이 공방',
                avatar: '📿',
                avatarBg: 'from-blue-500 to-indigo-600',
                bio: '천연 진주로 만드는 특별한 순간 ✨\n결혼식, 돌잔치 등 특별한 날을 위한 주얼리',
                followers: '1.8k',
                sales: 324,
                rating: 4.9,
                instagram: 'pearl_necklace',
                notice: {
                    title: '💍 맞춤 제작 가능',
                    content: 'DM으로 문의주시면 원하시는 디자인으로 제작해드려요'
                }
            },
            'daily_tshirt': {
                username: 'daily_tshirt',
                name: '데일리 티셔츠',
                avatar: '👕',
                avatarBg: 'from-green-500 to-teal-600',
                bio: '편안한 일상복 👕\n매일 입고 싶은 베이직 아이템',
                followers: '4.2k',
                sales: 891,
                rating: 4.7,
                instagram: 'daily_tshirt',
                notice: {
                    title: '🚚 빠른 배송',
                    content: '당일 오후 2시 이전 주문 시 당일 출고!'
                }
            }
        };

        const sellerProducts = {
            'minzi_shop': [
                {
                    id: 1,
                    name: '실버 반지 세트',
                    price: 29900,
                    emoji: '💍',
                    gradient: 'from-pink-200 to-purple-200',
                    shortDesc: '데일리 착용 가능',
                    description: '데일리로 착용하기 좋은 미니멀 디자인의 실버 반지 세트입니다. 3개 구성으로 다양하게 연출할 수 있어요.',
                    details: ['소재: 92.5% 실버', '사이즈: 프리 (조절 가능)', '세트 구성: 3개']
                },
                {
                    id: 2,
                    name: '천연 진주 목걸이',
                    price: 45000,
                    emoji: '📿',
                    gradient: 'from-yellow-200 to-orange-200',
                    shortDesc: '특별한 날을 위한',
                    description: '천연 담수 진주로 제작한 우아한 목걸이입니다. 특별한 날이나 포멀한 자리에 완벽해요.',
                    details: ['소재: 천연 담수진주', '길이: 42cm (조절 가능)', '진주 크기: 7-8mm']
                },
                {
                    id: 3,
                    name: '골드 드롭 귀걸이',
                    price: 35900,
                    emoji: '👂',
                    gradient: 'from-blue-200 to-indigo-200',
                    shortDesc: '14K 골드 소재',
                    description: '14K 골드로 제작한 드롭 스타일 귀걸이입니다. 우아하고 세련된 디자인이에요.',
                    details: ['소재: 14K 골드', '타입: 침 귀걸이', '길이: 약 3cm']
                },
                {
                    id: 4,
                    name: '큐빅 팔찌',
                    price: 27000,
                    emoji: '💎',
                    gradient: 'from-rose-200 to-pink-200',
                    shortDesc: '화려한 디자인',
                    description: '화려한 큐빅이 박힌 팔찌입니다. 포인트 아이템으로 완벽해요.',
                    details: ['소재: 실버 + 큐빅', '길이: 17cm (조절 가능)', '큐빅: AAA급']
                }
            ],
            'beauty_jane': [
                {
                    id: 1,
                    name: '수제 립밤',
                    price: 15000,
                    emoji: '💄',
                    gradient: 'from-rose-200 to-pink-200',
                    shortDesc: '촉촉한 보습',
                    description: '천연 성분으로 만든 수제 립밤입니다. 시어버터와 비타민E가 풍부해요.',
                    details: ['천연 성분 100%', '용량: 15g', '향: 라벤더/무향 선택']
                },
                {
                    id: 2,
                    name: '시그니처 퍼퓸',
                    price: 42000,
                    emoji: '🌸',
                    gradient: 'from-purple-200 to-pink-200',
                    shortDesc: '은은한 플로럴',
                    description: '은은한 플로럴 향의 시그니처 향수입니다. 지속력이 뛰어나요.',
                    details: ['용량: 50ml', '향: 플로럴 계열', '지속시간: 6-8시간']
                }
            ],
            'pearl_necklace': [
                {
                    id: 1,
                    name: '천연 진주 목걸이',
                    price: 45000,
                    emoji: '📿',
                    gradient: 'from-yellow-200 to-orange-200',
                    shortDesc: '우아한 디자인',
                    description: '천연 담수 진주로 제작한 우아한 목걸이입니다.',
                    details: ['소재: 천연 담수진주', '길이: 42cm', '진주 크기: 7-8mm']
                }
            ],
            'daily_tshirt': [
                {
                    id: 1,
                    name: '오버핏 베이직 티',
                    price: 23900,
                    emoji: '👕',
                    gradient: 'from-blue-200 to-cyan-200',
                    shortDesc: '편안한 착용감',
                    description: '매일 입고 싶은 오버핏 베이직 티셔츠입니다.',
                    details: ['소재: 면 100%', '사이즈: Free', '색상: 화이트/블랙/그레이']
                }
            ]
        };

        // ========== 전역 변수 ==========
        let currentCategory = 'all';
        let currentSeller = null;
        let currentProducts = [];
        let currentLoginTab = 'buyer';
        let checkoutData = {
            product: null,
            quantity: 1,
            price: 0
        };
        let cartItems = []; // 장바구니
        let orderHistory = []; // 주문 내역
        let likedProducts = []; // 찜한 상품
        let notifications = []; // 알림

        // ========== 로그인 탭 전환 ==========
        function switchLoginTab(tab) {
            currentLoginTab = tab;
            
            const buyerTab = document.getElementById('buyerTab');
            const sellerTab = document.getElementById('sellerTab');
            const indicator = document.getElementById('loginTabIndicator');
            
            if (tab === 'buyer') {
                buyerTab.classList.remove('text-gray-400');
                buyerTab.classList.add('text-gray-900');
                sellerTab.classList.remove('text-gray-900');
                sellerTab.classList.add('text-gray-400');
                indicator.style.left = '0';
                indicator.style.width = '50%';
            } else {
                sellerTab.classList.remove('text-gray-400');
                sellerTab.classList.add('text-gray-900');
                buyerTab.classList.remove('text-gray-900');
                buyerTab.classList.add('text-gray-400');
                indicator.style.left = '50%';
                indicator.style.width = '50%';
            }
            
            const buyerContent = document.getElementById('buyerContent');
            const sellerContent = document.getElementById('sellerContent');
            
            if (tab === 'buyer') {
                buyerContent.classList.add('active');
                sellerContent.classList.remove('active');
            } else {
                sellerContent.classList.add('active');
                buyerContent.classList.remove('active');
            }
        }

        // ========== 로그인 처리 ==========
        function loginWith(provider, userType) {
            console.log(`${userType}가 ${provider}로 로그인 시도`);
            
            // 모든 페이지 숨기기
            const allPages = document.querySelectorAll('.page');
            allPages.forEach(page => page.classList.remove('active'));
            
            const loginPage = document.getElementById('loginPage');
            
            if (loginPage) loginPage.classList.remove('active');
            
            if (userType === 'seller') {
                // 판매자는 대시보드로
                const dashboardPage = document.getElementById('sellerDashboard');
                if (dashboardPage) {
                    dashboardPage.classList.add('active');
                    console.log('판매자 대시보드 활성화됨');
                } else {
                    console.error('판매자 대시보드를 찾을 수 없습니다!');
                }
            } else {
                // 구매자는 피드로
                const feedPage = document.getElementById('feedPage');
                if (feedPage) {
                    feedPage.classList.add('active');
                    console.log('피드 페이지 활성화됨');
                    renderFeed();
                } else {
                    console.error('피드 페이지를 찾을 수 없습니다!');
                }
            }
            
            window.scrollTo({ top: 0 });
        }

        // ========== 로그아웃 ==========
        function logout() {
            const confirmed = confirm('🍊 ORANGO\n\n로그아웃 하시겠습니까?');
            if (confirmed) {
                document.getElementById('feedPage').classList.remove('active');
                document.getElementById('storePage').classList.remove('active');
                document.getElementById('checkoutPage').classList.remove('active');
                document.getElementById('myPage').classList.remove('active');
                document.getElementById('loginPage').classList.add('active');
                window.scrollTo({ top: 0 });
            }
        }

        // ========== MY 페이지 ==========
        function goToMyPage() {
            document.getElementById('feedPage').classList.remove('active');
            document.getElementById('storePage').classList.remove('active');
            document.getElementById('checkoutPage').classList.remove('active');
            document.getElementById('searchPage').classList.remove('active');
            document.getElementById('explorePage').classList.remove('active');
            document.getElementById('showcasePage').classList.remove('active');
            document.getElementById('myPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function goToFeedFromMy() {
            document.getElementById('myPage').classList.remove('active');
            document.getElementById('feedPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function goToFeed() {
            document.getElementById('searchPage').classList.remove('active');
            document.getElementById('explorePage').classList.remove('active');
            document.getElementById('showcasePage').classList.remove('active');
            document.getElementById('myPage').classList.remove('active');
            document.getElementById('feedPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        // ========== 검색 페이지 ==========
        function goToSearchPage() {
            document.getElementById('feedPage').classList.remove('active');
            document.getElementById('explorePage').classList.remove('active');
            document.getElementById('myPage').classList.remove('active');
            document.getElementById('searchPage').classList.add('active');
            window.scrollTo({ top: 0 });
            
            // 검색창 포커스
            setTimeout(() => {
                document.getElementById('searchInput').focus();
            }, 100);
        }

        function closeSearch() {
            document.getElementById('searchPage').classList.remove('active');
            document.getElementById('feedPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function goToFeedFromSearch() {
            document.getElementById('searchPage').classList.remove('active');
            document.getElementById('feedPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function handleSearch(event) {
            if (event.key === 'Enter') {
                const keyword = event.target.value.trim();
                if (keyword) {
                    searchKeyword(keyword);
                }
            }
        }

        function searchKeyword(keyword) {
            console.log('검색:', keyword);
            
            // 검색 결과 필터링
            const searchResults = products.filter(product => 
                product.title.toLowerCase().includes(keyword.toLowerCase()) ||
                product.seller.name.toLowerCase().includes(keyword.toLowerCase()) ||
                product.tags.some(tag => tag.toLowerCase().includes(keyword.toLowerCase()))
            );
            
            // 최근 검색어/인기 검색어 섹션 숨기기
            document.getElementById('recentSearchSection').style.display = 'none';
            document.querySelector('#searchPage section.px-4.py-5.bg-white').style.display = 'none';
            
            // 검색 결과 섹션 표시
            const resultSection = document.getElementById('searchResultSection');
            resultSection.classList.remove('hidden');
            
            // 검색 결과 개수 표시
            document.getElementById('searchResultCount').textContent = `${searchResults.length}개`;
            
            // 검색 결과 렌더링
            const resultList = document.getElementById('searchResultList');
            if (searchResults.length === 0) {
                resultList.innerHTML = `
                    <div class="col-span-2 py-20 text-center text-gray-500">
                        <div class="text-5xl mb-4">🔍</div>
                        <p class="font-semibold mb-2">검색 결과가 없습니다</p>
                        <p class="text-sm">다른 검색어를 입력해보세요</p>
                    </div>
                `;
            } else {
                resultList.innerHTML = searchResults.map(product => `
                    <article class="bg-white rounded-xl overflow-hidden shadow-sm cursor-pointer" onclick="goToSellerPage('${product.seller.username}')">
                        <div class="relative aspect-square bg-gradient-to-br ${product.image.gradient} flex items-center justify-center">
                            <div class="text-7xl">${product.image.emoji}</div>
                        </div>
                        <div class="p-3">
                            <h3 class="font-semibold text-sm mb-1 line-clamp-2">${product.title}</h3>
                            <p class="text-lg font-bold text-orange-600">${product.price.toLocaleString()}원</p>
                            <p class="text-xs text-gray-500 mt-1">@${product.seller.username}</p>
                        </div>
                    </article>
                `).join('');
            }
            
            // 검색창에 검색어 입력
            document.getElementById('searchInput').value = keyword;
        }

        function clearRecentSearch() {
            if (confirm('최근 검색어를 모두 삭제하시겠습니까?')) {
                document.getElementById('recentSearchList').innerHTML = '<p class="text-sm text-gray-500 py-4">최근 검색어가 없습니다</p>';
            }
        }

        // ========== 탐색 페이지 ==========
        function goToExplorePage() {
            document.getElementById('feedPage').classList.remove('active');
            document.getElementById('searchPage').classList.remove('active');
            document.getElementById('showcasePage').classList.remove('active');
            document.getElementById('myPage').classList.remove('active');
            document.getElementById('explorePage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function goToFeedFromExplore() {
            document.getElementById('explorePage').classList.remove('active');
            document.getElementById('feedPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function exploreCategoryFilter(category) {
            // 탐색 페이지에서 카테고리 선택 시 피드로 이동하고 필터링
            currentCategory = category;
            
            document.getElementById('explorePage').classList.remove('active');
            document.getElementById('feedPage').classList.add('active');
            
            // 피드의 카테고리 탭 업데이트
            document.querySelectorAll('[data-category]').forEach(tab => {
                if (tab.dataset.category === category) {
                    tab.classList.add('tab-active', 'text-orange-600');
                    tab.classList.remove('text-gray-600');
                } else {
                    tab.classList.remove('tab-active', 'text-orange-600');
                    tab.classList.add('text-gray-600');
                }
            });
            
            renderFeed();
            window.scrollTo({ top: 0 });
        }

        // ========== 쇼케이스 페이지 ==========
        const showcaseVideos = [
            {
                id: 1,
                seller: sellers['modern_living'],
                username: 'modern_living',
                gradient: 'from-slate-500 to-gray-600',
                type: 'behind', // 제작 과정
                description: '🛋️ 오늘 완성한 소파 납품 준비!\n\n포장부터 배송까지\n모든 과정을 직접 관리합니다\n\n고객님께 완벽한 상태로 전달하기 위해\n꼼꼼하게 체크하고 있어요 ✨',
                likes: 892,
                comments: 54,
                isLiked: false,
                isFollowing: false,
                topProducts: [
                    { emoji: '🛋️', name: '모던 패브릭 소파', price: 389000 }
                ]
            },
            {
                id: 2,
                seller: sellers['wood_craft'],
                username: 'wood_craft',
                gradient: 'from-amber-600 to-orange-700',
                type: 'process', // 제작 과정
                description: '🪵 원목 의자 제작 과정\n\n나무 고르기부터 마감까지\n장인이 직접 손으로 만듭니다\n\n하나하나 정성스럽게\n7일간의 제작 과정을 거쳐요',
                likes: 1456,
                comments: 89,
                isLiked: false,
                isFollowing: false,
                topProducts: [
                    { emoji: '🪑', name: '원목 다이닝 체어', price: 125000 }
                ]
            },
            {
                id: 3,
                seller: sellers['minimal_home'],
                username: 'minimal_home',
                gradient: 'from-teal-500 to-cyan-600',
                type: 'daily', // 하루 기록
                description: '🪴 오늘의 작업실\n\n신상 화분 언박싱 중이에요!\n고객님들께 보내드릴 제품들\n하나하나 검수하고 있어요\n\n불량 제로 도전! 💪',
                likes: 2134,
                comments: 123,
                isLiked: false,
                isFollowing: false,
                topProducts: [
                    { emoji: '🪴', name: '세라믹 화분 세트', price: 45000 }
                ]
            },
            {
                id: 4,
                seller: sellers['ceramic_studio'],
                username: 'ceramic_studio',
                gradient: 'from-rose-500 to-pink-600',
                type: 'fail', // 실패 스토리
                description: '🏺 실패한 시제품 공개\n\n가격을 낮추려고 시도했다가\n품질이 떨어져서 폐기했어요\n\n저희는 퀄리티를 타협하지 않습니다\n그래서 이 가격이에요 ✨',
                likes: 3421,
                comments: 234,
                isLiked: false,
                isFollowing: false,
                topProducts: [
                    { emoji: '🏺', name: '핸드메이드 세라믹 화병', price: 52000 }
                ]
            },
            {
                id: 5,
                seller: sellers['minzi_shop'],
                username: 'minzi_shop',
                gradient: 'from-pink-500 to-purple-600',
                type: 'intro', // 브랜드 소개
                description: '안녕하세요! 하나하나 정성스럽게 만드는\n미니멀 액세서리 전문점이에요 💍\n\n데일리로 착용하기 좋은\n세련된 디자인을 선보입니다',
                likes: 1234,
                comments: 89,
                isLiked: false,
                isFollowing: false,
                topProducts: [
                    { emoji: '💍', name: '실버 반지', price: 29900 },
                    { emoji: '📿', name: '진주 목걸이', price: 45000 },
                    { emoji: '👂', name: '골드 귀걸이', price: 35900 }
                ]
            },
            {
                id: 6,
                seller: sellers['beauty_jane'],
                username: 'beauty_jane',
                gradient: 'from-yellow-500 to-orange-600',
                type: 'intro',
                description: '자연주의 수제 뷰티 제품 🌿\n피부에 좋은 천연 성분만 사용해요\n\n매일 사용하고 싶은\n건강한 뷰티 아이템을 만듭니다',
                likes: 2341,
                comments: 156,
                isLiked: false,
                isFollowing: false,
                topProducts: [
                    { emoji: '💄', name: '수제 립밤', price: 15000 },
                    { emoji: '🌸', name: '시그니처 퍼퓸', price: 42000 },
                    { emoji: '🧴', name: '페이스 크림', price: 38000 }
                ]
            },
            {
                id: 7,
                seller: sellers['pearl_necklace'],
                username: 'pearl_necklace',
                gradient: 'from-blue-500 to-indigo-600',
                type: 'intro',
                description: '천연 진주로 만드는 특별한 순간 ✨\n결혼식, 돌잔치 등\n특별한 날을 위한 주얼리\n\n평생 간직할 소중한 추억을 선물해요',
                likes: 891,
                comments: 67,
                isLiked: false,
                isFollowing: false,
                topProducts: [
                    { emoji: '📿', name: '천연 진주 목걸이', price: 45000 },
                    { emoji: '💎', name: '진주 귀걸이', price: 38000 },
                    { emoji: '👑', name: '진주 팔찌', price: 52000 }
                ]
            },
            {
                id: 4,
                seller: sellers['daily_tshirt'],
                username: 'daily_tshirt',
                gradient: 'from-green-500 to-teal-600',
                type: 'intro',
                description: '편안한 일상복 👕\n매일 입고 싶은 베이직 아이템\n\n면 100% 소재로\n하루종일 편안한 착용감을 선사해요',
                likes: 3142,
                comments: 234,
                isLiked: false,
                isFollowing: false,
                topProducts: [
                    { emoji: '👕', name: '오버핏 티', price: 23900 },
                    { emoji: '👖', name: '와이드 팬츠', price: 35000 },
                    { emoji: '🧥', name: '후드 집업', price: 42000 }
                ]
            }
        ];

        let currentShowcaseIndex = 0;
        let showcaseTouchStartY = 0;
        let showcaseTouchEndY = 0;

        function goToShowcasePage() {
            document.getElementById('feedPage').classList.remove('active');
            document.getElementById('searchPage').classList.remove('active');
            document.getElementById('explorePage').classList.remove('active');
            document.getElementById('myPage').classList.remove('active');
            document.getElementById('showcasePage').classList.add('active');
            
            // 쇼케이스 렌더링
            renderShowcases();
            
            window.scrollTo({ top: 0 });
        }

        function goToFeedFromShowcase() {
            document.getElementById('showcasePage').classList.remove('active');
            document.getElementById('feedPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function renderShowcases() {
            const container = document.getElementById('showcaseContainer');
            
            container.innerHTML = showcaseVideos.map((video, index) => `
                <div class="showcase-item ${index === 0 ? 'active' : ''}" data-index="${index}" style="height: calc(100vh - 68px);">
                    <!-- 비디오 배경 -->
                    <div class="absolute inset-0 bg-gradient-to-br ${video.gradient} flex items-center justify-center">
                        ${index === 0 ? `
                        <!-- 첫 화면 - 원래 디자인 -->
                        <div class="w-full h-full flex flex-col items-center justify-center text-white px-6 relative">
                            <!-- 재생/일시정지 버튼 (중앙) -->
                            <button onclick="togglePlayPause(${index})" id="playBtn${index}" class="absolute inset-0 flex items-center justify-center z-10">
                                <div id="playIcon${index}" class="w-20 h-20 bg-white/30 backdrop-blur-sm rounded-full flex items-center justify-center opacity-0 hover:opacity-100 transition-opacity">
                                    <svg class="w-10 h-10 text-white" fill="currentColor" viewBox="0 0 20 20">
                                        <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd"></path>
                                    </svg>
                                </div>
                            </button>

                            <div class="text-8xl mb-6">🎥</div>
                            <p class="text-2xl font-bold mb-2">${video.seller.name}</p>
                            <p class="text-sm text-gray-300 mb-8">@${video.username}</p>
                            <div class="max-w-md px-6 text-center">
                                <p class="text-lg leading-relaxed mb-6 whitespace-pre-line">${video.description}</p>
                            </div>
                            <button onclick="goToSellerPage('${video.username}')" class="px-8 py-3 bg-white text-gray-900 font-bold rounded-full hover:bg-gray-100 transition">
                                상점 방문하기
                            </button>
                        </div>
                        ` : `
                        <!-- 두 번째부터는 빈 화면 (비디오만) -->
                        <div class="w-full h-full relative"></div>
                        `}

                        <!-- 상단 판매자 정보 -->
                        <div class="absolute top-4 left-4 right-4 flex items-center justify-between z-20">
                            <div class="flex items-center gap-3">
                                <div class="w-12 h-12 rounded-full bg-gradient-to-br ${video.seller.avatarBg} flex items-center justify-center text-2xl">
                                    ${video.seller.avatar}
                                </div>
                                <div>
                                    <p class="font-bold text-white text-sm">${video.seller.name}</p>
                                    <p class="text-xs text-white/80">2시간 전</p>
                                </div>
                            </div>
                            <button onclick="toggleFollow(${index})" id="followBtn${index}" class="px-4 py-1.5 ${video.isFollowing ? 'bg-gray-400' : 'bg-orange-600'} text-white text-sm font-bold rounded-full transition">
                                ${video.isFollowing ? '팔로잉' : '팔로우'}
                            </button>
                        </div>

                        <!-- 우측 액션 버튼 -->
                        <div class="absolute bottom-24 right-4 flex flex-col gap-6 z-20">
                            <!-- 좋아요 -->
                            <button onclick="toggleShowcaseLike(${index})" class="flex flex-col items-center gap-1">
                                <div id="likeBtn${index}" class="w-12 h-12 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center transition">
                                    <svg class="w-6 h-6 text-white" fill="${video.isLiked ? 'currentColor' : 'none'}" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path>
                                    </svg>
                                </div>
                                <span id="likeCount${index}" class="text-white text-xs font-semibold">${formatNumber(video.likes)}</span>
                            </button>

                            <!-- 댓글 -->
                            <button onclick="openCommentModal(${index})" class="flex flex-col items-center gap-1">
                                <div class="w-12 h-12 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center">
                                    <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"></path>
                                    </svg>
                                </div>
                                <span class="text-white text-xs font-semibold">${video.comments}</span>
                            </button>

                            <!-- 공유 -->
                            <button onclick="shareShowcase(${index})" class="flex flex-col items-center gap-1">
                                <div class="w-12 h-12 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center">
                                    <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8.684 13.342C8.886 12.938 9 12.482 9 12c0-.482-.114-.938-.316-1.342m0 2.684a3 3 0 110-2.684m0 2.684l6.632 3.316m-6.632-6l6.632-3.316m0 0a3 3 0 105.367-2.684 3 3 0 00-5.367 2.684zm0 9.316a3 3 0 105.368 2.684 3 3 0 00-5.368-2.684z"></path>
                                    </svg>
                                </div>
                                <span class="text-white text-xs font-semibold">공유</span>
                            </button>
                        </div>

                        <!-- 하단 진행 바 -->
                        <div class="absolute bottom-20 left-4 right-4 z-20">
                            <div class="bg-white/30 rounded-full h-1 overflow-hidden">
                                <div id="progressBar${index}" class="bg-white h-full w-0 transition-all duration-100"></div>
                            </div>
                        </div>

                        <!-- 스와이프 인디케이터 -->
                        ${index === 0 ? `
                        <div class="absolute bottom-6 left-1/2 -translate-x-1/2 text-white text-xs flex items-center gap-2 animate-bounce z-20">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path>
                            </svg>
                            <span>스와이프하여 다음 영상</span>
                        </div>
                        ` : ''}
                    </div>
                </div>
            `).join('');

            // 터치 이벤트 추가
            container.addEventListener('touchstart', handleShowcaseTouchStart, { passive: true });
            container.addEventListener('touchend', handleShowcaseTouchEnd, { passive: true });

            // 자동 진행 바 시작
            startProgressBar(0);
        }

        function handleShowcaseTouchStart(e) {
            showcaseTouchStartY = e.touches[0].clientY;
        }

        function handleShowcaseTouchEnd(e) {
            showcaseTouchEndY = e.changedTouches[0].clientY;
            handleShowcaseSwipe();
        }

        function handleShowcaseSwipe() {
            const swipeDistance = showcaseTouchStartY - showcaseTouchEndY;
            const minSwipeDistance = 50;

            if (Math.abs(swipeDistance) > minSwipeDistance) {
                if (swipeDistance > 0) {
                    // 위로 스와이프 - 다음 비디오
                    nextShowcase();
                } else {
                    // 아래로 스와이프 - 이전 비디오
                    prevShowcase();
                }
            }
        }

        function nextShowcase() {
            if (currentShowcaseIndex < showcaseVideos.length - 1) {
                currentShowcaseIndex++;
                switchShowcase(currentShowcaseIndex);
            }
        }

        function prevShowcase() {
            if (currentShowcaseIndex > 0) {
                currentShowcaseIndex--;
                switchShowcase(currentShowcaseIndex);
            }
        }

        function switchShowcase(index) {
            const container = document.getElementById('showcaseContainer');
            const items = container.querySelectorAll('.showcase-item');
            
            items.forEach((item, i) => {
                if (i === index) {
                    item.style.transform = 'translateY(0)';
                    item.style.opacity = '1';
                } else if (i < index) {
                    item.style.transform = 'translateY(-100%)';
                    item.style.opacity = '0';
                } else {
                    item.style.transform = 'translateY(100%)';
                    item.style.opacity = '0';
                }
            });

            startProgressBar(index);
        }

        function startProgressBar(index) {
            const progressBar = document.getElementById(`progressBar${index}`);
            if (!progressBar) return;

            let progress = 0;
            const interval = setInterval(() => {
                progress += 1;
                progressBar.style.width = progress + '%';

                if (progress >= 100) {
                    clearInterval(interval);
                    // 자동으로 다음 비디오로
                    if (index < showcaseVideos.length - 1) {
                        setTimeout(() => {
                            nextShowcase();
                        }, 300);
                    }
                }
            }, 100); // 10초 동안 진행
        }

        function togglePlayPause(index) {
            const icon = document.getElementById(`playIcon${index}`);
            icon.style.opacity = icon.style.opacity === '1' ? '0' : '1';
            
            setTimeout(() => {
                icon.style.opacity = '0';
            }, 1000);
        }

        function toggleShowcaseLike(index) {
            const video = showcaseVideos[index];
            video.isLiked = !video.isLiked;
            
            const likeBtn = document.getElementById(`likeBtn${index}`);
            const likeCount = document.getElementById(`likeCount${index}`);
            const svg = likeBtn.querySelector('svg');
            
            if (video.isLiked) {
                video.likes++;
                svg.setAttribute('fill', 'currentColor');
                likeBtn.classList.add('animate-pulse');
                setTimeout(() => likeBtn.classList.remove('animate-pulse'), 500);
            } else {
                video.likes--;
                svg.setAttribute('fill', 'none');
            }
            
            likeCount.textContent = formatNumber(video.likes);
        }

        function toggleFollow(index) {
            const video = showcaseVideos[index];
            video.isFollowing = !video.isFollowing;
            
            const followBtn = document.getElementById(`followBtn${index}`);
            followBtn.textContent = video.isFollowing ? '팔로잉' : '팔로우';
            followBtn.className = `px-4 py-1.5 ${video.isFollowing ? 'bg-gray-400' : 'bg-orange-600'} text-white text-sm font-bold rounded-full transition`;
        }

        function openCommentModal(index) {
            const modal = document.getElementById('commentModal');
            modal.classList.add('active');
            document.body.style.overflow = 'hidden';
        }

        function closeCommentModal() {
            const modal = document.getElementById('commentModal');
            modal.classList.remove('active');
            document.body.style.overflow = '';
        }

        function shareShowcase(index) {
            const video = showcaseVideos[index];
            if (navigator.share) {
                navigator.share({
                    title: video.seller.name + ' 쇼케이스',
                    text: video.description.split('\n')[0],
                    url: window.location.href
                });
            } else {
                alert('🍊 공유하기\n\n링크가 복사되었습니다!');
            }
        }

        function formatNumber(num) {
            if (num >= 1000) {
                return (num / 1000).toFixed(1) + 'k';
            }
            return num.toString();
        }

        function playShowcase(sellerUsername) {
            // 해당 판매자 쇼케이스로 이동
            const index = showcaseVideos.findIndex(v => v.username === sellerUsername);
            if (index !== -1) {
                currentShowcaseIndex = index;
                switchShowcase(index);
            }
        }

        // ========== 장바구니 ==========
        function goToCart() {
            document.getElementById('feedPage').classList.remove('active');
            document.getElementById('myPage').classList.remove('active');
            document.getElementById('cartPage').classList.add('active');
            
            renderCart();
            window.scrollTo({ top: 0 });
        }

        function closeCart() {
            document.getElementById('cartPage').classList.remove('active');
            document.getElementById('myPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function renderCart() {
            const cartItemsContainer = document.getElementById('cartItems');
            const emptyCart = document.getElementById('emptyCart');
            const cartFooter = document.getElementById('cartFooter');

            if (cartItems.length === 0) {
                cartItemsContainer.innerHTML = '';
                emptyCart.classList.remove('hidden');
                cartFooter.classList.add('hidden');
                return;
            }

            emptyCart.classList.add('hidden');
            cartFooter.classList.remove('hidden');

            cartItemsContainer.innerHTML = cartItems.map((item, index) => `
                <div class="bg-white rounded-xl p-4 mb-3 border">
                    <div class="flex gap-4">
                        <div class="w-24 h-24 rounded-xl bg-gradient-to-br ${item.product.gradient} flex items-center justify-center flex-shrink-0">
                            <div class="text-4xl">${item.product.emoji}</div>
                        </div>
                        <div class="flex-1">
                            <p class="font-semibold mb-1">${item.product.name}</p>
                            <p class="text-sm text-gray-500 mb-2">${item.seller.name}</p>
                            <p class="text-lg font-bold text-orange-600">${item.product.price.toLocaleString()}원</p>
                        </div>
                        <button onclick="removeFromCart(${index})" class="self-start p-2">
                            <svg class="w-5 h-5 text-gray-400 hover:text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                            </svg>
                        </button>
                    </div>
                    <div class="flex items-center justify-between mt-4 pt-4 border-t">
                        <div class="flex items-center gap-3">
                            <button onclick="updateCartQuantity(${index}, -1)" class="w-8 h-8 border border-gray-300 rounded-lg flex items-center justify-center hover:bg-gray-50">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 12H4"></path>
                                </svg>
                            </button>
                            <span class="w-12 text-center font-semibold">${item.quantity}</span>
                            <button onclick="updateCartQuantity(${index}, 1)" class="w-8 h-8 border border-gray-300 rounded-lg flex items-center justify-center hover:bg-gray-50">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path>
                                </svg>
                            </button>
                        </div>
                        <p class="text-lg font-bold">${(item.product.price * item.quantity).toLocaleString()}원</p>
                    </div>
                </div>
            `).join('');

            updateCartTotal();
        }

        function updateCartQuantity(index, delta) {
            cartItems[index].quantity += delta;
            
            if (cartItems[index].quantity < 1) {
                cartItems[index].quantity = 1;
            }
            
            if (cartItems[index].quantity > 10) {
                cartItems[index].quantity = 10;
            }
            
            updateCartCount();
            renderCart();
        }

        function removeFromCart(index) {
            if (confirm('장바구니에서 삭제하시겠습니까?')) {
                cartItems.splice(index, 1);
                updateCartCount();
                renderCart();
            }
        }

        function updateCartTotal() {
            const total = cartItems.reduce((sum, item) => sum + (item.product.price * item.quantity), 0);
            document.getElementById('cartTotalAmount').textContent = total.toLocaleString() + '원';
        }

        function checkoutFromCart() {
            if (cartItems.length === 0) return;
            
            // 첫 번째 상품으로 결제 (실제로는 전체 주문 처리)
            const firstItem = cartItems[0];
            checkoutData.product = firstItem.product;
            checkoutData.quantity = firstItem.quantity;
            checkoutData.price = firstItem.product.price * firstItem.quantity;
            
            // 결제 페이지로 이동
            document.getElementById('cartPage').classList.remove('active');
            document.getElementById('checkoutPage').classList.add('active');
            renderCheckoutPage();
            window.scrollTo({ top: 0 });
        }

        // ========== 주문 내역 ==========
        function goToOrders() {
            document.getElementById('myPage').classList.remove('active');
            document.getElementById('ordersPage').classList.add('active');
            
            renderOrders();
            window.scrollTo({ top: 0 });
        }

        function closeOrders() {
            document.getElementById('ordersPage').classList.remove('active');
            document.getElementById('myPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function renderOrders() {
            const ordersListContainer = document.getElementById('ordersList');
            const emptyOrders = document.getElementById('emptyOrders');

            if (orderHistory.length === 0) {
                ordersListContainer.innerHTML = '';
                emptyOrders.classList.remove('hidden');
                return;
            }

            emptyOrders.classList.add('hidden');

            ordersListContainer.innerHTML = orderHistory.map((order, index) => `
                <div class="bg-white rounded-xl p-5 mb-4 border">
                    <div class="flex items-center justify-between mb-4 pb-4 border-b">
                        <div>
                            <p class="text-sm text-gray-500 mb-1">${order.date}</p>
                            <p class="font-semibold">주문번호: ${order.orderNumber}</p>
                        </div>
                        <span class="px-3 py-1 rounded-full text-sm font-semibold ${getOrderStatusColor(order.status)}">
                            ${order.status}
                        </span>
                    </div>
                    
                    ${order.items.map(item => `
                        <div class="flex gap-4 mb-4">
                            <div class="w-20 h-20 rounded-xl bg-gradient-to-br ${item.product.gradient} flex items-center justify-center flex-shrink-0">
                                <div class="text-3xl">${item.product.emoji}</div>
                            </div>
                            <div class="flex-1">
                                <p class="font-semibold mb-1">${item.product.name}</p>
                                <p class="text-sm text-gray-500 mb-1">${item.seller.name}</p>
                                <p class="text-sm text-gray-600">수량: ${item.quantity}개</p>
                            </div>
                            <div class="text-right">
                                <p class="font-bold text-gray-900">${(item.product.price * item.quantity).toLocaleString()}원</p>
                            </div>
                        </div>
                    `).join('')}
                    
                    <div class="flex items-center justify-between pt-4 border-t">
                        <span class="font-semibold">총 결제 금액</span>
                        <span class="text-xl font-bold text-orange-600">${order.totalAmount.toLocaleString()}원</span>
                    </div>
                    
                    <div class="flex gap-2 mt-4">
                        <button onclick="reorderItems(${index})" class="flex-1 py-2 border-2 border-gray-300 text-gray-700 font-semibold rounded-lg hover:bg-gray-50">
                            재주문
                        </button>
                        <button onclick="alert('배송 조회 기능 (준비 중)')" class="flex-1 py-2 bg-orange-600 text-white font-semibold rounded-lg hover:bg-orange-700">
                            배송 조회
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function getOrderStatusColor(status) {
            switch(status) {
                case '결제완료': return 'bg-blue-100 text-blue-700';
                case '배송중': return 'bg-orange-100 text-orange-700';
                case '배송완료': return 'bg-green-100 text-green-700';
                default: return 'bg-gray-100 text-gray-700';
            }
        }

        function reorderItems(orderIndex) {
            const order = orderHistory[orderIndex];
            
            // 주문 상품들을 장바구니에 추가
            order.items.forEach(item => {
                const existingItem = cartItems.find(cartItem => cartItem.product.name === item.product.name);
                
                if (existingItem) {
                    existingItem.quantity += item.quantity;
                } else {
                    cartItems.push({
                        id: Date.now() + Math.random(),
                        product: item.product,
                        seller: item.seller,
                        quantity: item.quantity
                    });
                }
            });
            
            updateCartCount();
            
            alert('장바구니에 추가되었습니다!');
        }

        // ========== 찜 목록 ==========
        function goToLikes() {
            document.getElementById('myPage').classList.remove('active');
            document.getElementById('likesPage').classList.add('active');
            
            renderLikes();
            window.scrollTo({ top: 0 });
        }

        function closeLikes() {
            document.getElementById('likesPage').classList.remove('active');
            document.getElementById('myPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function renderLikes() {
            const likesListContainer = document.getElementById('likesList');
            const emptyLikes = document.getElementById('emptyLikes');

            if (likedProducts.length === 0) {
                likesListContainer.innerHTML = '';
                emptyLikes.classList.remove('hidden');
                return;
            }

            emptyLikes.classList.add('hidden');

            likesListContainer.innerHTML = likedProducts.map((item, index) => `
                <article class="bg-white rounded-xl overflow-hidden shadow-sm relative">
                    <button onclick="unlikeProduct(${index})" class="absolute top-2 right-2 z-10 w-8 h-8 bg-white/90 backdrop-blur-sm rounded-full flex items-center justify-center shadow-md">
                        <svg class="w-5 h-5 text-orange-600" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path>
                        </svg>
                    </button>
                    <div onclick="goToSellerPageFromLike('${item.seller.username}')" class="cursor-pointer">
                        <div class="relative aspect-square bg-gradient-to-br ${item.product.gradient} flex items-center justify-center">
                            <div class="text-7xl">${item.product.emoji}</div>
                        </div>
                        <div class="p-3">
                            <h3 class="font-semibold text-sm mb-1 line-clamp-2">${item.product.name}</h3>
                            <p class="text-lg font-bold text-orange-600">${item.product.price.toLocaleString()}원</p>
                            <p class="text-xs text-gray-500 mt-1">@${item.seller.username}</p>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function toggleLike(productIndex) {
            const product = currentProducts[productIndex];
            const existingIndex = likedProducts.findIndex(item => item.product.name === product.name);

            if (existingIndex !== -1) {
                // 찜 취소
                likedProducts.splice(existingIndex, 1);
                addNotification('찜 취소', `${product.name}을(를) 찜 목록에서 제거했어요`, 'unlike');
            } else {
                // 찜 추가
                likedProducts.push({
                    product: product,
                    seller: currentSeller,
                    addedAt: new Date().toISOString()
                });
                addNotification('찜 추가', `${product.name}을(를) 찜했어요 ❤️`, 'like');
            }

            // 하트 아이콘 업데이트
            updateLikeButton(productIndex);
        }

        function updateLikeButton(productIndex) {
            const product = currentProducts[productIndex];
            const isLiked = likedProducts.some(item => item.product.name === product.name);
            const likeBtn = document.querySelector(`#productModal button[onclick="toggleLike(${productIndex})"] svg`);
            
            if (likeBtn) {
                if (isLiked) {
                    likeBtn.setAttribute('fill', 'currentColor');
                    likeBtn.classList.add('text-orange-600');
                } else {
                    likeBtn.setAttribute('fill', 'none');
                    likeBtn.classList.remove('text-orange-600');
                }
            }
        }

        function unlikeProduct(index) {
            if (confirm('찜 목록에서 삭제하시겠습니까?')) {
                const product = likedProducts[index];
                likedProducts.splice(index, 1);
                addNotification('찜 취소', `${product.product.name}을(를) 찜 목록에서 제거했어요`, 'unlike');
                renderLikes();
            }
        }

        function goToSellerPageFromLike(username) {
            closeLikes();
            goToSellerPage(username);
        }

        // ========== 알림 ==========
        function goToNotifications() {
            document.getElementById('myPage').classList.remove('active');
            document.getElementById('notificationsPage').classList.add('active');
            
            renderNotifications();
            clearNotificationBadge();
            window.scrollTo({ top: 0 });
        }

        function closeNotifications() {
            document.getElementById('notificationsPage').classList.remove('active');
            document.getElementById('myPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function renderNotifications() {
            const notificationsListContainer = document.getElementById('notificationsList');
            const emptyNotifications = document.getElementById('emptyNotifications');

            if (notifications.length === 0) {
                notificationsListContainer.innerHTML = '';
                emptyNotifications.classList.remove('hidden');
                return;
            }

            emptyNotifications.classList.add('hidden');

            notificationsListContainer.innerHTML = notifications.map((notif, index) => `
                <div class="px-4 py-4 hover:bg-gray-50 ${notif.read ? 'opacity-60' : 'bg-orange-50/30'}">
                    <div class="flex gap-3">
                        <div class="flex-shrink-0 w-10 h-10 rounded-full bg-gradient-to-br ${getNotificationColor(notif.type)} flex items-center justify-center text-xl">
                            ${getNotificationIcon(notif.type)}
                        </div>
                        <div class="flex-1">
                            <div class="flex items-start justify-between mb-1">
                                <p class="font-semibold text-sm">${notif.title}</p>
                                <button onclick="deleteNotification(${index})" class="text-gray-400 hover:text-gray-600">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                                    </svg>
                                </button>
                            </div>
                            <p class="text-sm text-gray-600 mb-2">${notif.message}</p>
                            <p class="text-xs text-gray-400">${getTimeAgo(notif.timestamp)}</p>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function addNotification(title, message, type) {
            notifications.unshift({
                id: Date.now(),
                title: title,
                message: message,
                type: type,
                timestamp: new Date().toISOString(),
                read: false
            });

            showNotificationBadge();

            // 최대 50개까지만 유지
            if (notifications.length > 50) {
                notifications = notifications.slice(0, 50);
            }
        }

        function deleteNotification(index) {
            notifications.splice(index, 1);
            renderNotifications();
            
            if (notifications.length === 0) {
                clearNotificationBadge();
            }
        }

        function clearAllNotifications() {
            if (notifications.length === 0) return;
            
            if (confirm('모든 알림을 삭제하시겠습니까?')) {
                notifications = [];
                renderNotifications();
                clearNotificationBadge();
            }
        }

        function showNotificationBadge() {
            const badge = document.getElementById('notificationBadge');
            if (badge) {
                badge.classList.remove('hidden');
            }
        }

        function clearNotificationBadge() {
            const badge = document.getElementById('notificationBadge');
            if (badge) {
                badge.classList.add('hidden');
            }
        }

        function getNotificationIcon(type) {
            switch(type) {
                case 'like': return '❤️';
                case 'unlike': return '💔';
                case 'order': return '📦';
                case 'shipping': return '🚚';
                case 'delivered': return '✅';
                case 'follow': return '👤';
                case 'comment': return '💬';
                default: return '🔔';
            }
        }

        function getNotificationColor(type) {
            switch(type) {
                case 'like': return 'from-pink-400 to-red-500';
                case 'unlike': return 'from-gray-400 to-gray-500';
                case 'order': return 'from-blue-400 to-blue-500';
                case 'shipping': return 'from-orange-400 to-orange-500';
                case 'delivered': return 'from-green-400 to-green-500';
                case 'follow': return 'from-purple-400 to-purple-500';
                case 'comment': return 'from-yellow-400 to-yellow-500';
                default: return 'from-gray-400 to-gray-500';
            }
        }

        function getTimeAgo(timestamp) {
            const now = new Date();
            const time = new Date(timestamp);
            const diff = Math.floor((now - time) / 1000); // 초 단위

            if (diff < 60) return '방금 전';
            if (diff < 3600) return Math.floor(diff / 60) + '분 전';
            if (diff < 86400) return Math.floor(diff / 3600) + '시간 전';
            if (diff < 604800) return Math.floor(diff / 86400) + '일 전';
            
            return time.toLocaleDateString('ko-KR');
        }

        // ========== 피드 페이지 ==========
        function renderFeed() {
            const container = document.getElementById('feedContainer');
            const filteredProducts = currentCategory === 'all' 
                ? products 
                : products.filter(p => p.category === currentCategory);

            container.innerHTML = filteredProducts.map(product => `
                <article class="bg-white mb-3 border-b-8 border-gray-100">
                    <div class="px-4 py-3 flex items-center justify-between">
                        <div class="flex items-center gap-3 cursor-pointer" onclick="goToSellerPage('${product.seller.username}')">
                            <div class="w-10 h-10 rounded-full bg-gradient-to-br ${product.seller.avatarBg} flex items-center justify-center text-xl">
                                ${product.seller.avatar}
                            </div>
                            <div>
                                <p class="font-semibold text-sm">@${product.seller.username}</p>
                                <p class="text-xs text-gray-500">${product.seller.name}</p>
                            </div>
                        </div>
                        <button class="px-4 py-1.5 text-sm font-semibold text-orange-600 border border-orange-600 rounded-lg hover:bg-orange-50 transition">
                            팔로우
                        </button>
                    </div>

                    <div class="relative w-full aspect-square bg-gradient-to-br ${product.image.gradient} flex items-center justify-center cursor-pointer overflow-hidden" onclick="goToSellerPage('${product.seller.username}')">
                        ${product.image && product.image.url 
                            ? `<img src="${product.image.url}" alt="${product.title}" class="w-full h-full object-cover">`
                            : `<div class="text-9xl">${product.image.emoji}</div>`
                        }
                    </div>

                    <div class="px-4 py-3">
                        <div class="flex items-center justify-between mb-3">
                            <div class="flex items-center gap-4">
                                <button onclick="toggleLike(${product.id})" id="likeBtn${product.id}" class="transition">
                                    <svg class="w-7 h-7 text-gray-800" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path>
                                    </svg>
                                </button>
                                <button onclick="openCommentModal(${product.id})">
                                    <svg class="w-7 h-7 text-gray-800" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"></path>
                                    </svg>
                                </button>
                                <button onclick="shareProduct(${product.id})">
                                    <svg class="w-7 h-7 text-gray-800" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8.684 13.342C8.886 12.938 9 12.482 9 12c0-.482-.114-.938-.316-1.342m0 2.684a3 3 0 110-2.684m0 2.684l6.632 3.316m-6.632-6l6.632-3.316m0 0a3 3 0 105.367-2.684 3 3 0 00-5.367 2.684zm0 9.316a3 3 0 105.368 2.684 3 3 0 00-5.368-2.684z"></path>
                                    </svg>
                                </button>
                            </div>
                            <button onclick="addToBookmark(${product.id})">
                                <svg class="w-7 h-7 text-gray-800" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 5a2 2 0 012-2h10a2 2 0 012 2v16l-7-3.5L5 21V5z"></path>
                                </svg>
                            </button>
                        </div>

                        <p class="font-semibold text-sm mb-1">
                            좋아요 <span id="likeCount${product.id}">${product.likes || 0}</span>개
                        </p>

                        <!-- 상품 정보 -->
                        <div class="mb-3">
                            <p class="text-sm mb-1">
                                <span class="font-semibold">@${product.seller.username}</span>
                                <span class="ml-2">${product.title}</span>
                            </p>
                            <p class="text-lg font-bold text-orange-600">
                                ${product.price.toLocaleString()}원
                            </p>
                        </div>

                        <!-- 태그 -->
                        <div class="flex gap-2 flex-wrap mb-3">
                            ${product.tags.map(tag => `
                                <span class="text-xs text-orange-600 font-medium">${tag}</span>
                            `).join('')}
                        </div>

                        <!-- 댓글 보기 (클릭 가능) -->
                        <button onclick="openCommentModal(${product.id})" class="text-sm text-gray-500 hover:text-gray-700 mb-3 transition">
                            💬 댓글 <span id="commentCountFeed${product.id}">${getCommentCount(product.id)}</span>개 ${getCommentCount(product.id) > 0 ? '모두 보기' : '달기'}
                        </button>

                        <!-- 긴급성/사회적 증거 블록 -->
                        <div class="flex items-center gap-2 flex-wrap mb-3 pt-3 border-t">
                            ${Math.random() > 0.5 
                                ? `<span class="text-xs bg-red-50 text-red-600 px-2 py-1 rounded-full font-semibold">🔥 오늘 주문 ${Math.floor(Math.random() * 20 + 3)}건</span>`
                                : `<span class="text-xs bg-purple-50 text-purple-600 px-2 py-1 rounded-full font-semibold">👀 지금 ${Math.floor(Math.random() * 30 + 5)}명이 보고 있어요</span>`
                            }
                            ${product.price > 200000 && Math.random() > 0.6
                                ? `<span class="text-xs bg-orange-50 text-orange-600 px-2 py-1 rounded-full font-semibold">⏰ 재고 ${Math.floor(Math.random() * 5 + 1)}개</span>`
                                : `<span class="text-xs bg-blue-50 text-blue-600 px-2 py-1 rounded-full font-semibold">🚚 평균 배송 ${Math.random() > 0.5 ? '1.5일' : '2일'}</span>`
                            }
                        </div>

                        <button onclick="goToSellerPage('${product.seller.username}')" class="w-full py-3 bg-gradient-to-r from-orange-500 to-orange-600 text-white font-semibold rounded-xl hover:from-orange-600 hover:to-orange-700 active:scale-[0.98] transition-all shadow-lg">
                            판매자 페이지 보러가기 →
                        </button>
                    </div>
                </article>
            `).join('');
        }

        function filterCategory(category) {
            currentCategory = category;
            
            document.querySelectorAll('[data-category]').forEach(tab => {
                if (tab.dataset.category === category) {
                    tab.classList.add('tab-active', 'text-orange-600');
                    tab.classList.remove('text-gray-600');
                } else {
                    tab.classList.remove('tab-active', 'text-orange-600');
                    tab.classList.add('text-gray-600');
                }
            });

            renderFeed();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function toggleLike(productId) {
            const product = products.find(p => p.id === productId);
            const btn = document.getElementById(`likeBtn${productId}`);
            const countEl = document.getElementById(`likeCount${productId}`);
            
            product.isLiked = !product.isLiked;
            
            if (product.isLiked) {
                product.likes++;
                btn.innerHTML = `
                    <svg class="w-7 h-7 text-red-500 liked" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path>
                    </svg>
                `;
            } else {
                product.likes--;
                btn.innerHTML = `
                    <svg class="w-7 h-7 text-gray-800" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path>
                    </svg>
                `;
            }
            
            countEl.textContent = product.likes;
        }

        // ========== 판매자 페이지 ==========
        function goToSellerPage(username) {
            currentSeller = sellers[username] || sellers['minzi_shop'];
            currentProducts = sellerProducts[username] || sellerProducts['minzi_shop'];
            
            document.getElementById('feedPage').classList.remove('active');
            document.getElementById('storePage').classList.add('active');
            
            renderSellerInfo();
            renderStoreProducts();
            
            window.scrollTo({ top: 0 });
        }

        function goBackToFeed() {
            document.getElementById('storePage').classList.remove('active');
            document.getElementById('feedPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function renderSellerInfo() {
            const profileSection = document.getElementById('profileSection');
            profileSection.innerHTML = `
                <div class="flex items-start gap-4 mb-4">
                    <div class="w-20 h-20 rounded-full bg-gradient-to-br ${currentSeller.avatarBg} flex items-center justify-center text-4xl flex-shrink-0">
                        ${currentSeller.avatar}
                    </div>
                    
                    <div class="flex-1">
                        <h1 class="text-2xl font-bold mb-1">${currentSeller.name}</h1>
                        <p class="text-gray-600 text-sm mb-3">@${currentSeller.username}</p>
                        
                        <a href="https://instagram.com/${currentSeller.instagram}" target="_blank" class="inline-flex items-center gap-2 px-4 py-2 bg-gradient-to-r from-purple-500 to-pink-500 text-white rounded-lg font-semibold text-sm hover:from-purple-600 hover:to-pink-600 transition">
                            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
                            </svg>
                            인스타그램 팔로우
                        </a>
                    </div>
                </div>
                
                <p class="text-gray-700 leading-relaxed mb-4 whitespace-pre-line">${currentSeller.bio}</p>
                
                <!-- 신뢰 블록 -->
                <div class="bg-gradient-to-r from-green-50 to-emerald-50 border border-green-200 rounded-xl p-4 mb-4">
                    <div class="flex items-center gap-2 mb-3">
                        <svg class="w-5 h-5 text-green-600" fill="currentColor" viewBox="0 0 20 20">
                            <path fill-rule="evenodd" d="M6.267 3.455a3.066 3.066 0 001.745-.723 3.066 3.066 0 013.976 0 3.066 3.066 0 001.745.723 3.066 3.066 0 012.812 2.812c.051.643.304 1.254.723 1.745a3.066 3.066 0 010 3.976 3.066 3.066 0 00-.723 1.745 3.066 3.066 0 01-2.812 2.812 3.066 3.066 0 00-1.745.723 3.066 3.066 0 01-3.976 0 3.066 3.066 0 00-1.745-.723 3.066 3.066 0 01-2.812-2.812 3.066 3.066 0 00-.723-1.745 3.066 3.066 0 010-3.976 3.066 3.066 0 00.723-1.745 3.066 3.066 0 012.812-2.812zm7.44 5.252a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                        </svg>
                        <span class="font-bold text-green-800">ORANGO 인증 셀러</span>
                    </div>
                    <div class="grid grid-cols-2 gap-3 text-sm">
                        <div class="flex items-center gap-2">
                            <span class="text-2xl">⭐</span>
                            <div>
                                <p class="font-semibold text-gray-900">평점 ${currentSeller.rating}</p>
                                <p class="text-xs text-gray-500">${Math.floor(currentSeller.sales * 0.4)}개 리뷰</p>
                            </div>
                        </div>
                        <div class="flex items-center gap-2">
                            <span class="text-2xl">📦</span>
                            <div>
                                <p class="font-semibold text-gray-900">누적 ${currentSeller.sales}개</p>
                                <p class="text-xs text-gray-500">판매 완료</p>
                            </div>
                        </div>
                        <div class="flex items-center gap-2">
                            <span class="text-2xl">🏅</span>
                            <div>
                                <p class="font-semibold text-gray-900">재구매율 ${Math.floor(Math.random() * 20 + 60)}%</p>
                                <p class="text-xs text-gray-500">높은 만족도</p>
                            </div>
                        </div>
                        <div class="flex items-center gap-2">
                            <span class="text-2xl">🚚</span>
                            <div>
                                <p class="font-semibold text-gray-900">평균 ${Math.random() > 0.5 ? '1.5일' : '2일'}</p>
                                <p class="text-xs text-gray-500">빠른 배송</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="flex gap-6 text-sm border-t pt-4">
                    <div>
                        <span class="font-bold text-gray-900">${currentSeller.followers}</span>
                        <span class="text-gray-600 ml-1">팔로워</span>
                    </div>
                    <div>
                        <span class="font-bold text-gray-900">${currentSeller.sales}</span>
                        <span class="text-gray-600 ml-1">판매</span>
                    </div>
                    <div>
                        <span class="font-bold text-gray-900">${currentSeller.rating}</span>
                        <span class="text-gray-600 ml-1">⭐ 평점</span>
                    </div>
                </div>
            `;

            const noticeSection = document.getElementById('noticeSection');
            noticeSection.innerHTML = `
                <div class="flex items-start gap-3">
                    <svg class="w-5 h-5 text-orange-600 flex-shrink-0 mt-0.5" fill="currentColor" viewBox="0 0 20 20">
                        <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7-4a1 1 0 11-2 0 1 1 0 012 0zM9 9a1 1 0 000 2v3a1 1 0 001 1h1a1 1 0 100-2v-3a1 1 0 00-1-1H9z" clip-rule="evenodd"></path>
                    </svg>
                    <div class="text-sm">
                        <p class="font-semibold text-orange-900 mb-1">${currentSeller.notice.title}</p>
                        <p class="text-orange-700">${currentSeller.notice.content}</p>
                    </div>
                </div>
            `;
        }

        function renderStoreProducts() {
            const productsGrid = document.getElementById('productsGrid');
            productsGrid.innerHTML = currentProducts.map((product, index) => `
                <article class="product-card bg-white rounded-xl overflow-hidden shadow-sm">
                    <div class="relative aspect-square bg-gradient-to-br ${product.gradient} flex items-center justify-center cursor-pointer" onclick="openProductModal(${index})">
                        <div class="text-7xl">${product.emoji}</div>
                    </div>
                    <div class="p-3">
                        <h3 class="font-semibold text-sm mb-1 line-clamp-2">${product.name}</h3>
                        <p class="text-xs text-gray-500 mb-2">${product.shortDesc}</p>
                        <div class="flex items-center justify-between">
                            <p class="text-lg font-bold text-gray-900">${product.price.toLocaleString()}원</p>
                            <button onclick="openProductModal(${index})" class="px-3 py-1.5 bg-orange-600 text-white text-xs font-semibold rounded-lg hover:bg-orange-700 active:scale-95 transition">
                                구매
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        // ========== 상품 모달 ==========
        function openProductModal(productIndex) {
            const product = currentProducts[productIndex];
            const modal = document.getElementById('productModal');
            const content = document.getElementById('modalContent');
            
            content.innerHTML = `
                <div class="mb-6">
                    <div class="aspect-square bg-gradient-to-br ${product.gradient} rounded-2xl flex items-center justify-center mb-4">
                        <div class="text-9xl">${product.emoji}</div>
                    </div>
                </div>

                <div class="mb-6">
                    <h3 class="text-2xl font-bold mb-2">${product.name}</h3>
                    <p class="text-3xl font-bold text-orange-600 mb-4">${product.price.toLocaleString()}원</p>
                    <p class="text-gray-700 leading-relaxed">${product.description}</p>
                </div>

                <div class="mb-6 bg-gray-50 rounded-xl p-4">
                    <h4 class="font-semibold mb-3">상품 정보</h4>
                    <ul class="space-y-2 text-sm text-gray-700">
                        ${product.details.map(detail => `<li>• ${detail}</li>`).join('')}
                    </ul>
                </div>

                <div class="mb-6">
                    <label class="block font-semibold mb-2">수량</label>
                    <div class="flex items-center gap-3">
                        <button onclick="changeQuantity(-1)" class="w-10 h-10 border border-gray-300 rounded-lg flex items-center justify-center hover:bg-gray-50 active:scale-95 transition">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 12H4"></path>
                            </svg>
                        </button>
                        <input type="number" id="quantity" value="1" min="1" max="10" class="w-16 text-center border border-gray-300 rounded-lg py-2 font-semibold" readonly>
                        <button onclick="changeQuantity(1)" class="w-10 h-10 border border-gray-300 rounded-lg flex items-center justify-center hover:bg-gray-50 active:scale-95 transition">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path>
                            </svg>
                        </button>
                    </div>
                </div>

                <div class="mb-6 bg-orange-50 rounded-xl p-4">
                    <div class="flex items-center justify-between">
                        <span class="font-semibold">총 금액</span>
                        <span class="text-2xl font-bold text-orange-600" id="totalPrice">${product.price.toLocaleString()}원</span>
                    </div>
                </div>

                <div class="flex gap-3">
                    <button onclick="addToCart(${productIndex})" class="flex-1 py-4 border-2 border-orange-600 text-orange-600 font-bold rounded-xl hover:bg-orange-50 active:scale-[0.98] transition">
                        장바구니
                    </button>
                    <button onclick="buyNow(${productIndex})" class="flex-1 py-4 bg-gradient-to-r from-orange-500 to-orange-600 text-white font-bold rounded-xl hover:from-orange-600 hover:to-orange-700 active:scale-[0.98] transition shadow-lg">
                        바로 구매
                    </button>
                </div>
            `;
            
            modal.classList.add('active');
            document.body.style.overflow = 'hidden';
        }

        function closeProductModal() {
            const modal = document.getElementById('productModal');
            modal.classList.remove('active');
            document.body.style.overflow = '';
        }

        function changeQuantity(delta) {
            const quantityInput = document.getElementById('quantity');
            let quantity = parseInt(quantityInput.value) + delta;
            
            if (quantity < 1) quantity = 1;
            if (quantity > 10) quantity = 10;
            
            quantityInput.value = quantity;
            updateTotalPrice();
        }

        function updateTotalPrice() {
            const quantity = parseInt(document.getElementById('quantity').value);
            const totalPriceEl = document.getElementById('totalPrice');
            if (!totalPriceEl) return;
            
            const modalContent = document.getElementById('modalContent');
            const productNameEl = modalContent.querySelector('h3');
            if (!productNameEl) return;
            
            const productName = productNameEl.textContent;
            const product = currentProducts.find(p => p.name === productName);
            
            if (product) {
                const totalPrice = product.price * quantity;
                totalPriceEl.textContent = totalPrice.toLocaleString() + '원';
            }
        }

        function addToCart(productIndex) {
            const quantity = parseInt(document.getElementById('quantity').value);
            const product = currentProducts[productIndex];
            
            // 장바구니에 추가
            const existingItem = cartItems.find(item => item.product.name === product.name);
            
            if (existingItem) {
                existingItem.quantity += quantity;
            } else {
                cartItems.push({
                    id: Date.now(),
                    product: product,
                    seller: currentSeller,
                    quantity: quantity
                });
            }
            
            updateCartCount();
            closeProductModal();
            
            // 장바구니 추가 알림
            const toast = document.createElement('div');
            toast.className = 'fixed top-20 left-1/2 -translate-x-1/2 bg-gray-900 text-white px-6 py-3 rounded-full shadow-lg z-50 flex items-center gap-2';
            toast.innerHTML = `
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                </svg>
                <span>장바구니에 추가되었습니다</span>
            `;
            document.body.appendChild(toast);
            
            setTimeout(() => {
                toast.remove();
            }, 2000);
        }

        function updateCartCount() {
            const count = cartItems.reduce((sum, item) => sum + item.quantity, 0);
            const cartCountEl = document.getElementById('cartCount');
            if (cartCountEl) {
                cartCountEl.textContent = count + '개';
            }
        }

        function buyNow(productIndex) {
            const quantity = parseInt(document.getElementById('quantity').value);
            const product = currentProducts[productIndex];
            
            // 결제 데이터 저장
            checkoutData.product = product;
            checkoutData.quantity = quantity;
            checkoutData.price = product.price * quantity;
            
            // 모달 닫기
            closeProductModal();
            
            // 결제 페이지로 이동
            goToCheckout();
        }

        function contactSeller() {
            if (currentSeller) {
                window.open(`https://instagram.com/direct/${currentSeller.instagram}`, '_blank');
            }
        }

        function shareStore() {
            if (currentSeller) {
                if (navigator.share) {
                    navigator.share({
                        title: currentSeller.name,
                        text: currentSeller.bio.split('\n')[0],
                        url: window.location.href
                    });
                } else {
                    alert(`링크 복사: ${window.location.href}?seller=${currentSeller.username}`);
                }
            }
        }

        // ========== 이벤트 리스너 ==========
        window.addEventListener('scroll', () => {
            const header = document.getElementById('storeHeader');
            if (header && window.scrollY > 10) {
                header.classList.add('header-shadow');
            } else if (header) {
                header.classList.remove('header-shadow');
            }
        });

        document.getElementById('productModal').addEventListener('click', (e) => {
            if (e.target.id === 'productModal') {
                closeProductModal();
            }
        });

        // ========== 결제 페이지 ==========
        function goToCheckout() {
            // 모든 페이지 숨기기
            document.getElementById('feedPage').classList.remove('active');
            document.getElementById('storePage').classList.remove('active');
            document.getElementById('checkoutPage').classList.add('active');
            
            // 결제 페이지 렌더링
            renderCheckoutPage();
            
            window.scrollTo({ top: 0 });
        }

        function closeCheckout() {
            document.getElementById('checkoutPage').classList.remove('active');
            document.getElementById('storePage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function renderCheckoutPage() {
            const product = checkoutData.product;
            const quantity = checkoutData.quantity;
            const totalPrice = checkoutData.price;
            
            // 상품 정보 렌더링
            document.getElementById('checkoutProduct').innerHTML = `
                <div class="w-24 h-24 rounded-xl bg-gradient-to-br ${product.gradient} flex items-center justify-center flex-shrink-0">
                    <div class="text-4xl">${product.emoji}</div>
                </div>
                <div class="flex-1">
                    <h4 class="font-semibold mb-1">${product.name}</h4>
                    <p class="text-sm text-gray-600 mb-2">${product.price.toLocaleString()}원</p>
                    <p class="text-sm text-gray-500">수량: ${quantity}개</p>
                </div>
                <div class="text-right">
                    <p class="text-lg font-bold text-orange-600">${totalPrice.toLocaleString()}원</p>
                </div>
            `;
            
            // 금액 계산
            const shippingFee = totalPrice >= 30000 ? 0 : 3000;
            const finalAmount = totalPrice + shippingFee;
            
            document.getElementById('productAmount').textContent = totalPrice.toLocaleString() + '원';
            document.getElementById('shippingFee').textContent = shippingFee === 0 ? '무료' : shippingFee.toLocaleString() + '원';
            document.getElementById('totalAmount').textContent = finalAmount.toLocaleString() + '원';
            document.getElementById('paymentButtonText').textContent = `${finalAmount.toLocaleString()}원 결제하기`;
        }

        function searchZipcode() {
            // 실제로는 Daum 우편번호 API 사용
            alert('우편번호 검색 기능은 개발 중입니다.\n\n실제 구현 시 Daum 우편번호 서비스를 연동합니다.');
            
            // 임시 데이터 입력 (테스트용)
            document.getElementById('zipcode').value = '06234';
            document.getElementById('address').value = '서울특별시 강남구 테헤란로 123';
        }

        function toggleAllAgree() {
            const agreeAll = document.getElementById('agreeAll');
            const agreeItems = document.querySelectorAll('.agree-item');
            
            agreeItems.forEach(item => {
                item.checked = agreeAll.checked;
            });
        }

        function updateAgreeAll() {
            const agreeAll = document.getElementById('agreeAll');
            const agreeItems = document.querySelectorAll('.agree-item');
            const allChecked = Array.from(agreeItems).every(item => item.checked);
            
            agreeAll.checked = allChecked;
        }

        function processPayment() {
            // 유효성 검사
            const name = document.getElementById('buyerName').value.trim();
            const phone = document.getElementById('buyerPhone').value.trim();
            const zipcode = document.getElementById('zipcode').value.trim();
            const address = document.getElementById('address').value.trim();
            const addressDetail = document.getElementById('addressDetail').value.trim();
            
            if (!name) {
                alert('받는 분 이름을 입력해주세요.');
                document.getElementById('buyerName').focus();
                return;
            }
            
            if (!phone) {
                alert('연락처를 입력해주세요.');
                document.getElementById('buyerPhone').focus();
                return;
            }
            
            if (!zipcode || !address) {
                alert('주소를 입력해주세요.');
                return;
            }
            
            if (!addressDetail) {
                alert('상세 주소를 입력해주세요.');
                document.getElementById('addressDetail').focus();
                return;
            }
            
            // 약관 동의 체크
            const agreeItems = document.querySelectorAll('.agree-item');
            const allAgreed = Array.from(agreeItems).every(item => item.checked);
            
            if (!allAgreed) {
                alert('필수 약관에 모두 동의해주세요.');
                return;
            }
            
            // 결제 수단
            const paymentMethod = document.querySelector('input[name="paymentMethod"]:checked').value;
            
            // 결제 처리 (실제로는 PG사 API 호출)
            const product = checkoutData.product;
            const totalPrice = parseInt(document.getElementById('totalAmount').textContent.replace(/[^0-9]/g, ''));
            
            console.log('결제 정보:', {
                name,
                phone,
                zipcode,
                address: address + ' ' + addressDetail,
                paymentMethod,
                product: product.name,
                quantity: checkoutData.quantity,
                totalPrice
            });
            
            // 결제 완료 처리
            alert(`🎉 주문이 완료되었습니다!\n\n상품: ${product.name}\n수량: ${checkoutData.quantity}개\n결제 금액: ${totalPrice.toLocaleString()}원\n\n배송지: ${address} ${addressDetail}`);
            
            // 주문 내역에 추가
            const newOrder = {
                orderNumber: 'ORG' + Date.now(),
                date: new Date().toLocaleDateString('ko-KR'),
                status: '결제완료',
                items: [{
                    product: product,
                    seller: currentSeller,
                    quantity: checkoutData.quantity
                }],
                totalAmount: totalPrice,
                shippingAddress: address + ' ' + addressDetail
            };
            
            orderHistory.unshift(newOrder); // 최신 주문이 위로
            
            // 알림 추가
            addNotification('주문 완료', `${product.name} 주문이 완료되었습니다!`, 'order');
            
            // 장바구니에서 해당 상품 제거
            const cartIndex = cartItems.findIndex(item => item.product.name === product.name);
            if (cartIndex !== -1) {
                cartItems.splice(cartIndex, 1);
                updateCartCount();
            }
            
            // 피드로 돌아가기
            document.getElementById('checkoutPage').classList.remove('active');
            document.getElementById('feedPage').classList.add('active');
            
            // 폼 초기화
            document.getElementById('buyerName').value = '';
            document.getElementById('buyerPhone').value = '';
            document.getElementById('zipcode').value = '';
            document.getElementById('address').value = '';
            document.getElementById('addressDetail').value = '';
            document.getElementById('deliveryMemo').value = '';
            
            // 약관 체크박스 초기화
            document.querySelectorAll('#checkoutPage input[type="checkbox"]').forEach(cb => cb.checked = false);
        }

        // ========== 판매자 대시보드 ==========
        function logoutSeller() {
            if (confirm('로그아웃 하시겠습니까?')) {
                document.getElementById('sellerDashboard').classList.remove('active');
                document.getElementById('loginPage').classList.add('active');
                window.scrollTo({ top: 0 });
            }
        }

        function openBrandSettings() {
            document.getElementById('sellerDashboard').classList.remove('active');
            document.getElementById('brandBuilder').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function openShowcaseManager() {
            alert('🎬 쇼케이스 관리\n\n• 쇼케이스 영상 업로드\n• 조회수, 완주율 분석\n• 댓글 관리\n\n(준비 중)');
        }

        function openProductManager() {
            document.getElementById('sellerDashboard').classList.remove('active');
            document.getElementById('productRegisterPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function openOrderManager() {
            alert('🛒 주문 처리\n\n• 신규 주문 확인\n• 배송 상태 업데이트\n• 주문 히스토리\n\n(준비 중)');
        }

        function openCustomerManager() {
            alert('👥 고객 관계 관리\n\n• 팔로워 분석\n• 단골 고객 관리\n• DM/댓글 응답\n\n(준비 중)');
        }

        // ========== 브랜드 홈페이지 빌더 ==========
        let brandPageConfig = {
            template: 'minimal',
            color: 'pink',
            font: 'gothic',
            sections: []
        };

        let brandHistory = []; // Undo/Redo용
        let brandHistoryIndex = -1;
        let currentDevice = 'desktop';
        let currentEditingSection = null;

        function closeBrandBuilder() {
            document.getElementById('brandBuilder').classList.remove('active');
            document.getElementById('sellerDashboard').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function selectTemplate(template) {
            saveHistory();
            brandPageConfig.template = template;
            
            // 템플릿 버튼 활성화 표시
            document.querySelectorAll('.template-btn').forEach(btn => {
                btn.classList.remove('border-orange-500', 'bg-orange-50');
            });
            document.querySelector(`[data-template="${template}"]`)?.classList.add('border-orange-500', 'bg-orange-50');
            
            updatePreview();
        }

        function selectColor(color) {
            saveHistory();
            brandPageConfig.color = color;
            
            // 색상 버튼 활성화 표시
            document.querySelectorAll('[data-color]').forEach(btn => {
                btn.classList.remove('border-white', 'scale-110');
            });
            document.querySelector(`[data-color="${color}"]`)?.classList.add('border-white', 'scale-110');
            
            updatePreview();
        }

        function selectFont(font) {
            saveHistory();
            brandPageConfig.font = font;
            
            // 폰트 버튼 활성화 표시
            document.querySelectorAll('.font-btn').forEach(btn => {
                btn.classList.remove('border-orange-500', 'bg-orange-50');
            });
            document.querySelector(`[data-font="${font}"]`)?.classList.add('border-orange-500', 'bg-orange-50');
            
            updatePreview();
        }

        function addSection(sectionType, layout = 'default') {
            saveHistory();
            
            const section = {
                id: Date.now(),
                type: sectionType,
                layout: layout,
                content: getSectionDefaultContent(sectionType, layout)
            };
            
            brandPageConfig.sections.push(section);
            updatePreview();
        }

        function getSectionDefaultContent(type, layout) {
            const defaults = {
                hero: {
                    title: '나만의 브랜드 스토리',
                    subtitle: '특별한 제품으로 특별한 순간을 만들어갑니다',
                    emoji: '✨',
                    layout: layout
                },
                story: {
                    title: '우리의 이야기',
                    text: '안녕하세요! 하나하나 정성스럽게 만드는 브랜드입니다. 고객님의 특별한 순간을 함께 만들어가고 싶습니다.',
                    layout: layout
                },
                showcase: {
                    title: '브랜드 쇼케이스',
                    emoji: '🎬'
                },
                products: {
                    title: '베스트 상품',
                    layout: layout,
                    count: layout === 'grid-2' ? 2 : layout === 'grid-3' ? 3 : layout === 'grid-4' ? 4 : 3
                },
                instagram: {
                    title: '인스타그램',
                    handle: '@minzi_shop'
                },
                reviews: {
                    title: '고객 후기',
                    items: [
                        { name: '김OO', rating: 5, text: '정말 마음에 들어요!' },
                        { name: '이OO', rating: 5, text: '품질이 훌륭합니다' }
                    ]
                },
                contact: {
                    title: '문의하기',
                    instagram: '@minzi_shop',
                    email: 'contact@example.com'
                }
            };
            return defaults[type] || {};
        }

        function updatePreview() {
            const preview = document.getElementById('brandPreview');
            const { template, color, font, sections } = brandPageConfig;
            
            // 템플릿별 스타일
            const templateStyles = {
                minimal: 'bg-white',
                luxury: 'bg-gradient-to-b from-amber-50 to-white',
                colorful: 'bg-gradient-to-br from-pink-50 via-purple-50 to-blue-50',
                dark: 'bg-gray-900 text-white'
            };

            // 컬러별 그라디언트
            const colorGradients = {
                pink: 'from-pink-400 to-pink-600',
                purple: 'from-purple-400 to-purple-600',
                blue: 'from-blue-400 to-blue-600',
                green: 'from-green-400 to-green-600',
                orange: 'from-orange-400 to-orange-600',
                red: 'from-red-400 to-red-600',
                gray: 'from-gray-400 to-gray-600',
                black: 'from-gray-800 to-black'
            };

            // 폰트 클래스
            const fontClasses = {
                gothic: 'font-sans',
                serif: 'font-serif',
                cursive: 'font-cursive'
            };

            let html = `<div class="${templateStyles[template]} ${fontClasses[font]} min-h-screen">`;

            // 섹션 렌더링
            sections.forEach((section, index) => {
                html += renderSectionWithControls(section, index, color, colorGradients[color], template);
            });

            // 섹션이 없으면 안내 메시지
            if (sections.length === 0) {
                html += `
                    <div class="p-20 text-center ${template === 'dark' ? 'text-gray-400' : 'text-gray-400'}">
                        <div class="text-6xl mb-4">🎨</div>
                        <p class="text-lg font-semibold mb-2">섹션을 추가해보세요</p>
                        <p class="text-sm">왼쪽에서 원하는 섹션을 선택하세요</p>
                    </div>
                `;
            }

            html += `</div>`;
            preview.innerHTML = html;
        }

        function renderSectionWithControls(section, index, color, gradient, template) {
            const isDark = template === 'dark';
            const sectionHTML = renderSectionContent(section, color, gradient, template);
            
            return `
                <div class="relative group section-item" data-section-id="${section.id}" draggable="true" ondragstart="handleDragStart(event, ${index})" ondragover="handleDragOver(event)" ondrop="handleDrop(event, ${index})">
                    ${sectionHTML}
                    <!-- 편집 컨트롤 -->
                    <div class="absolute top-2 right-2 flex gap-2 opacity-0 group-hover:opacity-100 transition-opacity z-20">
                        ${index > 0 ? `<button onclick="moveSectionUp(${index})" class="w-8 h-8 bg-white rounded-lg shadow-lg flex items-center justify-center hover:bg-gray-100" title="위로">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 15l7-7 7 7"></path>
                            </svg>
                        </button>` : ''}
                        ${index < brandPageConfig.sections.length - 1 ? `<button onclick="moveSectionDown(${index})" class="w-8 h-8 bg-white rounded-lg shadow-lg flex items-center justify-center hover:bg-gray-100" title="아래로">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
                            </svg>
                        </button>` : ''}
                        <button onclick="editSection(${index})" class="w-8 h-8 bg-blue-500 text-white rounded-lg shadow-lg flex items-center justify-center hover:bg-blue-600" title="편집">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"></path>
                            </svg>
                        </button>
                        <button onclick="duplicateSection(${index})" class="w-8 h-8 bg-green-500 text-white rounded-lg shadow-lg flex items-center justify-center hover:bg-green-600" title="복제">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"></path>
                            </svg>
                        </button>
                        <button onclick="removeSection(${index})" class="w-8 h-8 bg-red-500 text-white rounded-lg shadow-lg flex items-center justify-center hover:bg-red-600" title="삭제">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"></path>
                            </svg>
                        </button>
                    </div>
                </div>
            `;
        }

        function renderSectionContent(section, color, gradient, template) {
            const isDark = template === 'dark';
            const textColor = isDark ? 'text-white' : 'text-gray-900';
            const subTextColor = isDark ? 'text-gray-300' : 'text-gray-600';

            switch(section.type) {
                case 'hero':
                    if (section.layout === 'center') {
                        return `
                            <div class="relative h-96 bg-gradient-to-br ${gradient} flex items-center justify-center text-white">
                                <div class="text-center px-4">
                                    <div class="text-7xl mb-6">${section.content.emoji}</div>
                                    <h1 class="text-5xl font-bold mb-4">${section.content.title}</h1>
                                    <p class="text-xl text-white/90">${section.content.subtitle}</p>
                                </div>
                            </div>
                        `;
                    } else if (section.layout === 'left') {
                        return `
                            <div class="relative h-96 bg-gradient-to-br ${gradient} flex items-center text-white">
                                <div class="max-w-6xl mx-auto px-8 w-full flex items-center gap-12">
                                    <div class="flex-1">
                                        <div class="text-6xl mb-6">${section.content.emoji}</div>
                                        <h1 class="text-4xl font-bold mb-4">${section.content.title}</h1>
                                        <p class="text-lg text-white/90">${section.content.subtitle}</p>
                                    </div>
                                    <div class="w-64 h-64 bg-white/20 backdrop-blur-sm rounded-2xl"></div>
                                </div>
                            </div>
                        `;
                    } else { // fullscreen
                        return `
                            <div class="relative h-screen bg-gradient-to-br ${gradient} flex items-center justify-center text-white">
                                <div class="text-center px-4">
                                    <div class="text-8xl mb-8">${section.content.emoji}</div>
                                    <h1 class="text-6xl font-bold mb-6">${section.content.title}</h1>
                                    <p class="text-2xl text-white/90">${section.content.subtitle}</p>
                                </div>
                            </div>
                        `;
                    }
                
                case 'story':
                    if (section.layout === 'text-only') {
                        return `
                            <div class="py-20 px-8 max-w-3xl mx-auto">
                                <h2 class="text-4xl font-bold mb-6 ${textColor}">${section.content.title}</h2>
                                <p class="text-lg leading-relaxed ${subTextColor}">${section.content.text}</p>
                            </div>
                        `;
                    } else if (section.layout === 'image-left') {
                        return `
                            <div class="py-20 px-8">
                                <div class="max-w-6xl mx-auto flex items-center gap-12">
                                    <div class="w-1/2 aspect-square bg-gradient-to-br ${gradient} rounded-2xl"></div>
                                    <div class="flex-1">
                                        <h2 class="text-4xl font-bold mb-6 ${textColor}">${section.content.title}</h2>
                                        <p class="text-lg leading-relaxed ${subTextColor}">${section.content.text}</p>
                                    </div>
                                </div>
                            </div>
                        `;
                    } else { // image-right
                        return `
                            <div class="py-20 px-8">
                                <div class="max-w-6xl mx-auto flex items-center gap-12">
                                    <div class="flex-1">
                                        <h2 class="text-4xl font-bold mb-6 ${textColor}">${section.content.title}</h2>
                                        <p class="text-lg leading-relaxed ${subTextColor}">${section.content.text}</p>
                                    </div>
                                    <div class="w-1/2 aspect-square bg-gradient-to-br ${gradient} rounded-2xl"></div>
                                </div>
                            </div>
                        `;
                    }
                
                case 'showcase':
                    return `
                        <div class="py-20 px-8 bg-gradient-to-br ${gradient}">
                            <div class="max-w-4xl mx-auto text-center text-white">
                                <h2 class="text-4xl font-bold mb-8">${section.content.title}</h2>
                                <div class="aspect-video bg-white/10 backdrop-blur-sm rounded-2xl flex items-center justify-center">
                                    <div class="text-8xl">${section.content.emoji}</div>
                                </div>
                            </div>
                        </div>
                    `;
                
                case 'products':
                    const gridClass = section.layout === 'grid-2' ? 'grid-cols-2' : section.layout === 'grid-4' ? 'grid-cols-4' : 'grid-cols-3';
                    const productCount = section.content.count || 3;
                    
                    return `
                        <div class="py-20 px-8">
                            <h2 class="text-4xl font-bold mb-12 text-center ${textColor}">${section.content.title}</h2>
                            <div class="grid ${gridClass} gap-6 max-w-5xl mx-auto">
                                ${Array(productCount).fill(0).map((_, i) => `
                                    <div class="bg-gradient-to-br ${gradient} aspect-square rounded-2xl flex items-center justify-center text-6xl">
                                        ${['💍', '📿', '👂', '💎'][i % 4]}
                                    </div>
                                `).join('')}
                            </div>
                        </div>
                    `;
                
                case 'instagram':
                    return `
                        <div class="py-20 px-8 bg-gray-50">
                            <h2 class="text-4xl font-bold mb-12 text-center ${textColor}">${section.content.title}</h2>
                            <div class="grid grid-cols-4 gap-4 max-w-4xl mx-auto">
                                ${[1,2,3,4].map(i => `<div class="aspect-square bg-gradient-to-br ${gradient} rounded-lg"></div>`).join('')}
                            </div>
                            <p class="text-center mt-6 text-lg font-semibold ${textColor}">${section.content.handle}</p>
                        </div>
                    `;
                
                case 'reviews':
                    return `
                        <div class="py-20 px-8">
                            <h2 class="text-4xl font-bold mb-12 text-center ${textColor}">${section.content.title}</h2>
                            <div class="grid grid-cols-2 gap-6 max-w-4xl mx-auto">
                                ${section.content.items.map(review => `
                                    <div class="p-6 bg-white rounded-2xl shadow-lg">
                                        <div class="flex items-center gap-2 mb-3">
                                            ${'⭐'.repeat(review.rating)}
                                        </div>
                                        <p class="text-gray-700 mb-3">"${review.text}"</p>
                                        <p class="text-sm text-gray-500">- ${review.name}</p>
                                    </div>
                                `).join('')}
                            </div>
                        </div>
                    `;
                
                case 'contact':
                    return `
                        <div class="py-20 px-8 bg-gradient-to-br ${gradient} text-white">
                            <div class="max-w-2xl mx-auto text-center">
                                <h2 class="text-4xl font-bold mb-8">${section.content.title}</h2>
                                <div class="space-y-4">
                                    <p class="text-lg">📷 Instagram: ${section.content.instagram}</p>
                                    <p class="text-lg">📧 Email: ${section.content.email}</p>
                                </div>
                            </div>
                        </div>
                    `;
                
                default:
                    return '';
            }
        }

        // 섹션 조작 함수들
        function removeSection(index) {
            if (confirm('이 섹션을 삭제하시겠습니까?')) {
                saveHistory();
                brandPageConfig.sections.splice(index, 1);
                updatePreview();
            }
        }

        function moveSectionUp(index) {
            if (index > 0) {
                saveHistory();
                [brandPageConfig.sections[index], brandPageConfig.sections[index - 1]] = 
                [brandPageConfig.sections[index - 1], brandPageConfig.sections[index]];
                updatePreview();
            }
        }

        function moveSectionDown(index) {
            if (index < brandPageConfig.sections.length - 1) {
                saveHistory();
                [brandPageConfig.sections[index], brandPageConfig.sections[index + 1]] = 
                [brandPageConfig.sections[index + 1], brandPageConfig.sections[index]];
                updatePreview();
            }
        }

        function duplicateSection(index) {
            saveHistory();
            const section = JSON.parse(JSON.stringify(brandPageConfig.sections[index]));
            section.id = Date.now();
            brandPageConfig.sections.splice(index + 1, 0, section);
            updatePreview();
        }

        function editSection(index) {
            currentEditingSection = index;
            const section = brandPageConfig.sections[index];
            const modal = document.getElementById('sectionEditModal');
            const content = document.getElementById('sectionEditContent');
            
            // 섹션 타입별 편집 폼 생성
            let formHTML = '';
            
            if (section.type === 'hero') {
                formHTML = `
                    <div class="space-y-4">
                        <div>
                            <label class="block text-sm font-semibold mb-2">이모지</label>
                            <input type="text" id="edit_emoji" value="${section.content.emoji}" class="w-full px-4 py-2 border rounded-lg">
                        </div>
                        <div>
                            <label class="block text-sm font-semibold mb-2">제목</label>
                            <input type="text" id="edit_title" value="${section.content.title}" class="w-full px-4 py-2 border rounded-lg">
                        </div>
                        <div>
                            <label class="block text-sm font-semibold mb-2">부제목</label>
                            <input type="text" id="edit_subtitle" value="${section.content.subtitle}" class="w-full px-4 py-2 border rounded-lg">
                        </div>
                    </div>
                `;
            } else if (section.type === 'story') {
                formHTML = `
                    <div class="space-y-4">
                        <div>
                            <label class="block text-sm font-semibold mb-2">제목</label>
                            <input type="text" id="edit_title" value="${section.content.title}" class="w-full px-4 py-2 border rounded-lg">
                        </div>
                        <div>
                            <label class="block text-sm font-semibold mb-2">내용</label>
                            <textarea id="edit_text" rows="6" class="w-full px-4 py-2 border rounded-lg">${section.content.text}</textarea>
                        </div>
                    </div>
                `;
            } else if (section.type === 'products') {
                formHTML = `
                    <div class="space-y-4">
                        <div>
                            <label class="block text-sm font-semibold mb-2">제목</label>
                            <input type="text" id="edit_title" value="${section.content.title}" class="w-full px-4 py-2 border rounded-lg">
                        </div>
                    </div>
                `;
            } else {
                formHTML = `
                    <div class="space-y-4">
                        <div>
                            <label class="block text-sm font-semibold mb-2">제목</label>
                            <input type="text" id="edit_title" value="${section.content.title || ''}" class="w-full px-4 py-2 border rounded-lg">
                        </div>
                    </div>
                `;
            }
            
            content.innerHTML = formHTML;
            modal.classList.add('active');
        }

        function closeSectionEditModal() {
            document.getElementById('sectionEditModal').classList.remove('active');
        }

        function saveSectionEdit() {
            saveHistory();
            const section = brandPageConfig.sections[currentEditingSection];
            
            if (section.type === 'hero') {
                section.content.emoji = document.getElementById('edit_emoji').value;
                section.content.title = document.getElementById('edit_title').value;
                section.content.subtitle = document.getElementById('edit_subtitle').value;
            } else if (section.type === 'story') {
                section.content.title = document.getElementById('edit_title').value;
                section.content.text = document.getElementById('edit_text').value;
            } else {
                const titleInput = document.getElementById('edit_title');
                if (titleInput) section.content.title = titleInput.value;
            }
            
            updatePreview();
            closeSectionEditModal();
        }

        // 드래그 앤 드롭
        let draggedIndex = null;

        function handleDragStart(e, index) {
            draggedIndex = index;
            e.dataTransfer.effectAllowed = 'move';
        }

        function handleDragOver(e) {
            e.preventDefault();
            e.dataTransfer.dropEffect = 'move';
        }

        function handleDrop(e, dropIndex) {
            e.preventDefault();
            if (draggedIndex !== null && draggedIndex !== dropIndex) {
                saveHistory();
                const draggedSection = brandPageConfig.sections[draggedIndex];
                brandPageConfig.sections.splice(draggedIndex, 1);
                brandPageConfig.sections.splice(dropIndex, 0, draggedSection);
                updatePreview();
            }
            draggedIndex = null;
        }

        // Undo/Redo
        function saveHistory() {
            const currentState = JSON.stringify(brandPageConfig);
            brandHistory = brandHistory.slice(0, brandHistoryIndex + 1);
            brandHistory.push(currentState);
            brandHistoryIndex++;
            
            if (brandHistory.length > 50) {
                brandHistory.shift();
                brandHistoryIndex--;
            }
        }

        function undoBrandEdit() {
            if (brandHistoryIndex > 0) {
                brandHistoryIndex--;
                brandPageConfig = JSON.parse(brandHistory[brandHistoryIndex]);
                updatePreview();
            }
        }

        function redoBrandEdit() {
            if (brandHistoryIndex < brandHistory.length - 1) {
                brandHistoryIndex++;
                brandPageConfig = JSON.parse(brandHistory[brandHistoryIndex]);
                updatePreview();
            }
        }

        // 디바이스 뷰
        function changeDeviceView(device) {
            currentDevice = device;
            const container = document.getElementById('devicePreview');
            
            const sizes = {
                mobile: '375px',
                tablet: '768px',
                desktop: '1200px'
            };
            
            container.style.maxWidth = sizes[device];
        }

        function previewBrandPage() {
            // 전체화면 미리보기
            const brandHome = document.getElementById('brandHomePage');
            brandHome.innerHTML = document.getElementById('brandPreview').innerHTML;
            
            document.getElementById('brandBuilder').classList.remove('active');
            brandHome.classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function saveBrandPage() {
            // 저장 (실제로는 DB 저장)
            localStorage.setItem('brandPageConfig', JSON.stringify(brandPageConfig));
            alert('✅ 브랜드 홈페이지가 저장되었습니다!\n\n고객이 프로필을 방문하면 꾸민 페이지를 볼 수 있어요.');
        }

        // 초기화
        saveHistory();

        // ========== 상품 등록 ==========
        let selectedProductEmoji = '💍';
        let selectedProductGradient = 'from-pink-200 to-purple-200';

        function closeProductRegister() {
            document.getElementById('productRegisterPage').classList.remove('active');
            document.getElementById('sellerDashboard').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        function selectEmoji(emoji) {
            selectedProductEmoji = emoji;
            document.getElementById('selectedEmoji').value = emoji;
            document.getElementById('emojiDisplay').textContent = emoji;
        }

        function selectGradient(gradient) {
            selectedProductGradient = gradient;
            document.getElementById('selectedGradient').value = gradient;
        }

        function saveAsDraft() {
            const formData = getProductFormData();
            localStorage.setItem('productDraft', JSON.stringify(formData));
            alert('📝 임시 저장되었습니다!\n\n나중에 이어서 작성할 수 있어요.');
        }

        function submitProduct() {
            const formData = getProductFormData();
            
            // 필수 항목 검증
            if (!formData.name) {
                alert('상품명을 입력해주세요.');
                document.getElementById('productName').focus();
                return;
            }
            
            if (!formData.category) {
                alert('카테고리를 선택해주세요.');
                document.getElementById('productCategory').focus();
                return;
            }
            
            if (!formData.price || formData.price <= 0) {
                alert('가격을 입력해주세요.');
                document.getElementById('productPrice').focus();
                return;
            }
            
            if (!formData.stock || formData.stock < 0) {
                alert('재고 수량을 입력해주세요.');
                document.getElementById('productStock').focus();
                return;
            }
            
            // 새 상품 생성
            const newProduct = {
                id: Date.now(),
                name: formData.name,
                price: formData.price,
                seller: '민지의 액세서리',
                username: 'minzi_shop',
                emoji: formData.emoji,
                gradient: formData.gradient,
                category: formData.category,
                description: formData.description,
                stock: formData.stock,
                likes: 0,
                comments: [],
                createdAt: new Date().toISOString()
            };
            
            // products 배열에 추가 (전역 변수가 없으면 생성)
            if (typeof window.products === 'undefined') {
                window.products = [];
            }
            window.products.unshift(newProduct); // 맨 앞에 추가
            
            // LocalStorage에 저장
            localStorage.setItem('products', JSON.stringify(window.products));
            
            // 알림 추가
            addNotification('상품 등록', `"${formData.name}" 상품이 등록되었습니다! 🎉`, 'order');
            
            // 성공 체크마크 표시
            showSuccessCheck();
            
            alert(`✅ 상품이 등록되었습니다!\n\n상품명: ${formData.name}\n가격: ${formData.price.toLocaleString()}원\n\n피드에서 확인할 수 있어요!`);
            
            // 폼 초기화
            document.getElementById('productRegisterForm').reset();
            selectedProductEmoji = '💍';
            selectedProductGradient = 'from-pink-200 to-purple-200';
            
            // 대시보드로 돌아가기
            closeProductRegister();
            
            // 피드 새로고침
            if (typeof renderFeed === 'function') {
                renderFeed();
            }
        }

        function getProductFormData() {
            return {
                name: document.getElementById('productName').value,
                category: document.getElementById('productCategory').value,
                price: parseInt(document.getElementById('productPrice').value) || 0,
                discount: parseInt(document.getElementById('productDiscount').value) || null,
                stock: parseInt(document.getElementById('productStock').value) || 0,
                description: document.getElementById('productDescription').value,
                shippingMethod: document.getElementById('shippingMethod').value,
                shippingFee: document.querySelector('input[name="shippingFee"]:checked').value,
                deliveryTime: document.getElementById('deliveryTime').value,
                tags: document.getElementById('productTags').value,
                emoji: selectedProductEmoji,
                gradient: selectedProductGradient
            };
        }

        // 옵션 토글
        document.addEventListener('DOMContentLoaded', () => {
            const hasOptionsCheckbox = document.getElementById('hasOptions');
            const optionsContainer = document.getElementById('optionsContainer');
            
            if (hasOptionsCheckbox) {
                hasOptionsCheckbox.addEventListener('change', (e) => {
                    if (e.target.checked) {
                        optionsContainer.classList.remove('hidden');
                    } else {
                        optionsContainer.classList.add('hidden');
                    }
                });
            }

            // 배송비 옵션 토글
            document.querySelectorAll('input[name="shippingFee"]').forEach(radio => {
                radio.addEventListener('change', (e) => {
                    document.getElementById('shippingFeeAmount').disabled = e.target.value !== 'paid';
                    document.getElementById('freeShippingMin').disabled = e.target.value !== 'conditional';
                });
            });
        });

        // ========== 리뷰 작성 ==========
        let currentReviewRating = 0;

        function closeReviewWrite() {
            document.getElementById('reviewWritePage').classList.remove('active');
            document.getElementById('myPage').classList.add('active');
        }

        function setRating(rating) {
            currentReviewRating = rating;
            document.getElementById('reviewRating').value = rating;
            
            const stars = document.querySelectorAll('.star-btn');
            const texts = ['별로예요', '그저 그래요', '보통이에요', '좋아요', '최고예요!'];
            
            stars.forEach((star, index) => {
                if (index < rating) {
                    star.style.filter = 'grayscale(0)';
                } else {
                    star.style.filter = 'grayscale(1)';
                }
            });
            
            document.getElementById('ratingText').textContent = texts[rating - 1];
        }

        function submitReview() {
            if (currentReviewRating === 0) {
                alert('별점을 선택해주세요.');
                return;
            }
            
            const content = document.getElementById('reviewContent').value;
            if (content.length < 10) {
                alert('리뷰를 10자 이상 작성해주세요.');
                return;
            }
            
            addNotification('리뷰 작성', '리뷰가 등록되었습니다! 감사합니다 ⭐', 'like');
            alert('✅ 리뷰가 등록되었습니다!\n\n소중한 후기 감사합니다 😊');
            closeReviewWrite();
        }

        // ========== DM ==========
        function closeDM() {
            document.getElementById('dmPage').classList.remove('active');
            document.getElementById('myPage').classList.add('active');
        }

        function sendDM() {
            const input = document.getElementById('dmInput');
            if (input.value.trim()) {
                alert('메시지가 전송되었습니다!');
                input.value = '';
            }
        }

        // ========== 판매자 주문 관리 ==========
        function closeSellerOrders() {
            document.getElementById('sellerOrdersPage').classList.remove('active');
            document.getElementById('sellerDashboard').classList.add('active');
        }

        function filterSellerOrders(type) {
            document.querySelectorAll('.seller-order-tab').forEach(tab => {
                tab.classList.remove('border-orange-600', 'text-orange-600');
                tab.classList.add('text-gray-500');
            });
            document.querySelector(`[data-tab="${type}"]`).classList.add('border-orange-600', 'text-orange-600');
            document.querySelector(`[data-tab="${type}"]`).classList.remove('text-gray-500');
        }

        function changeOrderStatus(orderNumber, status) {
            const statusText = {
                shipping: '배송중',
                completed: '배송완료'
            };
            
            if (confirm(`주문 상태를 "${statusText[status]}"로 변경하시겠습니까?`)) {
                addNotification('주문 상태 변경', `주문 ${orderNumber}이(가) ${statusText[status]} 상태로 변경되었습니다`, 'shipping');
                alert(`✅ 주문 상태가 "${statusText[status]}"로 변경되었습니다!`);
            }
        }

        // ========== 판매 통계 ==========
        function closeSalesStats() {
            document.getElementById('salesStatsPage').classList.remove('active');
            document.getElementById('sellerDashboard').classList.add('active');
        }

        function changePeriod(period) {
            document.querySelectorAll('.period-btn').forEach(btn => {
                btn.classList.remove('bg-orange-600', 'text-white');
                btn.classList.add('bg-gray-200', 'text-gray-700');
            });
            document.querySelector(`[data-period="${period}"]`).classList.remove('bg-gray-200', 'text-gray-700');
            document.querySelector(`[data-period="${period}"]`).classList.add('bg-orange-600', 'text-white');
        }

        // ========== 팔로우 ==========
        function closeFollow() {
            document.getElementById('followPage').classList.remove('active');
            document.getElementById('myPage').classList.add('active');
        }

        function switchFollowTab(tab) {
            document.querySelectorAll('.follow-tab').forEach(t => {
                t.classList.remove('border-orange-600', 'text-orange-600');
                t.classList.add('text-gray-500');
            });
            document.querySelector(`[data-tab="${tab}"]`).classList.add('border-orange-600', 'text-orange-600');
            document.querySelector(`[data-tab="${tab}"]`).classList.remove('text-gray-500');
        }

        function toggleFollow(username) {
            // 팔로우/언팔로우 토글
            alert(`${username} 팔로우 상태가 변경되었습니다!`);
        }

        // 대시보드 빠른 액션 업데이트
        function openOrderManager() {
            document.getElementById('sellerDashboard').classList.remove('active');
            document.getElementById('sellerOrdersPage').classList.add('active');
            window.scrollTo({ top: 0 });
        }

        // ========== 다크모드 ==========
        let isDarkMode = localStorage.getItem('darkMode') === 'true';

        function toggleDarkMode() {
            isDarkMode = !isDarkMode;
            localStorage.setItem('darkMode', isDarkMode);
            
            if (isDarkMode) {
                document.body.classList.add('dark-mode');
            } else {
                document.body.classList.remove('dark-mode');
            }
            
            // 토글 스위치 상태 업데이트
            const toggle = document.getElementById('darkModeToggle');
            if (toggle) toggle.checked = isDarkMode;
        }

        function toggleDarkModeUI() {
            const toggle = document.getElementById('darkModeToggle');
            if (toggle) {
                toggle.checked = !toggle.checked;
                toggleDarkMode();
            }
        }

        function resetOnboarding() {
            localStorage.removeItem('onboardingComplete');
            alert('✅ 다음에 앱을 실행하면 튜토리얼이 다시 나타납니다!');
        }

        // 페이지 로드 시 다크모드 적용
        if (isDarkMode) {
            document.body.classList.add('dark-mode');
        }
        
        // 토글 스위치 초기 상태 설정
        window.addEventListener('DOMContentLoaded', () => {
            const toggle = document.getElementById('darkModeToggle');
            if (toggle) toggle.checked = isDarkMode;
        });

        // ========== 스플래시 화면 ==========
        function showSplashScreen() {
            const splash = document.createElement('div');
            splash.id = 'splashScreen';
            splash.className = 'fixed inset-0 bg-gradient-to-br from-orange-500 via-orange-600 to-orange-700 flex flex-col items-center justify-center z-50';
            splash.innerHTML = `
                <div class="text-8xl mb-6" style="animation: logoBounce 1s ease-in-out">🍊</div>
                <h1 class="text-5xl font-bold text-white mb-2">ORANGO</h1>
                <p class="text-white text-lg opacity-90">나만의 브랜드 쇼핑</p>
                <div class="mt-8">
                    <div class="loading-spinner"></div>
                </div>
            `;
            document.body.appendChild(splash);
            
            setTimeout(() => {
                splash.style.opacity = '0';
                splash.style.transition = 'opacity 0.5s';
                setTimeout(() => splash.remove(), 500);
            }, 2000);
        }

        // ========== 온보딩 ==========
        let onboardingStep = 0;
        const onboardingSteps = [
            {
                title: '🏠 피드',
                text: '다양한 브랜드의 상품을 둘러보세요!',
                element: 'feedPage'
            },
            {
                title: '🎬 쇼케이스',
                text: '판매자의 1분 소개 영상을 확인하세요!',
                element: 'showcasePage'
            },
            {
                title: '🛒 장바구니',
                text: '마음에 드는 상품을 담아두세요!',
                element: 'cartPage'
            }
        ];

        function startOnboarding() {
            if (localStorage.getItem('onboardingComplete')) return;
            
            onboardingStep = 0;
            const overlay = document.createElement('div');
            overlay.id = 'onboardingOverlay';
            overlay.className = 'fixed inset-0 bg-black bg-opacity-80 z-40';
            overlay.innerHTML = `
                <div id="onboardingTooltip" class="fixed bg-white rounded-2xl p-6 shadow-2xl" style="top: 50%; left: 50%; transform: translate(-50%, -50%); max-width: 90%; width: 400px;">
                    <h3 class="font-bold text-lg mb-2" id="onboardingTitle"></h3>
                    <p class="text-gray-600 mb-4" id="onboardingText"></p>
                    <div class="flex items-center justify-between">
                        <button onclick="skipOnboarding()" class="text-gray-500 text-sm">건너뛰기</button>
                        <div class="flex gap-2">
                            <div class="dot w-2 h-2 rounded-full bg-orange-600"></div>
                            <div class="dot w-2 h-2 rounded-full bg-gray-300"></div>
                            <div class="dot w-2 h-2 rounded-full bg-gray-300"></div>
                        </div>
                        <button onclick="nextOnboarding()" class="px-4 py-2 bg-orange-600 text-white rounded-lg font-semibold text-sm">다음</button>
                    </div>
                </div>
            `;
            document.body.appendChild(overlay);
            
            updateOnboarding();
        }

        function updateOnboarding() {
            const step = onboardingSteps[onboardingStep];
            document.getElementById('onboardingTitle').textContent = step.title;
            document.getElementById('onboardingText').textContent = step.text;
            
            // 점 업데이트
            const dots = document.querySelectorAll('.dot');
            dots.forEach((dot, i) => {
                if (i === onboardingStep) {
                    dot.classList.add('bg-orange-600');
                    dot.classList.remove('bg-gray-300');
                } else {
                    dot.classList.remove('bg-orange-600');
                    dot.classList.add('bg-gray-300');
                }
            });
        }

        function nextOnboarding() {
            onboardingStep++;
            
            if (onboardingStep >= onboardingSteps.length) {
                finishOnboarding();
            } else {
                updateOnboarding();
            }
        }

        function skipOnboarding() {
            finishOnboarding();
        }

        function finishOnboarding() {
            localStorage.setItem('onboardingComplete', 'true');
            const overlay = document.getElementById('onboardingOverlay');
            if (overlay) {
                overlay.style.opacity = '0';
                overlay.style.transition = 'opacity 0.3s';
                setTimeout(() => overlay.remove(), 300);
            }
        }

        // ========== 로딩 표시 ==========
        function showLoading() {
            const loader = document.createElement('div');
            loader.id = 'globalLoader';
            loader.className = 'fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50';
            loader.innerHTML = '<div class="loading-spinner"></div>';
            document.body.appendChild(loader);
        }

        function hideLoading() {
            const loader = document.getElementById('globalLoader');
            if (loader) loader.remove();
        }

        // ========== 에러 토스트 ==========
        function showError(message) {
            const toast = document.createElement('div');
            toast.className = 'fixed top-4 right-4 bg-red-500 text-white px-6 py-4 rounded-xl shadow-lg z-50 flex items-center gap-3';
            toast.innerHTML = `
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                </svg>
                <span>${message}</span>
            `;
            document.body.appendChild(toast);
            
            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transition = 'opacity 0.3s';
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        function showSuccess(message) {
            const toast = document.createElement('div');
            toast.className = 'fixed top-4 right-4 bg-green-500 text-white px-6 py-4 rounded-xl shadow-lg z-50 flex items-center gap-3';
            toast.innerHTML = `
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                </svg>
                <span>${message}</span>
            `;
            document.body.appendChild(toast);
            
            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transition = 'opacity 0.3s';
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        // 페이지 로드 시
        // showSplashScreen(); // 스플래시 화면 (원하면 주석 해제)
        // setTimeout(() => startOnboarding(), 2500); // 온보딩 (원하면 주석 해제)

        // ========== UX 개선 ==========
        
        // 스켈레톤 로딩 표시
        function showSkeletonFeed() {
            const container = document.getElementById('feedContainer');
            container.innerHTML = '';
            
            for (let i = 0; i < 3; i++) {
                const skeleton = `
                    <div class="bg-white rounded-2xl p-4 mb-4">
                        <div class="flex items-center gap-3 mb-3">
                            <div class="w-10 h-10 rounded-full skeleton"></div>
                            <div class="flex-1">
                                <div class="h-4 skeleton mb-2" style="width: 40%"></div>
                                <div class="h-3 skeleton" style="width: 30%"></div>
                            </div>
                        </div>
                        <div class="aspect-square skeleton mb-3"></div>
                        <div class="h-4 skeleton mb-2"></div>
                        <div class="h-4 skeleton" style="width: 80%"></div>
                    </div>
                `;
                container.innerHTML += skeleton;
            }
            
            // 1초 후 실제 피드 렌더링
            setTimeout(() => renderFeed(), 1000);
        }

        // 하트 애니메이션
        function animateHeart(element) {
            element.classList.add('heart-pop');
            setTimeout(() => element.classList.remove('heart-pop'), 300);
            
            // 햅틱 피드백 (지원하는 기기에서만)
            if (navigator.vibrate) {
                navigator.vibrate(50);
            }
        }

        // 리플 효과 추가
        function addRippleEffect() {
            document.querySelectorAll('button, .clickable').forEach(element => {
                if (!element.classList.contains('ripple')) {
                    element.classList.add('ripple');
                }
            });
        }

        // 스크롤 페이드 효과
        function initScrollFade() {
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('visible');
                    }
                });
            }, { threshold: 0.1 });

            document.querySelectorAll('.scroll-fade').forEach(el => {
                observer.observe(el);
            });
        }

        // 스와이프 제스처 감지
        let touchStartX = 0;
        let touchEndX = 0;

        function handleSwipe(element, onSwipeLeft, onSwipeRight) {
            element.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].screenX;
            });

            element.addEventListener('touchend', (e) => {
                touchEndX = e.changedTouches[0].screenX;
                handleGesture(onSwipeLeft, onSwipeRight);
            });
        }

        function handleGesture(onSwipeLeft, onSwipeRight) {
            if (touchEndX < touchStartX - 50) {
                // 왼쪽 스와이프
                if (onSwipeLeft) onSwipeLeft();
            }
            if (touchEndX > touchStartX + 50) {
                // 오른쪽 스와이프
                if (onSwipeRight) onSwipeRight();
            }
        }

        // 풀 투 리프레시
        let pullStartY = 0;
        let pullDistance = 0;
        let isPulling = false;

        function initPullToRefresh(element, onRefresh) {
            element.addEventListener('touchstart', (e) => {
                if (element.scrollTop === 0) {
                    pullStartY = e.touches[0].clientY;
                    isPulling = true;
                }
            });

            element.addEventListener('touchmove', (e) => {
                if (!isPulling) return;
                
                pullDistance = e.touches[0].clientY - pullStartY;
                
                if (pullDistance > 0 && pullDistance < 100) {
                    e.preventDefault();
                    element.style.transform = `translateY(${pullDistance}px)`;
                }
            });

            element.addEventListener('touchend', () => {
                if (pullDistance > 80) {
                    if (onRefresh) onRefresh();
                }
                
                element.style.transform = '';
                isPulling = false;
                pullDistance = 0;
            });
        }

        // 햅틱 피드백
        function hapticFeedback(type = 'light') {
            if (!navigator.vibrate) return;
            
            const patterns = {
                light: 10,
                medium: 20,
                heavy: 50,
                success: [10, 50, 10],
                error: [50, 100, 50]
            };
            
            navigator.vibrate(patterns[type] || 10);
        }

        // 부드러운 스크롤
        function smoothScrollTo(elementId) {
            const element = document.getElementById(elementId);
            if (element) {
                element.scrollIntoView({ behavior: 'smooth', block: 'start' });
            }
        }

        // 로딩 진행률 표시
        function showProgressBar(progress) {
            let bar = document.getElementById('progressBar');
            
            if (!bar) {
                bar = document.createElement('div');
                bar.id = 'progressBar';
                bar.className = 'fixed top-0 left-0 h-1 bg-orange-600 z-50 transition-all duration-300';
                bar.style.width = '0%';
                document.body.appendChild(bar);
            }
            
            bar.style.width = progress + '%';
            
            if (progress >= 100) {
                setTimeout(() => bar.remove(), 500);
            }
        }

        // 장바구니 배지 애니메이션
        function updateCartBadge(count) {
            const badge = document.querySelector('.cart-badge');
            if (badge) {
                badge.textContent = count;
                badge.classList.add('counter-up');
                setTimeout(() => badge.classList.remove('counter-up'), 500);
            }
        }

        // 성공 체크마크 애니메이션
        function showSuccessCheck() {
            const check = document.createElement('div');
            check.className = 'fixed inset-0 flex items-center justify-center z-50 success-check';
            check.innerHTML = `
                <div class="w-24 h-24 bg-green-500 rounded-full flex items-center justify-center">
                    <svg class="w-16 h-16 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 13l4 4L19 7"></path>
                    </svg>
                </div>
            `;
            document.body.appendChild(check);
            
            hapticFeedback('success');
            
            setTimeout(() => {
                check.style.opacity = '0';
                check.style.transition = 'opacity 0.3s';
                setTimeout(() => check.remove(), 300);
            }, 1500);
        }

        // 페이지 로드 시 UX 초기화
        window.addEventListener('DOMContentLoaded', () => {
            addRippleEffect();
            initScrollFade();
            
            // 피드에 풀 투 리프레시 적용
            const feedPage = document.getElementById('feedPage');
            if (feedPage) {
                initPullToRefresh(feedPage, () => {
                    showLoading();
                    setTimeout(() => {
                        hideLoading();
                        renderFeed();
                        showSuccess('새로고침 완료!');
                    }, 1000);
                });
            }
        });

        // 버튼에 클릭 효과 자동 추가
        document.addEventListener('DOMContentLoaded', () => {
            document.querySelectorAll('button').forEach(button => {
                button.classList.add('btn-press');
                
                button.addEventListener('click', () => {
                    hapticFeedback('light');
                });
            });
        });

        // ========== 소셜 기능 - 댓글 & 공유 ==========
        let currentProductId = null;
        let productComments = JSON.parse(localStorage.getItem('productComments') || '{}');

        // 댓글 추가
        function addComment() {
            const input = document.getElementById('commentInput');
            const text = input.value.trim();
            
            if (!text) {
                alert('댓글을 입력해주세요.');
                return;
            }
            
            if (!currentProductId) return;
            
            // 댓글 데이터
            const comment = {
                id: Date.now(),
                text: text,
                author: '나',
                timestamp: new Date().toISOString(),
                likes: 0
            };
            
            // 상품별 댓글 저장
            if (!productComments[currentProductId]) {
                productComments[currentProductId] = [];
            }
            productComments[currentProductId].unshift(comment);
            
            // LocalStorage 저장
            localStorage.setItem('productComments', JSON.stringify(productComments));
            
            // 댓글 목록 갱신
            renderComments();
            
            // 입력창 초기화
            input.value = '';
            
            // 햅틱 & 성공 메시지
            hapticFeedback('success');
            showSuccess('댓글이 등록되었습니다!');
        }

        // 댓글 렌더링
        function renderComments() {
            const commentList = document.getElementById('commentList');
            const commentCount = document.getElementById('commentCount');
            
            if (!currentProductId || !commentList) return;
            
            const comments = productComments[currentProductId] || [];
            commentCount.textContent = comments.length;
            
            if (comments.length === 0) {
                commentList.innerHTML = '<p class="text-center text-gray-400 py-8">첫 댓글을 남겨보세요!</p>';
                return;
            }
            
            commentList.innerHTML = comments.map(comment => `
                <div class="flex gap-3 p-3 hover:bg-gray-50 rounded-xl transition">
                    <div class="w-10 h-10 rounded-full bg-gradient-to-br from-orange-400 to-orange-500 flex items-center justify-center text-white font-bold flex-shrink-0">
                        ${comment.author[0]}
                    </div>
                    <div class="flex-1">
                        <div class="flex items-center gap-2 mb-1">
                            <span class="font-semibold text-sm">${comment.author}</span>
                            <span class="text-xs text-gray-400">${getTimeAgo(comment.timestamp)}</span>
                        </div>
                        <p class="text-sm text-gray-700">${comment.text}</p>
                        <div class="flex items-center gap-4 mt-2">
                            <button onclick="likeComment(${comment.id})" class="text-xs text-gray-500 hover:text-orange-600 flex items-center gap-1">
                                <span>❤️</span>
                                <span>${comment.likes > 0 ? comment.likes : ''}</span>
                            </button>
                            <button onclick="deleteComment(${comment.id})" class="text-xs text-gray-500 hover:text-red-600">
                                삭제
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // 댓글 좋아요
        function likeComment(commentId) {
            if (!currentProductId) return;
            
            const comments = productComments[currentProductId];
            const comment = comments.find(c => c.id === commentId);
            
            if (comment) {
                comment.likes = (comment.likes || 0) + 1;
                localStorage.setItem('productComments', JSON.stringify(productComments));
                renderComments();
                hapticFeedback('light');
            }
        }

        // 댓글 삭제
        function deleteComment(commentId) {
            if (!currentProductId) return;
            
            if (!confirm('댓글을 삭제하시겠습니까?')) return;
            
            productComments[currentProductId] = productComments[currentProductId].filter(c => c.id !== commentId);
            localStorage.setItem('productComments', JSON.stringify(productComments));
            renderComments();
            showSuccess('댓글이 삭제되었습니다.');
        }

        // 카카오톡 공유
        function shareToKakao() {
            // 실제로는 Kakao SDK 필요
            const productName = document.getElementById('modalProductName').textContent;
            const url = `https://orango.app/product/${currentProductId}`;
            
            // 클립보드에 복사
            navigator.clipboard.writeText(`${productName} - ${url}`).then(() => {
                showSuccess('링크가 복사되었습니다!\n카카오톡에서 공유하세요 💬');
                hapticFeedback('success');
            });
        }

        // 인스타그램 공유
        function shareToInstagram() {
            const productName = document.getElementById('modalProductName').textContent;
            const url = `https://orango.app/product/${currentProductId}`;
            
            navigator.clipboard.writeText(`${productName} - ${url}`).then(() => {
                showSuccess('링크가 복사되었습니다!\n인스타그램 스토리에서 공유하세요 📷');
                hapticFeedback('success');
            });
        }

        // 링크 복사
        function copyLink() {
            const url = `https://orango.app/product/${currentProductId}`;
            
            navigator.clipboard.writeText(url).then(() => {
                showSuccess('링크가 복사되었습니다! 📋');
                hapticFeedback('success');
            });
        }

        // 시간 표시 (상대 시간)
        function getTimeAgo(timestamp) {
            const now = new Date();
            const time = new Date(timestamp);
            const diff = Math.floor((now - time) / 1000);
            
            if (diff < 60) return '방금 전';
            if (diff < 3600) return Math.floor(diff / 60) + '분 전';
            if (diff < 86400) return Math.floor(diff / 3600) + '시간 전';
            if (diff < 604800) return Math.floor(diff / 86400) + '일 전';
            
            return time.toLocaleDateString('ko-KR');
        }

        // 상품 모달 열 때 댓글 로드
        const originalOpenProductModal = window.openProductModal || function() {};
        window.openProductModal = function(productId) {
            currentProductId = productId;
            originalOpenProductModal(productId);
            
            // 댓글 렌더링
            setTimeout(() => renderComments(), 100);
        };

        // ========== 댓글 모달 ==========
        function getCommentCount(productId) {
            const comments = productComments[productId] || [];
            return comments.length;
        }

        function openCommentModal(productId) {
            currentProductId = productId;
            const modal = document.getElementById('commentModal');
            const sheet = document.getElementById('commentSheet');
            
            modal.classList.add('active');
            modal.style.background = 'rgba(0,0,0,0)';
            
            // 애니메이션
            setTimeout(() => {
                modal.style.background = 'rgba(0,0,0,0.5)';
                sheet.style.transform = 'translateY(0)';
            }, 10);
            
            renderCommentsInModal();
            
            // 드래그 이벤트 추가
            initCommentSheetDrag();
            
            // 입력창 포커스
            setTimeout(() => {
                document.getElementById('commentModalInput').focus();
            }, 400);
        }

        function closeCommentModal() {
            const modal = document.getElementById('commentModal');
            const sheet = document.getElementById('commentSheet');
            
            modal.style.background = 'rgba(0,0,0,0)';
            sheet.style.transform = 'translateY(100%)';
            
            setTimeout(() => {
                modal.classList.remove('active');
                currentProductId = null;
            }, 300);
            
            // 피드 댓글 개수 업데이트
            if (typeof renderFeed === 'function') {
                renderFeed();
            }
        }

        // 하단 시트 드래그
        let isDraggingSheet = false;
        let sheetStartY = 0;
        let sheetCurrentY = 0;

        function initCommentSheetDrag() {
            const handle = document.getElementById('commentDragHandle');
            const sheet = document.getElementById('commentSheet');
            
            if (!handle || !sheet) return;
            
            handle.addEventListener('touchstart', (e) => {
                isDraggingSheet = true;
                sheetStartY = e.touches[0].clientY;
            });
            
            document.addEventListener('touchmove', (e) => {
                if (!isDraggingSheet) return;
                
                sheetCurrentY = e.touches[0].clientY - sheetStartY;
                
                if (sheetCurrentY > 0) {
                    sheet.style.transform = `translateY(${sheetCurrentY}px)`;
                }
            });
            
            document.addEventListener('touchend', () => {
                if (!isDraggingSheet) return;
                
                isDraggingSheet = false;
                
                // 50px 이상 드래그하면 닫기
                if (sheetCurrentY > 100) {
                    closeCommentModal();
                } else {
                    sheet.style.transform = 'translateY(0)';
                }
                
                sheetCurrentY = 0;
            });
        }

        function renderCommentsInModal() {
            const commentList = document.getElementById('commentModalList');
            const commentCount = document.getElementById('commentModalCount');
            
            if (!currentProductId || !commentList) return;
            
            const comments = productComments[currentProductId] || [];
            
            if (commentCount) {
                commentCount.textContent = comments.length;
            }
            
            if (comments.length === 0) {
                commentList.innerHTML = `
                    <div class="flex flex-col items-center justify-center py-16 text-center">
                        <div class="text-6xl mb-4">💬</div>
                        <p class="text-gray-500 text-base font-semibold mb-1">아직 댓글이 없어요</p>
                        <p class="text-gray-400 text-sm">첫 댓글을 남겨보세요!</p>
                    </div>
                `;
                return;
            }
            
            commentList.innerHTML = comments.map(comment => `
                <div class="flex gap-3 mb-5 fade-in">
                    <div class="w-9 h-9 rounded-full bg-gradient-to-br from-orange-400 to-orange-500 flex items-center justify-center text-white font-bold text-sm flex-shrink-0">
                        ${comment.author[0]}
                    </div>
                    <div class="flex-1">
                        <div class="flex items-center gap-2 mb-1">
                            <span class="font-semibold text-sm">${comment.author}</span>
                            <span class="text-xs text-gray-400">${getTimeAgo(comment.timestamp)}</span>
                        </div>
                        <p class="text-sm text-gray-800 leading-relaxed mb-2">${comment.text}</p>
                        <div class="flex items-center gap-4">
                            <button onclick="likeCommentInModal(${comment.id})" class="text-xs text-gray-500 hover:text-orange-600 flex items-center gap-1 transition">
                                <span>${comment.likes > 0 ? '❤️' : '🤍'}</span>
                                <span class="font-medium">${comment.likes > 0 ? comment.likes : '좋아요'}</span>
                            </button>
                            <button onclick="replyComment(${comment.id})" class="text-xs text-gray-500 hover:text-orange-600 font-medium transition">
                                답글
                            </button>
                            <button onclick="deleteCommentInModal(${comment.id})" class="text-xs text-gray-500 hover:text-red-600 font-medium transition">
                                삭제
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function addCommentFromModal() {
            const input = document.getElementById('commentModalInput');
            const text = input.value.trim();
            
            if (!text) {
                hapticFeedback('error');
                return;
            }
            
            if (!currentProductId) return;
            
            // 댓글 데이터
            const comment = {
                id: Date.now(),
                text: text,
                author: '나',
                timestamp: new Date().toISOString(),
                likes: 0
            };
            
            // 상품별 댓글 저장
            if (!productComments[currentProductId]) {
                productComments[currentProductId] = [];
            }
            productComments[currentProductId].unshift(comment);
            
            // LocalStorage 저장
            localStorage.setItem('productComments', JSON.stringify(productComments));
            
            // 댓글 목록 갱신
            renderCommentsInModal();
            
            // 입력창 초기화
            input.value = '';
            
            // 햅틱 & 성공 메시지
            hapticFeedback('success');
            
            // 스크롤 맨 위로
            document.getElementById('commentModalList').scrollTop = 0;
        }

        function likeCommentInModal(commentId) {
            if (!currentProductId) return;
            
            const comments = productComments[currentProductId];
            const comment = comments.find(c => c.id === commentId);
            
            if (comment) {
                comment.likes = (comment.likes || 0) + 1;
                localStorage.setItem('productComments', JSON.stringify(productComments));
                renderCommentsInModal();
                hapticFeedback('light');
            }
        }

        function deleteCommentInModal(commentId) {
            if (!currentProductId) return;
            
            if (!confirm('댓글을 삭제하시겠습니까?')) return;
            
            productComments[currentProductId] = productComments[currentProductId].filter(c => c.id !== commentId);
            localStorage.setItem('productComments', JSON.stringify(productComments));
            renderCommentsInModal();
            hapticFeedback('success');
        }

        function replyComment(commentId) {
            const input = document.getElementById('commentModalInput');
            input.value = '@답글 ';
            input.focus();
        }

        function shareProduct(productId) {
            const url = `https://orango.app/product/${productId}`;
            
            if (navigator.share) {
                navigator.share({
                    title: 'ORANGO - 상품 공유',
                    text: '이 상품 어때요?',
                    url: url
                }).catch(() => {});
            } else {
                navigator.clipboard.writeText(url).then(() => {
                    showSuccess('링크가 복사되었습니다! 📋');
                    hapticFeedback('success');
                });
            }
        }

        function addToBookmark(productId) {
            showSuccess('북마크에 저장되었습니다! 📌');
            hapticFeedback('light');
        }

        // ========== 쿠폰/포인트 시스템 ==========
        let userCoupons = JSON.parse(localStorage.getItem('userCoupons') || '[]');
        let userPoints = parseInt(localStorage.getItem('userPoints') || '2500');
        let pointHistory = JSON.parse(localStorage.getItem('pointHistory') || '[]');

        // 사용 가능한 쿠폰 목록
        const availableCoupons = [
            {
                id: 'WELCOME2024',
                name: '신규 회원 환영',
                discount: 10000,
                type: 'fixed',
                minPrice: 50000,
                expiryDate: '2024-03-31',
                description: '5만원 이상 구매시',
                used: false
            },
            {
                id: 'FURNITURE20',
                name: '가구 20% 할인',
                discount: 20,
                type: 'percent',
                minPrice: 100000,
                maxDiscount: 50000,
                expiryDate: '2024-02-28',
                description: '10만원 이상 가구 구매시',
                used: false
            },
            {
                id: 'FREESHIP',
                name: '무료 배송',
                discount: 3000,
                type: 'shipping',
                minPrice: 0,
                expiryDate: '2024-12-31',
                description: '전 상품 무료 배송',
                used: false
            }
        ];

        // 쿠폰 페이지 열기
        function openCouponPage() {
            document.getElementById('myPage').classList.remove('active');
            document.getElementById('couponPage').classList.add('active');
            window.scrollTo({ top: 0 });
            
            renderCoupons();
            renderPointHistory();
        }

        function closeCouponPage() {
            document.getElementById('couponPage').classList.remove('active');
            document.getElementById('myPage').classList.add('active');
        }

        // 탭 전환
        function switchCouponTab(tab) {
            document.querySelectorAll('.coupon-tab').forEach(t => {
                t.classList.remove('border-orange-600', 'text-orange-600');
                t.classList.add('text-gray-500');
            });
            document.querySelector(`[data-tab="${tab}"]`).classList.add('border-orange-600', 'text-orange-600');
            document.querySelector(`[data-tab="${tab}"]`).classList.remove('text-gray-500');

            if (tab === 'coupon') {
                document.getElementById('couponTabContent').classList.remove('hidden');
                document.getElementById('pointTabContent').classList.add('hidden');
            } else {
                document.getElementById('couponTabContent').classList.add('hidden');
                document.getElementById('pointTabContent').classList.remove('hidden');
            }
        }

        // 쿠폰 등록
        function registerCoupon() {
            const input = document.getElementById('couponCodeInput');
            const code = input.value.trim().toUpperCase();
            
            if (!code) {
                alert('쿠폰 코드를 입력해주세요.');
                return;
            }

            // 이미 등록된 쿠폰인지 확인
            if (userCoupons.some(c => c.id === code)) {
                alert('이미 등록된 쿠폰입니다.');
                input.value = '';
                return;
            }

            // 유효한 쿠폰인지 확인
            const coupon = availableCoupons.find(c => c.id === code);
            
            if (!coupon) {
                alert('유효하지 않은 쿠폰 코드입니다.');
                input.value = '';
                return;
            }

            // 쿠폰 등록
            userCoupons.push({ ...coupon, registeredDate: new Date().toISOString() });
            localStorage.setItem('userCoupons', JSON.stringify(userCoupons));
            
            input.value = '';
            showSuccess('쿠폰이 등록되었습니다! 🎫');
            hapticFeedback('success');
            
            renderCoupons();
        }

        // 쿠폰 렌더링
        function renderCoupons() {
            const availableList = document.getElementById('availableCouponList');
            const usedList = document.getElementById('usedCouponList');
            const countEl = document.getElementById('availableCouponCount');

            const available = userCoupons.filter(c => !c.used);
            const used = userCoupons.filter(c => c.used);

            countEl.textContent = available.length;

            // 사용 가능한 쿠폰
            if (available.length === 0) {
                availableList.innerHTML = `
                    <div class="text-center py-12">
                        <div class="text-6xl mb-3">🎫</div>
                        <p class="text-gray-400 mb-2">사용 가능한 쿠폰이 없어요</p>
                        <p class="text-sm text-gray-400">쿠폰 코드를 등록해보세요!</p>
                    </div>
                `;
            } else {
                availableList.innerHTML = available.map(coupon => `
                    <div class="border-2 border-orange-200 bg-orange-50 rounded-2xl p-5 relative overflow-hidden">
                        <div class="absolute top-0 right-0 w-20 h-20 bg-orange-200 rounded-bl-full opacity-50"></div>
                        <div class="relative">
                            <div class="flex items-start justify-between mb-3">
                                <div>
                                    <h4 class="font-bold text-lg mb-1">${coupon.name}</h4>
                                    <p class="text-sm text-gray-600">${coupon.description}</p>
                                </div>
                                <div class="text-right">
                                    <p class="text-2xl font-bold text-orange-600">
                                        ${coupon.type === 'percent' ? coupon.discount + '%' : coupon.discount.toLocaleString() + '원'}
                                    </p>
                                </div>
                            </div>
                            <div class="flex items-center justify-between text-xs">
                                <span class="text-gray-500">유효기간: ${coupon.expiryDate}까지</span>
                                <button onclick="useCoupon('${coupon.id}')" class="px-4 py-2 bg-orange-600 text-white rounded-lg font-semibold hover:bg-orange-700">
                                    사용하기
                                </button>
                            </div>
                        </div>
                    </div>
                `).join('');
            }

            // 사용 완료 쿠폰
            if (used.length === 0) {
                usedList.innerHTML = `<p class="text-center text-gray-400 py-8">사용한 쿠폰이 없습니다</p>`;
            } else {
                usedList.innerHTML = used.map(coupon => `
                    <div class="border border-gray-200 bg-gray-50 rounded-2xl p-5 opacity-60">
                        <div class="flex items-start justify-between">
                            <div>
                                <h4 class="font-bold mb-1">${coupon.name}</h4>
                                <p class="text-sm text-gray-500">사용 완료</p>
                            </div>
                            <p class="text-lg font-bold text-gray-400">
                                ${coupon.type === 'percent' ? coupon.discount + '%' : coupon.discount.toLocaleString() + '원'}
                            </p>
                        </div>
                    </div>
                `).join('');
            }
        }

        // 쿠폰 사용
        function useCoupon(couponId) {
            alert('🛒 장바구니나 결제 페이지에서 쿠폰을 선택할 수 있어요!');
        }

        // 포인트 적립
        function earnPoints(amount, reason) {
            userPoints += amount;
            localStorage.setItem('userPoints', userPoints);
            
            pointHistory.unshift({
                type: 'earn',
                amount: amount,
                reason: reason,
                date: new Date().toISOString()
            });
            localStorage.setItem('pointHistory', JSON.stringify(pointHistory));
            
            showSuccess(`+${amount}P 적립되었습니다!`);
            hapticFeedback('success');
        }

        // 포인트 사용
        function usePoints(amount, reason) {
            if (userPoints < amount) {
                alert('포인트가 부족합니다.');
                return false;
            }
            
            userPoints -= amount;
            localStorage.setItem('userPoints', userPoints);
            
            pointHistory.unshift({
                type: 'use',
                amount: amount,
                reason: reason,
                date: new Date().toISOString()
            });
            localStorage.setItem('pointHistory', JSON.stringify(pointHistory));
            
            return true;
        }

        // 포인트 히스토리 렌더링
        function renderPointHistory() {
            const list = document.getElementById('pointHistoryList');
            const currentPointsEl = document.getElementById('currentPoints');
            
            currentPointsEl.textContent = userPoints.toLocaleString();

            // 기본 히스토리 (없으면 생성)
            if (pointHistory.length === 0) {
                pointHistory = [
                    { type: 'earn', amount: 500, reason: '리뷰 작성', date: new Date(Date.now() - 86400000).toISOString() },
                    { type: 'use', amount: 350, reason: '상품 구매', date: new Date(Date.now() - 172800000).toISOString() },
                    { type: 'earn', amount: 1000, reason: '친구 추천', date: new Date(Date.now() - 259200000).toISOString() },
                    { type: 'earn', amount: 850, reason: '구매 적립 (1%)', date: new Date(Date.now() - 345600000).toISOString() }
                ];
                localStorage.setItem('pointHistory', JSON.stringify(pointHistory));
            }

            list.innerHTML = pointHistory.map(item => `
                <div class="flex items-center justify-between py-3 border-b">
                    <div>
                        <p class="font-semibold text-sm">${item.reason}</p>
                        <p class="text-xs text-gray-500">${new Date(item.date).toLocaleDateString('ko-KR')}</p>
                    </div>
                    <p class="font-bold ${item.type === 'earn' ? 'text-green-600' : 'text-red-600'}">
                        ${item.type === 'earn' ? '+' : '-'}${item.amount.toLocaleString()}P
                    </p>
                </div>
            `).join('');
        }
    </script>
</body>
</html>
