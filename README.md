<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>الأذكار المخصصة | Azkar</title>
    <style>
        :root {
            --bg-color: #f4f7f6;
            --card-bg: #ffffff;
            --text-color: #2c3e50;
            --primary-color: #1b4d3e; 
            --accent-color: #c5a880; 
            --shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        [data-theme="dark"] {
            --bg-color: #121814;
            --card-bg: #1e2621;
            --text-color: #e2e8f0;
            --primary-color: #2d7d65;
            --accent-color: #dcb373;
            --shadow: 0 4px 15px rgba(0,0,0,0.3);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            transition: background 0.3s ease, color 0.3s ease;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }

        header {
            width: 100%;
            max-width: 600px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
            padding: 10px;
            border-bottom: 2px solid var(--accent-color);
        }

        h1 {
            font-size: 24px;
            color: var(--primary-color);
        }

        .controls button {
            background: var(--primary-color);
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 20px;
            cursor: pointer;
            font-weight: bold;
            margin-left: 5px;
        }

        .controls button:hover {
            background: var(--accent-color);
        }

        .container {
            width: 100%;
            max-width: 600px;
        }

        .main-menu {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        .menu-item {
            background: var(--card-bg);
            padding: 25px 15px;
            border-radius: 15px;
            text-align: center;
            cursor: pointer;
            box-shadow: var(--shadow);
            border: 1px solid transparent;
            font-size: 18px;
            font-weight: bold;
        }

        .menu-item:hover {
            border-color: var(--accent-color);
            transform: translateY(-3px);
        }

        .dhikr-section {
            display: none;
        }

        .back-btn {
            background: transparent;
            border: 1px solid var(--text-color);
            color: var(--text-color);
            padding: 8px 20px;
            border-radius: 20px;
            cursor: pointer;
            margin-bottom: 20px;
            display: inline-block;
        }

        .dhikr-card {
            background: var(--card-bg);
            padding: 35px 20px 20px 20px;
            border-radius: 20px;
            box-shadow: var(--shadow);
            text-align: center;
            margin-bottom: 20px;
            position: relative;
            border-right: 5px solid var(--primary-color);
        }

        .settings-dot {
            position: absolute;
            top: 10px;
            left: 10px;
            cursor: pointer;
            font-size: 18px;
            opacity: 0.6;
            z-index: 10;
        }
        html[dir="ltr"] .settings-dot {
            left: auto;
            right: 10px;
        }
        .settings-dot:hover {
            opacity: 1;
        }

        .color-picker-panel {
            display: none;
            background: rgba(0,0,0,0.05);
            padding: 10px;
            border-radius: 10px;
            margin-top: 15px;
            justify-content: center;
            gap: 10px;
            align-items: center;
            font-size: 12px;
        }

        .color-option {
            width: 25px;
            height: 25px;
            border-radius: 50%;
            cursor: pointer;
            border: 2px solid white;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }

        .dhikr-clickable-area {
            cursor: pointer;
        }

        .dhikr-text {
            font-size: 20px;
            line-height: 1.8;
            margin-bottom: 20px;
        }

        .dhikr-translation {
            font-size: 14px;
            color: #7f8c8d;
            margin-bottom: 25px;
            font-style: italic;
            line-height: 1.5;
        }

        .counter-badge {
            background: var(--accent-color);
            color: #121814;
            padding: 10px 25px;
            border-radius: 50px;
            font-weight: bold;
            font-size: 18px;
            display: inline-block;
        }

        .completed {
            opacity: 0.6;
            border-right-color: #2ecc71 !important;
        }

        .completed .counter-badge {
            background: #2ecc71 !important;
            color: white !important;
        }

        .congrats-message {
            background: #2ecc71;
            color: white;
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            font-size: 20px;
            font-weight: bold;
            margin-top: 20px;
            box-shadow: var(--shadow);
            animation: popIn 0.5s ease-out;
            display: none;
        }

        @keyframes popIn {
            0% { transform: scale(0.8); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }

        html[dir="ltr"] .dhikr-card {
            border-right: none;
            border-left: 5px solid var(--primary-color);
        }
        html[dir="ltr"] .completed {
            border-left-color: #2ecc71 !important;
        }
    </style>
</head>
<body>

    <header>
        <h1 id="main-title">الأذكار اليومية</h1>
        <div class="controls">
            <button onclick="toggleLanguage()" id="lang-btn">English</button>
            <button onclick="toggleTheme()" id="theme-btn">🌙</button>
        </div>
    </header>

    <div class="container">
        <div id="main-menu" class="main-menu"></div>

        <div id="dhikr-section" class="dhikr-section">
            <button class="back-btn" onclick="showMainMenu()" id="back-btn">⬅ عودة للقائمة</button>
            <div id="dhikr-container"></div>
            <div id="congrats-box" class="congrats-message"></div>
        </div>
    </div>

    <script>
        const azkarData = {
            morning: {
                title: { ar: "أذكار الصباح", en: "Morning Azkar" },
                items: [
                    { ar: "أَصْبَحْنَا وَأَصْبَحَ المُلْكُ لِلَّهِ وَالْحَمْدُ لِلَّهِ، لَا إِلَهَ إِلَّا اللَّهُ وَحْدَهُ لَا شَرِيكَ لَهُ، لَهُ المُلْكُ وَلَهُ الحَمْدُ وَهُوَ عَلَى كُلِّ شَيْءٍ قَدِيرٌ", en: "We have reached the morning and at this very time unto Allah belongs all sovereignty, and all praise is for Allah. None has the right to be worshipped except Allah, alone, without partner, to Him belongs all sovereignty and praise and He is over all things omnipotent.", count: 1 },
                    { ar: "سُبْحَانَ اللَّهِ وَبِحَمْدِهِ", en: "Glory be to Allah and His is the praise.", count: 3 }
                ]
            },
            evening: {
                title: { ar: "أذكار المساء", en: "Evening Azkar" },
                items: [
                    { ar: "أَمْسَيْنَا وَأَمْسَى المُلْكُ لِلَّهِ وَالْحَمْدُ لِلَّهِ، لَا إِلَهَ إِلَّا اللَّهُ وَحْدَهُ لَا شَرِيكَ لَهُ، لَهُ المُلْكُ وَلَهُ الحَمْدُ وَهُوَ عَلَى كُلِّ شَيْءٍ قَدِيرٌ", en: "We have reached the evening and at this very time unto Allah belongs all sovereignty, and all praise is for Allah. None has the right to be worshipped except Allah, alone, without partner, to Him belongs all sovereignty and praise and He is over all things omnipotent.", count: 1 },
                    { ar: "اللَّهُمَّ بِكَ أَمْسَيْنَا وَبِكَ أَصْبَحْنَا، وَبِكَ نَحْيَا وَبِكَ نَمُوتُ وَإِلَيْكَ المَصِيرُ", en: "O Allah, by You we enter the evening and by You we enter the morning, by You we live and by You we die, and to You is the final return.", count: 1 }
                ]
            },
            istighfar: {
                title: { ar: "الاستغفار", en: "Seeking Forgiveness" },
                items: [
                    { ar: "أَسْتَغْفِرُ اللَّهَ العَظِيمَ الَّذِي لَا إِلَهَ إِلَّا هُوَ الْحَيُّ الْقَيُّومُ وَأَتُوبُ إِلَيْهِ", en: "I seek the forgiveness of Allah the Almighty, whom there is no deity except Him, The Living, The Sustainer, and I repent to Him.", count: 10 },
                    { ar: "اللَّهُمَّ أَنْتَ رَبِّي لَا إِلَهَ إِلَّا أَنْتَ، خَلَقْتَنِي وَأَنَا عَبْدُكَ، وَأَنَا عَلَى عَهْدِكَ وَوَعْدِكَ مَا اسْتَطَعْتُ، أَعُوذُ بِكَ مِنْ شَرِّ مَا صَنَعْتُ، أَبُوءُ لَكَ بِنِعْمَتِكَ عَلَيَّ، وَأَبُوءُ لَكَ بِذَنْبِي فَاغْفِرْ لِي، فَإِنَّهُ لَا يَغْفِرُ الذُّنُوبَ إِلَّا أَنْتَ", en: "O Allah, You are my Lord, there is none worthy of worship but You. You created me and I am your slave. I keep Your covenant, and my pledge to You so far as I am able. I seek refuge in You from the evil of what I have done. I admit to Your blessings upon me, and I admit to my misdeeds. Forgive me, for there is none who may forgive sins but You.", count: 1 }
                ]
            },
            sleep: {
                title: { ar: "أذكار قبل النوم", en: "Before Sleeping" },
                items: [
                    { ar: "بِاسْمِكَ اللَّهُمَّ أَمُوتُ وَأَحْيَا", en: "In Your name, O Allah, I die and I live.", count: 1 },
                    { ar: "اللَّهُ لَا إِلَهَ إِلَّا هُوَ الْحَيُّ الْقَيُّومُ لَا تَأْخُذُهُ سِنَةٌ وَلَا نَوْمٌ لَهُ مَا فِي السَّمَاوَاتِ وَمَا فِي الْأَرْضِ مَنْ ذَا الَّذِي يَشْفَعُ عِنْدَهُ إِلَّا بِإِذْنِهِ يَعْلَمُ مَا بَيْنَ أَيْدِيهِمْ وَمَا خَلْفَهُمْ وَلَا يُحِيطُونَ بِشَيْءٍ مِنْ عِلْمِهِ إِلَّا بِمَا شَاءَ وَسِعَ كُرْسِيُّهُ السَّمَاوَاتِ وَالْأَرْضَ وَلَا يَئُودُهُ حِفْظُهُمَا وَهُوَ الْعَلِيُّ الْعَظِيمُ", en: "Allah! There is no deity except Him, the Ever-Living, the Sustainer of existence. Neither drowsiness overtakes Him nor sleep. To Him belongs whatever is in the heavens and whatever is on the earth. Who is it that can intercede with Him except by His permission? He knows what is presently before them and what will be after them, and they encompass not a thing of His knowledge except for what He wills. His Kursi extends over the heavens and the earth, and their preservation tires Him not. And He is the Most High, the Most Great.", count: 1 }
                ]
            },
            waking: {
                title: { ar: "أذكار الاستيقاظ", en: "Waking Up" },
                items: [
                    { ar: "الْحَمْدُ لِلَّهِ الَّذِي أَحْيَانَا بَعْدَ مَا أَمَاتَنَا وَإِلَيْهِ النُّشُورُ", en: "Praise is to Allah Who gives us life after He has caused us to die and to Him is the return.", count: 1 }
                ]
            },
            enter_bathroom: {
                title: { ar: "دخول الحمام", en: "Entering the Bathroom" },
                items: [
                    { ar: "بِسْمِ اللَّهِ، اللَّهُمَّ إِنِّي أَعُوذُ بِكَ مِنَ الْخُبُثِ وَالْخَبَائِثِ", en: "In the name of Allah. O Allah, I seek refuge in You from the male and female evil spirits.", count: 1 }
                ]
            },
            exit_bathroom: {
                title: { ar: "خروج الحمام", en: "Leaving the Bathroom" },
                items: [
                    { ar: "غُفْرَانَكَ", en: "I ask for Your forgiveness.", count: 1 }
                ]
            }
        };

        const colorThemes = [
            { name: "Default", bg: "var(--card-bg)", text: "var(--text-color)" },
            { name: "Emerald", bg: "#d4edda", text: "#155724" },
            { name: "Amber", bg: "#fff3cd", text: "#856404" },
            { name: "Sapphire", bg: "#cce5ff", text: "#004085" },
            { name: "Rose", bg: "#f8d7da", text: "#721c24" }
        ];

        let currentLang = 'ar';
        let activeDhikrCounts = [];

        function initMenu() {
            const menuContainer = document.getElementById('main-menu');
            menuContainer.innerHTML = '';
            
            for (const key in azkarData) {
                const item = azkarData[key];
                const btn = document.createElement('div');
                btn.className = 'menu-item';
                btn.innerText = item.title[currentLang];
                btn.onclick = () => showDhikr(key);
                menuContainer.appendChild(btn);
            }
            
            document.getElementById('main-title').innerText = currentLang === 'ar' ? 'الأذكار اليومية' : 'Daily Azkar';
            document.getElementById('back-btn').innerText = currentLang === 'ar' ? '⬅ عودة للقائمة' : '⬅ Back to Menu';
        }

        function showDhikr(category) {
            document.getElementById('main-menu').style.display = 'none';
            document.getElementById('dhikr-section').style.display = 'block';
            
            const congratsBox = document.getElementById('congrats-box');
            congratsBox.style.display = 'none';

            const container = document.getElementById('dhikr-container');
            container.innerHTML = '';
            
            const items = JSON.parse(JSON.stringify(azkarData[category].items));
            activeDhikrCounts = items.map(item => item.count);

            items.forEach((item, index) => {
                const card = document.createElement('div');
                card.className = 'dhikr-card';
                card.id = `card-${index}`;

                let colorOptionsHTML = colorThemes.map(theme => 
                    `<div class="color-option" style="background: ${theme.bg};" onclick="changeCardColor(${index}, '${theme.bg}', '${theme.text}', event)"></div>`
                ).join('');

                card.innerHTML = `
                    <div class="settings-dot" onclick="toggleColorPicker(${index}, event)">⚙️</div>
                    <div class="dhikr-clickable-area" onclick="decrementCounter(${index})">
                        <div class="dhikr-text">${item.ar}</div>
                        <div class="dhikr-translation">${item.en}</div>
                        <div class="counter-badge" id="count-${index}">${activeDhikrCounts[index]}</div>
                    </div>
                    <div class="color-picker-panel" id="picker-${index}">
                        <span>${currentLang === 'ar' ? 'اختر لوناً:' : 'Color:'}</span>
                        ${colorOptionsHTML}
                    </div>
                `;

                container.appendChild(card);
            });
        }

        function toggleColorPicker(index, event) {
            event.stopPropagation();
            const panel = document.getElementById(`picker-${index}`);
            panel.style.display = panel.style.display === 'flex' ? 'none' : 'flex';
        }

        function changeCardColor(index, bgColor, textColor, event) {
            event.stopPropagation();
            const card = document.getElementById(`card-${index}`);
            card.style.background = bgColor;
            card.style.color = textColor;
            
            const translationText = card.querySelector('.dhikr-translation');
            if(translationText) translationText.style.color = textColor;
        }

        function decrementCounter(index) {
            if (activeDhikrCounts[index] > 0) {
                activeDhikrCounts[index]--;
                const badge = document.getElementById(`count-${index}`);
                badge.innerText = activeDhikrCounts[index];
                
                if (activeDhikrCounts[index] === 0) {
                    const card = document.getElementById(`card-${index}`);
                    card.classList.add('completed');
                    badge.innerText = currentLang === 'ar' ? 'أحسنت ✓' : 'Done ✓';
                    checkAllCompleted();
                }
            }
        }

        function checkAllCompleted() {
            const allDone = activeDhikrCounts.every(count => count === 0);
            if (allDone) {
                const congratsBox = document.getElementById('congrats-box');
                congratsBox.innerText = currentLang === 'ar' ? '🎉 مبروك لقد أنهيت الدعاء بنجاح 🎉' : '🎉 Congratulations! You have successfully completed the Azkar 🎉';
                congratsBox.style.display = 'block';
                congratsBox.scrollIntoView({ behavior: 'smooth' });
            }
        }

        function showMainMenu() {
            document.getElementById('dhikr-section').style.display = 'none';
            document.getElementById('main-menu').style.display = 'grid';
        }

        function toggleTheme() {
            const body = document.body;
            const btn = document.getElementById('theme-btn');
            if (body.getAttribute('data-theme') === 'dark') {
                body.removeAttribute('data-theme');
                btn.innerText = '🌙';
            } else {
                body.setAttribute('data-theme', 'dark');
                btn.innerText = '☀️';
            }
        }

        function toggleLanguage() {
            currentLang = currentLang === 'ar' ? 'en' : 'ar';
            document.documentElement.dir = currentLang === 'ar' ? 'rtl' : 'ltr';
            document.documentElement.lang = currentLang;
            document.getElementById('lang-btn').innerText = currentLang === 'ar' ? 'English' : 'العربية';
            initMenu();
            showMainMenu();
        }

        initMenu();
    </script>
</body>
</html>
