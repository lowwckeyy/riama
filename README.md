<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HEAR — A Place to Be Heard</title>

<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">

<style>
:root {
  --paper: #f7f4ee;
  --card: #fffdf8;
  --ink: #28352e;
  --muted: #747c72;
  --green: #526b58;
  --dark: #354c3c;
  --sage: #e4e9df;
  --clay: #b87960;
  --line: #e8e3d9;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  background: var(--paper);
  color: var(--ink);
  font-family: 'DM Sans', sans-serif;
}

header {
  max-width: 1100px;
  margin: auto;
  padding: 26px 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-family: 'Playfair Display', serif;
  font-size: 32px;
  letter-spacing: 3px;
  color: var(--dark);
  font-weight: 700;
}

.tag {
  color: var(--muted);
  font-size: 12px;
}

.lang {
  padding: 9px 15px;
  border: 1px solid var(--line);
  border-radius: 20px;
  background: var(--card);
  cursor: pointer;
}

main {
  max-width: 1100px;
  margin: 20px auto 70px;
  padding: 0 24px;
}

.hero {
  background: var(--sage);
  border-radius: 26px;
  padding: 55px;
  display: grid;
  grid-template-columns: 1.4fr .8fr;
  gap: 30px;
  align-items: center;
}

.eyebrow {
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 11px;
  color: var(--clay);
  font-weight: 700;
}

h1 {
  font: 600 clamp(38px, 5vw, 60px)/1.1 'Playfair Display', serif;
  color: var(--dark);
  margin: 15px 0;
}

.hero p {
  max-width: 540px;
  color: #58665b;
  line-height: 1.8;
}

.hero-art {
  background: #d5dfd2;
  border-radius: 50%;
  width: 230px;
  height: 230px;
  margin: auto;
  display: grid;
  place-items: center;
  text-align: center;
  color: var(--dark);
  font: 600 25px 'Playfair Display', serif;
}

.btn {
  display: inline-block;
  background: var(--green);
  color: white;
  border: 0;
  border-radius: 25px;
  padding: 13px 22px;
  font: 600 14px 'DM Sans', sans-serif;
  cursor: pointer;
  text-decoration: none;
}

.section-head {
  margin: 48px 0 18px;
}

h2 {
  font: 600 30px 'Playfair Display', serif;
  color: var(--dark);
  margin: 0;
}

.section-head p {
  color: var(--muted);
  font-size: 13px;
}

.layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 22px;
}

.panel {
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: 20px;
  padding: 25px;
}

label {
  display: block;
  font-size: 13px;
  font-weight: 600;
  margin: 15px 0 7px;
}

input, select, textarea {
  width: 100%;
  padding: 12px 13px;
  border: 1px solid var(--line);
  border-radius: 11px;
  background: #fffefa;
  font: 14px 'DM Sans', sans-serif;
  color: var(--ink);
}

textarea {
  min-height: 145px;
  resize: vertical;
  line-height: 1.6;
}

.hint, .notice {
  font-size: 12px;
  color: var(--muted);
  line-height: 1.6;
}

.story {
  border-bottom: 1px solid var(--line);
  padding: 17px 0;
}

.story h3 {
  font: 600 19px 'Playfair Display', serif;
  margin: 0 0 7px;
}

.story p {
  font-size: 13px;
  line-height: 1.7;
  color: #657066;
}

.meta {
  font-size: 11px;
  color: var(--clay);
  font-weight: 600;
}

footer {
  text-align: center;
  padding: 28px;
  color: var(--muted);
  font-size: 12px;
}

@media(max-width:760px) {
  .hero {
    grid-template-columns: 1fr;
    padding: 35px 25px;
  }
  .hero-art {
    width: 170px;
    height: 170px;
  }
  .layout {
    grid-template-columns: 1fr;
  }
}
</style>
</head>

<body>

<header>
  <div>
    <div class="logo">HEAR</div>
    <div class="tag">A place to be heard</div>
  </div>
  <button class="lang" id="langBtn">EN / ID</button>
</header>

<main>

<section class="hero">
  <div>
    <div class="eyebrow">Ruang untuk bercerita</div>
    <h1>Your story deserves to be heard.</h1>
    <p>
      Tidak semua hal mudah diceritakan.
      HEAR hadir sebagai ruang hangat untuk berbagi cerita,
      tanpa takut dihakimi. Kamu boleh bercerita sebagai
      anonim atau menggunakan nama samaran.
    </p>
    <a href="#share" class="btn">Mulai bercerita</a>
  </div>

  <div class="hero-art">
    You are<br>not alone.
  </div>
</section>

<div class="section-head" id="share">
  <h2>Bagikan ceritamu</h2>
  <p>Ceritakan apa yang sedang ingin kamu keluarkan.</p>
</div>

<section class="layout">

<form class="panel" id="storyForm">

  <div class="eyebrow">Your space, your pace</div>

  <label>Judul cerita</label>
  <input id="title" maxlength="90"
    placeholder="Apa yang ingin kamu ceritakan?" required>

  <label>Kategori</label>
  <select id="category">
    <option>Life</option>
    <option>Relationship</option>
    <option>Family</option>
    <option>Friendship</option>
    <option>Work & Study</option>
    <option>Self-growth</option>
    <option>Other</option>
  </select>

  <label>Nama tampilan</label>
  <input id="author" maxlength="40"
    placeholder="Anonymous">

  <label>Ceritamu</label>
  <textarea id="story" maxlength="2000"
    placeholder="Mulai dari mana pun yang terasa nyaman..."
    required></textarea>

  <p class="hint">
    Jangan sertakan alamat, nomor telepon,
    atau informasi pribadi yang sensitif.
  </p>

  <button class="btn" type="submit">Kirim cerita</button>

  <p class="notice" id="status">
    Cerita tersimpan sementara di browser ini.
  </p>

</form>

<div class="panel">
  <div class="eyebrow">Community stories</div>
  <h2 style="margin:8px 0">Cerita dari HEAR</h2>
  <p class="hint">
    Cerita dari komunitas HEAR.
  </p>

  <div id="stories">
    <article class="story">
      <div class="meta">LIFE · ANONYMOUS</div>
      <h3>Pelan-pelan juga tidak apa-apa</h3>
      <p>
        Akhir-akhir ini aku belajar bahwa setiap orang
        punya waktunya masing-masing. Mungkin hari ini
        belum sampai, tapi bukan berarti aku gagal.
      </p>
    </article>
  </div>
</div>

</section>
</main>

<footer>
  HEAR · Listen with kindness. Share with courage.
</footer>

<script>
const form = document.getElementById("storyForm");
const stories = document.getElementById("stories");

let savedStories = JSON.parse(
  localStorage.getItem("hearStories") || "[]"
);

function displayStory(item) {
  const article = document.createElement("article");
  article.className = "story";

  const meta = document.createElement("div");
  meta.className = "meta";
  meta.textContent =
    item.category + " · " + item.author;

  const title = document.createElement("h3");
  title.textContent = item.title;

  const content = document.createElement("p");
  content.textContent = item.story;

  article.append(meta, title, content);
  stories.prepend(article);
}

savedStories.forEach(displayStory);

form.addEventListener("submit", function(event) {
  event.preventDefault();

  const item = {
    title: document.getElementById("title").value.trim(),
    category: document.getElementById("category").value,
    author: document.getElementById("author").value.trim()
      || "Anonymous",
    story: document.getElementById("story").value.trim()
  };

  if (!item.title || !item.story) return;

  savedStories.unshift(item);

  localStorage.setItem(
    "hearStories",
    JSON.stringify(savedStories)
  );

  displayStory(item);
  form.reset();

  document.getElementById("status").textContent =
    "Cerita berhasil disimpan di browser ini.";
});
</script>

</body>
</html>
