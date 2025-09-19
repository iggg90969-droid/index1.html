<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>تطبيق مراجعة الكلمات الإنجليزية</title>
    <link rel="manifest" href="data:application/json;base64,ewogICJuYW1lIjogItexw6DZnyDYqNin2KjZhiDZhNmE2LHZhiDZhdi32KfYtiIsCiAgInNob3J0X25hbWUiOiAi2KjZhiDZhNmE2LHZhiIsCiAgInN0YXJ0X3VybCI6ICIuIiwKICAiZGlzcGxheSI6ICJzdGFuZGFsb25lIiwKICAiYmFja2dyb3VuZF9jb2xvciI6ICIjNDM2MWVlIiwKICAidGhlbWVfY29sb3IiOiAiIzQzNjFlZSIKfQ==">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #4361ee;
            --secondary: #3a0ca3;
            --success: #4cc9f0;
            --danger: #f94144;
            --warning: #f9c74f;
            --light: #f8f9fa;
            --dark: #212529;
            --gray: #adb5bd;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f7ff;
            color: var(--dark);
        }
        
        .app-container {
            max-width: 100%;
            margin: 0 auto;
            padding: 0;
            position: relative;
            min-height: 100vh;
        }
        
        /* الشريط العلوي */
        .app-header {
            background: white;
            padding: 15px 20px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .app-title {
            font-size: 24px;
            font-weight: bold;
            color: var(--primary);
        }
        
        /* شريط التنقل السفلي */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: white;
            display: flex;
            justify-content: space-around;
            padding: 10px 0;
            box-shadow: 0 -2px 10px rgba(0,0,0,0.1);
            z-index: 100;
        }
        
        .nav-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            text-decoration: none;
            color: var(--gray);
            font-size: 12px;
            padding: 5px 10px;
            cursor: pointer;
        }
        
        .nav-item.active {
            color: var(--primary);
        }
        
        .nav-icon {
            font-size: 20px;
            margin-bottom: 4px;
        }
        
        /* المحتوى */
        .content {
            padding: 20px;
            padding-bottom: 70px; /* لمنع التداخل مع شريط التنقل */
        }
        
        /* البطاقات */
        .card {
            background: white;
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }
        
        .section-title {
            font-size: 18px;
            margin-bottom: 15px;
            color: var(--dark);
            display: flex;
            align-items: center;
        }
        
        .section-title i {
            margin-left: 10px;
            color: var(--primary);
        }
        
        /* الصفحات */
        .page {
            display: none;
        }
        
        .page.active {
            display: block;
        }
        
        /* التقدم */
        .progress-container {
            text-align: center;
            margin: 20px 0;
        }
        
        .progress-circle {
            width: 120px;
            height: 120px;
            margin: 0 auto;
            position: relative;
        }
        
        .progress-bg {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            background: #f0f0f0;
        }
        
        .progress-value {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }
        
        .progress-percent {
            font-size: 24px;
            font-weight: bold;
            color: var(--primary);
        }
        
        .progress-label {
            font-size: 14px;
            color: var(--gray);
        }
        
        /* الشبكات */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            margin: 20px 0;
        }
        
        .stat-card {
            background: white;
            border-radius: 12px;
            padding: 15px;
            text-align: center;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
        }
        
        .stat-value {
            font-size: 20px;
            font-weight: bold;
            color: var(--primary);
            margin-bottom: 5px;
        }
        
        .stat-label {
            font-size: 12px;
            color: var(--gray);
        }
        
        /* الأقسام */
        .sections-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }
        
        .section-card {
            background: white;
            border-radius: 12px;
            padding: 15px;
            text-align: center;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
            transition: transform 0.2s;
        }
        
        .section-card:hover {
            transform: translateY(-5px);
        }
        
        .section-name {
            font-weight: bold;
            margin-bottom: 5px;
        }
        
        .section-count {
            font-size: 12px;
            color: var(--gray);
            margin-bottom: 10px;
        }
        
        .section-actions {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }
        
        .section-btn {
            padding: 8px 5px;
            border: none;
            border-radius: 8px;
            font-size: 12px;
            background: var(--light);
            color: var(--dark);
            cursor: pointer;
            transition: background 0.2s;
        }
        
        .section-btn:hover {
            background: #e9ecef;
        }
        
        .add-words-btn {
            background: var(--success);
            color: white;
            margin-top: 5px;
        }
        
        .add-words-btn:hover {
            background: #3ab7d8;
        }
        
        /* الأزرار */
        .btn {
            display: block;
            width: 100%;
            padding: 15px;
            border: none;
            border-radius: 12px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            margin: 10px 0;
            text-align: center;
            transition: background 0.2s;
        }
        
        .btn-primary {
            background: var(--primary);
            color: white;
        }
        
        .btn-primary:hover {
            background: #3251d4;
        }
        
        /* المراجعة */
        .review-card {
            text-align: center;
        }
        
        .review-mode {
            color: var(--primary);
            font-weight: 500;
            margin-bottom: 10px;
            display: block;
        }
        
        .word-display {
            font-size: 28px;
            font-weight: bold;
            margin: 20px 0;
            min-height: 50px;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        
        .answer-input {
            width: 100%;
            padding: 15px;
            border: 2px solid #f0f0f0;
            border-radius: 12px;
            font-size: 16px;
            margin: 10px 0;
            text-align: center;
            transition: border-color 0.2s;
        }
        
        .answer-input:focus {
            outline: none;
            border-color: var(--primary);
        }
        
        .result-feedback {
            padding: 15px;
            border-radius: 12px;
            margin: 15px 0;
            display: none;
        }
        
        .correct {
            background: rgba(76, 201, 240, 0.1);
            color: var(--success);
            border: 1px solid var(--success);
        }
        
        .incorrect {
            background: rgba(249, 65, 68, 0.1);
            color: var(--danger);
            border: 1px solid var(--danger);
        }
        
        .review-actions {
            display: flex;
            gap: 10px;
            margin-top: 15px;
        }
        
        .action-btn {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 12px;
            font-size: 16px;
            font-weight: 500;
            cursor: pointer;
            transition: background 0.2s;
        }
        
        .next-btn {
            background: var(--primary);
            color: white;
        }
        
        .next-btn:hover {
            background: #3251d4;
        }
        
        .finish-btn {
            background: var(--success);
            color: white;
        }
        
        .finish-btn:hover {
            background: #3ab7d8;
        }
        
        /* القوائم */
        .list-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
            border-bottom: 1px solid #f0f0f0;
        }
        
        .list-item:last-child {
            border-bottom: none;
        }
        
        .item-info {
            flex: 1;
        }
        
        .item-title {
            font-weight: bold;
            margin-bottom: 5px;
        }
        
        .item-subtitle {
            font-size: 14px;
            color: var(--gray);
        }
        
        .item-actions {
            display: flex;
            gap: 10px;
        }
        
        /* الإعدادات */
        .setting-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
            border-bottom: 1px solid #f0f0f0;
        }
        
        .setting-info {
            flex: 1;
        }
        
        .setting-title {
            font-weight: bold;
            margin-bottom: 5px;
        }
        
        .setting-desc {
            font-size: 14px;
            color: var(--gray);
        }
        
        /* التبديل */
        .toggle-switch {
            position: relative;
            display: inline-block;
            width: 50px;
            height: 24px;
        }
        
        .toggle-switch input {
            opacity: 0;
            width: 0;
            height: 0;
        }
        
        .slider {
            position: absolute;
            cursor: pointer;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: #ccc;
            transition: .4s;
            border-radius: 34px;
        }
        
        .slider:before {
            position: absolute;
            content: "";
            height: 16px;
            width: 16px;
            left: 4px;
            bottom: 4px;
            background: white;
            transition: .4s;
            border-radius: 50%;
        }
        
        input:checked + .slider {
            background: var(--primary);
        }
        
        input:checked + .slider:before {
            transform: translateX(26px);
        }
        
        /* النماذج */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }
        
        .modal-content {
            background: white;
            border-radius: 15px;
            padding: 25px;
            width: 90%;
            max-width: 500px;
            box-shadow: 0 4px 30px rgba(0,0,0,0.1);
            max-height: 80vh;
            overflow-y: auto;
        }
        
        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .modal-title {
            font-size: 20px;
            font-weight: bold;
        }
        
        .close-modal {
            background: none;
            border: none;
            font-size: 22px;
            cursor: pointer;
            color: var(--gray);
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }
        
        .form-group input, .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 10px;
            font-size: 16px;
        }
        
        .form-actions {
            display: flex;
            justify-content: flex-end;
            gap: 10px;
        }
        
        .form-btn {
            padding: 10px 20px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 500;
        }
        
        .btn-cancel {
            background: #f0f0f0;
            color: var(--dark);
        }
        
        .btn-save {
            background: var(--primary);
            color: white;
        }
        
        /* كلمات القسم */
        .words-list {
            margin-top: 20px;
            max-height: 300px;
            overflow-y: auto;
        }
        
        .word-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px;
            border-bottom: 1px solid #f0f0f0;
        }
        
        .word-item:last-child {
            border-bottom: none;
        }
        
        .word-text {
            flex: 1;
        }
        
        .word-english {
            font-weight: bold;
        }
        
        .word-arabic {
            font-size: 14px;
            color: var(--gray);
        }
        
        .word-actions {
            display: flex;
            gap: 10px;
        }
        
        .word-actions button {
            background: none;
            border: none;
            cursor: pointer;
            color: var(--gray);
        }
        
        .word-actions button:hover {
            color: var(--primary);
        }
        
        /* ملخص المراجعة */
        .review-summary {
            text-align: center;
            margin: 20px 0;
        }
        
        .summary-stats {
            display: flex;
            justify-content: space-around;
            margin: 20px 0;
        }
        
        .summary-stat {
            text-align: center;
        }
        
        .stat-number {
            font-size: 24px;
            font-weight: bold;
        }
        
        .stat-label {
            font-size: 14px;
            color: var(--gray);
        }
        
        .correct .stat-number {
            color: var(--success);
        }
        
        .incorrect .stat-number {
            color: var(--danger);
        }
        
        .progress-info {
            display: flex;
            justify-content: space-between;
            margin-bottom: 15px;
            font-size: 14px;
            color: var(--gray);
        }

        .offline-status {
            text-align: center;
            padding: 5px;
            font-size: 12px;
            color: var(--gray);
        }
        
        /* مؤشر التحميل */
        .loader {
            display: none;
            border: 4px solid #f3f3f3;
            border-radius: 50%;
            border-top: 4px solid var(--primary);
            width: 30px;
            height: 30px;
            animation: spin 1s linear infinite;
            margin: 20px auto;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        /* رسائل التنبيه */
        .alert {
            padding: 15px;
            border-radius: 10px;
            margin: 10px 0;
            text-align: center;
        }
        
        .alert-info {
            background-color: rgba(76, 201, 240, 0.1);
            color: var(--success);
            border: 1px solid var(--success);
        }
        
        .alert-warning {
            background-color: rgba(249, 199, 79, 0.1);
            color: var(--warning);
            border: 1px solid var(--warning);
        }
        
        /* تحسينات للشاشات الصغيرة */
        @media (max-width: 480px) {
            .app-title {
                font-size: 20px;
            }
            
            .stats-grid {
                grid-template-columns: 1fr;
            }
            
            .sections-grid {
                grid-template-columns: 1fr;
            }
            
            .progress-circle {
                width: 100px;
                height: 100px;
            }
        }
    </style>
</head>
<body>
    <div class="app-container">
        <!-- الشريط العلوي -->
        <div class="app-header">
            <div class="app-title">كلماتي</div>
            <div class="user">
                <i class="fas fa-user-circle" style="font-size: 24px; color: #4361ee;"></i>
            </div>
        </div>
        
        <!-- المحتوى -->
        <div class="content">
            <!-- الصفحة الرئيسية -->
            <div class="page active" id="home-page">
                <div class="offline-status" id="offline-status"></div>
                <div class="card">
                    <h2 class="section-title"><i class="fas fa-chart-line"></i> تقدمك في التعلم</h2>
                    <div class="progress-container">
                        <div class="progress-circle">
                            <div class="progress-bg"></div>
                            <div class="progress-value">
                                <div class="progress-percent" id="mastery-percent">75%</div>
                                <div class="progress-label">إتقان الكلمات</div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="stats-grid">
                    <div class="stat-card">
                        <div class="stat-value" id="total-words">342</div>
                        <div class="stat-label">الكلمات المضافة</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-value" id="accuracy-rate">92%</div>
                        <div class="stat-label">دقة الإجابات</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-value" id="streak-days">28</div>
                        <div class="stat-label">أيام متتالية</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-value" id="total-sections">15</div>
                        <div class="stat-label">الأقسام المضافة</div>
                    </div>
                </div>
                
                <div class="card">
                    <h2 class="section-title"><i class="fas fa-bell"></i> التذكير اليومي</h2>
                    <p>جاهز لمراجعة <span id="daily-words-count">10</span> كلمات اليوم؟ استمر في تعلمك لتحافظ على تقدمك</p>
                </div>
                
                <button class="btn btn-primary" onclick="showPage('review-page')">بدء المراجعة اليومية</button>
            </div>
            
            <!-- صفحة المراجعة -->
            <div class="page" id="review-page">
                <div class="offline-status" id="offline-status-review"></div>
                <div class="card">
                    <h2 class="section-title"><i class="fas fa-sync"></i> المراجعة</h2>
                    <p>اختر القسم الذي تريد مراجعته:</p>
                </div>
                
                <div class="sections-grid" id="sections-container">
                    <!-- سيتم ملء هذا القسم ديناميكيًا -->
                </div>
                
                <button class="btn btn-primary" onclick="showPage('home-page')">العودة إلى الرئيسية</button>
            </div>
            
            <!-- صفحة الأخطاء -->
            <div class="page" id="mistakes-page">
                <div class="offline-status" id="offline-status-mistakes"></div>
                <div class="card">
                    <h2 class="section-title"><i class="fas fa-exclamation-circle"></i> الأخطاء</h2>
                    <p>قائمة الكلمات التي أخطأت فيها:</p>
                </div>
                
                <div class="card" id="mistakes-list">
                    <!-- سيتم ملء هذا القسم ديناميكيًا -->
                </div>
                
                <button class="btn btn-primary" onclick="showPage('home-page')">العودة إلى الرئيسية</button>
            </div>
            
            <!-- صفحة الإعدادات -->
            <div class="page" id="settings-page">
                <div class="offline-status" id="offline-status-settings"></div>
                <div class="card">
                    <h2 class="section-title"><i class="fas fa-cog"></i> الإعدادات</h2>
                    
                    <div class="setting-item">
                        <div class="setting-info">
                            <div class="setting-title">التذكير اليومي</div>
                            <div class="setting-desc">إشعار يومي لمراجعة الكلمات</div>
                        </div>
                        <label class="toggle-switch">
                            <input type="checkbox" checked id="daily-reminder">
                            <span class="slider"></span>
                        </label>
                    </div>
                    
                    <div class="setting-item">
                        <div class="setting-info">
                            <div class="setting-title">وقت التذكير</div>
                            <div class="setting-desc">اختر الوقت المناسب للتذكير اليومي</div>
                        </div>
                        <select id="reminder-time">
                            <option>08:00 ص</option>
                            <option>12:00 م</option>
                            <option>05:00 م</option>
                            <option selected>08:00 م</option>
                            <option>10:00 م</option>
                        </select>
                    </div>
                    
                    <div class="setting-item">
                        <div class="setting-info">
                            <div class="setting-title">عدد كلمات المراجعة</div>
                            <div class="setting-desc">عدد الكلمات في الجلسة الواحدة</div>
                        </div>
                        <select id="words-per-session">
                            <option value="5">5 كلمات</option>
                            <option value="10" selected>10 كلمات</option>
                            <option value="15">15 كلمات</option>
                            <option value="20">20 كلمة</option>
                            <option value="25">25 كلمة</option>
                        </select>
                    </div>

                    <div class="form-actions">
                        <button class="form-btn btn-cancel" onclick="showPage('home-page')">إلغاء</button>
                        <button class="form-btn btn-save" onclick="saveSettings()">حفظ الإعدادات</button>
                    </div>
                </div>
            </div>
            
            <!-- صفحة مراجعة الكلمات -->
            <div class="page" id="word-review-page">
                <div class="offline-status" id="offline-status-word-review"></div>
                <div class="card review-card">
                    <span class="review-mode" id="review-mode">إنجليزي → عربي</span>
                    
                    <div class="progress-info">
                        <span id="progress-text">كلمة 1 من 5</span>
                        <span id="section-name">الوحدة الأولى</span>
                    </div>
                    
                    <div class="word-display" id="word-display">Computer</div>
                    
                    <input type="text" class="answer-input" id="answer-input" placeholder="اكتب الإجابة هنا">
                    
                    <button class="btn btn-primary" onclick="checkAnswer()">تحقق</button>
                    
                    <div class="result-feedback" id="result-feedback">
                        <div id="feedback-text"></div>
                    </div>
                    
                    <div class="review-actions" id="review-actions" style="display: none;">
                        <button class="action-btn next-btn" onclick="nextWord()">التالي</button>
                        <button class="action-btn finish-btn" onclick="finishReview()">إنهاء</button>
                    </div>
                </div>
            </div>
            
            <!-- صفحة نتائج المراجعة -->
            <div class="page" id="review-results-page">
                <div class="offline-status" id="offline-status-results"></div>
                <div class="card">
                    <h2 class="section-title"><i class="fas fa-chart-bar"></i> نتائج المراجعة</h2>
                    
                    <div class="review-summary">
                        <div class="summary-stats">
                            <div class="summary-stat correct">
                                <div class="stat-number" id="correct-answers">0</div>
                                <div class="stat-label">الإجابات الصحيحة</div>
                            </div>
                            <div class="summary-stat incorrect">
                                <div class="stat-number" id="incorrect-answers">0</div>
                                <div class="stat-label">الإجابات الخاطئة</div>
                            </div>
                        </div>
                    </div>
                    
                    <div id="review-mistakes-list">
                        <!-- سيتم ملء هذا القسم ديناميكيًا -->
                    </div>
                    
                    <button class="btn btn-primary" onclick="showPage('review-page')">العودة إلى المراجعة</button>
                </div>
            </div>
        </div>
        
        <!-- شريط التنقل السفلي -->
        <div class="bottom-nav">
            <a href="#" class="nav-item active" onclick="showPage('home-page')">
                <i class="fas fa-home nav-icon"></i>
                <span>الرئيسية</span>
            </a>
            <a href="#" class="nav-item" onclick="showPage('review-page')">
                <i class="fas fa-sync nav-icon"></i>
                <span>المراجعة</span>
            </a>
            <a href="#" class="nav-item" onclick="showPage('mistakes-page')">
                <i class="fas fa-exclamation-circle nav-icon"></i>
                <span>أخطائي</span>
            </a>
            <a href="#" class="nav-item" onclick="showPage('settings-page')">
                <i class="fas fa-cog nav-icon"></i>
                <span>الإعدادات</span>
            </a>
        </div>
        
        <!-- نموذج إضافة كلمات -->
        <div class="modal" id="add-words-modal">
            <div class="modal-content">
                <div class="modal-header">
                    <h2 class="modal-title" id="add-words-title">إضافة كلمات جديدة</h2>
                    <button class="close-modal" onclick="closeModal('add-words-modal')">&times;</button>
                </div>
                <div class="form-group">
                    <label for="english-word">الكلمة بالإنجليزية</label>
                    <input type="text" id="english-word" placeholder="أدخل الكلمة بالإنجليزية">
                </div>
                <div class="form-group">
                    <label for="arabic-word">المعنى بالعربية</label>
                    <input type="text" id="arabic-word" placeholder="أدخل المعنى بالعربية">
                </div>
                <div class="form-actions">
                    <button class="form-btn btn-cancel" onclick="closeModal('add-words-modal')">إلغاء</button>
                    <button class="form-btn btn-save" onclick="saveNewWord()">حفظ</button>
                </div>
                
                <div class="words-list" id="section-words-list">
                    <!-- سيتم ملء هذا القسم ديناميكيًا -->
                </div>
            </div>
        </div>
        
        <!-- نموذج إضافة قسم جديد -->
        <div class="modal" id="add-section-modal">
            <div class="modal-content">
                <div class="modal-header">
                    <h2 class="modal-title">إضافة قسم جديد</h2>
                    <button class="close-modal" onclick="closeModal('add-section-modal')">&times;</button>
                </div>
                <div class="form-group">
                    <label for="new-section-name">اسم القسم</label>
                    <input type="text" id="new-section-name" placeholder="أدخل اسم القسم">
                </div>
                <div class="form-actions">
                    <button class="form-btn btn-cancel" onclick="closeModal('add-section-modal')">إلغاء</button>
                    <button class="form-btn btn-save" onclick="saveNewSection()">حفظ</button>
                </div>
            </div>
        </div>
        
        <!-- مؤشر التحميل -->
        <div class="loader" id="loader"></div>
    </div>

    <script>
        // بيانات التطبيق
        const appData = {
            currentPage: 'home-page',
            currentSection: null,
            currentReview: {
                unit: '',
                mode: '',
                words: [],
                currentIndex: 0,
                correct: 0,
                incorrect: 0,
                mistakes: []
            },
            mistakes: [],
            sections: {},
            settings: {
                dailyReminder: true,
                reminderTime: '08:00 م',
                wordsPerSession: 10
            }
        };
        
        // تحميل البيانات من localStorage
        function loadData() {
            const savedData = localStorage.getItem('vocabularyAppData');
            if (savedData) {
                const data = JSON.parse(savedData);
                appData.sections = data.sections || {};
                appData.mistakes = data.mistakes || [];
                appData.settings = data.settings || {
                    dailyReminder: true,
                    reminderTime: '08:00 م',
                    wordsPerSession: 10
                };
            } else {
                // البيانات الافتراضية مع أقسام تجريبية
                appData.sections = {
                    'unit1': {
                        name: 'الوحدة الأولى',
                        words: [
                            { english: 'Computer', arabic: 'كمبيوتر' },
                            { english: 'Book', arabic: 'كتاب' },
                            { english: 'Teacher', arabic: 'معلم' },
                            { english: 'Student', arabic: 'طالب' },
                            { english: 'Pen', arabic: 'قلم' }
                        ]
                    },
                    'unit2': {
                        name: 'الوحدة الثانية',
                        words: [
                            { english: 'Environment', arabic: 'بيئة' },
                            { english: 'Schedule', arabic: 'جدول' },
                            { english: 'Therefore', arabic: 'لذلك' },
                            { english: 'Approach', arabic: 'يقترب/نهج' }
                        ]
                    },
                    'unit3': {
                        name: 'الوحدة الثالثة',
                        words: [
                            { english: 'Meeting', arabic: 'اجتماع' },
                            { english: 'Project', arabic: 'مشروع' },
                            { english: 'Deadline', arabic: 'موعد نهائي' },
                            { english: 'Colleague', arabic: 'زميل' }
                        ]
                    }
                };
                saveData();
            }
            
            // تطبيق الإعدادات
            document.getElementById('daily-reminder').checked = appData.settings.dailyReminder;
            document.getElementById('reminder-time').value = appData.settings.reminderTime;
            document.getElementById('words-per-session').value = appData.settings.wordsPerSession;
            document.getElementById('daily-words-count').textContent = appData.settings.wordsPerSession;
            
            // تحديث حالة الاتصال
            updateConnectionStatus();
            
            // تحديث الإحصائيات
            updateStatistics();
        }
        
        // حفظ البيانات إلى localStorage
        function saveData() {
            const dataToSave = {
                sections: appData.sections,
                mistakes: appData.mistakes,
                settings: appData.settings
            };
            localStorage.setItem('vocabularyAppData', JSON.stringify(dataToSave));
        }
        
        // تحديث الإحصائيات
        function updateStatistics() {
            let totalWords = 0;
            let totalSections = 0;
            
            for (const sectionKey in appData.sections) {
                totalSections++;
                totalWords += appData.sections[sectionKey].words.length;
            }
            
            document.getElementById('total-words').textContent = totalWords;
            document.getElementById('total-sections').textContent = totalSections;
            
            // حساب نسبة الإتقان (هذه مجرد قيمة افتراضية)
            const masteryPercent = Math.min(100, Math.floor((totalWords / 500) * 100));
            document.getElementById('mastery-percent').textContent = `${masteryPercent}%`;
        }
        
        // تحديث حالة الاتصال بالإنترنت
        function updateConnectionStatus() {
            const statusElements = document.querySelectorAll('.offline-status');
            const status = navigator.onLine ? '✅ متصل بالإنترنت' : '📴 يعمل بدون إنترنت';
            
            statusElements.forEach(el => {
                el.textContent = status;
            });
        }
        
        // تهيئة التطبيق
        function initApp() {
            loadData();
            renderSections();
            renderMistakes();
            showPage('home-page');
            
            // إضافة مستمعين لأحداث الاتصال
            window.addEventListener('online', updateConnectionStatus);
            window.addEventListener('offline', updateConnectionStatus);
        }
        
        // عرض الأقسام
        function renderSections() {
            const sectionsContainer = document.getElementById('sections-container');
            sectionsContainer.innerHTML = '';
            
            for (const [key, section] of Object.entries(appData.sections)) {
                const sectionCard = document.createElement('div');
                sectionCard.className = 'section-card';
                
                sectionCard.innerHTML = `
                    <div class="section-name">${section.name}</div>
                    <div class="section-count">${section.words.length} كلمة</div>
                    <div class="section-actions">
                        <button class="section-btn" onclick="startReview('${key}', 'ar-to-en')">عربي → إنجليزي</button>
                        <button class="section-btn" onclick="startReview('${key}', 'en-to-ar')">إنجليزي → عربي</button>
                        <button class="section-btn add-words-btn" onclick="openAddWords('${key}')">إضافة كلمات</button>
                    </div>
                `;
                
                sectionsContainer.appendChild(sectionCard);
            }
            
            // إضافة قسم لإضافة أقسام جديدة
            const addSectionCard = document.createElement('div');
            addSectionCard.className = 'section-card';
            addSectionCard.innerHTML = `
                <div class="section-name">إضافة قسم جديد</div>
                <div class="section-count">0 كلمة</div>
                <div class="section-actions">
                    <button class="section-btn add-words-btn" onclick="openAddSection()" style="width: 100%;">
                        <i class="fas fa-plus"></i> إضافة قسم
                    </button>
                </div>
            `;
            
            sectionsContainer.appendChild(addSectionCard);
        }
        
        // عرض الأخطاء
        function renderMistakes() {
            const mistakesList = document.getElementById('mistakes-list');
            mistakesList.innerHTML = '';
            
            if (appData.mistakes.length === 0) {
                mistakesList.innerHTML = '<p style="padding: 20px; text-align: center;">لا توجد أخطاء حتى الآن</p>';
                return;
            }
            
            appData.mistakes.forEach((mistake, index) => {
                const mistakeItem = document.createElement('div');
                mistakeItem.className = 'list-item';
                
                mistakeItem.innerHTML = `
                    <div class="item-info">
                        <div class="item-title">${mistake.english}</div>
                        <div class="item-subtitle">${mistake.arabic}</div>
                    </div>
                    <div class="item-actions">
                        <button onclick="removeMistake(${index})"><i class="fas fa-trash"></i></button>
                    </div>
                `;
                
                mistakesList.appendChild(mistakeItem);
            });
        }
        
        // فتح نموذج إضافة كلمات
        function openAddWords(sectionKey) {
            appData.currentSection = sectionKey;
            const section = appData.sections[sectionKey];
            
            document.getElementById('add-words-title').textContent = `إضافة كلمات - ${section.name}`;
            document.getElementById('english-word').value = '';
            document.getElementById('arabic-word').value = '';
            
            // عرض الكلمات الحالية
            const wordsList = document.getElementById('section-words-list');
            wordsList.innerHTML = '';
            
            if (section.words.length === 0) {
                wordsList.innerHTML = '<p style="padding: 15px; text-align: center;">لا توجد كلمات في هذا القسم بعد</p>';
            } else {
                section.words.forEach((word, index) => {
                    const wordItem = document.createElement('div');
                    wordItem.className = 'word-item';
                    
                    wordItem.innerHTML = `
                        <div class="word-text">
                            <div class="word-english">${word.english}</div>
                            <div class="word-arabic">${word.arabic}</div>
                        </div>
                        <div class="word-actions">
                            <button onclick="removeWord('${sectionKey}', ${index})"><i class="fas fa-trash"></i></button>
                        </div>
                    `;
                    
                    wordsList.appendChild(wordItem);
                });
            }
            
            document.getElementById('add-words-modal').style.display = 'flex';
        }
        
        // فتح نموذج إضافة قسم
        function openAddSection() {
            document.getElementById('new-section-name').value = '';
            document.getElementById('add-section-modal').style.display = 'flex';
        }
        
        // إغلاق النومذج
        function closeModal(modalId) {
            document.getElementById(modalId).style.display = 'none';
        }
        
        // حفظ كلمة جديدة
        function saveNewWord() {
            const english = document.getElementById('english-word').value.trim();
            const arabic = document.getElementById('arabic-word').value.trim();
            
            if (!english || !arabic) {
                alert('يرجى إدخال الكلمة والمعنى');
                return;
            }
            
            appData.sections[appData.currentSection].words.push({
                english: english,
                arabic: arabic
            });
            
            saveData();
            closeModal('add-words-modal');
            renderSections();
            updateStatistics();
        }
        
        // حفظ قسم جديد
        function saveNewSection() {
            const sectionName = document.getElementById('new-section-name').value.trim();
            
            if (!sectionName) {
                alert('يرجى إدخال اسم القسم');
                return;
            }
            
            // إنشاء مفتاح فريد للقسم
            const sectionKey = 'section_' + Date.now();
            
            appData.sections[sectionKey] = {
                name: sectionName,
                words: []
            };
            
            saveData();
            closeModal('add-section-modal');
            renderSections();
            updateStatistics();
        }
        
        // إزالة كلمة
        function removeWord(sectionKey, index) {
            if (confirm('هل تريد حذف هذه الكلمة؟')) {
                appData.sections[sectionKey].words.splice(index, 1);
                
                saveData();
                updateStatistics();
                
                // تحديث العرض
                openAddWords(sectionKey);
            }
        }
        
        // إزالة خطأ
        function removeMistake(index) {
            if (confirm('هل تريد حذف هذا الخطأ من القائمة؟')) {
                appData.mistakes.splice(index, 1);
                
                saveData();
                renderMistakes();
            }
        }
        
        // بدء المراجعة
        function startReview(sectionKey, mode) {
            const section = appData.sections[sectionKey];
            
            if (!section.words || section.words.length === 0) {
                alert('هذا القسم لا يحتوي على أي كلمات. يرجى إضافة كلمات أولاً.');
                return;
            }
            
            appData.currentSection = sectionKey;
            appData.currentReview.unit = sectionKey;
            appData.currentReview.mode = mode;
            appData.currentReview.words = [...section.words];
            appData.currentReview.currentIndex = 0;
            appData.currentReview.correct = 0;
            appData.currentReview.incorrect = 0;
            appData.currentReview.mistakes = [];
            
            // خلط الكلمات عشوائياً
            appData.currentReview.words.sort(() => Math.random() - 0.5);
            
            // تحديد عدد الكلمات بناءً على الإعدادات
            const wordsPerSession = appData.settings.wordsPerSession;
            if (appData.currentReview.words.length > wordsPerSession) {
                appData.currentReview.words = appData.currentReview.words.slice(0, wordsPerSession);
            }
            
            // تحديث واجهة المراجعة
            document.getElementById('review-mode').textContent = 
                mode === 'en-to-ar' ? 'إنجليزي → عربي' : 'عربي → إنجليزي';
            
            document.getElementById('section-name').textContent = section.name;
            
            showPage('word-review-page');
            showNextWord();
        }
        
        // عرض الكلمة التالية
        function showNextWord() {
            const review = appData.currentReview;
            if (review.currentIndex >= review.words.length) {
                finishReview();
                return;
            }
            
            const currentWord = review.words[review.currentIndex];
            
            // تحديث تقدم المراجعة
            document.getElementById('progress-text').textContent = 
                `كلمة ${review.currentIndex + 1} من ${review.words.length}`;
            
            // عرض الكلمة حسب نمط المراجعة
            if (review.mode === 'en-to-ar') {
                document.getElementById('word-display').textContent = currentWord.english;
            } else {
                document.getElementById('word-display').textContent = currentWord.arabic;
            }
            
            document.getElementById('answer-input').value = '';
            document.getElementById('result-feedback').style.display = 'none';
            document.getElementById('review-actions').style.display = 'none';
            
            // التركيز على حقل الإجابة
            document.getElementById('answer-input').focus();
        }
        
        // التحقق من الإجابة
        function checkAnswer() {
            const review = appData.currentReview;
            const currentWord = review.words[review.currentIndex];
            const userAnswer = document.getElementById('answer-input').value.trim();
            
            // إذا لم يتم إدخال إجابة، لا تفعل شيئًا
            if (!userAnswer) {
                return;
            }
            
            let correctAnswer, isCorrect;
            
            if (review.mode === 'en-to-ar') {
                correctAnswer = currentWord.arabic;
                isCorrect = userAnswer === correctAnswer;
            } else {
                correctAnswer = currentWord.english;
                isCorrect = userAnswer.toLowerCase() === correctAnswer.toLowerCase();
            }
            
            const feedbackEl = document.getElementById('result-feedback');
            const feedbackTextEl = document.getElementById('feedback-text');
            
            if (isCorrect) {
                feedbackEl.className = 'result-feedback correct';
                feedbackTextEl.textContent = 'إجابة صحيحة! أحسنت!';
                review.correct++;
            } else {
                feedbackEl.className = 'result-feedback incorrect';
                feedbackTextEl.textContent = `الإجابة الصحيحة: ${correctAnswer}`;
                review.incorrect++;
                
                // إضافة إلى قائمة أخطاء المراجعة الحالية
                review.mistakes.push({
                    english: currentWord.english,
                    arabic: currentWord.arabic,
                    userAnswer: userAnswer
                });
                
                // إضافة إلى قائمة الأخطاء العامة إذا لم تكن موجودة already
                const alreadyExists = appData.mistakes.some(m => 
                    m.english === currentWord.english && m.arabic === currentWord.arabic);
                
                if (!alreadyExists) {
                    appData.mistakes.push({
                        english: currentWord.english,
                        arabic: currentWord.arabic
                    });
                    
                    saveData();
                    renderMistakes();
                }
            }
            
            feedbackEl.style.display = 'block';
            document.getElementById('review-actions').style.display = 'flex';
        }
        
        // التالي إلى الكلمة التالية
        function nextWord() {
            const userAnswer = document.getElementById('answer-input').value.trim();
            
            // إذا لم يتم إدخال إجابة، لا تفعل شيئًا
            if (!userAnswer) {
                return;
            }
            
            appData.currentReview.currentIndex++;
            showNextWord();
        }
        
        // إنهاء المراجعة وعرض النتائج
        function finishReview() {
            const review = appData.currentReview;
            
            // تحديث الإحصائيات
            document.getElementById('correct-answers').textContent = review.correct;
            document.getElementById('incorrect-answers').textContent = review.incorrect;
            
            // عرض الأخطاء
            const mistakesList = document.getElementById('review-mistakes-list');
            mistakesList.innerHTML = '';
            
            if (review.mistakes.length > 0) {
                const mistakesTitle = document.createElement('h3');
                mistakesTitle.textContent = 'الكلمات التي أخطأت فيها:';
                mistakesTitle.style.margin = '20px 0 10px';
                mistakesList.appendChild(mistakesTitle);
                
                review.mistakes.forEach((mistake, index) => {
                    const mistakeItem = document.createElement('div');
                    mistakeItem.style.padding = '10px';
                    mistakeItem.style.borderBottom = '1px solid #eee';
                    
                    mistakeItem.innerHTML = `
                        <div style="font-weight: bold;">${mistake.english}</div>
                        <div style="color: #666; font-size: 14px;">الإجابة الصحيحة: ${mistake.arabic}</div>
                        <div style="color: #f94144; font-size: 14px;">إجابتك: ${mistake.userAnswer}</div>
                    `;
                    
                    mistakesList.appendChild(mistakeItem);
                });
            } else {
                const noMistakes = document.createElement('div');
                noMistakes.textContent = 'لم ترتكب أي أخطاء! ممتاز!';
                noMistakes.style.padding = '15px';
                noMistakes.style.color = '#4cc9f0';
                noMistakes.style.textAlign = 'center';
                mistakesList.appendChild(noMistakes);
            }
            
            showPage('review-results-page');
        }
        
        // عرض صفحة محددة
        function showPage(pageId) {
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
            });
            
            document.getElementById(pageId).classList.add('active');
            appData.currentPage = pageId;
            
            // تحديث التنقل
            document.querySelectorAll('.nav-item').forEach(item => {
                item.classList.remove('active');
            });
            
            if (pageId === 'home-page') {
                document.querySelector('.nav-item:nth-child(1)').classList.add('active');
            } else if (pageId === 'review-page') {
                document.querySelector('.nav-item:nth-child(2)').classList.add('active');
                renderSections();
            } else if (pageId === 'mistakes-page') {
                document.querySelector('.nav-item:nth-child(3)').classList.add('active');
                renderMistakes();
            } else if (pageId === 'settings-page') {
                document.querySelector('.nav-item:nth-child(4)').classList.add('active');
            } else if (pageId === 'review-results-page') {
                document.querySelector('.nav-item:nth-child(2)').classList.add('active');
            } else if (pageId === 'word-review-page') {
                document.querySelector('.nav-item:nth-child(2)').classList.add('active');
            }
            
            // تحديث حالة الاتصال
            updateConnectionStatus();
        }
        
        // حفظ الإعدادات
        function saveSettings() {
            appData.settings.dailyReminder = document.getElementById('daily-reminder').checked;
            appData.settings.reminderTime = document.getElementById('reminder-time').value;
            appData.settings.wordsPerSession = parseInt(document.getElementById('words-per-session').value);
            
            document.getElementById('daily-words-count').textContent = appData.settings.wordsPerSession;
            
            saveData();
            alert('تم حفظ الإعدادات بنجاح');
            showPage('home-page');
        }
        
        // تهيئة التطبيق عند التحميل
        document.addEventListener('DOMContentLoaded', function() {
            initApp();
        });

        // إضافة event listener لحقل الإجابة للسماح بالتحقق باستخدام زر Enter
        document.getElementById('answer-input').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                if (document.getElementById('review-actions').style.display === 'none') {
                    checkAnswer();
                } else {
                    nextWord();
                }
            }
        });
    </script>
</body>
</html>
