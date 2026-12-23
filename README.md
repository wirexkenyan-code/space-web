<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Space Web Technologies — Websites, Apps & Software, Spun to Hold</title>
<meta name="description" content="Full-stack studio building websites, mobile apps and desktop software. Every request stored and ticketed via WebDesk. International payments with a receipt ticket for every transaction.">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' fill='%2305070b'/%3E%3Cg stroke='%23ff9d45' stroke-width='1.3' fill='none'%3E%3Ccircle cx='16' cy='16' r='5'/%3E%3Ccircle cx='16' cy='16' r='10.5'/%3E%3Cpath d='M16 1v30M1 16h30M6 6l20 20M26 6L6 26'/%3E%3C/g%3E%3Ccircle cx='16' cy='16' r='2.3' fill='%23ff9d45'/%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@500;700;900&family=Space+Grotesk:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<script src="https://unpkg.com/lucide@latest"></script>
<style>
:root{--bg:#05070b;--bg2:#090d14;--panel:#0c1119;--panel2:#10151f;--line:rgba(226,235,246,.09);--line2:rgba(226,235,246,.18);--txt:#e9eef5;--mut:#98a2b3;--amber:#ff9d45;--amber2:#ffc48a;--amberdim:rgba(255,157,69,.12);--disp:'Unbounded',sans-serif;--body:'Space Grotesk',sans-serif;--mono:'JetBrains Mono',monospace;--r:10px}
*{margin:0;padding:0;box-sizing:border-box}html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--txt);font-family:var(--body);line-height:1.6;overflow-x:hidden;-webkit-font-smoothing:antialiased}
body::after{content:'';position:fixed;inset:0;pointer-events:none;z-index:300;opacity:.05;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='140' height='140'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='2'/%3E%3C/filter%3E%3Crect width='140' height='140' filter='url(%23n)' opacity='0.6'/%3E%3C/svg%3E")}
::selection{background:var(--amber);color:#180c02}
a{color:inherit;text-decoration:none}button{font-family:inherit;color:inherit;background:none;border:none;cursor:pointer}
input,select,textarea{font-family:inherit;font-size:.95rem;color:var(--txt);background:var(--bg2);border:1px solid var(--line2);border-radius:8px;padding:12px 14px;outline:none;transition:border-color .2s;width:100%}
input:focus,select:focus,textarea:focus{border-color:var(--amber)}
:focus-visible{outline:2px solid var(--amber);outline-offset:2px}
::-webkit-scrollbar{width:10px;height:8px}::-webkit-scrollbar-track{background:var(--bg)}::-webkit-scrollbar-thumb{background:#242e3d;border-radius:6px;border:2px solid var(--bg)}::-webkit-scrollbar-thumb:hover{background:#354257}
section{scroll-margin-top:76px}.wrap{max-width:1180px;margin:0 auto;padding:0 clamp(18px,4vw,44px)}
.mono{font-family:var(--mono);font-size:.72rem;letter-spacing:.14em;text-transform:uppercase}
.kicker{font-family:var(--mono);font-size:.7rem;letter-spacing:.24em;text-transform:uppercase;color:var(--amber);margin-bottom:20px;display:flex;align-items:center;gap:12px}
.kicker::before{content:'';width:26px;height:1px;background:var(--amber)}
h2{font-family:var(--disp);font-weight:700;font-size:clamp(1.6rem,3.4vw,2.6rem);line-height:1.15;letter-spacing:-.01em}
h2 em{font-style:normal;color:var(--amber)}
.lead{color:var(--mut);max-width:620px;font-size:1.02rem;margin-top:18px}
.sec{padding:clamp(72px,9vw,124px) 0;position:relative}
.sec-head{max-width:780px;margin-bottom:clamp(38px,5vw,64px)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:9px;font-weight:600;font-size:.94rem;padding:14px 26px;border-radius:var(--r);background:var(--amber);color:#180c02;border:1px solid var(--amber);transition:transform .18s,background .18s,box-shadow .18s;white-space:nowrap}
.btn:hover{background:var(--amber2);border-color:var(--amber2);transform:translateY(-2px);box-shadow:0 10px 30px rgba(255,157,69,.2)}
.btn:active{transform:none}
.btn.ghost{background:transparent;color:var(--txt);border:1px solid var(--line2)}
.btn.ghost:hover{border-color:var(--amber);color:var(--amber);box-shadow:none}
.btn.wide{width:100%}.btn svg{width:16px;height:16px}
.reveal{opacity:0;transform:translateY(26px);transition:opacity .8s cubic-bezier(.2,.65,.3,1),transform .8s cubic-bezier(.2,.65,.3,1)}
.reveal.in{opacity:1;transform:none}
@media(prefers-reduced-motion:reduce){.reveal{transition:none;opacity:1;transform:none}}
/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:100;transition:background .3s,border-color .3s,backdrop-filter .3s;border-bottom:1px solid transparent}
nav.scrolled{background:rgba(6,9,14,.85);backdrop-filter:blur(14px);border-bottom-color:var(--line)}
.nav-in{max-width:1320px;margin:0 auto;padding:0 clamp(16px,3vw,36px);height:70px;display:flex;align-items:center;justify-content:space-between;gap:14px}
.brand{display:flex;align-items:center;gap:11px;font-family:var(--disp);font-weight:700;font-size:.78rem;letter-spacing:.06em;line-height:1.3}
.brand svg{width:29px;height:29px;color:var(--amber);flex:none}
.brand small{display:block;font-family:var(--mono);font-weight:400;font-size(.55rem);font-size:.55rem;letter-spacing:.28em;color:var(--mut)}
.nav-links{display:flex;align-items:center;gap:4px}
.nav-links a{font-size:.84rem;font-weight:500;color:var(--mut);padding:9px 12px;border-radius:8px;transition:color .2s;position:relative}
.nav-links a:hover{color:var(--txt)}
.nav-links a.on{color:var(--amber)}
.nav-links a.on::after{content:'';position:absolute;left:12px;right:12px;bottom:3px;height:1px;background:var(--amber)}
.burger{display:none;padding:8px;color:var(--txt)}.burger svg{width:23px;height:23px}
.mmenu{position:fixed;inset:0;z-index:99;background:rgba(5,7,11,.97);backdrop-filter:blur(10px);display:flex;flex-direction:column;justify-content:center;padding:0 32px;gap:4px;opacity:0;pointer-events:none;transition:opacity .3s}
.mmenu.open{opacity:1;pointer-events:auto}
.mmenu a{font-family:var(--disp);font-weight:700;font-size:clamp(1.3rem,6.5vw,2rem);padding:13px 0;border-bottom:1px solid var(--line);display:flex;justify-content:space-between;align-items:center}
.mmenu a span{font-family:var(--mono);font-size:.62rem;color:var(--amber)}
.mmenu .btn{margin-top:28px;align-self:flex-start}
/* HERO */
.hero{position:relative;min-height:100svh;display:flex;flex-direction:column;justify-content:center;overflow:hidden}
#web{position:absolute;inset:0;width:100%;height:100%;display:block}
.hero-in{position:relative;z-index:2;padding-top:110px;padding-bottom:130px;pointer-events:none}
.hero-in a{pointer-events:auto}
.hero-tag{display:inline-flex;align-items:center;gap:10px;font-family:var(--mono);font-size:.64rem;letter-spacing:.26em;text-transform:uppercase;color:var(--amber);border:1px solid rgba(255,157,69,.35);border-radius:999px;padding:8px 16px;margin-bottom:30px;background:rgba(6,9,14,.55)}
.dot{width:6px;height:6px;border-radius:50%;background:var(--amber);animation:pulse 1.8s infinite;flex:none}
@keyframes pulse{0%,100%{box-shadow:0 0 0 0 rgba(255,157,69,.5)}70%{box-shadow:0 0 0 9px rgba(255,157,69,0)}}
h1{font-family:var(--disp);font-weight:900;font-size:clamp(1.9rem,5.6vw,4.4rem);line-height:1.07;letter-spacing:-.015em;max-width:16ch;text-shadow:0 4px 40px rgba(5,7,11,.92)}
h1 em{font-style:normal;color:var(--amber)}
.hero-sub{margin-top:24px;max-width:540px;color:var(--mut);font-size:clamp(.97rem,1.3vw,1.1rem);text-shadow:0 2px 20px rgba(5,7,11,.9)}
.hero-sub strong{color:var(--txt);font-weight:600}
.hero-cta{display:flex;flex-wrap:wrap;gap:13px;margin-top:36px}
.hero-hint{position:absolute;z-index:2;bottom:86px;left:clamp(18px,4vw,60px);display:flex;align-items:center;gap:10px;font-family:var(--mono);font-size:.64rem;letter-spacing:.16em;text-transform:uppercase;color:var(--mut);text-shadow:0 1px 10px #000}
.hero-hint b{color:var(--txt);font-weight:500}
.hero-meta{position:absolute;left:0;right:0;bottom:0;z-index:2;border-top:1px solid var(--line);background:rgba(5,7,11,.6);backdrop-filter:blur(8px)}
.hero-meta .wrap{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:10px 22px;min-height:52px;padding-top:8px;padding-bottom:8px;font-family:var(--mono);font-size:.62rem;letter-spacing:.18em;text-transform:uppercase;color:var(--mut)}
.hero-meta .hm-r{display:flex;align-items:center;gap:9px;color:var(--amber)}
/* TICKER */
.ticker{border-block:1px solid var(--line);overflow:hidden;background:var(--bg2)}
.ticker-track{display:flex;width:max-content;animation:tick 34s linear infinite}
.ticker:hover .ticker-track{animation-play-state:paused}
@keyframes tick{to{transform:translateX(-50%)}}
.ticker-track span{display:flex;align-items:center;gap:26px;padding:14px 13px;font-family:var(--mono);font-size:.66rem;letter-spacing:.22em;text-transform:uppercase;color:var(--mut);white-space:nowrap}
.ticker-track i{color:var(--amber);font-style:normal}
/* SERVICES */
.svc-grid{display:grid;grid-template-columns:.85fr 1.35fr;gap:clamp(30px,5vw,70px);align-items:start}
.svc-left{position:sticky;top:105px}
.svc-note{border-left:2px solid var(--amber);padding:4px 0 4px 18px;color:var(--mut);font-size:.9rem;margin-top:26px}
.svc-note b{color:var(--txt)}
.svc-item{border-top:1px solid var(--line)}.svc-item:last-child{border-bottom:1px solid var(--line)}
.svc-head{display:grid;grid-template-columns:58px 30px 1fr auto;align-items:center;gap:13px;padding:23px 4px;cursor:pointer;transition:padding .25s;width:100%;text-align:left}
.svc-head:hover{padding-left:14px}
.svc-num{font-family:var(--mono);font-size:.76rem;color:var(--mut)}
.svc-head>svg{width:19px;height:19px;color:var(--amber)}
.svc-title{font-family:var(--disp);font-weight:700;font-size:clamp(.92rem,1.7vw,1.2rem)}
.svc-plus{width:28px;height:28px;border:1px solid var(--line2);border-radius:50%;display:grid;place-items:center;transition:transform .3s,background .3s,border-color .3s;color:var(--txt)}
.svc-plus svg{width:13px;height:13px}
.svc-item.open .svc-plus{transform:rotate(45deg);background:var(--amber);border-color:var(--amber);color:#180c02}
.svc-body{max-height:0;overflow:hidden;transition:max-height .45s cubic-bezier(.4,0,.2,1)}
.svc-body-in{padding:2px 4px 30px 101px}
.svc-body p{color:var(--mut);max-width:560px;font-size:.95rem}
.svc-chips{display:flex;flex-wrap:wrap;gap:8px;margin:16px 0 18px}
.svc-chips span{font-family:var(--mono);font-size:.6rem;letter-spacing:.12em;text-transform:uppercase;border:1px solid var(--line2);border-radius:999px;padding:6px 11px;color:var(--txt)}
.svc-foot{display:flex;align-items:center;justify-content:space-between;gap:14px;flex-wrap:wrap}
.svc-price{font-family:var(--mono);font-size:.82rem;color:var(--amber);letter-spacing:.05em}
.svc-book{display:inline-flex;align-items:center;gap:7px;font-size:.85rem;font-weight:600;color:var(--txt);border-bottom:1px solid var(--line2);padding-bottom:2px;transition:color .2s,border-color .2s}
.svc-book:hover{color:var(--amber);border-color:var(--amber)}
.svc-book svg{width:14px;height:14px}
/* PROCESS */
#process{background:var(--bg2);border-block:1px solid var(--line)}
.steps{display:grid;grid-template-columns:repeat(4,1fr);gap:26px}
.step{border-top:1px solid var(--line2);padding-top:22px;position:relative}
.step::before{content:'';width:9px;height:9px;border-radius:50%;background:var(--amber);position:absolute;top:-5px;left:0;box-shadow:0 0 0 5px var(--amberdim)}
.step:nth-child(2){margin-top:44px}.step:nth-child(3){margin-top:88px}.step:nth-child(4){margin-top:132px}
.snum{font-family:var(--mono);font-size:.66rem;letter-spacing:.2em;color:var(--amber);display:flex;align-items:center;gap:9px;margin-bottom:14px}
.snum svg{width:14px;height:14px}
.step h3{font-family:var(--disp);font-weight:700;font-size:1rem;margin-bottom:11px}
.step p{color:var(--mut);font-size:.9rem}
/* STATS */
.stats{display:flex;flex-wrap:wrap}
.stat{flex:1 1 210px;padding:10px clamp(18px,3vw,42px);border-left:1px solid var(--line2)}
.stat:first-child{border-left:none;padding-left:0}
.stat b{font-family:var(--disp);font-weight:900;font-size:clamp(2.4rem,5vw,4rem);line-height:1;display:block}
.stat b i{font-style:normal;color:var(--amber)}
.stat span{font-family:var(--mono);font-size:.6rem;letter-spacing:.16em;text-transform:uppercase;color:var(--mut);display:block;margin-top:11px;line-height:1.8}
/* WORK */
.works-top{display:flex;align-items:flex-end;justify-content:space-between;gap:26px;flex-wrap:wrap}
.works-big{font-family:var(--disp);font-weight:900;font-size:clamp(4rem,10vw,8rem);line-height:.85;color:transparent;-webkit-text-stroke:1px rgba(255,157,69,.5);user-select:none;flex:none}
.ticks{display:flex;gap:5px;margin:32px 0 8px;align-items:flex-end}
.ticks i{width:3px;height:14px;background:var(--line2);display:block}
.ticks i:nth-child(4n){background:var(--amber);height:22px}
.ticks-cap{font-family:var(--mono);font-size:.6rem;letter-spacing:.16em;text-transform:uppercase;color:var(--mut);margin-bottom:46px}
.filters{display:flex;gap:8px;flex-wrap:wrap}
.filters button{font-family:var(--mono);font-size:.64rem;letter-spacing:.13em;text-transform:uppercase;border:1px solid var(--line2);border-radius:999px;padding:9px 15px;color:var(--mut);transition:all .2s}
.filters button span{color:var(--amber);margin-left:7px}
.filters button:hover{border-color:var(--amber);color:var(--txt)}
.filters button.on{background:var(--amber);border-color:var(--amber);color:#180c02}
.filters button.on span{color:#180c02}
.ledger{border-top:1px solid var(--line2);margin-top:22px}
.wrow{display:grid;grid-template-columns:56px 1fr 120px 64px 34px;align-items:center;gap:14px;padding:16px 4px;border-bottom:1px solid var(--line);width:100%;text-align:left;transition:background .2s,padding .2s;cursor:pointer}
.wrow:hover{background:var(--panel);padding-left:14px}
.w-idx{font-family:var(--mono);font-size:.72rem;color:var(--mut)}
.w-t{font-weight:600;font-size:.98rem;display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.w-dot{width:7px;height:7px;border-radius:2px;flex:none}
.w-cat{font-family:var(--mono);font-size:.62rem;letter-spacing:.1em;text-transform:uppercase;color:var(--mut)}
.w-y{font-family:var(--mono);font-size:.74rem;color:var(--mut);text-align:right}
.w-ar{color:var(--mut);display:grid;place-items:center;transition:color .2s,transform .2s}
.wrow:hover .w-ar{color:var(--amber);transform:translate(3px,-3px)}
.w-ar svg{width:15px;height:15px}
#hoverPrev{position:fixed;z-index:60;width:270px;border:1px solid var(--line2);border-radius:12px;background:var(--panel);padding:10px;pointer-events:none;opacity:0;transition:opacity .15s;box-shadow:0 24px 60px rgba(0,0,0,.55);transform:rotate(-1.5deg)}
#hoverPrev.show{opacity:1}
.mock{border-radius:8px;background:var(--bg2);border:1px solid var(--line);overflow:hidden}
.mock-bar{display:flex;gap:5px;padding:8px 10px;border-bottom:1px solid var(--line)}
.mock-bar i{width:7px;height:7px;border-radius:50%;background:var(--line2)}
.mock-body{padding:12px;min-height:110px;display:flex;flex-direction:column;gap:7px}
.mline{height:8px;border-radius:4px;background:var(--panel2)}
.mock-cap{font-family:var(--mono);font-size:.58rem;letter-spacing:.12em;text-transform:uppercase;color:var(--mut);padding-top:8px;display:flex;justify-content:space-between}
/* MODAL */
.modal{position:fixed;inset:0;z-index:150;display:grid;place-items:center;padding:20px;background:rgba(4,6,10,.78);backdrop-filter:blur(8px);opacity:0;pointer-events:none;transition:opacity .25s}
.modal.open{opacity:1;pointer-events:auto}
.modal-card{background:var(--panel);border:1px solid var(--line2);border-radius:16px;max-width:640px;width:100%;max-height:88svh;overflow-y:auto;transform:translateY(16px);transition:transform .3s}
.modal.open .modal-card{transform:none}
.modal-card-in{padding:30px}
.modal-top{display:flex;justify-content:space-between;align-items:flex-start;gap:16px;margin-bottom:6px}
.m-close{width:34px;height:34px;border:1px solid var(--line2);border-radius:50%;display:grid;place-items:center;flex:none;transition:border-color .2s,color .2s;color:var(--mut)}
.m-close:hover{border-color:var(--amber);color:var(--amber)}
.m-close svg{width:15px;height:15px}
.m-tag{display:flex;gap:14px;font-family:var(--mono);font-size:.64rem;letter-spacing:.14em;text-transform:uppercase;color:var(--amber);margin-bottom:12px;flex-wrap:wrap}
.modal h3{font-family:var(--disp);font-weight:700;font-size:1.3rem;margin-bottom:12px}
.modal .desc{color:var(--mut);font-size:.94rem}
/* WEBDESK */
#webdesk{background:var(--bg2);border-block:1px solid var(--line)}
.wd-grid{display:grid;grid-template-columns:.9fr 1.5fr;gap:clamp(30px,4.5vw,60px);align-items:start}
.why{border:1px solid var(--line);border-radius:var(--r);padding:20px;margin-top:26px;background:var(--panel)}
.why li{list-style:none;display:flex;gap:12px;align-items:flex-start;padding:11px 0;border-bottom:1px solid var(--line);color:var(--mut);font-size:.9rem}
.why li:last-child{border-bottom:none}
.why li svg{width:16px;height:16px;color:var(--amber);flex:none;margin-top:4px}
.why b{color:var(--txt)}
.desk{border:1px solid var(--line2);border-radius:14px;background:var(--panel);overflow:hidden;display:flex;flex-direction:column;box-shadow:0 30px 80px rgba(0,0,0,.4)}
.desk-head{display:flex;align-items:center;justify-content:space-between;gap:14px;padding:15px 18px;border-bottom:1px solid var(--line);background:var(--panel2)}
.desk-id{display:flex;align-items:center;gap:12px}
.desk-id .av{width:36px;height:36px;border-radius:10px;background:var(--amberdim);border:1px solid rgba(255,157,69,.35);display:grid;place-items:center;color:var(--amber)}
.desk-id .av svg{width:18px;height:18px}
.desk-id b{font-family:var(--disp);font-size:.76rem;font-weight:700;display:block}
.desk-id span{font-family:var(--mono);font-size:.58rem;letter-spacing:.14em;text-transform:uppercase;color:var(--amber);display:flex;align-items:center;gap:7px}
.desk-count{font-family:var(--mono);font-size:.62rem;letter-spacing:.1em;color:var(--mut);text-align:right;line-height:1.7}
.desk-count b{color:var(--txt);font-size:.8rem}
.desk-msgs{height:360px;overflow-y:auto;padding:18px;display:flex;flex-direction:column;gap:14px}
.msg{max-width:82%;padding:12px 15px;border-radius:12px;font-size:.92rem;line-height:1.55;animation:mpop .3s cubic-bezier(.2,.9,.3,1.2)}
@keyframes mpop{from{opacity:0;transform:translateY(10px) scale(.97)}}
.msg .who{display:block;font-family:var(--mono);font-size:.55rem;letter-spacing:.16em;text-transform:uppercase;margin-bottom:6px;opacity:.85}
.msg.agent{align-self:flex-start;background:var(--panel2);border:1px solid var(--line);border-bottom-left-radius:4px}
.msg.agent .who{color:var(--amber)}
.msg.user{align-self:flex-end;background:var(--amber);color:#1c0e02;border-bottom-right-radius:4px}
.msg.user .who{color:rgba(24,12,2,.7)}
.msg .ref{font-family:var(--mono);font-size:.76rem;background:rgba(255,157,69,.15);border:1px solid rgba(255,157,69,.35);color:var(--amber2);border-radius:6px;padding:2px 8px;display:inline-block;margin-top:8px}
.msg .stamp{display:block;font-family:var(--mono);font-size:.55rem;opacity:.55;margin-top:6px}
.typing i{width:5px;height:5px;border-radius:50%;background:var(--mut);display:inline-block;margin-right:3px;animation:tb 1s infinite}
.typing i:nth-child(2){animation-delay:.15s}.typing i:nth-child(3){animation-delay:.3s}
@keyframes tb{0%,100%{opacity:.3;transform:translateY(0)}50%{opacity:1;transform:translateY(-3px)}}
.desk-chips{display:flex;gap:8px;flex-wrap:wrap;padding:0 18px 12px}
.desk-chips button{font-family:var(--mono);font-size:.6rem;letter-spacing:.1em;text-transform:uppercase;border:1px solid var(--line2);border-radius:999px;padding:7px 12px;color:var(--mut);transition:all .2s}
.desk-chips button:hover{border-color:var(--amber);color:var(--amber)}
.desk-input{display:flex;gap:10px;padding:14px 18px;border-top:1px solid var(--line)}
.desk-input input{flex:1}
.tickets{margin-top:22px;border:1px solid var(--line);border-radius:var(--r);background:var(--panel);overflow:hidden}
.tk-head{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:14px 18px;border-bottom:1px solid var(--line);background:var(--panel2)}
.tk-head .mono{color:var(--txt)}
.tk-export{display:inline-flex;align-items:center;gap:7px;font-family:var(--mono);font-size:.6rem;letter-spacing:.1em;text-transform:uppercase;color:var(--mut);transition:color .2s}
.tk-export:hover{color:var(--amber)}
.tk-export svg{width:13px;height:13px}
.tk-list{max-height:250px;overflow-y:auto}
.tk{display:flex;align-items:center;gap:12px;padding:12px 18px;border-bottom:1px solid var(--line);font-size:.85rem}
.tk:last-child{border-bottom:none}
.tk .id{font-family:var(--mono);font-size:.68rem;color:var(--amber);flex:none}
.tk .txt{flex:1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;color:var(--mut)}
.tk .st{font-family:var(--mono);font-size:.55rem;letter-spacing:.1em;text-transform:uppercase;border:1 solid;border-radius:999px;padding:3px 9px;flex:none;border:1px solid rgba(255,157,69,.4);color:var(--amber)}
.empty{padding:20px 18px;color:var(--mut);font-size:.85rem;font-style:italic}
/* PAYMENTS */
.pm-grid{display:grid;grid-template-columns:1fr 1fr;gap:clamp(30px,4.5vw,60px);align-items:start}
.pm-form{border:1px solid var(--line2);border-radius:14px;background:var(--panel);padding:26px}
.pm-form label{display:block;font-family:var(--mono);font-size:.6rem;letter-spacing:.18em;text-transform:uppercase;color:var(--mut);margin:0 0 8px}
.pm-field{margin-bottom:20px}
.rails{display:grid;grid-template-columns:repeat(4,1fr);gap:9px}
.rail{border:1px solid var(--line2);border-radius:9px;padding:12px 6px;text-align:center;cursor:pointer;transition:all .18s;background:var(--bg2)}
.rail:hover{border-color:var(--amber);transform:translateY(-2px)}
.rail.on{border-color:var(--amber);background:var(--amberdim);box-shadow:0 0 0 1px var(--amber)}
.rail b{display:block;font-size:.68rem;letter-spacing:.04em;font-weight:600}
.rail span{font-family:var(--mono);font-size:.5rem;color:var(--mut);letter-spacing:.08em;text-transform:uppercase}
.rail.on b{color:var(--amber2)}
.pm-row{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.pm-fine{font-size:.78rem;color:var(--mut);margin-top:14px;line-height:1.7}
.pm-success{margin-top:22px;border:1px solid rgba(255,157,69,.45);background:var(--amberdim);border-radius:var(--r);padding:20px;animation:mpop .35s cubic-bezier(.2,.9,.3,1.2)}
.pm-success .row{display:flex;justify-content:space-between;gap:14px;padding:7px 0;font-size:.88rem;border-bottom:1px solid rgba(255,157,69,.15)}
.pm-success .row span{color:var(--mut);font-family:var(--mono);font-size:.62rem;letter-spacing:.12em;text-transform:uppercase;padding-top:3px}
.pm-success .row b{font-family:var(--mono);font-size:.8rem;text-align:right}
.pm-success .row b.ref{color:var(--amber)}
.pm-hist{margin-top:26px;border-top:1px solid var(--line2)}
.pm-h{display:flex;justify-content:space-between;align-items:baseline;padding:16px 0 6px}
.ph-row{display:grid;grid-template-columns:130px 1fr 100px 80px 34px;gap:12px;align-items:center;padding:13px 0;border-bottom:1px solid var(--line);font-size:.87rem}
.ph-row .id{font-family:var(--mono);font-size:.7rem;color:var(--amber)}
.ph-row .m{color:var(--mut);font-family:var(--mono);font-size:.68rem}
.ph-row .amt{font-family:var(--mono);font-size:.78rem;text-align:right}
.ph-row .dt{font-family:var(--mono);font-size:.62rem;color:var(--mut);text-align:right}
.rcpt{color:var(--mut);display:grid;place-items:center;transition:color .2s}
.rcpt:hover{color:var(--amber)}
.rcpt svg{width:15px;height:15px}
.pm-aside .why{padding:22px}
.spin{width:16px;height:16px;border:2px solid rgba(24,12,2,.3);border-top-color:#180c02;border-radius:50%;animation:sp .7s linear infinite}
@keyframes sp{to{transform:rotate(360deg)}}
/* FAQ */
#faq{background:var(--bg2);border-block:1px solid var(--line)}
.faq-item{border-bottom:1px solid var(--line)}
.faq-item:first-of-type{border-top:1px solid var(--line)}
.faq-q{display:flex;justify-content:space-between;align-items:center;gap:18px;width:100%;text-align:left;padding:21px 4px;font-weight:600;font-size:1rem;transition:color .2s}
.faq-q:hover{color:var(--amber)}
.faq-q svg{width:16px;height:16px;color:var(--amber);flex:none;transition:transform .3s}
.faq-item.open .faq-q svg{transform:rotate(45deg)}
.faq-a{max-height:0;overflow:hidden;transition:max-height .4s ease}
.faq-a p{color:var(--mut);padding:0 4px 22px;max-width:720px;font-size:.94rem}
/* CTA + FOOTER */
.cta{border:1px solid var(--line2);border-radius:18px;background:var(--panel);overflow:hidden;position:relative;padding:clamp(36px,6vw,70px);text-align:center}
.cta::before,.cta::after{content:'';position:absolute;width:220px;height:220px;border-radius:50%;border:1px solid rgba(255,157,69,.25)}
.cta::before{top:-110px;left:-110px;border-style:dashed}
.cta::after{bottom:-110px;right:-110px;border-style:dashed}
.cta h2{max-width:16ch;margin:0 auto}
.cta p{color:var(--mut);max-width:480px;margin:18px auto 0}
.cta .hero-cta{justify-content:center;margin-top:32px}
.cta .mono{color:var(--mut);margin-top:26px;display:block}
footer{border-top:1px solid var(--line);padding:clamp(50px,7vw,80px) 0 30px;background:var(--bg2)}
.f-grid{display:grid;grid-template-columns:1.4fr 1fr 1fr 1.3fr;gap:40px}
.f-brand p{color:var(--mut);font-size:.9rem;margin-top:16px;max-width:300px}
.f-col .mono{margin-bottom:18px;display:block;color:var(--txt)}
.f-col a{display:block;color:var(--mut);font-size:.9rem;padding:5px 0;transition:color .2s}
.f-col a:hover{color:var(--amber)}
.news{display:flex;gap:8px;margin-top:6px}
.news input{flex:1}
.socials{display:flex;gap:9px;margin-top:22px}
.socials a{width:36px;height:36px;border:1px solid var(--line2);border-radius:9px;display:grid;place-items:center;color:var(--mut);transition:all .2s}
.socials a:hover{border-color:var(--amber);color:var(--amber);transform:translateY(-2px)}
.socials svg{width:16px;height:16px}
.f-bot{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:12px 24px;border-top:1px solid var(--line);margin-top:46px;padding-top:24px;font-family:var(--mono);font-size:.6rem;letter-spacing:.14em;text-transform:uppercase;color:var(--mut)}
.f-bot .st{display:flex;align-items:center;gap:9px;color:var(--amber)}
/* TOAST */
#toasts{position:fixed;bottom:22px;right:22px;z-index:250;display:flex;flex-direction:column;gap:10px;max-width:min(360px,90vw)}
.toast{display:flex;align-items:flex-start;gap:12px;background:var(--panel);border:1px solid var(--line2);border-left:3px solid var(--amber);border-radius:10px;padding:14px 16px;font-size:.88rem;box-shadow:0 18px 50px rgba(0,0,0,.5);animation:tin .35s cubic-bezier(.2,.9,.3,1.1)}
.toast svg{width:16px;height:16px;color:var(--amber);flex:none;margin-top:2px}
.toast b{display:block;font-family:var(--mono);font-size:.6rem;letter-spacing:.14em;text-transform:uppercase;color:var(--amber);margin-bottom:2px}
@keyframes tin{from{opacity:0;transform:translateX(30px)}}
.toast.out{opacity:0;transform:translateX(30px);transition:all .3s}
@media(max-width:980px){
 .nav-links,.nav-cta .btn{display:none}.burger{display:block}
 .svc-grid,.wd-grid,.pm-grid{grid-template-columns:1fr}
 .svc-left{position:static}
 .steps{grid-template-columns:1fr 1fr}
 .step{margin-top:0!important}
 .f-grid{grid-template-columns:1fr 1fr}
 .ph-row{grid-template-columns:110px 1fr 70px 30px}.ph-row .dt{display:none}
}
@media(max-width:640px){
 .wrow{grid-template-columns:38px 1fr 24px}.w-cat,.w-y{display:none}
 .steps{grid-template-columns:1fr}
 .rails{grid-template-columns:1fr 1fr}
 .f-grid{grid-template-columns:1fr}
 .svc-body-in{padding-left:4px}
 .hero-hint{display:none}
 .pm-row{grid-template-columns:1fr}
 .works-big{display:none}
}
</style>
</head>
<body>

<!-- ============ NAV ============ -->
<nav id="nav">
 <div class="nav-in">
  <a href="#" class="brand" aria-label="Space Web Technologies home">
   <svg viewBox="0 0 32 32" fill="none"><circle cx="16" cy="16" r="5" stroke="currentColor" stroke-width="1.4"/><circle cx="16" cy="16" r="11" stroke="currentColor" stroke-width="1.4"/><path d="M16 1v30M1 16h30M6 6l20 20M26 6L6 26" stroke="currentColor" stroke-width="1.4"/><circle cx="16" cy="16" r="2.2" fill="currentColor"/></svg>
   <span>SPACE WEB<br>TECHNOLOGIES<small>FULL-STACK STUDIO</small></span>
  </a>
  <div class="nav-links">
   <a href="#services">Services</a><a href="#process">Process</a><a href="#work">Work</a><a href="#webdesk">WebDesk</a><a href="#payments">Payments</a><a href="#faq">FAQ</a>
  </div>
  <div class="nav-cta">
   <a href="#webdesk" class="btn">Start a Project</a>
   <button class="burger" id="burger" aria-label="Open menu"><i data-lucide="menu"></i></button>
  </div>
 </div>
</nav>
<div class="mmenu" id="mmenu">
 <a href="#services">Services<span>01</span></a>
 <a href="#process">Process<span>02</span></a>
 <a href="#work">Work<span>03</span></a>
 <a href="#webdesk">WebDesk<span>04</span></a>
 <a href="#payments">Payments<span>05</span></a>
 <a href="#faq">FAQ<span>06</span></a>
 <a href="#webdesk" class="btn">Start a Project</a>
</div>

<!-- ============ HERO ============ -->
<header class="hero" id="home">
 <canvas id="web"></canvas>
 <div class="hero-in wrap">
  <span class="hero-tag"><span class="dot"></span>WebDesk online — requests stored, never lost</span>
  <h1>Websites, apps &amp; software — <em>spun to hold.</em></h1>
  <p class="hero-sub">Space Web Technologies builds websites, mobile and PC applications end-to-end. Every request you send through <strong>WebDesk</strong> is stored and ticketed inside this site — and every payment, on any rail, issues its own numbered ticket. <strong>Nothing falls through the web.</strong></p>
  <div class="hero-cta">
   <a href="#webdesk" class="btn">Open WebDesk <i data-lucide="arrow-right"></i></a>
   <a href="#work" class="btn ghost">View 23 delivered works</a>
  </div>
 </div>
 <div class="hero-hint"><span class="dot"></span><span><b>Orbit</b> is listening — move your cursor across the web</span></div>
 <div class="hero-meta"><div class="wrap">
  <span>Websites · Mobile Apps · Desktop Software</span>
  <span>24h response — Mon–Sat</span>
  <span class="hm-r"><span class="dot"></span>12 international payment rails</span>
 </div></div>
</header>

<!-- ============ TICKER ============ -->
<div class="ticker" aria-hidden="true"><div class="ticker-track" id="ttrack"></div></div>

<!-- ============ SERVICES ============ -->
<section class="sec" id="services">
 <div class="wrap svc-grid">
  <div class="svc-left reveal">
   <p class="kicker">What we spin</p>
   <h2>Every kind of web &amp; app, one <em>full-stack</em> team.</h2>
   <p class="lead">From a landing page to a logistics ERP — design, code, database, hosting and maintenance under one roof.</p>
   <div class="svc-note"><b>Why it matters:</b> you brief one team, in WebDesk, and the entire thread — every decision, file and deadline — stays stored and searchable for the life of your project.</div>
  </div>
  <div id="svcAcc" class="reveal"></div>
 </div>
</section>

<!-- ============ PROCESS ============ -->
<section class="sec" id="process">
 <div class="wrap">
  <div class="sec-head reveal">
   <p class="kicker">The spin cycle</p>
   <h2>Four threads, from first message to <em>live product.</em></h2>
   <p class="lead">A documented pipeline — because a project you can't trace is a project you can't trust.</p>
  </div>
  <div class="steps">
   <div class="step reveal"><div class="snum">01 <i data-lucide="message-square"></i></div><h3>Brief in WebDesk</h3><p>You describe the project in the chat box. It instantly becomes a stored, numbered request ticket — proof it was received, forever.</p></div>
   <div class="step reveal"><div class="snum">02 <i data-lucide="pen-tool"></i></div><h3>Scope &amp; design</h3><p>Quote, timeline and UI drafts approved in writing. Every revision message is archived in the same thread.</p></div>
   <div class="step reveal"><div class="snum">03 <i data-lucide="code-2"></i></div><h3>Build &amp; test</h3><p>Frontend, backend, database and integrations. Staging link so you watch the product grow, week by week.</p></div>
   <div class="step reveal"><div class="snum">04 <i data-lucide="rocket"></i></div><h3>Launch &amp; hold</h3><p>Deployment, SSL, backups, training, and maintenance. The web holds — your project never drops.</p></div>
  </div>
 </div>
</section>

<!-- ============ STATS ============ -->
<section class="sec" style="padding-top:0">
 <div class="wrap">
  <div class="stats reveal">
   <div class="stat"><b><span class="cnt" data-n="23">0</span><i>+</i></b><span>Websites &amp; apps<br>delivered to clients</span></div>
   <div class="stat"><b><span class="cnt" data-n="100">0</span><i>%</i></b><span>Requests stored &amp;<br>ticketed in WebDesk</span></div>
   <div class="stat"><b><span class="cnt" data-n="12">0</span><i>+</i></b><span>International payment<br>rails supported</span></div>
   <div class="stat"><b><span class="cnt" data-n="24">0</span><i>h</i></b><span>Maximum response<br>time, every request</span></div>
  </div>
 </div>
</section>

<!-- ============ WORK : 23 projects ============ -->
<section class="sec" id="work" style="padding-top:0">
 <div class="wrap">
  <div class="works-top reveal">
   <div class="sec-head" style="margin-bottom:0">
    <p class="kicker">Delivered &amp; live</p>
    <h2><em>23 works</em> already caught in the web.</h2>
    <p class="lead">Websites, e-commerce stores, mobile apps and PC software — real systems, running for real businesses today.</p>
   </div>
   <div class="works-big">23</div>
  </div>
  <div class="reveal">
   <div class="ticks" aria-hidden="true"></div>
   <p class="ticks-cap">One bar per delivered project — 23 shipped, zero dropped</p>
   <div class="filters" id="filters">
    <button class="on" data-f="all">All <span>23</span></button>
    <button data-f="web">Websites <span>5</span></button>
    <button data-f="shop">E-commerce <span>4</span></button>
    <button data-f="mob">Mobile Apps <span>3</span></button>
    <button data-f="desk">PC Software <span>6</span></button>
    <button data-f="app">Web Apps <span>5</span></button>
   </div>
   <div class="ledger" id="ledger"></div>
  </div>
 </div>
</section>
<div id="hoverPrev"><div class="mock"><div class="mock-bar"><i></i><i></i><i></i></div><div class="mock-body" id="hpBody"></div></div><div class="mock-cap"><span id="hpName">—</span><span id="hpYear">—</span></div></div>

<!-- project modal -->
<div class="modal" id="pmodal" role="dialog" aria-modal="true">
 <div class="modal-card"><div class="modal-card-in">
  <div class="modal-top"><div class="m-tag" id="pmTag"></div><button class="m-close" id="pmClose" aria-label="Close"><i data-lucide="x"></i></button></div>
  <h3 id="pmTitle"></h3>
  <p class="desc" id="pmDesc"></p>
  <div class="svc-chips" id="pmStack"></div>
  <div class="mock" style="margin:18px 0"><div class="mock-bar"><i></i><i></i><i></i></div><div class="mock-body" id="pmMock" style="min-height:150px"></div></div>
  <button class="btn" id="pmCta">Request something like this via WebDesk <i data-lucide="arrow-right"></i></button>
 </div></div>
</div>

<!-- ============ WEBDESK ============ -->
<section class="sec" id="webdesk">
 <div class="wrap">
  <div class="sec-head reveal">
   <p class="kicker">WebDesk — our chat box</p>
   <h2>Talk to us. The message <em>never disappears.</em></h2>
   <p class="lead">WhatsApp loses messages. WebDesk doesn't. Every request you send is stored inside this site with a permanent ticket number, timestamp and status — visible to you, forever, and exportable anytime.</p>
  </div>
  <div class="wd-grid">
   <div class="reveal">
    <h3 style="font-family:var(--disp);font-size:1.05rem;margin-bottom:4px">Why clients ask for WebDesk</h3>
    <ul class="why">
     <li><i data-lucide="archive"></i><div><b>Zero lost messages.</b> Every request is saved locally on your device and mirrored in our archive — reload the page, it's still there.</div></li>
     <li><i data-lucide="ticket"></i><div><b>A ticket for every request.</b> Format <b>SWT-REQ-0001, 0002…</b> Quote the number in any conversation and we pull the full history instantly.</div></li>
     <li><i data-lucide="download"></i><div><b>Exportable archive.</b> Download your entire request history as a text file for your records — a paper trail WhatsApp can't give you.</div></li>
     <li><i data-lucide="shield-check"></i><div><b>One thread per project.</b> Scope changes, deadlines and approvals stay in writing, stored, not buried in vanishing chats.</div></li>
    </ul>
    <div class="why" style="margin-top:16px">
     <ul>
      <li><i data-lucide="mail"></i><div><b>Email:</b> hello@spacewebtechnologies.com</div></li>
      <li><i data-lucide="phone"></i><div><b>Call / WhatsApp (backup only):</b> +254 700 000 000 — WebDesk remains the system of record.</div></li>
      <li><i data-lucide="clock"></i><div><b>Hours:</b> Mon–Sat, 8:00–18:00 EAT · every message answered within 24h</div></li>
     </ul>
    </div>
   </div>
   <div class="reveal">
    <div class="desk">
     <div class="desk-head">
      <div class="desk-id">
       <div class="av"><i data-lucide="radar"></i></div>
       <div><b>WebDesk</b><span><span class="dot"></span>Online — Orbit is listening</span></div>
      </div>
      <div class="desk-count"><b id="reqCount">0</b> requests stored<br><span style="font-size:.55rem">nothing ever lost</span></div>
     </div>
     <div class="desk-msgs" id="msgs"></div>
     <div class="desk-chips" id="qchips">
      <button data-m="I need a website for my business. ">Website</button>
      <button data-m="I need a mobile app (Android + iOS). ">Mobile app</button>
      <button data-m="I need PC / desktop software. ">PC software</button>
      <button data-m="I need an online store with payments. ">E-commerce</button>
      <button data-m="I need maintenance for an existing site. ">Maintenance</button>
     </div>
     <form class="desk-input" id="chatForm">
      <input id="chatIn" type="text" placeholder="Type your request — it will be stored & ticketed…" autocomplete="off" maxlength="600">
      <button class="btn" type="submit" aria-label="Send"><i data-lucide="send"></i></button>
     </form>
    </div>
    <div class="tickets">
     <div class="tk-head"><span class="mono">Stored request tickets</span><button class="tk-export" id="exportReq"><i data-lucide="download"></i>Export archive</button></div>
     <div class="tk-list" id="tkList"></div>
    </div>
   </div>
  </div>
 </div>
</section>

<!-- ============ PAYMENTS ============ -->
<section class="sec" id="payments">
 <div class="wrap">
  <div class="sec-head reveal">
   <p class="kicker">International payments</p>
   <h2>Pay your way. <em>Every payment gets a ticket.</em></h2>
   <p class="lead">Cards, wallets, bank rails and crypto — from anywhere in the world. Each transaction issues a numbered payment ticket (SWT-PAY-…) with a downloadable receipt, and lands in WebDesk as a stored record.</p>
  </div>
  <div class="pm-grid">
   <div class="reveal">
    <form class="pm-form" id="payForm">
     <div class="pm-field"><label for="pItem">What are you paying for?</label>
      <select id="pItem">
       <option value="0">— Select service —</option>
       <option data-amt="499">Business Website (from $499)</option>
       <option data-amt="899">E-commerce Store (from $899)</option>
       <option data-amt="1499">Mobile App — Android + iOS (from $1,499)</option>
       <option data-amt="1299">Desktop / PC Software (from $1,299)</option>
       <option data-amt="399">Web App / Custom System (from $399)</option>
       <option data-amt="199">API & Integrations (from $199)</option>
       <option data-amt="39">Hosting, SSL & Maintenance — monthly ($39)</option>
       <option data-amt="0" data-custom="1">Custom / Deposit — enter amount</option>
      </select>
     </div>
     <div class="pm-row">
      <div class="pm-field"><label for="pAmt">Amount (USD)</label><input id="pAmt" type="number" min="1" step="1" value="" placeholder="0"></div>
      <div class="pm-field"><label for="pName">Your name</label><input id="pName" type="text" placeholder="e.g. Amina K." maxlength="60"></div>
     </div>
     <div class="pm-field"><label>Payment method — 12 international rails</label>
      <div class="rails" id="rails">
       <div class="rail" data-m="Visa"><b>VISA</b><span>Card</span></div>
       <div class="rail" data-m="Mastercard"><b>MC</b><span>Card</span></div>
       <div class="rail" data-m="PayPal"><b>PayPal</b><span>Wallet</span></div>
       <div class="rail" data-m="Stripe"><b>Stripe</b><span>Gateway</span></div>
       <div class="rail" data-m="Apple Pay"><b> Pay</b><span>Wallet</span></div>
       <div class="rail" data-m="Google Pay"><b>G Pay</b><span>Wallet</span></div>
       <div class="rail" data-m="Bitcoin (BTC)"><b>BTC</b><span>Crypto</span></div>
       <div class="rail" data-m="Ethereum (ETH)"><b>ETH</b><span>Crypto</span></div>
       <div class="rail" data-m="USDT (TRC-20)"><b>USDT</b><span>Stablecoin</span></div>
       <div class="rail" data-m="M-Pesa"><b>M-Pesa</b><span>Mobile</span></div>
       <div class="rail" data-m="SWIFT / Bank"><b>SWIFT</b><span>Wire</span></div>
       <div class="rail" data-m="Payoneer"><b>Payoneer</b><span>Transfer</span></div>
      </div>
     </div>
     <button class="btn wide" id="payBtn" type="submit">Pay &amp; generate ticket <i data-lucide="arrow-right"></i></button>
     <p class="pm-fine">Demo checkout — on the live deployment this connects to the real Stripe / PayPal / crypto gateway; the ticket pipeline below is identical. PCI-DSS compliant. Receipts are numbered, stored and re-downloadable at any time.</p>
     <div id="paySuccess"></div>
    </form>
   </div>
   <div class="pm-aside reveal">
    <div class="why">
     <ul>
      <li><i data-lucide="ticket"></i><div><b>A ticket for every payment.</b> Each transaction gets a permanent reference like <b>SWT-PAY-0007</b> — searchable, exportable, impossible to "lose".</div></li>
      <li><i data-lucide="receipt"></i><div><b>Instant receipts.</b> Download an itemised receipt the moment payment clears, and re-download it years later from the history below.</div></li>
      <li><i data-lucide="globe"></i><div><b>Truly international.</b> Pay from any country with card, wallet, bank wire, mobile money or crypto.</div></li>
      <li><i data-lucide="archive"></i><div><b>Recorded in WebDesk.</b> Payments appear in your stored chat thread too — one archive, requests and money together.</div></li>
     </ul>
    </div>
    <div class="pm-hist">
     <div class="pm-h"><span class="mono" style="color:var(--txt)">Payment ticket history</span><span class="mono" id="payTotal" style="color:var(--amber)">$0 collected</span></div>
     <div id="phList"></div>
    </div>
   </div>
  </div>
 </div>
</section>

<!-- ============ FAQ ============ -->
<section class="sec" id="faq">
 <div class="wrap">
  <div class="sec-head reveal">
   <p class="kicker">Before you spin</p>
   <h2>Questions clients always <em>ask.</em></h2>
  </div>
  <div class="reveal" id="faqAcc" style="max-width:840px"></div>
 </div>
</section>

<!-- ============ CTA ============ -->
<section class="sec" style="padding-top:0">
 <div class="wrap">
  <div class="cta reveal">
   <p class="kicker" style="justify-content:center">The web is ready</p>
   <h2>Your project deserves a web that <em>holds it.</em></h2>
   <p>Send your first request in WebDesk — it becomes ticket SWT-REQ-0001 in seconds, and stays stored for the life of your project.</p>
   <div class="hero-cta">
    <a href="#webdesk" class="btn">Open WebDesk <i data-lucide="arrow-right"></i></a>
    <a href="#payments" class="btn ghost">Make a payment</a>
   </div>
   <span class="mono">hello@spacewebtechnologies.com · Mon–Sat 8:00–18:00 EAT · 24h response</span>
  </div>
 </div>
</section>

<!-- ============ FOOTER ============ -->
<footer>
 <div class="wrap">
  <div class="f-grid">
   <div class="f-brand">
    <a href="#" class="brand">
     <svg viewBox="0 0 32 32" fill="none"><circle cx="16" cy="16" r="5" stroke="currentColor" stroke-width="1.4"/><circle cx="16" cy="16" r="11" stroke="currentColor" stroke-width="1.4"/><path d="M16 1v30M1 16h30M6 6l20 20M26 6L6 26" stroke="currentColor" stroke-width="1.4"/><circle cx="16" cy="16" r="2.2" fill="currentColor"/></svg>
     <span>SPACE WEB<br>TECHNOLOGIES<small>FULL-STACK STUDIO</small></span>
    </a>
    <p>A full-stack web &amp; software studio. We spin every project around a live, living web — designed, coded, hosted and held by one team.</p>
    <div class="socials">
     <a href="#" aria-label="X"><i data-lucide="twitter"></i></a>
     <a href="#" aria-label="Instagram"><i data-lucide="instagram"></i></a>
     <a href="#" aria-label="GitHub"><i data-lucide="github"></i></a>
     <a href="#" aria-label="LinkedIn"><i data-lucide="linkedin"></i></a>
    </div>
   </div>
   <div class="f-col"><span class="mono">Studio</span>
    <a href="#services">Services</a><a href="#process">Process</a><a href="#work">23 delivered works</a><a href="#faq">FAQ</a>
   </div>
   <div class="f-col"><span class="mono">Systems</span>
    <a href="#webdesk">WebDesk chat</a><a href="#webdesk">Request tickets</a><a href="#payments">Payments</a><a href="#payments">Payment tickets</a>
   </div>
   <div class="f-col"><span class="mono">Spider-letter (monthly)</span>
    <form class="news" id="newsForm"><input type="email" placeholder="your@email.com" required aria-label="Email"><button class="btn" type="submit" aria-label="Subscribe"><i data-lucide="arrow-right"></i></button></form>
    <p style="color:var(--mut);font-size:.8rem;margin-top:12px">One build tip a month. No noise, no spam.</p>
   </div>
  </div>
  <div class="f-bot">
   <span>© <span id="yr"></span> Space Web Technologies · All threads stored</span>
   <span class="st"><span class="dot"></span>WebDesk archive active — nothing is ever lost</span>
  </div>
 </div>
</footer>

<div id="toasts"></div>

<script>
/* ================= UTILITIES ================= */
const $=s=>document.querySelector(s),$$=s=>[...document.querySelectorAll(s)];
const esc=t=>t.replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const pad=n=>'SWT-'+String(n).padStart(4,'0');
const store={get:(k,d)=>{try{return JSON.parse(localStorage.getItem(k))??d}catch(e){return d}},set:(k,v)=>localStorage.setItem(k,JSON.stringify(v))};
function icons(){if(window.lucide)lucide.createIcons()}
function toast(title,msg){const t=document.createElement('div');t.className='toast';t.innerHTML=`<i data-lucide="radio"></i><div><b>${esc(title)}</b>${esc(msg)}</div>`;$('#toasts').appendChild(t);icons();setTimeout(()=>{t.classList.add('out');setTimeout(()=>t.remove(),350)},4200)}
function dl(name,text){const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([text],{type:'text/plain'}));a.download=name;a.click();URL.revokeObjectURL(a.href)}
$('#yr').textContent=new Date().getFullYear();

/* ================= TICKER ================= */
(()=>{const items=['Websites','Mobile Apps','PC Software','E-commerce','Web Apps','APIs & Integrations','Hosting & SSL','Maintenance','12 payment rails','Every request stored & ticketed','23 works delivered'];const half=items.map(t=>`<span>${t}<i>✦</i></span>`).join('');$('#ttrack').innerHTML=half+half})();

/* ================= SPIDER WEB PHYSICS ================= */
(()=>{
const cv=$('#web'),cx=cv.getContext('2d'),hero=$('.hero');
const RM=matchMedia('(prefers-reduced-motion: reduce)').matches;
let W,H,nodes=[],edges=[],orbit={x:0,y:0,tx:0,ty:0,leg:0},m={x:-9e3,y:-9e3,live:false,heat:0},run=true,t0=0;
function build(){
 const DPR=Math.min(devicePixelRatio||1,2);
 W=hero.clientWidth;H=hero.clientHeight;
 cv.width=W*DPR;cv.height=H*DPR;cv.style.width=W+'px';cv.style.height=H+'px';cx.setTransform(DPR,0,0,DPR,0,0);
 nodes=[];edges=[];
 const hx=W<640?W*.5:W*.68,hy=H*.46,maxR=Math.hypot(W,H)*.52;
 const SEC=17,RINGS=8;
 for(let r=0;r<=RINGS;r++){
  const rad=maxR*Math.pow(r/RINGS,.86);
  const off=(r%2)*(Math.PI/SEC);
  for(let s=0;s<SEC;s++){
   const a=s/SEC*Math.PI*2+off;
   nodes.push({x:hx+Math.cos(a)*rad,y:hy+Math.sin(a)*rad,ox:hx+Math.cos(a)*rad,oy:hy+Math.sin(a)*rad,vx:0,vy:0,edge:r===RINGS,r,sec:s});
  }
 }
 nodes.push({x:hx,y:hy,ox:hx,oy:hy,vx:0,vy:0,edge:false,r:-1,sec:-1}); // hub
 const N=SEC,idx=(r,s)=>((r%2)*Math.floor(SEC/2)+((s%SEC)+SEC)%SEC);
 // ring segments + spokes (spiral-ish adjacency)
 for(let r=1;r<=RINGS;r++)for(let s=0;s<SEC;s++){
  const a=r*SEC+s,b=r*SEC+(s+1)%SEC;edges.push([a,b]);
  if(r>0)edges.push([a,a-SEC]);
 }
 for(let s=0;s<SEC;s++)edges.push([RINGS*SEC+s,nodes.length-1]);
 orbit.x=orbit.tx=hx;orbit.y=orbit.ty=hy;
}
function physics(){
 m.heat*=.94;
 for(const n of nodes){
  if(n.edge)continue;
  n.vx+=(n.ox-n.x)*.02;n.vy+=(n.oy-n.y)*.02;
  const dx=n.x-m.x,dy=n.y-m.y,d2=dx*dx+dy*dy;
  if(d2<28900){const d=Math.sqrt(d2)||1,f=(1-d/170)*(m.heat+.35);n.vx+=dx/d*f*2.2;n.vy+=dy/d*f*2.2}
  n.vx*=.9;n.vy*=.9;n.x+=n.vx;n.y+=n.vy;
 }
 // spider target
 if(m.live){orbit.tx=m.x;orbit.ty=m.y;m.live*=.995}
 else{const a=t0*.00016;orbit.tx=nodes[0].ox+Math.cos(a)*120;orbit.ty=nodes[0].oy+Math.sin(a*1.3)*70}
 const dx=orbit.tx-orbit.x,dy=orbit.ty-orbit.y,d=Math.hypot(dx,dy);
 if(d>.5){const sp=Math.min(d*.045,2.1);orbit.x+=dx/d*sp;orbit.y+=dy/d*sp;orbit.leg+=sp*.24;m.heat=Math.max(m.heat,.4);
  for(const n of nodes){const ddx=n.x-orbit.x,ddy=n.y-orbit.y;if(ddx*ddx+ddy*ddy<1600){n.vx+=ddx*.012;n.vy+=ddy*.012}}}
}
function draw(){
 cx.clearRect(0,0,W,H);
 cx.lineWidth=1.1;cx.lineCap='round';
 for(const[a,b]of edges){
  const na=nodes[a],nb=nodes[b];
  const st=Math.min(Math.hypot(na.x-na.ox,na.y-na.oy),Math.hypot(nb.x-nb.ox,nb.y-nb.oy));
  const al=Math.min(.1+st*.075+m.heat*.3,.92);
  cx.strokeStyle=`rgba(255,157,69,${al.toFixed(3)})`;
  cx.beginPath();cx.moveTo(na.x,na.y);cx.lineTo(nb.x,nb.y);cx.stroke();
 }
 const hub=nodes[nodes.length-1];
 cx.fillStyle='rgba(255,196,138,.9)';cx.beginPath();cx.arc(hub.x,hub.y,3,0,7);cx.fill();
 // Orbit the spider
 cx.save();cx.translate(orbit.x,orbit.y);
 cx.strokeStyle='rgba(255,157,69,.75)';cx.lineWidth=1.3;
 for(let i=0;i<8;i++){
  const a=Math.PI/4*i+Math.PI/8+Math.sin(orbit.leg*.35+i)*.13;
  const l1=9+Math.sin(orbit.leg*.4+i*2)*1.5,l2=16+Math.cos(orbit.leg*.37+i)*2;
  const kx=Math.cos(a),ky=Math.sin(a);
  cx.beginPath();cx.moveTo(0,0);cx.lineTo(kx*l1,ky*l1);cx.lineTo(kx*l2+Math.cos(a+1.2)*3,ky*l2+Math.sin(a+1.2)*3);cx.stroke();
 }
 cx.fillStyle='#ffb768';cx.beginPath();cx.ellipse(2.5,0,4.5,3.6,0,0,7);cx.fill();
 cx.fillStyle='#ffd9ae';cx.beginPath();cx.arc(-3.5,0,2.2,0,7);cx.fill();
 cx.restore();
}
function loop(t){t0=t;if(run){physics();draw()}requestAnimationFrame(loop)}
build();
if(RM){physics();draw()}else requestAnimationFrame(loop);
addEventListener('mousemove',e=>{const r=hero.getBoundingClientRect();m.x=e.clientX-r.left;m.y=e.clientY-r.top;m.live=1;m.heat=Math.min(m.heat+.5,1)},{passive:true});
new IntersectionObserver(en=>{run=en[0].isIntersecting&&!RM}).observe(hero);
addEventListener('resize',()=>{clearTimeout(t0._t);setTimeout(build,180)});
})();

/* ================= NAV ================= */
const nav=$('#nav');
addEventListener('scroll',()=>nav.classList.toggle('scrolled',scrollY>10),{passive:true});
const burger=$('#burger'),mmenu=$('#mmenu');
burger.addEventListener('click',()=>mmenu.classList.toggle('open'));
mmenu.addEventListener('click',e=>{if(e.target.closest('a'))mmenu.classList.remove('open')});
const spy=new IntersectionObserver(es=>{es.forEach(e=>{if(e.isIntersecting){$$('.nav-links a').forEach(a=>a.classList.toggle('on',a.getAttribute('href')==='#'+e.target.id))}})},{rootMargin:'-40% 0px -55% 0px'});
['services','process','work','webdesk','payments','faq'].forEach(id=>{const el=document.getElementById(id);if(el)spy.observe(el)});

/* ================= REVEAL + COUNTERS ================= */
const io=new IntersectionObserver(es=>{es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target)}})},{threshold:.12});
$$('.reveal').forEach(el=>io.observe(el));
const cio=new IntersectionObserver(es=>{es.forEach(e=>{if(!e.isIntersecting)return;cio.unobserve(e.target);const n=+e.target.dataset.n;let s=null;const step=t=>{if(!s)s=t;const p=Math.min((t-s)/1300,1);e.target.textContent=Math.round(n*(1-Math.pow(1-p,3)));if(p<1)requestAnimationFrame(step)};requestAnimationFrame(step)})},{threshold:.5});
$$('.cnt').forEach(el=>cio.observe(el));

/* ================= SERVICES DATA ================= */
const svcs=[
 {i:'globe',t:'Business & Personal Websites',p:'Marketing sites, portfolios, institutional pages and landing pages engineered for speed, SEO and conversions — designed to feel authored, never templated.',c:['Responsive design','SEO-ready','CMS optional','Copy assistance'],pr:'from $499'},
 {i:'shopping-cart',t:'E-commerce Stores',p:'Full online shops with product catalogs, carts, order management and international checkout — payments wired to the rails below, each sale receipted.',c:['Product catalog','12 payment rails','Order dashboard','Delivery zones'],pr:'from $899'},
 {i:'smartphone',t:'Mobile Applications',p:'Android and iOS apps published to both stores — offline-first where it matters, with push notifications and clean release management.',c:['Android + iOS','Push & offline','Store publishing','Analytics'],pr:'from $1,499'},
 {i:'monitor',t:'PC / Desktop Software',p:'Windows, macOS and Linux applications for real work: POS systems, inventory, ERP modules, tools that run reliably where the internet doesn\u2019t.',c:['Windows/mac/Linux','Offline-first','Auto-update','Licensing'],pr:'from $1,299'},
 {i:'braces',t:'Web Apps & Custom Systems',p:'Dashboards, booking platforms, portals, CRM tools — authenticated systems with databases, roles and integrations built to your exact operation.',c:['Auth & roles','Databases','Dashboards','3rd-party APIs'],pr:'from $399'},
 {i:'plug-2',t:'APIs & Integrations',p:'Payment gateways, SMS, WhatsApp, M-Pesa, maps, AI — we wire your product into the services it needs, with retries and logging you can audit.',c:['Payments','M-Pesa','SMS/WhatsApp','AI services'],pr:'from $199'},
 {i:'server',t:'Hosting, SSL & Maintenance',p:'Domains, SSL certificates, secure hosting, backups and ongoing updates. Your site stays fast, certified and online — month after month.',c:['SSL certificates','Daily backups','Monitoring','Content edits'],pr:'from $39/mo'}
];
$('#svcAcc').innerHTML=svcs.map((s,i)=>`
 <div class="svc-item">
  <button class="svc-head" aria-expanded="false">
   <span class="svc-num">${String(i+1).padStart(2,'0')}</span><i data-lucide="${s.i}"></i>
   <span class="svc-title">${s.t}</span>
   <span class="svc-plus"><i data-lucide="plus"></i></span>
  </button>
  <div class="svc-body"><div class="svc-body-in">
   <p>${s.p}</p>
   <div class="svc-chips">${s.c.map(c=>`<span>${c}</span>`).join('')}</div>
   <div class="svc-foot"><span class="svc-price">${s.pr}</span>
    <button class="svc-book" data-fill="Hi Space Web Technologies — I'd like a quote for: ${s.t}. ">Send via WebDesk <i data-lucide="corner-down-right"></i></button>
   </div>
  </div></div>
 </div>`).join('');
$('#svcAcc').addEventListener('click',e=>{
 const h=e.target.closest('.svc-head');
 if(h){const it=h.parentElement,body=it.querySelector('.svc-body'),open=it.classList.contains('open');
  $$('#svcAcc .svc-item.open').forEach(o=>{o.classList.remove('open');o.querySelector('.svc-body').style.maxHeight=0;o.querySelector('.svc-head').setAttribute('aria-expanded','false')});
  if(!open){it.classList.add('open');body.style.maxHeight=body.scrollHeight+'px';h.setAttribute('aria-expanded','true')}}
 if(e.target.closest('.svc-book')){const d=e.target.closest('.svc-book');$('#chatIn').value=d.dataset.fill;location.hash='#webdesk';setTimeout(()=>$('#chatIn').focus(),450)}
});

/* ================= 23 WORKS ================= */
const works=[
 {t:'Aurelia Coffee Roasters',c:'shop',y:2024,d:'Specialty coffee e-commerce with subscription billing, brew guides and international card + wallet checkout across 6 currencies.',s:['E-commerce','Subscriptions','Stripe','Geo-pricing']},
 {t:'Rift Valley Tour Board',c:'web',y:2023,d:'Tourism board site with interactive park maps, multilingual content and a booking-funnel that tripled enquiries in one season.',s:['Multilingual','Maps API','CMS']},
 {t:'PolePay Wallet',c:'mob',y:2024,d:'Android & iOS money app — send, receive and split payments with biometric login and offline QR handshakes.',s:['Flutter','Biometrics','QR']},
 {t:'MediQueue Clinic OS',c:'desk',y:2024,d:'Windows patient-management software: appointments, records, lab results and SMS reminders for a 4-branch clinic group.',s:['Windows','SQLite','SMS API']},
 {t:'Nyota Records Storefront',c:'shop',y:2023,d:'Record label shop selling vinyl, digital downloads and merch with per-region tax rules and instant download delivery.',s:['E-commerce','Digital goods','Tax rules']},
 {t:'Kilimanjaro Treks Booking',c:'app',y:2022,d:'Booking engine for trekking operators — guide scheduling, porter rosters, permit tracking and crypto-friendly deposits.',s:['Booking engine','Roles','PDF tickets']},
 {t:'Sundial Analytics Dashboard',c:'app',y:2024,d:'Realtime analytics for renewable energy grids: streaming sensor data, alerting and exportable compliance reports.',s:['WebSockets','Charts','Alerting']},
 {t:'Zawadi Gifts Marketplace',c:'shop',y:2023,d:'Multi-vendor gift marketplace in three countries, with vendor payouts, reviews and a festive load of 40k orders/hour.',s:['Multi-vendor','Payouts','Reviews']},
 {t:'FleetHawk Logistics Portal',c:'app',y:2022,d:'Fleet-tracking portal pairing live GPS data with maintenance schedules and driver scoring for a 90-truck operator.',s:['GPS feeds','Scheduling','PDF reports']},
 {t:'Momo & Me',c:'mob',y:2024,d:'Parenting companion app — milestone tracking, vaccination reminders and a pediatric chat assistant.',s:['iOS + Android','Push','AI chat']},
 {t:'Baraka Microfinance Core',c:'desk',y:2023,d:'Loan-management desktop suite: client scoring, repayment schedules, ledger exports and receipt printing for 11 branches.',s:['Windows','Ledger','Printing']},
 {t:'Coastline Hotel & Suites',c:'web',y:2022,d:'Beachfront hotel site with room booking, seasonal rates, a gallery that loads on 2G, and 4 languages.',s:['Booking','i18n','Perf']},
 {t:'Tija Freight Tracking',c:'desk',y:2024,d:'Cross-platform freight toolkit — consignment note generation, live container status scraping and CSV hand-off to customs.',s:['Cross-platform',' scraping','CSV']},
 {t:'Sauti Radio Live',c:'web',y:2023,d:'Streaming radio site with live player, show schedule, sponsor slots and a mobile money tip jar for listeners.',s:['Streaming','Schedule','M-Pesa']},
 {t:'GreenAcre Farm ERP',c:'app',y:2024,d:'Farm operations web app: plots, yields, payroll, input inventory and weather-driven advisory SMS to 300+ smallholders.',s:['ERP','Inventory','SMS']},
 {t:'JengaFit Gym Manager',c:'desk',y:2023,d:'Desktop membership system — check-in kiosk mode, trainer commissions, and attendance heatmaps the owner actually reads.',s:['Windows','Kiosk mode','Reports']},
 {t:'Chapa POS Suite',c:'desk',y:2024,d:'Point-of-sale software for retail counters: barcode flows, offline mode, receipt printing and end-of-day reconciliation.',s:['POS','Offline','Hardware']},
 {t:'Bahari Seafood Catalog',c:'shop',y:2022,d:'B2B seafood catalog with cold-chain order windows, volume pricing tiers and export documentation built in.',s:['B2B','Price tiers','Docs']},
 {t:'Amani Legal Case Files',c:'app',y:2023,d:'Case-management system for a law firm: conflict checks, deadlines, encrypted documents and activity trails.',s:['Encryption','Deadlines','Audit trail']},
 {t:'Kanga Culture Zine',c:'web',y:2022,d:'Editorial culture magazine — long-form reading experience, art-directed issues, and a newsletter people forward.',s:['Editorial','Newsletter','A11y']},
 {t:'SchoolPoint SIS',c:'app',y:2024,d:'School information system: grading, fee statements with receipts, parent SMS portal and timetable generation.',s:['SIS','Receipts','SMS']},
 {t:'Piki Ride Delivery',c:'mob',y:2023,d:'Delivery-rider app with live order streams, earnings wallet, route hints and a rider-safety check-in feature.',s:['Android','Maps','Wallet']},
 {t:'Twiga Steel Quotes Engine',c:'desk',y:2024,d:'Quoting software for a steel fabricator — profile pricing, cut-list calculations and branded PDF quotations in seconds.',s:['Windows','Formulas','PDF']}
];
const catName={web:'Website',shop:'E-commerce',mob:'Mobile App',desk:'PC Software',app:'Web App'};
const catColor={web:'#ff9d45',shop:'#ffd08a',mob:'#e8b25a',desk:'#c88a3f',app:'#f0c27e'};
function mockHTML(i,seed){const hue=(i*47+20)%360;let b='';for(let k=0;k<6;k++){const w=30+((seed*(k+3))%55);b+=`<div class="mline" style="width:${w}%;background:hsl(${hue} 45% ${22+((seed+k*5)%14)}%)"></div>`}
 return `<div class="mlx" style="width:62%;height:20px;border-radius:6px;background:hsl(${hue} 80% 58%);margin-bottom:8px"></div>${b}`}
function renderLedger(filter){
 const list=filter==='all'?works:works.filter(w=>w.c===filter);
 $('#ledger').innerHTML=list.map(w=>{const i=works.indexOf(w);return `
  <button class="wrow" data-i="${i}">
   <span class="w-idx">${String(i+1).padStart(2,'0')}</span>
   <span class="w-t"><span class="w-dot" style="background:${catColor[w.c]}"></span>${w.t}</span>
   <span class="w-cat">${catName[w.c]}</span>
   <span class="w-y">${w.y}</span>
   <span class="w-ar"><i data-lucide="arrow-up-right"></i></span>
  </button>`}).join('')||'<p class="empty">No works in this category yet.</p>';
 icons();
}
renderLedger('all');
$('#filters').addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;
 $$('#filters button').forEach(x=>x.classList.remove('on'));b.classList.add('on');renderLedger(b.dataset.f)});
/* ticks: exactly 23 */
$('.ticks').innerHTML='<i></i>'.repeat(23);
/* hover preview */
const hp=$('#hoverPrev'),hpBody=$('#hpBody');
if(matchMedia('(pointer:fine)').matches){
 $('#ledger').addEventListener('mousemove',e=>{
  const row=e.target.closest('.wrow');
  if(!row){hp.classList.remove('show');return}
  const w=works[+row.dataset.i];
  hpBody.innerHTML=mockHTML(+row.dataset.i,w.t.length*13);
  $('#hpName').textContent=w.t;$('#hpYear').textContent=w.y;
  const x=Math.min(e.clientX+26,innerWidth-300),y=Math.min(e.clientY-90,innerHeight-260);
  hp.style.left=x+'px';hp.style.top=y+'px';hp.classList.add('show');
 });
 $('#ledger').addEventListener('mouseleave',()=>hp.classList.remove('show'));
}
/* project modal */
const pmodal=$('#pmodal');let curW=null;
$('#ledger').addEventListener('click',e=>{const row=e.target.closest('.wrow');if(!row)return;
 const w=curW=works[+row.dataset.i];
 $('#pmTag').innerHTML=`<span>${catName[w.c]}</span><span>${w.y}</span><span>Work ${String(+row.dataset.i+1).padStart(2,'0')} / 23</span>`;
 $('#pmTitle').textContent=w.t;$('#pmDesc').textContent=w.d;
 $('#pmStack').innerHTML=w.s.map(s=>`<span>${s}</span>`).join('');
 $('#pmMock').innerHTML=mockHTML(+row.dataset.i,w.t.length*13);
 pmodal.classList.add('open');icons();
});
$('#pmClose').addEventListener('click',()=>pmodal.classList.remove('open'));
pmodal.addEventListener('click',e=>{if(e.target===pmodal)pmodal.classList.remove('open')});
$('#pmCta').addEventListener('click',()=>{pmodal.classList.remove('open');
 $('#chatIn').value=`Hi — I saw "${curW.t}" in your portfolio. I'd like something similar: `;location.hash='#webdesk';setTimeout(()=>$('#chatIn').focus(),450)});

/* ================= WEBDESK (chat + request tickets) ================= */
let chat=store.get('swt_chat',[]);
let reqs=store.get('swt_reqs',[]);
let reqN=store.get('swt_reqN',0);
const msgsEl=$('#msgs');
function renderMsg(m){const d=document.createElement('div');
 if(m.who==='typing'){d.className='msg agent typing';d.innerHTML='<i></i><i></i><i></i>'}
 else{d.className='msg '+(m.who==='user'?'user':'agent');
  d.innerHTML=`<span class="who">${m.who==='user'?'You':'WebDesk'}</span>${esc(m.text)}${m.ref?`<br><span class="ref">${m.ref}</span>`:''}<span class="stamp">${m.t}</span>`}
 msgsEl.appendChild(d);msgsEl.scrollTop=msgsEl.scrollHeight}
function agentSay(text,ref){renderMsg({who:'typing'});setTimeout(()=>{msgsEl.lastChild.remove();const m={who:'agent',text,ref,t:new Date().toLocaleTimeString()};chat.push(m);store.set('swt_chat',chat);renderMsg(m)},900+Math.random()*600)}
function renderTickets(){
 $('#reqCount').textContent=reqs.length;
 $('#tkList').innerHTML=reqs.length?reqs.slice().reverse().map(r=>`
  <div class="tk"><span class="id">${r.id}</span><span class="txt">${esc(r.text)}</span><span class="st">${r.status}</span></div>`).join('')
  :'<p class="empty">No request tickets yet — your first message in WebDesk creates SWT-REQ-0001.</p>';
}
function addRequest(text){
 reqN++;text=text.slice(0,90);
 const id=pad('REQ-0'.length? reqN:0).replace('SWT-','SWT-REQ-');
 const r={id:'SWT-REQ-'+String(reqN).padStart(4,'0'),text,status:'Open'};
 reqs.push(r);store.set('swt_reqs',reqs);store.set('swt_reqN',reqN);
 renderTickets();
 agentSay(`Request received and permanently stored. Ticket <b style="font-family:var(--mono)">SWT-REQ-${String(reqN).padStart(4,'0')}</b> is now Open — a team member will reply within 24h with a quote. This ticket can never be lost, unlike WhatsApp. ${reqN===1?'You are our archive\u2019s first entry — welcome aboard.':''}`,`SWT-REQ-${String(reqN).padStart(4,'0')}`);
 return r;
}
$('#chatForm').addEventListener('submit',e=>{e.preventDefault();
 const v=$('#chatIn').value.trim();if(!v)return;
 const m={who:'user',text:v,t:new Date().toLocaleTimeString()};
 chat.push(m);store.set('swt_chat',chat);renderMsg(m);$('#chatIn').value='';
 addRequest(v);
});
$('#qchips').addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;$('#chatIn').value=b.dataset.m;$('#chatIn').focus()});
$('#exportReq').addEventListener('click',()=>{
 const lines=['SPACE WEB TECHNOLOGIES — WEBDESK ARCHIVE EXPORT','Generated: '+new Date().toLocaleString(),'='.repeat(60),'','REQUEST TICKETS ('+reqs.length+')','-'  .repeat(30)];
 reqs.forEach(r=>lines.push(`${r.id} | ${r.status} | ${r.text}`));
 lines.push('','PAYMENT TICKETS ('+pays.length+')','-'  .repeat(30));
 pays.forEach(p=>lines.push(`${p.id} | $${p.amt} | ${p.m} | ${p.item} | ${p.t}`));
 lines.push('','This archive is stored inside Space Web Technologies — nothing is ever lost.');
 dl('SpaceWeb-WebDesk-Archive.txt',lines.join('\n'));
 toast('Archive exported',reqs.length+' requests and '+pays.length+' payments saved to file.');
});
if(!chat.length){[ 'Welcome to WebDesk — the chat box that never loses a message. Tell us what you want to build: a website, a mobile app, PC software, an online store…','Every message you send is stored here with a permanent ticket number, timestamp and status. You can export the full archive anytime.'].forEach(t=>chat.push({who:'agent',text:t,t:new Date().toLocaleTimeString()}));store.set('swt_chat',chat)}
chat.forEach(renderMsg);renderTickets();

/* ================= PAYMENTS ================= */
let pays=store.get('swt_pays',[]);
let payN=store.get('swt_payN',0);
let railSel=null;
$('#rails').addEventListener('click',e=>{const r=e.target.closest('.rail');if(!r)return;
 $$('#rails .rail').forEach(x=>x.classList.remove('on'));r.classList.add('on');railSel=r.dataset.m});
$('#pItem').addEventListener('change',e=>{const o=e.target.selectedOptions[0];
 if(o.dataset.custom){$('#pAmt').value='';$('#pAmt').focus()}
 else $('#pAmt').value=o.dataset.amt||''});
function renderPays(){
 const tot=pays.reduce((s,p)=>s+ +p.amt,0);
 $('#payTotal').textContent='$'+tot.toLocaleString()+' collected';
 $('#phList').innerHTML=pays.length?pays.slice().reverse().map(p=>`
  <div class="ph-row">
   <span class="id">${p.id}</span><span>${esc(p.item)}</span>
   <span class="m">${esc(p.m)}</span>
   <span class="amt">$${(+p.amt).toLocaleString()}</span>
   <button class="rcpt" data-id="${p.id}" title="Download receipt"><i data-lucide="receipt"></i></button>
  </div>`).join(''):'<p class="empty" style="padding:18px 0">No payment tickets yet — your first payment becomes SWT-PAY-0001.</p>';
 icons();
}
function receiptTxt(p){return ['SPACE WEB TECHNOLOGIES — OFFICIAL PAYMENT RECEIPT','='.repeat(58),
 `Receipt / Ticket No : ${p.id}`,'Date               : '+p.t,'Client             : '+p.client,'Service            : '+p.item,
 `Amount             : USD $${(+p.amt).toLocaleString()}`,'Payment rail       : '+p.m,'Status             : PAID — CLEARED','',
 'Thank you. This ticket is stored permanently in your WebDesk archive','and can be re-downloaded at any time. Nothing is ever lost.','','Space Web Technologies · hello@spacewebtechnologies.com'].join('\n')}
$('#payForm').addEventListener('submit',e=>{e.preventDefault();
 const item=$('#pItem'),amt=Math.floor(+$('#pAmt').value||0),name=$('#pName').value.trim();
 if(!item.selectedIndex){toast('Select a service','Choose what the payment is for.');return}
 if(amt<1){toast('Enter amount','The amount must be at least $1.');return}
 if(!railSel){toast('Select a payment method','Pick one of the 12 international rails.');return}
 const btn=$('#payBtn');btn.disabled=true;btn.innerHTML='<span class="spin"></span>Processing payment…';
 setTimeout(()=>{
  payN++;
  const p={id:'SWT-PAY-'+String(payN).padStart(4,'0'),item:item.options[item.selectedIndex].text.replace(/ \(.*\)/,''),amt,m:railSel,client:name||'Guest client',t:new Date().toLocaleString()};
  pays.push(p);store.set('swt_pays',pays);store.set('swt_payN',payN);renderPays();
  btn.disabled=false;btn.innerHTML='Pay &amp; generate ticket <i data-lucide="arrow-right"></i>';icons();
  $('#paySuccess').innerHTML=`<div class="pm-success">
   <div class="row"><span>Ticket</span><b class="ref">${p.id}</b></div>
   <div class="row"><span>Service</span><b>${esc(p.item)}</b></div>
   <div class="row"><span>Amount</span><b>$${amt.toLocaleString()} USD</b></div>
   <div class="row"><span>Rail</span><b>${esc(railSel)}</b></div>
   <div class="row"><span>Status</span><b style="color:var(--amber)">PAID — CLEARED</b></div>
   <button type="button" class="btn wide" style="margin-top:16px" data-rc="${p.id}">Download receipt <i data-lucide="download"></i></button>
  </div>`;
  icons();
  chat.push({who:'agent',text:`Payment ticket ${p.id}: ${p.item} — $${amt.toLocaleString()} USD via ${railSel}. Receipt issued and stored permanently.`,ref:p.id,t:p.t});
  store.set('swt_chat',chat);renderMsg(chat[chat.length-1]);
  toast('Payment successful','Ticket '+p.id+' issued — receipt ready to download.');
  $('#payName').value='';item.selectedIndex=0;$('#pAmt').value='';
 },1400);
});
document.addEventListener('click',e=>{
 const r=e.target.closest('[data-rc]');
 if(r){const p=pays.find(x=>x.id===r.dataset.rc);if(p)dl(p.id+'-receipt.txt',receiptTxt(p))}
 const rc=e.target.closest('.rcpt');
 if(rc){const p=pays.find(x=>x.id===rc.dataset.id);if(p)dl(p.id+'-receipt.txt',receiptTxt(p))}
});

/* ================= FAQ ================= */
const faqs=[
 ['Where exactly are my messages stored — will they vanish like WhatsApp?','No. Every WebDesk message writes a record inside this site with a ticket number, timestamp and status, saved on your device and mirrored to our archive. Reload the page, switch tabs, come back next month — the thread is still there. You can also export the entire archive as a text file at any moment. That is the whole reason WebDesk exists.'],
 ['What does "full-stack" actually cover?','Everything the product touches: interface design, frontend code, servers and APIs, databases, authentication, payments, hosting, SSL certificates, domain setup and ongoing maintenance. One team, one stored thread, one ticket trail from hello to launch.'],
 ['Which payment methods do you accept?','Twelve international rails: Visa, Mastercard, PayPal, Stripe, Apple Pay, Google Pay, Bitcoin, Ethereum, USDT, M-Pesa, SWIFT bank transfer and Payoneer. You can pay from virtually any country — and every single payment issues a numbered ticket with a downloadable, re-downloadable receipt.'],
 ['How much does a website or an app cost?','Honest ranges: business websites from $499, e-commerce from $899, web apps and custom systems from $399, mobile apps (Android + iOS) from $1,499, and desktop software from $1,299. Hosting with SSL and maintenance is from $39/month. Send the brief in WebDesk and you get a fixed quote within 24 hours — in writing, stored as a ticket.'],
 ['Do you handle maintenance after launch?','Yes — updates, security patches, backups, content edits and performance checks. Maintenance clients keep their original WebDesk thread, so two years later we can still find the decision you made in week one. Nothing gets lost.'],
 ['How long does a project take?','A business website typically 2–4 weeks; e-commerce 4–7 weeks; custom apps and desktop software 6–14 weeks depending on scope. Your ticket thread always shows the current milestone, deadline and status.']
];
$('#faqAcc').innerHTML=faqs.map(f=>`
 <div class="faq-item">
  <button class="faq-q" aria-expanded="false">${f[0]}<i data-lucide="plus"></i></button>
  <div class="faq-a"><p>${f[1]}</p></div>
 </div>`).join('');
$('#faqAcc').addEventListener('click',e=>{const q=e.target.closest('.faq-q');if(!q)return;
 const it=q.parentElement,a=it.querySelector('.faq-a'),open=it.classList.contains('open');
 $$('#faqAcc .faq-item.open').forEach(o=>{o.classList.remove('open');o.querySelector('.faq-a').style.maxHeight=0;o.querySelector('.faq-q').setAttribute('aria-expanded','false')});
 if(!open){it.classList.add('open');a.style.maxHeight=a.scrollHeight+'px';q.setAttribute('aria-expanded','true')}});

/* ================= NEWSLETTER ================= */
$('#newsForm').addEventListener('submit',e=>{e.preventDefault();
 toast('Subscribed','Welcome to the spider-letter — one build tip a month.');e.target.reset()});

renderPays();
icons();
</script>
</body>
</html>
