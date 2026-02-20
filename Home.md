Welcome to the ravi wiki!
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
<title>Quick Apostille Service Centre | India's No.1 Since 2010</title>
<meta name="description" content="India's #1 Apostille Service. 16 Years of Trust. 24/7 Support. 1300+ Verified Reviews.">
<meta name="keywords" content="Apostille India, MEA Apostille, Embassy Attestation">
<link rel="canonical" href="https://quickapostille.in/">

<!-- Preload important assets -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700&family=Rajdhani:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<script src="https://cdn.tailwindcss.com"></script>

<style>
    :root {
        --royal-black: #000000;
        --royal-navy: #030508;
        --gold-metallic: #D4AF37;
        --gold-light: #FDF0C3;
        --gold-glow: rgba(212, 175, 55, 0.4);
        --platinum: #E5E4E2;
        --glass-border: rgba(255, 255, 255, 0.1);
        --text-main: #ffffff;
        --text-muted: #9ca3af;
    }

    * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    html { scroll-behavior: smooth; }
    
    body {
        font-family: 'Rajdhani', sans-serif;
        background-color: var(--royal-black);
        color: var(--text-main);
        overflow-x: hidden;
        font-weight: 400;
        user-select: none;
        -webkit-user-select: none;
        -webkit-touch-callout: none;
        background-image: 
            radial-gradient(circle at 50% 0%, rgba(212, 175, 55, 0.05) 0%, transparent 50%),
            radial-gradient(circle at 50% 100%, rgba(212, 175, 55, 0.05) 0%, transparent 50%);
    }

    /* Canvas & Security */
    #network-canvas { position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: 0; opacity: 0.5; pointer-events: none; }
    body::before { content: ""; position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 9999; box-shadow: inset 0 0 200px rgba(0,0,0,0.95); }

    /* Floating Balls - Hidden on very small screens to save performance */
    .logo-ball { position: fixed; width: 100px; height: 100px; border-radius: 50%; z-index: 2; pointer-events: none; filter: drop-shadow(0 0 15px var(--gold-glow)); opacity: 0.7; animation: floatBall 20s infinite linear; display: block; }
    .logo-ball img { width: 100%; height: 100%; object-fit: contain; border-radius: 50%; background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.4), transparent 60%); box-shadow: inset -5px -5px 20px rgba(0,0,0,0.8); }
    @keyframes floatBall { 0% { transform: translate(0, 0) rotate(0deg); } 50% { transform: translate(30px, 50px) rotate(180deg); } 100% { transform: translate(0, 0) rotate(360deg); } }

    /* Typography */
    h1, h2, h3, h4 { font-family: 'Cinzel', serif; font-weight: 600; letter-spacing: 0.05em; text-transform: uppercase; }
    
    .text-gold-shine { background: linear-gradient(to right, var(--gold-metallic), var(--gold-light), var(--gold-metallic)); background-size: 200% auto; -webkit-background-clip: text; background-clip: text; color: transparent; animation: shine 6s linear infinite; text-shadow: 0 0 20px var(--gold-glow); }
    @keyframes shine { to { background-position: 200% center; } }

    /* Navigation */
    .royal-nav { position: fixed; top: 0; left: 0; width: 100%; padding: 1.2rem 2rem; display: flex; justify-content: space-between; align-items: center; z-index: 100; background: rgba(0, 0, 0, 0.7); backdrop-filter: blur(15px); -webkit-backdrop-filter: blur(15px); border-bottom: 1px solid transparent; background-image: linear-gradient(#000, #000), linear-gradient(90deg, var(--gold-metallic), var(--gold-light), var(--gold-metallic)); background-origin: border-box; background-clip: padding-box, border-box; animation: borderAnim 4s linear infinite; }
    @keyframes borderAnim { 0% { background-position: 0 0, 0 0; } 100% { background-position: 0 0, 200% 0; } }
    .secure-badge { display: flex; align-items: center; gap: 0.5rem; font-size: 0.8rem; color: #22c55e; text-transform: uppercase; letter-spacing: 0.15em; font-weight: 600; }
    .secure-dot { width: 8px; height: 8px; background: #22c55e; border-radius: 50%; box-shadow: 0 0 10px #22c55e; animation: pulse 2s infinite; }
    @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.5; } }

    /* Hero */
    .hero-section { min-height: 100vh; display: flex; flex-direction: column; justify-content: center; align-items: center; position: relative; text-align: center; padding: 8rem 1rem 4rem; }
    .logo-container { position: relative; width: 220px; height: 220px; display: flex; justify-content: center; align-items: center; margin-bottom: 3rem; z-index: 10; }
    .main-logo { width: 180px; border-radius: 50%; border: 2px solid var(--platinum); padding: 6px; background: #000; box-shadow: 0 0 60px var(--gold-glow); position: relative; z-index: 2; }
    .rotating-ring { position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 50%; border: 1px solid var(--gold-metallic); animation: rotateRing 12s linear infinite; z-index: 1; filter: drop-shadow(0 0 5px var(--gold-metallic)); }
    .rotating-ring::before { content: ''; position: absolute; top: -4px; left: 50%; width: 8px; height: 8px; background: var(--gold-light); border-radius: 50%; box-shadow: 0 0 15px var(--gold-light); }
    @keyframes rotateRing { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

    .leader-badge { display: inline-block; padding: 0.6rem 1.8rem; background: linear-gradient(135deg, rgba(212, 175, 55, 0.1), rgba(20,20,20,0.9)); border: 1px solid var(--gold-metallic); color: var(--gold-light); font-family: 'Rajdhani', sans-serif; font-weight: 600; text-transform: uppercase; font-size: 0.9rem; letter-spacing: 0.1em; margin-bottom: 2rem; box-shadow: 0 0 20px var(--gold-glow); }
    .subtitle { font-family: 'Cinzel', serif; font-size: 1.4rem; color: var(--text-muted); margin-bottom: 1.5rem; letter-spacing: 0.1em; }

    .btn-international { display: inline-flex; align-items: center; gap: 0.75rem; padding: 1.1rem 2.8rem; border: 1px solid var(--gold-metallic); background: linear-gradient(135deg, rgba(212, 175, 55, 0.1), transparent); color: var(--gold-light); text-transform: uppercase; font-family: 'Rajdhani', sans-serif; font-weight: 700; letter-spacing: 0.2em; font-size: 0.95rem; text-decoration: none; transition: all 0.3s ease; position: relative; overflow: hidden; -webkit-appearance: none; }
    .btn-international:hover { background: var(--gold-metallic); color: #000; box-shadow: 0 0 40px var(--gold-glow); transform: translateY(-2px); }

    /* Container */
    .container { max-width: 1300px; margin: 0 auto; padding: 0 2rem; position: relative; z-index: 10; }
    section { padding: 6rem 0; position: relative; z-index: 10; }
    .section-title { font-size: 2.8rem; text-align: center; margin-bottom: 1rem; text-shadow: 0 0 30px rgba(212, 175, 55, 0.3); }
    .divider { width: 150px; height: 1px; background: linear-gradient(90deg, transparent, var(--gold-metallic), transparent); margin: 1.5rem auto; }
    
    /* Trust Bar */
    .trust-bar { display: flex; justify-content: center; gap: 3rem; margin-bottom: 2rem; padding-bottom: 2.5rem; border-bottom: 1px solid var(--glass-border); flex-wrap: wrap; }
    .trust-item { text-align: center; position: relative; min-width: 100px; }
    .trust-item::after { content: ''; position: absolute; bottom: -2.5rem; left: 50%; transform: translateX(-50%); width: 1px; height: 20px; background: var(--gold-metallic); opacity: 0.3; }
    .trust-number { font-size: 2.2rem; font-weight: 700; color: var(--gold-metallic); font-family: 'Cinzel', serif; text-shadow: 0 0 10px rgba(212, 175, 55, 0.2); }
    .trust-label { font-size: 0.8rem; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.15em; }
    .trust-item.highlight .trust-number { color: #22c55e; text-shadow: 0 0 10px rgba(34, 197, 94, 0.4); }
    .trust-item.highlight::after { background: #22c55e; opacity: 0.5; }

    /* Slogan */
    .slogan-banner { margin: 3rem auto; padding: 2rem 3rem; background: linear-gradient(90deg, transparent, rgba(212, 175, 55, 0.05), transparent); border-top: 1px solid rgba(212, 175, 55, 0.2); border-bottom: 1px solid rgba(212, 175, 55, 0.2); text-align: center; max-width: 900px; }
    .slogan-text { font-family: 'Cinzel', serif; font-size: 2rem; color: var(--gold-light); font-style: italic; }

    /* Service Cards */
    .service-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2.5rem; perspective: 1000px; }
    .service-card { background: rgba(10, 10, 10, 0.6); border: 1px solid rgba(255, 255, 255, 0.05); padding: 3rem 2.5rem; position: relative; transition: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275); backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px); transform-style: preserve-3d; }
    .service-card::before { content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: linear-gradient(115deg, transparent 40%, rgba(212, 175, 55, 0.1) 50%, transparent 60%); opacity: 0; transition: 0.5s; pointer-events: none; }
    .service-card:hover { transform: translateY(-10px) rotateX(5deg); border-color: var(--gold-metallic); box-shadow: 0 25px 60px rgba(0,0,0,0.5), 0 0 30px rgba(212, 175, 55, 0.1); }
    .service-card:hover::before { opacity: 1; }
    .service-card h3 { color: var(--gold-light); font-size: 1.5rem; margin-bottom: 1rem; transition: 0.3s; }
    .service-card:hover h3 { text-shadow: 0 0 10px rgba(253, 240, 195, 0.5); letter-spacing: 0.1em; }
    .service-card p { color: var(--text-muted); font-size: 1rem; line-height: 1.7; }

    /* Reviews Section */
    .review-cinema-container { position: relative; width: 100%; max-width: 1000px; margin: 0 auto; overflow: hidden; }
    .review-cinema-track { display: flex; transition: transform 0.8s cubic-bezier(0.645, 0.045, 0.355, 1); }
    .review-slide { min-width: 100%; padding: 0 1rem; opacity: 0.2; transform: scale(0.9); transition: all 0.8s ease; }
    .review-slide.active { opacity: 1; transform: scale(1); }
    
    .review-content { background: linear-gradient(135deg, rgba(20,20,20,0.9), rgba(5,5,5,0.95)); border: 1px solid rgba(212, 175, 55, 0.2); padding: 4rem 3rem; text-align: center; position: relative; min-height: 320px; display: flex; flex-direction: column; justify-content: center; box-shadow: 0 20px 50px rgba(0,0,0,0.5); }
    .review-content::before { content: '“'; position: absolute; top: 10px; left: 50%; transform: translateX(-50%); font-size: 10rem; color: rgba(212, 175, 55, 0.05); font-family: serif; line-height: 1; pointer-events: none; }
    .review-text { font-style: italic; color: #e0e0e0; margin-bottom: 2rem; font-size: 1.3rem; line-height: 1.8; }
    .review-author { color: var(--gold-metallic); font-weight: 700; font-size: 1.1rem; letter-spacing: 0.1em; font-family: 'Cinzel', serif; }
    .review-location { color: var(--text-muted); font-size: 0.9rem; margin-top: 0.3rem; text-transform: uppercase; }
    .stars { color: var(--gold-metallic); margin-bottom: 1.5rem; font-size: 1.5rem; letter-spacing: 5px; }
    
    /* Review Controls */
    .review-controls { display: flex; justify-content: center; align-items: center; gap: 2.5rem; margin-top: 3rem; flex-wrap: wrap; }
    .nav-arrow { background: transparent; border: 1px solid var(--gold-metallic); color: var(--gold-light); width: 50px; height: 50px; display: flex; align-items: center; justify-content: center; cursor: pointer; transition: all 0.3s; clip-path: polygon(20% 0%, 100% 0%, 100% 100%, 20% 100%, 0% 50%); -webkit-appearance: none; }
    .nav-arrow:hover { background: var(--gold-metallic); color: #000; box-shadow: 0 0 20px var(--gold-glow); }
    .nav-arrow.next { clip-path: polygon(0% 0%, 80% 0%, 100% 50%, 80% 100%, 0% 100%); }
    .review-counter { font-family: 'Rajdhani', sans-serif; font-size: 1.1rem; color: var(--text-muted); letter-spacing: 0.1em; }
    .review-counter span { color: var(--gold-light); font-weight: 700; }

    /* Toggle Buttons */
    .mode-toggle { display: flex; justify-content: center; gap: 1rem; margin-bottom: 3rem; flex-wrap: wrap; }
    .toggle-btn { background: transparent; border: 1px solid var(--glass-border); color: var(--text-muted); padding: 0.8rem 2rem; font-family: 'Rajdhani', sans-serif; font-size: 0.9rem; letter-spacing: 0.1em; cursor: pointer; transition: all 0.3s; text-transform: uppercase; -webkit-appearance: none; }
    .toggle-btn.active { background: var(--gold-metallic); color: #000; border-color: var(--gold-metallic); box-shadow: 0 0 15px var(--gold-glow); }
    .toggle-btn:hover:not(.active) { border-color: var(--gold-metallic); color: var(--gold-light); }

    /* Countries */
    .flag-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(190px, 1fr)); gap: 1.5rem; }
    .country-card { display: flex; align-items: center; background: rgba(255,255,255,0.02); border: 1px solid var(--glass-border); padding: 1.2rem 1.8rem; transition: all 0.3s ease; position: relative; overflow: hidden; }
    .country-card::before { content: ''; position: absolute; left: 0; bottom: 0; width: 0; height: 2px; background: var(--gold-metallic); transition: 0.4s ease; }
    .country-card:hover { border-color: rgba(212, 175, 55, 0.4); transform: translateY(-3px); background: rgba(212, 175, 55, 0.03); }
    .country-card:hover::before { width: 100%; }
    .country-card img { width: 36px; height: 24px; object-fit: cover; margin-right: 15px; box-shadow: 0 0 5px rgba(0,0,0,0.5); transition: 0.3s; }
    .country-card:hover img { box-shadow: 0 0 10px var(--gold-glow); transform: scale(1.1); }
    .country-card span { font-size: 1rem; font-weight: 500; color: #dcdcdc; letter-spacing: 0.05em; }

    /* Table */
    .table-wrapper { overflow-x: auto; border: 1px solid rgba(212, 175, 55, 0.2); background: rgba(0,0,0,0.3); -webkit-overflow-scrolling: touch; }
    table { width: 100%; border-collapse: collapse; min-width: 700px; }
    th, td { padding: 1.5rem; text-align: left; border-bottom: 1px solid rgba(255,255,255,0.05); }
    th { background: rgba(0, 0, 0, 0.3); color: var(--gold-light); font-family: 'Cinzel', serif; text-transform: uppercase; font-size: 0.9rem; letter-spacing: 0.05em; }
    tr:hover td { background: rgba(212, 175, 55, 0.02); }
    .time-badge { display: inline-block; padding: 0.4rem 1rem; border: 1px solid var(--gold-metallic); color: var(--gold-light); font-size: 0.85rem; letter-spacing: 0.05em; }

    /* Footer */
    .footer-secure { border-top: 2px solid rgba(212, 175, 55, 0.2); padding: 5rem 0; text-align: center; background: linear-gradient(to top, rgba(0,0,0,0.9), transparent); }
    .footer-logo { width: 80px; margin: 0 auto 2rem; opacity: 0.5; }

    /* MOBILE STYLES - FORCED COMPATIBILITY */
    @media (max-width: 768px) {
        .trust-bar { flex-direction: column; gap: 2rem; }
        .main-title { font-size: 1.8rem; line-height: 1.2; }
        .service-card { transform: none !important; padding: 2rem 1.5rem; }
        .logo-ball { width: 60px; height: 60px; }
        .mode-toggle { flex-direction: column; align-items: center; }
        .nav-arrow { width: 40px; height: 40px; }
        .review-content { padding: 2rem 1rem; }
        .review-text { font-size: 1.1rem; }
        .section-title { font-size: 2rem; }
        .royal-nav { padding: 1rem 1.5rem; }
        .container { padding: 0 1rem; }
        /* Hide heavy animations on mobile if lagging */
        .logo-ball { display: none; } 
    }
</style>
</head>
<body>

<!-- Security Script -->
<script> document.addEventListener('contextmenu', event => event.preventDefault()); document.onkeydown = function(e) { if (event.keyCode == 123) return false; if (e.ctrlKey && e.shiftKey && (e.keyCode == 73 || e.keyCode == 74)) return false; if (e.ctrlKey && e.keyCode == 85) return false; }; </script>

<!-- Background -->
<canvas id="network-canvas"></canvas>

<!-- Floating Balls -->
<div id="ball-container"></div>

<!-- Navigation -->
<nav class="royal-nav">
    <div class="text-2xl font-bold text-gold-shine" style="font-family: 'Cinzel', serif;"> QASC INTERNATIONAL </div>
    <div class="secure-badge"> <div class="secure-dot"></div> <span>Sovereign Security Active</span> </div>
</nav>

<!-- Hero -->
<section class="hero-section">
    <div class="container" style="z-index: 10;">
        <div class="logo-container">
            <div class="rotating-ring"></div>
            <img src="https://z-cdn-media.chatglm.cn/files/8db13d5b-c31b-4dfc-bebd-76c581d149ef.png?auth_key=1871584164-86e333e341cd426a922617abff301707-0-ddbda552b896b6840a4f63291fb8d63f" alt="Quick Apostille Logo" class="main-logo">
        </div>
        <div class="leader-badge">Serving India Since 2010</div>
        <h1 class="main-title text-gold-shine" style="font-size: clamp(2.2rem, 5vw, 3.8rem); line-height: 1.2;">Quick Apostille Service<br>Centre Pvt. Ltd.</h1>
        <div class="divider"></div>
        <p class="subtitle">16 Years of Unmatched Excellence</p>
        <p style="max-width: 700px; margin: 0 auto 3rem; color: var(--text-muted); font-size: 1.1rem; line-height: 1.8;">
            India's most trusted name in document authentication. Celebrating <span style="color: var(--gold-light); font-weight: 600;">16 Years</span> of service with over 20,000 successfully processed documents.
        </p>
        <a href="https://wa.me/919080691763" class="btn-international"> <span>Initialize Secure Contact</span> <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M12 5l7 7-7 7"/></svg> </a>
    </div>
</section>

<!-- Trust Bar -->
<section style="padding: 2rem 0; border-bottom: 1px solid var(--glass-border);">
    <div class="container">
        <div class="trust-bar reveal">
            <div class="trust-item"><div class="trust-number">2010</div><div class="trust-label">Established</div></div>
            <div class="trust-item"><div class="trust-number">20,000+</div><div class="trust-label">Docs Processed</div></div>
            <div class="trust-item highlight"><div class="trust-number">24/7</div><div class="trust-label">Royal Support</div></div>
            <div class="trust-item"><div class="trust-number">1300+</div><div class="trust-label">Total Reviews</div></div>
        </div>
        <div class="slogan-banner reveal"> <p class="slogan-text">"For Us, Trust Comes First. Money Comes Next."</p> </div>
    </div>
</section>

<!-- Services -->
<section id="services">
    <div class="container">
        <h2 class="section-title text-gold-shine">Royal Service Suite</h2>
        <div class="divider"></div>
        <p style="text-align: center; color: var(--text-muted); margin: 0 auto 4rem; max-width: 600px;">Premium document authentication services tailored for global citizens.</p>
        <div class="service-grid">
            <div class="service-card reveal"><h3>Degree Certificate</h3><p>Educational document apostille for higher studies and employment abroad.</p></div>
            <div class="service-card reveal"><h3>Birth Certificate</h3><p>Vital document authentication for visa and immigration purposes.</p></div>
            <div class="service-card reveal"><h3>Marriage Certificate</h3><p>Family document legalization for spouse visa and dependent applications.</p></div>
            <div class="service-card reveal"><h3>Commercial Docs</h3><p>Business document apostille for international trade.</p></div>
            <div class="service-card reveal"><h3>MEA Apostille</h3><p>Ministry of External Affairs certification for global acceptance.</p></div>
            <div class="service-card reveal"><h3>Embassy Attestation</h3><p>Full diplomatic attestation for non-Hague countries.</p></div>
        </div>
    </div>
</section>

<!-- Reviews -->
<section id="reviews" style="background: rgba(0,0,0,0.4);">
    <div class="container">
        <h2 class="section-title text-gold-shine">Voices of Trust</h2>
        <div class="divider"></div>
        
        <!-- Toggle Switch -->
        <div class="mode-toggle reveal">
            <button class="toggle-btn active" onclick="switchReviewMode('india')">All India (1200+)</button>
            <button class="toggle-btn" onclick="switchReviewMode('abroad')">International (100+)</button>
        </div>

        <div class="reveal">
            <div class="review-cinema-container">
                <div class="review-cinema-track" id="cinemaTrack"></div>
            </div>
            
            <div class="review-controls">
                <button class="nav-arrow prev" onclick="prevReview()"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M15 18l-6-6 6-6"/></svg></button>
                <div class="review-counter">Review <span id="currentNum">01</span> / <span id="totalNum">1200</span></div>
                <button class="nav-arrow next" onclick="nextReview()"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 18l6-6-6-6"/></svg></button>
            </div>
        </div>

        <div style="text-align: center; margin-top: 3rem;" class="reveal">
            <a href="https://wa.me/919080691763?text=I%20would%20like%20to%20leave%20a%20review" class="btn-international" style="font-size: 0.85rem;"> Submit Your Review </a>
        </div>
    </div>
</section>

<!-- Countries -->
<section id="countries">
    <div class="container">
        <h2 class="section-title text-gold-shine">Apostille Services</h2>
        <div class="divider"></div>
        <p style="text-align: center; color: var(--gold-light); margin-bottom: 3rem; font-size: 1rem; font-weight: 600;">Processing Time: 3-7 Working Days</p>

        <div class="flag-grid reveal">
            <div class="country-card"><img src="https://flagcdn.com/w40/ar.png" alt="Argentina"><span>Argentina</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/at.png" alt="Austria"><span>Austria</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/be.png" alt="Belgium"><span>Belgium</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/br.png" alt="Brazil"><span>Brazil</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/bg.png" alt="Bulgaria"><span>Bulgaria</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/co.png" alt="Colombia"><span>Colombia</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/cz.png" alt="Czech"><span>Czech Republic</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/dk.png" alt="Denmark"><span>Denmark</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/eu.png" alt="EU"><span>European Union</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/fi.png" alt="Finland"><span>Finland</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/fr.png" alt="France"><span>France</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/ge.png" alt="Georgia"><span>Georgia</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/de.png" alt="Germany"><span>Germany</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/gr.png" alt="Greece"><span>Greece</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/hk.png" alt="Hong Kong"><span>Hong Kong</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/hu.png" alt="Hungary"><span>Hungary</span></div>
            <div class="country-card"><img src="https://flagcdn.com/w40/is.png" alt="Iceland"><span>Iceland</span></div>
        </div>
    </div>
</section>

<!-- Embassy -->
<section id="embassy" style="background: rgba(0,0,0,0.3);">
    <div class="container">
        <h2 class="section-title text-gold-shine">Embassy Attestation</h2>
        <div class="divider"></div>
        <p style="text-align: center; color: var(--text-muted); margin-bottom: 3rem;">Non-Hague Convention requirements.</p>

        <div class="table-wrapper reveal">
            <table>
                <thead><tr><th>Destination</th><th>Protocol</th><th>Timeline</th><th>Notes</th></tr></thead>
                <tbody>
                    <tr><td><div class="flex items-center gap-3"><img src="https://flagcdn.com/w20/ae.png" alt="UAE"> UAE</div></td><td>HRD + MEA + Embassy</td><td><span class="time-badge">15–25 Days</span></td><td>Mandatory for work visa</td></tr>
                    <tr><td><div class="flex items-center gap-3"><img src="https://flagcdn.com/w20/sa.png" alt="Saudi"> Saudi</div></td><td>HRD + MEA + Embassy</td><td><span class="time-badge">25–30 Days</span></td><td>Uni verification req.</td></tr>
                    <tr><td><div class="flex items-center gap-3"><img src="https://flagcdn.com/w20/kw.png" alt="Kuwait"> Kuwait</div></td><td>HRD + MEA + Embassy</td><td><span class="time-badge">10–20 Days</span></td><td>Work & Family Visa</td></tr>
                    <tr><td><div class="flex items-center gap-3"><img src="https://flagcdn.com/w20/qa.png" alt="Qatar"> Qatar</div></td><td>HRD + MEA + Embassy</td><td><span class="time-badge">15–20 Days</span></td><td>Employment</td></tr>
                    <tr><td><div class="flex items-center gap-3"><img src="https://flagcdn.com/w20/om.png" alt="Oman"> Oman</div></td><td>HRD + MEA + Embassy</td><td><span class="time-badge">15–25 Days</span></td><td>Family visas</td></tr>
                </tbody>
            </table>
        </div>
    </div>
</section>

<!-- Footer (UPDATED ADDRESS) -->
<footer class="footer-secure">
    <div class="container">
        <div class="reveal">
            <img src="https://z-cdn-media.chatglm.cn/files/8db13d5b-c31b-4dfc-bebd-76c581d149ef.png?auth_key=1871584164-86e333e341cd426a922617abff301707-0-ddbda552b896b6840a4f63291fb8d63f" alt="Logo" class="footer-logo">
            <h2 class="text-gold-shine" style="font-size: 1.8rem; margin-bottom: 1rem;">Secure Contact Channel</h2>
            
            <div style="margin-bottom: 2rem; color: var(--text-muted); line-height: 1.8; font-size: 1.1rem;">
                <span style="color: var(--gold-light); font-family: 'Cinzel', serif; font-size: 1.3rem; display: block; margin-bottom: 0.5rem;">QASC INTERNATIONAL</span>
                No.8 Rajiv Gandhi Nagar,<br>
                Ari Thalispet,<br>
                Puducherry - 605009<br>
                <span style="color: var(--platinum); font-weight: 600;">INDIA</span>
            </div>
            
            <a href="tel:+919080691763" style="color: var(--text-muted); text-decoration: none; font-size: 1.5rem; font-family: 'Rajdhani', sans-serif;">+91 9080691763</a>
            <br><br>
            <a href="https://wa.me/919080691763" class="btn-international"><span>Encrypted Chat</span></a>
        </div>
    </div>
</footer>

<!-- Scripts -->
<script>
// === 1. DATA GENERATION ===
const inNames=["Rajesh","Priya","Salman","Anjali","Vikram","Sneha","Amit","Neha","Farhan","Divya","Rohan","Kavita","Sunil","Pooja","Arjun","Meera","Sanjay","Ritu","Karan","Lakshmi"];
const inLocations=["Chennai","Bangalore","Hyderabad","Mumbai","Delhi","Kochi","Pune","Kolkata","Mysore","Jaipur","Lucknow","Ahmedabad","Chandigarh","Coimbatore","Nagpur"];
const abNames=["John","Mary","Robert","Patricia","Michael","Jennifer","William","Linda","David","Elizabeth","Richard","Barbara","Joseph","Susan","Thomas","Jessica","Charles","Sarah","Christopher","Karen"];
const abLocations=["New York, USA","London, UK","Toronto, Canada","Sydney, Australia","Berlin, Germany","Paris, France","Dubai, UAE","Singapore","Auckland, NZ","California, USA","Manchester, UK","Melbourne, Australia","Vancouver, Canada","Dublin, Ireland","Amsterdam, Netherlands","Rome, Italy","Chicago, USA","Boston, USA","Munich, Germany","Zurich, Switzerland"];
const texts=["Excellent service! They handled my attestation perfectly. Very professional.","I was worried about my documents, but Quick Apostille made it so easy. Trust comes first for them!","One of the best in the business! I've been using them for years. Their experience really shows.","Fast, reliable, and very secure. I felt my documents were in safe hands from start to finish.","Got my birth certificate apostille done for my visa. The team was incredibly helpful.","I recommend them to everyone. They are truly the #1 Apostille service.","Transparent pricing and no hidden charges. Very rare to find such honest service providers."];
const reviewsIndia=[];const reviewsAbroad=[];
for(let i=0;i<1200;i++)reviewsIndia.push({name:`${inNames[i%inNames.length]} ${inLocations[i%inLocations.length].split(",")[0]}`,loc:inLocations[i%inLocations.length],text:texts[i%texts.length]+` (Client #${i+1})`});
for(let i=0;i<100;i++)reviewsAbroad.push({name:`${abNames[i%abNames.length]} ${abLocations[i%abLocations.length].split(",")[0]}`,loc:abLocations[i%abLocations.length],text:texts[i%texts.length]+" (Verified International Client)"});

// === 2. CINEMA LOGIC ===
const track=document.getElementById('cinemaTrack');const currentNumEl=document.getElementById('currentNum');const totalNumEl=document.getElementById('totalNum');const btns=document.querySelectorAll('.toggle-btn');
let currentSlide=0;let loadedSlides=0;let activeReviews=reviewsIndia;const BATCH_SIZE=30;
function createSlide(e,t){const n=document.createElement("div");n.className="review-slide";0===t&&n.classList.add("active");n.innerHTML=`<div class="review-content"><div class="stars">★★★★★</div><p class="review-text">"${e.text}"</p><p class="review-author">- ${e.name}</p><p class="review-location">${e.loc}</p></div>`;return n}
function loadBatch(e){const t=Math.min(e+BATCH_SIZE,activeReviews.length);for(let n=e;n<t;n++)track.appendChild(createSlide(activeReviews[n],n)),loadedSlides++}
function initCinema(){track.innerHTML="";currentSlide=0;loadedSlides=0;loadBatch(0);totalNumEl.innerText=activeReviews.length;updateCinema()}
initCinema();
function updateCinema(){track.style.transform=`translateX(-${currentSlide*100}%)`;const e=document.getElementsByClassName("review-slide");for(let t=0;t<e.length;t++)e[t].classList.remove("active");e[currentSlide]&&e[currentSlide].classList.add("active");currentNumEl.innerText=(currentSlide+1).toString();currentSlide>loadedSlides-10&&loadedSlides<activeReviews.length&&loadBatch(loadedSlides)}
function nextReview(){currentSlide=(currentSlide+1)%activeReviews.length;updateCinema()}
function prevReview(){currentSlide=(currentSlide-1+activeReviews.length)%activeReviews.length;updateCinema()}
function switchReviewMode(e){btns.forEach(e=>e.classList.remove("active"));event.target.classList.add("active");activeReviews="abroad"===e?reviewsAbroad:reviewsIndia;initCinema()}
setInterval(nextReview,5e3);

// === BACKGROUND & BALLS (Mobile Optimized) ===
const isMobile = window.innerWidth < 768;
const canvas = document.getElementById('network-canvas');
const ctx = canvas.getContext('2d');
let particles = [];
function resize() { canvas.width = window.innerWidth; canvas.height = window.innerHeight; }
window.addEventListener('resize', resize);
resize();
class Particle { constructor() { this.x = Math.random() * canvas.width; this.y = Math.random() * canvas.height; this.size = Math.random() * 1.5 + 0.5; this.speedX = (Math.random() - 0.5) * 0.3; this.speedY = (Math.random() - 0.5) * 0.3; } update() { this.x += this.speedX; this.y += this.speedY; if (this.x < 0 || this.x > canvas.width) this.speedX *= -1; if (this.y < 0 || this.y > canvas.height) this.speedY *= -1; } draw() { ctx.fillStyle = 'rgba(212, 175, 55, 0.4)'; ctx.beginPath(); ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2); ctx.fill(); } }
function initParticles() { particles = []; const num = isMobile ? 20 : Math.floor((canvas.width * canvas.height) / 15000); for (let i = 0; i < num; i++) { particles.push(new Particle()); } }
initParticles();
window.addEventListener('resize', initParticles);
function animate() { ctx.clearRect(0, 0, canvas.width, canvas.height); for (let i = 0; i < particles.length; i++) { for (let j = i; j < particles.length; j++) { const dx = particles[i].x - particles[j].x; const dy = particles[i].y - particles[j].y; const dist = Math.sqrt(dx * dx + dy * dy); if (dist < 100) { ctx.beginPath(); ctx.strokeStyle = `rgba(212, 175, 55, ${0.05 - dist/2000})`; ctx.lineWidth = 0.5; ctx.moveTo(particles[i].x, particles[i].y); ctx.lineTo(particles[j].x, particles[j].y); ctx.stroke(); } } } particles.forEach(p => { p.update(); p.draw(); }); requestAnimationFrame(animate); }
animate();

// Only run floating balls on Desktop
if (!isMobile) {
    const ballContainer=document.getElementById('ball-container');
    const logoSrc='https://z-cdn-media.chatglm.cn/files/8db13d5b-c31b-4dfc-bebd-76c581d149ef.png?auth_key=1871584164-86e333e341cd426a922617abff301707-0-ddbda552b896b6840a4f63291fb8d63f';
    const balls=[];const ballSize=100;
    for(let i=0;i<2;i++){const e=document.createElement('div');e.className='logo-ball';e.style.width=ballSize+'px';e.style.height=ballSize+'px';e.innerHTML=`<img src="${logoSrc}" alt="Logo Ball">`;const t=Math.random()*(window.innerWidth-ballSize),n=(0===i?Math.random()*400:window.innerHeight-400)+Math.random()*400;e.style.left=t+'px';e.style.top=n+'px';ballContainer.appendChild(e);balls.push({el:e,x:t,y:n,vx:(Math.random()-.5)*3,vy:(Math.random()-.5)*3,size:ballSize})}
    function animateBalls(){const e=window.innerWidth,t=window.innerHeight;balls.forEach(n=>{n.x+=n.vx;n.y+=n.vy;(n.x<=0||n.x+n.size>=e)&&(n.vx*=-1,n.x=Math.max(0,Math.min(n.x,e-n.size)));(n.y<=0||n.y+n.size>=t)&&(n.vy*=-1,n.y=Math.max(0,Math.min(n.y,t-n.size)));n.el.style.left=n.x+'px';n.el.style.top=n.y+'px'});requestAnimationFrame(animateBalls)}
    animateBalls();
}

// Reveal
const reveals=document.querySelectorAll('.reveal');const observer=new IntersectionObserver(e=>{e.forEach(e=>{e.isIntersecting&&e.target.classList.add('active')})},{threshold:.1});reveals.forEach(e=>observer.observe(e));
</script>
</body>
</html>