<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MGAGORA - O portal de notícias de Minas</title>
    <style>
        /* Configurações Globais (Estilo G1) */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, Helvetica, sans-serif;
        }

        body {
            background-color: #f5f5f5;
            color: #333;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        a:hover {
            color: #c4170c;
        }

        /* Topo e Barra de Navegação */
        header {
            background-color: #c4170c; /* Vermelho característico de portal */
            color: white;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .header-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 28px;
            font-weight: bold;
            letter-spacing: -1px;
        }

        .logo span {
            color: #ffcccc;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 20px;
        }

        nav a {
            color: white;
            font-weight: bold;
            font-size: 14px;
            text-transform: uppercase;
        }

        nav a:hover {
            color: #ffcccc;
        }

        /* Container Principal */
        main {
            max-width: 1200px;
            margin: 20px auto;
            padding: 0 20px;
        }

        /* Grade de Notícias (Layout G1) */
        .news-grid {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 20px;
        }

        @media (max-width: 768px) {
            .news-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Notícia Principal (Manchete) */
        .main-story {
            background-color: white;
            border-bottom: 3px solid #c4170c;
            margin-bottom: 20px;
        }

        .main-story img {
            width: 100%;
            height: auto;
            display: block;
        }

        .main-story-content {
            padding: 20px;
        }

        .category {
            color: #c4170c;
            font-size: 12px;
            font-weight: bold;
            text-transform: uppercase;
            margin-bottom: 10px;
            display: block;
        }

        .main-story h1 {
            font-size: 36px;
            line-height: 1.2;
            margin-bottom: 10px;
            color: #111;
        }

        .main-story p {
            font-size: 16px;
            color: #666;
            line-height: 1.5;
        }

        /* Notícias Secundárias */
        .secondary-stories {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        @media (max-width: 500px) {
            .secondary-stories {
                grid-template-columns: 1fr;
            }
        }

        .story-card {
            background-color: white;
            border-top: 3px solid #333;
        }

        .story-card img {
            width: 100%;
            height: 150px;
            object-fit: cover;
        }

        .story-card-content {
            padding: 15px;
        }

        .story-card h2 {
            font-size: 18px;
            line-height: 1.3;
        }

        /* Barra Lateral (Lateral Direita) */
        .sidebar {
            background-color: white;
            padding: 20px;
            height: fit-content;
        }

        .sidebar h3 {
            font-size: 18px;
            border-bottom: 2px solid #c4170c;
            padding-bottom: 5px;
            margin-bottom: 15px;
        }

        .sidebar-list {
            list-style: none;
        }

        .sidebar-item {
            padding: 10px 0;
            border-bottom: 1px solid #eee;
        }

        .sidebar-item:last-child {
            border-bottom: none;
        }

        .sidebar-item .time {
            font-size: 11px;
            color: #999;
            display: block;
            margin-bottom: 3px;
        }

        .sidebar-item p {
            font-size: 14px;
            font-weight: bold;
        }

        /* Rodapé */
        footer {
            background-color: #333;
            color: #ccc;
            text-align: center;
            padding: 30px;
            margin-top: 40px;
            font-size: 14px;
        }
    </style>
</head>
<body>

    <!-- Topo do Site -->
    <header>
        <div class="header-container">
            <div class="logo"><a href="#">MG<span>AGORA</span></a></div>
            <nav>
                <ul>
                    <li><a href="#">Belo Horizonte</a></li>
                    <li><a href="#">Sul de Minas</a></li>
                    <li><a href="#">Triângulo</a></li>
                    <li><a href="#">Economia</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Conteúdo Principal -->
    <main>
        <div class="news-grid">
            
            <!-- Coluna de Notícias (Esquerda) -->
            <section class="left-column">
                
                <!-- Manchete Principal -->
                <article class="main-story">
                    <a href="#">
                        <img src="https://images.unsplash.com/photo-1541535650810-10d26f5c2ab3?auto=format&fit=crop&w=800&q=80" alt="Imagem de Minas Gerais">
                        <div class="main-story-content">
                            <span class="category">Trânsito e Mobilidade</span>
                            <h1>Obras na Grande BH prometem reduzir tempo de viagem em até 40 minutos</h1>
                            <p>Intervenções começam na próxima segunda-feira. Rotas alternativas já foram traçadas pela PM para evitar retenções nos horários de pico.</p>
                        </div>
                    </a>
                </article>

                <!-- Duas notícias menores abaixo da principal -->
                <div class="secondary-stories">
                    <article class="story-card">
                        <a href="#">
                            <img src="https://images.unsplash.com/photo-1526304640581-d334cdbbf45e?auto=format&fit=crop&w=400&q=80" alt="Economia">
                            <div class="story-card-content">
                                <span class="category">Economia</span>
                                <h2>Produção de café em Minas bate recorde e puxa exportações no trimestre</h2>
                            </div>
                        </a>
                    </article>

                    <article class="story-card">
                        <a href="#">
                            <img src="https://images.unsplash.com/photo-1511578314322-379afb476865?auto=format&fit=crop&w=400&q=80" alt="Cultura">
                            <div class="story-card-content">
                                <span class="category">Cultura</span>
                                <h2>Festival gastronômico em Tiradentes reúne chefes nacionais neste fim de semana</h2>
                            </div>
                        </a>
                    </article>
                </div>

            </section>

            <!-- Barra Lateral / "Últimas Notícias" (Direita) -->
            <aside class="sidebar">
                <h3>ÚLTIMAS NOTÍCIAS</h3>
                <ul class="sidebar-list">
                    <li class="sidebar-item">
                        <a href="#">
                            <span class="time">Há 5 min — Centro-Oeste</span>
                            <p>Previsão do tempo: Frente fria traz chuva forte para a região nas próximas horas.</p>
                        </a>
                    </li>
                    <li class="sidebar-item">
                        <a href="#">
                            <span class="time">Há 14 min — Concursos</span>
                            <p>Universidade do Estado abre inscrições para processo seletivo com 150 vagas.</p>
                        </a>
                    </li>
                    <li class="sidebar-item">
                        <a href="#">
                            <span class="time">Há 32 min — Esportes</span>
                            <p>Clássico mineiro do fim de semana terá torcida dividida; veja esquema de segurança.</p>
                        </a>
                    </li>
                    <li class="sidebar-item">
                        <a href="#">
                            <span class="time">Há 1 hora — Saúde</span>
                            <p>Campanha de vacinação contra a gripe é prorrogada em postos de saúde de BH.</p>
                        </a>
                    </li>
                </ul>
            </aside>

        </div>
    </main>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 MGAGORA Notícias LTDA. Todos os direitos reservados.</p>
    </footer>

</body>
</html>
