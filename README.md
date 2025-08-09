<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>OSKEN CLEANING SERVICES — Professional Window & High-Rise Cleaning</title>
  <meta name="description" content="OSKEN CLEANING SERVICES - Commercial & Residential window cleaning, high-rise sealing, pressure washing and more." />

  <!-- Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;700&family=Roboto:wght@300;400;500&display=swap" rel="stylesheet">

  <style>
    :root{
      --dark-blue: #003f63;
      --bright-green: #3bb273;
      --light-gray: #f5f5f5;
      --muted: #6b7280;
      --max-width: 1100px;
    }
    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{
      margin:0;font-family:Roboto,system-ui,-apple-system,"Segoe UI",Arial; color:#111;background:#fff;
      -webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale;
    }
    .container{max-width:var(--max-width);margin:0 auto;padding:0 20px}

    header{position:fixed;left:0;right:0;top:0;z-index:60;background:linear-gradient(180deg,rgba(255,255,255,0.95),rgba(255,255,255,0.8));backdrop-filter:blur(6px);border-bottom:1px solid rgba(3,7,18,0.04)}
    .nav{display:flex;align-items:center;justify-content:space-between;height:72px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:40px;height:40px;border-radius:8px;background:linear-gradient(135deg,var(--dark-blue),var(--bright-green));display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700;font-family:Montserrat}
    nav a{margin-left:18px;text-decoration:none;color:var(--dark-blue);font-weight:500}
    .cta{background:var(--bright-green);color:#fff;padding:10px 16px;border-radius:8px;text-decoration:none;font-weight:600}

    .hero{height:78vh;min-height:480px;display:grid;align-items:center}
    .hero-inner{display:grid;grid-template-columns:1fr 420px;gap:36px;align-items:center}
    .hero-copy h1{font-family:Montserrat;font-size:36px;color:var(--dark-blue);margin:0 0 12px}
    .hero-copy p{color:var(--muted);margin:0 0 18px}
    .hero-cta{display:flex;gap:12px}
    .btn-primary{background:var(--bright-green);color:#fff;padding:12px 18px;border-radius:10px;text-decoration:none;font-weight:700}
    .btn-secondary{background:transparent;border:2px solid var(--dark-blue);color:var(--dark-blue);padding:10px 16px;border-radius:10px;text-decoration:none;font-weight:700}

    .hero-media{border-radius:14px;overflow:hidden;box-shadow:0 10px 30px rgba(3,7,18,0.12)}
    .hero-media img{width:100%;height:100%;object-fit:cover;display:block}

    .services{padding:56px 0}
    .services-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}
    .card{background:#fff;border-radius:12px;padding:20px;border:1px solid rgba(3,7,18,0.06);box-shadow:0 8px 24px rgba(3,7,18,0.04);transition:transform .35s,box-shadow .35s}
    .card:hover{transform:translateY(-6px);box-shadow:0 18px 40px rgba(3,7,18,0.08)}
    .card h3{margin:10px 0 6px;color:var(--dark-blue);font-family:Montserrat}
    .card p{color:var(--muted);margin:0}

    .gallery{padding:32px 0}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:10px}
    .thumb{position:relative;border-radius:8px;overflow:hidden}
    .thumb img{width:100%;height:180px;object-fit:cover;display:block;transition:transform .5s}
    .thumb:hover img{transform:scale(1.05)}

    .about{display:grid;grid-template-columns:1fr 320px;gap:24px;align-items:center;padding:40px 0}
    .testimonial{background:linear-gradient(180deg,white,var(--light-gray));padding:18px;border-radius:12px;border:1px solid rgba(3,7,18,0.04)}

    .contact{padding:40px 0}
    form{display:grid;gap:12px}
    input,textarea{padding:12px;border-radius:8px;border:1px solid rgba(3,7,18,0.08);resize:vertical}
    .map{height:220px;border-radius:10px;overflow:hidden}

    footer{padding:18px 0;border-top:1px solid rgba(3,7,18,0.04);color:var(--muted)}

    @media (max-width:880px){
      .hero-inner{grid-template-columns:1fr;}
      .hero-media{order:-1}
      .about{grid-template-columns:1fr}
    }

    .fade-in{opacity:0;transform:translateY(10px);transition:opacity .6s ease,transform .6s ease}
    .fade-in.show{opacity:1;transform:none}
    .pill{display:inline-block;padding:6px 10px;border-radius:999px;background:var(--light-gray);color:var(--dark-blue);font-weight:600}
  </style>
</head>
<body>
  <!-- HEADER -->
  <header>
    <div class="container nav">
      <div class="brand">
        <div class="logo">OC</div>
        <div>
          <div style="font-weight:700;color:var(--dark-blue);">OSKEN CLEANING</div>
          <div style="font-size:12px;color:var(--muted);margin-top:2px">Window & High-Rise Cleaning</div>
        </div>
      </div>
      <nav>
        <a href="#services">Services</a>
        <a href="#projects">Projects</a>
        <a href="#about">About</a>
        <a href="#contact" class="cta">Request a Quote</a>
      </nav>
    </div>
  </header>

  <main style="padding-top:86px">
    <!-- HERO -->
    <section class="hero">
      <div class="container hero-inner">
        <div class="hero-copy">
          <div class="pill">Commercial · Residential · High-Rise</div>
          <h1>Professional Window Cleaning & High-Rise Services</h1>
          <p>Commercial and residential window cleaning, sealing, pressure washing and full high-rise maintenance — delivered safely and reliably.</p>
          <div class="hero-cta">
            <a href="#contact" class="btn-primary">Request a Quote</a>
            <a href="#services" class="btn-secondary">Our Services</a>
          </div>
          <div style="margin-top:20px;color:var(--muted);font-size:14px">Call / WhatsApp: <strong style="color:var(--dark-blue)">+1 (555) 123-4567</strong></div>
        </div>
        <div class="hero-media">
          <img src="https://images.unsplash.com/photo-1526403224737-3c8b4e0f60d0?auto=format&fit=crop&w=1200&q=60" alt="High-rise window cleaning">
        </div>
      </div>
    </section>

    <!-- SERVICES -->
    <section id="services" class="services container">
      <h2 style="font-family:Montserrat;color:var(--dark-blue)">Our Services</h2>
      <p style="color:var(--muted);margin-top:6px">Comprehensive cleaning and maintenance solutions tailored to your property.</p>
      <div class="services-grid" style="margin-top:18px">
        <div class="card fade-in">
          <div style="font-size:28px">🪟</div>
          <h3>Window Cleaning</h3>
          <p>Commercial and residential window cleaning — regular maintenance or deep cleaning for flawless results.</p>
        </div>
        <div class="card fade-in">
          <div style="font-size:28px">🧰</div>
          <h3>High-Rise Services</h3>
          <p>Sealing, joint restoration and preventive maintenance for windows and façade works at any height.</p>
        </div>
        <div class="card fade-in">
          <div style="font-size:28px">🚿</div>
          <h3>Pressure Washing</h3>
          <p>Pressure washing for façades, roofs, patios and common areas — removes dirt, mold and stains.</p>
        </div>
        <div class="card fade-in">
          <div style="font-size:28px">🧽</div>
          <h3>Balcony & Track Cleaning</h3>
          <p>Complete cleaning of balcony tracks, rails and frames — removes grime, grease, and corrosion.</p>
        </div>
        <div class="card fade-in">
          <div style="font-size:28px">⚗️</div>
          <h3>Chemical Treatments</h3>
          <p>Protective and restorative chemical treatments for glass and frames, extending life and performance.</p>
        </div>
        <div class="card fade-in">
          <div style="font-size:28px">📋</div>
          <h3>Maintenance Plans</h3>
          <p>Custom preventive maintenance plans to keep properties safe, clean and compliant.</p>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container" style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
      <div style="font-weight:700;color:var(--dark-blue)">OSKEN CLEANING SERVICES</div>
      <div style="color:var(--muted);font-size:14px">© 2025 OSKEN CLEANING SERVICES — All rights reserved.</div>
      <div style="color:var(--muted);font-size:14px">Made with care · <a href="#about">About</a></div>
    </div>
  </footer>

  <script>
    const io = new IntersectionObserver((entries)=>{
      entries.forEach(e=>{
        if(e.isIntersecting) e.target.classList.add('show');
      });
    },{threshold:0.12});
    document.querySelectorAll('.fade-in').forEach(el=>io.observe(el));
  </script>
</body>
</html>
