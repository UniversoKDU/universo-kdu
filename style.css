:root{
  --bg:#070507;
  --panel:#120b10;
  --panel-2:#1c0f15;
  --text:#f4ece8;
  --muted:#b7a7a0;
  --red:#8b1024;
  --gold:#c09a54;
  --line:rgba(255,255,255,.12);
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;
  font-family:Georgia, 'Times New Roman', serif;
  background:
    radial-gradient(circle at 20% 0%, rgba(139,16,36,.32), transparent 35%),
    radial-gradient(circle at 80% 10%, rgba(192,154,84,.13), transparent 28%),
    var(--bg);
  color:var(--text);
}
a{color:inherit}
.site-header{
  position:sticky;top:0;z-index:20;
  display:flex;justify-content:space-between;align-items:center;
  padding:18px 6vw;
  background:rgba(7,5,7,.88);
  backdrop-filter:blur(14px);
  border-bottom:1px solid var(--line);
}
.brand{display:flex;gap:14px;align-items:center}
.sigil{
  width:52px;height:52px;border:1px solid var(--gold);
  display:grid;place-items:center;
  color:var(--gold);font-weight:bold;letter-spacing:2px;
}
.brand h1{margin:0;font-size:24px}
.brand p{margin:2px 0 0;color:var(--muted);font-size:13px;text-transform:uppercase;letter-spacing:2px}
nav{display:flex;gap:18px;flex-wrap:wrap}
nav a{text-decoration:none;color:var(--muted);font-size:14px}
nav a:hover{color:var(--gold)}
.hero{
  min-height:78vh;
  display:grid;grid-template-columns:1.35fr .65fr;gap:42px;
  align-items:center;
  padding:70px 6vw;
}
.eyebrow,.section-title p{
  color:var(--gold);text-transform:uppercase;letter-spacing:3px;font-size:12px;
}
.hero h2{
  font-size:clamp(48px,8vw,104px);
  line-height:.88;margin:12px 0 24px;
}
.hero-copy p{max-width:760px;color:var(--muted);font-size:19px;line-height:1.7}
.hero-actions{display:flex;gap:14px;margin-top:30px;flex-wrap:wrap}
.btn{
  text-decoration:none;padding:14px 22px;border:1px solid var(--line);
  text-transform:uppercase;letter-spacing:1.5px;font-size:12px;
}
.btn.primary{background:var(--red);border-color:var(--red)}
.btn.secondary{color:var(--gold);border-color:var(--gold)}
.hero-card{
  background:linear-gradient(145deg,var(--panel),var(--panel-2));
  border:1px solid var(--line);
  padding:28px;
  box-shadow:0 30px 80px rgba(0,0,0,.38);
}
.hero-card h3{color:var(--gold);margin-top:0}
.book-title{font-size:24px;color:var(--text)!important}
.text-link{color:var(--gold);text-decoration:none;border-bottom:1px solid var(--gold)}
.section{padding:72px 6vw;border-top:1px solid var(--line)}
.section-title h2{font-size:42px;margin:8px 0 30px}
.dark-panel{background:rgba(18,11,16,.68)}
.reading-grid,.book-grid,.character-grid{
  display:grid;grid-template-columns:repeat(4,1fr);gap:18px;
}
.reading-grid article,.character-grid article,.book-card{
  background:rgba(255,255,255,.035);
  border:1px solid var(--line);
  padding:22px;
}
.reading-grid span{color:var(--gold);font-size:13px;letter-spacing:2px}
.reading-grid p,.character-grid p,.faction-list p,.author p,.ashes p{color:var(--muted);line-height:1.65}
.cover{
  aspect-ratio:2/3;
  display:grid;place-items:center;
  background:linear-gradient(160deg,#260b13,#070507);
  border:1px solid rgba(192,154,84,.4);
  color:rgba(255,255,255,.35);
  margin-bottom:16px;
}
.book-card a{color:var(--gold);text-decoration:none}
.timeline{
  border-left:1px solid var(--gold);
  padding-left:28px;
  display:grid;gap:22px;
}
.timeline strong{color:var(--gold);font-size:24px}
.faction-list{
  display:grid;grid-template-columns:repeat(2,1fr);gap:18px;
}
.faction-list p{
  margin:0;padding:20px;border:1px solid var(--line);background:rgba(255,255,255,.03)
}
.ashes{
  background:
    linear-gradient(rgba(7,5,7,.72),rgba(7,5,7,.9)),
    radial-gradient(circle at center, rgba(139,16,36,.45), transparent 50%);
}
.ashes h2{font-size:54px;margin:8px 0}
footer{padding:26px 6vw;color:var(--muted);border-top:1px solid var(--line)}
@media(max-width:900px){
  .site-header{align-items:flex-start;gap:16px;flex-direction:column}
  .hero{grid-template-columns:1fr;padding-top:44px}
  .reading-grid,.book-grid,.character-grid,.faction-list{grid-template-columns:1fr}
}
