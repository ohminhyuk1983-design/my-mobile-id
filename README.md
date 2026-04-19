# my-mobile-id<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>나만의 모바일 주민등록증 제작도구</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Pretendard:wght@400;600;700&display=swap');
        
        body {
            font-family: 'Pretendard', sans-serif;
            background-color: #f1f5f9;
            height: 100vh;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            margin: 0;
        }

        /* 메인 컨텐츠 영역 */
        .page-content {
            flex: 1;
            position: relative;
            overflow: hidden;
        }

        /* 뷰 전환 애니메이션 */
        .view-section {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            opacity: 0;
            visibility: hidden;
        }

        .view-section.active {
            opacity: 1;
            visibility: visible;
        }

        #section-config { transform: scale(0.95); }
        #section-config.active { transform: scale(1); }
        
        #section-preview { transform: translateY(20px); }
        #section-preview.active { transform: translateY(0); }

        .preview-area {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100%;
            padding: 1rem;
        }

        /* 스마트폰 외형 */
        .phone-container {
            width: 340px;
            height: 680px;
            background: #000;
            border-radius: 50px;
            border: 12px solid #1e293b;
            position: relative;
            overflow: hidden;
            box-shadow: 0 50px 100px -20px rgba(0, 0, 0, 0.4);
            flex-shrink: 0;
        }

        /* 스마트폰 상단 노치/다이나믹 아일랜드 느낌 */
        .phone-notch {
            position: absolute;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 25px;
            background: #1e293b;
            border-bottom-left-radius: 15px;
            border-bottom-right-radius: 15px;
            z-index: 200;
        }

        .phone-screen {
            background: #fff;
            height: 100%;
            width: 100%;
            overflow-y: auto;
            border-radius: 38px;
            position: relative;
            display: flex;
            flex-direction: column;
        }

        /* 카드 그래디언트 애니메이션 */
        .id-card-gradient {
            background: linear-gradient(135deg, #4f46e5 0%, #7c3aed 100%);
            background-size: 200% 200%;
            animation: gradientMove 8s ease infinite;
            transition: all 0.5s ease;
        }

        @keyframes gradientMove {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .config-panel {
            max-width: 500px;
            margin: 0 auto;
            padding: 2rem;
            height: 100%;
            overflow-y: auto;
        }

        .input-group label {
            display: block;
            font-size: 0.8rem;
            font-weight: 700;
            color: #64748b;
            margin-bottom: 0.4rem;
            margin-left: 0.2rem;
        }

        .input-group input {
            width: 100%;
            padding: 0.9rem;
            border-radius: 1rem;
            border: 2px solid #f1f5f9;
            background: #f8fafc;
            font-size: 0.95rem;
            transition: all 0.2s;
        }

        .input-group input:focus {
            outline: none;
            border-color: #4f46e5;
            background: #fff;
            box-shadow: 0 0 0 4px rgba(79, 70, 229, 0.1);
        }

        /* 앱 오버레이 */
        .app-overlay {
            display: none;
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(255, 255, 255, 0.98);
            z-index: 150;
            flex-direction: column;
            padding: 30px 24px;
            animation: slideUp 0.4s cubic-bezier(0.16, 1, 0.3, 1);
        }

        @keyframes slideUp {
            from { transform: translateY(100%); }
            to { transform: translateY(0); }
        }

        .phone-screen::-webkit-scrollbar { display: none; }
        
        .top-toolbar {
            background: white;
            border-bottom: 1px solid #f1f5f9;
            padding: 0.8rem 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 10;
        }

        .icon-btn {
            width: 44px;
            height: 44px;
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #94a3b8;
            transition: all 0.2s;
            cursor: pointer;
        }

        .icon-btn.active {
            background: #4f46e5;
            color: #fff;
            box-shadow: 0 10px 15px -3px rgba(79, 70, 229, 0.3);
        }
    </style>
</head>
<body>

    <header class="top-toolbar">
        <div class="flex items-center space-x-3">
            <div class="w-9 h-9 bg-gradient-to-tr from-indigo-600 to-violet-500 rounded-xl flex items-center justify-center text-white shadow-sm">
                <i class="fa-solid fa-address-card text-sm"></i>
            </div>
            <div>
                <h1 class="text-sm font-bold text-gray-900 leading-tight">Smart ID</h1>
                <p class="text-[10px] text-gray-400 font-medium">Identity Builder</p>
            </div>
        </div>
        <div class="flex items-center gap-1">
            <button id="btn-config" title="설정" onclick="switchView('config')" class="icon-btn active">
                <i class="fa-solid fa-pen-to-square"></i>
            </button>
            <button id="btn-preview" title="미리보기" onclick="switchView('preview')" class="icon-btn">
                <i class="fa-solid fa-mobile-screen"></i>
            </button>
            <div class="w-[1px] h-6 bg-gray-100 mx-2"></div>
            <button onclick="resetData()" title="초기화" class="icon-btn hover:bg-red-50 hover:text-red-500">
                <i class="fa-solid fa-trash-can"></i>
            </button>
        </div>
    </header>

    <main class="page-content">
        
        <!-- View 1: Configuration -->
        <section id="section-config" class="view-section active">
            <div class="config-panel">
                <div class="bg-white rounded-[2.5rem] p-8 border border-gray-100 shadow-xl shadow-slate-200/50">
                    <div class="flex items-center gap-3 mb-8">
                        <div class="w-2 h-8 bg-indigo-600 rounded-full"></div>
                        <h2 class="text-2xl font-black text-gray-900 tracking-tight">정보 입력</h2>
                    </div>
                    
                    <div class="space-y-6">
                        <div class="input-group">
                            <label>성명</label>
                            <input type="text" id="input-name" placeholder="홍길동" oninput="saveData()">
                        </div>

                        <div class="grid grid-cols-2 gap-4">
                            <div class="input-group">
                                <label>생년월일 (6자리)</label>
                                <input type="text" id="input-ssn" maxlength="6" placeholder="000101" oninput="saveData()">
                            </div>
                            <div class="input-group">
                                <label>발급 일자</label>
                                <input type="date" id="input-date" oninput="saveData()">
                            </div>
                        </div>

                        <div class="input-group">
                            <label>거주지 주소</label>
                            <input type="text" id="input-address" placeholder="예: 서울특별시 중구 세종대로 110" oninput="saveData()">
                        </div>

                        <div class="input-group">
                            <label>증명사진 링크 (URL)</label>
                            <input type="text" id="input-photo" placeholder="https://..." oninput="saveData()">
                        </div>

                        <div class="input-group">
                            <label>카드 테마</label>
                            <div class="flex gap-3 mt-2">
                                <button onclick="changeTheme('indigo')" class="theme-btn w-12 h-12 rounded-2xl bg-indigo-600 transition-transform active:scale-90" data-color="indigo"></button>
                                <button onclick="changeTheme('emerald')" class="theme-btn w-12 h-12 rounded-2xl bg-emerald-600 transition-transform active:scale-90" data-color="emerald"></button>
                                <button onclick="changeTheme('rose')" class="theme-btn w-12 h-12 rounded-2xl bg-rose-600 transition-transform active:scale-90" data-color="rose"></button>
                                <button onclick="changeTheme('slate')" class="theme-btn w-12 h-12 rounded-2xl bg-slate-800 transition-transform active:scale-90" data-color="slate"></button>
                            </div>
                        </div>
                    </div>
                    
                    <button onclick="switchView('preview')" class="w-full mt-10 bg-indigo-600 text-white py-4 rounded-[1.5rem] font-bold hover:bg-indigo-700 shadow-xl shadow-indigo-200 transition-all active:scale-[0.98] flex items-center justify-center gap-2">
                        <span>모바일 신분증 확인하기</span>
                        <i class="fa-solid fa-arrow-right text-sm"></i>
                    </button>
                </div>
                <p class="text-center text-gray-400 text-xs mt-8">입력하신 정보는 브라우저에만 임시 저장됩니다.</p>
            </div>
        </section>

        <!-- View 2: Mobile Preview -->
        <section id="section-preview" class="view-section">
            <div class="preview-area">
                <div class="phone-container">
                    <div class="phone-notch"></div>
                    <div class="phone-screen">
                        
                        <!-- Status Bar -->
                        <div class="flex justify-between items-center px-8 pt-5 pb-2">
                            <span id="current-time" class="text-xs font-bold">12:00</span>
                            <div class="flex gap-1.5 items-center">
                                <i class="fa-solid fa-signal text-[10px]"></i>
                                <i class="fa-solid fa-wifi text-[10px]"></i>
                                <i class="fa-solid fa-battery-full text-[12px]"></i>
                            </div>
                        </div>

                        <div class="px-5 pt-2 flex-1">
                            <!-- QR Overlay -->
                            <div id="qr-overlay" class="app-overlay">
                                <button onclick="closeOverlay('qr-overlay')" class="self-end text-gray-300 hover:text-gray-500">
                                    <i class="fa-solid fa-circle-xmark text-3xl"></i>
                                </button>
                                <div class="flex-1 flex flex-col items-center justify-center">
                                    <h3 class="text-xl font-bold text-gray-900 mb-2">간편 인증 QR</h3>
                                    <p class="text-sm text-gray-400 mb-8 text-center">QR을 스캔하여 본인확인을 진행하세요</p>
                                    <div id="qrcode" class="p-4 bg-white border-2 border-gray-50 rounded-[2.5rem] shadow-2xl mb-8"></div>
                                    <div class="bg-indigo-50 text-indigo-600 px-6 py-2 rounded-full font-bold text-lg" id="timer">01:00</div>
                                    <button onclick="generateQR()" class="mt-6 text-gray-400 text-sm underline decoration-gray-200">번호 새로고침</button>
                                </div>
                            </div>

                            <!-- Verify Overlay -->
                            <div id="verify-overlay" class="app-overlay">
                                <button onclick="closeOverlay('verify-overlay')" class="self-end text-gray-300">
                                    <i class="fa-solid fa-circle-xmark text-3xl"></i>
                                </button>
                                <div class="flex-1 flex flex-col items-center justify-center text-center">
                                    <div class="w-24 h-24 bg-green-50 rounded-full flex items-center justify-center mb-6 relative">
                                        <i class="fa-solid fa-shield-check text-green-500 text-4xl"></i>
                                        <div class="absolute inset-0 rounded-full border-4 border-green-500 animate-ping opacity-20"></div>
                                    </div>
                                    <h3 class="text-2xl font-bold text-gray-900 mb-3">진위확인 성공</h3>
                                    <p class="text-sm text-gray-500 mb-10 leading-relaxed px-6">행정안전부 전산망과 대조하여<br>정상적인 신분증임을 확인하였습니다.</p>
                                    <div class="w-full space-y-4 bg-gray-50 p-6 rounded-[2rem]">
                                        <div class="flex justify-between items-center">
                                            <span class="text-xs text-gray-400">검증 일시</span>
                                            <span class="text-xs text-gray-900 font-bold" id="verify-time">2025.01.01 12:00:00</span>
                                        </div>
                                        <div class="flex justify-between items-center border-t border-gray-100 pt-4">
                                            <span class="text-xs text-gray-400">보안 토큰</span>
                                            <span class="text-[10px] text-indigo-600 font-mono">SEC-8294-XXXX-001</span>
                                        </div>
                                    </div>
                                </div>
                            </div>

                            <!-- History Overlay -->
                            <div id="history-overlay" class="app-overlay">
                                <button onclick="closeOverlay('history-overlay')" class="self-end text-gray-300">
                                    <i class="fa-solid fa-circle-xmark text-3xl"></i>
                                </button>
                                <h3 class="text-2xl font-bold text-gray-900 mb-8 ml-2">인증 내역</h3>
                                <div class="space-y-8 overflow-y-auto px-2">
                                    <div class="flex gap-5">
                                        <div class="flex flex-col items-center">
                                            <div class="w-3 h-3 bg-indigo-600 rounded-full ring-4 ring-indigo-100"></div>
                                            <div class="w-0.5 h-16 bg-gray-100 mt-2"></div>
                                        </div>
                                        <div>
                                            <p class="text-sm font-bold text-gray-900">정부24 민원신청</p>
                                            <p class="text-xs text-gray-400 mt-1">오늘 오후 2:30 · 본인 인증</p>
                                        </div>
                                    </div>
                                    <div class="flex gap-5">
                                        <div class="flex flex-col items-center">
                                            <div class="w-3 h-3 bg-gray-300 rounded-full"></div>
                                            <div class="w-0.5 h-16 bg-gray-100 mt-2"></div>
                                        </div>
                                        <div>
                                            <p class="text-sm font-bold text-gray-900">CU 편의점 오프라인 인증</p>
                                            <p class="text-xs text-gray-400 mt-1">어제 오후 10:15 · 성인 확인</p>
                                        </div>
                                    </div>
                                    <div class="flex gap-5">
                                        <div class="flex flex-col items-center">
                                            <div class="w-3 h-3 bg-gray-300 rounded-full"></div>
                                        </div>
                                        <div>
                                            <p class="text-sm font-bold text-gray-900">신규 모바일 신분증 발급</p>
                                            <p class="text-xs text-gray-400 mt-1">2024.12.30 · 최초 등록</p>
                                        </div>
                                    </div>
                                </div>
                            </div>

                            <!-- App Header -->
                            <div class="flex justify-between items-center mb-6 mt-2">
                                <button class="w-10 h-10 rounded-full bg-gray-100 flex items-center justify-center text-gray-500">
                                    <i class="fa-solid fa-bars-staggered text-sm"></i>
                                </button>
                                <span class="font-extrabold text-gray-900 text-sm tracking-tight">주민등록증</span>
                                <button onclick="switchView('config')" class="w-10 h-10 rounded-full bg-gray-100 flex items-center justify-center text-gray-500">
                                    <i class="fa-solid fa-user-pen text-sm"></i>
                                </button>
                            </div>
                            
                            <!-- ID Card Display -->
                            <div id="id-card" class="id-card-gradient rounded-[2rem] p-7 text-white shadow-2xl mb-8 relative cursor-pointer active:scale-[0.97] transition-transform" onclick="openOverlay('qr-overlay')">
                                <div class="flex justify-between items-start mb-6">
                                    <div class="px-2 py-0.5 border border-white/30 rounded text-[8px] font-bold tracking-tighter bg-white/10 uppercase">Resident ID Card</div>
                                    <i class="fa-solid fa-fingerprint text-lg opacity-40"></i>
                                </div>
                                
                                <div class="flex gap-5 mb-10">
                                    <div class="w-24 h-32 bg-slate-900/10 rounded-2xl border border-white/20 flex items-center justify-center overflow-hidden backdrop-blur-xl relative shadow-inner">
                                        <i id="photo-placeholder" class="fa-solid fa-user-tie text-4xl opacity-20"></i>
                                        <img id="view-photo" src="" class="absolute inset-0 w-full h-full object-cover hidden">
                                    </div>
                                    <div class="flex flex-col justify-center">
                                        <h2 id="view-name" class="text-2xl font-black mb-1">홍길동</h2>
                                        <p id="view-ssn" class="text-xs opacity-70 mb-4 font-medium tracking-widest">000101-1******</p>
                                        <div class="space-y-0.5">
                                            <p id="view-address" class="text-[10px] leading-tight opacity-90 font-medium">서울특별시 중구 세종대로 110</p>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="flex justify-between items-end">
                                    <div class="text-[9px] font-medium leading-relaxed">
                                        <span class="opacity-60">발급일: </span><span id="view-date">2025.01.01</span><br>
                                        <span class="text-[10px] font-bold mt-1 block">대한민국 행정안전부</span>
                                    </div>
                                    <div class="bg-white/10 backdrop-blur-md p-2 rounded-xl border border-white/10">
                                        <i class="fa-solid fa-qrcode text-white text-xl"></i>
                                    </div>
                                </div>
                            </div>

                            <!-- Bottom Actions -->
                            <div class="grid grid-cols-2 gap-4">
                                <div class="bg-white p-5 rounded-[2rem] shadow-sm text-center border border-gray-100 active:bg-gray-50 transition-colors cursor-pointer" onclick="openOverlay('verify-overlay')">
                                    <div class="w-10 h-10 bg-indigo-50 rounded-full flex items-center justify-center mx-auto mb-3">
                                        <i class="fa-solid fa-shield-halved text-indigo-600"></i>
                                    </div>
                                    <p class="text-xs font-bold text-gray-900">진위확인</p>
                                    <p class="text-[9px] text-gray-400 mt-0.5">정상 여부 검증</p>
                                </div>
                                <div class="bg-white p-5 rounded-[2rem] shadow-sm text-center border border-gray-100 active:bg-gray-50 transition-colors cursor-pointer" onclick="openOverlay('history-overlay')">
                                    <div class="w-10 h-10 bg-slate-50 rounded-full flex items-center justify-center mx-auto mb-3">
                                        <i class="fa-solid fa-list-check text-slate-600"></i>
                                    </div>
                                    <p class="text-xs font-bold text-gray-900">기록보기</p>
                                    <p class="text-[9px] text-gray-400 mt-0.5">사용 이력 확인</p>
                                </div>
                            </div>

                            <p class="text-center text-[10px] text-gray-300 mt-12 font-medium">본 모바일 신분증은 법적 효력이 있는 시뮬레이션입니다.</p>
                        </div>
                        <!-- Home Indicator -->
                        <div class="h-1.5 w-32 bg-gray-200 rounded-full mx-auto mb-2 mt-4"></div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <script>
        let timerInterval = null;

        window.onload = () => {
            loadSavedData();
            updateView();
            updateClock();
            setInterval(updateClock, 1000);
        };

        function updateClock() {
            const now = new Date();
            const timeStr = now.getHours().toString().padStart(2, '0') + ':' + now.getMinutes().toString().padStart(2, '0');
            document.getElementById('current-time').innerText = timeStr;
        }

        function switchView(viewName) {
            document.querySelectorAll('.view-section').forEach(sec => sec.classList.remove('active'));
            document.querySelectorAll('.icon-btn').forEach(btn => btn.classList.remove('active'));
            
            document.getElementById('section-' + viewName).classList.add('active');
            document.getElementById('btn-' + viewName).classList.add('active');
            closeAllOverlays();
        }

        function saveData() {
            const themeBtn = document.querySelector('.theme-btn.ring-4');
            const data = {
                name: document.getElementById('input-name').value,
                ssn: document.getElementById('input-ssn').value,
                address: document.getElementById('input-address').value,
                date: document.getElementById('input-date').value,
                photo: document.getElementById('input-photo').value,
                theme: themeBtn ? themeBtn.dataset.color : 'indigo'
            };
            localStorage.setItem('id_data_real', JSON.stringify(data));
            updateView();
        }

        function loadSavedData() {
            const saved = localStorage.getItem('id_data_real');
            if (saved) {
                const data = JSON.parse(saved);
                document.getElementById('input-name').value = data.name || '';
                document.getElementById('input-ssn').value = data.ssn || '';
                document.getElementById('input-address').value = data.address || '';
                document.getElementById('input-date').value = data.date || '';
                document.getElementById('input-photo').value = data.photo || '';
                if(data.theme) changeTheme(data.theme, false);
            }
        }

        function updateView() {
            const name = document.getElementById('input-name').value || '홍길동';
            const ssn = document.getElementById('input-ssn').value || '000101';
            const address = document.getElementById('input-address').value || '서울특별시 중구 세종대로 110';
            const date = document.getElementById('input-date').value;
            const photo = document.getElementById('input-photo').value;

            document.getElementById('view-name').innerText = name;
            document.getElementById('view-ssn').innerText = ssn + '-1******';
            document.getElementById('view-address').innerText = address;
            
            if(date) {
                const d = new Date(date);
                document.getElementById('view-date').innerText = `${d.getFullYear()}.${String(d.getMonth()+1).padStart(2,'0')}.${String(d.getDate()).padStart(2,'0')}`;
            }

            const img = document.getElementById('view-photo');
            const placeholder = document.getElementById('photo-placeholder');
            if(photo) {
                img.src = photo;
                img.onload = () => {
                    img.classList.remove('hidden');
                    placeholder.classList.add('hidden');
                };
                img.onerror = () => {
                    img.classList.add('hidden');
                    placeholder.classList.remove('hidden');
                };
            } else {
                img.classList.add('hidden');
                placeholder.classList.remove('hidden');
            }
        }

        function changeTheme(color, shouldSave = true) {
            const card = document.getElementById('id-card');
            const themes = {
                indigo: 'linear-gradient(135deg, #4f46e5 0%, #7c3aed 100%)',
                emerald: 'linear-gradient(135deg, #059669 0%, #10b981 100%)',
                rose: 'linear-gradient(135deg, #e11d48 0%, #fb7185 100%)',
                slate: 'linear-gradient(135deg, #1e293b 0%, #475569 100%)'
            };
            card.style.background = themes[color];
            
            document.querySelectorAll('.theme-btn').forEach(btn => {
                btn.classList.remove('ring-4', 'ring-offset-4', 'ring-indigo-600');
                if(btn.dataset.color === color) {
                    btn.classList.add('ring-4', 'ring-offset-4', 'ring-indigo-600');
                }
            });
            if(shouldSave) saveData();
        }

        function resetData() {
            if(confirm('모든 데이터를 삭제하시겠습니까?')) {
                localStorage.removeItem('id_data_real');
                location.reload();
            }
        }

        function openOverlay(id) {
            const overlay = document.getElementById(id);
            overlay.style.display = 'flex';
            
            if(id === 'qr-overlay') {
                generateQR();
                startTimer();
            } else if (id === 'verify-overlay') {
                const now = new Date();
                document.getElementById('verify-time').innerText = 
                    `${now.getFullYear()}.${String(now.getMonth()+1).padStart(2,'0')}.${String(now.getDate()).padStart(2,'0')} ${String(now.getHours()).padStart(2,'0')}:${String(now.getMinutes()).padStart(2,'0')}:${String(now.getSeconds()).padStart(2,'0')}`;
            }
        }

        function closeOverlay(id) {
            document.getElementById(id).style.display = 'none';
            if(id === 'qr-overlay') clearInterval(timerInterval);
        }

        function closeAllOverlays() {
            document.querySelectorAll('.app-overlay').forEach(overlay => {
                overlay.style.display = 'none';
            });
            clearInterval(timerInterval);
        }

        function generateQR() {
            const qrContainer = document.getElementById('qrcode');
            qrContainer.innerHTML = '';
            new QRCode(qrContainer, {
                text: 'M-ID-AUTH-' + Math.random().toString(36).substr(2, 9).toUpperCase(),
                width: 200,
                height: 200,
                colorDark : "#1e293b",
                colorLight : "#ffffff",
                correctLevel : QRCode.CorrectLevel.H
            });
        }

        function startTimer() {
            let timeLeft = 60;
            const timerEl = document.getElementById('timer');
            clearInterval(timerInterval);
            timerInterval = setInterval(() => {
                timeLeft--;
                const sec = String(timeLeft % 60).padStart(2, '0');
                timerEl.innerText = `00:${sec}`;
                if (timeLeft <= 0) {
                    generateQR();
                    timeLeft = 60;
                }
            }, 1000);
        }
    </script>
</body>
</html>
