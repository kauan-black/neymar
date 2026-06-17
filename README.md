# neymar
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Neymar Jr. | O Rei do Drible</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');
        
        :root {
            --green: #00b140;
            --gold: #ffd700;
        }
        
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #0a0a0a, #1a1a1a);
            color: #fff;
            line-height: 1.6;
        }
        
        header {
            background: linear-gradient(rgba(0,0,0,0.8), rgba(0,0,0,0.8)), url('https://source.unsplash.com/random/1920x1080/?neymar') center/cover no-repeat;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
        }
        
        .hero {
            z-index: 2;
        }
        
        h1 {
            font-size: 5rem;
            color: var(--gold);
            text-shadow: 0 0 20px rgba(255, 215, 0, 0.8);
        }
        
        .subtitle {
            font-size: 1.8rem;
            margin: 10px 0;
        }
        
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(10,10,10,0.95);
            padding: 15px 0;
            z-index: 1000;
        }
        
        nav ul {
            list-style: none;
            display: flex;
            justify-content: center;
            gap: 30px;
        }
        
        nav a {
            color: #fff;
            text-decoration: none;
            font-weight: 600;
            transition: color 0.3s;
        }
        
        nav a:hover { color: var(--green); }
        
        section {
            padding: 80px 5%;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .bio {
            background: #111;
            border-radius: 15px;
            padding: 40px;
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }
        
        .stat-card {
            background: #1a1a1a;
            padding: 25px;
            border-radius: 12px;
            text-align: center;
            border: 2px solid var(--green);
        }
        
        .stat-number {
            font-size: 2.5rem;
            color: var(--gold);
            font-weight: 700;
        }
        
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 15px;
        }
        
        .gallery img {
            width: 100%;
            border-radius: 12px;
            transition: transform 0.4s;
        }
        
        .gallery img:hover {
            transform: scale(1.08);
        }
        
        footer {
            background: #000;
            text-align: center;
            padding: 40px;
            margin-top: 50px;
        }
        
        .btn {
            display: inline-block;
            background: var(--green);
            color: white;
            padding: 12px 30px;
            border-radius: 50px;
            margin-top: 20px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }
        
        .btn:hover {
            background: #00e050;
            transform: translateY(-5px);
        }
    </style>
</head>
<body>

    <nav>
        <ul>
            <li><a href="#home">Início</a></li>
            <li><a href="#bio">Biografia</a></li>
            <li><a href="#carreira">Carreira</a></li>
            <li><a href="#stats">Estatísticas</a></li>
            <li><a href="#galeria">Galeria</a></li>
        </ul>
    </nav>

    <header id="home">
        <div class="hero">
            <h1>NEYMAR JR</h1>
            <p class="subtitle">O Maior Talentos Brasileiro da Geração</p>
            <p style="font-size:1.4rem; margin-top:20px;">🇧🇷 Santos • Seleção Brasileira • Lenda Viva</p>
            <a href="#bio" class="btn">Conheça a História</a>
        </div>
    </header>

    <section id="bio" class="bio">
        <h2 style="text-align:center; font-size:3rem; margin-bottom:30px; color:var(--gold);">Biografia</h2>
        <p>Neymar da Silva Santos Júnior nasceu em 5 de fevereiro de 1992, em Mogi das Cruzes (SP). Revelado pelo Santos, explodiu no futebol mundial com sua habilidade, drible e alegria.</p>
        <p>Passou por Barcelona (onde formou o trio MSN com Messi e Suárez), PSG e Al-Hilal, antes de retornar ao Santos em 2025, o clube do seu coração.</p>
        <p>É o maior artilheiro da história da Seleção Brasileira (79 gols) e um dos jogadores mais talentosos da sua geração.</p>
    </section>

    <section id="carreira" style="background:#0f0f0f;">
        <h2 style="text-align:center; font-size:2.8rem; margin-bottom:40px;">Carreira</h2>
        <div style="display:grid; grid-template-columns:repeat(auto-fit, minmax(280px,1fr)); gap:25px;">
            <div style="background:#1a1a1a; padding:25px; border-radius:12px;">
                <h3>Santos (2009–2013 e 2025–)</h3>
                <p>Revelação. Voltou em 2025 para escrever novos capítulos.</p>
            </div>
            <div style="background:#1a1a1a; padding:25px; border-radius:12px;">
                <h3>Barcelona (2013–2017)</h3>
                <p>Champions League, La Liga e o inesquecível trio MSN.</p>
            </div>
            <div style="background:#1a1a1a; padding:25px; border-radius:12px;">
                <h3>PSG (2017–2023)</h3>
                <p>Recorde de transferência do mundo na época.</p>
            </div>
            <div style="background:#1a1a1a; padding:25px; border-radius:12px;">
                <h3>Al-Hilal (2023–2025)</h3>
                <p>Passagem pelo futebol saudita.</p>
            </div>
        </div>
    </section>

    <section id="stats">
        <h2 style="text-align:center; font-size:2.8rem; margin-bottom:40px; color:var(--gold);">Estatísticas (até 2026)</h2>
        <div class="stats-grid">
            <div class="stat-card">
                <div class="stat-number">79</div>
                <p>Gols pela Seleção Brasileira</p>
            </div>
            <div class="stat-card">
                <div class="stat-number">+430</div>
                <p>Gols na Carreira</p>
            </div>
            <div class="stat-card">
                <div class="stat-number">34</div>
                <p>Anos de Idade</p>
            </div>
            <div class="stat-card">
                <div class="stat-number">31+</div>
                <p>Títulos Conquistados</p>
            </div>
        </div>
    </section>

    <section id="galeria" style="background:#111;">
        <h2 style="text-align:center; font-size:2.8rem; margin-bottom:40px;">Galeria</h2>
        <div class="gallery">
            <img src="https://source.unsplash.com/random/600x400/?neymar-celebration" alt="Neymar celebrando">
            <img src="https://source.unsplash.com/random/600x400/?neymar-dribble" alt="Neymar driblando">
            <img src="https://source.unsplash.com/random/600x400/?neymar-brazil" alt="Neymar Seleção">
            <img src="https://source.unsplash.com/random/600x400/?neymar-santos" alt="Neymar Santos">
        </div>
    </section>

    <footer>
        <p><strong>Site feito com ❤️ para o maior craque brasileiro</strong></p>
        <p>© 2026 • Neymar Jr. Official Fan Page (não oficial)</p>
    </footer>

    <script>
        // Scroll suave
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
