# Creating a multi-page HTML mini-site (template) for Fanvil Parking Solutions (RU/EN)
# Files will be written to /mnt/data/fanvil_minisite and then zipped for download.
import os, zipfile, textwrap, json
base = "/mnt/data/fanvil_minisite"
os.makedirs(base, exist_ok=True)

# common CSS
css = """
:root{
  --bg:#0f1720; --card:#0f1720; --panel:#0f1720; --muted:#94a3b8; --accent:#2563eb; --light:#f8fafc;
  --container:1100px;
}
*{box-sizing:border-box}
body{margin:0;font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial;color:var(--light);background:linear-gradient(180deg,#09101A 0%, #0f1720 100%);-webkit-font-smoothing:antialiased}
.container{max-width:var(--container);margin:0 auto;padding:28px}
.header{display:flex;align-items:center;justify-content:space-between;padding:18px 0}
.logo{display:flex;align-items:center;gap:12px;font-weight:700;font-size:18px;color:var(--light)}
.logo .mark{width:44px;height:44px;border-radius:6px;background:linear-gradient(135deg,var(--accent),#0ea5e9);display:flex;align-items:center;justify-content:center;font-weight:700}
.nav{display:flex;gap:18px;align-items:center}
.nav a{color:var(--muted);text-decoration:none;font-size:15px}
.lang-switch{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:6px;border-radius:8px;display:flex;gap:8px;align-items:center}
.hero{display:flex;gap:30px;align-items:center;padding:40px 0}
.hero-left{flex:1}
.h1{font-size:34px;margin:0 0 10px;line-height:1.05}
.lead{color:var(--muted);margin-bottom:18px;max-width:70%}
.cta{display:inline-block;padding:12px 18px;border-radius:10px;background:var(--accent);color:white;text-decoration:none;font-weight:600}
.card-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px;margin-top:18px}
.card{background:rgba(255,255,255,0.03);padding:16px;border-radius:10px;border:1px solid rgba(255,255,255,0.03)}
.section{padding:40px 0;border-top:1px solid rgba(255,255,255,0.02)}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:14px}
.product{background:rgba(255,255,255,0.02);padding:14px;border-radius:8px;text-align:center}
.footer{border-top:1px solid rgba(255,255,255,0.03);padding:20px 0;margin-top:30px;color:var(--muted);font-size:14px;display:flex;justify-content:space-between;align-items:center}
.contact-box{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:18px;border-radius:10px;border:1px solid rgba(255,255,255,0.03)}
.kv{display:flex;gap:12px;align-items:center}
.small{font-size:13px;color:var(--muted)}
@media(max-width:900px){
  .hero{flex-direction:column;align-items:flex-start}
  .lead{max-width:100%}
  .nav{display:none}
}
"""

# common JS (language switcher)
js = """
function applyLang(lang){
  document.documentElement.lang = (lang==='en')?'en':'ru';
  document.querySelectorAll('[data-ru]').forEach(el=>{
    const ru = el.getAttribute('data-ru');
    const en = el.getAttribute('data-en') || ru;
    el.innerHTML = (lang==='en')? en : ru;
  });
  localStorage.setItem('site_lang', lang);
}
document.addEventListener('DOMContentLoaded', ()=>{
  const btns = document.querySelectorAll('.lang-btn');
  btns.forEach(b=> b.addEventListener('click', ()=> applyLang(b.dataset.lang)));
  const saved = localStorage.getItem('site_lang') || 'en';
  applyLang(saved);
});
"""

# Helper to create HTML with header/footer and content slot
def build_page(title, content):
    header = f"""
<header class="container header">
  <div class="logo"><div class="mark">FV</div><div>
    <div data-ru="Fanvil Solutions" data-en="Fanvil Solutions">{title}</div>
    <div class="small" data-ru="Broadcast & Intercom" data-en="Broadcast & Intercom"></div>
  </div></div>
  <nav class="nav">
    <a href="index.html" data-ru="Главная" data-en="Home">Home</a>
    <a href="solutions.html" data-ru="Решения" data-en="Solutions">Solutions</a>
    <a href="parking.html" data-ru="Паркинг" data-en="Parking">Parking</a>
    <a href="about.html" data-ru="О компании" data-en="About">About</a>
    <a href="contacts.html" data-ru="Контакты" data-en="Contacts">Contacts</a>
  </nav>
  <div class="lang-switch">
    <button class="lang-btn" data-lang="ru">RU</button>
    <button class="lang-btn" data-lang="en">EN</button>
  </div>
</header>
"""
    footer = """
<footer class="container footer">
  <div data-ru="© Fanvil. Все права защищены." data-en="© Fanvil. All rights reserved.">© Fanvil. All rights reserved.</div>
  <div class="small">Fanvil Technology Co., Ltd — <span data-ru="sales@fanvil.com" data-en="sales@fanvil.com">sales@fanvil.com</span></div>
</footer>
"""
    html = f"""<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>{title}</title>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<style>{css}</style>
</head>
<body>
{header}
<main class="container">
{content}
</main>
{footer}
<script>{js}</script>
</body>
</html>
"""
    return html

# Index page
index_content = """
<section class="hero">
  <div class="hero-left">
    <h1 class="h1" data-ru="Решения Fanvil для парковок" data-en="Fanvil Parking & Communication Solutions">Fanvil Parking & Communication Solutions</h1>
    <p class="lead" data-ru="Интегрированные IP-интеркомы, громкоговорители и шлюзы для безопасной и быстрой связи на парковках." data-en="Integrated IP intercoms, speakers and gateways for secure and fast communication at parking sites.">Integrated IP intercoms, speakers and gateways for secure and fast communication at parking sites.</p>
    <a class="cta" href="parking.html" data-ru="Узнать подробнее" data-en="Learn more">Learn more</a>
  </div>
  <div class="hero-right">
    <div class="card contact-box">
      <div class="kv"><strong data-ru="Контактный центр" data-en="Contact center">Contact center</strong></div>
      <div class="small" data-ru="Телефон: +7 (XXX) XXX-XXXX" data-en="Phone: +1 (800) 000-0000">Phone: +1 (800) 000-0000</div>
      <div class="small" data-ru="Email: sales@fanvil.com" data-en="Email: sales@fanvil.com">Email: sales@fanvil.com</div>
    </div>
  </div>
</section>

<section class="section">
  <div class="container">
    <h3 data-ru="Ключевые преимущества" data-en="Key benefits">Key benefits</h3>
    <div class="card-grid">
      <div class="card"><strong data-ru="Чёткая речь" data-en="Clear audio">Clear audio</strong><div class="small" data-ru="Шумоподавление и надежная передача" data-en="Noise reduction & reliable transmission">Noise reduction & reliable transmission</div></div>
      <div class="card"><strong data-ru="Надёжность" data-en="Durability">Durability</strong><div class="small" data-ru="Прочные устройства для наружной установки" data-en="Rugged outdoor-grade devices">Rugged outdoor-grade devices</div></div>
      <div class="card"><strong data-ru="Интеграция" data-en="Integration">Integration</strong><div class="small" data-ru="Работа по SIP, ONVIF, легко подключается к PBX" data-en="SIP & ONVIF support, easy PBX integration">SIP & ONVIF support, easy PBX integration</div></div>
      <div class="card"><strong data-ru="Экономия" data-en="Cost saving">Cost saving</strong><div class="small" data-ru="Многофункциональные терминалы сокращают инвестиции" data-en="Multi-function terminals reduce capex">Multi-function terminals reduce capex</div></div>
    </div>
  </div>
</section>

<section class="section">
  <div class="container">
    <h3 data-ru="Популярные продукты для парковок" data-en="Popular parking products">Popular parking products</h3>
    <div class="products">
      <div class="product"><div data-ru="Модуль видео-интеркома" data-en="Video intercom module">Video intercom module</div></div>
      <div class="product"><div data-ru="IP-хорн (наружный)" data-en="IP horn (outdoor)">IP horn (outdoor)</div></div>
      <div class="product"><div data-ru="Шлюз RoIP" data-en="RoIP Gateway">RoIP Gateway</div></div>
      <div class="product"><div data-ru="Консоль оператора A320i" data-en="A320i console phone">A320i console phone</div></div>
    </div>
  </div>
</section>
"""

# Solutions page
solutions_content = """
<section>
  <h2 data-ru="Решения Fanvil" data-en="Fanvil Solutions">Fanvil Solutions</h2>
  <p class="small" data-ru="Мы предлагаем решения для промышленности, образования, розницы, гостиниц и парковок." data-en="We provide solutions for industrial, education, retail, hospitality and parking sectors.">We provide solutions for industrial, education, retail, hospitality and parking sectors.</p>
</section>
<section class="section">
  <h3 data-ru="Обзор решений" data-en="Solutions overview">Solutions overview</h3>
  <div class="card-grid">
    <div class="card"><strong data-ru="Промышленность" data-en="Industrial">Industrial</strong><div class="small" data-ru="Коммуникация в шумных условиях" data-en="Communication in noisy environments">Communication in noisy environments</div></div>
    <div class="card"><strong data-ru="Образование" data-en="Education">Education</strong><div class="small" data-ru="Безопасность кампусов" data-en="Campus safety">Campus safety</div></div>
    <div class="card"><strong data-ru="Розница" data-en="Retail">Retail</strong><div class="small" data-ru="Улучшение обслуживания клиентов" data-en="Improve customer service">Improve customer service</div></div>
    <div class="card"><strong data-ru="Паркинг" data-en="Parking">Parking</strong><div class="small" data-ru="Специальные решения для парковок" data-en="Specialized parking solutions">Specialized parking solutions</div></div>
  </div>
</section>
"""

# Parking page
parking_content = """
<section>
  <h2 data-ru="Решения для парковок" data-en="Parking Solutions">Parking Solutions</h2>
  <p class="small" data-ru="Детальная страница с архитектурой, продуктами и преимуществами для парковок." data-en="Detailed page covering topology, products and benefits for parking sites.">Detailed page covering topology, products and benefits for parking sites.</p>
</section>
<section class="section">
  <h3 data-ru="Топология системы" data-en="System topology">System topology</h3>
  <div class="card">
    <p data-ru="Компоненты: видео-интерком, шлюз RoIP, IP-колонки, A320i консоль, IP PBX/FDMS, мобильные приложения." data-en="Components: video intercoms, RoIP gateway, IP speakers, A320i console, IP PBX/FDMS, mobile apps.">Components: video intercoms, RoIP gateway, IP speakers, A320i console, IP PBX/FDMS, mobile apps.</p>
  </div>
</section>
<section class="section">
  <h3 data-ru="Сценарии применения" data-en="Use cases">Use cases</h3>
  <div class="card-grid">
    <div class="card"><strong data-ru="Въезд/Выезд" data-en="Entrance/Exit">Entrance/Exit</strong><div class="small" data-ru="Видео-интерком у шлагбаума, связь с центром управления." data-en="Video intercom at barrier, comms with control center.">Video intercom at barrier, comms with control center.</div></div>
    <div class="card"><strong data-ru="Стоянки" data-en="Parking area">Parking area</strong><div class="small" data-ru="IP-хорны и колонки для оповещений и рекламы." data-en="IP horns and speakers for announcements and promos.">IP horns and speakers for announcements and promos.</div></div>
    <div class="card"><strong data-ru="Технические сбои" data-en="Fault handling">Fault handling</strong><div class="small" data-ru="Silent alarms, quick operator response via console." data-en="Silent alarms, quick operator response via console.">Silent alarms, quick operator response via console.</div></div>
  </div>
</section>
<section class="section">
  <h3 data-ru="Преимущества для паркинга" data-en="Benefits for parking">Benefits for parking</h3>
  <ul>
    <li data-ru="Быстрая реакция охраны" data-en="Faster security response">Faster security response</li>
    <li data-ru="Снижение времени ожидания клиентов" data-en="Reduced customer waiting time">Reduced customer waiting time</li>
    <li data-ru="Устойчивость к погодным условиям" data-en="Weatherproof hardware">Weatherproof hardware</li>
  </ul>
</section>
"""

# About page
about_content = """
<section>
  <h2 data-ru="О компании Fanvil" data-en="About Fanvil">About Fanvil</h2>
  <p class="small" data-ru="Fanvil — мировой производитель A&V-IoT устройств и SIP-решений с более чем 20-летним опытом." data-en="Fanvil is a global provider of A&V-IoT devices and SIP solutions with 20+ years experience.">Fanvil is a global provider of A&V-IoT devices and SIP solutions with 20+ years experience.</p>
</section>
<section class="section">
  <h3 data-ru="Миссия" data-en="Mission">Mission</h3>
  <p class="small" data-ru="Повышать безопасность и эффективность коммуникаций через инновационные решения." data-en="To enhance safety and communication efficiency through innovative solutions.">To enhance safety and communication efficiency through innovative solutions.</p>
</section>
"""

# Contacts page with a simple form (no backend)
contacts_content = """
<section>
  <h2 data-ru="Контакты" data-en="Contacts">Contacts</h2>
  <div class="card-grid">
    <div class="card contact-box">
      <strong data-ru="Офис" data-en="Office">Office</strong>
      <div class="small" data-ru="Адрес: Shenzhen, China" data-en="Address: Shenzhen, China">Address: Shenzhen, China</div>
      <div class="small" data-ru="Тел: +86-755-2640-2199" data-en="Phone: +86-755-2640-2199">Phone: +86-755-2640-2199</div>
      <div class="small" data-ru="Email: sales@fanvil.com" data-en="Email: sales@fanvil.com">Email: sales@fanvil.com</div>
    </div>
    <div class="card contact-box">
      <strong data-ru="Форма запроса" data-en="Inquiry form">Inquiry form</strong>
      <form onsubmit="event.preventDefault(); alert((document.getElementById('name').value||'') + ' - form submitted (no server)');">
        <div style="margin:8px 0"><input id="name" placeholder='Name / Имя' style="width:100%;padding:8px;border-radius:6px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:var(--light)"></div>
        <div style="margin:8px 0"><input id="email" placeholder='Email' style="width:100%;padding:8px;border-radius:6px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:var(--light)"></div>
        <div style="margin:8px 0"><textarea id="msg" placeholder='Message / Сообщение' style="width:100%;padding:8px;border-radius:6px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:var(--light)"></textarea></div>
        <button class="cta" type="submit" data-ru="Отправить" data-en="Send">Send</button>
      </form>
    </div>
  </div>
</section>
"""

pages = {
    "index.html": build_page("Fanvil - Parking Solutions", index_content),
    "solutions.html": build_page("Fanvil - Solutions", solutions_content),
    "parking.html": build_page("Fanvil - Parking Solutions", parking_content),
    "about.html": build_page("Fanvil - About", about_content),
    "contacts.html": build_page("Fanvil - Contacts", contacts_content),
}

# Write files
for fname, content in pages.items():
    path = os.path.join(base, fname)
    with open(path, "w", encoding="utf-8") as f:
        f.write(content)

# Write separate CSS and JS files (for convenience though embedded CSS/JS already)
with open(os.path.join(base, "style.css"), "w", encoding="utf-8") as f:
    f.write(css)
with open(os.path.join(base, "main.js"), "w", encoding="utf-8") as f:
    f.write(js)

# Create zip
zip_path = "/mnt/data/fanvil_minisite.zip"
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as zf:
    for root, dirs, files in os.walk(base):
        for file in files:
            zf.write(os.path.join(root, file), arcname=os.path.join(os.path.relpath(root, base), file))
            
zip_path

