
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>Zema's Gallery | Automotive Visuals</title>
  <style>
    :root{ --black:#0F0F0F; --brown:#6B4F3F; --soft-brown:#A0785A; --off-white:#EDE6DF; }
    *{margin:0;padding:0;box-sizing:border-box;font-family:"Helvetica Neue",Arial,sans-serif}
    html{scroll-behavior:smooth}
    body{background:var(--black);color:var(--off-white);line-height:1.6;overflow-x:hidden}
    img{max-width:100%;display:block}
    a{-webkit-tap-highlight-color:transparent}

    /* ===== BACK BAR - NI YANG BARU ===== */
    .back-bar{
      position:sticky; top:0; z-index:60;
      display:flex; justify-content:space-between; align-items:center; gap:12px;
      background:rgba(15,15,15,.95); backdrop-filter:blur(12px);
      padding:12px 16px; padding-top:calc(12px + env(safe-area-inset-top));
      border-bottom:1px solid rgba(160,120,90,.3);
    }
    .back-btn{
      display:inline-flex; align-items:center; gap:8px;
      background:var(--off-white); color:#111;
      padding:11px 18px; border-radius:999px;
      font-weight:800; font-size:14px; text-decoration:none; min-height:44px; white-space:nowrap;
    }
    .back-bar b{font-size:16px; letter-spacing:1px; white-space:nowrap}
    .back-bar b span{color:var(--soft-brown)}

    /* ===== HEADER GALLERY ===== */
    header{max-width:1100px;margin:auto;padding:36px 16px 8px;text-align:center}
    header small{letter-spacing:4px;color:var(--soft-brown);font-weight:800;font-size:11px}
    header h1{font-size:clamp(32px,8vw,56px);letter-spacing:2px;line-height:1;margin:12px 0}
    header p{color:#c9c0b8;max-width:560px;margin:0 auto;font-size:15px}

    /* ===== FILTER ===== */
    .filters{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;max-width:1100px;margin:22px auto 0;padding:0 16px}
    .filters button{background:#1a1a1a;border:1px solid #333;color:#ccc;padding:10px 16px;border-radius:999px;cursor:pointer;min-height:42px;font-size:14px}
    .filters button.active{background:var(--off-white);color:#111;border-color:var(--off-white)}

    /* ===== GALLERY GRID ===== */
    .gallery{max-width:1100px;margin:20px auto;padding:0 16px 20px;columns:2;column-gap:14px}
    .g-item{position:relative;border-radius:18px;overflow:hidden;margin-bottom:14px;break-inside:avoid;border:1px solid rgba(160,120,90,.25);cursor:pointer;background:#1a1a1a}
    .g-item img{width:100%;height:auto;display:block;transition:.5s}
    .g-item:hover img{transform:scale(1.04)}
    .g-item .cap{position:absolute;left:0;right:0;bottom:0;padding:44px 14px 12px;background:linear-gradient(transparent,rgba(0,0,0,.85));color:#fff;font-size:12px}
    .g-item .cap b{display:block;font-size:14px}

    /* ===== BOTTOM BACK BUTTON JUGAK ===== */
    .bottom-back{max-width:1100px;margin:10px auto 30px;padding:0 16px;text-align:center}
    .bottom-back a{display:inline-flex;justify-content:center;align-items:center;min-height:52px;padding:14px 28px;border-radius:999px;background:var(--off-white);color:#111;font-weight:800;font-size:15px;text-decoration:none;width:100%;max-width:420px}

    footer{padding:26px 16px calc(26px + env(safe-area-inset-bottom));border-top:1px solid rgba(160,120,90,.3);text-align:center;font-size:12px;opacity:.7;line-height:1.8}

    /* LIGHTBOX */
    #lightbox{position:fixed;inset:0;background:rgba(0,0,0,.94);display:none;align-items:center;justify-content:center;z-index:99;padding:16px}
    #lightbox.open{display:flex}
    #lightbox img{max-width:100%;max-height:85svh;border-radius:14px;object-fit:contain}
    #lightbox span{position:absolute;top:12px;right:18px;font-size:36px;cursor:pointer;color:#fff;width:48px;height:48px;display:flex;align-items:center;justify-content:center}
    #lightbox p{position:absolute;bottom:22px;left:0;right:0;text-align:center;color:#ccc;font-size:14px}

    /* ===== PHONE ===== */
    @media(max-width:640px){
      .gallery{columns:1;column-gap:0}
      .g-item{border-radius:16px}
      .back-bar b{font-size:14px}
      .back-btn{padding:10px 14px;font-size:13px}
      .filters{flex-wrap:nowrap;overflow-x:auto;justify-content:flex-start;padding-bottom:4px;-webkit-overflow-scrolling:touch}
      .filters button{flex-shrink:0}
      header{padding-top:26px}
    }
    /* TABLET */
    @media(min-width:641px) and (max-width:1024px){
      .gallery{columns:2}
      header,.filters,.gallery,.bottom-back{padding-left:32px;padding-right:32px}
    }
    /* PC */
    @media(min-width:1025px){
      .back-bar{padding-left:5%;padding-right:5%}
      header,.filters,.gallery,.bottom-back{padding-left:5%;padding-right:5%}
    }
  </style>
</head>
<body>

  <!-- ===== BACK BUTTON ATAS - TEKAN NI BALIK KE MAIN SITE ===== -->
  <div class="back-bar">
    <a class="back-btn" href="https://vzmama0-boop.github.io/cars/">← Back to Home</a>
    <b>Zema's <span>•</span> Gallery</b>
  </div>

  <header>
    <small>✦ FULL GALLERY</small>
    <h1>Zema's Gallery</h1>
    <p>All shots by me unless stated. Tap any photo to view full. Sepang, JDM meets, supercars & track days.</p>
  </header>

  <div class="filters">
    <button class="active" onclick="filterGallery('all',this)">All</button>
    <button onclick="filterGallery('sepang',this)">Sepang</button>
    <button onclick="filterGallery('jdm',this)">JDM</button>
    <button onclick="filterGallery('supercar',this)">Supercar</button>
  </div>

  <div class="gallery" id="galleryGrid">
    <!-- TUKAR src ni ikut nama fail gambar dalam repo _ kau -->
    <div class="g-item" data-cat="sepang"><img src="moto.jpg" alt="Sepang"><div class="cap"><b>MotoGP / Sepang</b>Track Day • Sepang Circuit</div></div>
    <div class="g-item" data-cat="supercar"><img src="one.jpg" alt="【entity-McLaren¦canonical_name=McLaren】"><div class="cap"><b>【entity-McLaren¦canonical_name=McLaren】 on Track</b>Supercar • Sepang</div></div>
    <div class="g-item" data-cat="sepang"><img src="f1.jpg" alt="F1"><div class="cap"><b>F1 / Open Wheel</b>Race Day • Sepang</div></div>
    <div class="g-item" data-cat="jdm"><img src="event.jpg" alt="Event"><div class="cap"><b>Night Meet / JDM</b>Car Event • Malaysia</div></div>
    <div class="g-item" data-cat="jdm"><img src="ae86.jpg" alt="AE86"><div class="cap"><b>AE86 Night Meet</b>JDM • Shah Alam</div></div>
    <div class="g-item" data-cat="supercar"><img src="【entity-porsche¦canonical_name=Porsche】.jpg" alt="【entity-Porsche¦canonical_name=Porsche】"><div class="cap"><b>Black 【entity-Porsche¦canonical_name=Porsche】</b>Car Meet • Night</div></div>
    <div class="g-item" data-cat="supercar"><img src="【entity-mclaren¦canonical_name=McLaren】-blue.jpg" alt="【entity-McLaren¦canonical_name=McLaren】 Blue"><div class="cap"><b>Blue 【entity-McLaren¦canonical_name=McLaren】</b>Supercar</div></div>
    <div class="g-item" data-cat="jdm"><img src="bnr34.jpg" alt="BNR34"><div class="cap"><b>BNR34 • RB26</b>Engine Bay • JDM Legend</div></div>
  </div>

  <!-- ===== BACK BUTTON BAWAH JUGAK - SENANG TAK PAYAH SCROLL ATAS ===== -->
  <div class="bottom-back">
    <a href="https://vzmama0-boop.github.io/cars/">← Back to Home</a>
  </div>

  <footer>© 2026 Zema — All shots by me unless stated<br>Built with passion in Malaysia</footer>

  <div id="lightbox" onclick="closeLightbox()"><span>×</span><img id="lbImg"><p id="lbCap"></p></div>

<script>
document.querySelectorAll('.g-item').forEach(item=>{
  item.addEventListener('click',()=>{
    document.getElementById('lbImg').src = item.querySelector('img').src;
    document.getElementById('lbCap').textContent = item.querySelector('b').textContent;
    document.getElementById('lightbox').classList.add('open');
  });
});
function closeLightbox(){ document.getElementById('lightbox').classList.remove('open'); }
function filterGallery(cat,btn){
  document.querySelectorAll('.filters button').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  document.querySelectorAll('.g-item').forEach(item=>{
    item.style.display = (cat==='all' || item.dataset.cat===cat) ? 'block' : 'none';
  });
}
</script>
</body>
</html>
