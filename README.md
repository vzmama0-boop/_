<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Inter:wght@400;700;800&display=swap" rel="stylesheet">
<style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Inter', Arial, Helvetica, sans-serif;
    }
body {
  background-color: #0A0A0A;
  color: #fff;
  line-height: 1.6;
}

header {
  padding: 70px 20px 40px;
  text-align: center;
}

header h1 {
  font-family: 'Orbitron', sans-serif;
  font-size: 3.2rem;
  font-weight: 900;
  letter-spacing: 2px;
  text-transform: uppercase;
  margin: 12px 0 8px;
  background: linear-gradient(180deg,#FFFFFF 0%,#F2F2F2 18%,#C0C0C0 38%,#6E6E6E 50%,#E8E8E8 55%,#FFFFFF 68%,#8A8A8A 85%,#D9D9D9 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

header p {
  color: #999;
  font-size: 13px;
  letter-spacing: 3px;
  text-transform: uppercase;
  font-weight: 800;
}

header .line {
  width: 60px;
  height: 2px;
  background: linear-gradient(90deg, transparent, #C0C0C0, #FFFFFF, #8A8A8A, transparent);
  margin: 22px auto 0;
}

section {
  padding: 20px 20px 50px;
  max-width: 1150px;
  margin: auto;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 14px;
  align-items: start;
}

.gallery img {
  width: 100%;
  height: auto;
  border-radius: 0;
  display: block;
  border: 1px solid #222;
  transition: transform .3s ease, border-color .3s ease;
}

.gallery img:hover {
  transform: scale(1.02);
  border-color: #C0C0C0;
}

footer {
  text-align: center;
  padding: 35px 20px;
  color: #888;
  font-size: 12px;
  letter-spacing: 1px;
  border-top: 1px solid #222;
  line-height: 2;
}

footer a {
  background: linear-gradient(180deg,#FFFFFF,#C0C0C0 50%,#8A8A8A);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-decoration: none;
  font-weight: 800;
}

.back-btn {
  display: inline-block;
  margin: 18px 0 0 18px;
  background: linear-gradient(180deg,#FFFFFF 0%,#D9D9D9 40%,#A8A8A8 100%);
  color: #111 !important;
  padding: 10px 16px;
  border: 1px solid #888;
  border-radius: 0;
  font-weight: 800;
  font-size: 12px;
  letter-spacing: 1px;
  text-transform: uppercase;
}
</style>
<body>
  <a class="back-btn" href="https://vzmama0-boop.github.io/cars/">← Back to Home</a>
  <header>
    <h1>Zema's</h1>
    <p>Gallery</p>
    <div class="line"></div>
  </header>
  <section>
    <div class="gallery">
      <img src="car 01.jpg" alt="Photo 1">
      <img src="car 02.jpg" alt="Photo 2">
      <img src="pop3.jpg" alt="Photo 3">
      <img src="ota.jpg" alt="Photo 4">
      <img src="io5.jpg" alt="photo 5">
      <img src="jdm 1.jpg" alt="photo 6">
      <img src="io7.jpg" alt="photo 7">
      <img src="mclaren.jpg" alt="photo 8">
      <img src="kk.jpg" alt="photo 9">
      <img src="que.jpg" alt="photo 10">
      <img src="typo.jpg" alt="photo 11">
      <img src="lembu.jpg" alt="photo 12">
      <img src="io1.jpg" alt="photo 13">
      <img src="io6.jpg" alt="photo 14">
      <img src="lambo.jpg" alt="photo 15">
      <img src="bpk.jpg" alt="photo 16">
      <img src="mc3.jpg" alt="photo 17">
      <img src="io2.jpg" alt="photo 18">
      <img src="mc5.jpg" alt="photo 19">
      <img src="car 05.jpg" alt="photo 20">
    </div>
  </section>
  <footer>
    <p> Instagram: <a href="https://instagram.com/torqu3_" target="_blank">@torqu3_</a></p>
    <p>© 2026 Zema — Built for the love of cars</p>
  </footer>
</body>
