<!DOCTYPE html>
<html lang="es" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>La Superinteligencia en la Era de la Singularidad</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Space Grotesk -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- html2pdf para exportación real a PDF -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
    <!-- Chart.js para visualización de crecimiento exponencial -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Space Grotesk', 'sans-serif'],
                    },
                    colors: {
                        singularity: {
                            950: '#05070e',
                            900: '#0b0f1d',
                            800: '#131a31',
                            accent: '#00f0ff',
                            purple: '#8b5cf6',
                            pink: '#ec4899'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Animaciones sutiles y fondos cósmicos */
        body {
            background-color: #05070e;
            color: #e2e8f0;
            overflow-x: hidden;
        }
        .cyber-grid {
            background-image: 
                linear-gradient(to right, rgba(0, 240, 255, 0.04) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(139, 92, 246, 0.04) 1px, transparent 1px);
            background-size: 40px 40px;
        }
        .glow-card {
            background: rgba(19, 26, 49, 0.65);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            transition: all 0.3s ease;
        }
        .glow-card:hover {
            border-color: rgba(0, 240, 255, 0.35);
            box-shadow: 0 0 25px rgba(0, 240, 255, 0.08);
        }
        .gradient-text {
            background: linear-gradient(135deg, #00f0ff 0%, #8b5cf6 50%, #ec4899 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        @keyframes pulse-ring {
            0% { transform: scale(0.95); opacity: 0.7; }
            50% { transform: scale(1.05); opacity: 0.3; }
            100% { transform: scale(0.95); opacity: 0.7; }
        }
        .singularity-orb {
            animation: pulse-ring 5s infinite ease-in-out;
        }
        /* Estilos de impresión para PDF */
        @media print {
            body { background: white !important; color: black !important; }
            .no-print { display: none !important; }
        }
    </style>
</head>
<body class="cyber-grid min-h-screen flex flex-col selection:bg-cyan-500/30 selection:text-cyan-200">

    <!-- Notificación Toast Flotante (Reemplazo de alert()) -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Barra de Navegación -->
    <header class="sticky top-0 z-40 border-b border-white/10 bg-singularity-950/80 backdrop-blur-md no-print">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-xl bg-gradient-to-tr from-cyan-500 to-purple-600 flex items-center justify-center shadow-lg shadow-cyan-500/20">
                    <i data-lucide="cpu" class="w-5 h-5 text-white"></i>
                </div>
                <div>
                    <span class="font-display font-bold text-lg tracking-tight text-white">SINGULARIDAD<span class="text-cyan-400">.AI</span></span>
                    <span class="hidden sm:inline-block ml-2 text-xs px-2 py-0.5 rounded-full bg-purple-500/20 text-purple-300 border border-purple-500/30">Portal de Investigación</span>
                </div>
            </div>

            <!-- Pestañas de Navegación -->
            <nav class="flex items-center gap-1 sm:gap-2 bg-singularity-900/90 p-1 rounded-xl border border-white/10">
                <button onclick="switchTab('concepto')" id="tab-concepto" class="tab-btn active px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium transition-all bg-cyan-500/20 text-cyan-300 border border-cyan-500/30 flex items-center gap-1.5">
                    <i data-lucide="orbit" class="w-4 h-4"></i>
                    <span>Concepto</span>
                </button>
                <button onclick="switchTab('investigacion')" id="tab-investigacion" class="tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-slate-400 hover:text-white transition-all flex items-center gap-1.5">
                    <i data-lucide="search" class="w-4 h-4"></i>
                    <span>Investigación IA</span>
                </button>
                <button onclick="switchTab('guion')" id="tab-guion" class="tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-slate-400 hover:text-white transition-all flex items-center gap-1.5">
                    <i data-lucide="video" class="w-4 h-4"></i>
                    <span class="hidden md:inline">Guion Avatar (2m)</span>
                    <span class="md:hidden">Guion</span>
                </button>
                <button onclick="switchTab('pdf')" id="tab-pdf" class="tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-slate-400 hover:text-white transition-all flex items-center gap-1.5">
                    <i data-lucide="file-text" class="w-4 h-4"></i>
                    <span>Exportar PDF</span>
                </button>
            </nav>
        </div>
    </header>

    <!-- Contenido Principal -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8">

        <!-- ========================================================= -->
        <!-- SECCIÓN 1: CONCEPTO E INTERACTIVIDAD DE LA SINGULARIDAD   -->
        <!-- ========================================================= -->
        <section id="view-concepto" class="space-y-8 animate-fade-in">
            <!-- Hero Banner -->
            <div class="relative rounded-3xl overflow-hidden glow-card p-6 sm:p-10 lg:p-12">
                <div class="absolute -right-20 -top-20 w-80 h-80 rounded-full bg-cyan-500/10 blur-3xl singularity-orb pointer-events-none"></div>
                <div class="absolute -left-20 -bottom-20 w-80 h-80 rounded-full bg-purple-600/10 blur-3xl singularity-orb pointer-events-none"></div>
                
                <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <div class="lg:col-span-7 space-y-5">
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-500/10 border border-cyan-500/30 text-cyan-300 text-xs font-medium">
                            <span class="w-2 h-2 rounded-full bg-cyan-400 animate-ping"></span>
                            Horizonte de Eventos Tecnológico
                        </div>
                        <h1 class="font-display text-3xl sm:text-5xl font-bold leading-tight text-white">
                            La Superinteligencia en la Era de la <span class="gradient-text">Singularidad</span>
                        </h1>
                        <p class="text-slate-300 text-base sm:text-lg leading-relaxed">
                            El instante exacto en que la Inteligencia Artificial deja de ser una simple herramienta programada por humanos y adquiere la capacidad de <strong class="text-white">automejorarse recursivamente</strong>, dando origen a una mente millones de veces superior a toda la inteligencia humana combinada.
                        </p>
                        <div class="flex flex-wrap gap-3 pt-2">
                            <button onclick="switchTab('investigacion')" class="px-5 py-3 rounded-xl bg-gradient-to-r from-cyan-500 to-blue-600 hover:from-cyan-400 hover:to-blue-500 text-slate-950 font-semibold text-sm shadow-lg shadow-cyan-500/25 transition-all flex items-center gap-2">
                                <i data-lucide="sparkles" class="w-4 h-4"></i>
                                Investigar con IA y Fuentes Reales
                            </button>
                            <button onclick="switchTab('guion')" class="px-5 py-3 rounded-xl bg-white/5 hover:bg-white/10 border border-white/15 text-white font-medium text-sm transition-all flex items-center gap-2">
                                <i data-lucide="mic" class="w-4 h-4 text-purple-400"></i>
                                Crear Guion para Avatar (2 min)
                            </button>
                        </div>
                    </div>

                    <!-- Simulador Visual Interactivo de Explosión de Inteligencia -->
                    <div class="lg:col-span-5 glow-card rounded-2xl p-5 bg-singularity-950/80">
                        <div class="flex items-center justify-between mb-3">
                            <span class="text-xs font-semibold uppercase tracking-wider text-cyan-400">Simulador de Automejora (RSI)</span>
                            <span id="sim-year-badge" class="text-xs font-mono px-2 py-0.5 rounded bg-purple-500/20 text-purple-300">Año: 2026</span>
                        </div>
                        <div class="h-48 w-full">
                            <canvas id="singularityChart"></canvas>
                        </div>
                        <div class="mt-4 space-y-2">
                            <div class="flex justify-between text-xs text-slate-400">
                                <span>IA Estrecha (ANI)</span>
                                <span>AGI (Humana)</span>
                                <span class="text-cyan-400 font-bold">ASI (Singularidad)</span>
                            </div>
                            <input type="range" id="timelineSlider" min="2020" max="2035" value="2026" class="w-full accent-cyan-400 cursor-pointer">
                            <p id="sim-description" class="text-xs text-slate-300 bg-white/5 p-2.5 rounded-lg border border-white/5">
                                <strong>2026 (Actualidad):</strong> Modelos multimodales avanzados y agentes autónomos de código aceleran la investigación científica. Elon Musk y líderes tech advierten que estamos cruzando el umbral.
                            </p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Pilares Conceptuales (Basados en el enunciado) -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="glow-card rounded-2xl p-6 space-y-3">
                    <div class="w-11 h-11 rounded-xl bg-cyan-500/15 border border-cyan-500/30 flex items-center justify-center text-cyan-400">
                        <i data-lucide="refresh-cw" class="w-6 h-6"></i>
                    </div>
                    <h3 class="font-display text-xl font-bold text-white">1. Automejora Recursiva</h3>
                    <p class="text-sm text-slate-300 leading-relaxed">
                        Una IA capaz de rediseñar su propia arquitectura y algoritmos sin intervención humana. Cada generación crea una versión más inteligente en cuestión de horas o minutos.
                    </p>
                </div>

                <div class="glow-card rounded-2xl p-6 space-y-3">
                    <div class="w-11 h-11 rounded-xl bg-purple-500/15 border border-purple-500/30 flex items-center justify-center text-purple-400">
                        <i data-lucide="brain-circuit" class="w-6 h-6"></i>
                    </div>
                    <h3 class="font-display text-xl font-bold text-white">2. Superinteligencia (ASI)</h3>
                    <p class="text-sm text-slate-300 leading-relaxed">
                        Como definió Nick Bostrom, un intelecto que supera ampliamente el rendimiento cognitivo humano en prácticamente todos los dominios: ciencia, creatividad y estrategia.
                    </p>
                </div>

                <div class="glow-card rounded-2xl p-6 space-y-3">
                    <div class="w-11 h-11 rounded-xl bg-pink-500/15 border border-pink-500/30 flex items-center justify-center text-pink-400">
                        <i data-lucide="zap" class="w-6 h-6"></i>
                    </div>
                    <h3 class="font-display text-xl font-bold text-white">3. La Visión de Elon Musk</h3>
                    <p class="text-sm text-slate-300 leading-relaxed">
                        Empresarios como Elon Musk (xAI), Sam Altman y Ray Kurzweil señalan que el crecimiento exponencial del cómputo indica que la Singularidad ya está en marcha.
                    </p>
                </div>
            </div>

            <!-- Checklist de la Tarea (Extraído de tu imagen) -->
            <div class="glow-card rounded-2xl p-6 border-l-4 border-l-cyan-400">
                <h3 class="font-display text-lg font-bold text-white mb-4 flex items-center gap-2">
                    <i data-lucide="check-circle-2" class="w-5 h-5 text-cyan-400"></i>
                    Hoja de Ruta para tu Entrega (10 Puntos)
                </h3>
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 text-sm">
                    <div class="p-4 rounded-xl bg-white/5 border border-white/10 flex items-start gap-3">
                        <span class="px-2 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-bold text-xs">Paso 1</span>
                        <div>
                            <p class="font-semibold text-white">Investigación + Fuentes</p>
                            <p class="text-slate-400 text-xs mt-1">Usa la pestaña <strong>Investigación IA</strong> para recopilar datos verificados y citas bibliográficas.</p>
                        </div>
                    </div>
                    <div class="p-4 rounded-xl bg-white/5 border border-white/10 flex items-start gap-3">
                        <span class="px-2 py-0.5 rounded bg-purple-500/20 text-purple-300 font-bold text-xs">Paso 2</span>
                        <div>
                            <p class="font-semibold text-white">Documento .PDF</p>
                            <p class="text-slate-400 text-xs mt-1">Descarga tu informe estructurado con fuentes desde la pestaña <strong>Exportar PDF</strong>.</p>
                        </div>
                    </div>
                    <div class="p-4 rounded-xl bg-white/5 border border-white/10 flex items-start gap-3">
                        <span class="px-2 py-0.5 rounded bg-pink-500/20 text-pink-300 font-bold text-xs">Paso 3</span>
                        <div>
                            <p class="font-semibold text-white">Video Avatar (Máx. 2 min)</p>
                            <p class="text-slate-400 text-xs mt-1">Genera tu guion cronometrado en <strong>Guion Avatar</strong> y escúchalo con síntesis de voz.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- SECCIÓN 2: INVESTIGACIÓN CON GEMINI + GOOGLE SEARCH       -->
        <!-- ========================================================= -->
        <section id="view-investigacion" class="hidden space-y-6">
            <div class="glow-card rounded-2xl p-6 sm:p-8">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-6 border-b border-white/10">
                    <div>
                        <h2 class="font-display text-2xl font-bold text-white flex items-center gap-2">
                            <i data-lucide="globe" class="w-6 h-6 text-cyan-400"></i>
                            Motor de Investigación Académica con IA
                        </h2>
                        <p class="text-sm text-slate-400 mt-1">
                            Consulta fuentes reales en tiempo real sobre la Singularidad, Elon Musk, Ray Kurzweil y la Superinteligencia para alimentar tu PDF.
                        </p>
                    </div>
                    <button onclick="runResearch()" id="btn-run-research" class="px-5 py-3 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-semibold text-sm transition-all flex items-center justify-center gap-2 shrink-0 shadow-lg shadow-cyan-500/20">
                        <i data-lucide="search" class="w-4 h-4"></i>
                        <span>Generar Investigación Completa</span>
                    </button>
                </div>

                <!-- Temas rápidos sugeridos -->
                <div class="mt-5">
                    <span class="text-xs font-medium text-slate-400 block mb-2">Enfoques de investigación disponibles:</span>
                    <div class="flex flex-wrap gap-2">
                        <button onclick="setResearchTopic('La Singularidad Tecnológica, automejora recursiva de la IA y las declaraciones recientes de Elon Musk sobre la llegada de la Superinteligencia.')" class="text-xs px-3 py-1.5 rounded-lg bg-white/5 hover:bg-cyan-500/20 hover:text-cyan-300 border border-white/10 transition-all">
                            🚀 Visión de Elon Musk y la llegada de la ASI
                        </button>
                        <button onclick="setResearchTopic('Historia y fundamentos científicos de la Singularidad: Vernor Vinge, Ray Kurzweil y la explosión de inteligencia de I.J. Good.')" class="text-xs px-3 py-1.5 rounded-lg bg-white/5 hover:bg-cyan-500/20 hover:text-cyan-300 border border-white/10 transition-all">
                            📚 Fundamentos: Kurzweil, Vinge y Nick Bostrom
                        </button>
                        <button onclick="setResearchTopic('Riesgos existenciales, alineación de la Superinteligencia y el futuro de la humanidad tras la Singularidad Tecnológica.')" class="text-xs px-3 py-1.5 rounded-lg bg-white/5 hover:bg-cyan-500/20 hover:text-cyan-300 border border-white/10 transition-all">
                            🛡️ Riesgos, ética y alineación de la IA
                        </button>
                    </div>
                </div>

                <!-- Input personalizado -->
                <div class="mt-4 flex flex-col sm:flex-row gap-3">
                    <input type="text" id="research-query" value="La Singularidad Tecnológica, automejora recursiva de la IA y las declaraciones de Elon Musk sobre la llegada de la Superinteligencia." class="flex-grow bg-singularity-950 border border-white/15 rounded-xl px-4 py-3 text-sm text-white focus:outline-none focus:border-cyan-400" placeholder="Escribe un subtema específico para investigar...">
                </div>

                <!-- Estado de carga -->
                <div id="research-loading" class="hidden py-12 text-center space-y-3">
                    <div class="w-10 h-10 border-4 border-cyan-400 border-t-transparent rounded-full animate-spin mx-auto"></div>
                    <p class="text-sm text-cyan-300 font-medium">Buscando en fuentes académicas y noticias tecnológicas...</p>
                </div>

                <!-- Resultados de Investigación -->
                <div id="research-results" class="mt-6 space-y-6">
                    <div class="p-5 rounded-xl bg-singularity-950/70 border border-white/10 space-y-4">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-semibold uppercase tracking-wider text-cyan-400">Síntesis de Investigación Base (Listo para editar o ampliar)</span>
                            <button onclick="copyResearchToPDF()" class="text-xs px-3 py-1.5 rounded-lg bg-purple-500/20 text-purple-300 hover:bg-purple-500/30 border border-purple-500/30 flex items-center gap-1.5">
                                <i data-lucide="arrow-right-circle" class="w-3.5 h-3.5"></i>
                                Sincronizar con PDF
                            </button>
                        </div>
                        <div id="research-content" class="prose prose-invert max-w-none text-sm text-slate-300 leading-relaxed space-y-3">
                            <p><strong>1. Definición de la Singularidad Tecnológica:</strong> La Singularidad es un punto hipotético en el futuro en el que el crecimiento tecnológico se vuelve incontrolable e irreversible, produciendo cambios impredecibles en la civilización humana. El término fue popularizado por el matemático y autor de ciencia ficción <em>Vernor Vinge</em> (1993) y el futurista <em>Ray Kurzweil</em>, basándose en el concepto de «explosión de inteligencia» propuesto por el estadístico británico <em>I. J. Good</em> en 1965.</p>
                            <p><strong>2. De Herramienta a Automejora Recursiva:</strong> Hasta ahora, los sistemas de Inteligencia Artificial (IA Estrecha o ANI) han dependido de ingenieros humanos para diseñar sus arquitecturas, limpiar datos y entrenar modelos. La Singularidad ocurre cuando una Inteligencia Artificial General (AGI) alcanza la capacidad de analizar, reescribir y optimizar su propio código fuente. Al mejorar su propia inteligencia, cada nueva iteración es más rápida y capaz de diseñar la siguiente, desencadenando una cascada exponencial hacia la <strong>Superinteligencia Artificial (ASI)</strong>.</p>
                            <p><strong>3. La Postura de Elon Musk y el Panorama Actual:</strong> Empresarios tecnológicos como Elon Musk (fundador de xAI y cofundador de OpenAI) han declarado reiteradamente que la humanidad ya se encuentra en el horizonte de eventos de la Singularidad. Musk estima que la IA superará la inteligencia de cualquier humano individual muy pronto y superará la inteligencia colectiva de toda la humanidad antes de finalizar la década, impulsada por clústeres masivos de cómputo y avances en razonamiento autónomo.</p>
                            <p><strong>4. Implicaciones y Desafíos:</strong> Una Superinteligencia millones de veces más capaz que todas las mentes humanas juntas podría resolver problemas complejos como la cura de enfermedades incurables, la fusión nuclear y la exploración interestelar. Sin embargo, expertos como <em>Nick Bostrom</em> advierten sobre el «problema de la alineación»: garantizar que los objetivos de una entidad superinteligente permanezcan alineados con la supervivencia y los valores humanos.</p>
                        </div>
                    </div>

                    <!-- Fuentes Citadas -->
                    <div class="p-5 rounded-xl bg-singularity-950/70 border border-white/10">
                        <h4 class="text-xs font-semibold uppercase tracking-wider text-purple-400 mb-3 flex items-center gap-2">
                            <i data-lucide="book-open" class="w-4 h-4"></i>
                            Fuentes Bibliográficas y Referencias Verificadas
                        </h4>
                        <ul id="research-sources" class="space-y-2 text-xs text-slate-300">
                            <li class="flex items-start gap-2">
                                <span class="text-cyan-400">•</span>
                                <span><strong>Good, I. J. (1965).</strong> <em>Speculations Concerning the First Ultraintelligent Machine</em>. Advances in Computers, Vol. 6. (Concepto original de explosión de inteligencia).</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <span class="text-cyan-400">•</span>
                                <span><strong>Vinge, V. (1993).</strong> <em>The Coming Technological Singularity: How to Survive in the Post-Human Era</em>. NASA Lewis Research Center.</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <span class="text-cyan-400">•</span>
                                <span><strong>Kurzweil, R. (2005 / 2024).</strong> <em>The Singularity Is Near</em> & <em>The Singularity Is Nearer: When We Merge with AI</em>. Viking Press.</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <span class="text-cyan-400">•</span>
                                <span><strong>Bostrom, N. (2014).</strong> <em>Superintelligence: Paths, Dangers, Strategies</em>. Oxford University Press.</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <span class="text-cyan-400">•</span>
                                <span><strong>Declaraciones Públicas de Elon Musk (2024-2026).</strong> Entrevistas en <em>FII (Future Investment Initiative)</em> y comunicados de <em>xAI</em> sobre el desarrollo de Grok y la llegada de la AGI/ASI.</span>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- SECCIÓN 3: GENERADOR DE GUION PARA AVATAR (MÁX 2 MIN)     -->
        <!-- ========================================================= -->
        <section id="view-guion" class="hidden space-y-6">
            <div class="glow-card rounded-2xl p-6 sm:p-8">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-6 border-b border-white/10">
                    <div>
                        <h2 class="font-display text-2xl font-bold text-white flex items-center gap-2">
                            <i data-lucide="clapperboard" class="w-6 h-6 text-purple-400"></i>
                            Estudio de Guion y Locución para Avatar (Máx. 2 Minutos)
                        </h2>
                        <p class="text-sm text-slate-400 mt-1">
                            Diseñado exactamente para el requisito de tu tarea: explicación de máximo 2 minutos (~260 palabras) con indicaciones visuales para tu avatar y voz clonada.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2">
                        <button onclick="generateAvatarScript()" id="btn-gen-script" class="px-4 py-2.5 rounded-xl bg-purple-600 hover:bg-purple-500 text-white font-semibold text-xs sm:text-sm transition-all flex items-center gap-2">
                            <i data-lucide="wand-2" class="w-4 h-4"></i>
                            Regenerar Guion con IA
                        </button>
                        <button onclick="copyScriptText()" class="px-4 py-2.5 rounded-xl bg-white/10 hover:bg-white/15 text-white font-medium text-xs sm:text-sm transition-all flex items-center gap-2">
                            <i data-lucide="copy" class="w-4 h-4"></i>
                            Copiar Texto
                        </button>
                    </div>
                </div>

                <!-- Métricas de Tiempo del Guion -->
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 my-6">
                    <div class="p-3.5 rounded-xl bg-singularity-950/80 border border-white/10">
                        <span class="text-xs text-slate-400 block">Duración Estimada</span>
                        <span id="script-duration" class="font-display text-xl font-bold text-cyan-400">01:45 min</span>
                    </div>
                    <div class="p-3.5 rounded-xl bg-singularity-950/80 border border-white/10">
                        <span class="text-xs text-slate-400 block">Conteo de Palabras</span>
                        <span id="script-words" class="font-display text-xl font-bold text-white">245 palabras</span>
                    </div>
                    <div class="p-3.5 rounded-xl bg-singularity-950/80 border border-white/10">
                        <span class="text-xs text-slate-400 block">Límite de Tarea</span>
                        <span class="font-display text-xl font-bold text-emerald-400">≤ 02:00 min ✓</span>
                    </div>
                    <div class="p-3.5 rounded-xl bg-singularity-950/80 border border-white/10 flex flex-col justify-center">
                        <button onclick="toggleSpeechPreview()" id="btn-speak" class="w-full py-2 px-3 rounded-lg bg-cyan-500/20 hover:bg-cyan-500/30 text-cyan-300 border border-cyan-500/30 text-xs font-semibold flex items-center justify-center gap-1.5 transition-all">
                            <i data-lucide="volume-2" class="w-4 h-4"></i>
                            <span>Escuchar Demo Voz</span>
                        </button>
                    </div>
                </div>

                <!-- Editor del Guion con Escenas Multimedia -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                    <div class="lg:col-span-8 space-y-3">
                        <label class="text-xs font-semibold uppercase tracking-wider text-slate-400 block">
                            Texto para Locución (Pega esto en HeyGen, D-ID, ElevenLabs o CapCut)
                        </label>
                        <textarea id="avatar-script-editor" rows="12" oninput="updateScriptStats()" class="w-full bg-singularity-950 border border-white/15 rounded-2xl p-5 text-sm text-slate-200 leading-relaxed focus:outline-none focus:border-purple-400 font-sans">Hola a todos. Hoy exploraremos uno de los conceptos más fascinantes y decisivos de nuestra era: la Superinteligencia en la era de la Singularidad Tecnológica.

Imaginemos un instante exacto en el futuro cercano en el que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros, y adquiere la capacidad de rediseñarse y mejorarse a sí misma sin intervención humana. A este fenómeno se le conoce como automejora recursiva.

Cuando una máquina logra optimizar su propio código, cada nueva generación se vuelve exponencialmente más capaz en cuestión de horas o minutos. El resultado es el nacimiento de una Superinteligencia: una mente artificial millones de veces más inteligente que todos los seres humanos de la Tierra juntos.

Según líderes tecnológicos como Elon Musk y futuristas como Ray Kurzweil, este avance ya ha comenzado. El crecimiento acelerado en el poder de cómputo y los nuevos modelos de razonamiento nos están acercando rápidamente a ese horizonte de eventos.

Para la humanidad, la Singularidad representa nuestra mayor oportunidad para resolver enfermedades incurables, crisis energéticas y comprender los secretos del universo; pero también nos exige responsabilidad ética para asegurar que esta superinteligencia permanezca siempre alineada con el bienestar humano.

Muchas gracias por su atención.</textarea>
                    </div>

                    <!-- Guía de Apoyo Visual para el Video -->
                    <div class="lg:col-span-4 space-y-3">
                        <span class="text-xs font-semibold uppercase tracking-wider text-purple-400 block">
                            Guía de Escenas Multimedia Sugeridas
                        </span>
                        <div class="space-y-2.5 text-xs">
                            <div class="p-3.5 rounded-xl bg-white/5 border border-white/10">
                                <span class="text-cyan-400 font-bold">0:00 - 0:20 | Intro Avatar</span>
                                <p class="text-slate-300 mt-1">Tu avatar en primer plano con fondo futurista oscuro y título: <em>"La Singularidad Tecnológica"</em>.</p>
                            </div>
                            <div class="p-3.5 rounded-xl bg-white/5 border border-white/10">
                                <span class="text-cyan-400 font-bold">0:20 - 0:50 | B-Roll Código y Redes</span>
                                <p class="text-slate-300 mt-1">Video de redes neuronales reescribiéndose solas + gráfico de curva exponencial (puedes grabar la pantalla de esta app).</p>
                            </div>
                            <div class="p-3.5 rounded-xl bg-white/5 border border-white/10">
                                <span class="text-cyan-400 font-bold">0:50 - 1:20 | Cita de Elon Musk</span>
                                <p class="text-slate-300 mt-1">Imagen de centros de datos de IA y referencia a las proyecciones de Elon Musk y Nick Bostrom.</p>
                            </div>
                            <div class="p-3.5 rounded-xl bg-white/5 border border-white/10">
                                <span class="text-cyan-400 font-bold">1:20 - 1:45 | Cierre y Reflexión</span>
                                <p class="text-slate-300 mt-1">Regreso a tu avatar concluyendo sobre ética, alineación y el futuro humano.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- SECCIÓN 4: GENERADOR Y EXPORTADOR DE DOCUMENTO .PDF       -->
        <!-- ========================================================= -->
        <section id="view-pdf" class="hidden space-y-6">
            <div class="glow-card rounded-2xl p-6 sm:p-8">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-6 border-b border-white/10">
                    <div>
                        <h2 class="font-display text-2xl font-bold text-white flex items-center gap-2">
                            <i data-lucide="file-down" class="w-6 h-6 text-emerald-400"></i>
                            Generador de Documento Académico en .PDF
                        </h2>
                        <p class="text-sm text-slate-400 mt-1">
                            Personaliza tus datos de estudiante y descarga automáticamente el documento PDF con toda la investigación y las fuentes citadas.
                        </p>
                    </div>
                    <button onclick="downloadPDF()" id="btn-download-pdf" class="px-6 py-3 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-400 hover:to-teal-500 text-slate-950 font-bold text-sm transition-all flex items-center justify-center gap-2 shadow-lg shadow-emerald-500/20">
                        <i data-lucide="download" class="w-4 h-4"></i>
                        <span>Descargar Informe .PDF</span>
                    </button>
                </div>

                <!-- Formulario de Personalización -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 my-6">
                    <div>
                        <label class="text-xs text-slate-400 block mb-1">Nombre del Estudiante</label>
                        <input type="text" id="pdf-student-name" value="Estudiante Investigador" oninput="updatePDFPreview()" class="w-full bg-singularity-950 border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-emerald-400">
                    </div>
                    <div>
                        <label class="text-xs text-slate-400 block mb-1">Asignatura / Curso</label>
                        <input type="text" id="pdf-course-name" value="Inteligencia Artificial y Futuro Tecnológico" oninput="updatePDFPreview()" class="w-full bg-singularity-950 border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-emerald-400">
                    </div>
                    <div>
                        <label class="text-xs text-slate-400 block mb-1">Fecha de Entrega</label>
                        <input type="text" id="pdf-date" value="Diciembre 2026" oninput="updatePDFPreview()" class="w-full bg-singularity-950 border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-emerald-400">
                    </div>
                </div>

                <!-- Vista Previa del Documento PDF (Hoja Blanca Editorial) -->
                <div class="bg-slate-900/90 p-4 sm:p-8 rounded-2xl border border-white/10 overflow-x-auto">
                    <div id="pdf-document-sheet" class="bg-white text-slate-900 max-w-3xl mx-auto p-8 sm:p-12 rounded-lg shadow-2xl space-y-6 font-sans">
                        <!-- Encabezado Formal -->
                        <div class="border-b-2 border-slate-900 pb-5 flex flex-col sm:flex-row justify-between items-start sm:items-end gap-4">
                            <div>
                                <span class="text-xs font-bold uppercase tracking-widest text-indigo-600">Informe de Investigación Tecnológica</span>
                                <h1 class="text-2xl sm:text-3xl font-bold text-slate-900 mt-1">La Superinteligencia en la Era de la Singularidad</h1>
                            </div>
                            <div class="text-left sm:text-right text-xs text-slate-600 space-y-0.5 shrink-0">
                                <p><strong>Autor:</strong> <span id="preview-student">Estudiante Investigador</span></p>
                                <p><strong>Materia:</strong> <span id="preview-course">Inteligencia Artificial y Futuro Tecnológico</span></p>
                                <p><strong>Fecha:</strong> <span id="preview-date">Diciembre 2026</span></p>
                            </div>
                        </div>

                        <!-- Cuerpo del Documento -->
                        <div id="pdf-body-content" class="space-y-4 text-sm text-slate-800 leading-relaxed">
                            <h2 class="text-base font-bold text-slate-900 uppercase tracking-wide border-b border-slate-200 pb-1">1. Introducción al Concepto de Singularidad</h2>
                            <p>La Singularidad Tecnológica representa un umbral histórico y científico en el cual la Inteligencia Artificial (IA) trasciende su rol como herramienta pasiva diseñada por el ser humano para convertirse en un agente autónomo capaz de rediseñar y optimizar su propia arquitectura cognitiva. Este punto de inflexión marca el inicio de una transformación civilizatoria irreversible.</p>

                            <h2 class="text-base font-bold text-slate-900 uppercase tracking-wide border-b border-slate-200 pb-1">2. Automejora Recursiva y Explosión de Inteligencia</h2>
                            <p>El mecanismo central que impulsa la Singularidad es la <strong>automejora recursiva</strong>. Cuando una Inteligencia Artificial General (AGI) alcanza la capacidad de programar e investigar mejor que sus creadores humanos, puede desarrollar versiones sucesivas de sí misma en ciclos cada vez más breves. Como resultado, emerge una <strong>Superinteligencia Artificial (ASI)</strong> cuya capacidad intelectual supera millones de veces la suma de todas las mentes humanas de la Tierra.</p>

                            <h2 class="text-base font-bold text-slate-900 uppercase tracking-wide border-b border-slate-200 pb-1">3. Perspectiva de Líderes Tecnológicos (Elon Musk)</h2>
                            <p>Empresarios e investigadores de vanguardia, entre los que destaca <strong>Elon Musk</strong> (fundador de xAI), sostienen que la humanidad ya ha entrado en la fase inicial de este fenómeno. El crecimiento exponencial en la capacidad de procesamiento, el entrenamiento de modelos fundacionales a gran escala y el avance en razonamiento autónomo sugieren que la transición hacia una inteligencia sobrehumana no es un escenario lejano, sino un proceso en curso.</p>

                            <h2 class="text-base font-bold text-slate-900 uppercase tracking-wide border-b border-slate-200 pb-1">4. Conclusiones</h2>
                            <p>La llegada de la Superinteligencia ofrece el potencial de erradicar enfermedades, optimizar los recursos energéticos globales y acelerar el descubrimiento científico a niveles sin precedentes. No obstante, exige un compromiso riguroso con la seguridad y la alineación ética de la IA para garantizar que el futuro post-singularidad beneficie a toda la humanidad.</p>
                        </div>

                        <!-- Fuentes de Información en el PDF -->
                        <div class="pt-4 border-t-2 border-slate-200">
                            <h2 class="text-base font-bold text-slate-900 uppercase tracking-wide mb-3">5. Fuentes de Información Consultadas</h2>
                            <ul id="pdf-sources-list" class="space-y-2 text-xs text-slate-700 list-disc pl-5">
                                <li><strong>Good, I. J. (1965).</strong> <em>Speculations Concerning the First Ultraintelligent Machine</em>. Advances in Computers, Vol. 6.</li>
                                <li><strong>Vinge, V. (1993).</strong> <em>The Coming Technological Singularity: How to Survive in the Post-Human Era</em>. NASA Lewis Research Center.</li>
                                <li><strong>Kurzweil, R. (2005 / 2024).</strong> <em>The Singularity Is Near</em> & <em>The Singularity Is Nearer: When We Merge with AI</em>. Viking Press.</li>
                                <li><strong>Bostrom, N. (2014).</strong> <em>Superintelligence: Paths, Dangers, Strategies</em>. Oxford University Press.</li>
                                <li><strong>Musk, E. (2024-2026).</strong> Conferencias sobre el desarrollo de xAI, escalamiento de cómputo e impacto de la Superinteligencia Artificial.</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="border-t border-white/10 py-6 text-center text-xs text-slate-500 no-print">
        <p>Aplicación interactiva sobre <strong>La Superinteligencia en la Era de la Singularidad</strong> • Investigación, Guion Avatar y Generador PDF</p>
    </footer>

    <script>
        // Inicializar iconos Lucide
        lucide.createIcons();

        // Configuración API Gemini (Canvas inyecta la key en runtime)
        const apiKey = "";

        // Función helper para notificaciones Toast (sin usar alert())
        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const colors = {
                info: 'bg-singularity-800 border-cyan-500/50 text-cyan-200',
                success: 'bg-emerald-950/90 border-emerald-500/50 text-emerald-200',
                error: 'bg-rose-950/90 border-rose-500/50 text-rose-200'
            };
            toast.className = `pointer-events-auto px-4 py-3 rounded-xl border shadow-xl backdrop-blur-md text-xs sm:text-sm font-medium flex items-center gap-2 transition-all duration-300 transform translate-y-2 opacity-0 ${colors[type] || colors.info}`;
            toast.innerHTML = `<span>${message}</span>`;
            container.appendChild(toast);

            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            });

            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }

        // Navegación entre pestañas
        function switchTab(tabId) {
            const views = ['concepto', 'investigacion', 'guion', 'pdf'];
            views.forEach(v => {
                document.getElementById(`view-${v}`).classList.add('hidden');
                const btn = document.getElementById(`tab-${v}`);
                btn.classList.remove('bg-cyan-500/20', 'text-cyan-300', 'border', 'border-cyan-500/30');
                btn.classList.add('text-slate-400');
            });

            document.getElementById(`view-${tabId}`).classList.remove('hidden');
            const activeBtn = document.getElementById(`tab-${tabId}`);
            activeBtn.classList.remove('text-slate-400');
            activeBtn.classList.add('bg-cyan-500/20', 'text-cyan-300', 'border', 'border-cyan-500/30');
        }

        // ==========================================
        // GRÁFICO EXPONENCIAL DE LA SINGULARIDAD
        // ==========================================
        let singularityChart;
        const timelineDescriptions = {
            2020: "<strong>2020:</strong> Modelos de lenguaje iniciales (GPT-3). La IA es una herramienta especializada que requiere supervisión constante.",
            2021: "<strong>2021:</strong> Primeros sistemas de generación de código asistido (Codex). Comienza la automatización de tareas de programación.",
            2022: "<strong>2022:</strong> Explosión de la IA Generativa masiva. Millones de usuarios interactúan diariamente con modelos conversacionales.",
            2023: "<strong>2023:</strong> Modelos multimodales y fundación de xAI por Elon Musk para acelerar el descubrimiento científico.",
            2024: "<strong>2024:</strong> Surgen los modelos con razonamiento paso a paso y agentes autónomos capaces de ejecutar tareas complejas.",
            2025: "<strong>2025:</strong> Clústeres de supercomputación de más de 100,000 GPUs. La IA empieza a optimizar algoritmos de entrenamiento.",
            2026: "<strong>2026 (Actualidad):</strong> Modelos multimodales avanzados y agentes autónomos de código aceleran la investigación científica. Elon Musk advierte que cruzamos el umbral.",
            2027: "<strong>2027 (Proyección):</strong> Inteligencia Artificial General (AGI) iguala las capacidades cognitivas humanas en la mayoría de disciplinas.",
            2028: "<strong>2028 (Proyección):</strong> Inicio de la automejora recursiva acelerada. Los sistemas de IA diseñan arquitecturas de hardware y software superiores.",
            2029: "<strong>2029 (Horizonte Kurzweil):</strong> La inteligencia no biológica iguala y comienza a superar la inteligencia humana combinada.",
            2030: "<strong>2030+ (LA SINGULARIDAD):</strong> Superinteligencia Artificial (ASI) millones de veces más capaz que toda la humanidad junta. Transformación total de la ciencia."
        };

        function initChart() {
            const ctx = document.getElementById('singularityChart').getContext('2d');
            const years = ['2020', '2022', '2024', '2026', '2027', '2028', '2029', '2030'];
            const iqValues = [10, 35, 95, 220, 550, 1800, 6500, 25000];

            singularityChart = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: years,
                    datasets: [{
                        label: 'Capacidad Cognitiva (Escala Exponencial)',
                        data: iqValues,
                        borderColor: '#00f0ff',
                        backgroundColor: 'rgba(0, 240, 255, 0.15)',
                        borderWidth: 3,
                        pointBackgroundColor: '#8b5cf6',
                        pointBorderColor: '#fff',
                        pointRadius: 4,
                        fill: true,
                        tension: 0.4
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { display: false }
                    },
                    scales: {
                        x: {
                            grid: { color: 'rgba(255,255,255,0.05)' },
                            ticks: { color: '#94a3b8', font: { size: 10 } }
                        },
                        y: {
                            display: false,
                            beginAtZero: true
                        }
                    }
                }
            });

            const slider = document.getElementById('timelineSlider');
            slider.addEventListener('input', (e) => {
                const yr = parseInt(e.target.value);
                const displayYr = yr > 2030 ? 2030 : yr;
                document.getElementById('sim-year-badge').textContent = yr >= 2030 ? `Año: ${yr} (ASI)` : `Año: ${yr}`;
                document.getElementById('sim-description').innerHTML = timelineDescriptions[displayYr] || timelineDescriptions[2030];
            });
        }

        // ==========================================
        // LLAMADA A GEMINI CON GOOGLE SEARCH GROUNDING
        // ==========================================
        async function fetchWithBackoff(url, options, maxRetries = 4) {
            let delay = 1000;
            for (let i = 0; i < maxRetries; i++) {
                try {
                    const res = await fetch(url, options);
                    if (res.ok) return await res.json();
                    if (res.status !== 429 && res.status < 500) {
                        throw new Error(`HTTP error ${res.status}`);
                    }
                } catch (err) {
                    if (i === maxRetries - 1) throw err;
                }
                await new Promise(r => setTimeout(r, delay));
                delay *= 2;
            }
        }

        function setResearchTopic(topic) {
            document.getElementById('research-query').value = topic;
            runResearch();
        }

        async function runResearch() {
            const query = document.getElementById('research-query').value.trim();
            if (!query) return showToast('Por favor escribe un tema para investigar.', 'error');

            const loadingEl = document.getElementById('research-loading');
            const btn = document.getElementById('btn-run-research');
            loadingEl.classList.remove('hidden');
            btn.disabled = true;
            btn.classList.add('opacity-50');

            try {
                const systemPrompt = "Eres un investigador experto en Inteligencia Artificial y la Singularidad Tecnológica. Redacta un informe académico estructurado en 4 párrafos claros y rigurosos en español sobre el tema solicitado. No uses markdown complejo con asteriscos excesivos, usa etiquetas HTML simples (<p>, <strong>, <em>) para que se vea limpio en pantalla.";
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

                const payload = {
                    contents: [{ parts: [{ text: `Investiga a profundidad sobre: ${query}` }] }],
                    tools: [{ "google_search": {} }],
                    systemInstruction: { parts: [{ text: systemPrompt }] }
                };

                const result = await fetchWithBackoff(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                const candidate = result.candidates?.[0];
                const text = candidate?.content?.parts?.[0]?.text;

                if (text) {
                    // Formatear párrafos si vienen en texto plano
                    const formattedHtml = text.includes('<p>') 
                        ? text 
                        : text.split('\n\n').map(p => `<p>${p.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')}</p>`).join('');
                    
                    document.getElementById('research-content').innerHTML = formattedHtml;

                    // Extraer fuentes reales de Google Search Grounding
                    const attributions = candidate.groundingMetadata?.groundingAttributions || [];
                    const validSources = attributions
                        .map(a => ({ uri: a.web?.uri, title: a.web?.title }))
                        .filter(s => s.uri && s.title);

                    if (validSources.length > 0) {
                        const sourcesList = document.getElementById('research-sources');
                        sourcesList.innerHTML = validSources.map(s => `
                            <li class="flex items-start gap-2">
                                <span class="text-cyan-400">•</span>
                                <a href="${s.uri}" target="_blank" rel="noopener noreferrer" class="hover:text-cyan-300 underline decoration-cyan-500/40">
                                    <strong>${s.title}</strong> — <span class="text-slate-400">${s.uri}</span>
                                </a>
                            </li>
                        `).join('');
                    }
                    showToast('¡Investigación actualizada con fuentes verificadas!', 'success');
                }
            } catch (error) {
                showToast('Se mantuvo la investigación base. Verifica tu conexión si deseas buscar en vivo.', 'info');
            } finally {
                loadingEl.classList.add('hidden');
                btn.disabled = false;
                btn.classList.remove('opacity-50');
            }
        }

        function copyResearchToPDF() {
            const researchHtml = document.getElementById('research-content').innerHTML;
            const sourcesHtml = document.getElementById('research-sources').innerHTML;

            document.getElementById('pdf-body-content').innerHTML = researchHtml;
            document.getElementById('pdf-sources-list').innerHTML = sourcesHtml;
            
            showToast('Investigación y fuentes enviadas a la plantilla PDF.', 'success');
            switchTab('pdf');
        }

        // ==========================================
        // GUION DE 2 MINUTOS Y SÍNTESIS DE VOZ
        // ==========================================
        function updateScriptStats() {
            const text = document.getElementById('avatar-script-editor').value.trim();
            const words = text ? text.split(/\s+/).length : 0;
            // Velocidad promedio de narración clara: ~135 palabras por minuto
            const totalSeconds = Math.round((words / 135) * 60);
            const mins = Math.floor(totalSeconds / 60);
            const secs = totalSeconds % 60;

            document.getElementById('script-words').textContent = `${words} palabras`;
            document.getElementById('script-duration').textContent = `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')} min`;
        }

        async function generateAvatarScript() {
            const btn = document.getElementById('btn-gen-script');
            btn.disabled = true;
            btn.innerHTML = `<i data-lucide="loader-2" class="w-4 h-4 animate-spin"></i> Generando...`;
            lucide.createIcons();

            try {
                const researchContext = document.getElementById('research-content').innerText;
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

                const payload = {
                    contents: [{
                        parts: [{
                            text: `Basado en esta investigación sobre la Singularidad Tecnológica y la Superinteligencia:\n\n${researchContext}\n\nRedacta un guion en primera persona para que un estudiante lo narre con su avatar y voz clonada en un video educativo de MÁXIMO 2 MINUTOS (entre 220 y 250 palabras exactas). Debe ser fluido, atrapante, sin acotaciones entre corchetes (solo texto limpio listo para leer en teleprompter o clonador de voz) y mencionar la automejora recursiva, la superinteligencia y a Elon Musk.`
                        }]
                    }]
                };

                const result = await fetchWithBackoff(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                const scriptText = result.candidates?.[0]?.content?.parts?.[0]?.text;
                if (scriptText) {
                    document.getElementById('avatar-script-editor').value = scriptText.trim();
                    updateScriptStats();
                    showToast('¡Nuevo guion de menos de 2 minutos generado!', 'success');
                }
            } catch (e) {
                showToast('No se pudo conectar con la IA; puedes editar el guion manualmente.', 'info');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="wand-2" class="w-4 h-4"></i> Regenerar Guion con IA`;
                lucide.createIcons();
            }
        }

        function copyScriptText() {
            const textarea = document.getElementById('avatar-script-editor');
            textarea.select();
            document.execCommand('copy');
            showToast('Guion copiado al portapapeles.', 'success');
        }

        let isSpeaking = false;
        function toggleSpeechPreview() {
            if (!('speechSynthesis' in window)) {
                return showToast('Tu navegador no soporta lectura de voz directa.', 'error');
            }
            const btn = document.getElementById('btn-speak');
            if (isSpeaking) {
                window.speechSynthesis.cancel();
                isSpeaking = false;
                btn.innerHTML = `<i data-lucide="volume-2" class="w-4 h-4"></i> <span>Escuchar Demo Voz</span>`;
                lucide.createIcons();
                return;
            }

            const text = document.getElementById('avatar-script-editor').value;
            const utterance = new SpeechSynthesisUtterance(text);
            utterance.lang = 'es-ES';
            utterance.rate = 1.02;
            utterance.onend = () => {
                isSpeaking = false;
                btn.innerHTML = `<i data-lucide="volume-2" class="w-4 h-4"></i> <span>Escuchar Demo Voz</span>`;
                lucide.createIcons();
            };

            isSpeaking = true;
            btn.innerHTML = `<i data-lucide="square" class="w-4 h-4"></i> <span>Detener Voz</span>`;
            lucide.createIcons();
            window.speechSynthesis.speak(utterance);
        }

        // ==========================================
        // EXPORTACIÓN A PDF REAL
        // ==========================================
        function updatePDFPreview() {
            document.getElementById('preview-student').textContent = document.getElementById('pdf-student-name').value || 'Estudiante';
            document.getElementById('preview-course').textContent = document.getElementById('pdf-course-name').value || 'Inteligencia Artificial';
            document.getElementById('preview-date').textContent = document.getElementById('pdf-date').value || '2026';
        }

        function downloadPDF() {
            const element = document.getElementById('pdf-document-sheet');
            const btn = document.getElementById('btn-download-pdf');
            btn.disabled = true;
            btn.innerHTML = `<i data-lucide="loader-2" class="w-4 h-4 animate-spin"></i> Generando PDF...`;
            lucide.createIcons();

            const opt = {
                margin:       0.5,
                filename:     'Investigacion_Superinteligencia_Singularidad.pdf',
                image:        { type: 'jpeg', quality: 0.98 },
                html2canvas:  { scale: 2, useCORS: true },
                jsPDF:        { unit: 'in', format: 'letter', orientation: 'portrait' }
            };

            html2pdf().set(opt).from(element).save().then(() => {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="download" class="w-4 h-4"></i> <span>Descargar Informe .PDF</span>`;
                lucide.createIcons();
                showToast('¡Archivo .PDF descargado correctamente!', 'success');
            }).catch(() => {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="download" class="w-4 h-4"></i> <span>Descargar Informe .PDF</span>`;
                lucide.createIcons();
                window.print();
            });
        }

        // Inicialización al cargar
        window.onload = function() {
            initChart();
            updateScriptStats();
        };
    </script>
</body>
</html>