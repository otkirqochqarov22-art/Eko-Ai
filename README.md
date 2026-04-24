# Eko-Ai
Ekologiya va atrof muhitni muhofaza qilish masalalariga bag'ishlangan maxsus veb- sayt
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Namangan EcoSphere | MVP</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;700;800&display=swap');
        body { font-family: 'Plus Jakarta Sans', sans-serif; background: #f8fafc; color: #1e293b; }
        #map { height: 500px; border-radius: 2rem; z-index: 10; shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1); }
        .feature-card { transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1); }
        .feature-card:hover { transform: translateY(-5px); box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1); }
        .glass-nav { background: rgba(255, 255, 255, 0.8); backdrop-filter: blur(12px); }
    </style>
</head>
<body class="bg-slate-50">

    <nav class="sticky top-0 z-50 glass-nav border-b border-slate-200 px-6 py-4">
        <div class="max-w-7xl mx-auto flex justify-between items-center">
            <div class="flex items-center gap-3">
                <div class="bg-emerald-600 p-2 rounded-xl text-white">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 002 2h.5A2.5 2.5 0 0018 9.5V5a2 2 0 00-2-2h-1.065" />
                    </svg>
                </div>
                <h1 class="text-xl font-extrabold text-slate-900">EcoSphere <span class="text-emerald-600">Namangan</span></h1>
            </div>
            <div class="flex items-center gap-4">
                <button onclick="getLocation()" class="bg-slate-900 text-white px-5 py-2.5 rounded-full text-sm font-bold hover:bg-slate-800 transition shadow-lg shadow-slate-200">
                    📍 Моя локация
                </button>
            </div>
        </div>
    </nav>

    <main class="max-w-7xl mx-auto p-6 space-y-8">
        
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
            
            <div class="lg:col-span-8 space-y-6">
                <div class="bg-white p-4 rounded-[2.5rem] shadow-sm border border-slate-100">
                    <div id="map"></div>
                </div>
                
                <div class="bg-emerald-900 text-white p-8 rounded-[2.5rem] relative overflow-hidden shadow-2xl">
                    <div class="relative z-10">
                        <h2 class="text-2xl font-bold mb-2">SafeRoute AI 🧭</h2>
                        <p class="text-emerald-200 mb-6">Проложите маршрут через парки и чистые зоны города.</p>
                        <div class="flex flex-wrap gap-4">
                            <input type="text" placeholder="Откуда" class="bg-emerald-800 border-none rounded-xl px-4 py-3 text-sm focus:ring-2 focus:ring-emerald-400 outline-none flex-1 min-w-[200px]">
                            <input type="text" placeholder="Куда" class="bg-emerald-800 border-none rounded-xl px-4 py-3 text-sm focus:ring-2 focus:ring-emerald-400 outline-none flex-1 min-w-[200px]">
                            <button onclick="alert('Маршрут перестроен: в обход ул. Амира Темура (+4 мин), воздух чище на 30%')" class="bg-emerald-400 text-emerald-950 font-bold px-8 py-3 rounded-xl hover:bg-white transition-colors">
                                Построить
                            </button>
                        </div>
                    </div>
                </div>
            </div>

            <div class="lg:col-span-4 space-y-6">
                
                <div class="bg-white p-6 rounded-[2.5rem] shadow-sm border border-slate-100 feature-card">
                    <h3 class="font-bold text-lg mb-4 flex items-center gap-2">
                        <span class="text-blue-500 text-2xl">☁️</span> Прогноз на 3 часа
                    </h3>
                    <div class="space-y-4">
                        <div class="flex justify-between items-center">
                            <span class="text-sm text-slate-500">18:00</span>
                            <div class="h-2 flex-1 mx-4 bg-slate-100 rounded-full overflow-hidden">
                                <div class="w-[40%] h-full bg-emerald-500"></div>
                            </div>
                            <span class="text-xs font-bold text-emerald-600">Оптимально</span>
                        </div>
                        <div class="flex justify-between items-center text-slate-400">
                            <span class="text-sm">21:00</span>
                            <div class="h-2 flex-1 mx-4 bg-slate-100 rounded-full overflow-hidden">
                                <div class="w-[85%] h-full bg-red-400"></div>
                            </div>
                            <span class="text-xs font-bold text-red-400">Пылевая буря</span>
                        </div>
                    </div>
                </div>

                <div class="bg-white p-6 rounded-[2.5rem] shadow-sm border border-slate-100 feature-card">
                    <h3 class="font-bold text-lg mb-4">🫁 Анализ легких</h3>
                    <div class="space-y-4">
                        <input type="number" id="walk-time" placeholder="Минут ходьбы" class="w-full bg-slate-50 border-none rounded-xl p-4 text-sm focus:ring-2 focus:ring-emerald-500">
                        <button onclick="calculateBreath()" class="w-full bg-slate-900 text-white font-bold py-4 rounded-xl hover:bg-emerald-600 transition-all active:scale-95">
                            Узнать нагрузку
                        </button>
                        <div id="breath-result" class="hidden text-center p-4 bg-emerald-50 rounded-2xl border border-emerald-100 text-emerald-900 text-sm italic">
                        </div>
                    </div>
                </div>

                <div class="bg-white p-6 rounded-[2.5rem] shadow-sm border border-slate-100 feature-card">
                    <h3 class="font-bold text-lg mb-2">🌿 Посади дерево</h3>
                    <p class="text-xs text-slate-400 mb-4">Какое дерево лучше очистит ваш район?</p>
                    <div class="p-3 bg-blue-50 text-blue-700 rounded-xl text-xs font-medium">
                        Для центра Намангана рекомендуем: <b>Белую Акацию</b> (лучше всего поглощает CO2 и пыль).
                    </div>
                </div>

            </div>
        </div>

        <div class="bg-white p-8 rounded-[2.5rem] shadow-sm border border-slate-100">
            <h3 class="text-xl font-bold mb-6 flex items-center gap-2 text-slate-900">
                🏆 Эко-рейтинг районов
            </h3>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 text-center">
                <div class="p-4 bg-emerald-50 rounded-3xl border border-emerald-100">
                    <p class="text-xs uppercase font-bold text-emerald-600 mb-1">Самый чистый</p>
                    <p class="text-lg font-black">Давлатабад</p>
                </div>
                <div class="p-4 bg-slate-50 rounded-3xl border border-slate-200">
                    <p class="text-xs uppercase font-bold text-slate-500 mb-1">Наблюдение</p>
                    <p class="text-lg font-black">Уйчи</p>
                </div>
                <div class="p-4 bg-red-50 rounded-3xl border border-red-100">
                    <p class="text-xs uppercase font-bold text-red-600 mb-1">Внимание</p>
                    <p class="text-lg font-black">Центральный Рынок</p>
                </div>
            </div>
        </div>

    </main>

    <script>
        // Инициализация карты
        const map = L.map('map', { zoomControl: false }).setView([41.0001, 71.6726], 13);
        L.tileLayer('https://{s}.tile.openstreetmap.fr/hot/{z}/{x}/{y}.png').addTo(map);
        L.control.zoom({ position: 'bottomright' }).addTo(map);

        // Функция геолокации
        function getLocation() {
            if (navigator.geolocation) {
                navigator.geolocation.getCurrentPosition((pos) => {
                    const { latitude, longitude } = pos.coords;
                    map.setView([latitude, longitude], 15);
                    L.marker([latitude, longitude]).addTo(map).bindPopup("Вы здесь!").openPopup();
                }, () => alert("Доступ к локации запрещен"));
            }
        }

        // Логика калькулятора 2.0
        function calculateBreath() {
            const time = document.getElementById('walk-time').value;
            if(!time) return;
            const liters = time * 7.5;
            const resultBox = document.getElementById('breath-result');
            resultBox.classList.remove('hidden');
            resultBox.innerHTML = `Вы вдохнули <b>${liters} литров</b> воздуха. <br> Рекомендация: Пейте больше воды для детоксикации слизистой.`;
        }

        // Рандомные точки загрязнения
        const points = [
            [41.005, 71.670, "#ef4444"],
            [40.998, 71.685, "#f59e0b"],
            [41.015, 71.650, "#10b981"]
        ];
        points.forEach(p => {
            L.circle([p[0], p[1]], { color: p[2], fillColor: p[2], fillOpacity: 0.5, radius: 600 }).addTo(map);
        });
    </script>
</body>
</html>
