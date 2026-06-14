<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>Horizon | Simple & Human Landing Page</title>
  <!-- Google Fonts: clean, readable, humanist typeface -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700&display=swap" rel="stylesheet">
  <!-- Font Awesome 6 (free icons, human touch) -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: #ffffff;
      color: #1A2C3E;
      line-height: 1.5;
      scroll-behavior: smooth;
    }

    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 32px;
    }

    /* header / navigation */
    .navbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 24px 0;
      flex-wrap: wrap;
      gap: 16px;
    }

    .logo {
      font-size: 1.8rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      background: linear-gradient(135deg, #1E3C4F, #2B5F7A);
      background-clip: text;
      -webkit-background-clip: text;
      color: transparent;
    }

    .logo span {
      color: #E87A5D;
      background: none;
      background-clip: unset;
      -webkit-background-clip: unset;
    }

    .nav-links {
      display: flex;
      gap: 32px;
      list-style: none;
    }

    .nav-links a {
      text-decoration: none;
      font-weight: 500;
      color: #2C3E4E;
      transition: color 0.2s ease;
    }

    .nav-links a:hover {
      color: #E87A5D;
    }

    .btn-outline {
      border: 1.5px solid #DCE5EC;
      background: transparent;
      padding: 8px 20px;
      border-radius: 40px;
      font-weight: 600;
      transition: all 0.2s;
    }

    .btn-outline:hover {
      border-color: #E87A5D;
      background: #FFF3EF;
      cursor: pointer;
    }

    /* hero section */
    .hero {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 48px;
      margin: 60px 0 80px 0;
    }

    .hero-content {
      flex: 1;
      min-width: 280px;
    }

    .hero-badge {
      background: #FEF1EA;
      color: #C2573A;
      display: inline-block;
      padding: 6px 14px;
      border-radius: 40px;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 24px;
    }

    .hero-content h1 {
      font-size: 3.2rem;
      font-weight: 700;
      line-height: 1.2;
      letter-spacing: -0.02em;
      margin-bottom: 20px;
      color: #0F2B38;
    }

    .hero-content p {
      font-size: 1.2rem;
      color: #4A5F6E;
      margin-bottom: 32px;
      max-width: 550px;
    }

    .btn-group {
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
    }

    .btn-primary {
      background: #1E3C4F;
      color: white;
      border: none;
      padding: 12px 28px;
      border-radius: 40px;
      font-weight: 600;
      font-size: 1rem;
      transition: all 0.25s;
      cursor: pointer;
      box-shadow: 0 2px 4px rgba(0,0,0,0.02);
    }

    .btn-primary:hover {
      background: #E87A5D;
      transform: translateY(-2px);
      box-shadow: 0 12px 20px -12px rgba(232,122,93,0.35);
    }

    .btn-secondary {
      background: transparent;
      border: 1.5px solid #C9D9E3;
      padding: 12px 28px;
      border-radius: 40px;
      font-weight: 600;
      transition: all 0.2s;
      cursor: pointer;
    }

    .btn-secondary:hover {
      border-color: #1E3C4F;
      background: #F8FAFD;
    }

    .hero-image {
      flex: 1;
      background: #F2F6F9;
      border-radius: 32px;
      padding: 24px;
      text-align: center;
      box-shadow: 0 20px 35px -12px rgba(0,0,0,0.05);
    }

    .hero-image i {
      font-size: 8rem;
      color: #E87A5D;
      margin-bottom: 16px;
    }

    .hero-image p {
      font-size: 0.9rem;
      color: #6A7F8E;
    }

    /* features section */
    .section-title {
      text-align: center;
      font-size: 2.2rem;
      font-weight: 600;
      margin: 80px 0 16px 0;
      color: #0F2B38;
    }

    .section-sub {
      text-align: center;
      color: #5C7586;
      max-width: 620px;
      margin: 0 auto 56px auto;
      font-size: 1.1rem;
    }

    .features-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 40px;
      margin: 24px 0 40px;
    }

    .feature-card {
      background: #FFFFFF;
      padding: 32px 24px;
      border-radius: 28px;
      transition: all 0.25s ease;
      border: 1px solid #ECF2F7;
      text-align: center;
    }

    .feature-card:hover {
      transform: translateY(-8px);
      border-color: #E5D9D4;
      box-shadow: 0 20px 30px -12px rgba(0,0,0,0.05);
    }

    .feature-icon {
      background: #FEF3EF;
      width: 64px;
      height: 64px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 32px;
      margin: 0 auto 24px auto;
    }

    .feature-icon i {
      font-size: 2rem;
      color: #E87A5D;
    }

    .feature-card h3 {
      font-size: 1.5rem;
      font-weight: 600;
      margin-bottom: 12px;
    }

    .feature-card p {
      color: #4F6F82;
      line-height: 1.5;
    }

    /* testimonial / quote – human voice */
    .testimonial {
      background: #FBF7F4;
      border-radius: 48px;
      margin: 80px 0;
      padding: 56px 48px;
      text-align: center;
    }

    .testimonial i.fa-quote-left {
      font-size: 2.5rem;
      color: #E87A5D;
      opacity: 0.6;
      margin-bottom: 16px;
    }

    .testimonial blockquote {
      font-size: 1.5rem;
      font-weight: 450;
      line-height: 1.4;
      max-width: 800px;
      margin: 0 auto 24px auto;
      color: #1F3848;
    }

    .testimonial-author {
      font-weight: 600;
      color: #E87A5D;
    }

    .testimonial-role {
      font-size: 0.9rem;
      color: #7E95A5;
    }

    /* cta section */
    .cta-section {
      background: linear-gradient(120deg, #FEF8F4, #FFFFFF);
      border-radius: 48px;
      padding: 56px 48px;
      text-align: center;
      margin: 40px 0 80px;
      border: 1px solid #F2E4DC;
    }

    .cta-section h2 {
      font-size: 2rem;
      font-weight: 700;
      margin-bottom: 16px;
    }

    .cta-section p {
      font-size: 1.1rem;
      color: #4F687A;
      max-width: 540px;
      margin: 0 auto 32px auto;
    }

    .btn-cta {
      background: #E87A5D;
      color: white;
      border: none;
      padding: 14px 38px;
      border-radius: 60px;
      font-weight: 600;
      font-size: 1rem;
      transition: 0.2s;
      cursor: pointer;
      box-shadow: 0 4px 12px rgba(232,122,93,0.3);
    }

    .btn-cta:hover {
      background: #C26042;
      transform: scale(0.98);
    }

    /* footer */
    .footer {
      border-top: 1px solid #EFF3F6;
      padding: 48px 0 32px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 24px;
    }

    .footer-logo {
      font-weight: 600;
      font-size: 1.2rem;
      color: #2D5C72;
    }

    .footer-links {
      display: flex;
      gap: 32px;
      flex-wrap: wrap;
    }

    .footer-links a {
      text-decoration: none;
      color: #5A7486;
      transition: color 0.2s;
    }

    .footer-links a:hover {
      color: #E87A5D;
    }

    .social-icons i {
      font-size: 1.3rem;
      margin-left: 20px;
      color: #829CAC;
      transition: color 0.2s;
      cursor: pointer;
    }

    .social-icons i:hover {
      color: #E87A5D;
    }

    .copyright {
      text-align: center;
      padding: 24px 0 32px;
      font-size: 0.85rem;
      color: #8DA1AE;
    }

    /* responsive touches */
    @media (max-width: 880px) {
      .hero {
        flex-direction: column;
        text-align: center;
      }
      .hero-content p {
        margin-left: auto;
        margin-right: auto;
      }
      .btn-group {
        justify-content: center;
      }
      .navbar {
        flex-direction: column;
      }
      .testimonial blockquote {
        font-size: 1.25rem;
      }
      .cta-section {
        padding: 40px 24px;
      }
    }

    @media (max-width: 600px) {
      .container {
        padding: 0 24px;
      }
      .hero-content h1 {
        font-size: 2.4rem;
      }
      .section-title {
        font-size: 1.8rem;
      }
    }

    /* little extra human touches */
    button, .btn-outline, .btn-secondary, .btn-primary {
      font-family: inherit;
    }

    ::selection {
      background: #FFE1D4;
      color: #1E3C4F;
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- header -->
    <nav class="navbar">
      <div class="logo">Horizon<span>.</span></div>
      <ul class="nav-links">
        <li><a href="#">Home</a></li>
        <li><a href="#">Features</a></li>
        <li><a href="#">Stories</a></li>
        <li><a href="#">Pricing</a></li>
      </ul>
      <button class="btn-outline" id="demoBtn">Get in touch</button>
    </nav>

    <!-- hero -->
    <div class="hero">
      <div class="hero-content">
        <div class="hero-badge">
          <i class="fas fa-sparkle" style="font-size: 0.8rem; margin-right: 6px;"></i> fresh thinking
        </div>
        <h1>Design that feels<br>like a warm welcome.</h1>
        <p>Simple, human, and intentional. Horizon helps you build genuine connections — without the noise. Start your journey today.</p>
        <div class="btn-group">
          <button class="btn-primary" id="exploreBtn">Start exploring <i class="fas fa-arrow-right" style="margin-left: 8px;"></i></button>
          <button class="btn-secondary" id="watchBtn"><i class="fas fa-play" style="margin-right: 8px;"></i> See how it works</button>
        </div>
      </div>
      <div class="hero-image">
        <i class="fas fa-leaf"></i>
        <p><strong>✦ human-centered design ✦</strong><br>built with empathy, crafted for real people.</p>
      </div>
    </div>

    <!-- features -->
    <div>
      <h2 class="section-title">crafted with intention</h2>
      <p class="section-sub">Everything you need to bring warmth and clarity to your digital presence.</p>
      <div class="features-grid">
        <div class="feature-card">
          <div class="feature-icon"><i class="fas fa-hand-sparkles"></i></div>
          <h3>Warm onboarding</h3>
          <p>Gentle guidance and personal touches that make every user feel at home from the first click.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon"><i class="fas fa-message"></i></div>
          <h3>Real conversations</h3>
          <p>Tools designed for authentic interaction, not automated noise — human first, always.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon"><i class="fas fa-chart-simple"></i></div>
          <h3>Clear insights</h3>
          <p>Understand what matters without confusion. Beautiful, honest data that respects your attention.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon"><i class="fas fa-heart"></i></div>
          <h3>Empathetic support</h3>
          <p>Real people behind the scenes. We listen, we care, we help — the human way.</p>
        </div>
      </div>
    </div>

    <!-- human testimonial block -->
    <div class="testimonial">
      <i class="fas fa-quote-left"></i>
      <blockquote>“Horizon felt different from the very first moment. It’s not just another platform — it’s like talking to a thoughtful friend who actually gets what you need.”</blockquote>
      <div class="testimonial-author">— Mira Chen, creative director</div>
      <div class="testimonial-role">studio mellow</div>
    </div>

    <!-- call to action -->
    <div class="cta-section">
      <h2>Let’s build something meaningful.</h2>
      <p>Join hundreds of creators, small businesses, and dreamers who chose a simpler, kinder way to connect.</p>
      <button class="btn-cta" id="ctaMainBtn">Start your free trial →</button>
    </div>

    <!-- footer -->
    <footer>
      <div class="footer">
        <div class="footer-logo">Horizon<span style="color:#E87A5D">.</span></div>
        <div class="footer-links">
          <a href="#">About</a>
          <a href="#">Journal</a>
          <a href="#">Careers</a>
          <a href="#">Accessibility</a>
          <a href="#">Privacy</a>
        </div>
        <div class="social-icons">
          <i class="fab fa-twitter"></i>
          <i class="fab fa-instagram"></i>
          <i class="fab fa-linkedin-in"></i>
        </div>
      </div>
      <div class="copyright">
        © 2026 Horizon — Human-crafted. All warmth reserved.
      </div>
    </footer>
  </div>

  <!-- small interactive demo – just to make the page feel "human" and responsive -->
  <script>
    (function(){
      // simple interactive messages to simulate human feedback
      const exploreBtn = document.getElementById('exploreBtn');
      const watchBtn = document.getElementById('watchBtn');
      const demoBtn = document.getElementById('demoBtn');
      const ctaBtn = document.getElementById('ctaMainBtn');

      // helper for quick temporary snackbar style message (lightweight)
      function showFriendlyMessage(message) {
        let toast = document.createElement('div');
        toast.innerText = message;
        toast.style.position = 'fixed';
        toast.style.bottom = '24px';
        toast.style.left = '50%';
        toast.style.transform = 'translateX(-50%)';
        toast.style.backgroundColor = '#1E3C4F';
        toast.style.color = 'white';
        toast.style.padding = '12px 24px';
        toast.style.borderRadius = '60px';
        toast.style.fontSize = '0.9rem';
        toast.style.fontWeight = '500';
        toast.style.zIndex = '999';
        toast.style.boxShadow = '0 8px 20px rgba(0,0,0,0.1)';
        toast.style.backdropFilter = 'blur(4px)';
        toast.style.fontFamily = "'Inter', sans-serif";
        toast.style.pointerEvents = 'none';
        document.body.appendChild(toast);
        setTimeout(() => {
          toast.style.opacity = '0';
          toast.style.transition = 'opacity 0.3s ease';
          setTimeout(() => {
            if(toast.parentNode) toast.parentNode.removeChild(toast);
          }, 300);
        }, 2800);
      }

      if(exploreBtn) {
        exploreBtn.addEventListener('click', (e) => {
          e.preventDefault();
          showFriendlyMessage('✨ Thanks for exploring! We love curious minds. ✨');
        });
      }

      if(watchBtn) {
        watchBtn.addEventListener('click', (e) => {
          e.preventDefault();
          showFriendlyMessage('🎥 Here’s a little secret: human connections > metrics. We’ll share a warm demo soon!');
        });
      }

      if(demoBtn) {
        demoBtn.addEventListener('click', (e) => {
          e.preventDefault();
          showFriendlyMessage('💌 Reach out anytime — hello@horizon.com — real humans reply within hours. 💌');
        });
      }

      if(ctaBtn) {
        ctaBtn.addEventListener('click', (e) => {
          e.preventDefault();
          showFriendlyMessage('🌟 Wonderful choice! Your journey to a more human digital space starts now. 🌟');
        });
      }

      // bonus: add little wave effect on any feature card? just for charm
      const cards = document.querySelectorAll('.feature-card');
      cards.forEach(card => {
        card.addEventListener('click', () => {
          const title = card.querySelector('h3')?.innerText || 'feature';
          showFriendlyMessage(`❤️ ${title} — built with care for real people.`);
        });
      });

      // also social icons: tiny human acknowledgment
      const socials = document.querySelectorAll('.social-icons i');
      socials.forEach(icon => {
        icon.addEventListener('click', () => {
          showFriendlyMessage('🌱 Let’s stay in touch! Find our human side on socials. 🌱');
        });
      });

      // small effect on nav links
      const navLinks = document.querySelectorAll('.nav-links a');
      navLinks.forEach(link => {
        link.addEventListener('click', (e) => {
          e.preventDefault();
          showFriendlyMessage('🧭 Navigation is simple — but we are currently in "human preview" mode. Enjoy the page!');
        });
      });

      // extra warm detail: hover on hero image shows thinking
      const heroImgDiv = document.querySelector('.hero-image');
      if(heroImgDiv) {
        heroImgDiv.addEventListener('mouseenter', () => {
          const iconInside = heroImgDiv.querySelector('i');
          if(iconInside) iconInside.style.transition = 'transform 0.2s';
          iconInside.style.transform = 'rotate(5deg) scale(1.02)';
        });
        heroImgDiv.addEventListener('mouseleave', () => {
          const iconInside = heroImgDiv.querySelector('i');
          if(iconInside) iconInside.style.transform = 'rotate(0deg) scale(1)';
        });
      }

      // fake console greeting (friendly easter egg)
      console.log('%c✨ Hello, human friend! ✨', 'color: #E87A5D; font-size: 16px; font-weight: 500;');
      console.log('You’re looking at a page crafted with intention. Hope it brings a smile.');

    })();
  </script>
</body>
</html>
