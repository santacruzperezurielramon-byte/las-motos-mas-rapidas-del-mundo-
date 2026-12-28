<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Túnel de Viento Virtual | Simulador de Aerodinámica</title>
    <!-- Tailwind CSS para diseño moderno y responsivo -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Fuente Inter y JetBrains Mono para estética de telemetría automotriz -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600;700&display=swap" rel="stylesheet">
    
    <style>
        /* Estilos base y variables de tema oscuro de ingeniería */
        :root {
            --bg-dark: #070b12;
            --panel-bg: #0f172a;
            --border-color: #1e293b;
            --accent-cyan: #06b6d4;
            --accent-emerald: #10b981;
            --accent-amber: #f59e0b;
            --accent-rose: #f43f5e;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-dark);
            color: #e2e8f0;
            overflow-x: hidden;
        }

        .font-mono-tech {
            font-family: 'JetBrains Mono', monospace;
        }

        /* Estilo personalizado para los sliders de control */
        input[type="range"] {
            -webkit-appearance: none;
            appearance: none;
            height: 6px;
            border-radius: 999px;
            background: #1e293b;
            outline: none;
        }

        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 18px;
            height: 18px;
            border-radius: 50%;
            background: #06b6d4;
            border: 2px solid #0f172a;
            box-shadow: 0 0 10px rgba(6, 182, 212, 0.7);
            cursor: pointer;
            transition: transform 0.15s ease, background-color 0.15s ease;
        }

        input[type="range"]::-webkit-slider-thumb:hover {
            transform: scale(1.15);
            background: #22d3ee;
        }

        input[type="range"]::-moz-range-thumb {
            width: 18px;
            height: 18px;
            border-radius: 50%;
            background: #06b6d4;
            border: 2px solid #0f172a;
            box-shadow: 0 0 10px rgba(6, 182, 212, 0.7);
            cursor: pointer;
        }

        /* Canvas del túnel de viento */
        #windTunnelCanvas {
            display: block;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at 50% 45%, #111c30 0%, #070b12 85%);
        }

        /* Botón de selección de vehículo activo */
        .vehicle-btn {
            transition: all 0.2s ease;
        }
        .vehicle-btn.active {
            background: linear-gradient(135deg, rgba(6, 182, 212, 0.18), rgba(16, 185, 129, 0.08));
            border-color: #06b6d4;
            box-shadow: 0 0 18px rgba(6, 182, 212, 0.2);
        }

        /* Animación sutil para el indicador de estado en vivo */
        @keyframes pulse-dot {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.45; transform: scale(0.85); }
        }
        .live-dot {
            animation: pulse-dot 1.8s infinite;
        }

        <!-- 1. SELECTOR DE VEHÍCULOS (8 MODELOS POR CATEGORÍA) -->
        <section class="space-y-2">
            <div class="flex flex-wrap items-center justify-between gap-2 text-[11px] font-mono-tech text-slate-400 px-1">
                <span>SELECCIONA UN VEHÍCULO (8 MODELOS)</span>
                <div class="flex items-center gap-3">
                    <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-cyan-400"></span> Deportivos</span>
                    <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-emerald-400"></span> Comunes</span>
                    <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-amber-400"></span> Camionetas</span>
                    <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-rose-400"></span> Pesados</span>
                </div>
            </div>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                <!-- 1. Deportivo GT -->
                <button class="vehicle-btn active rounded-xl border border-slate-800 bg-slate-900/70 p-2.5 text-left flex items-center gap-2.5 hover:border-slate-600" data-vehicle="sports">
                    <div class="w-11 h-9 shrink-0 rounded-lg bg-slate-950/80 border border-slate-800 flex items-center justify-center p-1">
                        <svg viewBox="0 0 64 28" class="w-full h-full text-cyan-400" fill="currentColor">
                            <path d="M58 20h-2a5 5 0 0 0-10 0H20a5 5 0 0 0-10 0H6a2 2 0 0 1-2-2v-3c0-1.5 2-3.2 5-3.8l10-2.2 10-5c2-1 5-1.5 9-1.5h8c3 0 6 1.5 9 4.5l4 4.5 2 1c1 .5 1.5 1.5 1.5 2.5v2a3 3 0 0 1-3 3zM12 6l-5 1 1 3 5-1z"/>
                        </svg>
                    </div>
                    <div class="min-w-0">
                        <div class="text-xs font-bold text-white truncate">Deportivo GT</div>
                        <div class="text-[10px] font-mono-tech text-cyan-400">Cd 0.27 · 1.9 m²</div>
                    </div>
                </button>

                <!-- 2. Hiperauto (F1 / Pista) -->
                <button class="vehicle-btn rounded-xl border border-slate-800 bg-slate-900/70 p-2.5 text-left flex items-center gap-2.5 hover:border-slate-600" data-vehicle="hypercar">
                    <div class="w-11 h-9 shrink-0 rounded-lg bg-slate-950/80 border border-slate-800 flex items-center justify-center p-1">
                        <svg viewBox="0 0 64 28" class="w-full h-full text-sky-400" fill="currentColor">
                            <path d="M59 21h-3a4.5 4.5 0 0 0-9 0H18a4.5 4.5 0 0 0-9 0H4v-2l6-1.5 11-1.5 8-5.5c2-1 6-1.5 10-1h4l4-4h4v9l7 1.5 3 2v3zM53 5h5v10h-2V8h-3z"/>
                        </svg>
                    </div>
                    <div class="min-w-0">
                        <div class="text-xs font-bold text-white truncate">Hiperauto / F1</div>
                        <div class="text-[10px] font-mono-tech text-sky-400">Cd 0.34 · 1.5 m²</div>
                    </div>
                </button>

                <!-- 3. Sedán Moderno -->
                <button class="vehicle-btn rounded-xl border border-slate-800 bg-slate-900/70 p-2.5 text-left flex items-center gap-2.5 hover:border-slate-600" data-vehicle="sedan">
                    <div class="w-11 h-9 shrink-0 rounded-lg bg-slate-950/80 border border-slate-800 flex items-center justify-center p-1">
                        <svg viewBox="0 0 64 28" class="w-full h-full text-emerald-400" fill="currentColor">
                            <path d="M59 20h-3a5 5 0 0 0-10 0H18a5 5 0 0 0-10 0H5a2 2 0 0 1-2-2v-4c0-1.5 1.2-2.8 3-3.2l7-1.3 8-5.5C22.5 3 25 2.5 28 2.5h12c3 0 5.5 1 7.5 2.8L53 10l4.5 1.2c1.8.5 3 2 3 3.8v3a2 2 0 0 1-1.5 2z"/>
                        </svg>
                    </div>
                    <div class="min-w-0">
                        <div class="text-xs font-bold text-white truncate">Sedán Moderno</div>
                        <div class="text-[10px] font-mono-tech text-emerald-400">Cd 0.29 · 2.2 m²</div>
                    </div>
                </button>

                <!-- 4. Hatchback Compacto -->
                <button class="vehicle-btn rounded-xl border border-slate-800 bg-slate-900/70 p-2.5 text-left flex items-center gap-2.5 hover:border-slate-600" data-vehicle="hatchback">
                    <div class="w-11 h-9 shrink-0 rounded-lg bg-slate-950/80 border border-slate-800 flex items-center justify-center p-1">
                        <svg viewBox="0 0 64 28" class="w-full h-full text-teal-400" fill="currentColor">
                            <path d="M55 21h-3a4.5 4.5 0 0 0-9 0H19a4.5 4.5 0 0 0-9 0H6a2 2 0 0 1-2-2v-5c0-2 1.2-3.2 3-3.6l7-1.2 7-5.2c1.5-1 3.5-1.5 6-1.5h18c2.2 0 4 1 5 2.8L54 11l3 2c1 .6 1.5 1.8 1.5 3v3a2 2 0 0 1-3.5 2z"/>
                        </svg>
                    </div>
                    <div class="min-w-0">
                        <div class="text-xs font-bold text-white truncate">Hatchback</div>
                        <div class="text-[10px] font-mono-tech text-teal-400">Cd 0.35 · 2.15 m²</div>
                    </div>
                </button>

                <!-- 5. Eléctrico Aerodinámico -->
                <button class="vehicle-btn rounded-xl border border-slate-800 bg-slate-900/70 p-2.5 text-left flex items-center gap-2.5 hover:border-slate-600" data-vehicle="ev">
                    <div class="w-11 h-9 shrink-0 rounded-lg bg-slate-950/80 border border-slate-800 flex items-center justify-center p-1">
                        <svg viewBox="0 0 64 28" class="w-full h-full text-lime-400" fill="currentColor">
                            <path d="M58 20h-2.5a4.8 4.8 0 0 0-9.6 0H18.1a4.8 4.8 0 0 0-9.6 0H5a2 2 0 0 1-2-2v-3c0-2.5 3.5-4.8 8-5.5l10-4C26 3.5 33 2.5 40 3.2c6.5.6 12 3.5 16.5 7.5l2.5 2.3c1 .9 1.5 2.2 1.5 3.5V18a2 2 0 0 1-2.5 2z"/>
                        </svg>
                    </div>
                    <div class="min-w-0">
                        <div class="text-xs font-bold text-white truncate">Eléctrico Aero</div>
                        <div class="text-[10px] font-mono-tech text-lime-400">Cd 0.21 · 2.2 m²</div>
                    </div>
                </button>

                <!-- 6. SUV Familiar -->
                <button class="vehicle-btn rounded-xl border border-slate-800 bg-slate-900/70 p-2.5 text-left flex items-center gap-2.5 hover:border-slate-600" data-vehicle="suv">
                    <div class="w-11 h-9 shrink-0 rounded-lg bg-slate-950/80 border border-slate-800 flex items-center justify-center p-1">
                        <svg viewBox="0 0 64 28" class="w-full h-full text-amber-400" fill="currentColor">
                            <path d="M59 21h-3a5 5 0 0 0-10 0H18a5 5 0 0 0-10 0H5a2 2 0 0 1-2-2v-7c0-2 1.2-3.5 3-3.8l4-0.7L12 3c1-.8 2.2-1 3.5-1h24c2.2 0 4.2 1 5.5 2.8L49 10l8 .8c2 .2 3.5 1.8 3.5 3.8v4.4a2 2 0 0 1-1.5 2z"/>
                        </svg>
                    </div>
                    <div class="min-w-0">
                        <div class="text-xs font-bold text-white truncate">SUV Familiar</div>
                        <div class="text-[10px] font-mono-tech text-amber-400">Cd 0.39 · 2.9 m²</div>
                    </div>
                </button>

                <!-- 7. Pickup 4x4 -->
                <button class="vehicle-btn rounded-xl border border-slate-800 bg-slate-900/70 p-2.5 text-left flex items-center gap-2.5 hover:border-slate-600" data-vehicle="pickup">
                    <div class="w-11 h-9 shrink-0 rounded-lg bg-slate-950/80 border border-slate-800 flex items-center justify-center p-1">
                        <svg viewBox="0 0 64 28" class="w-full h-full text-orange-400" fill="currentColor">
                            <path d="M60 21h-3a4.8 4.8 0 0 0-9.6 0H18.6a4.8 4.8 0 0 0-9.6 0H4a2 2 0 0 1-2-2v-6c0-1.5 1-2.8 2.5-3.2L14 9l6-5.5c1-.9 2.3-1.5 3.7-1.5H34a2 2 0 0 1 2 2v7h22a2 2 0 0 1 2 2v6a2 2 0 0 1-2 2z"/>
                        </svg>
                    </div>
                    <div class="min-w-0">
                        <div class="text-xs font-bold text-white truncate">Pickup 4x4</div>
                        <div class="text-[10px] font-mono-tech text-orange-400">Cd 0.45 · 3.3 m²</div>
                    </div>
                </button>

                <!-- 8. Camión de Carga -->
                <button class="vehicle-btn rounded-xl border border-slate-800 bg-slate-900/70 p-2.5 text-left flex items-center gap-2.5 hover:border-slate-600" data-vehicle="truck">
                    <div class="w-11 h-9 shrink-0 rounded-lg bg-slate-950/80 border border-slate-800 flex items-center justify-center p-1">
                        <svg viewBox="0 0 64 28" class="w-full h-full text-rose-400" fill="currentColor">
                            <path d="M60 22h-3a4.5 4.5 0 0 0-9 0H19a4.5 4.5 0 0 0-9 0H5a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h34a2 2 0 0 1 2 2v14h2V8a2 2 0 0 1 2-2h6.5a2 2 0 0 1 1.7 1l4 6.5c.5.8.8 1.7.8 2.6V20a2 2 0 0 1-2 2z"/>
                        </svg>
                    </div>
                    <div class="min-w-0">
                        <div class="text-xs font-bold text-white truncate">Camión Tráiler</div>
                        <div class="text-[10px] font-mono-tech text-rose-400">Cd 0.70 · 8.5 m²</div>
                    </div>
                </button>
            </div>
        </section>

        <!-- 2. ÁREA DEL TÚNEL DE VIENTO (CANVAS) -->
        <section class="relative rounded-2xl border border-slate-800 bg-slate-950 overflow-hidden shadow-2xl">
            <!-- Barra HUD superior superpuesta -->
            <div class="absolute top-3 left-3 right-3 flex flex-wrap items-center justify-between gap-2 pointer-events-none z-10">
                <div class="bg-slate-950/75 backdrop-blur-md border border-slate-800/80 rounded-lg px-3 py-1.5 flex items-center gap-3 text-[11px] font-mono-tech">
                    <span class="text-slate-400">VIENTO: <strong id="hudSpeed" class="text-cyan-400 text-xs">120 km/h</strong></span>
                    <span class="text-slate-700">|</span>
                    <span class="text-slate-400">DENSIDAD ρ: <strong class="text-slate-200">1.225 kg/m³</strong></span>
                </div>

                <!-- Leyenda de colores de flujo -->
                <div class="hidden sm:flex items-center gap-3 bg-slate-950/75 backdrop-blur-md border border-slate-800/80 rounded-lg px-3 py-1.5 text-[10px] font-mono-tech text-slate-300">
                    <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-sky-500"></span> Laminar</span>
                    <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-cyan-300"></span> Rápido</span>
                    <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-emerald-400"></span> Acelerado</span>
                    <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-rose-500"></span> Turbulencia</span>
                </div>
            </div>

            <!-- Contenedor responsivo para el canvas -->
            <div class="w-full aspect-[16/9] sm:aspect-[21/9] min-h-[260px] max-h-[460px]">
                <canvas id="windTunnelCanvas"></canvas>
            </div>
        </section>

        <!-- 3. CONTROLES Y TELEMETRÍA -->
        <section class="grid grid-cols-1 lg:grid-cols-12 gap-4">

            <!-- PANEL DE CONTROLES (5 columnas en desktop) -->
            <div class="lg:col-span-5 rounded-2xl border border-slate-800 bg-slate-900/75 p-4 sm:p-5 space-y-5">
                <div class="flex items-center justify-between border-b border-slate-800 pb-3">
                    <h2 class="text-sm font-bold text-white uppercase tracking-wider flex items-center gap-2">
                        <span class="w-1.5 h-4 bg-cyan-400 rounded-full"></span>
                        Controles del Túnel
                    </h2>
                    <span id="vehicleBadge" class="text-[11px] font-mono-tech text-cyan-400 bg-cyan-500/10 border border-cyan-500/30 px-2 py-0.5 rounded">
                        Deportivo GT
                    </span>
                </div>

                <!-- Control de Velocidad -->
                <div class="space-y-2">
                    <div class="flex justify-between items-end">
                        <label for="speedSlider" class="text-xs font-medium text-slate-300">Velocidad del aire / vehículo</label>
                        <div class="font-mono-tech text-base font-bold text-cyan-400">
                            <span id="speedValue">120</span> <span class="text-xs font-normal text-slate-400">km/h</span>
                            <span id="speedMs" class="text-[11px] text-slate-500 ml-1">(33.3 m/s)</span>
                        </div>
                    </div>
                    <input type="range" id="speedSlider" min="0" max="320" value="120" step="1" class="w-full">
                    <div class="flex justify-between text-[10px] font-mono-tech text-slate-500">
                        <span>0</span>
                        <span>80</span>
                        <span>160</span>
                        <span>240</span>
                        <span>320 km/h</span>
                    </div>
                </div>

                <!-- Control de Alerón / Deflector -->
                <div class="space-y-2">
                    <div class="flex justify-between items-center">
                        <label for="wingSlider" id="wingLabel" class="text-xs font-medium text-slate-300">
                            Ángulo de alerón trasero
                        </label>
                        <div class="flex items-center gap-2">
                            <span class="font-mono-tech text-sm font-bold text-emerald-400"><span id="wingValue">15</span>°</span>
                            <label class="inline-flex items-center gap-1.5 cursor-pointer text-[11px] text-slate-400">
                                <input type="checkbox" id="toggleWing" checked class="rounded bg-slate-800 border-slate-600 text-cyan-500 focus:ring-0">
                                <span>Activo</span>
                            </label>
                        </div>
                    </div>
                    <input type="range" id="wingSlider" min="0" max="35" value="15" step="1" class="w-full">
                    <p id="wingHint" class="text-[11px] text-slate-500">
                        Aumenta la carga aerodinámica (downforce) a costa de un leve incremento en resistencia (Cd).
                    </p>
                </div>

                <!-- Capas de Visualización -->
                <div class="space-y-2.5 pt-2 border-t border-slate-800">
                    <div class="text-xs font-medium text-slate-300">Capas de visualización</div>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                        <label class="flex items-center gap-2 p-2.5 rounded-lg bg-slate-950/60 border border-slate-800 cursor-pointer hover:border-slate-700 text-xs">
                            <input type="checkbox" id="toggleStreamlines" checked class="rounded bg-slate-800 border-slate-600 text-cyan-500 focus:ring-0">
                            <span class="text-slate-200">Líneas de flujo</span>
                        </label>
                        <label class="flex items-center gap-2 p-2.5 rounded-lg bg-slate-950/60 border border-slate-800 cursor-pointer hover:border-slate-700 text-xs">
                            <input type="checkbox" id="toggleTurbulence" checked class="rounded bg-slate-800 border-slate-600 text-rose-500 focus:ring-0">
                            <span class="text-slate-200">Mapa estela</span>
                        </label>
                        <label class="flex items-center gap-2 p-2.5 rounded-lg bg-slate-950/60 border border-slate-800 cursor-pointer hover:border-slate-700 text-xs">
                            <input type="checkbox" id="toggleVectors" checked class="rounded bg-slate-800 border-slate-600 text-amber-500 focus:ring-0">
                            <span class="text-slate-200">Vectores fuerza</span>
                        </label>
                    </div>
                </div>
            </div>

            <!-- PANEL DE TELEMETRÍA FÍSICA (7 columnas en desktop) -->
            <div class="lg:col-span-7 rounded-2xl border border-slate-800 bg-slate-900/75 p-4 sm:p-5 flex flex-col justify-between space-y-4">
                <div class="flex items-center justify-between border-b border-slate-800 pb-3">
                    <h2 class="text-sm font-bold text-white uppercase tracking-wider flex items-center gap-2">
                        <span class="w-1.5 h-4 bg-emerald-400 rounded-full"></span>
                        Telemetría y Cálculos Físicos
                    </h2>
                    <span class="text-[10px] font-mono-tech text-slate-400">
                        F_d = ½ · ρ · v² · C_d · A
                    </span>
                </div>

                <!-- Tarjetas de métricas principales -->
                <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
                    <div class="rounded-xl bg-slate-950/70 border border-slate-800 p-3">
                        <div class="text-[11px] text-slate-400 mb-1">Coef. de Arrastre (Cd)</div>
                        <div id="metricCd" class="font-mono-tech text-2xl font-bold text-cyan-400">0.29</div>
                        <div id="metricCdBase" class="text-[10px] font-mono-tech text-slate-500 mt-0.5">Base: 0.27</div>
                    </div>

                    <div class="rounded-xl bg-slate-950/70 border border-slate-800 p-3">
                        <div class="text-[11px] text-slate-400 mb-1">Área Frontal (A)</div>
                        <div class="font-mono-tech text-2xl font-bold text-white"><span id="metricArea">1.90</span> <span class="text-xs font-normal text-slate-400">m²</span></div>
                        <div class="text-[10px] font-mono-tech text-slate-500 mt-0.5">Sección transversal</div>
                    </div>

                    <div class="rounded-xl bg-slate-950/70 border border-slate-800 p-3">
                        <div class="text-[11px] text-slate-400 mb-1">Resistencia (F_d)</div>
                        <div class="font-mono-tech text-2xl font-bold text-rose-400"><span id="metricDrag">375</span> <span class="text-xs font-normal text-slate-400">N</span></div>
                        <div id="metricDragKgf" class="text-[10px] font-mono-tech text-slate-500 mt-0.5">38.2 kgf de freno</div>
                    </div>

                    <div class="rounded-xl bg-slate-950/70 border border-slate-800 p-3">
                        <div class="text-[11px] text-slate-400 mb-1">Potencia vs Aire</div>
                        <div class="font-mono-tech text-2xl font-bold text-amber-400"><span id="metricPowerHp">16.8</span> <span class="text-xs font-normal text-slate-400">HP</span></div>
                        <div id="metricPowerKw" class="text-[10px] font-mono-tech text-slate-500 mt-0.5">12.5 kW requeridos</div>
                    </div>

                    <div class="rounded-xl bg-slate-950/70 border border-slate-800 p-3">
                        <div class="text-[11px] text-slate-400 mb-1">Carga / Downforce</div>
                        <div class="font-mono-tech text-2xl font-bold text-emerald-400"><span id="metricDownforce">42.1</span> <span class="text-xs font-normal text-slate-400">kgf</span></div>
                        <div id="metricDownforceLabel" class="text-[10px] font-mono-tech text-slate-500 mt-0.5">Empuje hacia el suelo</div>
                    </div>

                    <div class="rounded-xl bg-slate-950/70 border border-slate-800 p-3">
                        <div class="text-[11px] text-slate-400 mb-1">Índice Cd · A</div>
                        <div class="font-mono-tech text-2xl font-bold text-sky-400"><span id="metricCdA">0.55</span> <span class="text-xs font-normal text-slate-400">m²</span></div>
                        <div class="text-[10px] font-mono-tech text-slate-500 mt-0.5">Arrastre efectivo</div>
                    </div>
                </div>

                <!-- Barra comparativa de eficiencia aerodinámica -->
                <div class="rounded-xl bg-slate-950/70 border border-slate-800 p-3.5 space-y-2">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-slate-300 font-medium">Eficiencia aerodinámica relativa (respecto a un camión)</span>
                        <span id="efficiencyText" class="font-mono-tech font-bold text-emerald-400">Alta (91%)</span>
                    </div>
                    <div class="w-full h-2.5 bg-slate-800 rounded-full overflow-hidden">
                        <div id="efficiencyBar" class="h-full rounded-full bg-gradient-to-r from-emerald-500 to-cyan-400 transition-all duration-300" style="width: 91%;"></div>
                    </div>
                    <p id="vehicleSummary" class="text-[11px] text-slate-400 leading-relaxed">
                        El perfil bajo en cuña del deportivo minimiza el área frontal y mantiene el flujo de aire adherido al techo. El alerón trasero redirige el aire hacia arriba para generar agarre adicional.
                    </p>
                </div>
            </div>
        </section>

        <!-- 4. NUEVO APARTADO: INFORMACIÓN TÉCNICA DEL VEHÍCULO -->
        <section class="rounded-2xl border border-slate-800 bg-slate-900/75 p-4 sm:p-6 space-y-5">
            <!-- Encabezado de la ficha -->
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-800 pb-4">
                <div class="space-y-1">
                    <div class="flex flex-wrap items-center gap-2">
                        <span class="w-1.5 h-5 bg-sky-400 rounded-full"></span>
                        <h2 class="text-base sm:text-lg font-bold text-white" id="infoName">Deportivo GT</h2>
                        <span id="infoCategory" class="text-[10px] uppercase tracking-wider font-mono-tech px-2.5 py-0.5 rounded-full bg-cyan-500/15 text-cyan-300 border border-cyan-500/30">
                            Deportivo / Cupé
                        </span>
                    </div>
                    <p id="infoDesc" class="text-xs sm:text-sm text-slate-300 max-w-3xl">
                        Diseñado para cortar el viento a altas velocidades con un centro de gravedad bajo y carrocería perfilada que reduce la resistencia frontal y estabiliza el flujo sobre el habitáculo.
                    </p>
                </div>
                <div class="text-right font-mono-tech text-[11px] text-slate-400 bg-slate-950/70 border border-slate-800 px-3 py-2 rounded-xl">
                    <div>Carrocería: <strong id="infoBodyType" class="text-white">Cupé 2 puertas</strong></div>
                    <div>Perfil: <strong id="infoAeroClass" class="text-cyan-400">Baja resistencia / Alta carga</strong></div>
                </div>
            </div>

            <!-- Grid de Ficha Técnica + Ventajas/Retos -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
                <!-- Ficha Técnica Base -->
                <div class="lg:col-span-4 rounded-xl bg-slate-950/70 border border-slate-800 p-4 space-y-3">
                    <h3 class="text-xs font-bold uppercase tracking-wider text-slate-300 flex items-center gap-2">
                        <svg class="w-4 h-4 text-sky-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
                        </svg>
                        Ficha Técnica Base
                    </h3>
                    <div class="divide-y divide-slate-800/80 text-xs">
                        <div class="flex justify-between py-2">
                            <span class="text-slate-400">Coeficiente Cd típico</span>
                            <span id="infoCd" class="font-mono-tech font-bold text-cyan-400">0.27</span>
                        </div>
                        <div class="flex justify-between py-2">
                            <span class="text-slate-400">Área frontal (A)</span>
                            <span id="infoArea" class="font-mono-tech font-bold text-white">1.90 m²</span>
                        </div>
                        <div class="flex justify-between py-2">
                            <span class="text-slate-400">Peso aproximado</span>
                            <span id="infoWeight" class="font-mono-tech font-bold text-white">1,450 kg</span>
                        </div>
                        <div class="flex justify-between py-2">
                            <span class="text-slate-400">Vel. máxima típica</span>
                            <span id="infoTopSpeed" class="font-mono-tech font-bold text-emerald-400">310 km/h</span>
                        </div>
                        <div class="flex justify-between py-2">
                            <span class="text-slate-400">Índice Cd · A base</span>
                            <span id="infoCdA" class="font-mono-tech font-bold text-sky-400">0.51 m²</span>
                        </div>
                    </div>
                </div>

                <!-- Ventajas y Retos Aerodinámicos -->
                <div class="lg:col-span-8 grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <!-- Ventaja Principal -->
                    <div class="rounded-xl bg-emerald-950/25 border border-emerald-500/25 p-4 space-y-2.5">
                        <h3 class="text-xs font-bold uppercase tracking-wider text-emerald-400 flex items-center gap-2">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                            </svg>
                            Ventaja Aerodinámica
                        </h3>
                        <ul id="infoPros" class="space-y-2 text-xs text-slate-300 leading-relaxed list-disc list-inside marker:text-emerald-400">
                            <li>Perfil bajo en cuña que reduce el choque frontal de aire.</li>
                            <li>Difusor trasero y fondo plano que aceleran el flujo inferior.</li>
                        </ul>
                    </div>

                    <!-- Reto / Punto Débil -->
                    <div class="rounded-xl bg-rose-950/20 border border-rose-500/25 p-4 space-y-2.5">
                        <h3 class="text-xs font-bold uppercase tracking-wider text-rose-400 flex items-center gap-2">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/>
                            </svg>
                            Principal Reto / Desventaja
                        </h3>
                        <ul id="infoCons" class="space-y-2 text-xs text-slate-300 leading-relaxed list-disc list-inside marker:text-rose-400">
                            <li>Mayor ángulo en el alerón aumenta la carga pero también el arrastre y consumo.</li>
                            <li>Tomas de aire grandes para frenos y motor perturban el flujo frontal.</li>
                        </ul>
                    </div>

                    <!-- Consejo / Dato Curioso Aerodinámico -->
                    <div class="sm:col-span-2 rounded-xl bg-cyan-950/25 border border-cyan-500/25 p-4 flex items-start gap-3">
                        <div class="w-8 h-8 shrink-0 rounded-lg bg-cyan-500/15 border border-cyan-500/30 flex items-center justify-center text-cyan-400 mt-0.5">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                            </svg>
                        </div>
                        <div class="space-y-1">
                            <div class="text-[11px] font-bold uppercase tracking-wider text-cyan-400">Dato Curioso / Consejo Aerodinámico</div>
                            <p id="infoFact" class="text-xs text-slate-300 leading-relaxed">
                                A más de 200 km/h, un deportivo GT con alerón bien ajustado puede generar más de 150 kg de carga adicional en el eje trasero, equivalentes a llevar dos pasajeros extra empujando las llantas contra el asfalto.
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <script>
        /**
         * Configuración y definiciones físicas de los 8 tipos de vehículos.
         * Coordenadas normalizadas en una caja virtual (x: 0 a 1, y: 0 a 1)
         * donde y=1 es el suelo (llantas) y y=0 es la parte superior del vehículo.
         */
        const VEHICLES = {
            sports: {
                id: 'sports',
                name: 'Deportivo GT',
                category: 'Deportivo / Cupé',
                badgeClass: 'bg-cyan-500/15 text-cyan-300 border-cyan-500/30',
                bodyType: 'Cupé 2 puertas',
                aeroClass: 'Baja resistencia / Alta carga',
                weightKg: 1450,
                topSpeed: 310,
                color: '#06b6d4',
                bodyFill: '#0e2438',
                bodyStroke: '#22d3ee',
                baseCd: 0.27,
                area: 1.90,
                baseCl: 0.15,
                wingName: 'Ángulo de alerón trasero',
                wingHint: 'Aumenta la carga aerodinámica (downforce) a costa de un leve incremento en resistencia (Cd).',
                wingEffectCd: 0.0045,
                wingEffectCl: 0.032,
                turbulenceFactor: 0.35,
                maxRecommendedSpeed: 320,
                summary: 'El perfil bajo en cuña del deportivo minimiza el área frontal y mantiene el flujo de aire adherido al techo. El alerón trasero redirige el aire hacia arriba para generar agarre adicional en curvas.',
                infoDesc: 'Diseñado para cortar el viento a altas velocidades con un centro de gravedad bajo y carrocería perfilada que reduce la resistencia frontal y estabiliza el flujo sobre el habitáculo.',
                pros: [
                    'Perfil bajo en cuña que minimiza el choque frontal de aire.',
                    'Techo descendente tipo fastback que mantiene el flujo laminar.',
                    'Alerón y difusor que aumentan el agarre en curvas rápidas.'
                ],
                cons: [
                    'Más ángulo en el alerón aumenta el downforce, pero también el arrastre y consumo.',
                    'Tomas de aire grandes para enfriar motor y frenos perturban el flujo frontal.'
                ],
                fact: 'A más de 200 km/h, un deportivo GT con alerón ajustado puede generar más de 150 kg de carga extra en el eje trasero, dando estabilidad equivalente a llevar dos pasajeros empujando las llantas contra el asfalto.',
                widthFactor: 0.42,
                heightFactor: 0.22,
                groundOffset: 0.78,
                profile: [
                    {x: 0.00, y: 0.15}, {x: 0.06, y: 0.38}, {x: 0.18, y: 0.48},
                    {x: 0.32, y: 0.60}, {x: 0.48, y: 0.96}, {x: 0.64, y: 0.98},
                    {x: 0.78, y: 0.72}, {x: 0.90, y: 0.56}, {x: 0.98, y: 0.48},
                    {x: 1.00, y: 0.18}
                ],
                wheels: [{x: 0.22, r: 0.18}, {x: 0.78, r: 0.18}],
                hasSpoiler: true,
                spoilerType: 'rear_wing',
                spoilerAnchor: {x: 0.94, y: 0.64}
            },
            hypercar: {
                id: 'hypercar',
                name: 'Hiperauto (F1 / Pista)',
                category: 'Competición / Pista',
                badgeClass: 'bg-sky-500/15 text-sky-300 border-sky-500/30',
                bodyType: 'Monoplaza / Prototipo',
                aeroClass: 'Carga aerodinámica extrema',
                weightKg: 800,
                topSpeed: 350,
                color: '#38bdf8',
                bodyFill: '#0c1f3a',
                bodyStroke: '#7dd3fc',
                baseCd: 0.34,
                area: 1.50,
                baseCl: 0.95, // Enorme carga base por efecto suelo
                wingName: 'Ángulo de alerones (Del./Tras.)',
                wingHint: 'En un auto de pista/F1, los alerones sacrifican velocidad punta (más Cd) para pegar el auto al suelo.',
                wingEffectCd: 0.0080,
                wingEffectCl: 0.065,
                turbulenceFactor: 0.48,
                maxRecommendedSpeed: 320,
                summary: 'Aunque su Cd no es tan bajo como el de un eléctrico, su área frontal mínima y sus alerones masivos combinados con efecto suelo generan una carga aerodinámica extraordinaria.',
                infoDesc: 'Máxima expresión de la aerodinámica aplicada: no busca solo ser resbaladizo al viento, sino usar cada superficie (alerón delantero, fondo plano, difusor y ala trasera) para generar agarre extremo.',
                pros: [
                    'Área frontal diminuta (1.5 m²) que reduce el arrastre total pese a sus alerones.',
                    'Efecto suelo y alerones masivos que permiten tomar curvas a fuerzas G extremas.',
                    'Flujo altamente canalizado hacia el difusor trasero.'
                ],
                cons: [
                    'Coeficiente Cd elevado en configuración de pista trabada (alta carga).',
                    'Genera una estela de "aire sucio" detrás que complica seguirlo de cerca.'
                ],
                fact: 'Teóricamente, un monoplaza de Fórmula 1 a más de 240 km/h genera más carga aerodinámica (downforce) que su propio peso, por lo que podría conducir boca abajo en el techo de un túnel.',
                widthFactor: 0.44,
                heightFactor: 0.19,
                groundOffset: 0.78,
                profile: [
                    {x: 0.00, y: 0.12}, {x: 0.08, y: 0.28}, {x: 0.26, y: 0.44},
                    {x: 0.42, y: 0.56}, {x: 0.52, y: 0.98}, {x: 0.62, y: 0.96},
                    {x: 0.76, y: 0.68}, {x: 0.92, y: 0.50}, {x: 1.00, y: 0.20}
                ],
                wheels: [{x: 0.19, r: 0.24}, {x: 0.80, r: 0.24}],
                hasSpoiler: true,
                spoilerType: 'f1_wings',
                spoilerAnchor: {x: 0.94, y: 0.72},
                frontWingAnchor: {x: 0.03, y: 0.16}
            },
            sedan: {
                id: 'sedan',
                name: 'Sedán Moderno',
                category: 'Auto Común',
                badgeClass: 'bg-emerald-500/15 text-emerald-300 border-emerald-500/30',
                bodyType: 'Sedán 3 volúmenes',
                aeroClass: 'Equilibrado / Uso diario',
                weightKg: 1380,
                topSpeed: 210,
                color: '#10b981',
                bodyFill: '#0d2620',
                bodyStroke: '#34d399',
                baseCd: 0.29,
                area: 2.20,
                baseCl: -0.05,
                wingName: 'Ángulo de spoiler trasero',
                wingHint: 'Un pequeño spoiler trasero reduce la sustentación y estabiliza la estela del maletero.',
                wingEffectCd: 0.0022,
                wingEffectCl: 0.015,
                turbulenceFactor: 0.52,
                maxRecommendedSpeed: 220,
                summary: 'Un sedán moderno ofrece un excelente equilibrio entre habitabilidad, cajuela independiente y eficiencia en carretera. El desprendimiento del aire ocurre detrás del medallón trasero.',
                infoDesc: 'La arquitectura de tres volúmenes (cofre, cabina y cajuela) permite una caída progresiva del techo que suaviza la estela trasera frente a carrocerías más cuadradas.',
                pros: [
                    'Buen compromiso entre espacio para 5 pasajeros y bajo consumo en autopista.',
                    'Poca área frontal comparada con SUVs o camionetas.',
                    'Estabilidad predecible a velocidades legales de carretera.'
                ],
                cons: [
                    'Ligera tendencia a la sustentación (lift) trasera sin spoiler.',
                    'Los espejos retrovisores y llantas generan turbulencia lateral.'
                ],
                fact: 'Conducir un sedán con las ventanas completamente abiertas a 100 km/h puede aumentar el consumo de combustible entre un 8% y un 15% debido a la turbulencia interna.',
                widthFactor: 0.42,
                heightFactor: 0.28,
                groundOffset: 0.78,
                profile: [
                    {x: 0.00, y: 0.18}, {x: 0.04, y: 0.45}, {x: 0.20, y: 0.52},
                    {x: 0.30, y: 0.58}, {x: 0.44, y: 0.96}, {x: 0.68, y: 0.97},
                    {x: 0.80, y: 0.60}, {x: 0.96, y: 0.52}, {x: 1.00, y: 0.20}
                ],
                wheels: [{x: 0.21, r: 0.16}, {x: 0.79, r: 0.16}],
                hasSpoiler: true,
                spoilerType: 'lip_spoiler',
                spoilerAnchor: {x: 0.95, y: 0.55}
            },
            hatchback: {
                id: 'hatchback',
                name: 'Hatchback Compacto',
                category: 'Auto Común',
                badgeClass: 'bg-teal-500/15 text-teal-300 border-teal-500/30',
                bodyType: 'Compacto 5 puertas',
                aeroClass: 'Urbano / Cola corta',
                weightKg: 1180,
                topSpeed: 190,
                color: '#14b8a6',
                bodyFill: '#0b2626',
                bodyStroke: '#2dd4bf',
                baseCd: 0.35,
                area: 2.15,
                baseCl: -0.07,
                wingName: 'Ángulo de alerón de techo',
                wingHint: 'En un hatchback, un pequeño alerón superior ayuda a cortar el flujo y reducir el vórtice en el portón.',
                wingEffectCd: -0.0008,
                wingEffectCl: 0.010,
                turbulenceFactor: 0.72,
                maxRecommendedSpeed: 200,
                summary: 'Su carrocería compacta es ideal para la ciudad, pero el corte vertical en la parte trasera impide que el aire se reúna suavemente, creando una estela turbulenta más amplia que un sedán.',
                infoDesc: 'Vehículo versátil de dos volúmenes cuya parte trasera prácticamente vertical prioriza el volumen de carga en poco largo total, sacrificando eficiencia aerodinámica en autopista.',
                pros: [
                    'Peso contenido y tamaño compacto que favorecen la eficiencia en ciudad.',
                    'Alerón de techo bien diseñado puede limpiar ligeramente el flujo trasero.'
                ],
                cons: [
                    'El portón trasero vertical provoca desprendimiento brusco del aire y baja presión.',
                    'La turbulencia trasera suele ensuciar rápidamente el medallón con lluvia o polvo.'
                ],
                fact: 'Por esa razón casi todos los hatchbacks llevan limpiaparabrisas trasero: el remolino de baja presión detrás del auto succiona agua y suciedad del pavimento directamente hacia el cristal.',
                widthFactor: 0.38,
                heightFactor: 0.30,
                groundOffset: 0.78,
                profile: [
                    {x: 0.00, y: 0.18}, {x: 0.04, y: 0.45}, {x: 0.19, y: 0.52},
                    {x: 0.30, y: 0.58}, {x: 0.45, y: 0.96}, {x: 0.84, y: 0.95},
                    {x: 0.97, y: 0.56}, {x: 1.00, y: 0.20}
                ],
                wheels: [{x: 0.22, r: 0.16}, {x: 0.80, r: 0.16}],
                hasSpoiler: true,
                spoilerType: 'suv_visor',
                spoilerAnchor: {x: 0.84, y: 0.95}
            },
            ev: {
                id: 'ev',
                name: 'Eléctrico Aerodinámico',
                category: 'Auto Común / EV',
                badgeClass: 'bg-lime-500/15 text-lime-300 border-lime-500/30',
                bodyType: 'Fastback / Gota de agua',
                aeroClass: 'Ultra eficiente (Bajo Cd)',
                weightKg: 1950,
                topSpeed: 230,
                color: '#84cc16',
                bodyFill: '#182410',
                bodyStroke: '#a3e635',
                baseCd: 0.21,
                area: 2.20,
                baseCl: 0.02,
                wingName: 'Ángulo de labio aerodinámico',
                wingHint: 'Su silueta en gota de agua y cola tipo Kamm ya están optimizadas para máxima autonomía.',
                wingEffectCd: 0.0018,
                wingEffectCl: 0.012,
                turbulenceFactor: 0.28,
                maxRecommendedSpeed: 240,
                summary: 'Diseñado alrededor de la autonomía eléctrica: parrilla frontal cerrada, manijas ocultas, rines aerodinámicos, piso plano y una silueta en forma de gota que logra un Cd excepcional.',
                infoDesc: 'Cada kilómetro de batería cuenta. Por ello, los EVs modernos emplean soluciones de aerodinámica activa y una caída de techo continua para minimizar el rozamiento con el aire.',
                pros: [
                    'Parrilla cerrada que evita que el aire entre y se frene en el vano motor.',
                    'Silueta continua en gota de agua y suelo totalmente plano.',
                    'Estela turbulenta mínima, ideal para autopistas.'
                ],
                cons: [
                    'Mayor peso por el paquete de baterías (afecta aceleración y frenada).',
                    'Los neumáticos eco/aero sacrifican ligeramente el agarre extremo.'
                ],
                fact: 'En un auto eléctrico, reducir el coeficiente de arrastre (Cd) en tan solo 0.01 puntos puede sumar entre 5 y 8 kilómetros extra de autonomía real en carretera.',
                widthFactor: 0.43,
                heightFactor: 0.27,
                groundOffset: 0.78,
                profile: [
                    {x: 0.00, y: 0.16}, {x: 0.05, y: 0.36}, {x: 0.16, y: 0.50},
                    {x: 0.34, y: 0.74}, {x: 0.52, y: 0.98}, {x: 0.70, y: 0.92},
                    {x: 0.86, y: 0.70}, {x: 0.98, y: 0.48}, {x: 1.00, y: 0.18}
                ],
                wheels: [{x: 0.21, r: 0.17}, {x: 0.79, r: 0.17}],
                hasSpoiler: true,
                spoilerType: 'lip_spoiler',
                spoilerAnchor: {x: 0.95, y: 0.52}
            },
            suv: {
                id: 'suv',
                name: 'SUV Familiar',
                category: 'Camioneta / SUV',
                badgeClass: 'bg-amber-500/15 text-amber-300 border-amber-500/30',
                bodyType: 'SUV 5 puertas',
                aeroClass: 'Alta área frontal',
                weightKg: 1890,
                topSpeed: 200,
                color: '#f59e0b',
                bodyFill: '#291e0b',
                bodyStroke: '#fbbf24',
                baseCd: 0.39,
                area: 2.90,
                baseCl: -0.08,
                wingName: 'Ángulo de visera / deflector trasero',
                wingHint: 'Ayuda a dirigir el aire de la parte superior hacia abajo para reducir levemente la estela trasera.',
                wingEffectCd: -0.0012,
                wingEffectCl: 0.008,
                turbulenceFactor: 0.78,
                maxRecommendedSpeed: 200,
                summary: 'Su frente más alto y vertical genera una zona de alta presión frontal. Al terminar abruptamente en la parte trasera, crea un vacío con vórtices considerables que aumentan la resistencia.',
                infoDesc: 'Las SUVs priorizan altura libre al suelo, visibilidad y espacio interior. Esto incrementa tanto su área frontal (A) como su coeficiente Cd frente a un sedán.',
                pros: [
                    'Excelente espacio interior, altura de manejo y versatilidad.',
                    'Los bajos suelen estar protegidos para terrenos irregulares.'
                ],
                cons: [
                    'Su área frontal (2.9 m²) multiplica drásticamente la resistencia a partir de 100 km/h.',
                    'Barras de techo o portaequipajes empeoran mucho su Cd.'
                ],
                fact: 'Llevar un portaequipajes vacío en el techo de una SUV a 120 km/h puede incrementar el consumo de combustible hasta en un 15%, y con carga hasta un 25%.',
                widthFactor: 0.43,
                heightFactor: 0.35,
                groundOffset: 0.78,
                profile: [
                    {x: 0.00, y: 0.22}, {x: 0.03, y: 0.56}, {x: 0.24, y: 0.60},
                    {x: 0.35, y: 0.96}, {x: 0.92, y: 0.96}, {x: 0.98, y: 0.58},
                    {x: 1.00, y: 0.22}
                ],
                wheels: [{x: 0.21, r: 0.15}, {x: 0.78, r: 0.15}],
                hasSpoiler: true,
                spoilerType: 'suv_visor',
                spoilerAnchor: {x: 0.92, y: 0.96}
            },
            pickup: {
                id: 'pickup',
                name: 'Pickup 4x4',
                category: 'Camioneta / Utilitaria',
                badgeClass: 'bg-orange-500/15 text-orange-300 border-orange-500/30',
                bodyType: 'Doble cabina + Batea',
                aeroClass: 'Estela compleja en batea',
                weightKg: 2150,
                topSpeed: 185,
                color: '#f97316',
                bodyFill: '#29160a',
                bodyStroke: '#fb923c',
                baseCd: 0.45,
                area: 3.30,
                baseCl: -0.06,
                wingName: 'Deflector / Cubre-batea',
                wingHint: 'Un deflector de cabina o cubierta de batea suaviza la entrada de aire y reduce el vórtice interno.',
                wingEffectCd: -0.0018,
                wingEffectCl: 0.006,
                turbulenceFactor: 0.90,
                maxRecommendedSpeed: 185,
                summary: 'Frente alto y robusto seguido de una caída abrupta hacia la batea trasera abierta. Esto genera un remolino constante dentro de la caja de carga que actúa como un "freno de aire".',
                infoDesc: 'Construida para trabajo pesado y tracción 4x4. Su combinación de gran área frontal (3.3 m²) y discontinuidad entre la cabina y la batea la hace muy sensible al viento en carretera.',
                pros: [
                    'Gran capacidad de carga y despeje del suelo para terrenos difíciles.',
                    'Una tapa rígida o flexible en la batea puede reducir el Cd entre un 5% y 8%.'
                ],
                cons: [
                    'El aire se atrapa y gira dentro de la batea generando un vórtice de baja presión.',
                    'Alta resistencia frontal que penaliza el consumo por encima de 110 km/h.'
                ],
                fact: 'Contrario al mito popular, conducir una pickup con la tapa trasera de la batea ABAJO no ahorra combustible: llevarla ARRIBA forma una burbuja de aire que gira y ayuda a que el flujo superior resbale sobre ella.',
                widthFactor: 0.46,
                heightFactor: 0.36,
                groundOffset: 0.78,
                profile: [
                    {x: 0.00, y: 0.22}, {x: 0.03, y: 0.56}, {x: 0.22, y: 0.58},
                    {x: 0.32, y: 0.96}, {x: 0.56, y: 0.96}, {x: 0.58, y: 0.56},
                    {x: 0.98, y: 0.56}, {x: 1.00, y: 0.22}
                ],
                wheels: [{x: 0.20, r: 0.16}, {x: 0.80, r: 0.16}],
                hasSpoiler: true,
                spoilerType: 'pickup_lip',
                spoilerAnchor: {x: 0.56, y: 0.96}
            },
            truck: {
                id: 'truck',
                name: 'Camión de Carga (Tráiler)',
                category: 'Comercial / Pesado',
                badgeClass: 'bg-rose-500/15 text-rose-300 border-rose-500/30',
                bodyType: 'Tractocamión + Caja seca',
                aeroClass: 'Gran área frontal / Alto arrastre',
                weightKg: 16500,
                topSpeed: 115,
                color: '#f43f5e',
                bodyFill: '#2b0f17',
                bodyStroke: '#fb7185',
                baseCd: 0.70,
                area: 8.50,
                baseCl: -0.10,
                wingName: 'Deflector aerodinámico de techo',
                wingHint: 'En camiones, un deflector bien ajustado REDUCE significativamente el Cd al evitar que el aire choque contra la caja.',
                wingEffectCd: -0.0042,
                wingEffectCl: 0.005,
                turbulenceFactor: 1.0,
                maxRecommendedSpeed: 130,
                summary: 'Gran área frontal y geometría de caja recta. Sin deflector de techo, el aire choca de frente contra el remolque disparando el consumo. La estela trasera es enorme y muy turbulenta.',
                infoDesc: 'En el transporte de carga pesada, más del 50% del combustible consumido en carretera se destina únicamente a vencer la resistencia aerodinámica del aire.',
                pros: [
                    'Capacidad volumétrica máxima gracias a su diseño de caja rectangular.',
                    'Un deflector de techo bien calibrado reduce hasta un 15% el consumo en ruta.'
                ],
                cons: [
                    'Área frontal masiva (8.5 m²), casi 4 veces la de un sedán.',
                    'Enorme zona de vacío y turbulencia detrás del remolque.'
                ],
                fact: 'Las "colas de barco" plegables y los faldones laterales que se ven en tráilers modernos pueden ahorrar miles de litros de diésel al año por camión al reducir la estela trasera.',
                widthFactor: 0.48,
                heightFactor: 0.48,
                groundOffset: 0.78,
                profile: [
                    {x: 0.00, y: 0.18}, {x: 0.02, y: 0.52}, {x: 0.14, y: 0.54},
                    {x: 0.22, y: 0.80}, {x: 0.32, y: 0.80}, {x: 0.33, y: 0.98},
                    {x: 0.99, y: 0.98}, {x: 1.00, y: 0.18}
                ],
                wheels: [{x: 0.16, r: 0.10}, {x: 0.46, r: 0.10}, {x: 0.82, r: 0.10}, {x: 0.91, r: 0.10}],
                hasSpoiler: true,
                spoilerType: 'truck_deflector',
                spoilerAnchor: {x: 0.22, y: 0.80}
            }
        };

        // Estado global de la simulación
        const state = {
            vehicleId: 'sports',
            speedKmh: 120,
            wingAngle: 15,
            wingEnabled: true,
            showStreamlines: true,
            showTurbulence: true,
            showVectors: true,
            isPaused: false,
            rho: 1.225 // Densidad del aire al nivel del mar (kg/m³)
        };

        // Referencias DOM
        const canvas = document.getElementById('windTunnelCanvas');
        const ctx = canvas.getContext('2d');

        const speedSlider = document.getElementById('speedSlider');
        const wingSlider = document.getElementById('wingSlider');
        const toggleWing = document.getElementById('toggleWing');
        const toggleStreamlines = document.getElementById('toggleStreamlines');
        const toggleTurbulence = document.getElementById('toggleTurbulence');
        const toggleVectors = document.getElementById('toggleVectors');
        const btnPause = document.getElementById('btnPause');
        const btnReset = document.getElementById('btnReset');

        // Variables de tamaño de canvas
        let width = 0;
        let height = 0;
        let animationFrameId = null;

        // Sistema de partículas de flujo de aire
        const NUM_PARTICLES = 240;
        const particles = [];

        // Sistema de vórtices en la estela trasera
        const NUM_WAKE_PARTICLES = 65;
        const wakeParticles = [];

        // Redimensionar canvas de forma responsiva
        function resizeCanvas() {
            const rect = canvas.parentElement.getBoundingClientRect();
            const dpr = Math.min(window.devicePixelRatio || 1, 2);
            width = rect.width;
            height = rect.height;
            canvas.width = width * dpr;
            canvas.height = height * dpr;
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        }

        // Obtener el rectángulo actual del vehículo en píxeles
        function getVehicleBounds() {
            const v = VEHICLES[state.vehicleId];
            const vw = width * v.widthFactor;
            const vh = height * v.heightFactor;
            const vx = width * 0.20;
            const vy = height * v.groundOffset - vh;
            return { x: vx, y: vy, w: vw, h: vh, groundY: height * v.groundOffset };
        }

        // Interpolar la altura del perfil del vehículo en una posición X en píxeles
        function getProfileYAtX(px, bounds, v) {
            const relX = (px - bounds.x) / bounds.w;
            if (relX < 0 || relX > 1) return null;

            const prof = v.profile;
            for (let i = 0; i < prof.length - 1; i++) {
                const p1 = prof[i];
                const p2 = prof[i + 1];
                if (relX >= p1.x && relX <= p2.x) {
                    const t = (relX - p1.x) / (p2.x - p1.x || 1);
                    const yNorm = p1.y + (p2.y - p1.y) * t;
                    return bounds.groundY - yNorm * bounds.h;
                }
            }
            return null;
        }

        // Inicializar partículas de aire
        function initParticles() {
            particles.length = 0;
            for (let i = 0; i < NUM_PARTICLES; i++) {
                particles.push({
                    x: Math.random() * width,
                    y: Math.random() * (height * 0.77),
                    baseY: Math.random() * (height * 0.77),
                    vx: 0,
                    vy: 0,
                    speedMult: 0.9 + Math.random() * 0.2,
                    history: [],
                    maxHistory: 8 + Math.floor(Math.random() * 8)
                });
            }

            wakeParticles.length = 0;
            for (let i = 0; i < NUM_WAKE_PARTICLES; i++) {
                wakeParticles.push(createWakeParticle(true));
            }
        }

        function createWakeParticle(randomX = false) {
            const bounds = getVehicleBounds();
            return {
                x: bounds.x + bounds.w + (randomX ? Math.random() * (width * 0.35) : 0),
                y: bounds.y + Math.random() * bounds.h,
                life: randomX ? Math.random() : 1,
                radius: 4 + Math.random() * 14,
                phase: Math.random() * Math.PI * 2
            };
        }

        // Calcular métricas aerodinámicas reales
        function computePhysics() {
            const v = VEHICLES[state.vehicleId];
            const speedMs = state.speedKmh / 3.6;

            let cd = v.baseCd;
            let cl = v.baseCl;

            if (state.wingEnabled) {
                cd += v.wingEffectCd * state.wingAngle;
                cl += v.wingEffectCl * state.wingAngle;
            }

            // Limites físicos razonables
            cd = Math.max(0.22, cd);

            // Fuerza de arrastre: Fd = 0.5 * rho * v^2 * Cd * A (Newtons)
            const dragN = 0.5 * state.rho * speedMs * speedMs * cd * v.area;
            const dragKgf = dragN / 9.80665;

            // Potencia necesaria para vencer el aire: P = Fd * v (Watts)
            const powerWatts = dragN * speedMs;
            const powerKw = powerWatts / 1000;
            const powerHp = powerWatts / 745.7;

            // Carga aerodinámica / Downforce (Newtons -> kgf)
            const downforceN = 0.5 * state.rho * speedMs * speedMs * cl * v.area;
            const downforceKgf = downforceN / 9.80665;

            // Arrastre efectivo Cd * A
            const cdA = cd * v.area;

            // Eficiencia relativa comparada con el peor caso (camión Cd*A ~ 6.0)
            const effRaw = Math.max(5, Math.min(99, 100 - (cdA / 6.5) * 90));

            return { cd, cl, dragN, dragKgf, powerKw, powerHp, downforceKgf, cdA, speedMs, effRaw, area: v.area };
        }

        // Actualizar la interfaz de telemetría
        function updateUI() {
            const v = VEHICLES[state.vehicleId];
            const p = computePhysics();

            document.getElementById('hudSpeed').textContent = `${state.speedKmh} km/h`;
            document.getElementById('speedValue').textContent = state.speedKmh;
            document.getElementById('speedMs').textContent = `(${p.speedMs.toFixed(1)} m/s)`;
            document.getElementById('wingValue').textContent = state.wingEnabled ? state.wingAngle : 0;

            document.getElementById('vehicleBadge').textContent = v.name;
            document.getElementById('wingLabel').textContent = v.wingName;
            document.getElementById('wingHint').textContent = v.wingHint;
            document.getElementById('vehicleSummary').textContent = v.summary;

            document.getElementById('metricCd').textContent = p.cd.toFixed(2);
            document.getElementById('metricCdBase').textContent = `Base: ${v.baseCd.toFixed(2)}`;
            document.getElementById('metricArea').textContent = p.area.toFixed(2);
            document.getElementById('metricDrag').textContent = Math.round(p.dragN).toLocaleString('es-MX');
            document.getElementById('metricDragKgf').textContent = `${p.dragKgf.toFixed(1)} kgf de freno`;
            document.getElementById('metricPowerHp').textContent = p.powerHp.toFixed(1);
            document.getElementById('metricPowerKw').textContent = `${p.powerKw.toFixed(1)} kW requeridos`;

            const dfEl = document.getElementById('metricDownforce');
            const dfLabel = document.getElementById('metricDownforceLabel');
            dfEl.textContent = p.downforceKgf.toFixed(1);
            if (p.downforceKgf >= 0) {
                dfEl.className = 'text-emerald-400';
                dfLabel.textContent = 'Empuje hacia el suelo (agarre)';
            } else {
                dfEl.className = 'text-amber-400';
                dfLabel.textContent = 'Sustentación (tiende a elevarse)';
            }

            document.getElementById('metricCdA').textContent = p.cdA.toFixed(2);

            const effBar = document.getElementById('efficiencyBar');
            const effText = document.getElementById('efficiencyText');
            effBar.style.width = `${p.effRaw.toFixed(0)}%`;

            if (p.effRaw >= 75) {
                effText.textContent = `Alta (${p.effRaw.toFixed(0)}%)`;
                effText.className = 'font-mono-tech font-bold text-emerald-400';
                effBar.className = 'h-full rounded-full bg-gradient-to-r from-emerald-500 to-cyan-400 transition-all duration-300';
            } else if (p.effRaw >= 45) {
                effText.textContent = `Media (${p.effRaw.toFixed(0)}%)`;
                effText.className = 'font-mono-tech font-bold text-amber-400';
                effBar.className = 'h-full rounded-full bg-gradient-to-r from-amber-500 to-yellow-400 transition-all duration-300';
            } else {
                effText.textContent = `Baja (${p.effRaw.toFixed(0)}%)`;
                effText.className = 'font-mono-tech font-bold text-rose-400';
                effBar.className = 'h-full rounded-full bg-gradient-to-r from-rose-600 to-orange-400 transition-all duration-300';
            }

            // Actualizar nuevo apartado de Información del Vehículo
            document.getElementById('infoName').textContent = v.name;
            const catBadge = document.getElementById('infoCategory');
            catBadge.textContent = v.category;
            catBadge.className = `text-[10px] uppercase tracking-wider font-mono-tech px-2.5 py-0.5 rounded-full border ${v.badgeClass}`;
            document.getElementById('infoDesc').textContent = v.infoDesc;
            document.getElementById('infoBodyType').textContent = v.bodyType;
            document.getElementById('infoAeroClass').textContent = v.aeroClass;
            document.getElementById('infoCd').textContent = v.baseCd.toFixed(2);
            document.getElementById('infoArea').textContent = `${v.area.toFixed(2)} m²`;
            document.getElementById('infoWeight').textContent = `${v.weightKg.toLocaleString('es-MX')} kg`;
            document.getElementById('infoTopSpeed').textContent = `${v.topSpeed} km/h`;
            document.getElementById('infoCdA').textContent = `${(v.baseCd * v.area).toFixed(2)} m²`;
            document.getElementById('infoFact').textContent = v.fact;

            const prosEl = document.getElementById('infoPros');
            prosEl.innerHTML = v.pros.map(item => `<li>${item}</li>`).join('');

            const consEl = document.getElementById('infoCons');
            consEl.innerHTML = v.cons.map(item => `<li>${item}</li>`).join('');
        }

        // Dibujar rejilla técnica de fondo del túnel de viento
        function drawTunnelGrid(groundY) {
            ctx.save();
            ctx.strokeStyle = 'rgba(30, 41, 59, 0.45)';
            ctx.lineWidth = 1;

            const step = 40;
            for (let x = 0; x < width; x += step) {
                ctx.beginPath();
                ctx.moveTo(x, 0);
                ctx.lineTo(x, groundY);
                ctx.stroke();
            }
            for (let y = 0; y < groundY; y += step) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(width, y);
                ctx.stroke();
            }

            // Suelo / Pista del túnel de viento
            const roadGrad = ctx.createLinearGradient(0, groundY, 0, height);
            roadGrad.addColorStop(0, '#0f172a');
            roadGrad.addColorStop(1, '#020617');
            ctx.fillStyle = roadGrad;
            ctx.fillRect(0, groundY, width, height - groundY);

            // Línea de horizonte de la pista
            ctx.strokeStyle = '#38bdf8';
            ctx.lineWidth = 1.5;
            ctx.globalAlpha = 0.45;
            ctx.beginPath();
            ctx.moveTo(0, groundY);
            ctx.lineTo(width, groundY);
            ctx.stroke();
            ctx.restore();
        }

        // Dibujar mapa de turbulencia / estela de baja presión detrás del vehículo
        function drawTurbulenceWake(bounds, v) {
            if (!state.showTurbulence || state.speedKmh < 5) return;

            const speedRatio = Math.min(state.speedKmh / 200, 1.3);
            const wakeLen = bounds.w * (0.35 + v.turbulenceFactor * 0.75) * (0.5 + 0.5 * speedRatio);

            ctx.save();
            // Gradiente de depresión detrás del vehículo
            const grad = ctx.createLinearGradient(bounds.x + bounds.w * 0.9, 0, bounds.x + bounds.w + wakeLen, 0);
            grad.addColorStop(0, `rgba(244, 63, 94, ${0.28 * v.turbulenceFactor})`);
            grad.addColorStop(0.5, `rgba(245, 158, 11, ${0.14 * v.turbulenceFactor})`);
            grad.addColorStop(1, 'rgba(244, 63, 94, 0)');

            ctx.fillStyle = grad;
            ctx.beginPath();
            ctx.moveTo(bounds.x + bounds.w * 0.92, bounds.y + bounds.h * 0.1);
            ctx.lineTo(bounds.x + bounds.w + wakeLen, bounds.y - bounds.h * 0.12 * v.turbulenceFactor);
            ctx.lineTo(bounds.x + bounds.w + wakeLen, bounds.groundY - 4);
            ctx.lineTo(bounds.x + bounds.w * 0.92, bounds.groundY - 4);
            ctx.closePath();
            ctx.fill();

            // Partículas giratorias en la estela
            for (let i = 0; i < wakeParticles.length; i++) {
                const wp = wakeParticles[i];
                if (!state.isPaused) {
                    wp.x += (1.2 + state.speedKmh * 0.025) * (0.6 + 0.4 * v.turbulenceFactor);
                    wp.phase += 0.12 * (0.5 + speedRatio);
                    wp.y += Math.sin(wp.phase) * (1.8 * v.turbulenceFactor);
                    wp.life -= 0.015;
                    if (wp.life <= 0 || wp.x > bounds.x + bounds.w + wakeLen + 30) {
                        wakeParticles[i] = createWakeParticle(false);
                    }
                }
                const alpha = Math.max(0, wp.life * 0.25 * v.turbulenceFactor);
                ctx.fillStyle = `rgba(244, 63, 94, ${alpha})`;
                ctx.beginPath();
                ctx.arc(wp.x, wp.y, wp.radius * (1.2 - wp.life * 0.5), 0, Math.PI * 2);
                ctx.fill();
            }
            ctx.restore();
        }

        // Actualizar y dibujar líneas de flujo de aire (streamlines)
        function drawStreamlines(bounds, v) {
            if (!state.showStreamlines) return;

            const baseSpeed = state.speedKmh * 0.065; // píxeles por frame

            ctx.save();
            ctx.lineWidth = 1.6;
            ctx.lineCap = 'round';

            for (let i = 0; i < particles.length; i++) {
                const p = particles[i];

                if (!state.isPaused && state.speedKmh > 0) {
                    let vx = baseSpeed * p.speedMult;
                    let vy = 0;
                    let localBoost = 1;
                    let inWake = false;

                    // Distancia horizontal respecto al frente del vehículo
                    const distFromFront = p.x - bounds.x;
                    const distFromRear = p.x - (bounds.x + bounds.w);

                    // 1. Deflexión suave antes y sobre el vehículo
                    if (distFromFront > -bounds.w * 0.25 && distFromRear < bounds.w * 0.12) {
                        const profY = getProfileYAtX(Math.max(bounds.x, Math.min(bounds.x + bounds.w, p.x)), bounds, v);
                        const safeTargetY = (profY !== null ? profY : bounds.y + bounds.h * 0.5) - 10;

                        if (p.y > safeTargetY - 45) {
                            const influence = Math.max(0, 1 - (safeTargetY - p.y) / 90);
                            if (p.y > safeTargetY) {
                                // Empujar hacia arriba sobre la carrocería
                                vy -= (p.y - safeTargetY) * 0.32 + 1.8;
                                vx *= 1.15;
                                localBoost = 1.45;
                            } else {
                                // Desviación anticipada
                                vy -= influence * (baseSpeed * 0.25);
                                vx *= (1 + influence * 0.28);
                                localBoost = 1 + influence * 0.45;
                            }
                        }
                    } else if (distFromRear >= 0 && distFromRear < bounds.w * (0.4 + v.turbulenceFactor * 0.8)) {
                        // 2. Estela turbulenta detrás del vehículo
                        if (p.y > bounds.y - 10 && p.y < bounds.groundY - 4) {
                            inWake = true;
                            const turb = v.turbulenceFactor * (1 - distFromRear / (bounds.w * 1.2));
                            vy += Math.sin(p.x * 0.08 + p.baseY) * (baseSpeed * 0.42 * turb);
                            vx *= (0.72 + 0.18 * (1 - turb));
                            localBoost = 0.6;
                        } else {
                            // Tendencia a regresar a su altura original
                            vy += (p.baseY - p.y) * 0.03;
                        }
                    } else {
                        // Flujo laminar libre
                        vy += (p.baseY - p.y) * 0.02;
                    }

                    p.x += vx;
                    p.y += vy;

                    // Evitar que atraviese el suelo
                    if (p.y > bounds.groundY - 4) {
                        p.y = bounds.groundY - 4;
                    }
                    if (p.y < 6) {
                        p.y = 6;
                    }

                    // Guardar rastro para dibujar línea fluida
                    p.history.push({ x: p.x, y: p.y, boost: localBoost, wake: inWake });
                    if (p.history.length > p.maxHistory) {
                        p.history.shift();
                    }

                    // Reiniciar al salir de la pantalla
                    if (p.x > width + 20) {
                        p.x = -20 - Math.random() * 40;
                        p.baseY = Math.random() * (bounds.groundY - 14) + 6;
                        p.y = p.baseY;
                        p.history = [];
                    }
                }

                // Dibujar el rastro con color según velocidad/turbulencia
                if (p.history.length > 1) {
                    const last = p.history[p.history.length - 1];
                    let strokeColor = 'rgba(56, 189, 248, 0.55)'; // Azul laminar
                    if (last.wake) {
                        strokeColor = 'rgba(244, 63, 94, 0.72)'; // Rojo turbulencia
                    } else if (last.boost > 1.32) {
                        strokeColor = 'rgba(16, 185, 129, 0.85)'; // Verde acelerado
                    } else if (last.boost > 1.12) {
                        strokeColor = 'rgba(34, 211, 238, 0.78)'; // Cian rápido
                    }

                    ctx.strokeStyle = strokeColor;
                    ctx.beginPath();
                    ctx.moveTo(p.history[0].x, p.history[0].y);
                    for (let j = 1; j < p.history.length; j++) {
                        ctx.lineTo(p.history[j].x, p.history[j].y);
                    }
                    ctx.stroke();
                }
            }
            ctx.restore();
        }

        // Dibujar el vehículo, sus ruedas y el alerón/deflector
        function drawVehicle(bounds, v) {
            ctx.save();

            // Sombra de contacto en el suelo
            ctx.fillStyle = 'rgba(0, 0, 0, 0.65)';
            ctx.beginPath();
            ctx.ellipse(bounds.x + bounds.w * 0.5, bounds.groundY, bounds.w * 0.52, 6, 0, 0, Math.PI * 2);
            ctx.fill();

            // Carrocería principal
            ctx.fillStyle = v.bodyFill;
            ctx.strokeStyle = v.bodyStroke;
            ctx.lineWidth = 2.2;
            ctx.shadowColor = v.bodyStroke;
            ctx.shadowBlur = 12;

            ctx.beginPath();
            v.profile.forEach((pt, idx) => {
                const px = bounds.x + pt.x * bounds.w;
                const py = bounds.groundY - pt.y * bounds.h;
                if (idx === 0) ctx.moveTo(px, py);
                else ctx.lineTo(px, py);
            });
            ctx.closePath();
            ctx.fill();
            ctx.stroke();

            ctx.shadowBlur = 0;

            // Ventanas estilizadas sutiles para dar realismo
            ctx.fillStyle = 'rgba(148, 163, 184, 0.14)';
            if (v.id === 'sports') {
                ctx.beginPath();
                ctx.moveTo(bounds.x + bounds.w * 0.34, bounds.groundY - bounds.h * 0.61);
                ctx.lineTo(bounds.x + bounds.w * 0.49, bounds.groundY - bounds.h * 0.90);
                ctx.lineTo(bounds.x + bounds.w * 0.68, bounds.groundY - bounds.h * 0.85);
                ctx.lineTo(bounds.x + bounds.w * 0.72, bounds.groundY - bounds.h * 0.61);
                ctx.closePath();
                ctx.fill();
            } else if (v.id === 'hypercar') {
                // Cúpula/cabina baja del hiperauto
                ctx.beginPath();
                ctx.moveTo(bounds.x + bounds.w * 0.43, bounds.groundY - bounds.h * 0.60);
                ctx.lineTo(bounds.x + bounds.w * 0.52, bounds.groundY - bounds.h * 0.92);
                ctx.lineTo(bounds.x + bounds.w * 0.64, bounds.groundY - bounds.h * 0.86);
                ctx.lineTo(bounds.x + bounds.w * 0.69, bounds.groundY - bounds.h * 0.60);
                ctx.closePath();
                ctx.fill();
            } else if (v.id === 'sedan') {
                ctx.beginPath();
                ctx.moveTo(bounds.x + bounds.w * 0.32, bounds.groundY - bounds.h * 0.60);
                ctx.lineTo(bounds.x + bounds.w * 0.45, bounds.groundY - bounds.h * 0.90);
                ctx.lineTo(bounds.x + bounds.w * 0.67, bounds.groundY - bounds.h * 0.90);
                ctx.lineTo(bounds.x + bounds.w * 0.76, bounds.groundY - bounds.h * 0.60);
                ctx.closePath();
                ctx.fill();
            } else if (v.id === 'hatchback') {
                ctx.beginPath();
                ctx.moveTo(bounds.x + bounds.w * 0.32, bounds.groundY - bounds.h * 0.60);
                ctx.lineTo(bounds.x + bounds.w * 0.46, bounds.groundY - bounds.h * 0.90);
                ctx.lineTo(bounds.x + bounds.w * 0.81, bounds.groundY - bounds.h * 0.89);
                ctx.lineTo(bounds.x + bounds.w * 0.89, bounds.groundY - bounds.h * 0.60);
                ctx.closePath();
                ctx.fill();
            } else if (v.id === 'ev') {
                ctx.beginPath();
                ctx.moveTo(bounds.x + bounds.w * 0.30, bounds.groundY - bounds.h * 0.64);
                ctx.lineTo(bounds.x + bounds.w * 0.51, bounds.groundY - bounds.h * 0.92);
                ctx.lineTo(bounds.x + bounds.w * 0.74, bounds.groundY - bounds.h * 0.82);
                ctx.lineTo(bounds.x + bounds.w * 0.82, bounds.groundY - bounds.h * 0.64);
                ctx.closePath();
                ctx.fill();
            } else if (v.id === 'suv') {
                ctx.beginPath();
                ctx.moveTo(bounds.x + bounds.w * 0.27, bounds.groundY - bounds.h * 0.63);
                ctx.lineTo(bounds.x + bounds.w * 0.36, bounds.groundY - bounds.h * 0.90);
                ctx.lineTo(bounds.x + bounds.w * 0.89, bounds.groundY - bounds.h * 0.90);
                ctx.lineTo(bounds.x + bounds.w * 0.92, bounds.groundY - bounds.h * 0.63);
                ctx.closePath();
                ctx.fill();
            } else if (v.id === 'pickup') {
                // Ventana de cabina en pickup
                ctx.beginPath();
                ctx.moveTo(bounds.x + bounds.w * 0.25, bounds.groundY - bounds.h * 0.62);
                ctx.lineTo(bounds.x + bounds.w * 0.33, bounds.groundY - bounds.h * 0.90);
                ctx.lineTo(bounds.x + bounds.w * 0.53, bounds.groundY - bounds.h * 0.90);
                ctx.lineTo(bounds.x + bounds.w * 0.54, bounds.groundY - bounds.h * 0.62);
                ctx.closePath();
                ctx.fill();
                // Pequeño indicador visual de vórtice en la batea abierta
                if (state.showTurbulence && state.speedKmh > 15) {
                    const bx = bounds.x + bounds.w * 0.75;
                    const by = bounds.groundY - bounds.h * 0.68;
                    ctx.strokeStyle = 'rgba(249, 115, 22, 0.55)';
                    ctx.lineWidth = 1.5;
                    ctx.beginPath();
                    ctx.arc(bx, by, 10, 0, Math.PI * 1.4);
                    ctx.stroke();
                }
            } else if (v.id === 'truck') {
                // Ventana cabina
                ctx.beginPath();
                ctx.moveTo(bounds.x + bounds.w * 0.04, bounds.groundY - bounds.h * 0.56);
                ctx.lineTo(bounds.x + bounds.w * 0.14, bounds.groundY - bounds.h * 0.56);
                ctx.lineTo(bounds.x + bounds.w * 0.20, bounds.groundY - bounds.h * 0.74);
                ctx.lineTo(bounds.x + bounds.w * 0.04, bounds.groundY - bounds.h * 0.74);
                ctx.closePath();
                ctx.fill();
            }

            // Alerón / Deflector dinámico
            if (state.wingEnabled && v.hasSpoiler) {
                const ax = bounds.x + v.spoilerAnchor.x * bounds.w;
                const ay = bounds.groundY - v.spoilerAnchor.y * bounds.h;
                const rad = (state.wingAngle * Math.PI) / 180;

                ctx.save();
                ctx.translate(ax, ay);
                ctx.strokeStyle = '#38bdf8';
                ctx.fillStyle = '#38bdf8';
                ctx.lineWidth = 3;

                if (v.spoilerType === 'rear_wing') {
                    ctx.beginPath();
                    ctx.moveTo(0, 6);
                    ctx.lineTo(0, -14);
                    ctx.stroke();
                    ctx.translate(0, -14);
                    ctx.rotate(-rad);
                    ctx.fillRect(-14, -3, 28, 6);
                } else if (v.spoilerType === 'f1_wings') {
                    // Alerón trasero masivo F1
                    ctx.beginPath();
                    ctx.moveTo(-4, 16);
                    ctx.lineTo(-4, -18);
                    ctx.stroke();
                    ctx.save();
                    ctx.translate(-4, -18);
                    ctx.rotate(-rad * 1.1);
                    ctx.fillRect(-16, -4, 30, 8);
                    ctx.restore();
                    ctx.restore();

                    // Alerón delantero F1
                    if (v.frontWingAnchor) {
                        const fx = bounds.x + v.frontWingAnchor.x * bounds.w;
                        const fy = bounds.groundY - v.frontWingAnchor.y * bounds.h;
                        ctx.save();
                        ctx.translate(fx, fy);
                        ctx.fillStyle = '#38bdf8';
                        ctx.rotate(-rad * 0.6);
                        ctx.fillRect(-12, -3, 24, 5);
                    }
                } else if (v.spoilerType === 'lip_spoiler') {
                    ctx.rotate(-rad * 0.9);
                    ctx.fillRect(-6, -4, 16, 5);
                } else if (v.spoilerType === 'suv_visor') {
                    ctx.rotate(rad * 0.5);
                    ctx.fillRect(-4, -3, 20, 5);
                } else if (v.spoilerType === 'pickup_lip') {
                    // Deflector sutil de techo/batea en pickup
                    ctx.rotate(rad * 0.4);
                    ctx.fillStyle = '#fb923c';
                    ctx.fillRect(-2, -3, 22, 4);
                } else if (v.spoilerType === 'truck_deflector') {
                    ctx.beginPath();
                    ctx.moveTo(0, 0);
                    ctx.quadraticCurveTo(bounds.w * 0.04, -bounds.h * (0.04 + state.wingAngle * 0.0048), bounds.w * 0.11, -bounds.h * (0.04 + state.wingAngle * 0.0052));
                    ctx.lineWidth = 4;
                    ctx.strokeStyle = '#fbbf24';
                    ctx.stroke();
                }
                ctx.restore();
            }

            // Ruedas con giro dinámico según la velocidad
            const wheelSpin = state.isPaused ? 0 : (Date.now() * 0.001 * (state.speedKmh * 0.25));
            v.wheels.forEach(w => {
                const wx = bounds.x + w.x * bounds.w;
                const wr = w.r * bounds.h;
                const wy = bounds.groundY - wr;

                // Neumático
                ctx.fillStyle = '#090d16';
                ctx.strokeStyle = '#334155';
                ctx.lineWidth = 2.5;
                ctx.beginPath();
                ctx.arc(wx, wy, wr, 0, Math.PI * 2);
                ctx.fill();
                ctx.stroke();

                // Rin
                ctx.strokeStyle = v.bodyStroke;
                ctx.lineWidth = 1.5;
                ctx.beginPath();
                ctx.arc(wx, wy, wr * 0.55, 0, Math.PI * 2);
                ctx.stroke();

                // Radios giratorios
                for (let r = 0; r < 5; r++) {
                    const angle = wheelSpin + (r * Math.PI * 2) / 5;
                    ctx.beginPath();
                    ctx.moveTo(wx, wy);
                    ctx.lineTo(wx + Math.cos(angle) * wr * 0.52, wy + Math.sin(angle) * wr * 0.52);
                    ctx.stroke();
                }
            });

            ctx.restore();
        }

        // Dibujar vectores de fuerza (Arrastre y Carga Aerodinámica)
        function drawForceVectors(bounds) {
            if (!state.showVectors || state.speedKmh < 5) return;

            const p = computePhysics();
            const cx = bounds.x + bounds.w * 0.52;
            const cy = bounds.y + bounds.h * 0.42;

            ctx.save();
            // 1. Vector de Resistencia / Arrastre (Horizontal hacia la derecha)
            const dragLen = Math.min(130, 18 + Math.sqrt(p.dragN) * 1.6);
            drawArrow(cx, cy, cx + dragLen, cy, '#f43f5e', `Arrastre: ${Math.round(p.dragN)} N`);

            // 2. Vector de Downforce / Sustentación (Vertical)
            const dfMag = Math.abs(p.downforceKgf);
            const dfLen = Math.min(85, 14 + Math.sqrt(dfMag) * 2.5);
            if (p.downforceKgf >= 0) {
                drawArrow(cx, bounds.y + 4, cx, bounds.y + 4 + dfLen, '#10b981', `Downforce: ${p.downforceKgf.toFixed(0)} kgf`);
            } else {
                drawArrow(cx, bounds.y + 12, cx, bounds.y + 12 - dfLen, '#f59e0b', `Sustentación: ${dfMag.toFixed(0)} kgf`);
            }

            ctx.restore();
        }

        function drawArrow(x1, y1, x2, y2, color, label) {
            const headLen = 9;
            const angle = Math.atan2(y2 - y1, x2 - x1);

            ctx.strokeStyle = color;
            ctx.fillStyle = color;
            ctx.lineWidth = 3;
            ctx.beginPath();
            ctx.moveTo(x1, y1);
            ctx.lineTo(x2, y2);
            ctx.stroke();

            ctx.beginPath();
            ctx.moveTo(x2, y2);
            ctx.lineTo(x2 - headLen * Math.cos(angle - Math.PI / 6), y2 - headLen * Math.sin(angle - Math.PI / 6));
            ctx.lineTo(x2 - headLen * Math.cos(angle + Math.PI / 6), y2 - headLen * Math.sin(angle + Math.PI / 6));
            ctx.closePath();
            ctx.fill();

            ctx.font = '600 11px "JetBrains Mono", monospace';
            ctx.fillStyle = '#f8fafc';
            ctx.shadowColor = 'rgba(0,0,0,0.9)';
            ctx.shadowBlur = 4;
            ctx.fillText(label, x2 + 6, y2 - 6);
            ctx.shadowBlur = 0;
        }

        // Bucle principal de animación
        function animate() {
            ctx.clearRect(0, 0, width, height);

            const v = VEHICLES[state.vehicleId];
            const bounds = getVehicleBounds();

            drawTunnelGrid(bounds.groundY);
            drawTurbulenceWake(bounds, v);
            drawStreamlines(bounds, v);
            drawVehicle(bounds, v);
            drawForceVectors(bounds);

            animationFrameId = requestAnimationFrame(animate);
        }

        // Event Listeners
        document.querySelectorAll('.vehicle-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.vehicle-btn').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                state.vehicleId = btn.dataset.vehicle;

                // Ajustar velocidad si supera la recomendada o mantener dentro del rango
                const maxV = VEHICLES[state.vehicleId].maxRecommendedSpeed;
                if (state.speedKmh > maxV) {
                    state.speedKmh = maxV;
                    speedSlider.value = maxV;
                }
                initParticles();
                updateUI();
            });
        });

        speedSlider.addEventListener('input', (e) => {
            state.speedKmh = parseInt(e.target.value, 10);
            updateUI();
        });

        wingSlider.addEventListener('input', (e) => {
            state.wingAngle = parseInt(e.target.value, 10);
            updateUI();
        });

        toggleWing.addEventListener('change', (e) => {
            state.wingEnabled = e.target.checked;
            wingSlider.disabled = !state.wingEnabled;
            wingSlider.classList.toggle('opacity-40', !state.wingEnabled);
            updateUI();
        });

        toggleStreamlines.addEventListener('change', (e) => {
            state.showStreamlines = e.target.checked;
        });

        toggleTurbulence.addEventListener('change', (e) => {
            state.showTurbulence = e.target.checked;
        });

        toggleVectors.addEventListener('change', (e) => {
            state.showVectors = e.target.checked;
        });

        btnPause.addEventListener('click', () => {
            state.isPaused = !state.isPaused;
            document.getElementById('btnPauseLabel').textContent = state.isPaused ? 'Reanudar' : 'Pausar';
            document.getElementById('iconPause').classList.toggle('hidden', state.isPaused);
            document.getElementById('iconPlay').classList.toggle('hidden', !state.isPaused);
            document.getElementById('statusText').textContent = state.isPaused ? 'PAUSADO' : 'SIMULANDO';
            document.getElementById('statusText').className = state.isPaused ? 'text-amber-400' : 'text-emerald-400';
            document.getElementById('statusDot').className = state.isPaused ? 'w-2 h-2 rounded-full bg-amber-400' : 'w-2 h-2 rounded-full bg-emerald-400 live-dot';
        });

        btnReset.addEventListener('click', () => {
            initParticles();
        });

        window.addEventListener('resize', () => {
            resizeCanvas();
            initParticles();
        });

        // Inicialización al cargar la página
        window.onload = function () {
            resizeCanvas();
            initParticles();
            updateUI();
            animate();
        };
    </script>
</body>
</html>
