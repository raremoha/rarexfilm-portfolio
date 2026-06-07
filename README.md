<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mo.Visual — Filmmaker & AI Content Strategist</title>
<meta name="description" content="Professional short-form video for brands that want real reach on Instagram and TikTok. Based in Algeria.">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Syne:wght@400;500;700;800&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#0a0a08;
  --surface:#111110;
  --surface2:#1a1a17;
  --border:#2a2a26;
  --gold:#c9a84c;
  --gold2:#e8c96a;
  --gold-dim:#7a6030;
  --white:#f0ede6;
  --muted:#8a8880;
  --green:#2a4a35;
  --green2:#3d6b4f;
}
html{scroll-behavior:smooth}
body{
  background:var(--bg);
  color:var(--white);
  font-family:'Syne',sans-serif;
  min-height:100vh;
  overflow-x:hidden;
}
body::before{
  content:'';
  position:fixed;inset:0;
  background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='1'/%3E%3C/svg%3E");
  opacity:.025;
  pointer-events:none;
  z-index:999;
}

/* NAV */
nav{
  position:sticky;top:0;z-index:100;
  display:flex;justify-content:space-between;align-items:center;
  padding:18px 40px;
  background:rgba(10,10,8,.85);
  backdrop-filter:blur(12px);
  border-bottom:1px solid var(--border);
}
.nav-logo{font-family:'Playfair Display',serif;font-size:18px;letter-spacing:.02em;color:var(--white)}
.nav-logo span{color:var(--gold)}
.nav-links{display:flex;gap:28px;list-style:none}
.nav-links a{font-size:12px;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);text-decoration:none;transition:color .2s;font-weight:500}
.nav-links a:hover{color:var(--gold)}
.nav-cta{font-size:11px;letter-spacing:.1em;text-transform:uppercase;font-weight:700;padding:8px 20px;border-radius:4px;background:var(--gold);color:var(--bg);border:none;cursor:pointer;transition:background .2s;text-decoration:none}
.nav-cta:hover{background:var(--gold2)}

/* HERO */
.hero{min-height:88vh;display:flex;flex-direction:column;justify-content:flex-end;padding:60px 40px 56px;position:relative;overflow:hidden}
.hero-bg{
  position:absolute;inset:0;
  background:
    radial-gradient(ellipse 60% 50% at 80% 30%, rgba(201,168,76,.08) 0%, transparent 70%),
    radial-gradient(ellipse 40% 60% at 10% 80%, rgba(42,74,53,.2) 0%, transparent 60%),
    var(--bg);
}
.hero-line{position:absolute;top:0;right:120px;width:1px;height:100%;background:linear-gradient(to bottom, transparent, var(--border) 20%, var(--border) 80%, transparent)}
.hero-num{position:absolute;top:40px;right:40px;font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--muted)}
.hero-tag{font-size:11px;letter-spacing:.22em;text-transform:uppercase;color:var(--gold);font-weight:700;margin-bottom:20px;position:relative;animation:fadeUp .6s ease both}
.hero h1{font-family:'Playfair Display',serif;font-size:clamp(36px,7vw,72px);line-height:1.02;max-width:680px;position:relative;animation:fadeUp .6s .1s ease both}
.hero h1 em{font-style:italic;color:var(--gold)}
.hero-desc{margin-top:24px;font-size:14px;line-height:1.75;color:var(--muted);max-width:460px;position:relative;animation:fadeUp .6s .2s ease both}
.hero-actions{display:flex;gap:14px;margin-top:36px;flex-wrap:wrap;animation:fadeUp .6s .3s ease both;position:relative}
.btn-primary{background:var(--gold);color:var(--bg);font-size:12px;letter-spacing:.12em;text-transform:uppercase;font-weight:700;padding:13px 28px;border-radius:4px;border:none;cursor:pointer;transition:background .2s,transform .15s;text-decoration:none;display:inline-block}
.btn-primary:hover{background:var(--gold2);transform:translateY(-1px)}
.btn-ghost{background:transparent;color:var(--muted);font-size:12px;letter-spacing:.12em;text-transform:uppercase;font-weight:500;padding:13px 28px;border-radius:4px;border:1px solid var(--border);cursor:pointer;transition:border-color .2s,color .2s,transform .15s;text-decoration:none;display:inline-block}
.btn-ghost:hover{border-color:var(--gold-dim);color:var(--white);transform:translateY(-1px)}

/* STATS */
.stats{display:flex;gap:0;border-top:1px solid var(--border);border-bottom:1px solid var(--border)}
.stat{flex:1;padding:28px 40px;border-right:1px solid var(--border)}
.stat:last-child{border-right:none}
.stat-num{font-family:'Playfair Display',serif;font-size:36px;color:var(--gold);line-height:1}
.stat-label{font-size:11px;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);margin-top:6px;font-weight:500}

/* WORK */
.work{padding:72px 40px}
.section-header{display:flex;justify-content:space-between;align-items:flex-end;margin-bottom:40px}
.section-title{font-family:'Playfair Display',serif;font-size:32px}
.section-title em{font-style:italic;color:var(--gold)}
.section-sub{font-size:11px;letter-spacing:.18em;text-transform:uppercase;color:var(--muted);margin-bottom:8px;font-weight:500}
.see-all{font-size:11px;letter-spacing:.14em;text-transform:uppercase;color:var(--gold);text-decoration:none;font-weight:700;transition:color .2s}
.see-all:hover{color:var(--gold2)}

/* REEL GRID */
.reel-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
.reel-card{position:relative;border-radius:10px;overflow:hidden;background:var(--surface);cursor:pointer;transition:transform .25s,box-shadow .25s;border:1px solid var(--border)}
.reel-card:hover{transform:translateY(-4px);box-shadow:0 20px 60px rgba(0,0,0,.5)}
.reel-card.tall{grid-row:span 2}
.reel-thumb{width:100%;aspect-ratio:9/16;display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden}
.reel-play{position:absolute;width:48px;height:48px;border-radius:50%;background:rgba(255,255,255,.12);border:1.5px solid rgba(255,255,255,.3);display:flex;align-items:center;justify-content:center;backdrop-filter:blur(8px);transition:background .2s,transform .2s;z-index:2}
.reel-card:hover .reel-play{background:rgba(201,168,76,.25);border-color:var(--gold);transform:scale(1.1)}
.play-icon{width:0;height:0;border-top:8px solid transparent;border-bottom:8px solid transparent;border-left:14px solid #fff;margin-left:3px}
.reel-overlay{position:absolute;bottom:0;left:0;right:0;padding:20px 16px 14px;background:linear-gradient(to top, rgba(0,0,0,.85) 0%, transparent 100%)}
.reel-cat{font-size:9px;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);font-weight:700;margin-bottom:4px}
.reel-title{font-size:13px;font-weight:600;color:#fff;line-height:1.3}
.reel-views{font-size:10px;color:rgba(255,255,255,.5);margin-top:4px}
.reel-badge{position:absolute;top:12px;right:12px;font-size:9px;letter-spacing:.12em;text-transform:uppercase;font-weight:700;padding:4px 9px;border-radius:20px;background:var(--gold);color:var(--bg);z-index:2}
.g1{background:linear-gradient(135deg,#1a2a20 0%,#0f1a14 100%)}
.g2{background:linear-gradient(135deg,#1e1a2e 0%,#110f1e 100%)}
.g3{background:linear-gradient(135deg,#2a1a0f 0%,#1a100a 100%)}
.g4{background:linear-gradient(135deg,#1a1e2a 0%,#0f1218 100%)}
.g5{background:linear-gradient(135deg,#2a1f14 0%,#180f08 100%)}
.g6{background:linear-gradient(135deg,#14221a 0%,#0a1610 100%)}

/* SERVICES */
.services{padding:72px 40px;border-top:1px solid var(--border);background:var(--surface)}
.service-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:2px;margin-top:40px;border:1px solid var(--border);border-radius:10px;overflow:hidden}
.service-item{padding:32px 28px;background:var(--bg);transition:background .2s;border-right:1px solid var(--border)}
.service-item:last-child{border-right:none}
.service-item:hover{background:var(--surface2)}
.service-icon{font-size:24px;margin-bottom:16px}
.service-name{font-size:14px;font-weight:700;margin-bottom:8px;letter-spacing:.02em}
.service-desc{font-size:12px;color:var(--muted);line-height:1.7}
.service-price{margin-top:16px;font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:var(--gold);font-weight:700}

/* ABOUT */
.about{padding:72px 40px;display:grid;grid-template-columns:1fr 1fr;gap:80px;align-items:center}
.about-visual{position:relative;height:400px;border-radius:12px;overflow:hidden;border:1px solid var(--border)}
.about-bg{width:100%;height:100%;background:linear-gradient(160deg,#1a2a20 0%,#0a0f0c 60%,#1a1208 100%);display:flex;align-items:center;justify-content:center}
.about-monogram{font-family:'Playfair Display',serif;font-size:120px;font-style:italic;color:rgba(201,168,76,.12);line-height:1;user-select:none}
.about-bar{position:absolute;bottom:0;left:0;right:0;padding:20px 24px;background:rgba(0,0,0,.6);backdrop-filter:blur(8px);border-top:1px solid var(--border);display:flex;justify-content:space-between;align-items:center}
.about-bar-label{font-size:11px;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);font-weight:500}
.about-bar-val{font-size:11px;font-weight:700;color:var(--gold)}
.about-tag{position:absolute;top:20px;left:20px;font-size:9px;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);font-weight:700;padding:5px 12px;border-radius:20px;border:1px solid var(--gold-dim);background:rgba(201,168,76,.08)}
.about h2{font-family:'Playfair Display',serif;font-size:32px;line-height:1.15;margin-bottom:20px}
.about h2 em{font-style:italic;color:var(--gold)}
.about-body{font-size:14px;color:var(--muted);line-height:1.85}
.about-body p+p{margin-top:14px}
.skills-row{display:flex;flex-wrap:wrap;gap:8px;margin-top:24px}
.skill-tag{font-size:10px;letter-spacing:.1em;text-transform:uppercase;font-weight:600;padding:6px 14px;border-radius:20px;border:1px solid var(--border);color:var(--muted);transition:border-color .2s,color .2s;cursor:default}
.skill-tag:hover{border-color:var(--gold-dim);color:var(--gold)}

/* CONTACT */
.contact{padding:72px 40px;border-top:1px solid var(--border);background:linear-gradient(160deg,var(--green) 0%,var(--bg) 60%);text-align:center;position:relative;overflow:hidden}
.contact::after{content:'';position:absolute;top:-100px;left:50%;transform:translateX(-50%);width:600px;height:400px;border-radius:50%;background:radial-gradient(ellipse,rgba(201,168,76,.06) 0%,transparent 70%);pointer-events:none}
.contact h2{font-family:'Playfair Display',serif;font-size:40px;margin-bottom:14px;position:relative}
.contact h2 em{font-style:italic;color:var(--gold)}
.contact p{font-size:14px;color:var(--muted);max-width:420px;margin:0 auto 36px;line-height:1.7;position:relative}
.contact-actions{display:flex;justify-content:center;gap:14px;flex-wrap:wrap;position:relative}
.contact-info{display:flex;justify-content:center;gap:40px;margin-top:48px;flex-wrap:wrap;border-top:1px solid var(--border);padding-top:32px}
.contact-item{text-align:center}
.contact-item-label{font-size:10px;letter-spacing:.18em;text-transform:uppercase;color:var(--muted);font-weight:500;margin-bottom:6px}
.contact-item-val{font-size:13px;color:var(--white);font-weight:600}

/* FOOTER */
footer{padding:24px 40px;border-top:1px solid var(--border);display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px}
footer p{font-size:11px;color:var(--muted)}
.footer-socials{display:flex;gap:20px}
.footer-socials a{font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:var(--muted);text-decoration:none;font-weight:500;transition:color .2s}
.footer-socials a:hover{color:var(--gold)}

/* RESPONSIVE */
@media(max-width:768px){
  nav{padding:16px 20px}
  .nav-links{display:none}
  .hero{padding:40px 20px 48px}
  .stats{flex-wrap:wrap}
  .stat{flex:1 1 50%;border-right:none;border-bottom:1px solid var(--border)}
  .work{padding:48px 20px}
  .reel-grid{grid-template-columns:1fr 1fr}
  .reel-card.tall{grid-row:span 1}
  .services{padding:48px 20px}
  .about{padding:48px 20px;grid-template-columns:1fr;gap:40px}
  .about-visual{height:280px}
  .contact{padding:48px 20px}
  footer{padding:20px}
}

@keyframes fadeUp{from{opacity:0;transform:translateY(20px)}to{opacity:1;transform:translateY(0)}}
</style>
</head>
<body>

<nav>
  <div class="nav-logo">Mo<span>.</span>Visual</div>
  <ul class="nav-links">
    <li><a href="#work">Work</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#about">About</a></li>
  </ul>
  <a href="#contact" class="nav-cta">Work with me</a>
</nav>

<section class="hero">
  <div class="hero-bg"></div>
  <div class="hero-line"></div>
  <div class="hero-num">Algeria — Available Worldwide</div>
  <div class="hero-tag">Filmmaker · Video Editor · AI Content Strategist</div>
  <h1>Content that<br>gets <em>seen</em> —<br>and remembered.</h1>
  <p class="hero-desc">Professional short-form video for brands that want real reach on Instagram and TikTok. Filmed with real cameras. Scaled with AI. Delivered fast.</p>
  <div class="hero-actions">
    <a href="#work" class="btn-primary">View my work</a>
    <a href="#contact" class="btn-ghost">Get a free audit</a>
  </div>
</section>

<div class="stats">
  <div class="stat">
    <div class="stat-num">4+</div>
    <div class="stat-label">Years filming</div>
  </div>
  <div class="stat">
    <div class="stat-num">200+</div>
    <div class="stat-label">Reels produced</div>
  </div>
  <div class="stat">
    <div class="stat-num">2</div>
    <div class="stat-label">Platforms mastered</div>
  </div>
  <div class="stat">
    <div class="stat-num">48h</div>
    <div class="stat-label">Avg. turnaround</div>
  </div>
</div>

<section class="work" id="work">
  <div class="section-header">
    <div>
      <div class="section-sub">Selected work</div>
      <div class="section-title">Recent <em>reels</em></div>
    </div>
    <a href="#contact" class="see-all">Request full reel →</a>
  </div>
  <div class="reel-grid">
    <div class="reel-card tall">
      <div class="reel-thumb g1">
        <div class="reel-play"><div class="play-icon"></div></div>
      </div>
      <span class="reel-badge">Featured</span>
      <div class="reel-overlay">
        <div class="reel-cat">Kids Fashion</div>
        <div class="reel-title">Summer Collection Drop — Outfit Reveal</div>
        <div class="reel-views">↑ 42K reach · 3.8% engagement</div>
      </div>
    </div>
    <div class="reel-card">
      <div class="reel-thumb g2">
        <div class="reel-play"><div class="play-icon"></div></div>
      </div>
      <div class="reel-overlay">
        <div class="reel-cat">Lifestyle</div>
        <div class="reel-title">Brand Story — Day in the life</div>
        <div class="reel-views">↑ 28K reach</div>
      </div>
    </div>
    <div class="reel-card">
      <div class="reel-thumb g3">
        <div class="reel-play"><div class="play-icon"></div></div>
      </div>
      <div class="reel-overlay">
        <div class="reel-cat">Trend</div>
        <div class="reel-title">Trending audio · Product showcase</div>
        <div class="reel-views">↑ 61K reach · Viral</div>
      </div>
    </div>
    <div class="reel-card">
      <div class="reel-thumb g4">
        <div class="reel-play"><div class="play-icon"></div></div>
      </div>
      <div class="reel-overlay">
        <div class="reel-cat">Collection</div>
        <div class="reel-title">Eid Campaign — Full lookbook</div>
        <div class="reel-views">↑ 35K reach</div>
      </div>
    </div>
    <div class="reel-card">
      <div class="reel-thumb g5">
        <div class="reel-play"><div class="play-icon"></div></div>
      </div>
      <div class="reel-overlay">
        <div class="reel-cat">Behind the scenes</div>
        <div class="reel-title">Studio shoot — making of</div>
        <div class="reel-views">↑ 19K reach</div>
      </div>
    </div>
    <div class="reel-card">
      <div class="reel-thumb g6">
        <div class="reel-play"><div class="play-icon"></div></div>
      </div>
      <div class="reel-overlay">
        <div class="reel-cat">Back to school</div>
        <div class="reel-title">Seasonal drop · Transition reel</div>
        <div class="reel-views">↑ 53K reach</div>
      </div>
    </div>
  </div>
</section>

<section class="services" id="services">
  <div class="section-header">
    <div>
      <div class="section-sub">What I offer</div>
      <div class="section-title">Services & <em>packages</em></div>
    </div>
  </div>
  <div class="service-grid">
    <div class="service-item">
      <div class="service-icon">🎬</div>
      <div class="service-name">Reel Production</div>
      <div class="service-desc">Full filming, editing, captions, and trending audio — ready to post.</div>
      <div class="service-price">From $200 / month</div>
    </div>
    <div class="service-item">
      <div class="service-icon">📅</div>
      <div class="service-name">Content Strategy</div>
      <div class="service-desc">Monthly calendar, format mix, hashtag strategy, and posting schedule.</div>
      <div class="service-price">Included in all packages</div>
    </div>
    <div class="service-item">
      <div class="service-icon">✍️</div>
      <div class="service-name">Script & Captions</div>
      <div class="service-desc">AI-assisted scripts in Arabic, French, or English — tailored to your brand voice.</div>
      <div class="service-price">Included in all packages</div>
    </div>
    <div class="service-item">
      <div class="service-icon">📊</div>
      <div class="service-name">Monthly Report</div>
      <div class="service-desc">Reach, engagement, and growth analysis with recommendations for next month.</div>
      <div class="service-price">Growth & Prestige plans</div>
    </div>
  </div>
</section>

<section class="about" id="about">
  <div class="about-visual">
    <div class="about-bg">
      <div class="about-monogram">M</div>
    </div>
    <div class="about-tag">Based in Algeria</div>
    <div class="about-bar">
      <div>
        <div class="about-bar-label">Current role</div>
        <div class="about-bar-val">Filmmaker @ Mazyoud</div>
      </div>
      <div>
        <div class="about-bar-label">Experience</div>
        <div class="about-bar-val">4+ years</div>
      </div>
    </div>
  </div>
  <div>
    <div class="section-sub">About me</div>
    <h2>A filmmaker who<br>thinks in <em>strategy</em></h2>
    <div class="about-body">
      <p>I'm Mohamed — a professional filmmaker and video editor based in Algeria. By day, I produce short-form content for a children's fashion brand. I understand how the algorithm works, not from a course, but from daily practice.</p>
      <p>I use AI tools (Claude, Runway, CapCut AI) to work 4× faster without sacrificing quality — which means more content, better consistency, and faster results for the brands I work with.</p>
      <p>I work with brands in Arabic, French, and English — making my content accessible across Algeria, North Africa, and the MENA region.</p>
    </div>
    <div class="skills-row">
      <span class="skill-tag">Adobe Premiere</span>
      <span class="skill-tag">CapCut</span>
      <span class="skill-tag">Runway ML</span>
      <span class="skill-tag">Claude AI</span>
      <span class="skill-tag">Instagram</span>
      <span class="skill-tag">TikTok</span>
      <span class="skill-tag">Arabic · French</span>
    </div>
  </div>
</section>

<section class="contact" id="contact">
  <h2>Ready to grow<br>your brand <em>online?</em></h2>
  <p>Let's start with a free 20-minute audit of your current content. No commitment, just honest feedback.</p>
  <div class="contact-actions">
    <!-- Replace 213783187630 with your real WhatsApp number -->
    <a href="https://wa.me/213XXXXXXXXX" class="btn-primary">Message me on WhatsApp</a>
    <!-- Replace YOUR_HANDLE with your Instagram username -->
    <a href="https://instagram.com/rarexfilm" class="btn-ghost">DM on Instagram</a>
  </div>
  <div class="contact-info">
    <div class="contact-item">
      <div class="contact-item-label">Location</div>
      <div class="contact-item-val">Algiers, Algeria</div>
    </div>
    <div class="contact-item">
      <div class="contact-item-label">Response time</div>
      <div class="contact-item-val">Under 24 hours</div>
    </div>
    <div class="contact-item">
      <div class="contact-item-label">Languages</div>
      <div class="contact-item-val">Arabic · French · English</div>
    </div>
    <div class="contact-item">
      <div class="contact-item-label">Availability</div>
      <div class="contact-item-val">2 slots open</div>
    </div>
  </div>
</section>

<footer>
  <p>© 2026 Mo.Visual — All rights reserved</p>
  <div class="footer-socials">
    <!-- Replace # with your actual social links -->
    <a href="#">Instagram</a>
    <a href="#">TikTok</a>
    <a href="#">LinkedIn</a>
  </div>
</footer>

</body>
</html>
