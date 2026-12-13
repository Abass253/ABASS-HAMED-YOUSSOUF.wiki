Welcome to the ABASS-HAMED-YOUSSOUF wiki!
<!DOCTYPE html>
<html lang="fr" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ABASS HAMED YOUSSOUF | Portfolio Gestion, Commerce & Entrepreneuriat</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome pour les icônes -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Police Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        navy: {
                            950: '#070e1d',
                            900: '#0b192c',
                            800: '#132847',
                            700: '#1d3b66',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc;
            color: #0f172a;
        }

        /* Dégradé élégant pour la section Hero */
        .hero-gradient {
            background: linear-gradient(135deg, #070e1d 0%, #0b192c 55%, #132847 100%);
        }

        /* Animations douces au défilement */
        .reveal {
            opacity: 0;
            transform: translateY(22px);
            transition: opacity 0.65s ease-out, transform 0.65s ease-out;
        }
        .reveal.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Effet de survol sur les cartes */
        .card-lift {
            transition: transform 0.28s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.28s ease;
        }
        .card-lift:hover {
            transform: translateY(-4px);
            box-shadow: 0 18px 30px -10px rgba(11, 25, 44, 0.12);
        }

        /* Feuille de style optimisée pour l'export PDF / Impression */
        @media print {
            header,
            #mobile-menu,
            .no-print,
            #project-filters,
            #contact-form {
                display: none !important;
            }
            body {
                background: #ffffff !important;
                color: #0f172a !important;
                font-size: 11pt;
            }
            .hero-gradient {
                background: #0b192c !important;
                -webkit-print-color-adjust: exact;
                print-color-adjust: exact;
                padding-top: 2rem !important;
                padding-bottom: 2rem !important;
            }
            section {
                padding-top: 1.5rem !important;
                padding-bottom: 1.5rem !important;
                page-break-inside: avoid;
            }
            .reveal {
                opacity: 1 !important;
                transform: none !important;
            }
            a[href^="http"]::after {
                content: " (" attr(href) ")";
                font-size: 9pt;
                color: #475569;
            }
        }
    </style>
</head>
<body class="antialiased selection:bg-blue-600 selection:text-white">

    <!-- ==================== BARRE DE NAVIGATION FIXE ==================== -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-200/80 shadow-sm">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <!-- Logo / Initiales -->
                <a href="#accueil" class="flex items-center space-x-2.5 group">
                    <span class="w-9 h-9 rounded-xl bg-navy-900 text-white font-extrabold text-xs tracking-wider flex items-center justify-center shadow-sm group-hover:bg-blue-600 transition-colors">
                        AHY
                    </span>
                    <span class="font-bold text-navy-900 text-sm sm:text-base tracking-tight">
                        ABASS HAMED YOUSSOUF
                    </span>
                </a>

                <!-- Liens Desktop -->
                <nav class="hidden lg:flex items-center space-x-7 text-sm font-medium text-slate-600">
                    <a href="#a-propos" class="hover:text-blue-600 transition-colors">À propos</a>
                    <a href="#experience" class="hover:text-blue-600 transition-colors">Expérience</a>
                    <a href="#formation" class="hover:text-blue-600 transition-colors">Formation</a>
                    <a href="#competences" class="hover:text-blue-600 transition-colors">Compétences</a>
                    <a href="#projets" class="hover:text-blue-600 transition-colors">Initiatives</a>
                    <a href="#contact" class="hover:text-blue-600 transition-colors">Contact</a>
                </nav>

                <!-- Bouton Imprimer / PDF + Menu Hamburger -->
                <div class="flex items-center space-x-3">
                    <button type="button" onclick="window.print()" class="hidden sm:inline-flex items-center space-x-2 px-4 py-2 rounded-xl bg-navy-900 hover:bg-blue-600 text-white text-xs font-semibold transition-colors shadow-sm">
                        <i class="fas fa-file-pdf"></i>
                        <span>Imprimer / PDF</span>
                    </button>

                    <button type="button" id="mobile-menu-btn" class="lg:hidden p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-none" aria-label="Ouvrir le menu">
                        <i class="fas fa-bars text-lg"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Menu Mobile -->
        <div id="mobile-menu" class="hidden lg:hidden bg-white border-t border-slate-200 px-4 pt-3 pb-5 space-y-1.5 shadow-lg">
            <a href="#a-propos" class="mobile-link block px-3 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-blue-50 hover:text-blue-700">À propos</a>
            <a href="#experience" class="mobile-link block px-3 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-blue-50 hover:text-blue-700">Expérience</a>
            <a href="#formation" class="mobile-link block px-3 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-blue-50 hover:text-blue-700">Formation</a>
            <a href="#competences" class="mobile-link block px-3 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-blue-50 hover:text-blue-700">Compétences</a>
            <a href="#projets" class="mobile-link block px-3 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-blue-50 hover:text-blue-700">Initiatives</a>
            <a href="#contact" class="mobile-link block px-3 py-2.5 rounded-xl text-sm font-medium text-blue-700 font-semibold hover:bg-blue-50">Contact</a>
            <div class="pt-2 border-t border-slate-100">
                <button type="button" onclick="window.print()" class="w-full flex items-center justify-center space-x-2 px-4 py-2.5 rounded-xl bg-navy-900 text-white text-sm font-semibold">
                    <i class="fas fa-file-pdf"></i>
                    <span>Imprimer / PDF</span>
                </button>
            </div>
        </div>
    </header>

    <!-- ==================== SECTION HERO ==================== -->
    <section id="accueil" class="hero-gradient text-white pt-28 pb-20 sm:pt-36 sm:pb-28 relative overflow-hidden">
        <!-- Cercles décoratifs discrets -->
        <div class="absolute top-0 right-0 w-96 h-96 bg-blue-500/10 rounded-full blur-3xl -translate-y-1/2 translate-x-1/3 pointer-events-none"></div>
        <div class="absolute bottom-0 left-0 w-80 h-80 bg-sky-400/10 rounded-full blur-3xl translate-y-1/2 -translate-x-1/3 pointer-events-none"></div>

        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="flex flex-col-reverse lg:flex-row items-center justify-between gap-12">
                <!-- Texte Hero -->
                <div class="lg:w-7/12 text-center lg:text-left space-y-6">
                    <!-- Badges rapides -->
                    <div class="flex flex-wrap items-center justify-center lg:justify-start gap-2.5">
                        <span class="inline-flex items-center space-x-1.5 px-3 py-1 rounded-full bg-white/10 border border-white/15 text-xs font-medium text-blue-100">
                            <i class="fas fa-map-marker-alt text-blue-400"></i>
                            <span>Djibouti</span>
                        </span>
                        <span class="inline-flex items-center space-x-1.5 px-3 py-1 rounded-full bg-white/10 border border-white/15 text-xs font-medium text-blue-100">
                            <i class="fas fa-graduation-cap text-blue-400"></i>
                            <span>EMD</span>
                        </span>
                        <span class="inline-flex items-center space-x-1.5 px-3 py-1 rounded-full bg-white/10 border border-white/15 text-xs font-medium text-blue-100">
                            <i class="fas fa-store text-blue-400"></i>
                            <span>Nougaprix</span>
                        </span>
                    </div>

                    <h1 class="text-3xl sm:text-5xl lg:text-5xl font-extrabold tracking-tight leading-tight">
                        ABASS HAMED <span class="text-blue-400">YOUSSOUF</span>
                    </h1>

                    <p class="text-base sm:text-lg font-medium text-blue-100/95 leading-relaxed">
                        Vendeur &amp; Contrôleur <span class="text-blue-400 mx-1">|</span>
                        Étudiant en Licence 1 Gestion de l'Entreprise (EMD) <span class="text-blue-400 mx-1">|</span>
                        Commerce, Organisation &amp; Entrepreneuriat
                    </p>

                    <p class="text-sm sm:text-base text-slate-300 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                        Professionnel rigoureux et polyvalent basé à Djibouti, j'allie une expérience terrain concrète en grande distribution (vente, gestion de rayon et contrôle des opérations) à une formation académique en gestion d'entreprise et un esprit entrepreneurial dynamique.
                    </p>

                    <!-- Coordonnées rapides cliquables -->
                    <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 text-sm text-slate-200 pt-1">
                        <a href="tel:+2577247790" class="inline-flex items-center space-x-2 hover:text-blue-400 transition-colors">
                            <i class="fas fa-phone-alt text-blue-400"></i>
                            <span>+2577247790</span>
                        </a>
                        <span class="text-slate-600 hidden sm:inline">•</span>
                        <a href="mailto:abassmh253@gmail.com" class="inline-flex items-center space-x-2 hover:text-blue-400 transition-colors">
                            <i class="fas fa-envelope text-blue-400"></i>
                            <span>abassmh253@gmail.com</span>
                        </a>
                    </div>

                    <!-- Boutons d'action -->
                    <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-3 no-print">
                        <a href="#contact" class="px-6 py-3.5 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-semibold text-sm shadow-lg shadow-blue-900/40 transition-all inline-flex items-center space-x-2">
                            <i class="fas fa-paper-plane"></i>
                            <span>Me contacter</span>
                        </a>
                        <a href="#projets" class="px-6 py-3.5 rounded-xl bg-white/10 hover:bg-white/20 text-white border border-white/20 font-semibold text-sm transition-all inline-flex items-center space-x-2">
                            <i class="fas fa-briefcase"></i>
                            <span>Mes réalisations</span>
                        </a>
                    </div>
                </div>

                <!-- Cadre Photo de Profil (Emplacement Photo LinkedIn) -->
                <div class="lg:w-5/12 flex flex-col items-center">
                    <!--
                        =======================================================================
                        INTÉGRATION PERMANENTE DE VOTRE PHOTO DE PROFIL :
                        Pour afficher directement votre photo LinkedIn en ligne pour tous les visiteurs :
                        1. Placez votre fichier image (ex: photo-abass.jpg) dans le même dossier que ce fichier,
                           OU utilisez le lien direct de votre image.
                        2. Sur la balise <img> ci-dessous (id="profile-photo-img"), remplacez src="" par :
                           src="photo-abass.jpg"
                           et retirez la classe "hidden".
                        3. Ajoutez la classe "hidden" sur la div id="profile-avatar-fallback".
                        =======================================================================
                    -->
                    <div class="relative group">
                        <div class="w-48 h-48 sm:w-56 sm:h-56 rounded-full p-1.5 bg-gradient-to-tr from-blue-500 via-sky-400 to-indigo-500 shadow-2xl">
                            <div class="w-full h-full rounded-full bg-navy-900 overflow-hidden flex items-center justify-center relative">
                                <!-- Avatar par défaut avec initiales AHY -->
                                <div id="profile-avatar-fallback" class="w-full h-full bg-gradient-to-br from-navy-800 to-blue-900 flex flex-col items-center justify-center text-white select-none">
                                    <span class="text-5xl sm:text-6xl font-extrabold tracking-wider">AHY</span>
                                    <span class="text-[11px] uppercase tracking-widest text-blue-300 mt-1">Djibouti</span>
                                </div>
                                <!-- Image importée ou définie manuellement -->
                                <img id="profile-photo-img" src="" alt="Photo de profil d'Abass Hamed Youssouf" class="hidden w-full h-full object-cover">
                            </div>
                        </div>

                        <!-- Indicateur de disponibilité -->
                        <span class="absolute bottom-3 right-3 w-5 h-5 rounded-full bg-emerald-500 border-4 border-navy-900" title="Disponible"></span>
                    </div>

                    <!-- Contrôle discret pour importer sa photo LinkedIn depuis le téléphone/PC -->
                    <div class="mt-4 flex items-center space-x-2 no-print">
                        <label for="photo-upload" class="cursor-pointer inline-flex items-center space-x-2 px-3.5 py-1.5 rounded-full bg-white/10 hover:bg-white/20 border border-white/15 text-xs font-medium text-blue-100 transition-colors">
                            <i class="fas fa-camera text-blue-400"></i>
                            <span id="photo-btn-label">Ajouter ma photo LinkedIn</span>
                        </label>
                        <input type="file" id="photo-upload" accept="image/*" class="hidden">

                        <button type="button" id="photo-reset-btn" class="hidden px-2.5 py-1.5 rounded-full bg-white/5 hover:bg-rose-500/20 border border-white/10 text-xs text-slate-300 hover:text-rose-200 transition-colors" title="Revenir aux initiales AHY">
                            <i class="fas fa-undo"></i>
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== SECTION À PROPOS ==================== -->
    <section id="a-propos" class="py-20 bg-white">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="reveal max-w-3xl mb-12">
                <p class="text-xs font-bold uppercase tracking-widest text-blue-600 mb-2">À propos</p>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-navy-900 mb-5">
                    Rigueur opérationnelle, vision gestion et esprit d'entreprise
                </h2>
                <p class="text-slate-600 leading-relaxed mb-4">
                    Basé à Djibouti, je construis un parcours solide au croisement du commerce en grande distribution, des études supérieures en gestion d'entreprise et de l'entrepreneuriat.
                </p>
                <p class="text-slate-600 leading-relaxed">
                    Mon expérience de Vendeur et Contrôleur à l'Hypermarché Nougaprix m'a appris la discipline, le sens de l'accueil client et la précision dans le suivi des opérations quotidiennes. En parallèle, ma Licence 1 en Gestion de l'Entreprise à l'École de Management de Djibouti (EMD) me permet de structurer mes compétences en organisation, marketing et management pour accompagner durablement la performance des entreprises.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 reveal">
                <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 card-lift">
                    <div class="w-12 h-12 rounded-xl bg-blue-100 text-blue-700 flex items-center justify-center text-xl mb-4">
                        <i class="fas fa-store-alt"></i>
                    </div>
                    <h3 class="text-lg font-bold text-navy-900 mb-2">Commerce &amp; Contrôle</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">
                        Maîtrise de la relation client, gestion rigoureuse des rayons ménagers et arts de la table, mise en place des promotions et contrôle de conformité.
                    </p>
                </div>

                <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 card-lift">
                    <div class="w-12 h-12 rounded-xl bg-indigo-100 text-indigo-700 flex items-center justify-center text-xl mb-4">
                        <i class="fas fa-briefcase"></i>
                    </div>
                    <h3 class="text-lg font-bold text-navy-900 mb-2">Gestion d'Entreprise</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">
                        Formation académique structurée à l'EMD en marketing, ressources humaines, droit et psychologie des organisations pour piloter les activités.
                    </p>
                </div>

                <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 card-lift">
                    <div class="w-12 h-12 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center text-xl mb-4">
                        <i class="fas fa-lightbulb"></i>
                    </div>
                    <h3 class="text-lg font-bold text-navy-900 mb-2">Bureautique &amp; Entrepreneuriat</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">
                        Élaboration de supports commerciaux sur Word et PowerPoint et développement d'initiatives entrepreneuriales dédiées à la jeunesse djiboutienne.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== SECTION EXPÉRIENCE PROFESSIONNELLE ==================== -->
    <section id="experience" class="py-20 bg-slate-50 border-t border-slate-200/70">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="reveal mb-12">
                <p class="text-xs font-bold uppercase tracking-widest text-blue-600 mb-2">Parcours Professionnel</p>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-navy-900">Expérience professionnelle</h2>
            </div>

            <!-- Timeline moderne -->
            <div class="relative border-l-2 border-blue-200 pl-6 sm:pl-10 space-y-10 reveal">
                <div class="relative">
                    <!-- Point de la timeline -->
                    <span class="absolute -left-[33px] sm:-left-[49px] top-1.5 w-4 h-4 rounded-full bg-blue-600 ring-4 ring-blue-100"></span>

                    <div class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200/80 shadow-sm card-lift">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
                            <div>
                                <span class="inline-block px-3 py-1 rounded-full bg-blue-50 text-blue-700 text-xs font-semibold mb-2">
                                    2025 – présent
                                </span>
                                <h3 class="text-xl sm:text-2xl font-bold text-navy-900">Vendeur &amp; Contrôleur</h3>
                                <p class="text-blue-600 font-semibold text-sm sm:text-base">
                                    Hypermarché Nougaprix (Groupe Al Gamil) — Djibouti
                                </p>
                            </div>
                            <span class="inline-flex items-center space-x-1.5 px-3 py-1.5 rounded-xl bg-emerald-50 text-emerald-700 text-xs font-semibold self-start">
                                <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
                                <span>En poste</span>
                            </span>
                        </div>

                        <ul class="space-y-3 text-slate-600 text-sm sm:text-base mt-5">
                            <li class="flex items-start space-x-3">
                                <i class="fas fa-check-circle text-blue-600 mt-1 shrink-0"></i>
                                <span><strong>Accueil &amp; conseil client :</strong> Écoute des besoins, orientation en magasin et accompagnement personnalisé pour garantir la satisfaction client.</span>
                            </li>
                            <li class="flex items-start space-x-3">
                                <i class="fas fa-check-circle text-blue-600 mt-1 shrink-0"></i>
                                <span><strong>Gestion des rayons :</strong> Tenue, approvisionnement, présentation et organisation des rayons <em>arts de la table</em> et <em>produits ménagers</em>.</span>
                            </li>
                            <li class="flex items-start space-x-3">
                                <i class="fas fa-check-circle text-blue-600 mt-1 shrink-0"></i>
                                <span><strong>Mise en valeur promotionnelle &amp; étiquetage :</strong> Création d'étiquettes de prix et supports promotionnels soignés sur Microsoft Word et PowerPoint.</span>
                            </li>
                            <li class="flex items-start space-x-3">
                                <i class="fas fa-check-circle text-blue-600 mt-1 shrink-0"></i>
                                <span><strong>Contrôle &amp; suivi des opérations :</strong> Vérification de la conformité des flux, respect des procédures internes et rigueur opérationnelle au quotidien.</span>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== SECTION FORMATION ==================== -->
    <section id="formation" class="py-20 bg-white border-t border-slate-200/70">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="reveal mb-12">
                <p class="text-xs font-bold uppercase tracking-widest text-blue-600 mb-2">Parcours Académique</p>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-navy-900">Formation &amp; Diplômes</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 reveal">
                <!-- Formation 1 : EMD -->
                <div class="p-6 sm:p-8 rounded-2xl bg-gradient-to-br from-blue-50/80 to-white border border-blue-200/80 card-lift flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-4">
                            <span class="px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-semibold">2026 – présent</span>
                            <i class="fas fa-university text-2xl text-blue-600"></i>
                        </div>
                        <h3 class="text-xl font-bold text-navy-900 mb-1">
                            Licence 1 en Gestion de l'Entreprise
                        </h3>
                        <p class="text-blue-700 font-semibold text-sm mb-4">
                            École de Management de Djibouti (EMD) — Formation continue
                        </p>
                        <p class="text-slate-600 text-sm leading-relaxed mb-4">
                            Acquisition des fondamentaux du management, de la gestion organisationnelle et des pratiques commerciales appliquées au monde de l'entreprise.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2 pt-2 border-t border-blue-100">
                        <span class="px-2.5 py-1 rounded-lg bg-white border border-blue-200 text-xs font-medium text-navy-900">Droit et Société</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white border border-blue-200 text-xs font-medium text-navy-900">Marketing</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white border border-blue-200 text-xs font-medium text-navy-900">Psychologie des organisations</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white border border-blue-200 text-xs font-medium text-navy-900">Gestion des RH</span>
                    </div>
                </div>

                <!-- Formation 2 : Baccalauréat ES -->
                <div class="p-6 sm:p-8 rounded-2xl bg-slate-50 border border-slate-200/80 card-lift flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-4">
                            <span class="px-3 py-1 rounded-full bg-slate-200 text-slate-800 text-xs font-semibold">Diplôme obtenu</span>
                            <i class="fas fa-award text-2xl text-navy-700"></i>
                        </div>
                        <h3 class="text-xl font-bold text-navy-900 mb-1">
                            Baccalauréat Série ES
                        </h3>
                        <p class="text-slate-700 font-semibold text-sm mb-4">
                            Sciences Économiques et Sociales — Djibouti
                        </p>
                        <p class="text-slate-600 text-sm leading-relaxed">
                            Formation approfondie en économie, sociologie, analyse de données et méthodologie de rédaction structurée, constituant un socle idéal pour les études de gestion.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2 pt-4 mt-4 border-t border-slate-200">
                        <span class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 text-xs font-medium text-slate-700">Économie</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 text-xs font-medium text-slate-700">Sciences Sociales</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 text-xs font-medium text-slate-700">Esprit d'analyse</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== SECTION COMPÉTENCES ==================== -->
    <section id="competences" class="py-20 bg-slate-50 border-t border-slate-200/70">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="reveal mb-12">
                <p class="text-xs font-bold uppercase tracking-widest text-blue-600 mb-2">Savoir-faire &amp; Outils</p>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-navy-900">Compétences</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6 reveal">
                <!-- Carte 1 : Commerce & Relation Client -->
                <div class="bg-white p-6 sm:p-7 rounded-2xl border border-slate-200/80 shadow-sm card-lift">
                    <div class="flex items-center space-x-3 mb-5">
                        <div class="w-10 h-10 rounded-xl bg-blue-100 text-blue-700 flex items-center justify-center">
                            <i class="fas fa-handshake"></i>
                        </div>
                        <h3 class="text-lg font-bold text-navy-900">Commerce &amp; Relation Client</h3>
                    </div>
                    <div class="space-y-4">
                        <div>
                            <div class="flex justify-between text-xs font-semibold text-slate-700 mb-1.5">
                                <span>Accueil, vente &amp; conseil client</span>
                                <span class="text-blue-600">90%</span>
                            </div>
                            <div class="w-full bg-slate-100 rounded-full h-2">
                                <div class="bg-blue-600 h-2 rounded-full" style="width: 90%"></div>
                            </div>
                        </div>
                        <div>
                            <div class="flex justify-between text-xs font-semibold text-slate-700 mb-1.5">
                                <span>Tenue &amp; approvisionnement des rayons</span>
                                <span class="text-blue-600">85%</span>
                            </div>
                            <div class="w-full bg-slate-100 rounded-full h-2">
                                <div class="bg-blue-600 h-2 rounded-full" style="width: 85%"></div>
                            </div>
                        </div>
                        <div>
                            <div class="flex justify-between text-xs font-semibold text-slate-700 mb-1.5">
                                <span>Merchandising &amp; mise en avant promotionnelle</span>
                                <span class="text-blue-600">85%</span>
                            </div>
                            <div class="w-full bg-slate-100 rounded-full h-2">
                                <div class="bg-blue-600 h-2 rounded-full" style="width: 85%"></div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Carte 2 : Gestion & Contrôle Opérationnel -->
                <div class="bg-white p-6 sm:p-7 rounded-2xl border border-slate-200/80 shadow-sm card-lift">
                    <div class="flex items-center space-x-3 mb-5">
                        <div class="w-10 h-10 rounded-xl bg-indigo-100 text-indigo-700 flex items-center justify-center">
                            <i class="fas fa-clipboard-check"></i>
                        </div>
                        <h3 class="text-lg font-bold text-navy-900">Gestion &amp; Contrôle Opérationnel</h3>
                    </div>
                    <div class="space-y-4">
                        <div>
                            <div class="flex justify-between text-xs font-semibold text-slate-700 mb-1.5">
                                <span>Contrôle de conformité &amp; suivi des opérations</span>
                                <span class="text-indigo-600">85%</span>
                            </div>
                            <div class="w-full bg-slate-100 rounded-full h-2">
                                <div class="bg-indigo-600 h-2 rounded-full" style="width: 85%"></div>
                            </div>
                        </div>
                        <div>
                            <div class="flex justify-between text-xs font-semibold text-slate-700 mb-1.5">
                                <span>Organisation, marketing &amp; gestion d'entreprise</span>
                                <span class="text-indigo-600">80%</span>
                            </div>
                            <div class="w-full bg-slate-100 rounded-full h-2">
                                <div class="bg-indigo-600 h-2 rounded-full" style="width: 80%"></div>
                            </div>
                        </div>
                        <div>
                            <div class="flex justify-between text-xs font-semibold text-slate-700 mb-1.5">
                                <span>Gestion de projet &amp; esprit entrepreneurial</span>
                                <span class="text-indigo-600">80%</span>
                            </div>
                            <div class="w-full bg-slate-100 rounded-full h-2">
                                <div class="bg-indigo-600 h-2 rounded-full" style="width: 80%"></div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Carte 3 : Bureautique & Supports Commerciaux -->
                <div class="bg-white p-6 sm:p-7 rounded-2xl border border-slate-200/80 shadow-sm card-lift">
                    <div class="flex items-center space-x-3 mb-5">
                        <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center">
                            <i class="fas fa-file-powerpoint"></i>
                        </div>
                        <h3 class="text-lg font-bold text-navy-900">Bureautique &amp; Supports Visuels</h3>
                    </div>
                    <div class="flex flex-wrap gap-2.5 mb-4">
                        <span class="px-3.5 py-1.5 rounded-xl bg-blue-50 text-blue-800 border border-blue-200 text-xs font-semibold">Microsoft Word</span>
                        <span class="px-3.5 py-1.5 rounded-xl bg-orange-50 text-orange-800 border border-orange-200 text-xs font-semibold">Microsoft PowerPoint</span>
                        <span class="px-3.5 py-1.5 rounded-xl bg-slate-100 text-slate-800 border border-slate-200 text-xs font-semibold">Étiquettes promotionnelles</span>
                        <span class="px-3.5 py-1.5 rounded-xl bg-slate-100 text-slate-800 border border-slate-200 text-xs font-semibold">Rédaction administrative</span>
                        <span class="px-3.5 py-1.5 rounded-xl bg-slate-100 text-slate-800 border border-slate-200 text-xs font-semibold">Affiches commerciales</span>
                    </div>
                    <p class="text-sm text-slate-600 leading-relaxed">
                        Conception de documents professionnels, présentations structurées et supports d'affichage prix attractifs pour le commerce de détail.
                    </p>
                </div>

                <!-- Carte 4 : Langues -->
                <div class="bg-white p-6 sm:p-7 rounded-2xl border border-slate-200/80 shadow-sm card-lift">
                    <div class="flex items-center space-x-3 mb-5">
                        <div class="w-10 h-10 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center">
                            <i class="fas fa-globe-africa"></i>
                        </div>
                        <h3 class="text-lg font-bold text-navy-900">Langues</h3>
                    </div>
                    <ul class="space-y-3 text-sm">
                        <li class="flex items-center justify-between pb-2.5 border-b border-slate-100">
                            <span class="font-semibold text-navy-900">Français</span>
                            <span class="px-2.5 py-1 rounded-lg bg-blue-50 text-blue-700 text-xs font-semibold">Courant (Professionnel)</span>
                        </li>
                        <li class="flex items-center justify-between pb-2.5 border-b border-slate-100">
                            <span class="font-semibold text-navy-900">Somali &amp; Afar</span>
                            <span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-700 text-xs font-semibold">Langues nationales (Courant)</span>
                        </li>
                        <li class="flex items-center justify-between pb-2.5 border-b border-slate-100">
                            <span class="font-semibold text-navy-900">Arabe</span>
                            <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 text-xs font-semibold">Bonne maîtrise</span>
                        </li>
                        <li class="flex items-center justify-between">
                            <span class="font-semibold text-navy-900">Anglais &amp; Mandarin</span>
                            <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 text-xs font-semibold">Notions opérationnelles</span>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== SECTION INITIATIVES & RÉALISATIONS ==================== -->
    <section id="projets" class="py-20 bg-white border-t border-slate-200/70">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="reveal flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
                <div>
                    <p class="text-xs font-bold uppercase tracking-widest text-blue-600 mb-2">Réalisations</p>
                    <h2 class="text-3xl sm:text-4xl font-extrabold text-navy-900">Initiatives &amp; Projets</h2>
                </div>

                <!-- Filtres interactifs -->
                <div id="project-filters" class="flex flex-wrap gap-2">
                    <button type="button" data-filter="all" class="filter-btn px-4 py-2 rounded-xl text-xs font-semibold bg-navy-900 text-white transition-colors">
                        Tous
                    </button>
                    <button type="button" data-filter="commerce" class="filter-btn px-4 py-2 rounded-xl text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">
                        Gestion &amp; Commerce
                    </button>
                    <button type="button" data-filter="entrepreneuriat" class="filter-btn px-4 py-2 rounded-xl text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">
                        Entrepreneuriat
                    </button>
                </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 reveal" id="projects-grid">
                <!-- Initiative 1 : Concept Mon Projet DJ -->
                <article class="project-card rounded-2xl border border-slate-200 overflow-hidden bg-white shadow-sm card-lift flex flex-col" data-category="entrepreneuriat">
                    <div class="h-36 bg-gradient-to-r from-blue-700 to-sky-600 p-6 flex items-end justify-between text-white">
                        <div>
                            <span class="px-2.5 py-1 rounded-md bg-white/15 text-[11px] font-semibold uppercase tracking-wider">Entrepreneuriat</span>
                            <h3 class="text-xl font-bold mt-2">Concept « Mon Projet DJ »</h3>
                        </div>
                        <i class="fas fa-rocket text-3xl text-sky-200/80"></i>
                    </div>
                    <div class="p-6 flex-1 flex flex-col justify-between">
                        <p class="text-sm text-slate-600 leading-relaxed mb-5">
                            Initiative d'accompagnement entrepreneurial destinée aux jeunes à Djibouti : structuration d'idées de projets, partage de bonnes pratiques de gestion et mise en réseau locale.
                        </p>
                        <div class="flex flex-wrap gap-2">
                            <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 text-xs font-medium">Accompagnement Jeunes</span>
                            <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 text-xs font-medium">Djibouti</span>
                            <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 text-xs font-medium">Gestion de projet</span>
                        </div>
                    </div>
                </article>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 reveal" id="projects-grid">
                <!-- Initiative 1 : Concept Mon Projet DJ -->
                <article class="project-card rounded-2xl border border-slate-200 overflow-hidden bg-white shadow-sm card-lift flex flex-col" data-category="entrepreneuriat">
                    <div class="h-36 bg-gradient-to-r from-blue-700 to-sky-600 p-6 flex items-end justify-between text-white">
                        <div>
                            <span class="px-2.5 py-1 rounded-md bg-white/15 text-[11px] font-semibold uppercase tracking-wider">Entrepreneuriat</span>
                            <h3 class="text-xl font-bold mt-2">Concept « Mon Projet DJ »</h3>
                        </div>
                        <i class="fas fa-rocket text-3xl text-sky-200/80"></i>
                    </div>
                    <div class="p-6 flex-1 flex flex-col justify-between">
                        <p class="text-sm text-slate-600 leading-relaxed mb-5">
                            Initiative d'accompagnement entrepreneurial destinée aux jeunes à Djibouti : structuration d'idées de projets, partage de bonnes pratiques de gestion et mise en réseau locale.
                        </p>
                        <div class="flex flex-wrap gap-2">
                            <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 text-xs font-medium">Accompagnement Jeunes</span>
                            <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 text-xs font-medium">Djibouti</span>
                            <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 text-xs font-medium">Gestion de projet</span>
                        </div>
                    </div>
                </article>

                <!-- Initiative 2 : Merchandising & Étiquetage Promotionnel -->
                <article class="project-card rounded-2xl border border-slate-200 overflow-hidden bg-white shadow-sm card-lift flex flex-col" data-category="commerce">
                    <div class="h-36 bg-gradient-to-r from-slate-800 to-navy-800 p-6 flex items-end justify-between text-white">
                        <div>
                            <span class="px-2.5 py-1 rounded-md bg-white/15 text-[11px] font-semibold uppercase tracking-wider">Gestion &amp; Commerce</span>
                            <h3 class="text-xl font-bold mt-2">Merchandising &amp; Étiquetage</h3>
                        </div>
                        <i class="fas fa-tags text-3xl text-slate-300/80"></i>
                    </div>
                    <div class="p-6 flex-1 flex flex-col justify-between">
                        <p class="text-sm text-slate-600 leading-relaxed mb-5">
                            Réalisation de supports d'affichage prix, d'étiquettes promotionnelles sur Word et PowerPoint et mise en valeur des rayons arts de la table et produits ménagers à l'Hypermarché Nougaprix.
                        </p>
                        <div class="flex flex-wrap gap-2">
                            <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 text-xs font-medium">Hypermarché Nougaprix</span>
                            <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 text-xs font-medium">Word &amp; PowerPoint</span>
                            <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 text-xs font-medium">Merchandising</span>
                        </div>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- ==================== SECTION CONTACT ==================== -->
    <section id="contact" class="py-20 bg-navy-900 text-white">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="reveal grid grid-cols-1 lg:grid-cols-12 gap-12">
                <!-- Cartes de contact cliquables -->
                <div class="lg:col-span-5 space-y-6">
                    <div>
                        <p class="text-xs font-bold uppercase tracking-widest text-blue-400 mb-2">Contact</p>
                        <h2 class="text-3xl font-extrabold leading-tight">Échangeons sur vos projets ou opportunités</h2>
                        <p class="text-slate-300 text-sm mt-3 leading-relaxed">
                            Disponible à Djibouti pour des opportunités en gestion d'entreprise, commerce, contrôle opérationnel ou partenariat entrepreneurial.
                        </p>
                    </div>

                    <div class="space-y-3.5">
                        <!-- Téléphone -->
                        <div class="flex items-center justify-between p-4 rounded-2xl bg-navy-800/80 border border-white/10">
                            <a href="tel:+2577247790" class="flex items-center space-x-3.5 group">
                                <span class="w-10 h-10 rounded-xl bg-blue-600/20 text-blue-400 flex items-center justify-center shrink-0 group-hover:bg-blue-600 group-hover:text-white transition-colors">
                                    <i class="fas fa-phone-alt"></i>
                                </span>
                                <div>
                                    <p class="text-xs text-slate-400">Téléphone</p>
                                    <p class="text-sm font-semibold text-white group-hover:text-blue-300 transition-colors">+2577247790</p>
                                </div>
                            </a>
                            <button type="button" onclick="copyToClipboard('+2577247790', this)" class="no-print px-3 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-xs font-medium text-slate-200 transition-colors">
                                <i class="fas fa-copy mr-1"></i> Copier
                            </button>
                        </div>

                        <!-- Email -->
                        <div class="flex items-center justify-between p-4 rounded-2xl bg-navy-800/80 border border-white/10">
                            <a href="mailto:abassmh253@gmail.com" class="flex items-center space-x-3.5 min-w-0 group">
                                <span class="w-10 h-10 rounded-xl bg-blue-600/20 text-blue-400 flex items-center justify-center shrink-0 group-hover:bg-blue-600 group-hover:text-white transition-colors">
                                    <i class="fas fa-envelope"></i>
                                </span>
                                <div class="truncate">
                                    <p class="text-xs text-slate-400">Email</p>
                                    <p class="text-sm font-semibold text-white truncate group-hover:text-blue-300 transition-colors">abassmh253@gmail.com</p>
                                </div>
                            </a>
                            <button type="button" onclick="copyToClipboard('abassmh253@gmail.com', this)" class="no-print px-3 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-xs font-medium text-slate-200 transition-colors shrink-0 ml-2">
                                <i class="fas fa-copy mr-1"></i> Copier
                            </button>
                        </div>

                        <!-- Localisation -->
                        <div class="flex items-center space-x-3.5 p-4 rounded-2xl bg-navy-800/80 border border-white/10">
                            <span class="w-10 h-10 rounded-xl bg-blue-600/20 text-blue-400 flex items-center justify-center shrink-0">
                                <i class="fas fa-map-marker-alt"></i>
                            </span>
                            <div>
                                <p class="text-xs text-slate-400">Localisation</p>
                                <p class="text-sm font-semibold text-white">Djibouti, République de Djibouti</p>
                            </div>
                        </div>

                        <!-- Lien LinkedIn -->
                        <div class="pt-1">
                            <a href="https://www.linkedin.com" target="_blank" rel="noopener noreferrer" class="w-full flex items-center justify-center space-x-2.5 p-3.5 rounded-xl bg-navy-800/80 hover:bg-blue-600 border border-white/10 text-sm font-semibold transition-colors">
                                <i class="fab fa-linkedin text-blue-400 text-lg"></i>
                                <span>Profil LinkedIn — ABASS HAMED YOUSSOUF</span>
                            </a>
                        </div>
                    </div>
                </div>

                <!-- Formulaire de contact interactif -->
                <div class="lg:col-span-7">
                    <form id="contact-form" class="bg-navy-800/70 border border-white/10 rounded-2xl p-6 sm:p-8 space-y-5">
                        <h3 class="text-lg font-bold text-white mb-1">Envoyer un message</h3>
                        <p class="text-xs text-slate-400 mb-4">Ce formulaire prépare automatiquement votre message vers abassmh253@gmail.com.</p>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                            <div>
                                <label for="contact-name" class="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-2">Nom complet</label>
                                <input type="text" id="contact-name" required placeholder="Votre nom" class="w-full px-4 py-3 rounded-xl bg-navy-950/80 border border-white/15 text-white text-sm placeholder-slate-500 focus:outline-none focus:border-blue-500">
                            </div>
                            <div>
                                <label for="contact-email" class="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-2">Votre email</label>
                                <input type="email" id="contact-email" required placeholder="votre@email.com" class="w-full px-4 py-3 rounded-xl bg-navy-950/80 border border-white/15 text-white text-sm placeholder-slate-500 focus:outline-none focus:border-blue-500">
                            </div>
                        </div>

                        <div>
                            <label for="contact-message" class="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-2">Message</label>
                            <textarea id="contact-message" rows="4" required placeholder="Bonjour Abass, je souhaite vous contacter concernant..." class="w-full px-4 py-3 rounded-xl bg-navy-950/80 border border-white/15 text-white text-sm placeholder-slate-500 focus:outline-none focus:border-blue-500"></textarea>
                        </div>

                        <button type="submit" class="w-full py-3.5 px-6 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-semibold text-sm transition-colors shadow-lg flex items-center justify-center space-x-2">
                            <i class="fas fa-paper-plane"></i>
                            <span>Envoyer le message</span>
                        </button>

                        <!-- Retour visuel propre -->
                        <div id="form-status" class="hidden p-4 rounded-xl bg-emerald-500/15 border border-emerald-400/40 text-emerald-200 text-sm text-center">
                            <i class="fas fa-check-circle mr-1.5"></i>
                            Message prêt ! Votre application mail va s'ouvrir vers <strong>abassmh253@gmail.com</strong>.
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== PIED DE PAGE ==================== -->
    <footer class="bg-navy-950 text-slate-400 py-8 border-t border-white/10 text-sm">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4">
            <p class="text-center sm:text-left">
                © 2026 <strong class="text-white">ABASS HAMED YOUSSOUF</strong> — Djibouti. Tous droits réservés.
            </p>
            <div class="flex items-center space-x-5 text-xs">
                <a href="tel:+2577247790" class="hover:text-white transition-colors">+2577247790</a>
                <span>•</span>
                <a href="mailto:abassmh253@gmail.com" class="hover:text-white transition-colors">abassmh253@gmail.com</a>
            </div>
        </div>
    </footer>

    <!-- ==================== SCRIPTS INTERACTIFS ==================== -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // 1. Menu Hamburger Mobile
            const mobileBtn = document.getElementById('mobile-menu-btn');
            const mobileMenu = document.getElementById('mobile-menu');
            const mobileLinks = document.querySelectorAll('.mobile-link');

            mobileBtn.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });

            mobileLinks.forEach(link => {
                link.addEventListener('click', () => {
                    mobileMenu.classList.add('hidden');
                });
            });

            // 2. Gestion de la photo de profil (Import + localStorage)
            const photoUpload = document.getElementById('photo-upload');
            const photoImg = document.getElementById('profile-photo-img');
            const avatarFallback = document.getElementById('profile-avatar-fallback');
            const photoBtnLabel = document.getElementById('photo-btn-label');
            const photoResetBtn = document.getElementById('photo-reset-btn');
            const STORAGE_KEY = 'abass_portfolio_profile_photo';

            function displayPhoto(dataUrl) {
                if (dataUrl) {
                    photoImg.src = dataUrl;
                    photoImg.classList.remove('hidden');
                    avatarFallback.classList.add('hidden');
                    photoBtnLabel.textContent = 'Changer la photo';
                    photoResetBtn.classList.remove('hidden');
                } else {
                    photoImg.src = '';
                    photoImg.classList.add('hidden');
                    avatarFallback.classList.remove('hidden');
                    photoBtnLabel.textContent = 'Ajouter ma photo LinkedIn';
                    photoResetBtn.classList.add('hidden');
                }
            }

            // Charger la photo sauvegardée si elle existe dans localStorage
            try {
                const savedPhoto = localStorage.getItem(STORAGE_KEY);
                if (savedPhoto) {
                    displayPhoto(savedPhoto);
                }
            } catch (e) {
                console.warn('Accès localStorage indisponible :', e);
            }

            // Importer une nouvelle photo depuis le téléphone ou l'ordinateur
            photoUpload.addEventListener('change', (event) => {
                const file = event.target.files[0];
                if (!file) return;

                const reader = new FileReader();
                reader.onload = (e) => {
                    const imageData = e.target.result;
                    displayPhoto(imageData);
                    try {
                        localStorage.setItem(STORAGE_KEY, imageData);
                    } catch (err) {
                        console.warn('Image trop volumineuse pour localStorage, aperçu affiché uniquement.');
                    }
                };
                reader.readAsDataURL(file);
            });

            // Réinitialiser vers l'avatar AHY
            photoResetBtn.addEventListener('click', () => {
                try {
                    localStorage.removeItem(STORAGE_KEY);
                } catch (e) {}
                photoUpload.value = '';
                displayPhoto(null);
            });

            // 3. Filtres interactifs des initiatives
            const filterBtns = document.querySelectorAll('.filter-btn');
            const projectCards = document.querySelectorAll('.project-card');

            filterBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    filterBtns.forEach(b => {
                        b.classList.remove('bg-navy-900', 'text-white');
                        b.classList.add('bg-slate-100', 'text-slate-700');
                    });
                    btn.classList.remove('bg-slate-100', 'text-slate-700');
                    btn.classList.add('bg-navy-900', 'text-white');

                    const filter = btn.getAttribute('data-filter');
                    projectCards.forEach(card => {
                        const category = card.getAttribute('data-category');
                        if (filter === 'all' || category === filter) {
                            card.style.display = 'flex';
                        } else {
                            card.style.display = 'none';
                        }
                    });
                });
            });

            // 4. Formulaire de contact (mailto + retour visuel)
            const contactForm = document.getElementById('contact-form');
            const formStatus = document.getElementById('form-status');

            contactForm.addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('contact-name').value.trim();
                const email = document.getElementById('contact-email').value.trim();
                const message = document.getElementById('contact-message').value.trim();

                const subject = `Contact Portfolio - ${name}`;
                const body = `Bonjour Abass,\n\nNom : ${name}\nEmail : ${email}\n\nMessage :\n${message}`;
                const mailtoLink = `mailto:abassmh253@gmail.com?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;

                formStatus.classList.remove('hidden');
                window.location.href = mailtoLink;
                contactForm.reset();
            });

            // 5. Animations douces au défilement (IntersectionObserver)
            const revealElements = document.querySelectorAll('.reveal');
            if ('IntersectionObserver' in window) {
                const observer = new IntersectionObserver((entries) => {
                    entries.forEach(entry => {
                        if (entry.isIntersecting) {
                            entry.target.classList.add('visible');
                            observer.unobserve(entry.target);
                        }
                    });
                }, { threshold: 0.12 });

                revealElements.forEach(el => observer.observe(el));
            } else {
                revealElements.forEach(el => el.classList.add('visible'));
            }
        });

        // Fonction utilitaire pour copier téléphone / email (compatible iFrame & mobile)
        function copyToClipboard(text, btn) {
            const tempInput = document.createElement('input');
            tempInput.value = text;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);

            const originalContent = btn.innerHTML;
            btn.innerHTML = '<i class="fas fa-check text-emerald-400 mr-1"></i> Copié';
            setTimeout(() => {
                btn.innerHTML = originalContent;
            }, 2000);
        }
    </script>
</body>
</html>