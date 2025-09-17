# Burkina-Smart-Bus-BSB-
Application de gestion de flotte de bus
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BSB - Burkina Smart Bus | Transport Intelligent au Burkina Faso</title>
    <meta name="description" content="Burkina Smart Bus - Votre solution de transport intelligent au Burkina Faso. Gestion de flotte, suivi GPS temps réel, et gestion avancée du carburant.">
    <meta name="keywords" content="transport, bus, Burkina Faso, smart, BSB, GPS, carburant, flotte">
    <meta name="author" content="BSB Team">
    
    <!-- Open Graph / Facebook -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://bsb-burkina.netlify.app/">
    <meta property="og:title" content="BSB - Burkina Smart Bus">
    <meta property="og:description" content="Transport intelligent au Burkina Faso - Gestion de flotte et suivi GPS">
    <meta property="og:image" content="https://bsb-burkina.netlify.app/og-image.png">

    <!-- Twitter -->
    <meta property="twitter:card" content="summary_large_image">
    <meta property="twitter:url" content="https://bsb-burkina.netlify.app/">
    <meta property="twitter:title" content="BSB - Burkina Smart Bus">
    <meta property="twitter:description" content="Transport intelligent au Burkina Faso">
    
    <!-- Favicon -->
    <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🚌</text></svg>">
    <link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🚌</text></svg>">
    
    <!-- External Resources -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.min.js"></script>
    
    <!-- Preload critical resources -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        /* Critical CSS inlined for performance */
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
        }
        
        .gradient-bg {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
        
        .card-shadow {
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
        }
        
        .slide-in {
            animation: slideIn 0.5s ease-out;
        }
        
        @keyframes slideIn {
            from { transform: translateY(20px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        
        .account-type-card {
            transition: all 0.3s ease;
            cursor: pointer;
        }
        
        .account-type-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
        }
        
        .account-type-card.selected {
            border: 2px solid #3B82F6;
            background: linear-gradient(135deg, #EBF4FF 0%, #DBEAFE 100%);
        }
        
        .pulse-dot {
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }
        
        .status-active { background-color: #10b981; }
        .status-warning { background-color: #f59e0b; }
        .status-inactive { background-color: #ef4444; }
        
        .nav-active {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }
        
        .fuel-critical { 
            background: linear-gradient(90deg, #fee2e2 0%, #fecaca 100%);
            border-left: 4px solid #ef4444;
        }
        
        .fuel-low { 
            background: linear-gradient(90deg, #fef3c7 0%, #fde68a 100%);
            border-left: 4px solid #f59e0b;
        }
        
        .fuel-good { 
            background: linear-gradient(90deg, #d1fae5 0%, #a7f3d0 100%);
            border-left: 4px solid #10b981;
        }

        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255,255,255,.3);
            border-radius: 50%;
            border-top-color: #fff;
            animation: spin 1s ease-in-out infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* Performance optimizations */
        .company-tab-content {
            contain: layout style paint;
        }
        
        /* Mobile optimizations */
        @media (max-width: 768px) {
            .card-shadow {
                box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            }
            
            .slide-in {
                animation: slideInMobile 0.3s ease-out;
            }
            
            @keyframes slideInMobile {
                from { transform: translateY(10px); opacity: 0; }
                to { transform: translateY(0); opacity: 1; }
            }
        }

        /* Accessibility improvements */
        @media (prefers-reduced-motion: reduce) {
            .slide-in, .pulse-dot, .loading {
                animation: none;
            }
            
            .account-type-card {
                transition: none;
            }
        }

        /* Print styles */
        @media print {
            .gradient-bg {
                background: #667eea !important;
                color: white !important;
            }
        }
    </style>
</head>
<body class="bg-gray-50 min-h-screen">
    <!-- Skip to main content for accessibility -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 bg-blue-600 text-white px-4 py-2 rounded-lg z-50">
        Aller au contenu principal
    </a>

    <!-- Welcome Screen -->
    <div id="welcome-screen" class="min-h-screen flex items-center justify-center p-4">
        <main id="main-content" class="max-w-md w-full">
            <!-- Logo & Title -->
            <header class="text-center mb-8 slide-in">
                <div class="w-20 h-20 gradient-bg rounded-full flex items-center justify-center mx-auto mb-4" role="img" aria-label="Logo BSB">
                    <svg class="w-12 h-12 text-white" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                        <path d="M8 16.5a1.5 1.5 0 11-3 0 1.5 1.5 0 013 0zM15 16.5a1.5 1.5 0 11-3 0 1.5 1.5 0 013 0z"/>
                        <path d="M3 4a1 1 0 00-1 1v10a1 1 0 001 1h1.05a2.5 2.5 0 014.9 0H10a1 1 0 001-1V5a1 1 0 00-1-1H3zM14 7a1 1 0 00-1 1v6.05A2.5 2.5 0 0115.95 16H17a1 1 0 001-1V8a1 1 0 00-1-1h-3z"/>
                    </svg>
                </div>
                <h1 class="text-3xl font-bold text-gray-800 mb-2">Burkina Smart Bus</h1>
                <p class="text-gray-600">Votre transport intelligent au Burkina Faso</p>
                <div class="mt-4 text-xs text-gray-500">
                    🚀 Version Demo - Testez toutes les fonctionnalités
                </div>
            </header>

            <!-- Action Buttons -->
            <div class="space-y-4 slide-in">
                <button onclick="showLogin()" class="w-full bg-blue-600 hover:bg-blue-700 text-white py-4 rounded-xl font-medium transition-all transform hover:scale-105 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                    Se Connecter
                </button>
                
                <button onclick="showAccountTypeSelection()" class="w-full border-2 border-blue-600 text-blue-600 hover:bg-blue-50 py-4 rounded-xl font-medium transition-all focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                    Créer un Compte
                </button>
                
                <div class="text-center">
                    <button onclick="showGuestMode()" class="text-gray-500 hover:text-gray-700 text-sm underline focus:outline-none focus:ring-2 focus:ring-gray-500 focus:ring-offset-2 rounded">
                        Continuer en tant qu'invité
                    </button>
                </div>

                <!-- Demo Info -->
                <div class="mt-6 p-4 bg-blue-50 rounded-lg border border-blue-200">
                    <h2 class="font-medium text-blue-800 mb-2">🎯 Mode Démonstration</h2>
                    <p class="text-sm text-blue-700 mb-2">Testez les 3 types de comptes :</p>
                    <ul class="text-xs text-blue-600 space-y-1">
                        <li>👤 <strong>Utilisateur</strong> : Achat tickets, suivi bus</li>
                        <li>🏢 <strong>Entreprise</strong> : Gestion flotte + carburant</li>
                        <li>⚙️ <strong>Admin BSB</strong> : Vue d'ensemble globale</li>
                    </ul>
                </div>
            </div>
        </main>
    </div>

    <!-- Account Type Selection -->
    <div id="account-type-screen" class="min-h-screen flex items-center justify-center p-4 hidden">
        <div class="max-w-2xl w-full">
            <div class="text-center mb-8">
                <button onclick="showWelcome()" class="mb-4 text-blue-600 hover:text-blue-800 flex items-center focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">
                    <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
                    </svg>
                    Retour
                </button>
                <h2 class="text-2xl font-bold text-gray-800 mb-2">Choisissez votre type de compte</h2>
                <p class="text-gray-600">Sélectionnez le type de compte qui correspond à vos besoins</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                <!-- User Account -->
                <div onclick="selectAccountType('user')" id="user-card" class="account-type-card bg-white rounded-xl p-6 card-shadow text-center" role="button" tabindex="0" onkeydown="handleCardKeydown(event, 'user')">
                    <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-4">
                        <svg class="w-8 h-8 text-blue-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                            <path fill-rule="evenodd" d="M10 9a3 3 0 100-6 3 3 0 000 6zm-7 9a7 7 0 1114 0H3z" clip-rule="evenodd"/>
                        </svg>
                    </div>
                    <h3 class="text-lg font-semibold mb-2">Utilisateur</h3>
                    <p class="text-sm text-gray-600 mb-4">Pour les passagers qui souhaitent acheter des tickets et suivre les bus</p>
                    <ul class="text-xs text-gray-500 text-left space-y-1">
                        <li>• Achat de tickets</li>
                        <li>• Suivi temps réel</li>
                        <li>• Historique des trajets</li>
                        <li>• Notifications</li>
                    </ul>
                </div>

                <!-- Company Account -->
                <div onclick="selectAccountType('company')" id="company-card" class="account-type-card bg-white rounded-xl p-6 card-shadow text-center" role="button" tabindex="0" onkeydown="handleCardKeydown(event, 'company')">
                    <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
                        <svg class="w-8 h-8 text-green-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                            <path fill-rule="evenodd" d="M4 4a2 2 0 012-2h8a2 2 0 012 2v12a1 1 0 110 2h-3a1 1 0 01-1-1v-2a1 1 0 00-1-1H9a1 1 0 00-1 1v2a1 1 0 01-1 1H4a1 1 0 110-2V4zm3 1h2v2H7V5zm2 4H7v2h2V9zm2-4h2v2h-2V5zm2 4h-2v2h2V9z" clip-rule="evenodd"/>
                        </svg>
                    </div>
                    <h3 class="text-lg font-semibold mb-2">Entreprise de Transport</h3>
                    <p class="text-sm text-gray-600 mb-4">Pour les compagnies de transport qui gèrent leur flotte</p>
                    <ul class="text-xs text-gray-500 text-left space-y-1">
                        <li>• Gestion de flotte</li>
                        <li>• Suivi GPS temps réel</li>
                        <li>• Gestion carburant avancée</li>
                        <li>• Rapports exportables</li>
                    </ul>
                </div>

                <!-- BSB Admin Account -->
                <div onclick="selectAccountType('admin')" id="admin-card" class="account-type-card bg-white rounded-xl p-6 card-shadow text-center" role="button" tabindex="0" onkeydown="handleCardKeydown(event, 'admin')">
                    <div class="w-16 h-16 bg-purple-100 rounded-full flex items-center justify-center mx-auto mb-4">
                        <svg class="w-8 h-8 text-purple-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                            <path fill-rule="evenodd" d="M11.49 3.17c-.38-1.56-2.6-1.56-2.98 0a1.532 1.532 0 01-2.286.948c-1.372-.836-2.942.734-2.106 2.106.54.886.061 2.042-.947 2.287-1.561.379-1.561 2.6 0 2.978a1.532 1.532 0 01.947 2.287c-.836 1.372.734 2.942 2.106 2.106a1.532 1.532 0 012.287.947c.379 1.561 2.6 1.561 2.978 0a1.533 1.533 0 012.287-.947c1.372.836 2.942-.734 2.106-2.106a1.533 1.533 0 01.947-2.287c1.561-.379 1.561-2.6 0-2.978a1.532 1.532 0 01-.947-2.287c.836-1.372-.734-2.942-2.106-2.106a1.532 1.532 0 01-2.287-.947zM10 13a3 3 0 100-6 3 3 0 000 6z" clip-rule="evenodd"/>
                        </svg>
                    </div>
                    <h3 class="text-lg font-semibold mb-2">BSB Admin</h3>
                    <p class="text-sm text-gray-600 mb-4">Administration complète de la plateforme BSB</p>
                    <ul class="text-xs text-gray-500 text-left space-y-1">
                        <li>• Gestion globale</li>
                        <li>• Toutes les entreprises</li>
                        <li>• Analytics avancées</li>
                        <li>• Configuration système</li>
                    </ul>
                </div>
            </div>

            <button onclick="proceedToRegistration()" id="continue-btn" class="w-full bg-blue-600 hover:bg-blue-700 text-white py-4 rounded-xl font-medium transition-all disabled:opacity-50 disabled:cursor-not-allowed focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2" disabled>
                Continuer l'inscription
            </button>
        </div>
    </div>

    <!-- Login Screen -->
    <div id="login-screen" class="min-h-screen flex items-center justify-center p-4 hidden">
        <div class="max-w-md w-full bg-white rounded-xl p-8 card-shadow">
            <div class="text-center mb-6">
                <button onclick="showWelcome()" class="mb-4 text-blue-600 hover:text-blue-800 flex items-center focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">
                    <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
                    </svg>
                    Retour
                </button>
                <h2 class="text-2xl font-bold text-gray-800 mb-2">Connexion</h2>
                <p class="text-gray-600">Connectez-vous à votre compte BSB</p>
            </div>

            <!-- Demo Login Info -->
            <div class="mb-6 p-4 bg-green-50 rounded-lg border border-green-200">
                <h3 class="font-medium text-green-800 mb-2">🎯 Connexion Demo</h3>
                <p class="text-sm text-green-700 mb-2">Utilisez n'importe quel email/mot de passe :</p>
                <ul class="text-xs text-green-600 space-y-1">
                    <li>📧 <strong>admin@bsb.bf</strong> → Compte Admin</li>
                    <li>📧 <strong>transport@company.bf</strong> → Compte Entreprise</li>
                    <li>📧 <strong>Autre email</strong> → Compte Utilisateur</li>
                </ul>
            </div>

            <form onsubmit="handleLogin(event)" class="space-y-4">
                <div>
                    <label for="login-email" class="block text-sm font-medium text-gray-700 mb-2">Email ou Téléphone</label>
                    <input type="text" id="login-email" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" placeholder="admin@bsb.bf (demo)" required autocomplete="email">
                </div>

                <div>
                    <label for="login-password" class="block text-sm font-medium text-gray-700 mb-2">Mot de passe</label>
                    <input type="password" id="login-password" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" placeholder="demo123 (demo)" required autocomplete="current-password">
                </div>

                <div class="flex items-center justify-between">
                    <label class="flex items-center">
                        <input type="checkbox" class="rounded border-gray-300 text-blue-600 focus:ring-blue-500">
                        <span class="ml-2 text-sm text-gray-600">Se souvenir de moi</span>
                    </label>
                    <button type="button" onclick="showPasswordReset()" class="text-sm text-blue-600 hover:underline focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">
                        Mot de passe oublié ?
                    </button>
                </div>

                <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white py-3 rounded-lg font-medium transition-all focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                    <span id="login-text">Se Connecter</span>
                    <span id="login-loading" class="loading hidden" aria-label="Connexion en cours"></span>
                </button>
            </form>

            <div class="mt-6 text-center">
                <p class="text-sm text-gray-600">
                    Pas encore de compte ? 
                    <button onclick="showAccountTypeSelection()" class="text-blue-600 hover:underline font-medium focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">
                        Créer un compte
                    </button>
                </p>
            </div>
        </div>
    </div>

    <!-- Registration Form -->
    <div id="registration-screen" class="min-h-screen flex items-center justify-center p-4 hidden">
        <div class="max-w-md w-full bg-white rounded-xl p-8 card-shadow">
            <div class="text-center mb-6">
                <button onclick="showAccountTypeSelection()" class="mb-4 text-blue-600 hover:text-blue-800 flex items-center focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">
                    <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
                    </svg>
                    Retour
                </button>
                <h2 class="text-2xl font-bold text-gray-800 mb-2">Inscription</h2>
                <p class="text-gray-600" id="registration-subtitle">Créez votre compte utilisateur</p>
            </div>

            <form onsubmit="handleRegistration(event)" class="space-y-4" id="registration-form">
                <!-- Form content will be populated by JavaScript -->
            </form>
        </div>
    </div>

    <!-- User Dashboard -->
    <div id="user-dashboard" class="hidden">
        <div class="min-h-screen bg-gray-50">
            <header class="gradient-bg text-white p-4 shadow-lg">
                <div class="flex items-center justify-between max-w-md mx-auto">
                    <div class="flex items-center space-x-3">
                        <div class="w-10 h-10 bg-white rounded-full flex items-center justify-center">
                            <svg class="w-6 h-6 text-blue-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                <path d="M8 16.5a1.5 1.5 0 11-3 0 1.5 1.5 0 013 0zM15 16.5a1.5 1.5 0 11-3 0 1.5 1.5 0 013 0z"/>
                                <path d="M3 4a1 1 0 00-1 1v10a1 1 0 001 1h1.05a2.5 2.5 0 014.9 0H10a1 1 0 001-1V5a1 1 0 00-1-1H3zM14 7a1 1 0 00-1 1v6.05A2.5 2.5 0 0115.95 16H17a1 1 0 001-1V8a1 1 0 00-1-1h-3z"/>
                            </svg>
                        </div>
                        <div>
                            <h1 class="text-lg font-bold">BSB</h1>
                            <p class="text-xs opacity-90">Espace Utilisateur</p>
                        </div>
                    </div>
                    <button onclick="logout()" class="p-2 rounded-full bg-white bg-opacity-20 hover:bg-opacity-30 transition-all focus:outline-none focus:ring-2 focus:ring-white focus:ring-offset-2 focus:ring-offset-blue-600" aria-label="Se déconnecter">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"/>
                        </svg>
                    </button>
                </div>
            </header>
            
            <main class="max-w-md mx-auto p-4">
                <div class="bg-white rounded-xl p-6 card-shadow mb-6">
                    <h2 class="text-xl font-semibold text-gray-800 mb-4">Bienvenue !</h2>
                    <p class="text-gray-600 mb-4">Votre espace personnel pour gérer vos trajets</p>
                    
                    <div class="grid grid-cols-2 gap-4">
                        <button onclick="buyTicket()" class="bg-blue-500 hover:bg-blue-600 text-white p-4 rounded-lg transition-all flex flex-col items-center space-y-2 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 5v2m0 4v2m0 4v2M5 5a2 2 0 00-2 2v3a2 2 0 110 4v3a2 2 0 002 2h14a2 2 0 002-2v-3a2 2 0 110-4V7a2 2 0 00-2-2H5z"/>
                            </svg>
                            <span class="text-sm font-medium">Acheter Ticket</span>
                        </button>
                        
                        <button onclick="trackBusUser()" class="bg-green-500 hover:bg-green-600 text-white p-4 rounded-lg transition-all flex flex-col items-center space-y-2 focus:outline-none focus:ring-2 focus:ring-green-500 focus:ring-offset-2">
                            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                            </svg>
                            <span class="text-sm font-medium">Suivi Temps Réel</span>
                        </button>
                    </div>
                </div>

                <!-- Demo Info for Users -->
                <div class="bg-blue-50 rounded-xl p-4 border border-blue-200">
                    <h3 class="font-medium text-blue-800 mb-2">🎯 Interface Utilisateur Demo</h3>
                    <p class="text-sm text-blue-700">Fonctionnalités disponibles pour les passagers</p>
                </div>
            </main>
        </div>
    </div>

    <!-- Company Dashboard -->
    <div id="company-dashboard" class="hidden">
        <div class="min-h-screen bg-gray-50">
            <header class="gradient-bg text-white p-4 shadow-lg">
                <div class="max-w-7xl mx-auto flex items-center justify-between">
                    <div class="flex items-center space-x-4">
                        <div class="w-12 h-12 bg-white rounded-full flex items-center justify-center">
                            <svg class="w-8 h-8 text-blue-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                <path d="M8 16.5a1.5 1.5 0 11-3 0 1.5 1.5 0 013 0zM15 16.5a1.5 1.5 0 11-3 0 1.5 1.5 0 013 0z"/>
                                <path d="M3 4a1 1 0 00-1 1v10a1 1 0 001 1h1.05a2.5 2.5 0 014.9 0H10a1 1 0 001-1V5a1 1 0 00-1-1H3zM14 7a1 1 0 00-1 1v6.05A2.5 2.5 0 0115.95 16H17a1 1 0 001-1V8a1 1 0 00-1-1h-3z"/>
                            </svg>
                        </div>
                        <div>
                            <h1 class="text-xl font-bold">BSB Entreprise</h1>
                            <p class="text-sm opacity-90">Tableau de Bord - Transport Burkina</p>
                        </div>
                    </div>
                    
                    <div class="flex items-center space-x-4">
                        <div class="text-right hidden md:block">
                            <p class="text-sm font-medium">Admin Transport</p>
                            <p class="text-xs opacity-75">Dernière connexion: 14:30</p>
                        </div>
                        <button onclick="logout()" class="p-2 rounded-full bg-white bg-opacity-20 hover:bg-opacity-30 transition-all focus:outline-none focus:ring-2 focus:ring-white focus:ring-offset-2 focus:ring-offset-blue-600" aria-label="Se déconnecter">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"/>
                            </svg>
                        </button>
                    </div>
                </div>
            </header>

            <div class="max-w-7xl mx-auto p-6">
                <!-- Navigation Tabs -->
                <nav class="flex flex-wrap space-x-1 mb-6 bg-white rounded-lg p-1 card-shadow overflow-x-auto" role="tablist">
                    <button onclick="showCompanyTab('dashboard')" id="company-tab-dashboard" class="nav-active px-4 py-2 rounded-md text-sm font-medium transition-all whitespace-nowrap focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2" role="tab" aria-selected="true" aria-controls="company-content-dashboard">
                        Tableau de Bord
                    </button>
                    <button onclick="showCompanyTab('fleet')" id="company-tab-fleet" class="px-4 py-2 rounded-md text-sm font-medium text-gray-600 hover:text-gray-900 transition-all whitespace-nowrap focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2" role="tab" aria-selected="false" aria-controls="company-content-fleet">
                        Gestion Flotte
                    </button>
                    <button onclick="showCompanyTab('fuel')" id="company-tab-fuel" class="px-4 py-2 rounded-md text-sm font-medium text-gray-600 hover:text-gray-900 transition-all whitespace-nowrap focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2" role="tab" aria-selected="false" aria-controls="company-content-fuel">
                        ⛽ Carburant
                    </button>
                    <button onclick="showCompanyTab('analytics')" id="company-tab-analytics" class="px-4 py-2 rounded-md text-sm font-medium text-gray-600 hover:text-gray-900 transition-all whitespace-nowrap focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2" role="tab" aria-selected="false" aria-controls="company-content-analytics">
                        Analyses
                    </button>
                    <button onclick="showCompanyTab('reports')" id="company-tab-reports" class="px-4 py-2 rounded-md text-sm font-medium text-gray-600 hover:text-gray-900 transition-all whitespace-nowrap focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2" role="tab" aria-selected="false" aria-controls="company-content-reports">
                        Rapports
                    </button>
                </nav>

                <!-- Dashboard Tab -->
                <div id="company-content-dashboard" class="company-tab-content" role="tabpanel" aria-labelledby="company-tab-dashboard">
                    <!-- KPI Cards -->
                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
                        <div class="bg-white rounded-xl p-6 card-shadow slide-in">
                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="text-sm font-medium text-gray-600">Bus Actifs</p>
                                    <p class="text-3xl font-bold text-green-600">24/28</p>
                                    <p class="text-xs text-gray-500">+2 depuis hier</p>
                                </div>
                                <div class="w-12 h-12 bg-green-100 rounded-full flex items-center justify-center">
                                    <svg class="w-6 h-6 text-green-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                        <path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                                    </svg>
                                </div>
                            </div>
                        </div>

                        <div class="bg-white rounded-xl p-6 card-shadow slide-in">
                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="text-sm font-medium text-gray-600">Passagers Aujourd'hui</p>
                                    <p class="text-3xl font-bold text-blue-600">1,247</p>
                                    <p class="text-xs text-gray-500">+15% vs hier</p>
                                </div>
                                <div class="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center">
                                    <svg class="w-6 h-6 text-blue-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                        <path d="M13 6a3 3 0 11-6 0 3 3 0 016 0zM18 8a2 2 0 11-4 0 2 2 0 014 0zM14 15a4 4 0 00-8 0v3h8v-3z"/>
                                    </svg>
                                </div>
                            </div>
                        </div>

                        <div class="bg-white rounded-xl p-6 card-shadow slide-in">
                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="text-sm font-medium text-gray-600">Revenus du Jour</p>
                                    <p class="text-3xl font-bold text-purple-600">2.8M</p>
                                    <p class="text-xs text-gray-500">FCFA</p>
                                </div>
                                <div class="w-12 h-12 bg-purple-100 rounded-full flex items-center justify-center">
                                    <svg class="w-6 h-6 text-purple-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                        <path d="M4 4a2 2 0 00-2 2v4a2 2 0 002 2V6h10a2 2 0 00-2-2H4zm2 6a2 2 0 012-2h8a2 2 0 012 2v4a2 2 0 01-2 2H8a2 2 0 01-2-2v-4zm6 4a2 2 0 100-4 2 2 0 000 4z"/>
                                    </svg>
                                </div>
                            </div>
                        </div>

                        <div class="bg-white rounded-xl p-6 card-shadow slide-in">
                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="text-sm font-medium text-gray-600">Carburant Moyen</p>
                                    <p class="text-3xl font-bold text-orange-600">67%</p>
                                    <p class="text-xs text-gray-500">3 bus < 20%</p>
                                </div>
                                <div class="w-12 h-12 bg-orange-100 rounded-full flex items-center justify-center">
                                    <svg class="w-6 h-6 text-orange-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                        <path d="M3 4a1 1 0 011-1h12a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v6a1 1 0 001 1h2a1 1 0 001-1v-6a1 1 0 00-1-1h-2z"/>
                                    </svg>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Real-time Fleet Status -->
                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8">
                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <div class="flex items-center justify-between mb-4">
                                <h2 class="text-lg font-semibold flex items-center">
                                    <span class="w-3 h-3 bg-green-400 rounded-full pulse-dot mr-2" aria-hidden="true"></span>
                                    Statut Flotte en Temps Réel
                                </h2>
                                <button onclick="showCompanyTab('fuel')" class="bg-orange-500 hover:bg-orange-600 text-white px-3 py-1 rounded-lg text-sm transition-all focus:outline-none focus:ring-2 focus:ring-orange-500 focus:ring-offset-2">
                                    ⛽ Carburant
                                </button>
                            </div>
                            
                            <div class="space-y-4 max-h-80 overflow-y-auto">
                                <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                                    <div class="flex items-center space-x-3">
                                        <div class="w-3 h-3 status-active rounded-full" aria-label="Statut actif"></div>
                                        <div class="flex-1">
                                            <p class="font-medium">Bus BF-001 (Ligne 1)</p>
                                            <p class="text-sm text-gray-600">Ouaga Centre → Bobo | 32 passagers</p>
                                            <div class="flex items-center space-x-2 mt-1">
                                                <svg class="w-4 h-4 text-green-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                                    <path d="M3 4a1 1 0 011-1h12a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v6a1 1 0 001 1h2a1 1 0 001-1v-6a1 1 0 00-1-1h-2z"/>
                                                </svg>
                                                <div class="flex-1 bg-gray-200 rounded-full h-2">
                                                    <div class="bg-green-500 h-2 rounded-full" style="width: 85%" aria-label="Niveau de carburant: 85%"></div>
                                                </div>
                                                <span class="text-xs text-green-600 font-medium">85%</span>
                                            </div>
                                        </div>
                                    </div>
                                    <button onclick="trackBus('BF-001')" class="text-blue-600 text-sm hover:underline focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">Suivre</button>
                                </div>

                                <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                                    <div class="flex items-center space-x-3">
                                        <div class="w-3 h-3 status-active rounded-full" aria-label="Statut actif"></div>
                                        <div class="flex-1">
                                            <p class="font-medium">Bus BF-002 (Ligne 2)</p>
                                            <p class="text-sm text-gray-600">Aéroport → Centre | 18 passagers</p>
                                            <div class="flex items-center space-x-2 mt-1">
                                                <svg class="w-4 h-4 text-yellow-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                                    <path d="M3 4a1 1 0 011-1h12a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v6a1 1 0 001 1h2a1 1 0 001-1v-6a1 1 0 00-1-1h-2z"/>
                                                </svg>
                                                <div class="flex-1 bg-gray-200 rounded-full h-2">
                                                    <div class="bg-yellow-500 h-2 rounded-full" style="width: 35%" aria-label="Niveau de carburant: 35%"></div>
                                                </div>
                                                <span class="text-xs text-yellow-600 font-medium">35%</span>
                                            </div>
                                        </div>
                                    </div>
                                    <button onclick="trackBus('BF-002')" class="text-blue-600 text-sm hover:underline focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">Suivre</button>
                                </div>

                                <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                                    <div class="flex items-center space-x-3">
                                        <div class="w-3 h-3 status-warning rounded-full" aria-label="Statut d'alerte"></div>
                                        <div class="flex-1">
                                            <p class="font-medium">Bus BF-003 (Ligne 1)</p>
                                            <p class="text-sm text-gray-600">Retard 15min | 28 passagers</p>
                                            <div class="flex items-center space-x-2 mt-1">
                                                <svg class="w-4 h-4 text-red-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                                    <path d="M3 4a1 1 0 011-1h12a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v6a1 1 0 001 1h2a1 1 0 001-1v-6a1 1 0 00-1-1h-2z"/>
                                                </svg>
                                                <div class="flex-1 bg-gray-200 rounded-full h-2">
                                                    <div class="bg-red-500 h-2 rounded-full" style="width: 15%" aria-label="Niveau de carburant critique: 15%"></div>
                                                </div>
                                                <span class="text-xs text-red-600 font-medium">15%</span>
                                            </div>
                                        </div>
                                    </div>
                                    <button onclick="fuelAlert('BF-003')" class="text-red-600 text-sm hover:underline focus:outline-none focus:ring-2 focus:ring-red-500 focus:ring-offset-2 rounded">🚨 Carburant</button>
                                </div>

                                <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                                    <div class="flex items-center space-x-3">
                                        <div class="w-3 h-3 status-inactive rounded-full" aria-label="Statut inactif"></div>
                                        <div class="flex-1">
                                            <p class="font-medium">Bus BF-004</p>
                                            <p class="text-sm text-gray-600">Maintenance programmée</p>
                                            <div class="flex items-center space-x-2 mt-1">
                                                <svg class="w-4 h-4 text-gray-400" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                                    <path d="M3 4a1 1 0 011-1h12a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v6a1 1 0 001 1h2a1 1 0 001-1v-6a1 1 0 00-1-1h-2z"/>
                                                </svg>
                                                <div class="flex-1 bg-gray-200 rounded-full h-2">
                                                    <div class="bg-gray-400 h-2 rounded-full" style="width: 0%" aria-label="Hors service"></div>
                                                </div>
                                                <span class="text-xs text-gray-400 font-medium">0%</span>
                                            </div>
                                        </div>
                                    </div>
                                    <span class="text-gray-500 text-sm">Hors service</span>
                                </div>
                            </div>
                        </div>

                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <h3 class="text-lg font-semibold mb-4">Fréquentation par Ligne</h3>
                            <canvas id="lineChart" width="400" height="300" aria-label="Graphique de fréquentation par ligne de bus"></canvas>
                        </div>
                    </div>

                    <!-- Alerts & Notifications -->
                    <div class="bg-white rounded-xl p-6 card-shadow">
                        <h3 class="text-lg font-semibold mb-4 flex items-center">
                            <svg class="w-5 h-5 text-orange-500 mr-2" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                <path fill-rule="evenodd" d="M8.257 3.099c.765-1.36 2.722-1.36 3.486 0l5.58 9.92c.75 1.334-.213 2.98-1.742 2.98H4.42c-1.53 0-2.493-1.646-1.743-2.98l5.58-9.92zM11 13a1 1 0 11-2 0 1 1 0 012 0zm-1-8a1 1 0 00-1 1v3a1 1 0 002 0V6a1 1 0 00-1-1z" clip-rule="evenodd"/>
                            </svg>
                            Alertes & Notifications
                        </h3>
                        
                        <div class="space-y-3">
                            <div class="flex items-center justify-between p-3 bg-red-50 border-l-4 border-red-400 rounded">
                                <div>
                                    <p class="font-medium text-red-800">⛽ Carburant critique - Bus BF-003</p>
                                    <p class="text-sm text-red-600">Niveau: 15% - Ravitaillement urgent requis</p>
                                </div>
                                <button onclick="scheduleFueling('BF-003')" class="bg-red-600 text-white px-3 py-1 rounded text-sm hover:bg-red-700 focus:outline-none focus:ring-2 focus:ring-red-500 focus:ring-offset-2">
                                    Programmer
                                </button>
                            </div>

                            <div class="flex items-center justify-between p-3 bg-orange-50 border-l-4 border-orange-400 rounded">
                                <div>
                                    <p class="font-medium text-orange-800">⛽ Carburant faible - Bus BF-002</p>
                                    <p class="text-sm text-orange-600">Niveau: 35% - Prévoir ravitaillement</p>
                                </div>
                                <button onclick="scheduleFueling('BF-002')" class="bg-orange-600 text-white px-3 py-1 rounded text-sm hover:bg-orange-700 focus:outline-none focus:ring-2 focus:ring-orange-500 focus:ring-offset-2">
                                    Programmer
                                </button>
                            </div>

                            <div class="flex items-center justify-between p-3 bg-blue-50 border-l-4 border-blue-400 rounded">
                                <div>
                                    <p class="font-medium text-blue-800">Forte affluence ligne 2</p>
                                    <p class="text-sm text-blue-600">Recommandation: Ajouter un bus supplémentaire</p>
                                </div>
                                <button onclick="addBus()" class="bg-blue-600 text-white px-3 py-1 rounded text-sm hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                                    Ajouter Bus
                                </button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Fuel Management Tab -->
                <div id="company-content-fuel" class="company-tab-content hidden" role="tabpanel" aria-labelledby="company-tab-fuel">
                    <!-- Fuel Overview Cards -->
                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="text-sm font-medium text-gray-600">Consommation Totale</p>
                                    <p class="text-2xl font-bold text-blue-600">2,847L</p>
                                    <p class="text-xs text-gray-500">Cette semaine</p>
                                </div>
                                <div class="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center">
                                    <svg class="w-6 h-6 text-blue-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                        <path d="M3 4a1 1 0 011-1h12a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v6a1 1 0 001 1h2a1 1 0 001-1v-6a1 1 0 00-1-1h-2z"/>
                                    </svg>
                                </div>
                            </div>
                        </div>

                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="text-sm font-medium text-gray-600">Coût Carburant</p>
                                    <p class="text-2xl font-bold text-purple-600">1.8M</p>
                                    <p class="text-xs text-gray-500">FCFA cette semaine</p>
                                </div>
                                <div class="w-12 h-12 bg-purple-100 rounded-full flex items-center justify-center">
                                    <svg class="w-6 h-6 text-purple-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                        <path d="M4 4a2 2 0 00-2 2v4a2 2 0 002 2V6h10a2 2 0 00-2-2H4zm2 6a2 2 0 012-2h8a2 2 0 012 2v4a2 2 0 01-2 2H8a2 2 0 01-2-2v-4zm6 4a2 2 0 100-4 2 2 0 000 4z"/>
                                    </svg>
                                </div>
                            </div>
                        </div>

                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="text-sm font-medium text-gray-600">Efficacité Moyenne</p>
                                    <p class="text-2xl font-bold text-green-600">12.5</p>
                                    <p class="text-xs text-gray-500">km/L</p>
                                </div>
                                <div class="w-12 h-12 bg-green-100 rounded-full flex items-center justify-center">
                                    <svg class="w-6 h-6 text-green-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                        <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-8.293l-3-3a1 1 0 00-1.414 0l-3 3a1 1 0 001.414 1.414L9 9.414V13a1 1 0 102 0V9.414l1.293 1.293a1 1 0 001.414-1.414z" clip-rule="evenodd"/>
                                    </svg>
                                </div>
                            </div>
                        </div>

                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="text-sm font-medium text-gray-600">Alertes Actives</p>
                                    <p class="text-2xl font-bold text-red-600">3</p>
                                    <p class="text-xs text-gray-500">Niveaux critiques</p>
                                </div>
                                <div class="w-12 h-12 bg-red-100 rounded-full flex items-center justify-center">
                                    <svg class="w-6 h-6 text-red-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                        <path fill-rule="evenodd" d="M8.257 3.099c.765-1.36 2.722-1.36 3.486 0l5.58 9.92c.75 1.334-.213 2.98-1.742 2.98H4.42c-1.53 0-2.493-1.646-1.743-2.98l5.58-9.92zM11 13a1 1 0 11-2 0 1 1 0 012 0zm-1-8a1 1 0 00-1 1v3a1 1 0 002 0V6a1 1 0 00-1-1z" clip-rule="evenodd"/>
                                    </svg>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Fuel Status Grid -->
                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8">
                        <!-- Fuel Levels by Bus -->
                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <div class="flex items-center justify-between mb-4">
                                <h3 class="text-lg font-semibold">Niveaux de Carburant par Bus</h3>
                                <button onclick="refreshFuelData()" class="text-blue-600 hover:text-blue-800 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">
                                    🔄 Actualiser
                                </button>
                            </div>
                            
                            <div class="space-y-4 max-h-96 overflow-y-auto">
                                <!-- Critical Level -->
                                <div class="fuel-critical p-4 rounded-lg">
                                    <div class="flex items-center justify-between mb-2">
                                        <div class="flex items-center space-x-3">
                                            <div class="w-3 h-3 bg-red-500 rounded-full pulse-dot" aria-label="Niveau critique"></div>
                                            <span class="font-medium text-red-800">Bus BF-003</span>
                                            <span class="text-xs bg-red-200 text-red-800 px-2 py-1 rounded-full">CRITIQUE</span>
                                        </div>
                                        <span class="text-red-700 font-bold">15%</span>
                                    </div>
                                    <div class="flex-1 bg-red-200 rounded-full h-3 mb-2">
                                        <div class="bg-red-500 h-3 rounded-full" style="width: 15%" aria-label="Niveau de carburant: 15%"></div>
                                    </div>
                                    <div class="flex items-center justify-between text-xs text-red-700">
                                        <span>Autonomie: ~45km</span>
                                        <button onclick="emergencyFueling('BF-003')" class="bg-red-600 text-white px-2 py-1 rounded hover:bg-red-700 focus:outline-none focus:ring-2 focus:ring-red-500 focus:ring-offset-2">
                                            🚨 Urgence
                                        </button>
                                    </div>
                                </div>

                                <div class="fuel-critical p-4 rounded-lg">
                                    <div class="flex items-center justify-between mb-2">
                                        <div class="flex items-center space-x-3">
                                            <div class="w-3 h-3 bg-red-500 rounded-full pulse-dot" aria-label="Niveau critique"></div>
                                            <span class="font-medium text-red-800">Bus BF-007</span>
                                            <span class="text-xs bg-red-200 text-red-800 px-2 py-1 rounded-full">CRITIQUE</span>
                                        </div>
                                        <span class="text-red-700 font-bold">12%</span>
                                    </div>
                                    <div class="flex-1 bg-red-200 rounded-full h-3 mb-2">
                                        <div class="bg-red-500 h-3 rounded-full" style="width: 12%" aria-label="Niveau de carburant: 12%"></div>
                                    </div>
                                    <div class="flex items-center justify-between text-xs text-red-700">
                                        <span>Autonomie: ~36km</span>
                                        <button onclick="emergencyFueling('BF-007')" class="bg-red-600 text-white px-2 py-1 rounded hover:bg-red-700 focus:outline-none focus:ring-2 focus:ring-red-500 focus:ring-offset-2">
                                            🚨 Urgence
                                        </button>
                                    </div>
                                </div>

                                <!-- Low Level -->
                                <div class="fuel-low p-4 rounded-lg">
                                    <div class="flex items-center justify-between mb-2">
                                        <div class="flex items-center space-x-3">
                                            <div class="w-3 h-3 bg-yellow-500 rounded-full" aria-label="Niveau faible"></div>
                                            <span class="font-medium text-yellow-800">Bus BF-002</span>
                                            <span class="text-xs bg-yellow-200 text-yellow-800 px-2 py-1 rounded-full">FAIBLE</span>
                                        </div>
                                        <span class="text-yellow-700 font-bold">35%</span>
                                    </div>
                                    <div class="flex-1 bg-yellow-200 rounded-full h-3 mb-2">
                                        <div class="bg-yellow-500 h-3 rounded-full" style="width: 35%" aria-label="Niveau de carburant: 35%"></div>
                                    </div>
                                    <div class="flex items-center justify-between text-xs text-yellow-700">
                                        <span>Autonomie: ~105km</span>
                                        <button onclick="scheduleFueling('BF-002')" class="bg-yellow-600 text-white px-2 py-1 rounded hover:bg-yellow-700 focus:outline-none focus:ring-2 focus:ring-yellow-500 focus:ring-offset-2">
                                            📅 Programmer
                                        </button>
                                    </div>
                                </div>

                                <!-- Good Levels -->
                                <div class="fuel-good p-4 rounded-lg">
                                    <div class="flex items-center justify-between mb-2">
                                        <div class="flex items-center space-x-3">
                                            <div class="w-3 h-3 bg-green-500 rounded-full" aria-label="Niveau bon"></div>
                                            <span class="font-medium text-green-800">Bus BF-001</span>
                                            <span class="text-xs bg-green-200 text-green-800 px-2 py-1 rounded-full">BON</span>
                                        </div>
                                        <span class="text-green-700 font-bold">85%</span>
                                    </div>
                                    <div class="flex-1 bg-green-200 rounded-full h-3 mb-2">
                                        <div class="bg-green-500 h-3 rounded-full" style="width: 85%" aria-label="Niveau de carburant: 85%"></div>
                                    </div>
                                    <div class="flex items-center justify-between text-xs text-green-700">
                                        <span>Autonomie: ~255km</span>
                                        <span class="text-green-600">✓ OK</span>
                                    </div>
                                </div>

                                <div class="fuel-good p-4 rounded-lg">
                                    <div class="flex items-center justify-between mb-2">
                                        <div class="flex items-center space-x-3">
                                            <div class="w-3 h-3 bg-green-500 rounded-full" aria-label="Niveau bon"></div>
                                            <span class="font-medium text-green-800">Bus BF-005</span>
                                            <span class="text-xs bg-green-200 text-green-800 px-2 py-1 rounded-full">BON</span>
                                        </div>
                                        <span class="text-green-700 font-bold">72%</span>
                                    </div>
                                    <div class="flex-1 bg-green-200 rounded-full h-3 mb-2">
                                        <div class="bg-green-500 h-3 rounded-full" style="width: 72%" aria-label="Niveau de carburant: 72%"></div>
                                    </div>
                                    <div class="flex items-center justify-between text-xs text-green-700">
                                        <span>Autonomie: ~216km</span>
                                        <span class="text-green-600">✓ OK</span>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Fuel Analytics -->
                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <h3 class="text-lg font-semibold mb-4">Analyse Consommation</h3>
                            <canvas id="fuelChart" width="400" height="300" aria-label="Graphique d'analyse de consommation de carburant"></canvas>
                        </div>
                    </div>

                    <!-- Fuel Management Actions -->
                    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                        <!-- Quick Actions -->
                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <h3 class="text-lg font-semibold mb-4">Actions Rapides</h3>
                            <div class="space-y-3">
                                <button onclick="bulkFuelAlert()" class="w-full bg-red-600 text-white p-3 rounded-lg hover:bg-red-700 transition-all focus:outline-none focus:ring-2 focus:ring-red-500 focus:ring-offset-2">
                                    🚨 Alerte Générale Carburant
                                </button>
                                
                                <button onclick="scheduleBulkFueling()" class="w-full bg-orange-600 text-white p-3 rounded-lg hover:bg-orange-700 transition-all focus:outline-none focus:ring-2 focus:ring-orange-500 focus:ring-offset-2">
                                    ⛽ Ravitaillement Groupé
                                </button>
                                
                                <button onclick="optimizeFuelRoutes()" class="w-full bg-blue-600 text-white p-3 rounded-lg hover:bg-blue-700 transition-all focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                                    🗺️ Optimiser Trajets
                                </button>
                                
                                <button onclick="generateFuelReport()" class="w-full bg-green-600 text-white p-3 rounded-lg hover:bg-green-700 transition-all focus:outline-none focus:ring-2 focus:ring-green-500 focus:ring-offset-2">
                                    📊 Rapport Carburant
                                </button>
                            </div>
                        </div>

                        <!-- Fuel Stations -->
                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <h3 class="text-lg font-semibold mb-4">Stations Partenaires</h3>
                            <div class="space-y-3">
                                <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                                    <div>
                                        <p class="font-medium">Total Ouaga Centre</p>
                                        <p class="text-sm text-gray-600">650 FCFA/L</p>
                                    </div>
                                    <button onclick="contactStation('total-ouaga')" class="text-blue-600 text-sm hover:underline focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">Contacter</button>
                                </div>
                                
                                <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                                    <div>
                                        <p class="font-medium">Shell Bobo</p>
                                        <p class="text-sm text-gray-600">645 FCFA/L</p>
                                    </div>
                                    <button onclick="contactStation('shell-bobo')" class="text-blue-600 text-sm hover:underline focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">Contacter</button>
                                </div>
                                
                                <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                                    <div>
                                        <p class="font-medium">Oryx Koudougou</p>
                                        <p class="text-sm text-gray-600">640 FCFA/L</p>
                                    </div>
                                    <button onclick="contactStation('oryx-koudougou')" class="text-blue-600 text-sm hover:underline focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">Contacter</button>
                                </div>
                            </div>
                        </div>

                        <!-- Fuel Settings -->
                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <h3 class="text-lg font-semibold mb-4">Paramètres Carburant</h3>
                            <div class="space-y-4">
                                <div>
                                    <label for="critical-threshold" class="block text-sm font-medium text-gray-700 mb-2">Seuil d'alerte critique</label>
                                    <select id="critical-threshold" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent">
                                        <option value="15">15%</option>
                                        <option value="20" selected>20%</option>
                                        <option value="25">25%</option>
                                    </select>
                                </div>
                                
                                <div>
                                    <label for="low-threshold" class="block text-sm font-medium text-gray-700 mb-2">Seuil d'alerte faible</label>
                                    <select id="low-threshold" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent">
                                        <option value="30">30%</option>
                                        <option value="35" selected>35%</option>
                                        <option value="40">40%</option>
                                    </select>
                                </div>
                                
                                <div class="flex items-center">
                                    <input type="checkbox" id="auto-alerts" checked class="rounded border-gray-300 text-blue-600 focus:ring-blue-500">
                                    <label for="auto-alerts" class="ml-2 text-sm text-gray-700">Alertes automatiques</label>
                                </div>
                                
                                <div class="flex items-center">
                                    <input type="checkbox" id="sms-alerts" class="rounded border-gray-300 text-blue-600 focus:ring-blue-500">
                                    <label for="sms-alerts" class="ml-2 text-sm text-gray-700">Alertes SMS</label>
                                </div>
                                
                                <button onclick="saveFuelSettings()" class="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 transition-all focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                                    Sauvegarder
                                </button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Fleet Management Tab -->
                <div id="company-content-fleet" class="company-tab-content hidden" role="tabpanel" aria-labelledby="company-tab-fleet">
                    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                        <div class="lg:col-span-2 bg-white rounded-xl p-6 card-shadow">
                            <div class="flex items-center justify-between mb-4">
                                <h3 class="text-lg font-semibold">Gestion des Bus</h3>
                                <button onclick="addNewBus()" class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition-all focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                                    + Nouveau Bus
                                </button>
                            </div>
                            
                            <div class="overflow-x-auto">
                                <table class="w-full">
                                    <thead class="bg-gray-50">
                                        <tr>
                                            <th class="px-4 py-3 text-left text-sm font-medium text-gray-600">Bus ID</th>
                                            <th class="px-4 py-3 text-left text-sm font-medium text-gray-600">Ligne</th>
                                            <th class="px-4 py-3 text-left text-sm font-medium text-gray-600">Chauffeur</th>
                                            <th class="px-4 py-3 text-left text-sm font-medium text-gray-600">Carburant</th>
                                            <th class="px-4 py-3 text-left text-sm font-medium text-gray-600">Statut</th>
                                            <th class="px-4 py-3 text-left text-sm font-medium text-gray-600">Actions</th>
                                        </tr>
                                    </thead>
                                    <tbody class="divide-y divide-gray-200">
                                        <tr>
                                            <td class="px-4 py-3 font-medium">BF-001</td>
                                            <td class="px-4 py-3">Ligne 1</td>
                                            <td class="px-4 py-3">Amadou Traoré</td>
                                            <td class="px-4 py-3">
                                                <div class="flex items-center space-x-2">
                                                    <div class="w-16 bg-gray-200 rounded-full h-2">
                                                        <div class="bg-green-500 h-2 rounded-full" style="width: 85%" aria-label="Niveau de carburant: 85%"></div>
                                                    </div>
                                                    <span class="text-xs text-green-600">85%</span>
                                                </div>
                                            </td>
                                            <td class="px-4 py-3">
                                                <span class="px-2 py-1 bg-green-100 text-green-800 rounded-full text-xs">Actif</span>
                                            </td>
                                            <td class="px-4 py-3">
                                                <button onclick="editBus('BF-001')" class="text-blue-600 hover:underline text-sm mr-2 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">Modifier</button>
                                                <button onclick="reassignBus('BF-001')" class="text-orange-600 hover:underline text-sm focus:outline-none focus:ring-2 focus:ring-orange-500 focus:ring-offset-2 rounded">Réaffecter</button>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td class="px-4 py-3 font-medium">BF-002</td>
                                            <td class="px-4 py-3">Ligne 2</td>
                                            <td class="px-4 py-3">Fatou Ouédraogo</td>
                                            <td class="px-4 py-3">
                                                <div class="flex items-center space-x-2">
                                                    <div class="w-16 bg-gray-200 rounded-full h-2">
                                                        <div class="bg-yellow-500 h-2 rounded-full" style="width: 35%" aria-label="Niveau de carburant: 35%"></div>
                                                    </div>
                                                    <span class="text-xs text-yellow-600">35%</span>
                                                </div>
                                            </td>
                                            <td class="px-4 py-3">
                                                <span class="px-2 py-1 bg-green-100 text-green-800 rounded-full text-xs">Actif</span>
                                            </td>
                                            <td class="px-4 py-3">
                                                <button onclick="editBus('BF-002')" class="text-blue-600 hover:underline text-sm mr-2 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">Modifier</button>
                                                <button onclick="reassignBus('BF-002')" class="text-orange-600 hover:underline text-sm focus:outline-none focus:ring-2 focus:ring-orange-500 focus:ring-offset-2 rounded">Réaffecter</button>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td class="px-4 py-3 font-medium">BF-003</td>
                                            <td class="px-4 py-3">Ligne 1</td>
                                            <td class="px-4 py-3">Ibrahim Sawadogo</td>
                                            <td class="px-4 py-3">
                                                <div class="flex items-center space-x-2">
                                                    <div class="w-16 bg-gray-200 rounded-full h-2">
                                                        <div class="bg-red-500 h-2 rounded-full" style="width: 15%" aria-label="Niveau de carburant critique: 15%"></div>
                                                    </div>
                                                    <span class="text-xs text-red-600">15%</span>
                                                </div>
                                            </td>
                                            <td class="px-4 py-3">
                                                <span class="px-2 py-1 bg-yellow-100 text-yellow-800 rounded-full text-xs">Alerte</span>
                                            </td>
                                            <td class="px-4 py-3">
                                                <button onclick="emergencyFueling('BF-003')" class="text-red-600 hover:underline text-sm mr-2 focus:outline-none focus:ring-2 focus:ring-red-500 focus:ring-offset-2 rounded">🚨 Carburant</button>
                                                <button onclick="editBus('BF-003')" class="text-blue-600 hover:underline text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">Modifier</button>
                                            </td>
                                        </tr>
                                    </tbody>
                                </table>
                            </div>
                        </div>

                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <h3 class="text-lg font-semibold mb-4">Actions Rapides</h3>
                            
                            <div class="space-y-3">
                                <button onclick="emergencyStop()" class="w-full bg-red-600 text-white p-3 rounded-lg hover:bg-red-700 transition-all focus:outline-none focus:ring-2 focus:ring-red-500 focus:ring-offset-2">
                                    🚨 Arrêt d'Urgence
                                </button>
                                
                                <button onclick="addExtraBus()" class="w-full bg-orange-600 text-white p-3 rounded-lg hover:bg-orange-700 transition-all focus:outline-none focus:ring-2 focus:ring-orange-500 focus:ring-offset-2">
                                    🚌 Bus Supplémentaire
                                </button>
                                
                                <button onclick="broadcastMessage()" class="w-full bg-blue-600 text-white p-3 rounded-lg hover:bg-blue-700 transition-all focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                                    📢 Message Global
                                </button>
                                
                                <button onclick="generateReport()" class="w-full bg-green-600 text-white p-3 rounded-lg hover:bg-green-700 transition-all focus:outline-none focus:ring-2 focus:ring-green-500 focus:ring-offset-2">
                                    📊 Rapport Instantané
                                </button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Analytics Tab -->
                <div id="company-content-analytics" class="company-tab-content hidden" role="tabpanel" aria-labelledby="company-tab-analytics">
                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-6">
                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <h3 class="text-lg font-semibold mb-4">Revenus Mensuels</h3>
                            <canvas id="revenueChart" width="400" height="300" aria-label="Graphique des revenus mensuels"></canvas>
                        </div>
                        
                        <div class="bg-white rounded-xl p-6 card-shadow">
                            <h3 class="text-lg font-semibold mb-4">Ponctualité par Ligne</h3>
                            <canvas id="punctualityChart" width="400" height="300" aria-label="Graphique de ponctualité par ligne"></canvas>
                        </div>
                    </div>
                    
                    <div class="bg-white rounded-xl p-6 card-shadow">
                        <h3 class="text-lg font-semibold mb-4">Analyse Prédictive</h3>
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                            <div class="text-center p-4 bg-blue-50 rounded-lg">
                                <p class="text-2xl font-bold text-blue-600">+23%</p>
                                <p class="text-sm text-gray-600">Croissance prévue</p>
                            </div>
                            <div class="text-center p-4 bg-green-50 rounded-lg">
                                <p class="text-2xl font-bold text-green-600">96%</p>
                                <p class="text-sm text-gray-600">Ponctualité cible</p>
                            </div>
                            <div class="text-center p-4 bg-purple-50 rounded-lg">
                                <p class="text-2xl font-bold text-purple-600">4.2M</p>
                                <p class="text-sm text-gray-600">Revenus projetés</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Reports Tab -->
                <div id="company-content-reports" class="company-tab-content hidden" role="tabpanel" aria-labelledby="company-tab-reports">
                    <div class="bg-white rounded-xl p-6 card-shadow">
                        <h3 class="text-lg font-semibold mb-6">Génération de Rapports</h3>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                            <div class="border border-gray-200 rounded-lg p-4">
                                <h4 class="font-medium mb-2">Rapport Journalier</h4>
                                <p class="text-sm text-gray-600 mb-4">Activité complète de la journée</p>
                                <button onclick="downloadReport('daily')" class="w-full bg-blue-600 text-white py-2 rounded hover:bg-blue-700 transition-all focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                                    📄 Télécharger PDF
                                </button>
                            </div>
                            
                            <div class="border border-gray-200 rounded-lg p-4">
                                <h4 class="font-medium mb-2">Rapport Carburant</h4>
                                <p class="text-sm text-gray-600 mb-4">Consommation et coûts détaillés</p>
                                <button onclick="downloadReport('fuel')" class="w-full bg-orange-600 text-white py-2 rounded hover:bg-orange-700 transition-all focus:outline-none focus:ring-2 focus:ring-orange-500 focus:ring-offset-2">
                                    ⛽ Télécharger Excel
                                </button>
                            </div>
                            
                            <div class="border border-gray-200 rounded-lg p-4">
                                <h4 class="font-medium mb-2">Rapport Mensuel</h4>
                                <p class="text-sm text-gray-600 mb-4">Statistiques et analyses mensuelles</p>
                                <button onclick="downloadReport('monthly')" class="w-full bg-green-600 text-white py-2 rounded hover:bg-green-700 transition-all focus:outline-none focus:ring-2 focus:ring-green-500 focus:ring-offset-2">
                                    📊 Télécharger Excel
                                </button>
                            </div>
                            
                            <div class="border border-gray-200 rounded-lg p-4">
                                <h4 class="font-medium mb-2">Rapport Personnalisé</h4>
                                <p class="text-sm text-gray-600 mb-4">Période et critères sur mesure</p>
                                <button onclick="customReport()" class="w-full bg-purple-600 text-white py-2 rounded hover:bg-purple-700 transition-all focus:outline-none focus:ring-2 focus:ring-purple-500 focus:ring-offset-2">
                                    ⚙️ Configurer
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Admin Dashboard -->
    <div id="admin-dashboard" class="hidden">
        <div class="min-h-screen bg-gray-50">
            <header class="gradient-bg text-white p-4 shadow-lg">
                <div class="max-w-7xl mx-auto flex items-center justify-between">
                    <div class="flex items-center space-x-4">
                        <div class="w-12 h-12 bg-white rounded-full flex items-center justify-center">
                            <svg class="w-8 h-8 text-blue-600" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
                                <path fill-rule="evenodd" d="M11.49 3.17c-.38-1.56-2.6-1.56-2.98 0a1.532 1.532 0 01-2.286.948c-1.372-.836-2.942.734-2.106 2.106.54.886.061 2.042-.947 2.287-1.561.379-1.561 2.6 0 2.978a1.532 1.532 0 01.947 2.287c-.836 1.372.734 2.942 2.106 2.106a1.532 1.532 0 012.287.947c.379 1.561 2.6 1.561 2.978 0a1.533 1.533 0 012.287-.947c1.372.836 2.942-.734 2.106-2.106a1.533 1.533 0 01.947-2.287c1.561-.379 1.561-2.6 0-2.978a1.532 1.532 0 01-.947-2.287c.836-1.372-.734-2.942-2.106-2.106a1.532 1.532 0 01-2.287-.947zM10 13a3 3 0 100-6 3 3 0 000 6z" clip-rule="evenodd"/>
                            </svg>
                        </div>
                        <div>
                            <h1 class="text-xl font-bold">BSB Administration</h1>
                            <p class="text-sm opacity-90">Gestion Globale de la Plateforme</p>
                        </div>
                    </div>
                    <button onclick="logout()" class="p-2 rounded-full bg-white bg-opacity-20 hover:bg-opacity-30 transition-all focus:outline-none focus:ring-2 focus:ring-white focus:ring-offset-2 focus:ring-offset-blue-600" aria-label="Se déconnecter">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"/>
                        </svg>
                    </button>
                </div>
            </header>
            
            <main class="max-w-7xl mx-auto p-6">
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
                    <div class="bg-white rounded-xl p-6 card-shadow">
                        <h3 class="text-sm font-medium text-gray-600">Entreprises Actives</h3>
                        <p class="text-3xl font-bold text-green-600">12</p>
                        <p class="text-xs text-gray-500">+2 ce mois</p>
                    </div>
                    <div class="bg-white rounded-xl p-6 card-shadow">
                        <h3 class="text-sm font-medium text-gray-600">Utilisateurs Total</h3>
                        <p class="text-3xl font-bold text-blue-600">15,847</p>
                        <p class="text-xs text-gray-500">+1,234 ce mois</p>
                    </div>
                    <div class="bg-white rounded-xl p-6 card-shadow">
                        <h3 class="text-sm font-medium text-gray-600">Revenus Plateforme</h3>
                        <p class="text-3xl font-bold text-purple-600">45.2M</p>
                        <p class="text-xs text-gray-500">FCFA ce mois</p>
                    </div>
                    <div class="bg-white rounded-xl p-6 card-shadow">
                        <h3 class="text-sm font-medium text-gray-600">Taux d'Adoption</h3>
                        <p class="text-3xl font-bold text-orange-600">87%</p>
                        <p class="text-xs text-gray-500">+5% vs mois dernier</p>
                    </div>
                </div>
                
                <div class="bg-white rounded-xl p-6 card-shadow">
                    <h3 class="text-lg font-semibold mb-4">Gestion des Entreprises</h3>
                    <div class="overflow-x-auto">
                        <table class="w-full">
                            <thead class="bg-gray-50">
                                <tr>
                                    <th class="px-4 py-3 text-left text-sm font-medium text-gray-600">Entreprise</th>
                                    <th class="px-4 py-3 text-left text-sm font-medium text-gray-600">Bus</th>
                                    <th class="px-4 py-3 text-left text-sm font-medium text-gray-600">Utilisateurs</th>
                                    <th class="px-4 py-3 text-left text-sm font-medium text-gray-600">Statut</th>
                                    <th class="px-4 py-3 text-left text-sm font-medium text-gray-600">Actions</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-gray-200">
                                <tr>
                                    <td class="px-4 py-3 font-medium">Transport Burkina</td>
                                    <td class="px-4 py-3">28 bus</td>
                                    <td class="px-4 py-3">8,432</td>
                                    <td class="px-4 py-3">
                                        <span class="px-2 py-1 bg-green-100 text-green-800 rounded-full text-xs">Actif</span>
                                    </td>
                                    <td class="px-4 py-3">
                                        <button onclick="manageCompany('transport-burkina')" class="text-blue-600 hover:underline text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">Gérer</button>
                                    </td>
                                </tr>
                                <tr>
                                    <td class="px-4 py-3 font-medium">SOTRACO</td>
                                    <td class="px-4 py-3">45 bus</td>
                                    <td class="px-4 py-3">12,156</td>
                                    <td class="px-4 py-3">
                                        <span class="px-2 py-1 bg-green-100 text-green-800 rounded-full text-xs">Actif</span>
                                    </td>
                                    <td class="px-4 py-3">
                                        <button onclick="manageCompany('sotraco')" class="text-blue-600 hover:underline text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">Gérer</button>
                                    </td>
                                </tr>
                                <tr>
                                    <td class="px-4 py-3 font-medium">Trans Express</td>
                                    <td class="px-4 py-3">15 bus</td>
                                    <td class="px-4 py-3">3,847</td>
                                    <td class="px-4 py-3">
                                        <span class="px-2 py-1 bg-yellow-100 text-yellow-800 rounded-full text-xs">En attente</span>
                                    </td>
                                    <td class="px-4 py-3">
                                        <button onclick="approveCompany('trans-express')" class="text-green-600 hover:underline text-sm mr-2 focus:outline-none focus:ring-2 focus:ring-green-500 focus:ring-offset-2 rounded">Approuver</button>
                                        <button onclick="manageCompany('trans-express')" class="text-blue-600 hover:underline text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 rounded">Gérer</button>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- Demo Info for Admin -->
                <div class="mt-6 bg-purple-50 rounded-xl p-4 border border-purple-200">
                    <h3 class="font-medium text-purple-800 mb-2">🎯 Interface Admin Demo</h3>
                    <p class="text-sm text-purple-700">Vue d'ensemble complète de toutes les entreprises et utilisateurs de la plateforme BSB</p>
                </div>
            </main>
        </div>
    </div>

    <!-- Success/Error Messages -->
    <div id="message-container" class="fixed top-4 right-4 z-50 hidden" role="alert" aria-live="polite">
        <div id="message" class="bg-green-500 text-white px-6 py-3 rounded-lg shadow-lg">
            Message
        </div>
    </div>

    <!-- Loading indicator for better UX -->
    <div id="global-loading" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 hidden">
        <div class="bg-white rounded-lg p-6 flex items-center space-x-3">
            <div class="loading"></div>
            <span>Chargement...</span>
        </div>
    </div>

    <script>
        // Global variables
        let selectedAccountType = null;
        let charts = {};

        // Performance optimization: Debounce function
        function debounce(func, wait) {
            let timeout;
            return function executedFunction(...args) {
                const later = () => {
                    clearTimeout(timeout);
                    func(...args);
                };
                clearTimeout(timeout);
                timeout = setTimeout(later, wait);
            };
        }

        // Error handling wrapper
        function safeExecute(func, errorMessage = 'Une erreur est survenue') {
            try {
                return func();
            } catch (error) {
                console.error('Error:', error);
                showMessage(errorMessage, 'error');
                return null;
            }
        }

        // Show message function with improved accessibility
        function showMessage(text, type = 'success') {
            const container = document.getElementById('message-container');
            const message = document.getElementById('message');
            
            if (!container || !message) return;
            
            message.textContent = text;
            message.className = `px-6 py-3 rounded-lg shadow-lg ${type === 'success' ? 'bg-green-500' : 'bg-red-500'} text-white`;
            
            container.classList.remove('hidden');
            container.setAttribute('aria-live', 'polite');
            
            // Auto-hide after 5 seconds
            setTimeout(() => {
                container.classList.add('hidden');
            }, 5000);
        }

        // Navigation functions with error handling
        function showWelcome() {
            safeExecute(() => {
                hideAllScreens();
                document.getElementById('welcome-screen').classList.remove('hidden');
                document.title = 'BSB - Burkina Smart Bus | Accueil';
            });
        }

        function showLogin() {
            safeExecute(() => {
                hideAllScreens();
                document.getElementById('login-screen').classList.remove('hidden');
                document.title = 'BSB - Connexion';
                // Focus on email input for better UX
                setTimeout(() => {
                    const emailInput = document.getElementById('login-email');
                    if (emailInput) emailInput.focus();
                }, 100);
            });
        }

        function showAccountTypeSelection() {
            safeExecute(() => {
                hideAllScreens();
                document.getElementById('account-type-screen').classList.remove('hidden');
                document.title = 'BSB - Choisir le type de compte';
            });
        }

        function showGuestMode() {
            showMessage('Mode invité activé - Fonctionnalités limitées disponibles', 'success');
        }

        function showPasswordReset() {
            showMessage('Un email de récupération sera envoyé à votre adresse', 'success');
        }

        function hideAllScreens() {
            const screens = [
                'welcome-screen', 'account-type-screen', 'login-screen', 
                'registration-screen', 'user-dashboard', 'company-dashboard', 'admin-dashboard'
            ];
            screens.forEach(screen => {
                const element = document.getElementById(screen);
                if (element) element.classList.add('hidden');
            });
        }

        // Account type selection with keyboard support
        function selectAccountType(type) {
            safeExecute(() => {
                selectedAccountType = type;
                
                // Remove selected class from all cards
                document.querySelectorAll('.account-type-card').forEach(card => {
                    card.classList.remove('selected');
                    card.setAttribute('aria-selected', 'false');
                });
                
                // Add selected class to chosen card
                const selectedCard = document.getElementById(`${type}-card`);
                if (selectedCard) {
                    selectedCard.classList.add('selected');
                    selectedCard.setAttribute('aria-selected', 'true');
                }
                
                // Enable continue button
                const continueBtn = document.getElementById('continue-btn');
                if (continueBtn) {
                    continueBtn.disabled = false;
                    continueBtn.setAttribute('aria-disabled', 'false');
                }
            });
        }

        // Keyboard support for account type cards
        function handleCardKeydown(event, type) {
            if (event.key === 'Enter' || event.key === ' ') {
                event.preventDefault();
                selectAccountType(type);
            }
        }

        function proceedToRegistration() {
            if (!selectedAccountType) {
                showMessage('Veuillez sélectionner un type de compte', 'error');
                return;
            }
            
            safeExecute(() => {
                hideAllScreens();
                document.getElementById('registration-screen').classList.remove('hidden');
                document.title = 'BSB - Inscription';
                updateRegistrationForm();
            });
        }

        function updateRegistrationForm() {
            const form = document.getElementById('registration-form');
            const subtitle = document.getElementById('registration-subtitle');
            
            if (!form || !subtitle) return;
            
            let formHTML = '';
            
            switch(selectedAccountType) {
                case 'user':
                    subtitle.textContent = 'Créez votre compte utilisateur';
                    formHTML = `
                        <div>
                            <label for="user-name" class="block text-sm font-medium text-gray-700 mb-2">Nom complet</label>
                            <input type="text" id="user-name" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" placeholder="Votre nom complet" autocomplete="name">
                        </div>
                        <div>
                            <label for="user-email" class="block text-sm font-medium text-gray-700 mb-2">Email</label>
                            <input type="email" id="user-email" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" placeholder="votre@email.com" autocomplete="email">
                        </div>
                        <div>
                            <label for="user-phone" class="block text-sm font-medium text-gray-700 mb-2">Téléphone</label>
                            <input type="tel" id="user-phone" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" placeholder="+226 XX XX XX XX" autocomplete="tel">
                        </div>
                        <div>
                            <label for="user-password" class="block text-sm font-medium text-gray-700 mb-2">Mot de passe</label>
                            <input type="password" id="user-password" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" placeholder="••••••••" autocomplete="new-password" minlength="6">
                        </div>
                        <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white py-3 rounded-lg font-medium transition-all focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                            Créer mon compte utilisateur
                        </button>
                    `;
                    break;
                    
                case 'company':
                    subtitle.textContent = 'Créez votre compte entreprise';
                    formHTML = `
                        <div>
                            <label for="company-name" class="block text-sm font-medium text-gray-700 mb-2">Nom de l'entreprise</label>
                            <input type="text" id="company-name" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" placeholder="Transport Burkina SARL" autocomplete="organization">
                        </div>
                        <div>
                            <label for="company-rccm" class="block text-sm font-medium text-gray-700 mb-2">Numéro RCCM</label>
                            <input type="text" id="company-rccm" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" placeholder="BF-OUA-2024-XXXXX">
                        </div>
                        <div>
                            <label for="company-email" class="block text-sm font-medium text-gray-700 mb-2">Email professionnel</label>
                            <input type="email" id="company-email" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" placeholder="contact@entreprise.com" autocomplete="email">
                        </div>
                        <div>
                            <label for="company-phone" class="block text-sm font-medium text-gray-700 mb-2">Téléphone entreprise</label>
                            <input type="tel" id="company-phone" required class="w-full p-3 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'980436966042534d',t:'MTc1ODA2NjA3Mi4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script>
