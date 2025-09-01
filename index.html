<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نظام التوقعات الذهبية - واجهة 3D فاخرة</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --gold-primary: #ffd700;
            --gold-secondary: #ffed4e;
            --gold-dark: #d4af37;
            --purple-deep: #4a154b;
            --purple-light: #7c5295;
            --blue-dark: #0f172a;
            --blue-medium: #1e293b;
            --neon-blue: #00d4ff;
            --neon-purple: #a855f7;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(135deg, #000428, #004e92);
            font-family: 'Cairo', sans-serif;
            color: white;
            min-height: 100vh;
            overflow-x: hidden;
            perspective: 1000px;
        }

        .stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: -1;
        }

        .star {
            position: absolute;
            background: white;
            border-radius: 50%;
            animation: twinkle 3s infinite;
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0.3; }
            50% { opacity: 1; }
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            margin-bottom: 40px;
            position: relative;
        }

        .logo {
            font-size: 4rem;
            color: var(--gold-primary);
            text-shadow: 
                0 0 20px var(--gold-primary),
                0 0 40px var(--gold-primary),
                0 0 60px var(--gold-primary);
            animation: glow 2s ease-in-out infinite alternate;
            margin-bottom: 10px;
        }

        @keyframes glow {
            from { text-shadow: 0 0 20px var(--gold-primary), 0 0 40px var(--gold-primary); }
            to { text-shadow: 0 0 30px var(--gold-secondary), 0 0 60px var(--gold-secondary), 0 0 80px var(--gold-secondary); }
        }

        .title {
            font-size: 2.5rem;
            font-weight: 900;
            background: linear-gradient(45deg, var(--gold-primary), var(--gold-secondary), var(--neon-blue));
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin-bottom: 10px;
        }

        .subtitle {
            font-size: 1.2rem;
            color: #ccc;
            margin-bottom: 30px;
        }

        .main-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            margin-bottom: 50px;
        }

        @media (max-width: 768px) {
            .main-content {
                grid-template-columns: 1fr;
            }
        }

        .input-section {
            background: linear-gradient(145deg, rgba(30, 41, 59, 0.8), rgba(15, 23, 42, 0.8));
            backdrop-filter: blur(10px);
            border-radius: 25px;
            padding: 30px;
            border: 2px solid rgba(255, 215, 0, 0.3);
            box-shadow: 
                0 20px 40px rgba(0, 0, 0, 0.5),
                inset 0 0 20px rgba(255, 215, 0, 0.1);
            transform-style: preserve-3d;
            transition: transform 0.5s ease;
        }

        .input-section:hover {
            transform: translateZ(20px) rotateY(5deg);
        }

        .form-group {
            margin-bottom: 25px;
            position: relative;
        }

        .form-label {
            display: block;
            font-weight: 600;
            margin-bottom: 10px;
            color: var(--gold-primary);
            font-size: 1.1rem;
        }

        .form-input {
            width: 100%;
            padding: 15px 20px;
            border: none;
            border-radius: 15px;
            background: rgba(255, 255, 255, 0.1);
            color: white;
            font-size: 1rem;
            border: 2px solid transparent;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
        }

        .form-input:focus {
            outline: none;
            border-color: var(--gold-primary);
            box-shadow: 0 0 20px rgba(255, 215, 0, 0.3);
            transform: translateY(-2px);
        }

        .form-input::placeholder {
            color: #aaa;
        }

        .team-inputs {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .team-card {
            background: linear-gradient(145deg, rgba(74, 21, 75, 0.6), rgba(124, 82, 149, 0.6));
            border-radius: 20px;
            padding: 20px;
            border: 2px solid rgba(168, 85, 247, 0.3);
        }

        .team-title {
            text-align: center;
            color: var(--neon-purple);
            margin-bottom: 15px;
            font-weight: 700;
        }

        .submit-btn {
            width: 100%;
            padding: 18px;
            background: linear-gradient(45deg, var(--gold-primary), var(--gold-dark));
            border: none;
            border-radius: 20px;
            color: var(--blue-dark);
            font-weight: 900;
            font-size: 1.2rem;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(255, 215, 0, 0.4);
        }

        .submit-btn:hover {
            transform: translateY(-5px) scale(1.05);
            box-shadow: 
                0 15px 40px rgba(255, 215, 0, 0.6),
                0 0 30px rgba(255, 215, 0, 0.3);
        }

        .submit-btn:active {
            transform: translateY(0) scale(1);
        }

        .submit-btn::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            transform: rotate(45deg);
            animation: shine 3s infinite;
        }

        @keyframes shine {
            0% { transform: translateX(-100%) rotate(45deg); }
            100% { transform: translateX(100%) rotate(45deg); }
        }

        .result-section {
            background: linear-gradient(145deg, rgba(255, 215, 0, 0.1), rgba(255, 237, 78, 0.05));
            backdrop-filter: blur(15px);
            border-radius: 25px;
            padding: 30px;
            border: 3px solid var(--gold-primary);
            box-shadow: 
                0 25px 50px rgba(0, 0, 0, 0.6),
                inset 0 0 30px rgba(255, 215, 0, 0.2);
            transform-style: preserve-3d;
            perspective: 1000px;
        }

        .result-header {
            text-align: center;
            margin-bottom: 30px;
        }

        .result-title {
            font-size: 2rem;
            color: var(--gold-primary);
            text-shadow: 0 0 20px rgba(255, 215, 0, 0.5);
            margin-bottom: 10px;
        }

        .result-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .result-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 20px;
            border: 1px solid rgba(255, 215, 0, 0.2);
            text-align: center;
            transition: transform 0.3s ease;
        }

        .result-card:hover {
            transform: translateZ(10px) scale(1.05);
        }

        .result-label {
            font-size: 0.9rem;
            color: #aaa;
            margin-bottom: 5px;
        }

        .result-value {
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--gold-primary);
        }

        .prediction-display {
            grid-column: 1 / -1;
            background: linear-gradient(45deg, var(--purple-deep), var(--purple-light));
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            margin-top: 20px;
            border: 2px solid var(--neon-purple);
            box-shadow: 0 0 30px rgba(168, 85, 247, 0.4);
        }

        .prediction-text {
            font-size: 2.5rem;
            font-weight: 900;
            color: var(--gold-primary);
            text-shadow: 0 0 20px rgba(255, 215, 0, 0.7);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        .history-section {
            background: linear-gradient(145deg, rgba(30, 41, 59, 0.8), rgba(15, 23, 42, 0.8));
            border-radius: 25px;
            padding: 30px;
            margin-top: 40px;
            border: 2px solid rgba(0, 212, 255, 0.3);
        }

        .history-title {
            text-align: center;
            color: var(--neon-blue);
            margin-bottom: 20px;
            font-size: 1.5rem;
        }

        .history-list {
            max-height: 200px;
            overflow-y: auto;
        }

        .history-item {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 10px;
            padding: 15px;
            margin-bottom: 10px;
            border-left: 4px solid var(--neon-blue);
        }

        .floating-particles {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: -1;
        }

        .particle {
            position: absolute;
            background: var(--gold-primary);
            border-radius: 50%;
            opacity: 0.6;
            animation: float 6s infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(180deg); }
        }

        .loading {
            display: none;
            text-align: center;
            margin: 20px 0;
        }

        .spinner {
            width: 50px;
            height: 50px;
            border: 3px solid rgba(255, 215, 0, 0.3);
            border-top: 3px solid var(--gold-primary);
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin: 0 auto;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>
    <div class="stars" id="stars"></div>
    <div class="floating-particles" id="particles"></div>

    <div class="container">
        <div class="header">
            <div class="logo">⚽</div>
            <h1 class="title">نظام التوقعات الذهبية</h1>
            <p class="subtitle">أدق توقعات المباريات بتقنية الذكاء الاصطناعي ثلاثي الأبعاد</p>
        </div>

        <div class="main-content">
            <div class="input-section">
                <form id="predictionForm">
                    <div class="form-group">
                        <label class="form-label">🏠 الفريق المضيف</label>
                        <input type="text" class="form-input" id="team1" placeholder="أدخل اسم الفريق المضيف" required>
                    </div>

                    <div class="form-group">
                        <label class="form-label">🚩 الفريق الضيف</label>
                        <input type="text" class="form-input" id="team2" placeholder="أدخل اسم الفريق الضيف" required>
                    </div>

                    <div class="team-inputs">
                        <div class="team-card">
                            <h3 class="team-title">الفريق المضيف</h3>
                            <div class="form-group">
                                <label class="form-label">📅 عدد المباريات</label>
                                <input type="number" class="form-input" id="matches1" min="1" required>
                            </div>
                            <div class="form-group">
                                <label class="form-label">⚽ الأهداف المسجلة</label>
                                <input type="number" class="form-input" id="goalsFor1" min="0" required>
                            </div>
                            <div class="form-group">
                                <label class="form-label">🥅 الأهداف المستلمة</label>
                                <input type="number" class="form-input" id="goalsAgainst1" min="0" required>
                            </div>
                        </div>

                        <div class="team-card">
                            <h3 class="team-title">الفريق الضيف</h3>
                            <div class="form-group">
                                <label class="form-label">📅 عدد المباريات</label>
                                <input type="number" class="form-input" id="matches2" min="1" required>
                            </div>
                            <div class="form-group">
                                <label class="form-label">⚽ الأهداف المسجلة</label>
                                <input type="number" class="form-input" id="goalsFor2" min="0" required>
                            </div>
                            <div class="form-group">
                                <label class="form-label">🥅 الأهداف المستلمة</label>
                                <input type="number" class="form-input" id="goalsAgainst2" min="0" required>
                            </div>
                        </div>
                    </div>

                    <button type="submit" class="submit-btn">
                        <i class="fas fa-bolt"></i> احصل على التوقع الذهبي
                    </button>
                </form>

                <div class="loading" id="loading">
                    <div class="spinner"></div>
                    <p>جاري حساب التوقع...</p>
                </div>
            </div>

            <div class="result-section" id="resultSection" style="display: none;">
                <div class="result-header">
                    <h2 class="result-title">نتيجة التوقع</h2>
                </div>
                
                <div class="result-content">
                    <div class="result-card">
                        <div class="result-label">🏠 الفريق المضيف</div>
                        <div class="result-value" id="resTeam1">-</div>
                    </div>
                    
                    <div class="result-card">
                        <div class="result-label">🚩 الفريق الضيف</div>
                        <div class="result-value" id="resTeam2">-</div>
                    </div>
                    
                    <div class="result-card">
                        <div class="result-label">🔢 الكود المختار</div>
                        <div class="result-value" id="resCode">-</div>
                    </div>
                    
                    <div class="result-card">
                        <div class="result-label">⏰ الوقت</div>
                        <div class="result-value" id="resTimestamp">-</div>
                    </div>
                </div>

                <div class="prediction-display">
                    <div class="result-label">🎯 التوقع النهائي</div>
                    <div class="prediction-text" id="resPrediction">-</div>
                </div>
            </div>
        </div>

        <div class="history-section">
            <h3 class="history-title">📊 سجل التوقعات</h3>
            <div class="history-list" id="historyList">
                <!-- سيتم إضافة التوقعات السابقة هنا -->
            </div>
        </div>
    </div>

    <script>
        // إنشاء النجوم والخلفية
        function createStars() {
            const starsContainer = document.getElementById('stars');
            for (let i = 0; i < 200; i++) {
                const star = document.createElement('div');
                star.className = 'star';
                star.style.width = Math.random() * 3 + 'px';
                star.style.height = star.style.width;
                star.style.left = Math.random() * 100 + '%';
                star.style.top = Math.random() * 100 + '%';
                star.style.animationDelay = Math.random() * 3 + 's';
                starsContainer.appendChild(star);
            }
        }

        // إنشاء الجسيمات العائمة
        function createParticles() {
            const particlesContainer = document.getElementById('particles');
            for (let i = 0; i < 50; i++) {
                const particle = document.createElement('div');
                particle.className = 'particle';
                particle.style.width = Math.random() * 10 + 5 + 'px';
                particle.style.height = particle.style.width;
                particle.style.left = Math.random() * 100 + '%';
                particle.style.top = Math.random() * 100 + '%';
                particle.style.animationDelay = Math.random() * 6 + 's';
                particle.style.animationDuration = Math.random() * 4 + 4 + 's';
                particlesContainer.appendChild(particle);
            }
        }

        // قاموس التوقعات
        const predictions = {
            1: "MMT", 2: "2//1", 3: "2MT", 4: "1FT", 5: "1//0", 
            6: "XH", 7: "0//0", 8: "01/2", 9: "2//2", 10: "P2.5",
            11: "PRO E1", 12: "XFT", 13: "M1.5", 14: "P1.5", 15: "X/P", 
            16: "1/M", 17: "P4", 18: "2/P", 19: "1//2", 20: "2/M", 
            21: "M3.5", 22: "PRO E2", 23: "X/M", 24: "0-1 B", 25: "1H", 
            26: "PMT", 27: "XMT", 28: "2FT", 29: "bb", 30: "0//1", 
            31: "2-3 BUT", 32: "1/P", 33: "DC 1X", 34: "2/1", 35: "+4B", 
            36: "AB", 37: "1//1", 38: "M2.5", 39: "DC 12", 40: "2H", 
            41: "DC X2", 42: "1MT/P.05"
        };

        // سجل التوقعات
        let predictionHistory = [];

        // تهيئة الصفحة
        document.addEventListener('DOMContentLoaded', function() {
            createStars();
            createParticles();
            loadHistory();
        });

        // معالجة النموذج
        document.getElementById('predictionForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const loading = document.getElementById('loading');
            const resultSection = document.getElementById('resultSection');
            
            // إظهار تحميل
            loading.style.display = 'block';
            
            // محاكاة التأخير للحصول على تأثير أفضل
            setTimeout(() => {
                calculatePrediction();
                loading.style.display = 'none';
                resultSection.style.display = 'block';
                resultSection.scrollIntoView({ behavior: 'smooth' });
            }, 1500);
        });

        // حساب التوقع
        function calculatePrediction() {
            const team1 = document.getElementById('team1').value;
            const team2 = document.getElementById('team2').value;
            const matches1 = parseInt(document.getElementById('matches1').value);
            const goalsFor1 = parseInt(document.getElementById('goalsFor1').value);
            const goalsAgainst1 = parseInt(document.getElementById('goalsAgainst1').value);
            const matches2 = parseInt(document.getElementById('matches2').value);
            const goalsFor2 = parseInt(document.getElementById('goalsFor2').value);
            const goalsAgainst2 = parseInt(document.getElementById('goalsAgainst2').value);

            // حساب المتوسطات
            const avgFor1 = matches1 ? goalsFor1 / matches1 : 0;
            const avgAgainst1 = matches1 ? goalsAgainst1 / matches1 : 0;
            const avgFor2 = matches2 ? goalsFor2 / matches2 : 0;
            const avgAgainst2 = matches2 ? goalsAgainst2 / matches2 : 0;

            // حساب المؤشر
            const score = avgFor1 + avgAgainst1 + avgFor2 + avgAgainst2;

            // اختيار التوقع
            const choice = (Math.floor(score * 1000) % 42) + 1;
            const predictionText = predictions[choice];

            // عرض النتائج
            document.getElementById('resTeam1').textContent = team1;
            document.getElementById('resTeam2').textContent = team2;
            document.getElementById('resCode').textContent = choice;
            document.getElementById('resPrediction').textContent = predictionText;
            document.getElementById('resTimestamp').textContent = new Date().toLocaleString('ar-EG');

            // حفظ في السجل
            const prediction = {
                team1,
                team2,
                choice,
                prediction: predictionText,
                timestamp: new Date().toLocaleString('ar-EG')
            };
            
            predictionHistory.unshift(prediction);
            if (predictionHistory.length > 10) {
                predictionHistory.pop();
            }
            
            saveHistory();
            displayHistory();
        }

        // حفظ السجل في localStorage
        function saveHistory() {
            localStorage.setItem('predictionHistory', JSON.stringify(predictionHistory));
        }

        // تحميل السجل من localStorage
        function loadHistory() {
            const saved = localStorage.getItem('predictionHistory');
            if (saved) {
                predictionHistory = JSON.parse(saved);
                displayHistory();
            }
        }

        // عرض السجل
        function displayHistory() {
            const historyList = document.getElementById('historyList');
            historyList.innerHTML = '';

            predictionHistory.forEach(item => {
                const historyItem = document.createElement('div');
                historyItem.className = 'history-item';
                historyItem.innerHTML = `
                    <strong>${item.team1} vs ${item.team2}</strong><br>
                    التوقع: ${item.prediction} (الكود: ${item.choice})<br>
                    <small>${item.timestamp}</small>
                `;
                historyList.appendChild(historyItem);
            });
        }
    </script>
</body>
</html>

