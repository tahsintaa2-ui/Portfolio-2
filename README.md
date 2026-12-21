# Portfolio-2
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Tahsin — Creator from Noakhali</title>
<meta name="claude:search" content="Personal creator portfolio of Tahsin from Noakhali, Bangladesh. Shows four channels he runs: a news page, an AI video page, a writing page and a super shop website, plus skills, education and contact links. Delta-inspired layout with river-line dividers and a ledger of projects.">
<meta name="description" content="Tahsin is a creator from Noakhali, Bangladesh. He runs a news page, an AI video page, a writing page and a super shop website.">
<meta property="og:title" content="Tahsin, creator from Noakhali">
<meta property="og:description" content="News, AI video and writing from Noakhali, Bangladesh.">
<meta property="og:type" content="website">
<link rel="icon" type="image/svg+xml" href="assets/favicon.svg">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,800&family=Source+Serif+4:ital,wght@0,400;0,600;1,400&display=swap">
<style>
:root{
  --bg:#EEF2EC; --ink:#10302F; --mute:#4B6764; --line:#10302F33; --panel:#DDE7E1; --accent:#E0A100; --river:#1F7A80;
  color-scheme:light;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){--bg:#0C2A2B;--ink:#EAF1EC;--mute:#9DB8B3;--line:#EAF1EC33;--panel:#123A3C;--accent:#F2B632;--river:#4CC3CC;color-scheme:dark}
}
:root[data-theme="dark"]{--bg:#0C2A2B;--ink:#EAF1EC;--mute:#9DB8B3;--line:#EAF1EC33;--panel:#123A3C;--accent:#F2B632;--river:#4CC3CC;color-scheme:dark}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Source Serif 4",Georgia,serif;font-size:18px;line-height:1.65}
.wrap{max-width:980px;margin:0 auto;padding:0 24px}
h1,h2,h3,.sans{font-family:"Bricolage Grotesque","Helvetica Neue",Arial,sans-serif}
a{color:inherit}
a:focus-visible,button:focus-visible{outline:3px solid var(--accent);outline-offset:3px}

header.top{display:flex;justify-content:space-between;align-items:center;padding:22px 0}
header.top b{font-family:"Bricolage Grotesque",sans-serif;font-weight:800;font-size:20px}
nav a{margin-left:20px;text-decoration:none;font-family:"Bricolage Grotesque",sans-serif;font-weight:500;font-size:15px;color:var(--mute)}
nav a:hover{color:var(--ink);text-decoration:underline;text-decoration-color:var(--accent);text-underline-offset:6px}

.hero{padding:56px 0 24px}
.hero h1{font-weight:800;font-size:clamp(76px,22vw,230px);line-height:.82;letter-spacing:-.045em;margin:0}
.hero p.lede{max-width:34ch;font-size:clamp(20px,3vw,26px);margin:28px 0 0;color:var(--ink)}
.hero .where{margin-top:14px;color:var(--mute);font-style:italic}

.river{display:block;width:100%;height:56px;margin:36px 0}
.river path{fill:none;stroke:var(--river);stroke-width:2}
.river path:nth-child(2){stroke:var(--accent);stroke-width:1.5}

section{padding:36px 0}
h2{font-size:clamp(30px,5vw,46px);font-weight:800;letter-spacing:-.02em;margin:0 0 24px;line-height:1.05}

.about{display:grid;grid-template-columns:1fr;gap:20px}
@media(min-width:760px){.about{grid-template-columns:200px 1fr}}
.about p{margin:0 0 14px;max-width:62ch}

/* Ledger of channels */
.ledger{border-top:2px solid var(--ink)}
.row{border-bottom:1px solid var(--line)}
.row button{all:unset;box-sizing:border-box;cursor:pointer;display:grid;grid-template-columns:1fr auto;align-items:baseline;gap:16px;width:100%;padding:20px 4px}
.row button:focus-visible{outline:3px solid var(--accent);outline-offset:-3px}
.row h3{margin:0;font-size:clamp(26px,4.6vw,44px);font-weight:800;letter-spacing:-.02em;line-height:1.05}
.row .kind{font-family:"Bricolage Grotesque",sans-serif;font-size:14px;color:var(--mute);text-align:right}
.row .more{display:grid;grid-template-rows:0fr;transition:grid-template-rows .3s ease}
.row.open .more{grid-template-rows:1fr}
.row .more>div{overflow:hidden}
.row .more p{margin:0 4px 22px;max-width:60ch;color:var(--ink)}
.row .more .tags{display:flex;flex-wrap:wrap;gap:8px;margin:-6px 4px 22px}
.tags span{border:1px solid var(--line);padding:2px 12px;border-radius:99px;font-size:14px;font-family:"Bricolage Grotesque",sans-serif}
.row.open h3{text-decoration:underline;text-decoration-color:var(--accent);text-decoration-thickness:5px;text-underline-offset:6px}
@media(prefers-reduced-motion:reduce){.row .more{transition:none}}

/* Skills as tide gauge */
.skills{display:grid;gap:14px;max-width:720px}
.sk{display:grid;grid-template-columns:150px 1fr;gap:16px;align-items:center;font-family:"Bricolage Grotesque",sans-serif;font-weight:500}
.sk .bar{height:14px;background:var(--panel);border-radius:99px;overflow:hidden}
.sk .bar i{display:block;height:100%;background:var(--river);border-radius:99px}
.sk span.note{grid-column:2;margin-top:-10px;font-family:"Source Serif 4",serif;font-size:15px;color:var(--mute);font-weight:400}
@media(max-width:560px){.sk{grid-template-columns:1fr}.sk span.note{grid-column:1;margin-top:-8px}}

.edu{background:var(--panel);padding:26px 28px;border-left:8px solid var(--accent);max-width:720px}
.edu h3{margin:0 0 4px;font-size:26px;font-weight:800}
.edu p{margin:0;color:var(--mute)}

.contact a.big{display:inline-block;font-family:"Bricolage Grotesque",sans-serif;font-weight:800;font-size:clamp(28px,6vw,56px);letter-spacing:-.02em;text-decoration:underline;text-decoration-color:var(--accent);text-decoration-thickness:6px;text-underline-offset:8px;margin-right:28px;line-height:1.3}
.contact a.big:hover{color:var(--river)}
footer{padding:48px 0 56px;color:var(--mute);font-size:15px;border-top:1px solid var(--line);margin-top:24px}
</style>
</head>
<body>
<div class="wrap">
  <header class="top">
    <b>Tahsin</b>
    <nav aria-label="Sections">
      <a href="#about">About</a><a href="#work">Work</a><a href="#skills">Skills</a><a href="#education">Education</a><a href="#contact">Contact</a>
    </nav>
  </header>

  <div class="hero">
    <h1>Tahsin</h1>
    <p class="lede">I run four pages that tell Bangladesh’s stories in words, news and moving pictures.</p>
    <p class="where">Writing from Noakhali, near the delta.</p>
  </div>

  <svg class="river" viewBox="0 0 960 56" preserveAspectRatio="none" aria-hidden="true">
    <path d="M0 22 C120 2, 200 44, 330 24 S560 4, 680 26 S860 46, 960 20"/>
    <path d="M0 36 C140 16, 240 54, 360 36 S580 18, 700 38 S880 54, 960 34"/>
  </svg>

  <section id="about">
    <h2>About</h2>
    <div class="about">
      <div class="sans" style="color:var(--mute);font-weight:500">Based in<br><b style="color:var(--ink);font-weight:800;font-size:22px">Noakhali</b></div>
      <div>
        <p>I am a creator who works across formats. I report national news in Bangla, make AI-generated videos, write for my own writing page, and run a website for a super shop.</p>
        <p>Each page has a different audience, but the job is the same: say it clearly and make it easy to share.</p>
      </div>
    </div>
  </section>

  <section id="work">
    <h2>Work</h2>
    <div class="ledger" id="ledger">
      <div class="row open">
        <button aria-expanded="true"><h3>News page</h3><span class="kind">Facebook, Bangla</span></button>
        <div class="more"><div>
          <p>A national news page. Every story becomes a 1080×1080 card, either a quote card with the speaker’s photo or a headline card, with a caption ready to post.</p>
          <div class="tags"><span>Quote cards</span><span>Headline cards</span><span>Captions</span></div>
        </div></div>
      </div>
      <div class="row">
        <button aria-expanded="false"><h3>AI video page</h3><span class="kind">9:16 reels, Bangla</span></button>
        <div class="more"><div>
          <p>Short vertical videos made with AI footage and voice-over. Formats include explainers, news and cinematic stories, each built to feel different from the last.</p>
          <div class="tags"><span>Explainer</span><span>News</span><span>Story</span></div>
        </div></div>
      </div>
      <div class="row">
        <button aria-expanded="false"><h3>Writing page</h3><span class="kind">Essays and posts</span></button>
        <div class="more"><div>
          <p>A page for longer writing. It is where ideas get room to breathe before they turn into cards or videos.</p>
          <div class="tags"><span>Writing</span><span>Ideas</span></div>
        </div></div>
      </div>
      <div class="row">
        <button aria-expanded="false"><h3>Super shop website</h3><span class="kind">Web</span></button>
        <div class="more"><div>
          <p>The online home of a super shop. I look after the website so customers can find products and the shop can keep it up to date.</p>
          <div class="tags"><span>Website</span><span>Retail</span></div>
        </div></div>
      </div>
    </div>
  </section>

  <section id="skills">
    <h2>Skills</h2>
    <div class="skills">
      <div class="sk"><span>Video making</span><div class="bar"><i style="width:82%"></i></div></div>
      <div class="sk"><span>News writing</span><div class="bar"><i style="width:88%"></i></div></div>
      <div class="sk"><span>Graphic cards</span><div class="bar"><i style="width:78%"></i></div></div>
      <div class="sk"><span>Web management</span><div class="bar"><i style="width:68%"></i></div></div>
    </div>
  </section>

  <section id="education">
    <h2>Education</h2>
    <div class="edu">
      <h3>National University</h3>
      <p>Economics, second year</p>
    </div>
  </section>

  <section id="contact" class="contact">
    <h2>Contact</h2>
    <a class="big" href="#">Facebook</a><a class="big" href="#">Email</a><a class="big" href="#">WhatsApp</a>
  </section>

  <footer>Tahsin, Noakhali, Bangladesh</footer>
</div>

<script>
document.querySelectorAll('.row button').forEach(function(b){
  b.addEventListener('click',function(){
    var row=b.parentElement, open=row.classList.contains('open');
    document.querySelectorAll('.row').forEach(function(r){r.classList.remove('open');r.querySelector('button').setAttribute('aria-expanded','false')});
    if(!open){row.classList.add('open');b.setAttribute('aria-expanded','true')}
  });
});
</script>
</body>
</html>
