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
            <div class="max-w-2xl mx-auto px-4 py-3">
                <h2 class="text-xl font-bold text-center">MY</h2>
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
                        <p class="text-orange-100 text-sm">orange@example.com</p>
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
                    <button onclick="alert('찜한 상품 페이지 (준비 중)')" class="w-full flex items-center justify-between py-3 hover:bg-gray-50 rounded-lg px-2 transition">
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
                    <button onclick="searchKeyword('#목걸이')" class="px-4 py-2
