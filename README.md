<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Chelsea Margaretha – A little corner of the internet</title>
<meta name="claude:search" content="A personal portfolio styled as a pastel editorial magazine. Pages cover about me, a creative portfolio (writing, content creation, projects), a separate gaming journal for PUBG Mobile and Delta Force, a professional profile and contact links. Light and dark themes. Similar to a personal digital magazine or online journal.">
<meta name="description" content="Personal portfolio: stories, creative projects, a gaming journal and professional profile.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,500;1,9..144,300&family=DM+Sans:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{--bg:#F8F5F0;--surface:#EEDDE2;--accent:#D6B5BE;--soft:#E8E2F0;--muted:#6f6b75;--ink:#2b2830;--line:rgba(43,40,48,.14);
--serif:'Fraunces',Georgia,serif;--sans:'DM Sans',system-ui,sans-serif;color-scheme:light;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1d1b21;--surface:#2a2630;--accent:#d9a9b7;--soft:#3a3547;--muted:#a9a4b2;--ink:#efeaf2;--line:rgba(239,234,242,.16);color-scheme:dark}}
:root[data-theme="dark"]{--bg:#1d1b21;--surface:#2a2630;--accent:#d9a9b7;--soft:#3a3547;--muted:#a9a4b2;--ink:#efeaf2;--line:rgba(239,234,242,.16);color-scheme:dark}
*{box-sizing:border-box}html{height:100%;scroll-behavior:smooth;scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;min-height:100%;background:var(--bg);color:var(--ink);font:400 17px/1.65 var(--sans);transition:background .3s,color .3s}
a{color:inherit}h1,h2,h3{font-family:var(--serif);font-weight:300;line-height:1.08;margin:0;letter-spacing:-.01em}
h1{font-size:clamp(2.6rem,8vw,5.6rem)}h2{font-size:clamp(1.9rem,4.5vw,3rem)}h3{font-size:1.35rem;font-weight:500}
p{margin:0 0 1em;max-width:62ch}.wrap{max-width:1120px;margin:0 auto;padding:0 22px}
:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
header.top{position:sticky;top:0;z-index:20;background:var(--bg);border-bottom:1px solid var(--line);padding-top:env(safe-area-inset-top,0px)}
header.top .wrap{display:flex;align-items:center;justify-content:space-between;height:64px}
.mark{font:italic 300 1.5rem var(--serif);text-decoration:none}
nav ul{display:flex;gap:26px;list-style:none;margin:0;padding:0}
nav a{text-decoration:none;color:var(--muted);font-size:.95rem;padding:6px 0;border-bottom:1px solid transparent}
nav a:hover,nav a[aria-current=page]{color:var(--ink);border-color:var(--accent)}
.tools{display:flex;gap:6px}.ib{background:none;border:1px solid var(--line);color:var(--ink);width:40px;height:40px;border-radius:50%;cursor:pointer;display:grid;place-items:center;transition:background .2s}
.ib:hover{background:var(--soft)}#menu{display:none}
@media(max-width:760px){#menu{display:grid}nav{position:fixed;inset:calc(64px + env(safe-area-inset-top,0px)) 0 auto 0;background:var(--bg);border-bottom:1px solid var(--line);padding:10px 22px 22px;display:none}
nav.open{display:block}nav ul{flex-direction:column;gap:4px}nav a{display:block;padding:12px 0;font-size:1.1rem}}
main{min-height:70vh}.page{padding:64px 0 90px;animation:in .45s ease}@keyframes in{from{opacity:0}to{opacity:1}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important;scroll-behavior:auto!important}}
.kicker{color:var(--muted);font-size:.9rem;margin-bottom:14px}
.hero{display:grid;grid-template-columns:1.25fr .75fr;gap:48px;align-items:end}
@media(max-width:860px){.hero{grid-template-columns:1fr}}
.hero h1 em{font-style:italic;color:var(--accent)}
.portrait{aspect-ratio:4/5;background:var(--soft);border:1px solid var(--line);display:grid;place-items:center;text-align:center;color:var(--muted);font-size:.9rem;padding:20px;border-radius:200px 200px 6px 6px;overflow:hidden}
.portrait img{width:100%;height:100%;object-fit:cover}
.lead{font-size:1.2rem;margin-top:26px;color:var(--muted)}
.btn{display:inline-block;padding:12px 24px;border-radius:999px;border:1px solid var(--ink);text-decoration:none;font-weight:500;font-size:.95rem;background:none;color:var(--ink);cursor:pointer;transition:background .2s,color .2s}
.btn:hover{background:var(--ink);color:var(--bg)}.btn.fill{background:var(--accent);border-color:var(--accent);color:#2b2830}.btn.fill:hover{background:var(--ink);color:var(--bg);border-color:var(--ink)}
.row{display:flex;flex-wrap:wrap;gap:12px;margin-top:30px}
.sec{margin-top:84px}.sec>h2{margin-bottom:28px;padding-bottom:14px;border-bottom:1px solid var(--line)}
.feat{display:grid;grid-template-columns:1.4fr 1fr 1fr;gap:28px}
@media(max-width:860px){.feat{grid-template-columns:1fr}}
.card{text-decoration:none;display:block;cursor:pointer;background:none;border:0;padding:0;text-align:left;color:inherit;font:inherit;width:100%}
.cover{aspect-ratio:4/3;background:var(--soft);display:grid;place-items:center;color:var(--muted);font:italic 300 1.1rem var(--serif);overflow:hidden;transition:transform .35s}
.cover img{width:100%;height:100%;object-fit:cover}.card:hover .cover{transform:translateY(-4px)}
.card:nth-child(3n+2) .cover{background:var(--surface)}.card:nth-child(3n) .cover{background:var(--accent);color:#2b2830}
.card .meta{color:var(--muted);font-size:.85rem;margin:12px 0 4px}.card h3{margin-bottom:6px}.card p{font-size:.95rem;color:var(--muted)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(270px,1fr));gap:36px 28px}
.ctrl{display:flex;flex-wrap:wrap;gap:10px;margin:0 0 34px;align-items:center}
.chip{border:1px solid var(--line);background:none;color:var(--ink);border-radius:999px;padding:7px 16px;cursor:pointer;font:inherit;font-size:.9rem}
.chip[aria-pressed=true]{background:var(--ink);color:var(--bg);border-color:var(--ink)}
input[type=search]{flex:1 1 220px;border:1px solid var(--line);background:var(--surface);color:var(--ink);padding:10px 18px;border-radius:999px;font:inherit;font-size:.95rem}
.tags{display:flex;flex-wrap:wrap;gap:6px;margin-top:8px}.tags span{font-size:.78rem;background:var(--soft);padding:2px 10px;border-radius:999px;color:var(--muted)}
.time{border-left:1px solid var(--line);margin-left:6px}.time li{list-style:none;position:relative;padding:0 0 30px 28px}
.time li::before{content:"";position:absolute;left:-5px;top:9px;width:9px;height:9px;border-radius:50%;background:var(--accent)}
.time b{font-family:var(--serif);font-weight:500;font-size:1.15rem}.time small{display:block;color:var(--muted)}ul.time{padding:0}
.two{display:grid;grid-template-columns:1fr 1fr;gap:48px}@media(max-width:760px){.two{grid-template-columns:1fr}}
.ph{border:1px dashed var(--accent);padding:2px 8px;border-radius:4px}
.links{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:16px}
.links a{display:flex;gap:14px;align-items:center;padding:20px;border:1px solid var(--line);text-decoration:none;transition:background .2s,transform .2s}
.links a:hover{background:var(--soft);transform:translateX(4px)}.links small{display:block;color:var(--muted)}
.links svg,.ib svg{width:20px;height:20px;stroke:currentColor;fill:none;stroke-width:1.6;stroke-linecap:round;stroke-linejoin:round}
.facts{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:28px;color:var(--muted)}.facts b{display:block;font:300 2rem/1.2 var(--serif);color:var(--ink)}
.toc a{display:flex;justify-content:space-between;gap:20px;padding:20px 0;border-bottom:1px solid var(--line);text-decoration:none;transition:padding .25s}.toc a:hover{padding-left:12px;background:var(--soft)}
.toc b{font:500 1.3rem var(--serif)}.toc span{color:var(--muted);text-align:right;max-width:44ch}@media(max-width:640px){.toc a{flex-direction:column;gap:4px}.toc span{text-align:left}}
.pull{margin:0;padding:40px 0;font:italic 300 clamp(1.6rem,4vw,2.6rem)/1.25 var(--serif);max-width:26ch}.pull cite{display:block;margin-top:16px;font:400 .9rem var(--sans);color:var(--muted)}
.hero h1 em{color:#9c6676}@media(prefers-color-scheme:dark){:root:not([data-theme="light"]) .hero h1 em{color:var(--accent)}}:root[data-theme="dark"] .hero h1 em{color:var(--accent)}
.badge{display:inline-block;margin-bottom:22px;padding:6px 16px;border:1px solid var(--line);border-radius:999px;background:var(--surface);font-size:.88rem;color:var(--muted)}
.statcard{position:relative;margin:-40px 14px 0 auto;width:86%;background:#3b2a2e;color:#f5eeea;padding:6px 22px;box-shadow:6px 6px 0 var(--accent)}
.statcard div{display:flex;justify-content:space-between;gap:16px;align-items:center;padding:14px 0;border-bottom:1px solid rgba(255,255,255,.14)}.statcard div:last-child{border:0}
.statcard b{font:300 1.7rem/1 var(--serif);white-space:nowrap}.statcard span{font-size:.78rem;text-align:right;color:#d8c9c9;max-width:22ch;line-height:1.35}
.career{border-top:1px solid var(--line)}.cr{display:grid;grid-template-columns:130px 1fr;gap:24px;padding:28px 0;border-bottom:1px solid var(--line)}
.cr .yr{font:500 1.05rem var(--serif)}.cr small{display:block;color:var(--muted);margin:2px 0 10px}.cr p{margin-bottom:10px}@media(max-width:640px){.cr{grid-template-columns:1fr;gap:6px}}
.band{background:var(--surface);padding:70px 0;margin-top:-20px}.band h2{margin-bottom:6px}.band>.wrap>p{color:var(--muted)}
.rec{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:26px;margin-top:34px}.rc{background:var(--bg);padding:24px;transform:rotate(var(--r));box-shadow:0 10px 24px -12px rgba(0,0,0,.35)}.rc b{font:500 .95rem var(--serif);color:var(--muted)}.rc h3{margin:6px 0}.rc p{font-size:.92rem;color:var(--muted);margin:0}
footer{border-top:1px solid var(--line);padding:44px 0 60px;color:var(--muted);font-size:.9rem}
footer .wrap{display:flex;flex-wrap:wrap;justify-content:space-between;gap:16px}
#top{position:fixed;right:18px;bottom:calc(18px + env(safe-area-inset-bottom,0px));opacity:0;pointer-events:none;transition:opacity .25s;background:var(--bg);z-index:15}
#top.show{opacity:1;pointer-events:auto}
#lb{position:fixed;inset:0;background:rgba(20,18,24,.92);z-index:50;display:none;place-items:center;padding:24px}
#lb.open{display:grid}#lb .box{max-width:900px;width:100%;color:#efeaf2}#lb .media{aspect-ratio:16/9;background:#2a2630;display:grid;place-items:center;color:#a9a4b2;overflow:hidden}
#lb img,#lb iframe{width:100%;height:100%;object-fit:contain;border:0}#lb .ib{position:absolute;top:calc(16px + env(safe-area-inset-top,0px));right:16px;color:#efeaf2;border-color:#555}
.loading{padding:80px 0;color:var(--muted);font:italic 300 1.4rem var(--serif)}
/* Gaming: its own cinematic identity, dark in both themes */
.game{--bg:#1b1922;--surface:#27232f;--accent:#c9a7d6;--soft:#34303f;--muted:#a9a4b2;--ink:#efeaf2;--line:rgba(239,234,242,.15);background:var(--bg);color:var(--ink);margin-top:-1px}
.game .page{padding-top:56px}.game .hero2{padding:70px 0 40px;background:linear-gradient(180deg,#2a2438,#1b1922)}
.game .hero2 h1{font-style:italic}
.game .btn{border-color:#efeaf2;color:#efeaf2}.game .btn:hover{background:#efeaf2;color:#1b1922}
.game .card:nth-child(n) .cover{background:var(--surface);color:var(--muted)}
.game .cover{aspect-ratio:16/9;position:relative}.game .cover::after{content:"";position:absolute;inset:0;box-shadow:inset 0 -60px 60px -40px rgba(0,0,0,.5)}
</style>
</head>
<body>
<header class="top"><div class="wrap">
<a class="mark" href="#home" data-brand></a>
<nav id="nav" aria-label="Main"><ul>
<li><a href="#home">Home</a></li><li><a href="#about">About</a></li><li><a href="#creative">Creative</a></li><li><a href="#gaming">Gaming journal</a></li><li><a href="#professional">Professional</a></li><li><a href="#contact">Contact</a></li></ul></nav>
<div class="tools">
<button class="ib" id="theme" aria-label="Switch between light and dark mode"></button>
<button class="ib" id="menu" aria-label="Open menu" aria-expanded="false"></button></div>
</div></header>
<main id="app" tabindex="-1"></main>
<footer><div class="wrap"><span><span data-brand></span> – made by hand, one entry at a time.</span><span id="year"></span></div></footer>
<button class="ib" id="top" aria-label="Back to top"></button>
<div id="lb" role="dialog" aria-modal="true" aria-label="Media viewer"><button class="ib" id="lbx" aria-label="Close viewer"></button><div class="box"><div class="media" id="lbm"></div><h3 id="lbt" style="margin-top:16px"></h3><p id="lbd" style="color:#a9a4b2"></p><a id="lbl" class="btn" target="_blank" rel="noopener" style="display:none;color:#efeaf2;border-color:#efeaf2">Open original post</a></div></div>

<script>
/* =====================================================================
   CONTENT – edit only this block to update the whole site.
   Images: put a file in an /images folder and set cover:"images/name.jpg".
   Videos: set video:"YOUTUBE_ID" (the part after v= in a YouTube link).
   Anything marked "Placeholder" is not real information. Replace it.
   ===================================================================== */
const SITE = {
  name: "Chelsea Margaretha",
  tagline: "Stories, creativity, and the things that make me who I am.",
  headline: "Hello, welcome to my little corner of the internet.",
  subtitle: "A collection of stories, creativity, experiences, and everything that makes me who I am.",
  intro: "I’m an accounting graduate from Tuban, East Java. I coordinate events, tutor students, write stories, make short videos and keep a journal of the games I play.",
  portrait: "",                              // Add a photo: "images/portrait.jpg"
  about: "I studied accounting, but my days are wider than spreadsheets: events, teaching, writing and games all have a place here.",
  journey: "Placeholder: write your personal journey in your own words.",
  education: [
    {when:"2021 – 2025", title:"Bachelor of Accounting, Universitas Terbuka", note:"GPA 3.33. Courses included financial accounting, cost accounting, taxation and audit."},
    {when:"2018 – 2021", title:"Accounting & Financial Institution, SMK Negeri Rengel", note:"Competency test score 94/100."}
  ],
  milestones: [
    {when:"2018", title:"Flag raiser (Paskibra) for the 73rd Independence Day", note:"SMK Negeri Rengel."},
    {when:"2019", title:"Account Officer intern, KSPPS BMT BIM Plumpang", note:"July to November."},
    {when:"2024", title:"Event Coordinator, Festival Gemarikan, Tuban", note:"The event set a MURI Record for smoking 20,376 catfish."},
    {when:"2024", title:"Co-authored a paper on PUBG Mobile microtransactions", note:"Published on ResearchGate with Universitas Terbuka."},
    {when:"2025", title:"Graduated with a Bachelor of Accounting", note:"Universitas Terbuka."},
    {when:"2026", title:"Completed Basic H2S Hazard training", note:"OILGAS.ID, 26 January 2026."}
  ],
  interests: ["Writing fiction","Short-form video","Mobile and PC games","Teaching"],
  skills: ["Communication and public speaking","Team leadership","Event and large-scale activity coordination","Document management and administration","Credit analysis and financial management","Tax administration and budgeting","Microsoft Office and Google Workspace","MYOB Accounting","English (B1), Indonesian (native)"],
  teaching: [ {when:"2018 – now", title:"Volunteer private tutor", note:"Eight years of tutoring students across several grade levels."} ],
  career: [
    {when:"Now", title:"Marketing Specialist", org:"KSPPS BMT BIM Jawa Timur (as listed on LinkedIn)", note:"Placeholder: add a line about what you do here.", tags:["Marketing"]},
    {when:"2026", title:"Basic H2S Hazard training", org:"OILGAS.ID, 26 January 2026", note:"Completed the Basic H2S Hazard in Oil & Gas & Geothermal Operation course.", tags:["Safety","Certificate"]},
    {when:"2025", title:"Bachelor of Accounting", org:"Universitas Terbuka, 2021 – 2025", note:"Graduated with a GPA of 3.33, with work in cost accounting, taxation and audit.", tags:["Accounting","Degree"]},
    {when:"2024", title:"Event Coordinator, Festival Gemarikan", org:"Pemkab Tuban, September 2024", note:"Coordinated teams and field logistics for a government event that set a MURI Record. Covered by tubankab.go.id, Radar Tuban and JawaPos.", tags:["Events","Coordination","Government"]},
    {when:"2024", title:"Publication on PUBG Mobile microtransactions", org:"ResearchGate, with Andi Wawo, December 2024", note:"Analysed revenue recognition and valuation of virtual goods under IAS 38 and IFRS 15.", tags:["Research","Accounting"]},
    {when:"2024 – 2025", title:"Secretary", org:"Karang Taruna “Tunas Harapan”, Desa Bulurejo", note:"Wrote funding proposals to corporate sponsors including Pertamina, and handled official letters.", tags:["Writing","Community"]},
    {when:"2023", title:"Treasurer", org:"Karang Taruna “Tunas Harapan”, Desa Bulurejo", note:"Managed petty cash and spotted financial irregularities that led to an internal case being resolved.", tags:["Finance","Community"]},
    {when:"2020 – 2021", title:"Chairperson, ACI extracurricular club", org:"SMK Negeri Rengel", note:"Led school events, magazine publications, website content and seminars.", tags:["Leadership","Publishing"]},
    {when:"2019", title:"Account Officer Intern", org:"KSPPS BMT BIM Plumpang, July to November", note:"Checked financing eligibility through interviews and field visits, and prepared financing documents and installment records.", tags:["Credit","Documents"]},
    {when:"2018 – now", title:"Volunteer private tutor", org:"Independent", note:"Eight years of academic tutoring across several grade levels.", tags:["Teaching"]}
  ],
  recognition: [
    {when:"2024", title:"MURI Record", note:"Festival Gemarikan, Tuban, where I coordinated activities."},
    {when:"2021", title:"Competency test: 94/100", note:"Accounting & Financial Institution, SMK Negeri Rengel and Kemendikbud."},
    {when:"2020", title:"Kamp Kreatif SMK Indonesia", note:"Participant, rated “Baik” by Kemendikbud."}
  ],
  quote: "How could I possibly hate the thorns when they belong to the rose I cherish?",
  quoteSource: "From my TikTok bio",
  facts: [ {n:"8 years", t:"of volunteer tutoring across several grade levels"}, {n:"20,376", t:"catfish smoked at the MURI Record event I coordinated"}, {n:"1 paper", t:"on PUBG Mobile accounting, published on ResearchGate"} ],
  gallery: [],   // e.g. {src:"images/one.jpg", title:"Caption", text:"A few words"}
  recent: {title:"Completed H2S hazard training", text:"Finished the Basic H2S Hazard course from OILGAS.ID in January 2026."},
  links: {
    linkedin:"https://www.linkedin.com/in/chelsea-margaretha-1b530339b",
    instagram:"https://www.instagram.com/jimmystroid_",
    tiktok:"https://www.tiktok.com/@jimmyjummy_",
    email:"margarethac124@gmail.com",
    emailBusiness:"cmargaretha81@gmail.com",
    whatsapp:"https://wa.me/6282359130316"
  }
};
const PROJECTS = [  // category: Creative Writing | Content Creation | Personal Projects. Leave date "" if unknown.
  {title:"The Lie", category:"Creative Writing", date:"", cover:"", description:"An Indonesian-language enemies-to-lovers AU told in short posts on X.", link:""},
  {title:"ERROR 403: Access Denied", category:"Creative Writing", date:"", cover:"", description:"A chat-style AU in Indonesian, written as a Twitter timeline.", link:""},
  {title:"Mobile Legends fanfiction", category:"Creative Writing", date:"", cover:"", description:"In planning. An Indonesian-language fanfiction set in the world of Mobile Legends.", link:""},
  {title:"Placeholder character notes", category:"Creative Writing", date:"", cover:"", description:"Add character development notes or a story archive here.", link:""},
  {title:"Affiliate video: black shoulder bag", category:"Content Creation", date:"", cover