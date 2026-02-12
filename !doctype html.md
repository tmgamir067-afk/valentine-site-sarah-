<!doctype html>  
<html lang="en">  
<head>  
  <meta charset="utf-8" />  
  <meta name="viewport" content="width=device-width,initial-scale=1" />  
  <title>For My Wife 💖</title>  
  <style>  
    :root{ --bg1:#ffe6ee; --bg2:#ff9fb3; --card:#ffffffd9; --text:#2b2b2b; }  
    *{box-sizing:border-box}  
    body{  
      margin:0; min-height:100vh; display:grid; place-items:center;  
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial;  
      color:var(--text);  
      background: radial-gradient(circle at top, var(--bg1), var(--bg2));  
      overflow:hidden;  
    }  
    .card{  
      width:min(760px, 92vw);  
      background:var(--card);  
      backdrop-filter: blur(10px);  
      border:1px solid #fff;  
      border-radius:26px;  
      padding:28px 22px;  
      text-align:center;  
      box-shadow: 0 18px 55px rgba(0,0,0,.18);  
      position:relative;  
      z-index:2;  
    }  
    h1{margin:0 0 8px; font-size:clamp(26px, 4vw, 40px)}  
    p{margin:0 0 14px; font-size:clamp(15px, 2.2vw, 18px); line-height:1.5}  
    .sub{opacity:.85}  
    .pillRow{display:flex; gap:10px; justify-content:center; flex-wrap:wrap; margin:14px 0 10px}  
    .pill{padding:8px 12px; border-radius:999px; background:#fff; border:1px solid rgba(0,0,0,.06); font-weight:600}  
    .btns{display:flex; gap:12px; justify-content:center; flex-wrap:wrap; margin-top:14px}  
    button{  
      border:0; border-radius:14px; padding:14px 18px; font-size:16px; cursor:pointer;  
      transition: transform .12s ease, box-shadow .12s ease;  
      box-shadow: 0 10px 22px rgba(0,0,0,.12);  
      user-select:none;  
    }  
    button:active{transform:scale(.98)}  
    .yes{background:#ff3b6b; color:#fff}  
    .no{background:#fff; color:#333}  
    .small{padding:10px 14px; font-size:14px}  
    .hidden{display:none}  
    .letter{  
      margin-top:16px;  
      text-align:left;  
      background:#fff;  
      border-radius:18px;  
      padding:16px;  
      border:1px solid rgba(0,0,0,.06);  
    }  
    .signature{margin-top:10px; font-weight:800}  
    .gallery{  
      margin-top:14px;  
      display:grid;  
      grid-template-columns: repeat(3, 1fr);  
      gap:10px;  
    }  
    .ph{  
      border-radius:16px;  
      overflow:hidden;  
      border:1px solid rgba(0,0,0,.06);  
      background:#f7f7f7;  
      aspect-ratio: 1 / 1;  
      display:grid; place-items:center;  
      font-weight:700; opacity:.6;  
    }  
    .ph img{width:100%; height:100%; object-fit:cover; display:block}  
    @media (max-width:520px){  
      .gallery{grid-template-columns: repeat(2, 1fr);}  
    }  
  
    /* floating hearts */  
    .heart{  
      position:absolute; left:var(--x); top:110%;  
      font-size: var(--s);  
      opacity:.9;  
      animation: floatUp var(--d) linear infinite;  
      filter: drop-shadow(0 10px 12px rgba(0,0,0,.18));  
      z-index:1;  
    }  
    @keyframes floatUp{  
      from{transform: translateY(0) rotate(0deg); opacity:0}  
      10%{opacity:.9}  
      to{transform: translateY(-140vh) rotate(360deg); opacity:0}  
    }  
    canvas{position:fixed; inset:0; z-index:3; pointer-events:none}  
    .audioRow{margin-top:12px; display:flex; gap:10px; justify-content:center; flex-wrap:wrap}  
  </style>  
</head>  
<body>  
  <canvas id="confetti" class="hidden"></canvas>  
  
  <div class="card" id="card">  
    <h1 id="titleText">My Love, will you be my Valentine? 💘</h1>  
    <p class="sub" id="subText">Even from far away… my heart is always with you.</p>  
  
    <div class="pillRow">  
      <span class="pill" id="fromName">From: Amir</span>  
      <span class="pill" id="toName">To: My Wife ❤️</span>  
    </div>  
  
    <div class="btns">  
      <button class="yes" id="yesBtn">Yes 😍</button>  
      <button class="no" id="noBtn">No 🙄</button>  
    </div>  
  
    <div class="audioRow">  
      <!-- OPTIONAL MUSIC:  
           1) Put a file named song.mp3 in the same repo as index.html  
           2) Then this Play button will work on the website  
      -->  
      <button class="no small" id="playBtn">Play music 🎵</button>  
      <audio id="song" src="song.mp3" preload="none"></audio>  
    </div>  
  
    <div id="result" class="hidden">  
      <div class="letter">  
        <p id="loveText">  
          Yayyy!! 🥹💖<br><br>  
          Happy Valentine’s Day, my love.<br>  
          Thank you for loving me, supporting me, and being my peace.<br><br>  
          No matter the distance, you are always in my prayers and in my heart.  
          I can’t wait to hold you again.<br><br>  
          I love you — today, tomorrow, and forever. 💍✨  
        </p>  
        <div class="signature" id="sign">— Amir</div>  
  
        <!-- OPTIONAL PHOTO GALLERY -->  
        <div class="gallery" id="gallery">  
          <!-- Replace placeholders with your photos -->  
          <div class="ph"><span>Photo 1</span></div>  
          <div class="ph"><span>Photo 2</span></div>  
          <div class="ph"><span>Photo 3</span></div>  
          <div class="ph"><span>Photo 4</span></div>  
          <div class="ph"><span>Photo 5</span></div>  
          <div class="ph"><span>Photo 6</span></div>  
        </div>  
        <p class="sub" style="margin-top:12px">  
          (You can add our photos later — I’ll show you how.)  
        </p>  
      </div>  
  
      <div class="btns" style="margin-top:14px">  
        <button id="shareBtn">Copy link 🔗</button>  
        <button class="no" id="editBtn">Edit names ✍️</button>  
      </div>  
    </div>  
  </div>  
  
  <script>  
    // ---- QUICK PERSONAL SETTINGS (edit these) ----  
    const DEFAULT_FROM = "Amir";               // your name  
    const DEFAULT_TO   = "My Wife ❤️";         // her name (Sarah)  
  
    // You can also pass names in URL like:  
    // ?from=Amir&to=Sita  
    const params = new URLSearchParams(location.search);  
    const from = params.get("from") || DEFAULT_FROM;  
    const to   = params.get("to")   || DEFAULT_TO;  
  
    document.getElementById("fromName").textContent = "From: " + from;  
    document.getElementById("toName").textContent   = "To: " + to;  
    document.getElementById("sign").textContent     = "— " + from;  
  
    // ---- No button runs away ----  
    const noBtn = document.getElementById("noBtn");  
    const card  = document.getElementById("card");  
    const phrases = ["Are you sure? 😭","Think again 🥺","Pls pls 🥹","Don’t break my heart 💔","Ok last chance 😤"];  
    let noCount = 0;  
  
    function moveNo(){  
      const r = card.getBoundingClientRect();  
      const b = noBtn.getBoundingClientRect();  
      const pad = 12;  
      const maxX = r.width - b.width - pad*2;  
      const maxY = r.height - b.height - pad*2;  
  
      const x = pad + Math.random() * Math.max(0, maxX);  
      const y = pad + Math.random() * Math.max(0, maxY);  
  
      noBtn.style.position = "absolute";  
      noBtn.style.left = x + "px";  
      noBtn.style.top  = y + "px";  
      noBtn.textContent = phrases[Math.min(noCount, phrases.length-1)];  
      noCount++;  
    }  
    noBtn.addEventListener("mouseenter", moveNo);  
    noBtn.addEventListener("click", moveNo);  
  
    // ---- Confetti ----  
    const yesBtn = document.getElementById("yesBtn");  
    const result = document.getElementById("result");  
    const canvas = document.getElementById("confetti");  
    const ctx = canvas.getContext("2d");  
  
    function fitCanvas(){  
      const dpr = devicePixelRatio || 1;  
      canvas.width = innerWidth * dpr;  
      canvas.height = innerHeight * dpr;  
      ctx.setTransform(dpr,0,0,dpr,0,0);  
    }  
  
    let pieces = [];  
    function launchConfetti(){  
      fitCanvas();  
      canvas.classList.remove("hidden");  
      pieces = Array.from({length: 180}, () => ({  
        x: Math.random()*innerWidth,  
        y: -20 - Math.random()*innerHeight*0.3,  
        w: 6 + Math.random()*6,  
        h: 8 + Math.random()*10,  
        vx: -2 + Math.random()*4,  
        vy: 2 + Math.random()*5,  
        r: Math.random()*Math.PI,  
        vr: -0.2 + Math.random()*0.4  
      }));  
  
      const start = performance.now();  
      function tick(t){  
        ctx.clearRect(0,0,innerWidth,innerHeight);  
        for(const p of pieces){  
          p.x += p.vx; p.y += p.vy; p.r += p.vr;  
          p.vy += 0.03;  
          ctx.save();  
          ctx.translate(p.x, p.y);  
          ctx.rotate(p.r);  
          ctx.fillRect(-p.w/2, -p.h/2, p.w, p.h);  
          ctx.restore();  
        }  
        if(t - start < 4200) requestAnimationFrame(tick);  
        else canvas.classList.add("hidden");  
      }  
      requestAnimationFrame(tick);  
    }  
  
    yesBtn.addEventListener("click", () => {  
      result.classList.remove("hidden");  
      yesBtn.disabled = true;  
      noBtn.disabled = true;  
      launchConfetti();  
    });  
  
    // ---- hearts in background ----  
    const hearts = ["💗","💖","💘","💕","💞","💓"];  
    for(let i=0;i<18;i++){  
      const s = document.createElement("div");  
      s.className = "heart";  
      s.textContent = hearts[Math.floor(Math.random()*hearts.length)];  
      s.style.setProperty("--x", Math.random()*100 + "vw");  
      s.style.setProperty("--s", (18 + Math.random()*22) + "px");  
      s.style.setProperty("--d", (7 + Math.random()*8) + "s");  
      s.style.animationDelay = (-Math.random()*10) + "s";  
      document.body.appendChild(s);  
    }  
  
    // ---- Share / edit ----  
    document.getElementById("shareBtn").addEventListener("click", async () => {  
      const url = location.origin + location.pathname + `?from=${encodeURIComponent(from)}&to=${encodeURIComponent(to)}`;  
      await navigator.clipboard.writeText(url);  
      alert("Link copied!");  
    });  
  
    document.getElementById("editBtn").addEventListener("click", () => {  
      const nf = prompt("From name:", from) || from;  
      const nt = prompt("To name:", to) || to;  
      location.href = location.pathname + `?from=${encodeURIComponent(nf)}&to=${encodeURIComponent(nt)}`;  
    });  
  
    // ---- Music play button (optional) ----  
    const playBtn = document.getElementById("playBtn");  
    const song = document.getElementById("song");  
    let playing = false;  
    playBtn.addEventListener("click", async () => {  
      try{  
        if(!playing){ await song.play(); playing = true; playBtn.textContent = "Pause music ⏸️"; }  
        else{ song.pause(); playing = false; playBtn.textContent = "Play music 🎵"; }  
      }catch(e){  
        alert("Add song.mp3 in the same GitHub repo as index.html to play music.");  
      }  
    });  
  </script>  
</body>  
</html>  
