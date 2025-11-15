<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>iList Tecnologia</title>
    <!-- Incluindo Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Configuração do Tailwind (opcional, para fontes) -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                },
            }
        }
    </script>
    <!-- Importando a fonte Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        /* Um pequeno estilo extra para um gradiente suave */
        body {
            font-family: 'Inter', sans-serif;
        }
        .hero-gradient {
            background: linear-gradient(135deg, rgba(238, 242, 255, 1) 0%, rgba(255, 255, 255, 1) 100%);
        }
    </style>
</head>
<body class="bg-white text-gray-800 antialiased">

    <!-- Wrapper Principal -->
    <div class="min-h-screen flex flex-col">

        <!-- Navegação -->
        <header class="w-full shadow-sm">
            <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
                <div class="text-2xl font-bold text-indigo-600">
                    iList Tecnologia
                </div>
                <div class="hidden md:flex space-x-6">
                    <a href="#inicio" class="text-gray-600 hover:text-indigo-600 transition-colors">Início</a>
                    <a href="#sobre" class="text-gray-600 hover:text-indigo-600 transition-colors">Sobre</a>
                    <a href="#portfolio" class="text-gray-600 hover:text-indigo-600 transition-colors">Portfólio</a>
                    <a href="#contato" class="text-gray-600 hover:text-indigo-600 transition-colors">Contato</a>
                </div>
                <button class="md:hidden text-gray-700">
                    <!-- Ícone de Menu (placeholder) -->
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-8 6h8" />
                    </svg>
                </button>
            </nav>
        </header>

        <!-- Conteúdo Principal -->
        <main class="flex-grow">

            <!-- Seção Hero -->
            <section id="inicio" class="hero-gradient">
                <div class="container mx-auto px-6 py-24 md:py-32 flex flex-col lg:flex-row items-center">
                    <div class="lg:w-1/2 text-center lg:text-left mb-12 lg:mb-0">
                        <h1 class="text-4xl md:text-6xl font-bold leading-tight text-gray-900 mb-6">
                        iList.
                            <br>
                        Tecnologia que impulsiona seu negócio
                        </h1>
                        <p class="text-lg md:text-xl text-gray-600 mb-8">
                            Somos uma empresa focada em criar experiências digitais memoráveis que conectam marcas e pessoas.
                        </p>
                        <a href="#portfolio" class="bg-indigo-600 text-white font-medium py-3 px-8 rounded-lg shadow-lg hover:bg-indigo-700 transition-all duration-300 transform hover:-translate-y-1">
                            Veja nossos projetos
                        </a>
                    </div>
                    <div class="lg:w-1/2 flex justify-center">
                        <img src="https://placehold.co/500x500/6366F1/FFFFFF?text=Design&font=inter" alt="Ilustração Abstrata de Design" class="rounded-lg shadow-2xl w-3/4 lg:w-full max-w-md">
                    </div>
                </div>
            </section>

            <!-- Seção Sobre -->
            <section id="sobre" class="py-20 md:py-28 bg-white">
                <div class="container mx-auto px-6">
                    <div class="flex flex-col md:flex-row items-center gap-12 md:gap-20">
                        <div class="md:w-1/2">
                            <img src="https://placehold.co/600x400/EDE9FE/4338CA?text=Sobre+N%C3%B3s&font=inter" alt="Ilist Tecnologia" class="rounded-lg shadow-xl w-full">
                        </div>
                        <div class="md:w-1/2 text-center md:text-left">
                            <span class="text-indigo-600 font-semibold uppercase tracking-wider">Quem Somos</span>
                            <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mt-2 mb-6">
                                Apaixonados por criatividade e tecnologia
                            </h2>
                            <p class="text-gray-600 leading-relaxed mb-4">
                                Nossa missão é simples: criar designs bonitos e funcionais. Combinamos estratégia, design e tecnologia para ajudar nossos clientes a alcançar seus objetivos e se destacar no mercado digital.
                            </p>
                            <p class="text-gray-600 leading-relaxed">
                                De websites a identidades visuais, cada projeto é tratado com cuidado e atenção aos detalhes, garantindo um resultado que não é apenas "bonito", mas também eficaz.
                            </p>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Seção Portfólio -->
            <section id="portfolio" class="py-20 md:py-28 bg-gray-50">
                <div class="container mx-auto px-6">
                    <div class="text-center mb-16">
                        <span class="text-indigo-600 font-semibold uppercase tracking-wider">Portfólio</span>
                        <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mt-2">
                            Nossos Trabalhos Recentes
                        </h2>
                        <p class="text-lg text-gray-600 mt-4 max-w-2xl mx-auto">
                            Confira alguns dos projetos que tivemos o prazer de desenvolver.
                        </p>
                    </div>

                    <!-- Grid do Portfólio -->
                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                        <!-- Item 1 -->
                        <div class="bg-white rounded-lg shadow-lg overflow-hidden group transform transition-all duration-300 hover:shadow-2xl hover:-translate-y-2">
                            <img src="https://placehold.co/600x400/C7D2FE/3730A3?text=Projeto+Alpha&font=inter" alt="Projeto Alpha" class="w-full h-56 object-cover">
                            <div class="p-6">
                                <h3 class="text-xl font-semibold text-gray-900 mb-2">Projeto Alpha</h3>
                                <p class="text-gray-600 mb-4">Branding e Website Corporativo</p>
                                <a href="#" class="text-indigo-600 font-medium hover:text-indigo-800 transition-colors">Ver Detalhes &rarr;</a>
                            </div>
                        </div>

                        <!-- Item 2 -->
                        <div class="bg-white rounded-lg shadow-lg overflow-hidden group transform transition-all duration-300 hover:shadow-2xl hover:-translate-y-2">
                            <img src="https://placehold.co/600x400/A5B4FC/3730A3?text=Projeto+Beta&font=inter" alt="Projeto Beta" class="w-full h-56 object-cover">
                            <div class="p-6">
                                <h3 class="text-xl font-semibold text-gray-900 mb-2">Projeto Beta</h3>
                                <p class="text-gray-600 mb-4">Aplicativo Mobile (UX/UI)</p>
                                <a href="#" class="text-indigo-600 font-medium hover:text-indigo-800 transition-colors">Ver Detalhes &rarr;</a>
                            </div>
                        </div>

                        <!-- Item 3 -->
                        <div class="bg-white rounded-lg shadow-lg overflow-hidden group transform transition-all duration-300 hover:shadow-2xl hover:-translate-y-2">
                            <img src="https://placehold.co/600x400/818CF8/1E1B4B?text=Projeto+Gamma&font=inter" alt="Projeto Gamma" class="w-full h-56 object-cover">
                            <div class="p-6">
                                <h3 class="text-xl font-semibold text-gray-900 mb-2">Projeto Gamma</h3>
                                <p class="text-gray-600 mb-4">E-commerce de Moda</p>
                                <a href="#" class="text-indigo-600 font-medium hover:text-indigo-800 transition-colors">Ver Detalhes &rarr;</a>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

        </main>

        <!-- Rodapé -->
        <footer id="contato" class="bg-gray-900 text-gray-400">
            <div class="container mx-auto px-6 py-12">
                <div class="flex flex-col md:flex-row justify-between items-center">
                    <div class="text-center md:text-left mb-6 md:mb-0">
                        <h3 class="text-2xl font-bold text-white mb-2">Estúdio Criativo</h3>
                        <p>Design que inspira. Ideias que transformam.</p>
                    </div>
                    <div class="flex space-x-6">
                        <a href="#" class="hover:text-white transition-colors">Facebook</a>
                        <a href="#" class="hover:text-white transition-colors">Instagram</a>
                        <a href="#" class="hover:text-white transition-colors">LinkedIn</a>
                    </div>
                </div>
                <hr class="border-gray-700 my-8">
                <div class="text-center text-gray-500">
                    &copy; 2025 Estúdio Criativo. Todos os direitos reservados.
                </div>
            </div>
        </footer>

    </div>

</body>
</html>
