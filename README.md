<style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, Helvetica, sans-serif;
    }
body {
  background-color: #1D1410;
  color: #EDE6DF;
  line-height: 1.6;
}

header {
  padding: 60px 20px;
  text-align: center;
}

header h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
}

header p {
  color: #A99A8D;
}

section {
  padding: 40px 20px;
  max-width: 1100px;
  margin: auto;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 15px;
}

.gallery img {
  width: 100%;
  border-radius: 0;
  transition: transform 0.3s ease;
  display: block;
}

.gallery img:hover {
  transform: scale(1.03);
}

.about {
  text-align: center;
  color: #cccccc;
}

footer {
  text-align: center;
  padding: 30px;
  color: #A99A8D;
  font-size: 0.9rem;
  border-top: 1px solid #2E211B;
}

a {
  color: #A99A8D;
  text-decoration: none;
}

.back-btn {
  display: inline-block;
  margin: 16px 0 0 16px;
  background: #EDE6DF;
  color: #111 !important;
  padding: 11px 18px;
  border-radius: 0;
  font-weight: 800;
  font-size: 14px;
}
</style>
<body>
  <a class="back-btn" href="https://vzmama0-boop.github.io/cars/">← Back to Home</a>
  <header>
    <h1>Zema's</h1>
    <p>Gallery</p>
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
  <section class="about">
  </section>
  <footer>
    <p>Instagram: <a href="https://instagram.com/torqu3_" target="_blank">@torqu3_</a></p>
    <p>© 2026 Zema</p>
  </footer>
</body>
