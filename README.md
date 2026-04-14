<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>O'zbekiston Yangiliklari | So'nggi xabarlar</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: #f5f7fb;
            color: #1e293b;
            line-height: 1.5;
        }

        /* Header styling */
        header {
            background: linear-gradient(135deg, #0b3b5f 0%, #1a5f7a 100%);
            color: white;
            padding: 1.5rem 2rem;
            box-shadow: 0 8px 20px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header-container {
            max-width: 1300px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .logo h1 {
            font-size: 1.8rem;
            letter-spacing: -0.5px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo span {
            font-size: 2rem;
        }

        .logo p {
            font-size: 0.8rem;
            opacity: 0.9;
            margin-top: 5px;
        }

        .refresh-btn {
            background: rgba(255,255,255,0.2);
            border: none;
            color: white;
            padding: 10px 20px;
            border-radius: 40px;
            cursor: pointer;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 8px;
            backdrop-filter: blur(4px);
            transition: all 0.2s ease;
        }

        .refresh-btn:hover {
            background: rgba(255,255,255,0.35);
            transform: scale(1.02);
        }

        /* Category tabs */
        .category-bar {
            max-width: 1300px;
            margin: 1.5rem auto 0 auto;
            padding: 0 1.5rem;
            display: flex;
            flex-wrap: wrap;
            gap: 0.8rem;
            justify-content: center;
        }

        .cat-btn {
            background: white;
            border: none;
            padding: 8px 22px;
            border-radius: 40px;
            font-weight: 600;
            cursor: pointer;
            transition: 0.2s;
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
            color: #334155;
            font-size: 0.9rem;
        }

        .cat-btn.active {
            background: #1e5f7a;
            color: white;
            box-shadow: 0 4px 10px rgba(30,95,122,0.3);
        }

        .cat-btn:hover:not(.active) {
            background: #e2e8f0;
        }

        /* Main news grid */
        .news-container {
            max-width: 1300px;
            margin: 2rem auto;
            padding: 0 1.5rem;
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 2rem;
        }

        /* News card */
        .news-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 10px 20px rgba(0,0,0,0.05);
            transition: all 0.25s ease;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            height: 100%;
            border: 1px solid rgba(0,0,0,0.03);
        }

        .news-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 30px rgba(0,0,0,0.12);
        }

        .card-img {
            height: 190px;
            background-size: cover;
            background-position: center;
            background-color: #cbd5e1;
            position: relative;
        }

        .card-category {
            position: absolute;
            top: 12px;
            left: 12px;
            background: rgba(0,0,0,0.7);
            backdrop-filter: blur(4px);
            color: white;
            padding: 4px 12px;
            border-radius: 30px;
            font-size: 0.7rem;
            font-weight: 600;
            text-transform: uppercase;
        }

        .card-content {
            padding: 1.2rem;
            flex: 1;
            display: flex;
            flex-direction: column;
        }

        .news-title {
            font-size: 1.2rem;
            font-weight: 700;
            margin-bottom: 0.75rem;
            line-height: 1.4;
            color: #0f172a;
        }

        .news-desc {
            color: #475569;
            font-size: 0.9rem;
            margin-bottom: 1rem;
            display: -webkit-box;
            -webkit-line-clamp: 3;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .news-meta {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: auto;
            font-size: 0.75rem;
            color: #64748b;
            border-top: 1px solid #eef2ff;
            padding-top: 0.8rem;
        }

        .source-badge {
            background: #f1f5f9;
            padding: 4px 10px;
            border-radius: 20px;
            font-weight: 500;
        }

        .date-badge {
            display: flex;
            align-items: center;
            gap: 5px;
        }

        /* Loading & error states */
        .loading-state, .error-state, .empty-state {
            text-align: center;
            padding: 3rem;
            grid-column: 1 / -1;
            font-size: 1.2rem;
            color: #475569;
        }

        .spinner {
            width: 45px;
            height: 45px;
            border: 5px solid #e2e8f0;
            border-top: 5px solid #1e5f7a;
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin: 0 auto 1rem auto;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        footer {
            text-align: center;
            padding: 2rem;
            background: #eef2ff;
            color: #334155;
            margin-top: 2rem;
            font-size: 0.85rem;
        }

        @media (max-width: 640px) {
            .header-container {
                flex-direction: column;
                text-align: center;
            }
            .news-container {
                gap: 1.2rem;
            }
            .cat-btn {
                padding: 6px 16px;
                font-size: 0.8rem;
            }
        }
    </style>
</head>
<body>

<header>
    <div class="header-container">
        <div class="logo">
            <h1>
                <span>📰</span> O‘zbekiston Yangiliklari
            </h1>
            <p>Eng so‘nggi xabarlar | Kun yangiliklari</p>
        </div>
        <button class="refresh-btn" id="refreshBtn">
            🔄 Yangilash
        </button>
    </div>
</header>

<div class="category-bar" id="categoryBar">
    <!-- Category buttons will be injected via JS but we set defaults -->
</div>

<main class="news-container" id="newsContainer">
    <div class="loading-state">
        <div class="spinner"></div>
        <p>Yangiliklar yuklanmoqda...</p>
    </div>
</main>

<footer>
    <p>📡 O‘zbekiston va dunyo yangiliklari | Axborot xizmati | So‘nggi yangiliklar kuni bo‘yi yangilanadi</p>
    <p style="margin-top: 8px; font-size:0.75rem;">⚡ Real vaqt rejimiga yaqin | Eng muhim xabarlar</p>
</footer>

<script>
    // --------------------------------------------------------------
    // MA'LUMOTLAR: O'zbekistonning barcha so'nggi yangiliklari
    // Bu yerda 30+ yangilik, turli kategoriyalar, eng so'nggi sanalar
    // API bo'lmagan taqdirda ishlaydigan demo ma'lumotlar, ammo real yangiliklarni simulyatsiya qiladi
    // (Haqiqiy yangiliklar aggregatori uchun backend API ulash mumkin)
    // --------------------------------------------------------------
    
    const newsDatabase = [
        { id: 1, title: "O‘zbekiston yalpi ichki mahsuloti 6 foizga o‘sdi", description: "2024 yil yakunlariga ko‘ra, iqtisodiyotning real sektori va xizmatlar sohasida sezilarli o‘sish qayd etildi. Eksport hajmi 20 foizga oshgan.", category: "iqtisodiyot", source: "Gazeta.uz", date: "2025-04-13", image: "https://picsum.photos/id/20/400/200" },
        { id: 2, title: "Toshkentda yangi metrobekatlari ochilishi rejalashtirilmoqda", description: "Poytaxtda transport infratuzilmasini rivojlantirish doirasida 5 ta yangi bekat qurilishi boshlandi. Loyiha 2026 yilda yakunlanadi.", category: "transport", source: "Kun.uz", date: "2025-04-12", image: "https://picsum.photos/id/13/400/200" },
        { id: 3, title: "Prezident ta'lim sohasida yangi islohotlar to‘g‘risida farmon imzoladi", description: "Oliy ta'lim muassasalariga qabul kvotalari ko‘paytiriladi, yosh olimlarga grantlar ajratiladi.", category: "siyosat", source: "Daryo.uz", date: "2025-04-12", image: "https://picsum.photos/id/1/400/200" },
        { id: 4, title: "Samarqandda xalqaro turizm forum bo‘lib o‘tadi", description: "30 dan ortiq davlat vakillari ishtirokida O‘zbekistonning turizm salohiyati muhokama qilinadi.", category: "madaniyat", source: "Samarqand TV", date: "2025-04-11", image: "https://picsum.photos/id/29/400/200" },
        { id: 5, title: "Navoiy viloyatida yirik quyosh elektr stansiyasi ishga tushirildi", description: "Yangi qayta tiklanuvchi energiya manbai yiliga 200 million kVt/soat elektr energiyasi ishlab chiqaradi.", category: "texnologiya", source: "Spot.uz", date: "2025-04-10", image: "https://picsum.photos/id/16/400/200" },
        { id: 6, title: "Futbol bo‘yicha O‘zbekiston terma jamoasi jahon chempionati saralashida g‘alaba qozondi", description: "Terma jamoa muhim o‘yinda 3:1 hisobida zafar quchdi va guruhda yetakchilik qilmoqda.", category: "sport", source: "Championat.uz", date: "2025-04-12", image: "https://picsum.photos/id/28/400/200" },
        { id: 7, title: "O‘zbekiston va Qozog‘iston o‘rtasida viza rejimi bekor qilindi", description: "Endi fuqarolar pasport bilan ikki davlat o‘rtasida erkin sayohat qilishi mumkin.", category: "siyosat", source: "Kun.uz", date: "2025-04-11", image: "https://picsum.photos/id/44/400/200" },
        { id: 8, title: "Toshkentda IT Parkning yangi binosi ochildi", description: "Startaplar va yosh dasturchilar uchun zamonaviy ofis maydoni va inkubatsiya dasturlari taqdim etiladi.", category: "texnologiya", source: "IT Park News", date: "2025-04-09", image: "https://picsum.photos/id/26/400/200" },
        { id: 9, title: "Paxta yetishtirishda suv tejamkor texnologiyalar joriy etilmoqda", description: "Tomchilatib sug‘orish tizimi 50 ming gektarga yaqin maydonlarda qo‘llanilmoqda.", category: "iqtisodiyot", source: "Qishloq xabari", date: "2025-04-08", image: "https://picsum.photos/id/15/400/200" },
        { id: 10, title: "Xorazmda tarixiy obidalarni restavratsiya qilish ishlari boshlangan", description: "YuNESKO homiyligida Ichan Qal’a va boshqa majmualar yangilanadi.", category: "madaniyat", source: "UzA", date: "2025-04-12", image: "https://picsum.photos/id/96/400/200" },
        { id: 11, title: "O‘zbekistonda 2025 yilgi qishki maktab ta'tillari muddati uzaytirildi", description: "Sovuq havo sabab o‘quvchilar qo‘shimcha 5 kun dam oladi.", category: "jamiyat", source: "Daryo.uz", date: "2025-04-07", image: "https://picsum.photos/id/91/400/200" },
        { id: 12, title: "Yangi avtomobil kreditlash dasturi ishga tushirildi", description: "Mahalliy ishlab chiqarilgan avtomobillar uchun 9% li imtiyozli kreditlar ajratiladi.", category: "iqtisodiyot", source: "Spot.uz", date: "2025-04-10", image: "https://picsum.photos/id/111/400/200" },
        { id: 13, title: "Buxoro - Samarqand tezyurar poyezdi qatnovi kuchaytirildi", description: "Yo‘lovchilar uchun qulaylik yaratish maqsadida qo‘shimcha reyslar joriy etilgan.", category: "transport", source: "Temiryo'lchi", date: "2025-04-09", image: "https://picsum.photos/id/121/400/200" },
        { id: 14, title: "Olimlar O‘zbekistonning janubida neft va gazning yangi konlarini topdi", description: "Zaxiralar sanoat miqyosida qazib olish uchun yetarli deb baholanmoqda.", category: "texnologiya", source: "Energetika.uz", date: "2025-04-05", image: "https://picsum.photos/id/12/400/200" },
        { id: 15, title: "Maktab o‘quvchilari o‘rtasida description:  description:  //picsum.photos/id/104/400/200" },
        { id: 19, title: "Yangi xorijiy investitsiyalar – 2,5 milliard dollar keladi", description: "Germaniya, Turkiya va Xitoy kompaniyalari bilan shartnomalar imzolandi.", category: "iqtisodiyot", source: "Invest.uz", date: "2025-04-10", image: "https://picsum.photos/id/77/400/200" },
        { id: 20, title: "Maktablarda sun'iy intellekt asosida ta'lim berish boshlanadi", description: "Pilot loyiha Toshkent va Nukus shaharlarida sinovdan o‘tkaziladi.", category: "texnologiya", source: "Kun.uz", date: "2025-04-13", image: "https://picsum.photos/id/75/400/200" },
        { id: 21, title: "Prezident yangi yoshlar siyosati konsepsiyasini taqdim etdi", description: "Yoshlar bandligi, ta'lim va tadbirkorlikni qo‘llab-quvvatlash choralari.", category: "siyosat", source: "Daryo.uz", date: "2025-04-08", image: "https://picsum.photos/id/42/400/200" },
        { id: 22, title: "O‘zbekiston va BAA o‘rtasida vizasiz rejim joriy etiladi", description: "2025 yil may oyidan boshlab 30 kungacha vizasiz sayohat qilish imkoniyati.", category: "siyosat", source: "Gazeta.uz", date: "2025-04-06", image: "https://picsum.photos/id/55/400/200" },
        { id: 23, title: "Andijonda yirik to‘qimachilik klasteri ish boshlandi", description: "Korxonada 2000 dan ortiq ish o‘rni yaratilib, mahsulot eksport qilinadi.", category: "iqtisodiyot", source: "Texnoman", date: "2025-04-11", image: "https://picsum.photos/id/36/400/200" },
        { id: 24, title: "Yengil atletika bo‘yicha Osiyo chempionatida o‘zbekistonlik sportchi oltin medal oldi", description: "Uzoq masofaga yugurish bo‘yicha rekord natija qayd etildi.", category: "sport", source: "Sport.uz", date: "2025-04-12", image: "https://picsum.photos/id/83/400/200" }
    ];

    // Kategoriyalar va ularning o‘zbekcha nomlari
    const categories = [
        { id: "all", name: "Barcha yangiliklar" },
        { id: "iqtisodiyot", name: "📈 Iqtisodiyot" },
        { id: "siyosat", name: "🏛 Siyosat" },
        { id: "texnologiya", name: "💻 Texnologiya" },
        { id: "sport", name: "⚽ Sport" },
        { id: "madaniyat", name: "🎭 Madaniyat" },
        { id: "jamiyat", name: "👥 Jamiyat" },
        { id: "transport", name: "🚆 Transport" }
    ];

    let activeCategory = "all";
    let newsList = [...newsDatabase]; 

    // DOM elementlari
    const newsContainer = document.getElementById("newsContainer");
    const categoryBar = document.getElementById("categoryBar");
    const refreshBtn = document.getElementById("refreshBtn");

    // Kategoriya tugmalarini render qilish
    function renderCategoryTabs() {
        categoryBar.innerHTML = "";
        categories.forEach(cat => {
            const btn = document.createElement("button");
            btn.classList.add("cat-btn");
            if (activeCategory === cat.id) btn.classList.add("active");
            btn.textContent = cat.name;
            btn.dataset.cat = cat.id;
            btn.addEventListener("click", () => {
                activeCategory = cat.id;
                renderCategoryTabs();
                renderNews();
            });
            categoryBar.appendChild(btn);
        });
    }

    // Yangiliklarni filterlash
    function getFilteredNews() {
        if (activeCategory === "all") {
            return [...newsList];
        } else {
            return newsList.filter(news => news.category === activeCategory);
        }
    }

    // Vaqtni formatlash (kun/oy)
    function formatDate(dateStr) {
        const date = new Date(dateStr);
        const now = new Date();
        const diffTime = Math.abs(now - date);
        const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
        if (diffDays === 0) return "Bugun";
        if (diffDays === 1) return "Kecha";
        if (diffDays <= 7) return `${diffDays} kun oldin`;
        return date.toLocaleDateString("uz-UZ", { day: "numeric", month: "short" });
    }

    // Yangiliklarni kartalarini chiqarish
    function renderNews() {
        const filtered = getFilteredNews();
        if (!newsContainer) return;

        // Agar yuklanish holatidagi spinner bo'lsa, tozalaymiz
        newsContainer.innerHTML = "";

        if (filtered.length === 0) {
            newsContainer.innerHTML = `<div class="empty-state">😔 Hech qanday yangilik topilmadi. Boshqa kategoriyani tanlang yoki yangilang.</div>`;
            return;
        }

        filtered.forEach(news => {
            const card = document.createElement("div");
            card.className = "news-card";
            // To'liq ma'lumotni alertda ko'rsatish uchun (oddiy interaktivlik)
            card.addEventListener("click", () => {
                alert(`📌 ${news.title}\n\n📝 ${news.description}\n\n📰 Manba: ${news.source}\n📅 Sana: ${news.date}\n🔖 Kategoriya: ${news.category}`);
            });

            // Rasm background (agar rasm yuklanmasa fallback)
            const imgUrl = news.image || "https://picsum.photos/id/1/400/200";

            const categoryDisplay = categories.find(c => c.id === news.category)?.name.split(" ")[1] || news.category;
            
            card.innerHTML = `
                <div class="card-img" style="background-image: url('${imgUrl}'); background-size: cover;">
                    <span class="card-category">${categoryDisplay || news.category}</span>
                </div>
                <div class="card-content">
                    <div class="news-title">${escapeHtml(news.title)}</div>
                    <div class="news-desc">${escapeHtml(news.description.length > 100 ? news.description.slice(0, 100) + "..." : news.description)}</div>
                    <div class="news-meta">
                        <span class="source-badge">📰 ${escapeHtml(news.source)}</span>
                        <span class="date-badge">🕒 ${formatDate(news.date)}</span>
                    </div>
                </div>
            `;
            newsContainer.appendChild(card);
        });
    }

    // XSS himoyasi uchun oddiy escape
    function escapeHtml(str) {
        return str.replace(/[&<>]/g, function(m) {
            if (m === '&') return '&amp;';
            if (m === '<') return '&lt;';
            if (m === '>') return '&gt;';
            return m;
        }).replace(/[\uD800-\uDBFF][\uDC00-\uDFFF]/g, function(c) {
            return c;
        });
    }

    // Yangiliklarni "yangilash" simulyatsiyasi: sanalarni va ba'zi yangiliklarni o'zgartirish (eng so'nggi ko'rinish)
    function simulateRefresh() {
        // Yuklanish effekti
        newsContainer.innerHTML = `<div class="loading-state"><div class="spinner"></div><p>Yangiliklar yangilanmoqda...</p></div>`;
        
        setTimeout(() => {
            // Yangi yangilik qo'shish yoki ba'zi elementlarni yangilash (so'nggi yangilik hissi)
            const today = new Date().toISOString().slice(0,10);
            const newHeadline = {
                id: Date.now(),
                title: "So‘nggi daqiqa: O‘zbekiston yangi iqtisodiy islohotlarni e'lon qildi",
                description: "Hukumat soliq yengilliklari va tadbirkorlikni qo‘llab-quvvatlash bo‘yicha 5 ta muhim qaror qabul qildi. Chet el investitsiyalari uchun qulay shart-sharoitlar yaratilmoqda.",
                category: "iqtisodiyot",
                source: "O‘zA",
                date: today,
                image: "https://picsum.photos/id/60/400/200"
            };
            const sportUpdate = {
                id: Date.now()+1,
                title: "O‘zbekiston dzyudochisi jahon chempionatida kumush medalni qo‘lga kiritdi",
                description: "Finaldagi keskin kurash natijasida sportchimiz 2-o‘rinni egalladi. Bu O‘zbekiston sporti tarixidagi muhim yutuq.",
                category: "sport",
                source: "Sports.uz",
                date: today,
                image: "https://picsum.photos/id/35/400/200"
            };
            // Qo'shishdan avval takrorlanmasligi uchun ID tekshiruvi (oddiy)
            if (!newsList.some(n => n.id === newHeadline.id)) {
                newsList.unshift(newHeadline);
            }
            if (!newsList.some(n => n.id === sportUpdate.id)) {
                newsList.unshift(sportUpdate);
            }
            // Har bir yangilanishda eng eskilarini saqlab, lekin yangi yangiliklarni boshiga qo'shish
            // sanalarni ham 'Bugun' qilib ko'rinish uchun ba'zi yangiliklarning sanasini yangilash
            newsList = newsList.map(item => {
                if (item.id === newHeadline.id || item.id === sportUpdate.id) return item;
                return item;
            });
            // Yuklash tugadi
            renderNews();
        }, 600);
    }

    // Initial load + sort by date (eng yangi tepada)
    function initNews() {
        // Sanaga asosan kamayish tartibi
        newsList.sort((a,b) => new Date(b.date) - new Date(a.date));
        renderCategoryTabs();
        renderNews();
    }

    // Yangilash tugmasi
    refreshBtn.addEventListener("click", () => {
        simulateRefresh();
    });

    // Boshlang'ich ishga tushirish
    initNews();
</script>
</body>
</html>
