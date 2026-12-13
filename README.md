<style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, Helvetica, sans-serif;
    }
body {
  background-color: #1A120E;
  color: #EDE6DF;
  line-height: 1.6;
}

header {
  padding: 70px 20px 40px;
  text-align: center;
}

header span {
  font-size: 11px;
  letter-spacing: 4px;
  color: #C8A97E;
  text-transform: uppercase;
}

header h1 {
  font-family: Georgia, 'Times New Roman', serif;
  font-size: 3.2rem;
  font-weight: 400;
  letter-spacing: 2px;
  margin: 12px 0 8px;
  color: #F5EEE6;
}

header p {
  color: #A99A8D;
  font-size: 13px;
  letter-spacing: 3px;
  text-transform: uppercase;
}

header .line {
  width: 50px;
  height: 1px;
  background: #C8A97E;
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
}

.gallery img {
  width: 100%;
  aspect-ratio: 4/3;
  object-fit: cover;
  border-radius: 0;
  display: block;
  border: 1px solid rgba(200,169,126,.15);
  transition: transform .6s ease, border-color .4s ease, filter .4s ease;
  filter: brightness(.95);
}

.gallery img:hover {
  transform: scale(1.02);
  border-color: rgba(200,169,126,.6);
  filter: brightness(1.05);
}

footer {
  text-align: center;
  padding: 35px 20px;
  color: #A99A8D;
  font-size: 12px;
  letter-spacing: 1px;
  border-top: 1px solid #2E211B;
  line-height: 2;
}

footer a {
  color: #C8A97E;
  text-decoration: none;
  font-weight: 700;
}

.back-btn {
  display: inline-block;
  margin: 18px 0 0 18px;
  background: transparent;
  color: #C8A97E !important;
  padding: 10px 16px;
  border: 1px solid #C8A97E;
  border-radius: 0;
  font-weight: 700;
  font-size: 12px;
  letter-spacing: 1px;
  text-transform: uppercase;
  transition: .3s;
}

.back-btn:hover {
  background: #C8A97E;
  color: #1A120E !important;
}
</style>
<body>
  <a class="back-btn" href="https://vzmama0-boop.github.io/cars/">← Back to Home</a>
  <header>
    <span>Automotive Visuals</span>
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
    <p>【entity-Instagram¦canonical_name=Instagram】: <a href="https://instagram.com/torqu3_" target="_blank">@torqu3_</a></p>
    <p>© 2026 Zema — Built for the love of cars</p>
  </footer>
</body>
