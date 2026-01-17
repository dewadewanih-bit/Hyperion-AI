<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>HYPERION AI • Pintar Tanpa Batas</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700&family=Roboto:wght@300;400&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    body {
      font-family: 'Roboto', sans-serif;
      background: #000;
      color: #e0f7ff;
      overflow-x: hidden;
    }
    a { color: #00f0ff; text-decoration: none; }
    a:hover { color: #ff00aa; }

    /* Background gradient + subtle particles effect */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at 20% 30%, rgba(0,240,255,0.08) 0%, transparent 50%),
                  radial-gradient(circle at 80% 70%, rgba(255,0,170,0.06) 0%, transparent 60%);
      pointer-events: none;
      z-index: -2;
    }

    header {
      position: fixed;
      top: 0;
      width: 100%;
      padding: 1.5rem 8%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: rgba(0,0,0,0.6);
      backdrop-filter: blur(12px);
      z-index: 1000;
      border-bottom: 1px solid rgba(0,240,255,0.15);
    }
    .logo {
      font-family: 'Orbitron', sans-serif;
      font-size: 2.2rem;
      font-weight: 700;
      background: linear-gradient(90deg, #00f0ff, #ff00aa);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      letter-spacing: 2px;
    }

    nav a {
      margin-left: 2.5rem;
      font-weight: 400;
      transition: 0.3s;
    }
    nav a:hover {
      color: #ff00aa;
      text-shadow: 0 0 10px #ff00aa;
    }

    /* Hero */
    #hero {
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 0 10%;
      position: relative;
    }
    #hero h1 {
      font-family: 'Orbitron', sans-serif;
      font-size: 6rem;
      background: linear-gradient(90deg, #00f0ff, #a200ff, #ff00aa);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 1.5rem;
      text-shadow: 0 0 30px rgba(0,240,255,0.5);
    }
    #hero p {
      font-size: 1.6rem;
      max-width: 800px;
      opacity: 0.9;
      margin-bottom: 3rem;
    }
    .cta-btn {
      padding: 1.2rem 3rem;
      font-size: 1.3rem;
      background: linear-gradient(45deg, #00f0ff, #ff00aa);
      color: #000;
      border: none;
      border-radius: 50px;
      font-weight: bold;
      cursor: pointer;
      transition: all 0.4s;
      box-shadow: 0 0 30px rgba(0,240,255,0.4);
    }
    .cta-btn:hover {
      transform: translateY(-5px);
      box-shadow: 0 0 50px rgba(255,0,170,0.6);
    }

    /* Features */
    section {
      padding: 10rem 8%;
      max-width: 1400px;
      margin: 0 auto;
    }
    h2 {
      font-family: 'Orbitron', sans-serif;
      font-size: 4rem;
      text-align: center;
      margin-bottom: 4rem;
      background: linear-gradient(90deg, #00f0ff, #ff00aa);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .features-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 2.5rem;
    }
    .feature-card {
      background: rgba(10,10,30,0.5);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(0,240,255,0.2);
      border-radius: 20px;
      padding: 2.5rem;
      transition: all 0.4s;
    }
    .feature-card:hover {
      transform: translateY(-15px);
      border-color: #ff00aa;
      box-shadow: 0 0 40px rgba(255,0,170,0.3);
    }
    .feature-card h3 {
      font-size: 1.8rem;
      margin-bottom: 1rem;
      color: #00f0ff;
    }

    footer {
      text-align: center;
      padding: 4rem 0;
      background: #000;
      border-top: 1px solid rgba(0,240,255,0.15);
      font-size: 1rem;
      opacity: 0.7;
    }

    @media (max-width: 768px) {
      #hero h1 { font-size: 4rem; }
      header { padding: 1rem 5%; flex-direction: column; gap: 1rem; }
      nav a { margin: 0 1rem; font-size: 0.95rem; }
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">HYPERION AI</div>
    <nav>
      <a href="#hero">Home</a>
      <a href="#features">Features</a>
      <a href="#try">Coba Sekarang</a>
    </nav>
  </header>

  <section id="hero">
    <h1>HYPERION AI</h1>
    <p>Pintar Tanpa Batas • Cepat • Aman • Selalu Berkembang<br>
       AI generasi terbaru yang memahami kamu lebih dalam dari siapapun.</p>
    <button class="cta-btn">MULAI NGOBROL DENGAN HYPERION</button>
  </section>

  <section id="features">
    <h2>Kenapa HYPERION?</h2>
    <div class="features-grid">
      <div class="feature-card">
        <h3>Super Intelligent</h3>
        <p>Memproses konteks ribuan token, jawaban akurat, kreatif, dan kontekstual tingkat tinggi.</p>
      </div>
      <div class="feature-card">
        <h3>Real-Time Adaptive</h3>
        <p>Belajar dari interaksi kamu secara instan — semakin sering dipakai, semakin pintar.</p>
      </div>
      <div class="feature-card">
        <h3>Ultra Secure</h3>
        <p>Enkripsi end-to-end, zero-knowledge, privasi terjamin 100%.</p>
      </div>
      <div class="feature-card">
        <h3>Multimodal Power</h3>
        <p>Analisis gambar, kode, data, suara — semuanya dalam satu AI.</p>
      </div>
    </div>
  </section>

  <section id="try" style="text-align:center; padding: 12rem 8%;">
    <h2 style="font-size:5rem; margin-bottom:2rem;">Siap Mengalami Hyperintelligence?</h2>
    <button class="cta-btn" style="font-size:1.8rem; padding:1.5rem 4rem;">AKTIFKAN HYPERION SEKARANG</button>
  </section>

  <footer>
    © 2026 HYPERION AI • Dibuat untuk Masa Depan • Bogor, Indonesia 🌧️
  </footer>

  <script>
    // Simple smooth scroll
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
