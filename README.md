# 0rji-happiness-portfolio<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Orji Happiness — Virtual Assistant</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif; background: #ffffff; color: #1a1a2e; line-height: 1.6; }
    a { text-decoration: none; }

    nav { display: flex; justify-content: space-between; align-items: center; padding: 20px 40px; background: #ffffff; border-bottom: 1px solid #f0f0f0; position: sticky; top: 0; z-index: 100; }
    .logo { font-weight: 700; font-size: 1.3rem; color: #6c5ce7; }
    .nav-links { display: flex; gap: 28px; font-size: 0.95rem; }
    .nav-links a { color: #555; font-weight: 500; transition: color 0.3s; }
    .nav-links a:hover { color: #6c5ce7; }

    .hero { padding: 80px 40px; text-align: center; background: linear-gradient(135deg, #f8f9ff 0%, #fff5f8 100%); }
    .hero-avatar { width: 140px; height: 140px; border-radius: 50%; background: linear-gradient(135deg, #6c5ce7, #a29bfe); margin: 0 auto 30px; display: flex; align-items: center; justify-content: center; color: white; font-size: 3rem; font-weight: 700; box-shadow: 0 10px 40px rgba(108,92,231,0.3); }
    .hero h1 { font-size: 2.8rem; font-weight: 800; margin-bottom: 12px; color: #1a1a2e; }
    .hero .subtitle { font-size: 1.25rem; color: #6c5ce7; font-weight: 600; margin-bottom: 20px; }
    .hero p { font-size: 1.05rem; color: #555; max-width: 600px; margin: 0 auto 35px; }
    .btn-primary { display: inline-block; background: #6c5ce7; color: white; padding: 14px 36px; border-radius: 50px; font-weight: 600; font-size: 1rem; box-shadow: 0 4px 20px rgba(108,92,231,0.4); transition: all 0.3s; }
    .btn-primary:hover { background: #5b4cdb; transform: translateY(-2px); }

    section { padding: 70px 40px; }
    .container { max-width: 900px; margin: 0 auto; }
    h2 { font-size: 2rem; font-weight: 700; text-align: center; margin-bottom: 50px; color: #1a1a2e; }

    .about-grid { display: flex; gap: 40px; align-items: flex-start; flex-wrap: wrap; }
    .about-text { flex: 1; min-width: 280px; }
    .about-text p { color: #444; margin-bottom: 16px; }
    .stats { flex: 0 0 200px; min-width: 200px; }
    .stat-card { border-radius: 16px; padding: 24px; text-align: center; }
    .stat-card.purple { background: #f8f9ff; }
    .stat-card.pink { background: #fff5f8; margin-top: 16px; }
    .stat-card .num { font-size: 2.5rem; font-weight: 800; }
    .stat-card.purple .num { color: #6c5ce7; }
    .stat-card.pink .num { color: #e84393; }
    .stat-card .label { color: #666; font-size: 0.9rem; }

    .services { background: #f8f9ff; }
    .services-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 24px; max-width: 900px; margin: 0 auto; }
    .service-card { background: white; border-radius: 20px; padding: 32px; box-shadow: 0 4px 20px rgba(0,0,0,0.06); border: 1px solid #f0f0f0; }
    .service-icon { width: 50px; height: 50px; border-radius: 12px; display: flex; align-items: center; justify-content: center; margin-bottom: 20px; font-size: 1.5rem; }
    .service-icon.purple { background: #e8e0ff; }
    .service-icon.pink { background: #ffe0ec; }
    .service-card h3 { font-size: 1.2rem; font-weight: 700; margin-bottom: 12px; color: #1a1a2e; }
    .service-card ul { color: #555; font-size: 0.95rem; padding-left: 18px; line-height: 2; }

    .tools-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 20px; }
    .tool-category { background: #f8f9ff; border-radius: 16px; padding: 24px; }
    .tool-category h4 { color: #6c5ce7; font-weight: 700; margin-bottom: 16px; font-size: 0.9rem; text-transform: uppercase; letter-spacing: 1px; }
    .tool-tags { display: flex; flex-wrap: wrap; gap: 8px; }
    .tool-tag { background: white; padding: 6px 14px; border-radius: 20px; font-size: 0.85rem; color: #444; border: 1px solid #e0e0e0; }

    .work { background: linear-gradient(135deg, #fff5f8 0%, #f8f9ff 100%); }
    .work-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 24px; max-width: 900px; margin: 0 auto; }
    .work-card { background: white; border-radius: 16px; overflow: hidden; box-shadow: 0 4px 20px rgba(0,0,0,0.06); }
    .work-img { height: 160px; display: flex; align-items: center; justify-content: center; color: white; font-size: 3rem; }
    .work-img.purple { background: linear-gradient(135deg, #6c5ce7, #a29bfe); }
    .work-img.pink { background: linear-gradient(135deg, #e84393, #fd79a8); }
    .work-img.green { background: linear-gradient(135deg, #00b894, #55efc4); }
    .work-card .work-body { padding: 24px; }
    .work-card h4 { font-weight: 700; margin-bottom: 8px; color: #1a1a2e; }
    .work-card p { color: #666; font-size: 0.9rem; }

    .pricing-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 24px; }
    .pricing-card { background: white; border-radius: 20px; padding: 32px; text-align: center; border: 2px solid #f0f0f0; }
    .pricing-card.featured { background: #6c5ce7; color: white; box-shadow: 0 10px 40px rgba(108,92,231,0.3); transform: scale(1.05); }
    .pricing-card.featured h3, .pricing-card.featured .price, .pricing-card.featured .price span { color: white; }
    .pricing-card h3 { color: #6c5ce7; font-weight: 700; margin-bottom: 8px; }
    .price { font-size: 2.5rem; font-weight: 800; color: #1a1a2e; margin-bottom: 8px; }
    .price span { font-size: 1rem; color: #888; font-weight: 400; }
    .pricing-card .desc { color: #888; font-size: 0.9rem; margin-bottom: 24px; }
    .pricing-card.featured .desc { color: rgba(255,255,255,0.8); }
    .pricing-card ul { text-align: left; font-size: 0.9rem; padding-left: 20px; line-height: 2.2; margin-bottom: 24px; color: #555; }
    .pricing-card.featured ul { color: rgba(255,255,255,0.95); }
    .pricing-card .badge { background: rgba(255,255,255,0.2); display: inline-block; padding: 4px 16px; border-radius: 20px; font-size: 0.75rem; font-weight: 700; margin-bottom: 12px; text-transform: uppercase; letter-spacing: 1px; }
    .btn-outline { display: block; background: #f8f9ff; color: #6c5ce7; padding: 12px; border-radius: 50px; font-weight: 600; border: 2px solid #6c5ce7; }
    .btn-white { display: block; background: white; color: #6c5ce7; padding: 12px; border-radius: 50px; font-weight: 700; }

    .contact { background: #1a1a2e; color: white; text-align: center; }
    .contact h2 { color: white; }
    .contact p { color: #aaa; margin-bottom: 40px; max-width: 500px; margin-left: auto; margin-right: auto; }
    .contact-btns { display: flex; justify-content: center; gap: 20px; flex-wrap: wrap; margin-bottom: 40px; }
    .contact-btns a { padding: 14px 32px; border-radius: 50px; font-weight: 600; display: inline-flex; align-items: center; gap: 8px; }
    .contact-btns .email-btn { background: #6c5ce7; color: white; }
    .contact-btns .book-btn { background: transparent; color: white; border: 2px solid #6c5ce7; }
    .socials { display: flex; justify-content: center; gap: 24px; margin-bottom: 30px; }
    .socials a { color: #888; font-size: 1.3rem; }
    .socials a:hover { color: #6c5ce7; }
    .copyright { color: #555; font-size: 0.85rem; }

    @media (max-width: 768px) {
      .nav-links { display: none; }
      .hero h1 { font-size: 2rem; }
      .pricing-card.featured { transform: scale(1); }
      section { padding: 50px 20px; }
      nav { padding: 20px; }
    }
  </style>
<base target="_blank">
</head>
<body>

  <nav>
    <div class="logo">Orji Happiness</div>
    <div class="nav-links">
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#tools">Tools</a>
      <a href="#work">Work</a>
      <a href="#contact">Contact</a>
    </div>
  </nav>

  <section class="hero">
    <div class=ÿØÿá®Exif  II*         V       ^   (       1    f   2    †   i‡    š   Ì   ,     ,     Adobe Express Photos (Windows)  2026:07:29 13:54:16        0231     Ä        ÿÿ      -07:00                    "  (           *      |      H      H      ÿØÿÛ „ 		


    <h1>Orji Happiness</h1>
    <p class="subtitle">Virtual Assistant | Admin & Social Media Specialist</p>
    <p>I help busy entrepreneurs and small business owners reclaim their time through seamless admin support and strategic social media management.</p>
    <a href="#contact" class="btn-primary">Let's Work Together</a>
  </section>

  <section id="about">
    <div class="container">
      <h2>About Me</h2>
      <div class="about-grid">
        <div class="about-text">
          <p>Hi, I'm Orji Happiness — a dedicated Virtual Assistant with hands-on experience supporting entrepreneurs and businesses across admin operations and social media growth.</p>
          <p>I specialize in turning chaos into calm: managing inboxes, organizing schedules, and building social media presences that actually engage your audience.</p>
          <p>Whether you need someone to handle the day-to-day admin grind or grow your brand online, I'm here to make your business run smoother.</p>
        </div>
        <div class="stats">
          <div class="stat-card purple">
            <div class="num">2+</div>
            <div class="label">Years Experience</div>
          </div>
          <div class="stat-card pink">
            <div class="num">10+</div>
            <div class="label">Clients Supported</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="services" class="services">
    <h2>Services I Offer</h2>
    <div class="services-grid">
      <div class="service-card">
        <div class="service-icon purple">📋</div>
        <h3>General Administration</h3>
        <ul>
          <li>Email & inbox management</li>
          <li>Calendar & appointment scheduling</li>
          <li>Data entry & file organization</li>
          <li>Travel & meeting coordination</li>
          <li>Document preparation</li>
          <li>Customer support & communication</li>
        </ul>
      </div>
      <div class="service-card">
        <div class="service-icon pink">📱</div>
        <h3>Social Media Management</h3>
        <ul>
          <li>Content creation & scheduling</li>
          <li>Community engagement</li>
          <li>Hashtag & trend research</li>
          <li>Analytics & performance reports</li>
          <li>Brand voice consistency</li>
          <li>Instagram, Facebook, LinkedIn, TikTok</li>
        </ul>
      </div>
    </div>
  </section>

  <section id="tools">
    <div class="container">
      <h2>Tools I Master</h2>
      <div class="tools-grid">
        <div class="tool-category">
          <h4>Communication</h4>
          <div class="tool-tags">
            <span class="tool-tag">Slack</span>
            <span class="tool-tag">Zoom</span>
            <span class="tool-tag">Microsoft Teams</span>
            <span class="tool-tag">Google Meet</span>
          </div>
        </div>
        <div class="tool-category">
          <h4>Project Management</h4>
          <div class="tool-tags">
            <span class="tool-tag">Trello</span>
            <span class="tool-tag">Asana</span>
            <span class="tool-tag">Notion</span>
            <span class="tool-tag">ClickUp</span>
          </div>
        </div>
        <div class="tool-category">
          <h4>Social Media</h4>
          <div class="tool-tags">
            <span class="tool-tag">Canva</span>
            <span class="tool-tag">Buffer</span>
            <span class="tool-tag">Hootsuite</span>
            <span class="tool-tag">Meta Business Suite</span>
            <span class="tool-tag">Later</span>
          </div>
        </div>
        <div class="tool-category">
          <h4>Productivity</h4>
          <div class="tool-tags">
            <span class="tool-tag">Google Workspace</span>
            <span class="tool-tag">Microsoft Office</span>
            <span class="tool-tag">Dropbox</span>
            <span class="tool-tag">Calendly</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="work" class="work">
    <h2>Sample Work</h2>
    <p style="text-align:center;color:#666;margin-bottom:50px;">Mock projects showcasing my capabilities</p>
    <div class="work-grid">
      <div class="work-card">
        <div class="work-img purple">📅</div>
        <div class="work-body">
          <h4>Calendar Management System</h4>
          <p>Created a color-coded scheduling system for a coaching client, reducing double-bookings by 100% and saving 5+ hours weekly.</p>
        </div>
      </div>
      <div class="work-card">
        <div class="work-img pink">📱</div>
        <div class="work-body">
          <h4>Social Media Content Calendar</h4>
          <p>Designed a 30-day content calendar with branded graphics, increasing a client's Instagram engagement by 65% in one month.</p>
        </div>
      </div>
      <div class="work-card">
        <div class="work-img green">✉️</div>
        <div class="work-body">
          <h4>Inbox Zero Workflow</h4>
          <p>Implemented a labeling and auto-response system that reduced a client's email response time from 48 hours to under 4 hours.</p>
        </div>
      </div>
    </div>
  </section>

  <section>
    <div class="container">
      <h2>Investment</h2>
      <div class="pricing-grid">
        <div class="pricing-card">
          <h3>Starter</h3>
          <div class="price">$15<span>/hr</span></div>
          <p class="desc">Perfect for light admin tasks</p>
          <ul>
            <li>Email management</li>
            <li>Data entry</li>
            <li>Basic scheduling</li>
            <li>File organization</li>
          </ul>
          <a href="#contact" class="btn-outline">Get Started</a>
        </div>
        <div class="pricing-card featured">
          <div class="badge">Most Popular</div>
          <h3>Growth</h3>
          <div class="price">$25<span>/hr</span></div>
          <p class="desc">For growing businesses</p>
          <ul>
            <li>Everything in Starter</li>
            <li>Social media management</li>
            <li>Content creation</li>
            <li>Community engagement</li>
            <li>Monthly analytics reports</li>
          </ul>
          <a href="#contact" class="btn-white">Get Started</a>
        </div>
        <div class="pricing-card">
          <h3>Premium</h3>
          <div class="price">$35<span>/hr</span></div>
          <p class="desc">Full business support</p>
          <ul>
            <li>Everything in Growth</li>
            <li>Project management</li>
            <li>Priority support</li>
            <li>Custom workflows</li>
            <li>Strategy consulting</li>
          </ul>
          <a href="#contact" class="btn-outline">Get Started</a>
        </div>
      </div>
    </div>
  </section>

  <section id="contact" class="contact">
    <h2>Let's Work Together</h2>
    <p>Ready to reclaim your time? Send me a message and let's discuss how I can support your business.</p>
    <div class="contact-btns">
      <a href="mailto: happyorjiuka@gmail.com" class="email-btn">✉️ Email Me</a>
      <a href="#" class="book-btn">📅 Book a Call</a>+2348152590675
    </div>
    <div class="socials">
      <a href="#">💼 LinkedIn www.linkedin.com/in/orji-happiness-47a9a2141
      
    
    </div>
    <p class="copyright">© 2026 Orji Happiness. All rights reserved.</p>
  </section>

</body>
</html>
