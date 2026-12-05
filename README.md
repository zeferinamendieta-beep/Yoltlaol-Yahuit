[index.html](https://github.com/user-attachments/files/35901976/index.html)
```html
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>YOLTLAOL YAHUILT | Corazón de Maíz Azul — Grupo Cultural de Tlaxcala</title>
    <meta name="description" content="Sitio oficial del Grupo Cultural Yoltlaol Yahuitl (Corazón de Maíz Azul) de San Luis Teolocholco, Tlaxcala. Más de 12 años difundiendo danzas, cantos en náhuatl, gastronomía, artesanías y medicina tradicional en México y el mundo.">
    
    <!-- Google Fonts: Cinzel, Playfair Display y Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Playfair+Display:ital,wght@0,600;0,700;1,500&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        maizAzul: {
                            950: '#0F192E',
                            900: '#1B2A4A',
                            800: '#263B6A',
                            700: '#334E8A',
                            100: '#E8EEF9'
                        },
                        maizDorado: {
                            600: '#B87E14',
                            500: '#D99B26',
                            400: '#EBB446',
                            100: '#FDF5E6'
                        },
                        textilRojo: {
                            700: '#8F1D2D',
                            600: '#B8293D',
                            500: '#D43B50',
                            100: '#FCECEF'
                        },
                        manta: {
                            50: '#FDFBF7',
                            100: '#FAF6F0',
                            200: '#F2E9DC',
                            300: '#E4D5C0'
                        },
                        maguey: {
                            700: '#1E524C',
                            600: '#2A6F68',
                            500: '#388E85',
                            100: '#E6F3F1'
                        },
                        obsidiana: '#1E1E24'
                    },
                    fontFamily: {
                        cinzel: ['Cinzel', 'serif'],
                        playfair: ['Playfair Display', 'serif'],
                        sans: ['Plus Jakarta Sans', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <style>
        /* Fondo inspirado en tejidos tradicionales de pepenado y deshilado tlaxcalteca */
        .bg-textil-pattern {
            background-color: #1B2A4A;
            background-image: 
                radial-gradient(circle at 25% 25%, rgba(217, 155, 38, 0.09) 2px, transparent 2px),
                radial-gradient(circle at 75% 75%, rgba(184, 41, 61, 0.09) 2px, transparent 2px),
                linear-gradient(45deg, rgba(255, 255, 255, 0.025) 25%, transparent 25%, transparent 75%, rgba(255, 255, 255, 0.025) 75%, rgba(255, 255, 255, 0.025)),
                linear-gradient(-45deg, rgba(255, 255, 255, 0.025) 25%, transparent 25%, transparent 75%, rgba(255, 255, 255, 0.025) 75%, rgba(255, 255, 255, 0.025));
            background-size: 40px 40px, 40px 40px, 20px 20px, 20px 20px;
        }

        /* Cenefa textil decorativa vectorial estilo bordado tlaxcalteca */
        .cenefa-tlaxcalteca {
            height: 16px;
            width: 100%;
            background-image: url("data:image/svg+xml,%3Csvg width='48' height='16' viewBox='0 0 48 16' xmlns='http://www.w3.org/2000/svg'%3E%3Crect width='48' height='16' fill='%231B2A4A'/%3E%3Cpath d='M0 8 L6 2 L12 8 L6 14 Z' fill='%23B8293D'/%3E%3Cpath d='M12 8 L18 2 L24 8 L18 14 Z' fill='%23D99B26'/%3E%3Cpath d='M24 8 L30 2 L36 8 L30 14 Z' fill='%232A6F68'/%3E%3Cpath d='M36 8 L42 2 L48 8 L42 14 Z' fill='%23D99B26'/%3E%3Ccircle cx='6' cy='8' r='1.6' fill='%23FAF6F0'/%3E%3Ccircle cx='18' cy='8' r='1.6' fill='%231B2A4A'/%3E%3Ccircle cx='30' cy='8' r='1.6' fill='%23FAF6F0'/%3E%3Ccircle cx='42' cy='8' r='1.6' fill='%231B2A4A'/%3E%3C/svg%3E");
            background-repeat: repeat-x;
        }

        /* Animaciones de aparición al hacer scroll */
        .reveal {
            opacity: 0;
            transform: translateY(22px);
            transition: all 0.75s cubic-bezier(0.22, 1, 0.36, 1);
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Elevación suave en tarjetas */
        .card-artesanal {
            transition: transform 0.3s ease, box-shadow 0.3s ease, border-color 0.3s ease;
        }
        .card-artesanal:hover {
            transform: translateY(-6px);
            box-shadow: 0 20px 35px -10px rgba(27, 42, 74, 0.15);
        }

        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-8px) rotate(1.5deg); }
        }
        .animate-float {
            animation: floatSlow 6s ease-in-out infinite;
        }
    </style>
</head>
<body class="bg-manta-100 text-obsidiana font-sans antialiased selection:bg-maizDorado-500 selection:text-white overflow-x-hidden">

    <!-- Cenefa Superior Tradicional -->
    <div class="cenefa-tlaxcalteca"></div>

    <!-- =========================================================
         1. BARRA DE NAVEGACIÓN FIJA CON INTERRUPTOR ES / NÁHUATL
    ========================================================== -->
    <header id="navbar" class="sticky top-0 z-50 bg-manta-50/95 backdrop-blur-md border-b border-manta-300 shadow-sm transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                
                <!-- Logotipo Vectorial Personalizado: Mazorca de Maíz Azul dentro de un Corazón -->
                <a href="#inicio" class="flex items-center gap-3 group focus:outline-none">
                    <div class="w-12 h-12 rounded-2xl bg-maizAzul-900 flex items-center justify-center p-1.5 shadow-md group-hover:bg-maizAzul-800 transition-colors border border-maizDorado-500/40">
                        <svg viewBox="0 0 64 64" class="w-full h-full" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Logo Corazón de Maíz Azul">
                            <path d="M32 56C32 56 10 41.5 10 23.5C10 16.5 15.5 11 22.2 11C26.3 11 30 13.1 32 16.4C34 13.1 37.7 11 41.8 11C48.5 11 54 16.5 54 23.5C54 41.5 32 56 32 56Z" stroke="#D99B26" stroke-width="2.8" fill="#263B6A"/>
                            <path d="M23 44C18 37 19 26 25 20C23 28 24 37 29 45" fill="#2A6F68" stroke="#FAF6F0" stroke-width="1"/>
                            <path d="M41 44C46 37 45 26 39 20C41 28 40 37 35 45" fill="#2A6F68" stroke="#FAF6F0" stroke-width="1"/>
                            <ellipse cx="32" cy="31" rx="6.5" ry="12" fill="#1B2A4A" stroke="#EBB446" stroke-width="1.5"/>
                            <circle cx="30" cy="25" r="1.4" fill="#6B8FD4"/>
                            <circle cx="34" cy="25" r="1.4" fill="#EBB446"/>
                            <circle cx="29.5" cy="29.5" r="1.4" fill="#8FB1F2"/>
                            <circle cx="34.5" cy="29.5" r="1.4" fill="#6B8FD4"/>
                            <circle cx="30" cy="34" r="1.4" fill="#EBB446"/>
                            <circle cx="34" cy="34" r="1.4" fill="#8FB1F2"/>
                            <circle cx="32" cy="38.5" r="1.4" fill="#6B8FD4"/>
                            <path d="M29 47L32 50L35 47" stroke="#B8293D" stroke-width="2.2" stroke-linecap="round"/>
                        </svg>
                    </div>
                    <div>
                        <span class="block font-cinzel font-bold text-base sm:text-lg tracking-wider text-maizAzul-900 leading-tight">
                            YOLTLAOL YAHUILT
                        </span>
                        <span id="nav-subtitle" class="block text-xs font-semibold text-textilRojo-600 tracking-wide">
                            Corazón de Maíz Azul
                        </span>
                    </div>
                </a>

                <!-- Enlaces de Navegación Escritorio -->
                <nav class="hidden xl:flex items-center space-x-6 text-sm font-semibold text-maizAzul-900">
                    <a href="#inicio" class="hover:text-textilRojo-600 transition-colors py-2" data-es="Inicio" data-nah="Peualistli">Inicio</a>
                    <a href="#pilares" class="hover:text-textilRojo-600 transition-colors py-2" data-es="Pilares Culturales" data-nah="Tlamantli">Pilares Culturales</a>
                    <a href="#voces-nahuatl" class="hover:text-textilRojo-600 transition-colors py-2" data-es="Voces en Náhuatl" data-nah="Nahuatlahtolli">Voces en Náhuatl</a>
                    <a href="#trayectoria" class="hover:text-textilRojo-600 transition-colors py-2" data-es="Trayectoria" data-nah="Ohtli">Trayectoria</a>
                    <a href="#talleres" class="hover:text-textilRojo-600 transition-colors py-2" data-es="Talleres" data-nah="Tlamachtilistli">Talleres</a>
                    <a href="#aptitudes" class="hover:text-textilRojo-600 transition-colors py-2" data-es="Aptitudes" data-nah="Chicahualistli">Aptitudes</a>
                    <a href="#contacto" class="hover:text-textilRojo-600 transition-colors py-2" data-es="Contacto" data-nah="Xitechnotsa">Contacto</a>
                </nav>

                <!-- Interruptor de Idioma Simbólico (ES / NÁHUATL) y Botón Móvil -->
                <div class="flex items-center gap-2.5">
                    <button id="lang-toggle" onclick="toggleLanguage()" title="Alternar encabezados y saludos entre Español y Náhuatl" class="flex items-center gap-2 px-3.5 py-2 rounded-full bg-maizAzul-900 text-manta-50 text-xs font-bold hover:bg-maizAzul-800 transition-all shadow-sm border border-maizDorado-500/60 cursor-pointer">
                        <span class="w-2 h-2 rounded-full bg-maizDorado-400 animate-pulse"></span>
                        <span id="lang-label">ES / NÁHUATL</span>
                    </button>

                    <button id="mobile-menu-btn" aria-label="Abrir menú de navegación" class="xl:hidden p-2.5 rounded-xl bg-manta-200 text-maizAzul-900 hover:bg-manta-300 focus:outline-none">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- Menú Desplegable Móvil -->
        <div id="mobile-menu" class="hidden xl:hidden bg-manta-50 border-t border-manta-300 px-4 pt-3 pb-6 space-y-2 shadow-xl">
            <a href="#inicio" class="mobile-link block px-4 py-3 rounded-xl font-semibold text-maizAzul-900 hover:bg-manta-200">Inicio</a>
            <a href="#pilares" class="mobile-link block px-4 py-3 rounded-xl font-semibold text-maizAzul-900 hover:bg-manta-200">Sobre Nosotros y Pilares Culturales</a>
            <a href="#voces-nahuatl" class="mobile-link block px-4 py-3 rounded-xl font-semibold text-maizAzul-900 hover:bg-manta-200">Voces en Náhuatl</a>
            <a href="#trayectoria" class="mobile-link block px-4 py-3 rounded-xl font-semibold text-maizAzul-900 hover:bg-manta-200">Trayectoria Internacional (2016 - 2026)</a>
            <a href="#talleres" class="mobile-link block px-4 py-3 rounded-xl font-semibold text-maizAzul-900 hover:bg-manta-200">Talleres y Cursos Artesanales</a>
            <a href="#aptitudes" class="mobile-link block px-4 py-3 rounded-xl font-semibold text-maizAzul-900 hover:bg-manta-200">Aptitudes del Grupo</a>
            <a href="#contacto" class="mobile-link block px-4 py-3 rounded-xl font-bold bg-textilRojo-600 text-white text-center mt-2">Contacto y Contrataciones</a>
        </div>
    </header>

    <!-- =========================================================
         2. HERO IMPACTANTE
    ========================================================== -->
    <section id="inicio" class="relative bg-textil-pattern text-manta-50 overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-28">
        <div class="absolute top-0 right-0 -mr-24 -mt-24 w-96 h-96 rounded-full bg-maizDorado-500/15 blur-3xl pointer-events-none"></div>
        <div class="absolute bottom-0 left-0 -ml-24 -mb-24 w-96 h-96 rounded-full bg-textilRojo-600/20 blur-3xl pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                
                <!-- Columna Izquierda: Narrativa Principal -->
                <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                    <div class="inline-flex items-center gap-2.5 px-4 py-2 rounded-full bg-maizAzul-800/90 border border-maizDorado-500/40 text-maizDorado-400 text-xs sm:text-sm font-semibold shadow-sm">
                        <svg class="w-4 h-4 text-maizDorado-400 shrink-0" fill="currentColor" viewBox="0 0 20 20">
                            <path fill-rule="evenodd" d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z" clip-rule="evenodd"/>
                        </svg>
                        <span>San Luis Teolocholco, Tlaxcala • +12 años de trayectoria</span>
                    </div>

                    <p id="hero-greeting" class="font-playfair italic text-maizDorado-400 text-lg sm:text-xl">
                        “Ximopanolti — Bienvenidos al corazón vivo de nuestras raíces”
                    </p>

                    <h1 class="font-cinzel text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-white leading-tight">
                        YOLTLAOL <span class="text-maizDorado-400">YAHUILT</span>
                    </h1>

                    <h2 class="font-playfair text-xl sm:text-2xl lg:text-3xl text-manta-200 font-semibold leading-snug">
                        Corazón de Maíz Azul — Promotoras y emprendedoras culturales de Tlaxcala
                    </h2>

                    <p class="text-manta-200/90 text-base sm:text-lg leading-relaxed max-w-2xl mx-auto lg:mx-0">
                        Integrado por mujeres promotoras y emprendedoras culturales del municipio de <strong>San Luis Teolocholco</strong> y municipios hermanos de <strong>Tlaxcala</strong>, con más de <strong>12 años de trayectoria</strong> preservando y difundiendo nuestras costumbres, lengua náhuatl, danzas regionales, gastronomía, artesanías y medicina tradicional en escenarios municipales, estatales, nacionales e internacionales.
                    </p>

                    <!-- Botones de Acción -->
                    <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                        <a href="#pilares" class="w-full sm:w-auto px-7 py-4 rounded-2xl bg-maizDorado-500 hover:bg-maizDorado-400 text-maizAzul-950 font-bold text-base shadow-lg shadow-maizDorado-500/25 transition-all flex items-center justify-center gap-2">
                            <span id="hero-cta-1">Conoce Nuestra Cultura</span>
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </a>
                        <a href="#contacto" class="w-full sm:w-auto px-7 py-4 rounded-2xl bg-textilRojo-600 hover:bg-textilRojo-500 text-white font-bold text-base shadow-lg shadow-textilRojo-600/30 transition-all flex items-center justify-center gap-2 border border-white/15">
                            <span id="hero-cta-2">Contrataciones y Talleres</span>
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/>
                            </svg>
                        </a>
                    </div>
                </div>

                <!-- Columna Derecha: Emblema Vectorial Artístico -->
                <div class="lg:col-span-5 flex justify-center">
                    <div class="relative w-full max-w-md aspect-square flex items-center justify-center">
                        <div class="absolute inset-4 rounded-full border-2 border-dashed border-maizDorado-400/40 animate-[spin_45s_linear_infinite]"></div>
                        <div class="absolute inset-10 rounded-full border border-textilRojo-500/40"></div>
                        
                        <div class="relative w-72 h-72 sm:w-80 sm:h-80 rounded-full bg-gradient-to-br from-maizAzul-800 via-maizAzul-900 to-maizAzul-950 p-6 shadow-2xl border-4 border-maizDorado-500/60 flex flex-col items-center justify-center text-center animate-float">
                            <svg viewBox="0 0 220 220" class="w-48 h-48 sm:w-52 sm:h-52" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <g opacity="0.25">
                                    <circle cx="110" cy="110" r="88" stroke="#D99B26" stroke-width="1.5" stroke-dasharray="6 6"/>
                                    <path d="M110 15L122 50L155 32L142 68L178 75L148 98L178 122L142 128L155 164L122 146L110 182L98 146L65 164L78 128L42 122L72 98L42 75L78 68L65 32L98 50L110 15Z" fill="#D99B26"/>
                                </g>
                                <path d="M110 186C110 186 38 138 38 82C38 58 56 40 78 40C92 40 104 47 110 58C116 47 128 40 142 40C164 40 182 58 182 82C182 138 110 186 110 186Z" fill="#1B2A4A" stroke="#D99B26" stroke-width="3.5"/>
                                <circle cx="64" cy="84" r="6" fill="#B8293D"/>
                                <circle cx="64" cy="84" r="2.5" fill="#FAF6F0"/>
                                <circle cx="156" cy="84" r="6" fill="#B8293D"/>
                                <circle cx="156" cy="84" r="2.5" fill="#FAF6F0"/>
                                <path d="M84 152C66 128 70 90 90 68C82 96 86 126 102 155" fill="#2A6F68" stroke="#FAF6F0" stroke-width="1.5"/>
                                <path d="M136 152C154 128 150 90 130 68C138 96 134 126 118 155" fill="#2A6F68" stroke="#FAF6F0" stroke-width="1.5"/>
                                <ellipse cx="110" cy="108" rx="22" ry="42" fill="#263B6A" stroke="#EBB446" stroke-width="2.5"/>
                                <g fill="#7EA3EB">
                                    <circle cx="102" cy="82" r="3.8"/>
                                    <circle cx="110" cy="80" r="3.8" fill="#EBB446"/>
                                    <circle cx="118" cy="82" r="3.8"/>
                                    <circle cx="99" cy="93" r="4.2"/>
                                    <circle cx="110" cy="92" r="4.2"/>
                                    <circle cx="121" cy="93" r="4.2" fill="#EBB446"/>
                                    <circle cx="98" cy="105" r="4.4" fill="#EBB446"/>
                                    <circle cx="110" cy="105" r="4.4"/>
                                    <circle cx="122" cy="105" r="4.4"/>
                                    <circle cx="99" cy="117" r="4.2"/>
                                    <circle cx="110" cy="117" r="4.2" fill="#EBB446"/>
                                    <circle cx="121" cy="117" r="4.2"/>
                                    <circle cx="102" cy="129" r="3.8"/>
                                    <circle cx="110" cy="130" r="3.8"/>
                                    <circle cx="118" cy="129" r="3.8" fill="#EBB446"/>
                                    <circle cx="106" cy="139" r="3.2"/>
                                    <circle cx="114" cy="139" r="3.2"/>
                                </g>
                                <path d="M106 66C104 56 108 48 110 44M110 66C110 55 113 47 115 43M114 66C116 57 118 50 120 46" stroke="#EBB446" stroke-width="1.8" stroke-linecap="round"/>
                            </svg>
                            <span class="font-cinzel text-xs tracking-widest text-maizDorado-400 font-bold uppercase mt-1">
                                Tlaxcala • México
                            </span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Indicadores Destacados -->
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-6 mt-14 pt-10 border-t border-white/15">
                <div class="bg-maizAzul-800/60 backdrop-blur-sm rounded-2xl p-5 border border-maizDorado-500/25 text-center">
                    <span class="block font-cinzel text-3xl sm:text-4xl font-extrabold text-maizDorado-400">+12</span>
                    <span class="block text-xs sm:text-sm font-semibold text-manta-100 mt-1">Años de Trayectoria Cultural</span>
                </div>
                <div class="bg-maizAzul-800/60 backdrop-blur-sm rounded-2xl p-5 border border-maizDorado-500/25 text-center">
                    <span class="block font-cinzel text-3xl sm:text-4xl font-extrabold text-maizDorado-400">2 Países</span>
                    <span class="block text-xs sm:text-sm font-semibold text-manta-100 mt-1">Giras en EE.UU. y Canadá</span>
                </div>
                <div class="bg-maizAzul-800/60 backdrop-blur-sm rounded-2xl p-5 border border-maizDorado-500/25 text-center">
                    <span class="block font-cinzel text-3xl sm:text-4xl font-extrabold text-maizDorado-400">5 Pilares</span>
                    <span class="block text-xs sm:text-sm font-semibold text-manta-100 mt-1">Expresiones Culturales Vivas</span>
                </div>
                <div class="bg-maizAzul-800/60 backdrop-blur-sm rounded-2xl p-5 border border-maizDorado-500/25 text-center">
                    <span class="block font-cinzel text-2xl sm:text-3xl font-extrabold text-maizDorado-400 pt-1">NÁHUATL</span>
                    <span class="block text-xs sm:text-sm font-semibold text-manta-100 mt-1.5">Idioma Nativo y Español</span>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         3. SOBRE NOSOTROS Y PILARES CULTURALES (CON FILTROS)
    ========================================================== -->
    <section id="pilares" class="py-20 lg:py-28 bg-manta-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            
            <!-- Introducción Sobre Nosotros -->
            <div class="max-w-4xl mx-auto text-center space-y-5 mb-14 reveal">
                <span class="inline-block px-4 py-1.5 rounded-full bg-textilRojo-100 text-textilRojo-700 text-xs font-bold uppercase tracking-widest">
                    Sobre Nosotros • Identidad Viva
                </span>
                <h2 id="title-pilares" class="font-cinzel text-3xl sm:text-4xl lg:text-5xl font-bold text-maizAzul-900">
                    Cinco Pilares de Nuestra Cultura
                </h2>
                <p class="text-obsidiana/80 text-base sm:text-lg leading-relaxed">
                    Somos mujeres originarias de <strong>San Luis Teolocholco</strong> y otros municipios de Tlaxcala, hablantes nativas de <strong>español y náhuatl</strong>. Nuestro trabajo articula la danza ceremonial, la música en lengua originaria, la cocina tradicional, el arte popular y la herbolaria ancestral para fortalecer el orgullo comunitario y compartir nuestra herencia con el mundo.
                </p>
            </div>

            <!-- Pestañas / Filtros Interactivos -->
            <div class="flex flex-wrap justify-center gap-2.5 mb-12 reveal" id="pillar-filters">
                <button onclick="filterPillars('all', this)" class="pillar-filter px-5 py-2.5 rounded-full text-sm font-bold bg-maizAzul-900 text-white shadow-md transition-all cursor-pointer">
                    Todos los Pilares (5)
                </button>
                <button onclick="filterPillars('danza', this)" class="pillar-filter px-5 py-2.5 rounded-full text-sm font-semibold bg-manta-50 text-maizAzul-900 hover:bg-maizAzul-100 border border-manta-300 transition-all cursor-pointer">
                    Danzas Regionales
                </button>
                <button onclick="filterPillars('cantos', this)" class="pillar-filter px-5 py-2.5 rounded-full text-sm font-semibold bg-manta-50 text-maizAzul-900 hover:bg-maizAzul-100 border border-manta-300 transition-all cursor-pointer">
                    Cantos en Náhuatl
                </button>
                <button onclick="filterPillars('gastronomia', this)" class="pillar-filter px-5 py-2.5 rounded-full text-sm font-semibold bg-manta-50 text-maizAzul-900 hover:bg-maizAzul-100 border border-manta-300 transition-all cursor-pointer">
                    Gastronomía Tradicional
                </button>
                <button onclick="filterPillars('artesanias', this)" class="pillar-filter px-5 py-2.5 rounded-full text-sm font-semibold bg-manta-50 text-maizAzul-900 hover:bg-maizAzul-100 border border-manta-300 transition-all cursor-pointer">
                    Artesanías
                </button>
                <button onclick="filterPillars('medicina', this)" class="pillar-filter px-5 py-2.5 rounded-full text-sm font-semibold bg-manta-50 text-maizAzul-900 hover:bg-maizAzul-100 border border-manta-300 transition-all cursor-pointer">
                    Medicina Tradicional
                </button>
            </div>

            <!-- Grid de los 5 Pilares -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8" id="pillars-grid">
                
                <!-- 1. Danzas Regionales -->
                <article data-category="danza" class="pillar-card card-artesanal bg-manta-50 rounded-3xl p-7 border-2 border-manta-300 hover:border-textilRojo-600 flex flex-col justify-between shadow-sm">
                    <div>
                        <div class="w-14 h-14 rounded-2xl bg-textilRojo-100 text-textilRojo-600 flex items-center justify-center mb-5">
                            <svg class="w-8 h-8" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="2">
                                <circle cx="16" cy="6" r="3"/>
                                <path d="M11 13L16 11L21 13L26 26H6L11 13Z" stroke-linejoin="round"/>
                                <path d="M9 22H23" stroke-dasharray="2 2"/>
                            </svg>
                        </div>
                        <span class="text-xs font-bold uppercase tracking-wider text-textilRojo-600">Escena y Ceremonia</span>
                        <h3 class="font-cinzel text-2xl font-bold text-maizAzul-900 mt-1 mb-3">Danzas Regionales</h3>
                        <p class="text-sm text-obsidiana/80 leading-relaxed mb-4">
                            Presentaciones coreográficas tradicionales con indumentaria típica de Tlaxcala:
                        </p>
                        <ul class="space-y-2 text-sm text-obsidiana font-medium">
                            <li class="flex items-start gap-2">
                                <span class="text-textilRojo-600 font-bold">•</span>
                                <span><strong>Mahuitzotzintle / Xochipitzahuatl:</strong> Ceremonia y danza de la Boda Tlaxcalteca.</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <span class="text-textilRojo-600 font-bold">•</span>
                                <span><strong>Jarabe Tlaxcalteco:</strong> Zapateado festivo y cortejo tradicional.</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <span class="text-textilRojo-600 font-bold">•</span>
                                <span><strong>Bailes de Huehues y Jota Aragonesa:</strong> Expresión viva del carnaval y mestizaje tlaxcalteca.</span>
                            </li>
                        </ul>
                    </div>
                    <div class="mt-6 pt-4 border-t border-manta-200 flex items-center justify-between text-xs font-bold">
                        <span class="text-maizAzul-800">Presentaciones Escénicas</span>
                        <a href="#contacto" onclick="preselectInterest('Presentación Artística (Danzas y Cantos)')" class="text-textilRojo-600 hover:underline">Contratar →</a>
                    </div>
                </article>

                <!-- 2. Cantos en Náhuatl -->
                <article data-category="cantos" class="pillar-card card-artesanal bg-manta-50 rounded-3xl p-7 border-2 border-manta-300 hover:border-maizAzul-800 flex flex-col justify-between shadow-sm">
                    <div>
                        <div class="w-14 h-14 rounded-2xl bg-maizAzul-100 text-maizAzul-900 flex items-center justify-center mb-5">
                            <svg class="w-8 h-8" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="2">
                                <path d="M12 18V8L24 5V15" stroke-linecap="round" stroke-linejoin="round"/>
                                <circle cx="9" cy="21" r="3"/>
                                <circle cx="21" cy="18" r="3"/>
                                <path d="M5 11C3.5 13 3.5 16 5 18" stroke-linecap="round"/>
                            </svg>
                        </div>
                        <span class="text-xs font-bold uppercase tracking-wider text-maizAzul-800">Preservación Oral</span>
                        <h3 class="font-cinzel text-2xl font-bold text-maizAzul-900 mt-1 mb-3">Cantos en Náhuatl</h3>
                        <p class="text-sm text-obsidiana/80 leading-relaxed mb-4">
                            Preservación oral y musical en lengua originaria. Como hablantes nativas, interpretamos cantos ceremoniales, tradicionales y comunitarios que transmiten la cosmovisión y poesía de nuestros pueblos.
                        </p>
                        <div class="p-3.5 rounded-2xl bg-maizAzul-100/70 border border-maizAzul-800/15 text-xs text-maizAzul-900 italic">
                            “Cantamos en nuestra lengua materna para que el corazón de Tlaxcala siga resonando en cada generación.”
                        </div>
                    </div>
                    <div class="mt-6 pt-4 border-t border-manta-200 flex items-center justify-between text-xs font-bold">
                        <span class="text-maizAzul-800">Muestras Musicales</span>
                        <a href="#contacto" onclick="preselectInterest('Presentación Artística (Danzas y Cantos)')" class="text-maizAzul-800 hover:underline">Solicitar →</a>
                    </div>
                </article>

                <!-- 3. Gastronomía Tradicional -->
                <article data-category="gastronomia" class="pillar-card card-artesanal bg-manta-50 rounded-3xl p-7 border-2 border-manta-300 hover:border-maizDorado-500 flex flex-col justify-between shadow-sm">
                    <div>
                        <div class="w-14 h-14 rounded-2xl bg-maizDorado-100 text-maizDorado-600 flex items-center justify-center mb-5">
                            <svg class="w-8 h-8" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="2">
                                <path d="M5 15H27C27 21.5 22.5 26 16 26C9.5 26 5 21.5 5 15Z"/>
                                <path d="M3 15H29" stroke-linecap="round"/>
                                <path d="M12 10C12 8 14 7 14 5M18 10C18 8 20 7 20 5" stroke-linecap="round"/>
                            </svg>
                        </div>
                        <span class="text-xs font-bold uppercase tracking-wider text-maizDorado-600">Sabores Ancestrales</span>
                        <h3 class="font-cinzel text-2xl font-bold text-maizAzul-900 mt-1 mb-3">Gastronomía Tradicional</h3>
                        <p class="text-sm text-obsidiana/80 leading-relaxed mb-4">
                            Sabores ancestrales del maíz azul y cocina tlaxcalteca. Compartimos platillos y bebidas ceremoniales elaborados con ingredientes nativos de la milpa y recetas transmitidas por nuestras abuelas.
                        </p>
                        <ul class="space-y-2 text-sm text-obsidiana font-medium">
                            <li class="flex items-start gap-2">
                                <span class="text-maizDorado-600 font-bold">•</span>
                                <span>Preparaciones tradicionales de maíz azul criollo.</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <span class="text-maizDorado-600 font-bold">•</span>
                                <span>Muestras gastronómicas en ferias y encuentros culturales.</span>
                            </li>
                        </ul>
                    </div>
                    <div class="mt-6 pt-4 border-t border-manta-200 flex items-center justify-between text-xs font-bold">
                        <span class="text-maizAzul-800">Muestras Gastronómicas</span>
                        <a href="#contacto" onclick="preselectInterest('Muestra Gastronómica y Artesanal')" class="text-maizDorado-600 hover:underline">Solicitar →</a>
                    </div>
                </article>

                <!-- 4. Artesanías -->
                <article data-category="artesanias" class="pillar-card card-artesanal bg-manta-50 rounded-3xl p-7 border-2 border-manta-300 hover:border-textilRojo-600 flex flex-col justify-between shadow-sm">
                    <div>
                        <div class="w-14 h-14 rounded-2xl bg-textilRojo-100 text-textilRojo-600 flex items-center justify-center mb-5">
                            <svg class="w-8 h-8" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="2">
                                <circle cx="16" cy="16" r="3"/>
                                <path d="M16 5C18.5 5 20 8 16 13C12 8 13.5 5 16 5Z"/>
                                <path d="M16 27C18.5 27 20 24 16 19C12 24 13.5 27 16 27Z"/>
                                <path d="M5 16C5 13.5 8 12 13 16C8 20 5 18.5 5 16Z"/>
                                <path d="M27 16C27 13.5 24 12 19 16C24 20 27 18.5 27 16Z"/>
                            </svg>
                        </div>
                        <span class="text-xs font-bold uppercase tracking-wider text-textilRojo-600">Manos Creadoras</span>
                        <h3 class="font-cinzel text-2xl font-bold text-maizAzul-900 mt-1 mb-3">Artesanías</h3>
                        <p class="text-sm text-obsidiana/80 leading-relaxed mb-4">
                            Creación artesanal con identidad tlaxcalteca:
                        </p>
                        <ul class="space-y-2 text-sm text-obsidiana font-medium">
                            <li class="flex items-start gap-2">
                                <span class="text-textilRojo-600 font-bold">•</span>
                                <span><strong>Totomoxtle (Hoja de maíz):</strong> Flores y figuras artísticas.</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <span class="text-textilRojo-600 font-bold">•</span>
                                <span><strong>Bordado y Deshilado:</strong> Manteles, carpetas, servilletas, rebozos y blusas.</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <span class="text-textilRojo-600 font-bold">•</span>
                                <span><strong>Bisutería y Cerería:</strong> Joyería de semillas y chaquira, y velas artesanales.</span>
                            </li>
                        </ul>
                    </div>
                    <div class="mt-6 pt-4 border-t border-manta-200 flex items-center justify-between text-xs font-bold">
                        <span class="text-maizAzul-800">Exposición y Venta</span>
                        <a href="#contacto" onclick="preselectInterest('Compra de Artesanías / Medicina Tradicional')" class="text-textilRojo-600 hover:underline">Cotizar →</a>
                    </div>
                </article>

                <!-- 5. Medicina Tradicional -->
                <article data-category="medicina" class="pillar-card card-artesanal bg-manta-50 rounded-3xl p-7 border-2 border-manta-300 hover:border-maguey-600 flex flex-col justify-between shadow-sm md:col-span-2 lg:col-span-2">
                    <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
                        <div class="md:col-span-7">
                            <div class="w-14 h-14 rounded-2xl bg-maguey-100 text-maguey-600 flex items-center justify-center mb-5">
                                <svg class="w-8 h-8" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="2">
                                    <path d="M7 25C7 14 14 7 25 7C25 18 18 25 7 25Z" stroke-linejoin="round"/>
                                    <path d="M7 25L19 13" stroke-linecap="round"/>
                                </svg>
                            </div>
                            <span class="text-xs font-bold uppercase tracking-wider text-maguey-600">Sabiduría Herbolaria</span>
                            <h3 class="font-cinzel text-2xl font-bold text-maizAzul-900 mt-1 mb-3">Medicina Tradicional</h3>
                            <p class="text-sm text-obsidiana/80 leading-relaxed">
                                Saberes herbolarios ancestrales de Tlaxcala dedicados al cuidado natural de la salud y la piel, aprovechando plantas medicinales de nuestra región mediante fórmulas tradicionales.
                            </p>
                        </div>
                        <div class="md:col-span-5 bg-maguey-100/75 rounded-2xl p-5 border border-maguey-600/20">
                            <h4 class="font-bold text-maizAzul-900 text-sm mb-3">Productos Elaborados:</h4>
                            <div class="flex flex-wrap gap-2">
                                <span class="px-3 py-1 rounded-full bg-white text-maguey-700 text-xs font-semibold shadow-xs">Tónicos</span>
                                <span class="px-3 py-1 rounded-full bg-white text-maguey-700 text-xs font-semibold shadow-xs">Jarabes</span>
                                <span class="px-3 py-1 rounded-full bg-white text-maguey-700 text-xs font-semibold shadow-xs">Pomadas</span>
                                <span class="px-3 py-1 rounded-full bg-white text-maguey-700 text-xs font-semibold shadow-xs">Jabones</span>
                                <span class="px-3 py-1 rounded-full bg-white text-maguey-700 text-xs font-semibold shadow-xs">Tintes</span>
                                <span class="px-3 py-1 rounded-full bg-white text-maguey-700 text-xs font-semibold shadow-xs">Aceites</span>
                                <span class="px-3 py-1 rounded-full bg-white text-maguey-700 text-xs font-semibold shadow-xs">Cremas</span>
                            </div>
                        </div>
                    </div>
                    <div class="mt-6 pt-4 border-t border-manta-200 flex items-center justify-between text-xs font-bold">
                        <span class="text-maizAzul-800">Herbolaria y Bienestar Natural</span>
                        <a href="#contacto" onclick="preselectInterest('Compra de Artesanías / Medicina Tradicional')" class="text-maguey-600 hover:underline">Consultar →</a>
                    </div>
                </article>

            </div>
        </div>
    </section>

    <!-- =========================================================
         4. VOCES EN NÁHUATL (SECCIÓN INTERACTIVA)
    ========================================================== -->
    <section id="voces-nahuatl" class="py-20 lg:py-24 bg-manta-200/75 border-y border-manta-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-3 mb-12 reveal">
                <span class="inline-block px-4 py-1.5 rounded-full bg-maizAzul-900 text-maizDorado-400 text-xs font-bold uppercase tracking-widest">
                    Idioma Nativo • Patrimonio Lingüístico
                </span>
                <h2 id="title-nahuatl" class="font-cinzel text-3xl sm:text-4xl font-bold text-maizAzul-900">
                    Voces en Náhuatl
                </h2>
                <p class="text-obsidiana/80 text-base">
                    Explora la pronunciación fonética y el significado cultural de las palabras en lengua náhuatl que dan identidad a nuestro grupo. Haz clic en cada tarjeta para descubrir su significado.
                </p>
            </div>

            <!-- 4 Tarjetas Interactivas de Términos Clave -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 reveal">
                
                <!-- Tarjeta 1: Yoltlaol Yahuitl -->
                <div onclick="flipNahuatlCard(this)" class="nah-card cursor-pointer rounded-3xl bg-maizAzul-900 text-manta-50 p-6 border-2 border-maizDorado-500/60 shadow-lg hover:-translate-y-1.5 transition-all flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <span class="text-xs font-bold uppercase tracking-wider text-maizDorado-400">Nombre del Grupo</span>
                            <span class="text-xs px-2.5 py-0.5 rounded-full bg-maizAzul-800 text-manta-200">Náhuatl</span>
                        </div>
                        <h3 class="font-playfair text-2xl font-bold text-white mb-1">Yoltlaol Yahuitl</h3>
                        <p class="text-xs font-mono text-maizDorado-400 mb-4">/Yol-tlá-ol Ya-uítl/</p>
                        <div class="p-3.5 rounded-2xl bg-maizAzul-950/80 border border-white/10">
                            <p class="text-sm font-bold text-maizDorado-400 mb-1">“Corazón de Maíz Azul”</p>
                            <p class="text-xs text-manta-200/90 leading-relaxed">
                                Símbolo de nuestra semilla sagrada, la resistencia cultural de Tlaxcala y el amor profundo por nuestras raíces.
                            </p>
                        </div>
                    </div>
                    <p class="text-[11px] text-maizDorado-400/80 mt-4 font-semibold">✦ Término emblemático</p>
                </div>

                <!-- Tarjeta 2: Ximopanolti -->
                <div onclick="flipNahuatlCard(this)" class="nah-card cursor-pointer rounded-3xl bg-manta-50 text-maizAzul-900 p-6 border-2 border-manta-300 hover:border-maizAzul-800 shadow-md hover:-translate-y-1.5 transition-all flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <span class="text-xs font-bold uppercase tracking-wider text-textilRojo-600">Saludo Ceremonial</span>
                            <span class="text-xs px-2.5 py-0.5 rounded-full bg-manta-200 text-maizAzul-900">Náhuatl</span>
                        </div>
                        <h3 class="font-playfair text-2xl font-bold text-maizAzul-900 mb-1">Ximopanolti</h3>
                        <p class="text-xs font-mono text-textilRojo-600 mb-4">/Shi-mo-pa-nól-ti/</p>
                        <div class="p-3.5 rounded-2xl bg-manta-100 border border-manta-300">
                            <p class="text-sm font-bold text-maizAzul-900 mb-1">“Bienvenidos / Pasen adelante”</p>
                            <p class="text-xs text-obsidiana/80 leading-relaxed">
                                Expresión tradicional de hospitalidad y respeto con la que abrimos las puertas de nuestra cultura a todos los pueblos.
                            </p>
                        </div>
                    </div>
                    <p class="text-[11px] text-maizAzul-800 mt-4 font-semibold">✦ Hospitalidad tlaxcalteca</p>
                </div>

                <!-- Tarjeta 3: Xochipitzahuatl -->
                <div onclick="flipNahuatlCard(this)" class="nah-card cursor-pointer rounded-3xl bg-manta-50 text-maizAzul-900 p-6 border-2 border-manta-300 hover:border-textilRojo-600 shadow-md hover:-translate-y-1.5 transition-all flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <span class="text-xs font-bold uppercase tracking-wider text-textilRojo-600">Canto y Danza</span>
                            <span class="text-xs px-2.5 py-0.5 rounded-full bg-manta-200 text-maizAzul-900">Náhuatl</span>
                        </div>
                        <h3 class="font-playfair text-2xl font-bold text-maizAzul-900 mb-1">Xochipitzahuatl</h3>
                        <p class="text-xs font-mono text-textilRojo-600 mb-4">/Sho-chi-pi-tzá-uatl/</p>
                        <div class="p-3.5 rounded-2xl bg-manta-100 border border-manta-300">
                            <p class="text-sm font-bold text-maizAzul-900 mb-1">“Flor menudita / Flor delgada”</p>
                            <p class="text-xs text-obsidiana/80 leading-relaxed">
                                Pieza musical y dancística central de la Boda Tlaxcalteca (Mahuitzotzintle), símbolo de alegría, unión y gratitud.
                            </p>
                        </div>
                    </div>
                    <p class="text-[11px] text-textilRojo-600 mt-4 font-semibold">✦ Tradición festiva</p>
                </div>

                <!-- Tarjeta 4: Totomoxtle -->
                <div onclick="flipNahuatlCard(this)" class="nah-card cursor-pointer rounded-3xl bg-manta-50 text-maizAzul-900 p-6 border-2 border-manta-300 hover:border-maguey-600 shadow-md hover:-translate-y-1.5 transition-all flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <span class="text-xs font-bold uppercase tracking-wider text-maguey-600">Arte Popular</span>
                            <span class="text-xs px-2.5 py-0.5 rounded-full bg-manta-200 text-maizAzul-900">Náhuatl</span>
                        </div>
                        <h3 class="font-playfair text-2xl font-bold text-maizAzul-900 mb-1">Totomoxtle</h3>
                        <p class="text-xs font-mono text-maguey-600 mb-4">/To-to-mósh-tle/</p>
                        <div class="p-3.5 rounded-2xl bg-manta-100 border border-manta-300">
                            <p class="text-sm font-bold text-maizAzul-900 mb-1">“Hoja seca de la mazorca de maíz”</p>
                            <p class="text-xs text-obsidiana/80 leading-relaxed">
                                Fibra natural de la milpa que nuestras artesanas transforman en flores ceremoniales y figuras escultóricas llenas de vida.
                            </p>
                        </div>
                    </div>
                    <p class="text-[11px] text-maguey-600 mt-4 font-semibold">✦ Artesanía sustentable</p>
                </div>

            </div>
        </div>
    </section>

    <!-- =========================================================
         5. TRAYECTORIA INTERNACIONAL Y NACIONAL (2016 - 2026)
    ========================================================== -->
    <section id="trayectoria" class="py-20 lg:py-28 bg-textil-pattern text-manta-50 relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-12 reveal">
                <span class="inline-block px-4 py-1.5 rounded-full bg-maizDorado-500/20 border border-maizDorado-500/40 text-maizDorado-400 text-xs font-bold uppercase tracking-widest">
                    Embajadoras Culturales de Tlaxcala
                </span>
                <h2 id="title-trayectoria" class="font-cinzel text-3xl sm:text-4xl lg:text-5xl font-bold text-white">
                    Trayectoria Internacional y Nacional
                </h2>
                <p class="text-manta-200/85 text-base sm:text-lg">
                    Más de una década llevando nuestras danzas, cantos en náhuatl y artesanías a embajadas, consulados, universidades y festivales internacionales (2016 – 2026).
                </p>
            </div>

            <!-- Filtros de Línea del Tiempo -->
            <div class="flex flex-wrap justify-center gap-2.5 mb-14 reveal">
                <button onclick="filterTimeline('all', this)" class="time-filter px-5 py-2.5 rounded-full text-sm font-bold bg-maizDorado-500 text-maizAzul-950 shadow-md transition-all cursor-pointer">
                    Todos los Eventos (8)
                </button>
                <button onclick="filterTimeline('canada', this)" class="time-filter px-5 py-2.5 rounded-full text-sm font-semibold bg-maizAzul-800 text-manta-100 hover:bg-maizAzul-700 border border-white/15 transition-all cursor-pointer">
                    Canadá (2026)
                </button>
                <button onclick="filterTimeline('usa', this)" class="time-filter px-5 py-2.5 rounded-full text-sm font-semibold bg-maizAzul-800 text-manta-100 hover:bg-maizAzul-700 border border-white/15 transition-all cursor-pointer">
                    Estados Unidos (2016 - 2023)
                </button>
            </div>

            <!-- Línea del Tiempo Cronológica (8 Hitos) -->
            <div class="relative max-w-4xl mx-auto">
                <div class="absolute left-6 md:left-1/2 top-0 bottom-0 w-0.5 bg-gradient-to-b from-maizDorado-400 via-textilRojo-500 to-maguey-500 transform md:-translate-x-1/2"></div>

                <div class="space-y-8" id="timeline-items">
                    
                    <!-- 1. Junio 2026 - Ottawa, Canadá -->
                    <div data-region="canada" class="timeline-card relative flex flex-col md:flex-row items-start md:items-center justify-between pl-14 md:pl-0">
                        <div class="md:w-5/12 md:text-right md:pr-8">
                            <span class="inline-block px-3 py-1 rounded-full bg-maizDorado-500 text-maizAzul-950 text-xs font-extrabold uppercase tracking-wider mb-2">
                                Junio 2026
                            </span>
                            <h3 class="font-cinzel text-xl font-bold text-white">Expo México Mujer 2026</h3>
                            <p class="text-sm font-semibold text-maizDorado-400">Ottawa, Canadá</p>
                        </div>
                        <div class="absolute left-4 md:left-1/2 w-5 h-5 rounded-full bg-maizDorado-400 border-4 border-maizAzul-950 transform md:-translate-x-1/2 shadow-lg"></div>
                        <div class="md:w-5/12 md:pl-8 mt-2 md:mt-0">
                            <div class="p-5 rounded-2xl bg-maizAzul-800/85 border border-maizDorado-500/40">
                                <p class="text-sm text-manta-100 leading-relaxed">
                                    Participación por invitación oficial de la <strong>Embajada de México en Canadá</strong> y la <strong>Secretaría de Relaciones Exteriores</strong> en Ottawa, Canadá.
                                </p>
                            </div>
                        </div>
                    </div>

                    <!-- 2. 16 de Septiembre de 2023 - San José, California -->
                    <div data-region="usa" class="timeline-card relative flex flex-col md:flex-row-reverse items-start md:items-center justify-between pl-14 md:pl-0">
                        <div class="md:w-5/12 md:text-left md:pl-8">
                            <span class="inline-block px-3 py-1 rounded-full bg-textilRojo-600 text-white text-xs font-bold uppercase tracking-wider mb-2">
                                16 de Septiembre, 2023
                            </span>
                            <h3 class="font-cinzel text-xl font-bold text-white">Evento del Grito de Independencia</h3>
                            <p class="text-sm font-semibold text-maizDorado-400">San José, California, EE.UU.</p>
                        </div>
                        <div class="absolute left-4 md:left-1/2 w-4 h-4 rounded-full bg-textilRojo-500 border-4 border-maizAzul-950 transform md:-translate-x-1/2"></div>
                        <div class="md:w-5/12 md:pr-8 md:text-right mt-2 md:mt-0">
                            <div class="p-5 rounded-2xl bg-maizAzul-800/75 border border-white/10">
                                <p class="text-sm text-manta-100 leading-relaxed">
                                    Participación artística y cultural en el <strong>Consulado General de México en San José, California</strong>, en el marco de la ceremonia del Grito de Independencia de México.
                                </p>
                            </div>
                        </div>
                    </div>

                    <!-- 3. 8 de Octubre de 2022 - Gran Festival New York Tlan -->
                    <div data-region="usa" class="timeline-card relative flex flex-col md:flex-row items-start md:items-center justify-between pl-14 md:pl-0">
                        <div class="md:w-5/12 md:text-right md:pr-8">
                            <span class="inline-block px-3 py-1 rounded-full bg-maizAzul-700 text-maizDorado-400 text-xs font-bold uppercase tracking-wider mb-2">
                                8 de Octubre, 2022
                            </span>
                            <h3 class="font-cinzel text-xl font-bold text-white">Gran Festival New York Tlan</h3>
                            <p class="text-sm font-semibold text-maizDorado-400">Nueva York, EE.UU.</p>
                        </div>
                        <div class="absolute left-4 md:left-1/2 w-4 h-4 rounded-full bg-maizDorado-400 border-4 border-maizAzul-950 transform md:-translate-x-1/2"></div>
                        <div class="md:w-5/12 md:pl-8 mt-2 md:mt-0">
                            <div class="p-5 rounded-2xl bg-maizAzul-800/75 border border-white/10">
                                <p class="text-sm text-manta-100 leading-relaxed">
                                    Representación cultural de Tlaxcala en el <strong>Gran Festival New York Tlan</strong>, compartiendo nuestras tradiciones con la comunidad mexicana e internacional.
                                </p>
                            </div>
                        </div>
                    </div>

                    <!-- 4. 17 de Septiembre de 2022 - Houston, Texas -->
                    <div data-region="usa" class="timeline-card relative flex flex-col md:flex-row-reverse items-start md:items-center justify-between pl-14 md:pl-0">
                        <div class="md:w-5/12 md:text-left md:pl-8">
                            <span class="inline-block px-3 py-1 rounded-full bg-textilRojo-600 text-white text-xs font-bold uppercase tracking-wider mb-2">
                                17 de Septiembre, 2022
                            </span>
                            <h3 class="font-cinzel text-xl font-bold text-white">212° Aniversario de la Independencia</h3>
                            <p class="text-sm font-semibold text-maizDorado-400">Houston, Texas, EE.UU.</p>
                        </div>
                        <div class="absolute left-4 md:left-1/2 w-4 h-4 rounded-full bg-textilRojo-500 border-4 border-maizAzul-950 transform md:-translate-x-1/2"></div>
                        <div class="md:w-5/12 md:pr-8 md:text-right mt-2 md:mt-0">
                            <div class="p-5 rounded-2xl bg-maizAzul-800/75 border border-white/10">
                                <p class="text-sm text-manta-100 leading-relaxed">
                                    Participación en el <strong>Consulado General de México en Houston, Texas</strong>, en la Verbena Popular celebrando el 212 Aniversario de la Independencia de México.
                                </p>
                            </div>
                        </div>
                    </div>

                    <!-- 5. Abril y Octubre 2018 - Universidad de Massachusetts -->
                    <div data-region="usa" class="timeline-card relative flex flex-col md:flex-row items-start md:items-center justify-between pl-14 md:pl-0">
                        <div class="md:w-5/12 md:text-right md:pr-8">
                            <span class="inline-block px-3 py-1 rounded-full bg-maguey-600 text-white text-xs font-bold uppercase tracking-wider mb-2">
                                Abril y Octubre, 2018
                            </span>
                            <h3 class="font-cinzel text-xl font-bold text-white">Universidad de Massachusetts</h3>
                            <p class="text-sm font-semibold text-maizDorado-400">Massachusetts, EE.UU.</p>
                        </div>
                        <div class="absolute left-4 md:left-1/2 w-4 h-4 rounded-full bg-maguey-500 border-4 border-maizAzul-950 transform md:-translate-x-1/2"></div>
                        <div class="md:w-5/12 md:pl-8 mt-2 md:mt-0">
                            <div class="p-5 rounded-2xl bg-maizAzul-800/75 border border-white/10">
                                <p class="text-sm text-manta-100 leading-relaxed">
                                    Invitación especial para realizar un intercambio cultural representando nuestros bailes tradicionales y cantos originarios en lengua náhuatl.
                                </p>
                            </div>
                        </div>
                    </div>

                    <!-- 6. Abril 2016 - Ciudades Hermanas A.C. New York -->
                    <div data-region="usa" class="timeline-card relative flex flex-col md:flex-row-reverse items-start md:items-center justify-between pl-14 md:pl-0">
                        <div class="md:w-5/12 md:text-left md:pl-8">
                            <span class="inline-block px-3 py-1 rounded-full bg-maizAzul-700 text-maizDorado-400 text-xs font-bold uppercase tracking-wider mb-2">
                                Abril, 2016
                            </span>
                            <h3 class="font-cinzel text-xl font-bold text-white">Ciudades Hermanas A.C.</h3>
                            <p class="text-sm font-semibold text-maizDorado-400">New York, EE.UU.</p>
                        </div>
                        <div class="absolute left-4 md:left-1/2 w-4 h-4 rounded-full bg-maizDorado-400 border-4 border-maizAzul-950 transform md:-translate-x-1/2"></div>
                        <div class="md:w-5/12 md:pr-8 md:text-right mt-2 md:mt-0">
                            <div class="p-5 rounded-2xl bg-maizAzul-800/75 border border-white/10">
                                <p class="text-sm text-manta-100 leading-relaxed">
                                    Entrevista cultural por invitación de <strong>Ciudades Hermanas A.C. New York</strong> para difundir la labor comunitaria del grupo.
                                </p>
                            </div>
                        </div>
                    </div>

                    <!-- 7. Marzo 2016 - New Haven -->
                    <div data-region="usa" class="timeline-card relative flex flex-col md:flex-row items-start md:items-center justify-between pl-14 md:pl-0">
                        <div class="md:w-5/12 md:text-right md:pr-8">
                            <span class="inline-block px-3 py-1 rounded-full bg-textilRojo-600 text-white text-xs font-bold uppercase tracking-wider mb-2">
                                Marzo, 2016
                            </span>
                            <h3 class="font-cinzel text-xl font-bold text-white">Presentación Cultural en New Haven</h3>
                            <p class="text-sm font-semibold text-maizDorado-400">New Haven, Connecticut, EE.UU.</p>
                        </div>
                        <div class="absolute left-4 md:left-1/2 w-4 h-4 rounded-full bg-textilRojo-500 border-4 border-maizAzul-950 transform md:-translate-x-1/2"></div>
                        <div class="md:w-5/12 md:pl-8 mt-2 md:mt-0">
                            <div class="p-5 rounded-2xl bg-maizAzul-800/75 border border-white/10">
                                <p class="text-sm text-manta-100 leading-relaxed">
                                    Invitación para representar nuestros bailes tradicionales tlaxcaltecas y cantos en náhuatl ante la comunidad de New Haven.
                                </p>
                            </div>
                        </div>
                    </div>

                    <!-- 8. Febrero 2016 - Universidad de Yukón -->
                    <div data-region="usa" class="timeline-card relative flex flex-col md:flex-row-reverse items-start md:items-center justify-between pl-14 md:pl-0">
                        <div class="md:w-5/12 md:text-left md:pl-8">
                            <span class="inline-block px-3 py-1 rounded-full bg-maguey-600 text-white text-xs font-bold uppercase tracking-wider mb-2">
                                Febrero, 2016
                            </span>
                            <h3 class="font-cinzel text-xl font-bold text-white">Conferencia en Universidad de Yukón</h3>
                            <p class="text-sm font-semibold text-maizDorado-400">Universidad de Yukón (UConn)</p>
                        </div>
                        <div class="absolute left-4 md:left-1/2 w-4 h-4 rounded-full bg-maguey-500 border-4 border-maizAzul-950 transform md:-translate-x-1/2"></div>
                        <div class="md:w-5/12 md:pr-8 md:text-right mt-2 md:mt-0">
                            <div class="p-5 rounded-2xl bg-maizAzul-800/75 border border-white/10">
                                <p class="text-sm text-manta-100 leading-relaxed">
                                    Conferencia académica compartiendo las experiencias de vida, organización comunitaria y preservación cultural de nuestro colectivo.
                                </p>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         6. TALLERES Y CURSOS ARTESANALES (2015 - 2026 ACTUALIDAD)
    ========================================================== -->
    <section id="talleres" class="py-20 lg:py-28 bg-manta-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-16 reveal">
                <span class="inline-block px-4 py-1.5 rounded-full bg-maguey-100 text-maguey-700 text-xs font-bold uppercase tracking-widest">
                    Formación y Oficios Tradicionales (2015 – 2026)
                </span>
                <h2 id="title-talleres" class="font-cinzel text-3xl sm:text-4xl lg:text-5xl font-bold text-maizAzul-900">
                    Talleres y Cursos Culturales
                </h2>
                <p class="text-obsidiana/80 text-base sm:text-lg">
                    Impartimos talleres prácticos de arte popular, herbolaria y lengua náhuatl. Selecciona cualquier curso para solicitar información e inscribirte directamente.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                
                <!-- 1. Elaboración de Velas Artesanales y Clases de Náhuatl (2026 - Actualidad) -->
                <div class="card-artesanal bg-manta-50 rounded-3xl p-7 border-2 border-maizDorado-500 shadow-lg flex flex-col justify-between relative reveal">
                    <div class="absolute top-4 right-4">
                        <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-maguey-600 text-white text-xs font-bold">
                            <span class="w-2 h-2 rounded-full bg-maizDorado-400 animate-ping"></span>
                            2026 • Actualidad
                        </span>
                    </div>
                    <div>
                        <span class="text-xs font-bold text-maizDorado-600 uppercase tracking-wider">2026 – Actualidad</span>
                        <h3 class="font-cinzel text-xl font-bold text-maizAzul-900 mt-2 mb-3 pr-24">
                            Elaboración de Velas Artesanales y Clases de Náhuatl
                        </h3>
                        <p class="text-sm text-obsidiana/80 leading-relaxed mb-4">
                            Taller formativo que une la cerería artística tradicional con la enseñanza estructurada de nuestra lengua originaria.
                        </p>
                        <div class="space-y-1.5 text-xs font-semibold text-maizAzul-900 bg-manta-200/75 p-4 rounded-2xl">
                            <p>• <strong>Cerería:</strong> Figuras, flores y ceras artesanales.</p>
                            <p>• <strong>Lengua Náhuatl:</strong> Teoría, vocabulario y pronunciación.</p>
                        </div>
                    </div>
                    <button onclick="requestWorkshop('Elaboración de Velas Artesanales y Clases de Náhuatl (2026 - Actualidad)')" class="mt-6 w-full py-3.5 px-4 rounded-xl bg-maizAzul-900 hover:bg-maizAzul-800 text-white font-bold text-sm transition-colors cursor-pointer flex items-center justify-center gap-2">
                        <span>Solicitar información</span>
                        <span>→</span>
                    </button>
                </div>

                <!-- 2. Bisutería de Semillas y Chaquira (2025 - 2026) -->
                <div class="card-artesanal bg-manta-50 rounded-3xl p-7 border-2 border-maizDorado-500/70 shadow-md flex flex-col justify-between relative reveal">
                    <div class="absolute top-4 right-4">
                        <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-maguey-600 text-white text-xs font-bold">
                            2025 – 2026
                        </span>
                    </div>
                    <div>
                        <span class="text-xs font-bold text-maizDorado-600 uppercase tracking-wider">2025 – 2026</span>
                        <h3 class="font-cinzel text-xl font-bold text-maizAzul-900 mt-2 mb-3 pr-20">
                            Bisutería de Semillas y Chaquira
                        </h3>
                        <p class="text-sm text-obsidiana/80 leading-relaxed mb-4">
                            Diseño y tejido de joyería artesanal combinando semillas naturales con chaquira tradicional.
                        </p>
                        <div class="space-y-1.5 text-xs font-semibold text-maizAzul-900 bg-manta-200/75 p-4 rounded-2xl">
                            <p>• <strong>Piezas:</strong> Aretes, pulseras, cadenas y collares.</p>
                        </div>
                    </div>
                    <button onclick="requestWorkshop('Bisutería de Semillas y Chaquira (2025 - 2026)')" class="mt-6 w-full py-3.5 px-4 rounded-xl bg-maizAzul-900 hover:bg-maizAzul-800 text-white font-bold text-sm transition-colors cursor-pointer flex items-center justify-center gap-2">
                        <span>Solicitar información</span>
                        <span>→</span>
                    </button>
                </div>

                <!-- 3. Medicina Tradicional (2020 - 2022) -->
                <div class="card-artesanal bg-manta-50 rounded-3xl p-7 border border-manta-300 shadow-sm flex flex-col justify-between reveal">
                    <div>
                        <span class="text-xs font-bold text-maguey-600 uppercase tracking-wider">2020 – 2022</span>
                        <h3 class="font-cinzel text-xl font-bold text-maizAzul-900 mt-2 mb-3">
                            Medicina Tradicional
                        </h3>
                        <p class="text-sm text-obsidiana/80 leading-relaxed mb-4">
                            Preparación artesanal de remedios naturales y cosmética herbolaria con plantas medicinales.
                        </p>
                        <div class="space-y-1.5 text-xs font-semibold text-maizAzul-900 bg-manta-200/75 p-4 rounded-2xl">
                            <p>• <strong>Elaboración:</strong> Tónicos, jarabes, pomadas, jabones, tintes, aceites y cremas.</p>
                        </div>
                    </div>
                    <button onclick="requestWorkshop('Taller de Medicina Tradicional (2020 - 2022)')" class="mt-6 w-full py-3.5 px-4 rounded-xl bg-manta-200 hover:bg-maizAzul-900 text-maizAzul-900 hover:text-white font-bold text-sm transition-colors cursor-pointer flex items-center justify-center gap-2">
                        <span>Solicitar información</span>
                        <span>→</span>
                    </button>
                </div>

                <!-- 4. Artesanías de Hoja de Maíz / Totomoxtle (2019 - 2022) -->
                <div class="card-artesanal bg-manta-50 rounded-3xl p-7 border border-manta-300 shadow-sm flex flex-col justify-between reveal">
                    <div>
                        <span class="text-xs font-bold text-maizDorado-600 uppercase tracking-wider">2019 – 2022</span>
                        <h3 class="font-cinzel text-xl font-bold text-maizAzul-900 mt-2 mb-3">
                            Artesanías de Hoja de Maíz (Totomoxtle)
                        </h3>
                        <p class="text-sm text-obsidiana/80 leading-relaxed mb-4">
                            Aprovechamiento artístico de la hoja seca de maíz mediante técnicas tradicionales de moldeado.
                        </p>
                        <div class="space-y-1.5 text-xs font-semibold text-maizAzul-900 bg-manta-200/75 p-4 rounded-2xl">
                            <p>• <strong>Creaciones:</strong> Flores y figuras artesanales.</p>
                        </div>
                    </div>
                    <button onclick="requestWorkshop('Artesanías de Hoja de Maíz / Totomoxtle (2019 - 2022)')" class="mt-6 w-full py-3.5 px-4 rounded-xl bg-manta-200 hover:bg-maizAzul-900 text-maizAzul-900 hover:text-white font-bold text-sm transition-colors cursor-pointer flex items-center justify-center gap-2">
                        <span>Solicitar información</span>
                        <span>→</span>
                    </button>
                </div>

                <!-- 5. Bordado y Deshilado (2015 - 2022) -->
                <div class="card-artesanal bg-manta-50 rounded-3xl p-7 border border-manta-300 shadow-sm flex flex-col justify-between md:col-span-2 lg:col-span-2 reveal">
                    <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
                        <div class="md:col-span-7">
                            <span class="text-xs font-bold text-textilRojo-600 uppercase tracking-wider">2015 – 2022</span>
                            <h3 class="font-cinzel text-xl font-bold text-maizAzul-900 mt-2 mb-3">
                                Bordado y Deshilado Tradicional
                            </h3>
                            <p class="text-sm text-obsidiana/80 leading-relaxed">
                                Enseñanza de puntadas tradicionales, deshilado fino y confección textil representativa de San Luis Teolocholco y Tlaxcala.
                            </p>
                        </div>
                        <div class="md:col-span-5 bg-textilRojo-100/75 p-4 rounded-2xl border border-textilRojo-600/20">
                            <p class="text-xs font-bold text-textilRojo-700 mb-1.5">Piezas que elaboramos:</p>
                            <p class="text-xs font-semibold text-maizAzul-900 leading-relaxed">
                                • Manteles y carpetas<br>
                                • Servilletas tradicionales<br>
                                • Rebozos y blusas bordadas
                            </p>
                        </div>
                    </div>
                    <button onclick="requestWorkshop('Taller de Bordado y Deshilado (2015 - 2022)')" class="mt-6 w-full py-3.5 px-4 rounded-xl bg-manta-200 hover:bg-maizAzul-900 text-maizAzul-900 hover:text-white font-bold text-sm transition-colors cursor-pointer flex items-center justify-center gap-2">
                        <span>Solicitar información</span>
                        <span>→</span>
                    </button>
                </div>

            </div>
        </div>
    </section>

    <!-- =========================================================
         7. APTITUDES DEL GRUPO
    ========================================================== -->
    <section id="aptitudes" class="py-16 lg:py-24 bg-manta-50 border-t border-manta-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-3 mb-12 reveal">
                <span class="inline-block px-4 py-1.5 rounded-full bg-maizDorado-100 text-maizDorado-600 text-xs font-bold uppercase tracking-widest">
                    Fortalezas Organizativas y Creativas
                </span>
                <h2 id="title-aptitudes" class="font-cinzel text-3xl sm:text-4xl font-bold text-maizAzul-900">
                    Aptitudes del Grupo
                </h2>
                <p class="text-obsidiana/80 text-base">
                    Nuestra trayectoria nacional e internacional está respaldada por una sólida organización comunitaria y profesionalismo en cada presentación.
                </p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5 reveal">
                <div class="p-5 rounded-2xl bg-manta-100 border border-manta-300 flex items-center gap-4">
                    <div class="w-11 h-11 rounded-xl bg-maizAzul-900 text-maizDorado-400 flex items-center justify-center shrink-0 font-bold text-lg">01</div>
                    <span class="font-bold text-maizAzul-900 text-sm sm:text-base">Trabajo en equipo</span>
                </div>
                <div class="p-5 rounded-2xl bg-manta-100 border border-manta-300 flex items-center gap-4">
                    <div class="w-11 h-11 rounded-xl bg-textilRojo-600 text-white flex items-center justify-center shrink-0 font-bold text-lg">02</div>
                    <span class="font-bold text-maizAzul-900 text-sm sm:text-base">Manejo de grupos</span>
                </div>
                <div class="p-5 rounded-2xl bg-manta-100 border border-manta-300 flex items-center gap-4">
                    <div class="w-11 h-11 rounded-xl bg-maguey-600 text-white flex items-center justify-center shrink-0 font-bold text-lg">03</div>
                    <span class="font-bold text-maizAzul-900 text-sm sm:text-base">Flexibilidad</span>
                </div>
                <div class="p-5 rounded-2xl bg-manta-100 border border-manta-300 flex items-center gap-4">
                    <div class="w-11 h-11 rounded-xl bg-maizDorado-500 text-maizAzul-950 flex items-center justify-center shrink-0 font-bold text-lg">04</div>
                    <span class="font-bold text-maizAzul-900 text-sm sm:text-base">Creatividad</span>
                </div>
                <div class="p-5 rounded-2xl bg-manta-100 border border-manta-300 flex items-center gap-4">
                    <div class="w-11 h-11 rounded-xl bg-textilRojo-600 text-white flex items-center justify-center shrink-0 font-bold text-lg">05</div>
                    <span class="font-bold text-maizAzul-900 text-sm sm:text-base">Creación de contenido</span>
                </div>
                <div class="p-5 rounded-2xl bg-manta-100 border border-manta-300 flex items-center gap-4">
                    <div class="w-11 h-11 rounded-xl bg-maizAzul-900 text-maizDorado-400 flex items-center justify-center shrink-0 font-bold text-lg">06</div>
                    <span class="font-bold text-maizAzul-900 text-sm sm:text-base">Definición de estrategias</span>
                </div>
                <div class="p-5 rounded-2xl bg-manta-100 border border-manta-300 flex items-center gap-4 sm:col-span-2">
                    <div class="w-11 h-11 rounded-xl bg-maguey-600 text-white flex items-center justify-center shrink-0 font-bold text-lg">07</div>
                    <span class="font-bold text-maizAzul-900 text-sm sm:text-base">Administradoras de actividades y tiempos</span>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         8. CONTACTO, UBICACIÓN Y REDES SOCIALES OFICIALES
    ========================================================== -->
    <section id="contacto" class="py-20 lg:py-28 bg-manta-200/80 border-t border-manta-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-16 reveal">
                <span class="inline-block px-4 py-1.5 rounded-full bg-textilRojo-100 text-textilRojo-700 text-xs font-bold uppercase tracking-widest">
                    Contrataciones, Eventos y Talleres
                </span>
                <h2 id="title-contacto" class="font-cinzel text-3xl sm:text-4xl lg:text-5xl font-bold text-maizAzul-900">
                    Contacto y Redes Oficiales
                </h2>
                <p class="text-obsidiana/80 text-base sm:text-lg">
                    Invita al Grupo Cultural <strong>Yoltlaol Yahuitl</strong> a tu evento, festival, embajada o institución educativa, o inscríbete a nuestros talleres artesanales.
                </p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
                
                <!-- Columna Izquierda: Datos Directos y Redes Sociales -->
                <div class="lg:col-span-5 space-y-6 reveal">
                    
                    <div class="bg-maizAzul-900 text-manta-50 rounded-3xl p-7 shadow-xl border border-maizDorado-500/30 space-y-6">
                        <h3 class="font-cinzel text-2xl font-bold text-maizDorado-400">
                            Información Directa
                        </h3>

                        <!-- Ubicación -->
                        <div class="flex items-start gap-4">
                            <div class="w-11 h-11 rounded-xl bg-maizAzul-800 text-maizDorado-400 flex items-center justify-center shrink-0">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                                </svg>
                            </div>
                            <div>
                                <span class="block text-xs text-manta-300 uppercase tracking-wider font-semibold">Ubicación</span>
                                <p class="font-semibold text-white text-base">San Luis Teolocholco, Tlaxcala</p>
                                <p class="text-sm text-manta-200">C.P. 90850, México</p>
                            </div>
                        </div>

                        <!-- Teléfono y WhatsApp -->
                        <div class="flex items-start gap-4">
                            <div class="w-11 h-11 rounded-xl bg-maizAzul-800 text-maizDorado-400 flex items-center justify-center shrink-0">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                                </svg>
                            </div>
                            <div class="w-full">
                                <span class="block text-xs text-manta-300 uppercase tracking-wider font-semibold">Teléfono y WhatsApp</span>
                                <p class="font-bold text-white text-lg tracking-wide">246 173 2299</p>
                                <div class="flex flex-wrap gap-2 mt-2">
                                    <a href="tel:+522461732299" class="px-3.5 py-1.5 rounded-xl bg-maizAzul-800 hover:bg-maizAzul-700 text-xs font-semibold text-white border border-white/15 transition-colors">
                                        Llamar
                                    </a>
                                    <a href="https://wa.me/522461732299?text=Hola%20Grupo%20Cultural%20Yoltlaol%20Yahuitl,%20me%20gustar%C3%ADa%20solicitar%20informaci%C3%B3n." target="_blank" rel="noopener noreferrer" class="px-3.5 py-1.5 rounded-xl bg-maguey-600 hover:bg-maguey-500 text-xs font-bold text-white transition-colors">
                                        WhatsApp Directo
                                    </a>
                                </div>
                            </div>
                        </div>

                        <!-- Correo Electrónico -->
                        <div class="flex items-start gap-4">
                            <div class="w-11 h-11 rounded-xl bg-maizAzul-800 text-maizDorado-400 flex items-center justify-center shrink-0">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
                                </svg>
                            </div>
                            <div class="w-full overflow-hidden">
                                <span class="block text-xs text-manta-300 uppercase tracking-wider font-semibold">Correo Electrónico</span>
                                <p class="font-semibold text-white text-sm sm:text-base break-all">
                                    yoltlaolgrupocultural@gmail.com
                                </p>
                                <div class="flex flex-wrap gap-2 mt-2">
                                    <a href="mailto:yoltlaolgrupocultural@gmail.com" class="px-3.5 py-1.5 rounded-xl bg-maizDorado-500 hover:bg-maizDorado-400 text-maizAzul-950 text-xs font-bold transition-colors">
                                        Escribir Correo
                                    </a>
                                    <button onclick="copyEmail()" id="copy-email-btn" class="px-3.5 py-1.5 rounded-xl bg-maizAzul-800 hover:bg-maizAzul-700 text-xs font-semibold text-white border border-white/15 transition-colors cursor-pointer">
                                        Copiar Correo
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Redes Sociales Oficiales -->
                    <div class="bg-manta-50 rounded-3xl p-6 sm:p-7 border border-manta-300 shadow-md space-y-4">
                        <h3 class="font-cinzel text-xl font-bold text-maizAzul-900">
                            Redes Sociales Oficiales
                        </h3>
                        <p class="text-xs sm:text-sm text-obsidiana/75">
                            Sigue nuestras actividades, presentaciones y creaciones artesanales:
                        </p>

                        <div class="space-y-3">
                            <!-- Facebook -->
                            <a href="https://www.facebook.com/share/1AdmRKT7CL/" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between p-4 rounded-2xl bg-[#1877F2]/10 hover:bg-[#1877F2]/20 border border-[#1877F2]/25 transition-all group">
                                <div class="flex items-center gap-3.5">
                                    <div class="w-10 h-10 rounded-xl bg-[#1877F2] text-white flex items-center justify-center shrink-0">
                                        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                                            <path d="M22 12c0-5.52-4.48-10-10-10S2 6.48 2 12c0 4.84 3.44 8.87 8 9.8V15H8v-3h2V9.5C10 7.57 11.57 6 13.5 6H16v3h-2c-.55 0-1 .45-1 1v2h3v3h-3v6.95c5.05-.5 9-4.76 9-9.95z"/>
                                        </svg>
                                    </div>
                                    <div>
                                        <span class="block font-bold text-maizAzul-900 text-sm">Facebook</span>
                                        <span class="block text-xs text-obsidiana/70">Yoltlaol Yahuitl</span>
                                    </div>
                                </div>
                                <span class="text-xs font-bold text-[#1877F2] group-hover:translate-x-1 transition-transform">Seguir →</span>
                            </a>

                            <!-- Instagram -->
                            <a href="https://www.instagram.com/yoltlaol.yahuitl?hvrq=MTI4NWdsd3NtM21ycw==" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between p-4 rounded-2xl bg-textilRojo-100/80 hover:bg-textilRojo-100 border border-textilRojo-600/20 transition-all group">
                                <div class="flex items-center gap-3.5">
                                    <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-amber-500 via-pink-600 to-purple-600 text-white flex items-center justify-center shrink-0">
                                        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                                            <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
                                        </svg>
                                    </div>
                                    <div>
                                        <span class="block font-bold text-maizAzul-900 text-sm">Instagram</span>
                                        <span class="block text-xs text-obsidiana/70">@yoltlaol.yahuitl</span>
                                    </div>
                                </div>
                                <span class="text-xs font-bold text-textilRojo-600 group-hover:translate-x-1 transition-transform">Seguir →</span>
                            </a>

                            <!-- TikTok -->
                            <a href="https://www.tiktok.com/@yoltlaol.yahuitl?_r=1&_t=ZS-9BxciZ1QJK4" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between p-4 rounded-2xl bg-maizAzul-100/70 hover:bg-maizAzul-100 border border-maizAzul-900/15 transition-all group">
                                <div class="flex items-center gap-3.5">
                                    <div class="w-10 h-10 rounded-xl bg-maizAzul-950 text-white flex items-center justify-center shrink-0">
                                        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                                            <path d="M19.59 6.69a4.83 4.83 0 0 1-3.77-4.25V2h-3.45v13.67a2.89 2.89 0 0 1-5.2 1.74 2.89 2.89 0 0 1 2.31-4.64 2.93 2.93 0 0 1 .88.13V9.4a6.84 6.84 0 0 0-1-.05A6.33 6.33 0 0 0 5 20.1a6.34 6.34 0 0 0 10.86-4.43v-7a8.16 8.16 0 0 0 4.77 1.52v-3.4a4.85 4.85 0 0 1-1-.1z"/>
                                        </svg>
                                    </div>
                                    <div>
                                        <span class="block font-bold text-maizAzul-900 text-sm">TikTok</span>
                                        <span class="block text-xs text-obsidiana/70">@yoltlaol.yahuitl</span>
                                    </div>
                                </div>
                                <span class="text-xs font-bold text-maizAzul-900 group-hover:translate-x-1 transition-transform">Seguir →</span>
                            </a>
                        </div>
                    </div>
                </div>

                <!-- Columna Derecha: Formulario Interactivo de Contacto -->
                <div class="lg:col-span-7 reveal">
                    <div class="bg-manta-50 rounded-3xl p-7 sm:p-10 border-2 border-manta-300 shadow-xl">
                        <h3 class="font-cinzel text-2xl sm:text-3xl font-bold text-maizAzul-900 mb-2">
                            Formulario de Contacto e Inscripción
                        </h3>
                        <p class="text-sm text-obsidiana/75 mb-6">
                            Completa los datos para contratar presentaciones, invitarnos a eventos o inscribirte a nuestros talleres.
                        </p>

                        <form id="contact-form" onsubmit="handleFormSubmit(event)" class="space-y-5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                                <div>
                                    <label for="nombre" class="block text-xs font-bold uppercase tracking-wider text-maizAzul-900 mb-2">
                                        Nombre Completo *
                                    </label>
                                    <input type="text" id="nombre" required placeholder="Ej. María Elena Hernández" class="w-full px-4 py-3.5 rounded-xl bg-manta-100 border border-manta-300 text-obsidiana focus:outline-none focus:border-maizAzul-800 focus:ring-2 focus:ring-maizAzul-800/20 text-sm">
                                </div>

                                <div>
                                    <label for="institucion" class="block text-xs font-bold uppercase tracking-wider text-maizAzul-900 mb-2">
                                        Institución, Evento o Ciudad
                                    </label>
                                    <input type="text" id="institucion" placeholder="Ej. Festival Cultural / Escuela / Particular" class="w-full px-4 py-3.5 rounded-xl bg-manta-100 border border-manta-300 text-obsidiana focus:outline-none focus:border-maizAzul-800 focus:ring-2 focus:ring-maizAzul-800/20 text-sm">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                                <div>
                                    <label for="telefono" class="block text-xs font-bold uppercase tracking-wider text-maizAzul-900 mb-2">
                                        Teléfono o Correo de Contacto *
                                    </label>
                                    <input type="text" id="telefono" required placeholder="Ej. 246 000 0000 o correo@ejemplo.com" class="w-full px-4 py-3.5 rounded-xl bg-manta-100 border border-manta-300 text-obsidiana focus:outline-none focus:border-maizAzul-800 focus:ring-2 focus:ring-maizAzul-800/20 text-sm">
                                </div>

                                <div>
                                    <label for="interes" class="block text-xs font-bold uppercase tracking-wider text-maizAzul-900 mb-2">
                                        Motivo de Contacto *
                                    </label>
                                    <select id="interes" class="w-full px-4 py-3.5 rounded-xl bg-manta-100 border border-manta-300 text-obsidiana focus:outline-none focus:border-maizAzul-800 focus:ring-2 focus:ring-maizAzul-800/20 text-sm font-medium">
                                        <option value="Presentación Artística (Danzas y Cantos)">Presentación Artística (Danzas y Cantos)</option>
                                        <option value="Inscripción a Taller o Curso Cultural">Inscripción a Taller o Curso Cultural</option>
                                        <option value="Compra de Artesanías / Medicina Tradicional">Compra de Artesanías / Medicina Tradicional</option>
                                        <option value="Muestra Gastronómica y Artesanal">Muestra Gastronómica y Artesanal</option>
                                        <option value="Invitación a Evento / Prensa Internacional">Invitación a Evento / Prensa Internacional</option>
                                    </select>
                                </div>
                            </div>

                            <div>
                                <label for="mensaje" class="block text-xs font-bold uppercase tracking-wider text-maizAzul-900 mb-2">
                                    Mensaje o Detalles *
                                </label>
                                <textarea id="mensaje" rows="4" required placeholder="Indica el taller de tu interés, fecha del evento o detalles de tu solicitud..." class="w-full px-4 py-3.5 rounded-xl bg-manta-100 border border-manta-300 text-obsidiana focus:outline-none focus:border-maizAzul-800 focus:ring-2 focus:ring-maizAzul-800/20 text-sm"></textarea>
                            </div>

                            <button type="submit" class="w-full py-4 px-6 rounded-2xl bg-textilRojo-600 hover:bg-textilRojo-500 text-white font-bold text-base shadow-lg shadow-textilRojo-600/25 transition-all cursor-pointer flex items-center justify-center gap-2">
                                <span>Preparar Solicitud</span>
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
                                </svg>
                            </button>
                        </form>

                        <!-- Confirmación Visual con Envío Directo por WhatsApp o Correo -->
                        <div id="form-confirmation" class="hidden mt-6 p-6 rounded-2xl bg-maguey-100 border-2 border-maguey-600 text-maizAzul-900 space-y-4">
                            <div class="flex items-center gap-3">
                                <div class="w-10 h-10 rounded-full bg-maguey-600 text-white flex items-center justify-center shrink-0 font-bold">
                                    ✓
                                </div>
                                <div>
                                    <h4 class="font-cinzel font-bold text-lg text-maguey-700">¡Tlazohcamati! Solicitud Lista</h4>
                                    <p class="text-xs text-obsidiana/80">Elige cómo deseas enviarla directamente al grupo:</p>
                                </div>
                            </div>
                            <p id="confirmation-summary" class="text-sm text-obsidiana leading-relaxed"></p>
                            <div class="flex flex-wrap gap-3 pt-1">
                                <a id="whatsapp-direct-link" href="#" target="_blank" rel="noopener noreferrer" class="px-4 py-2.5 rounded-xl bg-maguey-600 hover:bg-maguey-700 text-white text-xs font-bold transition-colors">
                                    Enviar por WhatsApp (246 173 2299)
                                </a>
                                <a id="mailto-direct-link" href="#" class="px-4 py-2.5 rounded-xl bg-maizAzul-900 hover:bg-maizAzul-800 text-white text-xs font-bold transition-colors">
                                    Enviar por Correo Electrónico
                                </a>
                                <button onclick="resetForm()" class="px-4 py-2.5 rounded-xl bg-white border border-manta-300 text-maizAzul-900 text-xs font-semibold hover:bg-manta-100 cursor-pointer">
                                    Editar datos
                                </button>
                            </div>
                        </div>

                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- =========================================================
         9. PIE DE PÁGINA
    ========================================================== -->
    <div class="cenefa-tlaxcalteca"></div>
    <footer class="bg-maizAzul-950 text-manta-200 pt-16 pb-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-10 pb-12 border-b border-white/10">
                
                <div class="space-y-4">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-maizAzul-900 border border-maizDorado-500/50 flex items-center justify-center text-maizDorado-400 font-cinzel font-bold">
                            YY
                        </div>
                        <div>
                            <span class="block font-cinzel font-bold text-lg text-white">YOLTLAOL YAHUILT</span>
                            <span class="block text-xs text-maizDorado-400">Corazón de Maíz Azul</span>
                        </div>
                    </div>
                    <p class="text-sm text-manta-200/80 leading-relaxed">
                        Promotoras y emprendedoras culturales de San Luis Teolocholco, Tlaxcala. Más de 12 años preservando nuestras danzas, cantos en náhuatl, gastronomía, artesanías y medicina tradicional.
                    </p>
                </div>

                <div>
                    <h4 class="font-cinzel font-bold text-white text-base mb-4">Secciones</h4>
                    <ul class="space-y-2 text-sm">
                        <li><a href="#inicio" class="hover:text-maizDorado-400 transition-colors">Inicio</a></li>
                        <li><a href="#pilares" class="hover:text-maizDorado-400 transition-colors">Pilares Culturales</a></li>
                        <li><a href="#voces-nahuatl" class="hover:text-maizDorado-400 transition-colors">Voces en Náhuatl</a></li>
                        <li><a href="#trayectoria" class="hover:text-maizDorado-400 transition-colors">Trayectoria (2016 – 2026)</a></li>
                        <li><a href="#talleres" class="hover:text-maizDorado-400 transition-colors">Talleres y Cursos</a></li>
                    </ul>
                </div>

                <div class="space-y-4">
                    <h4 class="font-cinzel font-bold text-white text-base">San Luis Teolocholco, Tlaxcala</h4>
                    <p class="text-sm text-manta-200/80">
                        C.P. 90850 • Tel / WhatsApp: <a href="tel:+522461732299" class="text-maizDorado-400 hover:underline">246 173 2299</a><br>
                        <a href="mailto:yoltlaolgrupocultural@gmail.com" class="text-maizDorado-400 hover:underline">yoltlaolgrupocultural@gmail.com</a>
                    </p>
                    <div class="flex flex-wrap items-center gap-2.5 pt-1">
                        <a href="https://www.facebook.com/share/1AdmRKT7CL/" target="_blank" rel="noopener noreferrer" class="px-3.5 py-2 rounded-xl bg-maizAzul-900 hover:bg-maizAzul-800 border border-white/10 text-xs font-semibold text-white transition-colors">
                            Facebook
                        </a>
                        <a href="https://www.instagram.com/yoltlaol.yahuitl?hvrq=MTI4NWdsd3NtM21ycw==" target="_blank" rel="noopener noreferrer" class="px-3.5 py-2 rounded-xl bg-maizAzul-900 hover:bg-maizAzul-800 border border-white/10 text-xs font-semibold text-white transition-colors">
                            Instagram
                        </a>
                        <a href="https://www.tiktok.com/@yoltlaol.yahuitl?_r=1&_t=ZS-9BxciZ1QJK4" target="_blank" rel="noopener noreferrer" class="px-3.5 py-2 rounded-xl bg-maizAzul-900 hover:bg-maizAzul-800 border border-white/10 text-xs font-semibold text-white transition-colors">
                            TikTok
                        </a>
                    </div>
                </div>
            </div>

            <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-manta-300/70 gap-4">
                <p>© 2026 Grupo Cultural Yoltlaol Yahuitl (Corazón de Maíz Azul). Todos los derechos reservados.</p>
                <p>San Luis Teolocholco, Tlaxcala, México.</p>
            </div>
        </div>
    </footer>

    <!-- =========================================================
         JAVASCRIPT INTERACTIVO
    ========================================================== -->
    <script>
        // 1. Menú Móvil
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        const mobileLinks = document.querySelectorAll('.mobile-link');

        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        mobileLinks.forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
            });
        });

        // 2. Interruptor Simbólico Español / Náhuatl
        let isNahuatlMode = false;
        function toggleLanguage() {
            isNahuatlMode = !isNahuatlMode;
            const navLinks = document.querySelectorAll('nav a[data-es]');
            const navSubtitle = document.getElementById('nav-subtitle');
            const heroGreeting = document.getElementById('hero-greeting');
            const langLabel = document.getElementById('lang-label');

            const titlePilares = document.getElementById('title-pilares');
            const titleNahuatl = document.getElementById('title-nahuatl');
            const titleTrayectoria = document.getElementById('title-trayectoria');
            const titleTalleres = document.getElementById('title-talleres');
            const titleAptitudes = document.getElementById('title-aptitudes');
            const titleContacto = document.getElementById('title-contacto');

            navLinks.forEach(link => {
                link.textContent = isNahuatlMode ? link.getAttribute('data-nah') : link.getAttribute('data-es');
            });

            if (isNahuatlMode) {
                navSubtitle.textContent = "Toyollo Yahuitl • Tlaxcallan";
                heroGreeting.textContent = "“Ximopanolti ipan toyollo — Bienvenidos al corazón de nuestra cultura”";
                langLabel.textContent = "NÁHUATL / ES";
                titlePilares.textContent = "Macuilli Tlamantli — Pilares Culturales";
                titleNahuatl.textContent = "Nahuatlahtolli — Voces en Náhuatl";
                titleTrayectoria.textContent = "To-Ohtli — Trayectoria Internacional";
                titleTalleres.textContent = "Tlamachtilistli — Talleres y Cursos";
                titleAptitudes.textContent = "Tochicahualistli — Aptitudes del Grupo";
                titleContacto.textContent = "Xitechnotsa — Contacto Oficial";
            } else {
                navSubtitle.textContent = "Corazón de Maíz Azul";
                heroGreeting.textContent = "“Ximopanolti — Bienvenidos al corazón vivo de nuestras raíces”";
                langLabel.textContent = "ES / NÁHUATL";
                titlePilares.textContent = "Cinco Pilares de Nuestra Cultura";
                titleNahuatl.textContent = "Voces en Náhuatl";
                titleTrayectoria.textContent = "Trayectoria Internacional y Nacional";
                titleTalleres.textContent = "Talleres y Cursos Culturales";
                titleAptitudes.textContent = "Aptitudes del Grupo";
                titleContacto.textContent = "Contacto y Redes Oficiales";
            }
        }

        // 3. Efecto visual al pulsar tarjetas de Voces en Náhuatl
        function flipNahuatlCard(card) {
            card.classList.add('ring-4', 'ring-maizDorado-400/50');
            setTimeout(() => {
                card.classList.remove('ring-4', 'ring-maizDorado-400/50');
            }, 600);
        }

        // 4. Filtro de Pilares Culturales
        function filterPillars(category, clickedBtn) {
            const cards = document.querySelectorAll('.pillar-card');
            const buttons = document.querySelectorAll('.pillar-filter');

            buttons.forEach(btn => {
                btn.className = "pillar-filter px-5 py-2.5 rounded-full text-sm font-semibold bg-manta-50 text-maizAzul-900 hover:bg-maizAzul-100 border border-manta-300 transition-all cursor-pointer";
            });
            clickedBtn.className = "pillar-filter px-5 py-2.5 rounded-full text-sm font-bold bg-maizAzul-900 text-white shadow-md transition-all cursor-pointer";

            cards.forEach(card => {
                if (category === 'all' || card.getAttribute('data-category') === category) {
                    card.style.display = 'flex';
                } else {
                    card.style.display = 'none';
                }
            });
        }

        // 5. Filtro de Trayectoria Internacional
        function filterTimeline(region, clickedBtn) {
            const items = document.querySelectorAll('.timeline-card');
            const buttons = document.querySelectorAll('.time-filter');

            buttons.forEach(btn => {
                btn.className = "time-filter px-5 py-2.5 rounded-full text-sm font-semibold bg-maizAzul-800 text-manta-100 hover:bg-maizAzul-700 border border-white/15 transition-all cursor-pointer";
            });
            clickedBtn.className = "time-filter px-5 py-2.5 rounded-full text-sm font-bold bg-maizDorado-500 text-maizAzul-950 shadow-md transition-all cursor-pointer";

            items.forEach(item => {
                if (region === 'all' || item.getAttribute('data-region') === region) {
                    item.style.display = 'flex';
                } else {
                    item.style.display = 'none';
                }
            });
        }

        // 6. Auto-selección de Taller en el Formulario
        function requestWorkshop(workshopName) {
            const select = document.getElementById('interes');
            const mensaje = document.getElementById('mensaje');
            select.value = 'Inscripción a Taller o Curso Cultural';
            mensaje.value = `Hola Grupo Cultural Yoltlaol Yahuitl, me gustaría solicitar información sobre fechas, horarios y requisitos para el taller: "${workshopName}".`;
            document.getElementById('contacto').scrollIntoView({ behavior: 'smooth' });
            setTimeout(() => mensaje.focus(), 600);
        }

        function preselectInterest(interestValue) {
            const select = document.getElementById('interes');
            select.value = interestValue;
        }

        // 7. Copiar Correo Electrónico al Portapapeles
        function copyEmail() {
            const email = "yoltlaolgrupocultural@gmail.com";
            const tempInput = document.createElement("input");
            tempInput.value = email;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand("copy");
            document.body.removeChild(tempInput);

            const btn = document.getElementById('copy-email-btn');
            const originalText = btn.textContent;
            btn.textContent = "¡Copiado!";
            btn.classList.add("bg-maguey-600");
            setTimeout(() => {
                btn.textContent = originalText;
                btn.classList.remove("bg-maguey-600");
            }, 2500);
        }

        // 8. Envío del Formulario con Confirmación Visual, WhatsApp y Correo
        function handleFormSubmit(event) {
            event.preventDefault();
            const nombre = document.getElementById('nombre').value.trim();
            const institucion = document.getElementById('institucion').value.trim() || "No especificada";
            const telefono = document.getElementById('telefono').value.trim();
            const interes = document.getElementById('interes').value;
            const mensaje = document.getElementById('mensaje').value.trim();

            document.getElementById('confirmation-summary').textContent = 
                `Gracias, ${nombre}. Tu solicitud sobre "${interes}" (${institucion}) está lista para enviarse directamente por WhatsApp o correo electrónico.`;

            const formattedBody = 
                `Hola Grupo Cultural Yoltlaol Yahuitl, soy ${nombre} (${institucion}).\n` +
                `Motivo: ${interes}\n` +
                `Contacto: ${telefono}\n` +
                `Mensaje: ${mensaje}`;

            document.getElementById('whatsapp-direct-link').href = 
                `https://wa.me/522461732299?text=${encodeURIComponent(formattedBody)}`;

            document.getElementById('mailto-direct-link').href = 
                `mailto:yoltlaolgrupocultural@gmail.com?subject=${encodeURIComponent(interes + ' - ' + nombre)}&body=${encodeURIComponent(formattedBody)}`;

            document.getElementById('contact-form').classList.add('hidden');
            document.getElementById('form-confirmation').classList.remove('hidden');
        }

        function resetForm() {
            document.getElementById('contact-form').classList.add('hidden');
            document.getElementById('form-confirmation').classList.add('hidden');
            document.getElementById('contact-form').classList.remove('hidden');
        }

        // 9. Animaciones de Scroll
        const revealElements = document.querySelectorAll('.reveal');
        const revealObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, { threshold: 0.1 });

        revealElements.forEach(el => revealObserver.observe(el));
    </script>
</body>
</html>
```
