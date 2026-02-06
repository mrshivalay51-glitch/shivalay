<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>जीवन का चुनाव: हिमांशु की कहानी</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Devanagari:wght@300;400;600;700&display=swap" rel="stylesheet">
    
    <!-- Chosen Palette: Warm Earth Tones (Grounded, Serious, yet Hopeful) -->
    <!-- Application Structure Plan: 
         1. Hero Section: Introduction to the character and the context of poverty.
         2. The Conflict (Chart): An interactive line chart comparing "Wealth", "Fear", and "Peace" over time based on the path chosen.
         3. The Timeline (Narrative): A step-by-step interactive timeline that details the story beats.
         4. The Outcome (Comparison): A bar chart comparing the metrics of a short-term criminal vs a long-term officer.
         5. Conclusion: The moral of the story.
         Why this structure? It allows the user to visualize the abstract concepts of "Peace" vs "Money" which is the core theme of the story.
    -->
    <!-- Visualization & Content Choices:
         - Line Chart: To show the fluctuation of emotions and wealth over time. Ideally suited for "Trends".
         - Bar Chart: For clear side-by-side comparison of the final outcome (Criminal vs Officer).
         - Timeline Cards: To break the text into digestible narrative chunks.
         - CONFIRMATION: NO SVG graphics used. NO Mermaid JS used.
    -->

    <style>
        body {
            font-family: 'Noto Sans Devanagari', sans-serif;
            background-color: #fdfbf7; /* Warm off-white */
            color: #4a4036; /* Dark brown text */
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 400px;
            }
        }
        .card-shadow {
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
            transition: transform 0.2s;
        }
        .card-shadow:hover {
            transform: translateY(-2px);
        }
        .active-tab {
            border-bottom: 2px solid #ea580c; /* Orange-600 */
            color: #ea580c;
            font-weight: 600;
        }
    </style>
</head>
<body class="antialiased">

    <!-- Navigation / Hero -->
    <header class="bg-white border-b border-orange-100 sticky top-0 z-50">
        <div class="max-w-6xl mx-auto px-4 py-4 flex justify-between items-center">
            <h1 class="text-2xl font-bold text-orange-700">जीवन का चुनाव</h1>
            <span class="text-sm bg-orange-100 text-orange-800 py-1 px-3 rounded-full">इंटरैक्टिव कहानी</span>
        </div>
    </header>

    <main class="max-w-6xl mx-auto px-4 py-8 space-y-12">

        <!-- Intro Section -->
        <section class="grid md:grid-cols-2 gap-8 items-center bg-white p-6 rounded-xl card-shadow">
            <div>
                <h2 class="text-3xl font-bold mb-4 text-gray-800">हिमांशु की दुनिया</h2>
                <p class="text-lg leading-relaxed mb-4">
                    हिमांशु एक छोटे से गाँव में रहता था। पिता मजदूर थे और माँ घरों में काम करती थीं।
                    हालात ऐसे थे कि कभी-कभी रात का खाना भी नसीब नहीं होता था।
                    गरीबी और अमीरी की चमक-धमक ने उसके मन में एक द्वंद्व पैदा कर दिया।
                </p>
                <div class="flex space-x-4 mt-6">
                    <div class="text-center p-3 bg-red-50 rounded-lg border border-red-100 w-1/3">
                        <div class="text-2xl font-bold text-red-600">उच्च</div>
                        <div class="text-xs text-gray-500 uppercase">तनाव (Stress)</div>
                    </div>
                    <div class="text-center p-3 bg-yellow-50 rounded-lg border border-yellow-100 w-1/3">
                        <div class="text-2xl font-bold text-yellow-600">शून्य</div>
                        <div class="text-xs text-gray-500 uppercase">बैंक बैलेंस</div>
                    </div>
                    <div class="text-center p-3 bg-green-50 rounded-lg border border-green-100 w-1/3">
                        <div class="text-2xl font-bold text-green-600">बहुत</div>
                        <div class="text-xs text-gray-500 uppercase">सपने</div>
                    </div>
                </div>
            </div>
            <div class="bg-orange-50 p-6 rounded-xl border border-orange-100">
                <h3 class="font-bold text-lg mb-2">मुख्य चुनौती</h3>
                <p class="italic text-gray-600 mb-4">"मैं भी किसी तरह अमीर बनूँगा… चाहे रास्ता सही हो या गलत।"</p>
                <p class="text-sm">हिमांशु के सामने दो रास्ते थे। इस डैशबोर्ड के जरिए हम देखेंगे कि उसके चुनावों ने उसके जीवन के <strong>धन (Money)</strong>, <strong>डर (Fear)</strong>, और <strong>सुकून (Peace)</strong> को कैसे प्रभावित किया।</p>
            </div>
        </section>

        <!-- Interactive Chart Section -->
        <section>
            <div class="mb-6">
                <h2 class="text-2xl font-bold text-gray-800">जीवन के उतार-चढ़ाव (The Life Graph)</h2>
                <p class="text-gray-600">नीचे दिए गए बटनों पर क्लिक करके देखें कि "गलत रास्ता" और "मेहनत का रास्ता" जीवन को कैसे बदलता है।</p>
            </div>

            <div class="bg-white p-6 rounded-xl card-shadow">
                <div class="flex justify-center space-x-4 mb-6">
                    <button id="btn-crime" class="px-6 py-2 rounded-full bg-gray-200 hover:bg-red-100 hover:text-red-700 transition font-medium focus:outline-none focus:ring-2 focus:ring-red-400">
                        🔴 गलत रास्ता (Short-term)
                    </button>
                    <button id="btn-success" class="px-6 py-2 rounded-full bg-green-600 text-white shadow-lg transform scale-105 font-medium focus:outline-none focus:ring-2 focus:ring-green-400">
                        🟢 मेहनत का रास्ता (Long-term)
                    </button>
                </div>

                <div class="chart-container">
                    <canvas id="lifeChart"></canvas>
                </div>
                <div id="chart-desc" class="mt-4 text-center text-sm font-medium text-gray-500 bg-gray-50 p-2 rounded">
                    वर्तमान दृश्य: कड़ी मेहनत और धैर्य का परिणाम।
                </div>
            </div>
        </section>

        <!-- Narrative Timeline -->
        <section>
            <h2 class="text-2xl font-bold text-gray-800 mb-6">कहानी का घटनाक्रम (Timeline)</h2>
            <div class="grid md:grid-cols-3 gap-6">
                <!-- Phase 1 -->
                <div class="bg-white p-5 rounded-xl border-l-4 border-red-500 card-shadow cursor-pointer hover:bg-red-50 transition group" onclick="highlightPhase(0)">
                    <div class="flex justify-between items-start mb-2">
                        <h3 class="font-bold text-lg">1. गलत शुरुआत</h3>
                        <span class="text-xl group-hover:scale-125 transition">⚠️</span>
                    </div>
                    <p class="text-sm text-gray-600">
                        गलत दोस्तों की संगत। पैसा जल्दी आया, मोबाइल और कपड़े बदले। लेकिन साथ में "डर" भी आया। नींद उड़ गई।
                    </p>
                </div>

                <!-- Phase 2 -->
                <div class="bg-white p-5 rounded-xl border-l-4 border-yellow-500 card-shadow cursor-pointer hover:bg-yellow-50 transition group" onclick="highlightPhase(1)">
                    <div class="flex justify-between items-start mb-2">
                        <h3 class="font-bold text-lg">2. सच का सामना</h3>
                        <span class="text-xl group-hover:scale-125 transition">🚔</span>
                    </div>
                    <p class="text-sm text-gray-600">
                        दोस्त पकड़े गए। पुलिस आई। हिमांशु बच गया, लेकिन उसे समझ आ गया कि "जेल" और "आजादी" में क्या फर्क है। वापसी का फैसला लिया।
                    </p>
                </div>

                <!-- Phase 3 -->
                <div class="bg-white p-5 rounded-xl border-l-4 border-green-500 card-shadow cursor-pointer hover:bg-green-50 transition group" onclick="highlightPhase(2)">
                    <div class="flex justify-between items-start mb-2">
                        <h3 class="font-bold text-lg">3. वापसी और जीत</h3>
                        <span class="text-xl group-hover:scale-125 transition">🏛️</span>
                    </div>
                    <p class="text-sm text-gray-600">
                        5 साल की कड़ी तपस्या। पढ़ाई और मजदूरी साथ-साथ। अंत में, एक बड़ा अफसर बनकर गाँव लौटा। इज्जत और पैसा, दोनों कमाए।
                    </p>
                </div>
            </div>
            
            <!-- Dynamic Details Box -->
            <div id="phase-details" class="mt-6 bg-blue-50 p-6 rounded-xl border border-blue-100 hidden">
                <h4 id="detail-title" class="font-bold text-xl text-blue-800 mb-2"></h4>
                <p id="detail-text" class="text-blue-900"></p>
            </div>
        </section>

        <!-- Final Comparison -->
        <section class="bg-white p-8 rounded-xl card-shadow">
            <h2 class="text-2xl font-bold text-gray-800 mb-6 text-center">परिणाम की तुलना: 5 साल बाद</h2>
            <div class="grid md:grid-cols-2 gap-8">
                
                <!-- Chart Col -->
                <div class="chart-container" style="height: 300px;">
                    <canvas id="comparisonChart"></canvas>
                </div>

                <!-- Text Col -->
                <div class="flex flex-col justify-center space-y-4">
                    <div class="p-4 bg-red-50 rounded-lg border border-red-100">
                        <h4 class="font-bold text-red-700">अगर गलत रास्ते पर रहता...</h4>
                        <ul class="text-sm text-red-800 list-disc list-inside mt-2 space-y-1">
                            <li>बहुत सारा "काला धन" (Black Money)</li>
                            <li>समाज में कोई इज्जत नहीं</li>
                            <li>हर पल पुलिस का डर</li>
                            <li>जेल जाने की संभावना</li>
                        </ul>
                    </div>
                    <div class="p-4 bg-green-50 rounded-lg border border-green-100">
                        <h4 class="font-bold text-green-700">अब (सिविल सर्विस अधिकारी)...</h4>
                        <ul class="text-sm text-green-800 list-disc list-inside mt-2 space-y-1">
                            <li>स्थिर और अच्छा वेतन</li>
                            <li>पूरे गाँव और परिवार में सम्मान</li>
                            <li>मन की शांति (सुकून)</li>
                            <li>दूसरों के लिए प्रेरणा</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- Footer / Moral -->
        <footer class="bg-gray-800 text-white p-8 rounded-xl text-center mt-12">
            <h3 class="text-xl font-bold mb-2">कहानी की सीख</h3>
            <p class="text-gray-300 italic max-w-2xl mx-auto">
                "शॉर्टकट से तुम 'जल्दी' पहुँच तो सकते हो, लेकिन 'ऊँचा' कभी नहीं उड़ सकते। सच्ची कामयाबी का रास्ता मेहनत की सीढ़ियों से ही होकर जाता है।"
            </p>
        </footer>

    </main>

    <script>
        // Data Structures
        const timelineLabels = ['शुरुआत (Poverty)', 'गलत राह (Crime)', 'डर (Fear)', 'बदलाव (Change)', 'संघर्ष (Struggle)', 'सफलता (Success)'];

        // Path A: Crime/Shortcut
        const dataCrime = {
            wealth: [10, 80, 90, 0, 10, 20], // Wealth spikes then crashes
            peace:  [60, 40, 10, 50, 60, 60], // Peace drops drastically
            fear:   [10, 50, 95, 20, 10, 10]  // Fear spikes
        };

        // Path B: Hard Work (Actual Story)
        const dataSuccess = {
            wealth: [10, 15, 20, 20, 40, 95], // Slow growth then high
            peace:  [60, 55, 30, 70, 80, 100], // Dips during fear, then high
            fear:   [10, 50, 95, 10, 5, 0]    // Spikes at incident, then drops to zero
        };

        // DOM Elements
        const btnCrime = document.getElementById('btn-crime');
        const btnSuccess = document.getElementById('btn-success');
        const chartDesc = document.getElementById('chart-desc');
        const phaseDetails = document.getElementById('phase-details');
        const detailTitle = document.getElementById('detail-title');
        const detailText = document.getElementById('detail-text');

        // --- Chart 1: Life Graph (Line) ---
        const ctxLife = document.getElementById('lifeChart').getContext('2d');
        const lifeChart = new Chart(ctxLife, {
            type: 'line',
            data: {
                labels: timelineLabels,
                datasets: [
                    {
                        label: 'धन (Wealth)',
                        data: dataSuccess.wealth,
                        borderColor: '#16a34a', // Green
                        backgroundColor: 'rgba(22, 163, 74, 0.1)',
                        borderWidth: 3,
                        tension: 0.4,
                        fill: true
                    },
                    {
                        label: 'मन का सुकून (Peace)',
                        data: dataSuccess.peace,
                        borderColor: '#3b82f6', // Blue
                        borderWidth: 2,
                        borderDash: [5, 5],
                        tension: 0.4,
                        fill: false
                    },
                    {
                        label: 'डर (Fear)',
                        data: dataSuccess.fear,
                        borderColor: '#dc2626', // Red
                        borderWidth: 2,
                        tension: 0.4,
                        fill: false
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: { position: 'top' },
                    tooltip: {
                        mode: 'index',
                        intersect: false,
                        callbacks: {
                            label: function(context) {
                                return context.dataset.label + ': ' + context.raw + '%';
                            }
                        }
                    }
                },
                scales: {
                    y: {
                        beginAtZero: true,
                        max: 100,
                        title: { display: true, text: 'स्तर (Level)' }
                    }
                }
            }
        });

        // --- Interaction Logic for Graph ---
        function updateChart(mode) {
            if (mode === 'crime') {
                lifeChart.data.datasets[0].data = dataCrime.wealth;
                lifeChart.data.datasets[1].data = dataCrime.peace;
                lifeChart.data.datasets[2].data = dataCrime.fear;
                
                // Style buttons
                btnCrime.classList.remove('bg-gray-200', 'text-gray-700');
                btnCrime.classList.add('bg-red-600', 'text-white', 'shadow-lg', 'scale-105');
                btnSuccess.classList.add('bg-gray-200', 'text-gray-700');
                btnSuccess.classList.remove('bg-green-600', 'text-white', 'shadow-lg', 'scale-105');
                
                chartDesc.innerText = "दृश्य: गलत रास्ता। पैसा जल्दी आया, लेकिन डर बहुत बढ़ गया और अंत में सब खत्म हो गया।";
            } else {
                lifeChart.data.datasets[0].data = dataSuccess.wealth;
                lifeChart.data.datasets[1].data = dataSuccess.peace;
                lifeChart.data.datasets[2].data = dataSuccess.fear;

                // Style buttons
                btnSuccess.classList.remove('bg-gray-200', 'text-gray-700');
                btnSuccess.classList.add('bg-green-600', 'text-white', 'shadow-lg', 'scale-105');
                btnCrime.classList.add('bg-gray-200', 'text-gray-700');
                btnCrime.classList.remove('bg-red-600', 'text-white', 'shadow-lg', 'scale-105');

                chartDesc.innerText = "दृश्य: सही रास्ता। शुरुआत धीमी थी, संघर्ष था, लेकिन अंत में सब कुछ मिला।";
            }
            lifeChart.update();
        }

        btnCrime.addEventListener('click', () => updateChart('crime'));
        btnSuccess.addEventListener('click', () => updateChart('success'));

        // --- Timeline Interaction ---
        const phaseContent = [
            {
                title: "1. गलत शुरुआत का आकर्षण",
                text: "हिमांशु ने देखा कि अमीर लड़के बड़ी गाड़ियों में घूमते हैं। उसने सोचा, 'मैं भी अमीर बनूँगा, चाहे रास्ता कैसा भी हो।' उसने पढ़ाई छोड़कर जल्दी पैसे कमाने के लिए गलत काम शुरू किए।"
            },
            {
                title: "2. डर और पुलिस",
                text: "पैसे आए, लेकिन साथ में डर भी। एक दिन उसके दोस्त पकड़े गए। पुलिस घर तक आ गई। उस दिन हिमांशु की रूह काँप गई। उसने अपनी माँ की आँखों में देखा और तय किया कि वो यह रास्ता छोड़ देगा।"
            },
            {
                title: "3. सच्ची जीत",
                text: "हिमांशु ने पुराने दोस्तों को ब्लॉक किया। दिन में पढ़ाई की और रात में मजदूरी। 5 साल बाद, वह एक सरकारी अफसर (Civil Servant) बनकर लौटा। उसने साबित कर दिया कि मेहनत का फल मीठा होता है।"
            }
        ];

        function highlightPhase(index) {
            phaseDetails.classList.remove('hidden');
            detailTitle.innerText = phaseContent[index].title;
            detailText.innerText = phaseContent[index].text;
            
            // Scroll to details gently
            phaseDetails.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
        }

        // --- Chart 2: Comparison (Bar) ---
        const ctxComp = document.getElementById('comparisonChart').getContext('2d');
        new Chart(ctxComp, {
            type: 'bar',
            data: {
                labels: ['धन (Wealth)', 'सम्मान (Respect)', 'मन की शांति (Peace)'],
                datasets: [
                    {
                        label: 'गलत रास्ता (Crime)',
                        data: [60, 10, 5],
                        backgroundColor: '#fca5a5' // Light Red
                    },
                    {
                        label: 'सही रास्ता (Officer)',
                        data: [90, 100, 95],
                        backgroundColor: '#86efac' // Light Green
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: { position: 'bottom' }
                },
                scales: {
                    y: { beginAtZero: true, max: 100 }
                }
            }
        });

    </script>
</body>
</html>
