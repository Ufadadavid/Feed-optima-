<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Feed Optima — AI Precision Feed Formulation</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; }
    </style>
</head>
<body class="bg-slate-50 text-slate-800">

    <nav class="bg-white border-b border-slate-200 sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div class="flex items-center space-x-2">
                <span class="text-2xl font-bold text-emerald-600">Feed<span class="text-slate-900">Optima</span></span>
                <span class="bg-emerald-100 text-emerald-800 text-xs font-semibold px-2.5 py-0.5 rounded-full">AI Powered</span>
            </div>
            <div class="hidden md:flex space-x-8 text-sm font-medium text-slate-600">
                <a href="#demo" class="hover:text-emerald-600 transition">Try Generator</a>
                <a href="#how-it-works" class="hover:text-emerald-600 transition">How It Works</a>
                <a href="#impact" class="hover:text-emerald-600 transition">Impact</a>
            </div>
            <a href="#demo" class="bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold px-4 py-2 rounded-lg shadow-sm transition">Launch App</a>
        </div>
    </nav>

    <header class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 md:py-24 text-center">
        <span class="text-emerald-600 font-semibold text-sm tracking-wide uppercase">Precision Livestock Nutrition</span>
        <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 mt-2 mb-6 tracking-tight">
            Exact Feed Measurements.<br/><span class="text-emerald-600">Lower Costs. Maximum Yield.</span>
        </h1>
        <p class="max-w-2xl mx-auto text-lg text-slate-600 mb-8">
            Feed Optima leverages generative AI to formulate age-specific, nutrient-balanced animal feed recipes using your locally available ingredients.
        </p>
        <div class="flex justify-center gap-4">
            <a href="#demo" class="bg-emerald-600 hover:bg-emerald-700 text-white font-semibold px-6 py-3 rounded-xl shadow-md transition">Try Live Calculator</a>
            <a href="#pitch-deck" class="border border-slate-300 bg-white hover:bg-slate-50 text-slate-700 font-semibold px-6 py-3 rounded-xl transition">View Pitch Deck</a>
        </div>
    </header>

    <section id="demo" class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
        <div class="bg-white rounded-2xl shadow-xl border border-slate-200 overflow-hidden">
            <div class="bg-slate-900 px-6 py-4 text-white flex justify-between items-center">
                <h2 class="font-bold text-lg">Live Recipe Formulation Engine</h2>
                <span class="text-xs text-emerald-400 font-mono">Gemini-Engine v1.0</span>
            </div>
            
            <div class="p-6 md:p-8 grid md:grid-cols-2 gap-8">
                <div class="space-y-4">
                    <h3 class="text-md font-semibold text-slate-900 border-b pb-2">1. Flock & Growth Parameters</h3>
                    
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Livestock Type</label>
                        <select id="animalType" class="w-full bg-slate-50 border border-slate-300 rounded-lg p-2.5 text-sm focus:ring-emerald-500 focus:border-emerald-500">
                            <option value="broiler">Poultry — Broilers</option>
                            <option value="layer">Poultry — Layers</option>
                            <option value="swine">Swine / Pigs</option>
                        </select>
                    </div>

                    <div class="grid grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Age (Weeks)</label>
                            <input type="number" id="animalAge" value="4" min="1" max="52" class="w-full bg-slate-50 border border-slate-300 rounded-lg p-2.5 text-sm">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Flock Count</label>
                            <input type="number" id="animalCount" value="500" min="1" class="w-full bg-slate-50 border border-slate-300 rounded-lg p-2.5 text-sm">
                        </div>
                    </div>

                    <h3 class="text-md font-semibold text-slate-900 border-b pb-2 pt-2">2. Local Ingredients Available</h3>
                    <div class="space-y-2 text-xs text-slate-600">
                        <label class="flex items-center space-x-2">
                            <input type="checkbox" checked disabled class="rounded text-emerald-600">
                            <span>Yellow Maize / Cassava Peel (Energy)</span>
                        </label>
                        <label class="flex items-center space-x-2">
                            <input type="checkbox" checked disabled class="rounded text-emerald-600">
                            <span>Soybean Meal / Groundnut Cake (Protein)</span>
                        </label>
                        <label class="flex items-center space-x-2">
                            <input type="checkbox" checked disabled class="rounded text-emerald-600">
                            <span>Wheat Offal / Rice Bran (Fiber)</span>
                        </label>
                        <label class="flex items-center space-x-2">
                            <input type="checkbox" checked disabled class="rounded text-emerald-600">
                            <span>Bone Meal & Premix (Minerals)</span>
                        </label>
                    </div>

                    <button onclick="calculateFeed()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-semibold py-3 rounded-lg transition shadow">Generate Formulation</button>
                </div>

                <div class="bg-slate-50 rounded-xl p-6 border border-slate-200 flex flex-col justify-between">
                    <div>
                        <div class="flex justify-between items-center mb-4">
                            <h3 class="text-md font-bold text-slate-900">Recommended Daily Mix</h3>
                            <span id="growthStage" class="text-xs bg-emerald-100 text-emerald-800 font-bold px-2 py-1 rounded">Finisher Stage</span>
                        </div>

                        <div id="resultsList" class="space-y-3 text-sm">
                            </div>
                    </div>

                    <div class="mt-6 pt-4 border-t border-slate-200">
                        <div class="flex justify-between text-xs text-slate-500 mb-1">
                            <span>Estimated Daily Feed:</span>
                            <span id="totalWeight" class="font-bold text-slate-800">60 kg / day</span>
                        </div>
                        <div class="flex justify-between text-xs text-slate-500">
                            <span>Est. Target Crude Protein:</span>
                            <span id="proteinLevel" class="font-bold text-emerald-600">19.5%</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="how-it-works" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <h2 class="text-3xl font-bold text-center text-slate-900 mb-12">How Feed Optima Works</h2>
        
        <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
                <div class="w-10 h-10 bg-emerald-100 text-emerald-600 rounded-lg flex items-center justify-center font-bold mb-4">1</div>
                <h3 class="font-bold text-lg mb-2">Input Farm Profile</h3>
                <p class="text-sm text-slate-600">Select livestock type, exact age in weeks, total animal count, and raw materials you have on hand.</p>
            </div>
            
            <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
                <div class="w-10 h-10 bg-emerald-100 text-emerald-600 rounded-lg flex items-center justify-center font-bold mb-4">2</div>
                <h3 class="font-bold text-lg mb-2">AI Formulation Engine</h3>
                <p class="text-sm text-slate-600">Our model matches exact nutritional requirements for that specific age stage while minimizing total ingredient costs.</p>
            </div>

            <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
                <div class="w-10 h-10 bg-emerald-100 text-emerald-600 rounded-lg flex items-center justify-center font-bold mb-4">3</div>
                <h3 class="font-bold text-lg mb-2">Batch-Scale Instructions</h3>
                <p class="text-sm text-slate-600">Receive precise bag-and-kilogram mixing ratios delivered directly to your web dashboard or WhatsApp.</p>
            </div>
        </div>
    </section>

    <footer class="bg-slate-900 text-slate-400 py-8 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 text-center text-xs">
            <p>© 2026 Feed Optima. Built for the Google Africa Applied AI Lab Initiative.</p>
        </div>
    </footer>

    <script>
        function calculateFeed() {
            const age = parseInt(document.getElementById('animalAge').value) || 1;
            const count = parseInt(document.getElementById('animalCount').value) || 100;
            const type = document.getElementById('animalType').value;

            let stage = "Starter Stage";
            let dailyPerAnimal = 0.04; // kg
            let protein = "22.0%";
            let maizePct = 52, soyPct = 32, offalPct = 12, premixPct = 4;

            if (type === 'broiler') {
                if (age > 4) {
                    stage = "Finisher Stage";
                    dailyPerAnimal = 0.12;
                    protein = "19.0%";
                    maizePct = 60; soyPct = 26; offalPct = 10; premixPct = 4;
                }
            } else if (type === 'layer') {
                if (age > 18) {
                    stage = "Layer Production";
                    dailyPerAnimal = 0.11;
                    protein = "16.5%";
                    maizePct = 50; soyPct = 20; offalPct = 20; premixPct = 10;
                } else {
                    stage = "Grower Stage";
                    dailyPerAnimal = 0.06;
                    protein = "15.0%";
                    maizePct = 55; soyPct = 18; offalPct = 23; premixPct = 4;
                }
            }

            const totalDaily = (dailyPerAnimal * count).toFixed(1);
            
            document.getElementById('growthStage').innerText = stage;
            document.getElementById('totalWeight').innerText = `${totalDaily} kg / day`;
            document.getElementById('proteinLevel').innerText = protein;

            const maizeKg = ((totalDaily * maizePct) / 100).toFixed(1);
            const soyKg = ((totalDaily * soyPct) / 100).toFixed(1);
            const offalKg = ((totalDaily * offalPct) / 100).toFixed(1);
            const premixKg = ((totalDaily * premixPct) / 100).toFixed(1);

            document.getElementById('resultsList').innerHTML = `
                <div class="flex justify-between items-center bg-white p-2.5 rounded border border-slate-200">
                    <span class="font-medium text-slate-700">Maize / Grain Base (${maizePct}%)</span>
                    <span class="font-bold text-slate-900">${maizeKg} kg</span>
                </div>
                <div class="flex justify-between items-center bg-white p-2.5 rounded border border-slate-200">
                    <span class="font-medium text-slate-700">Soybean Meal (${soyPct}%)</span>
                    <span class="font-bold text-slate-900">${soyKg} kg</span>
                </div>
                <div class="flex justify-between items-center bg-white p-2.5 rounded border border-slate-200">
                    <span class="font-medium text-slate-700">Wheat Offal / Bran (${offalPct}%)</span>
                    <span class="font-bold text-slate-900">${offalKg} kg</span>
                </div>
                <div class="flex justify-between items-center bg-white p-2.5 rounded border border-slate-200">
                    <span class="font-medium text-slate-700">Bone Meal & Premixes (${premixPct}%)</span>
                    <span class="font-bold text-slate-900">${premixKg} kg</span>
                </div>
            `;
        }

        // Initialize on load
        calculateFeed();
    </script>
</body>
</html>
