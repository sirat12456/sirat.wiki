Welcome to the sirat wiki!
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>LANGKAH NUSANTARA</title>
  <style>
    body { font-family: sans-serif; margin: 0; padding: 0; background: #f5f5f5; }
    header { background: #1b5e20; color: white; padding: 20px; text-align: center; }
    nav { background: #2e7d32; text-align: center; padding: 10px; }
    nav a { color: white; margin: 0 10px; text-decoration: none; }
    section { padding: 20px; }
    form input, form textarea, form button {
      display: block; width: 100%; margin: 10px 0; padding: 10px;
    }
    .gallery img { width: 100%; max-width: 300px; margin: 10px; border-radius: 10px; }
    footer { text-align: center; padding: 20px; background: #ccc; }
    .wa-button {
      display: inline-block; padding: 10px 20px; background: green;
      color: white; text-decoration: none; border-radius: 5px;
    }
  </style>
</head>
<body>
  <header>
    <h1>LANGKAH NUSANTARA</h1>
    <p>Open Trip • Gunung • Alam Nusantara</p>
  </header>

  <nav>
    <a href="#daftar">Daftar Trip</a>
    <a href="#galeri">Galeri</a>
    <a href="#artikel">Tips</a>
    <a href="https://wa.me/6282245942184" class="wa-button">WhatsApp Kami</a>
  </nav>

  <section id="daftar">
    <h2>Formulir Pendaftaran</h2>
    <form action="https://formspree.io/f/your-form-id" method="POST">
      <input type="text" name="nama" placeholder="Nama Lengkap" required />
      <input type="email" name="email" placeholder="Email" required />
      <input type="text" name="trip" placeholder="Trip yang dipilih" required />
      <textarea name="pesan" placeholder="Pesan tambahan"></textarea>
      <button type="submit">Daftar Sekarang</button>
    </form>
  </section>

  <section id="galeri">
    <h2>Galeri Foto</h2>
    <div class="gallery">
      <img src="foto1.jpg" alt="Gunung Rinjani" />
      <img src="foto2.jpg" alt="Trip Dieng" />
      <img src="foto3.jpg" alt="Pantai Gili" />
    </div>
  </section>

  <section id="artikel">
    <h2>Tips Travelling</h2>
    <article>
      <h3>5 Tips Naik Gunung untuk Pemula</h3>
      <p>Pastikan kondisi tubuh fit, bawa perlengkapan standar, dan jangan lupa sampah dibawa turun!</p>
    </article>
  </section>

  <footer>
    <p>&copy; 2025 LANGKAH NUSANTARA • +62 822-4594-2184</p>
  </footer>
</body>
</html>