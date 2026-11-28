
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HEAR — Everyone Deserves to Be Heard</title>
<style>
:root {
  --purple: #8065a7;
  --dark: #51416b;
  --lavender: #f2edf8;
  --cream: #fbf9f6;
  --text: #37313f;
  --muted: #8b8293;
  --white: #ffffff;
  --border: #ece6f1;
}
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: Inter, "Segoe UI", Arial, sans-serif;
  background: var(--cream);
  color: var(--text);
}
button, input, textarea, select { font: inherit; }
button { cursor: pointer; }
nav {
  height: 72px;
  background: rgba(255,255,255,.94);
  border-bottom: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 7%;
  position: sticky;
  top: 0;
  z-index: 10;
}
.logo {
  color: var(--purple);
  font-size: 27px;
  font-weight: 800;
  letter-spacing: 2px;
}
.nav-links { display: flex; gap: 25px; align-items: center; }
.nav-links a {
  text-decoration: none;
  color: var(--dark);
  font-size: 14px;
}
.nav-links a:hover { color: var(--purple); }
.nav-button {
  background: var(--purple);
  color: white !important;
  padding: 10px 18px;
  border-radius: 24px;
}
.hero {
  padding: 75px 8% 65px;
  background: linear-gradient(120deg,#f2edf8,#fbf4ee);
  text-align: center;
}
.eyebrow {
  color: var(--purple);
  font-size: 12px;
  letter-spacing: 2px;
  font-weight: 700;
}
.hero h1 {
  color: var(--dark);
  font-size: clamp(38px,6vw,62px);
  line-height: 1.12;
  margin: 18px 0;
}
.hero p {
  color: #746a7c;
  max-width: 560px;
  margin: 0 auto;
  line-height: 1.8;
  font-size: 16px;
}
.primary {
  background: var(--purple);
  color: white;
  border: 0;
  padding: 13px 24px;
  border-radius: 28px;
  margin-top: 25px;
  font-weight: 600;
}
.primary:hover { background: var(--dark); }
main {
  max-width: 1120px;
  margin: 48px auto;
  padding: 0 22px;
}
.section-heading {
  display: flex;
  justify-content: space-between;
  align-items: end;
  gap: 15px;
  margin-bottom: 23px;
}
h2 { color: var(--dark); margin: 0 0 7px; font-size: 26px; }
.subheading { color: var(--muted); font-size: 14px; }
.layout {
  display: grid;
  grid-template-columns: minmax(0,1fr) 300px;
  gap: 25px;
  align-items: start;
}
.panel, .story-card {
  background: white;
  border: 1px solid var(--border);
  border-radius: 18px;
  padding: 23px;
  margin-bottom: 17px;
}
.panel h3 { color: var(--dark); margin-top: 0; }
label {
  display: block;
  font-size: 13px;
  color: var(--dark);
  font-weight: 650;
  margin: 15px 0 7px;
}
input, textarea, select {
  width: 100%;
  border: 1px solid var(--border);
  background: #fdfcfe;
  padding: 12px 13px;
  border-radius: 10px;
  outline: none;
  color: var(--text);
}
input:focus, textarea:focus, select:focus {
  border-color: var(--purple);
}
textarea { resize: vertical; min-height: 125px; line-height: 1.6; }
.hint { color: var(--muted); font-size: 12px; margin-top: 6px; }
.choice {
  display: flex;
  gap: 10px;
  align-items: center;
  margin: 12px 0;
  font-size: 13px;
}
.choice input { width: auto; accent-color: var(--purple); }
.submit {
  width: 100%;
  border: 0;
  padding: 13px;
  border-radius: 11px;
  color: white;
  background: var(--purple);
  font-weight: 650;
  margin-top: 17px;
}
.submit:hover { background: var(--dark); }
.filter-row {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 17px;
}
.filter {
  border: 1px solid var(--border);
  background: white;
  color: var(--dark);
  border-radius: 25px;
  padding: 8px 13px;
  font-size: 12px;
}
.filter.active, .filter:hover {
  background: var(--lavender);
  border-color: #c8b5df;
  color: var(--purple);
}
.story-meta {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  color: var(--muted);
  font-size: 11px;
  margin-bottom: 15px;
}
.category {
  display: inline-block;
  color: var(--purple);
  background: var(--lavender);
  border-radius: 20px;
  padding: 6px 10px;
  font-size: 11px;
}
.story-card h3 {
  color: var(--dark);
  font-size: 18px;
  margin: 13px 0 9px;
}
.story-card p {
  font-size: 14px;
  line-height: 1.75;
  color: #696170;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}
.story-actions {
  border-top: 1px solid var(--border);
  padding-top: 13px;
  margin-top: 17px;
  display: flex;
  gap: 9px;
  flex-wrap: wrap;
}
.react {
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 7px 11px;
  background: white;
  color: #756b7c;
  font-size: 12px;
}
.react:hover { background: var(--lavender); color: var(--purple); }
.side-box {
  background: #f1ebf7;
  border-radius: 16px;
  padding: 20px;
  margin-bottom: 16px;
}
.side-box h3 { color: var(--dark); margin-top: 0; font-size: 16px; }
.side-box p { color: #746a7c; font-size: 13px; line-height: 1.7; }
.side-box ul {
  padding-left: 18px;
  color: #746a7c;
  font-size: 13px;
  line-height: 2;
}
.empty {
  background: white;
  border: 1px dashed #d9cde5;
  padding: 35px 20px;
  border-radius: 15px;
  text-align: center;
  color: var(--muted);
  font-size: 14px;
}
footer {
  text-align: center;
  padding: 35px 20px;
  background: #f1ebf7;
  color: #746a7c;
  font-size: 13px;
  line-height: 1.8;
}
.notice {
  font-size: 11px;
  color: var(--muted);
  line-height: 1.6;
  margin-top: 12px;
}
@media(max-width:760px) {
  nav { padding: 0 5%; }
  .nav-links { gap: 12px; }
  .nav-links a { font-size: 12px; }
  .layout { grid-template-columns: 1fr; }
  .hero { padding: 58px 7%; }
  main { margin-top: 35px; }
  .section-heading { align-items: start; flex-direction: column; }
}
@media(max-width:430px) {
  .nav-links a:first-child { display: none; }
  .nav-button { padding: 9px 12px; }
}
</style>
</head>

<body>
<nav>
  <div class="logo">HEAR.</div>
  <div class="nav-links">
    <a href="#stories">Stories</a>
    <a href="#about">About</a>
    <a class="nav-button" href="#share">Share a story</a>
  </div>
</nav>

<header class="hero">
  <div class="eyebrow">A SPACE TO BE YOURSELF</div>
  <h1>Everyone deserves<br>to be heard.</h1>
  <p>
    Sometimes you don't need the perfect words.
    You just need a place where you can express yourself
    and feel that you're not alone.
  </p>
  <button class="primary" onclick="document.getElementById('share').scrollIntoView({behavior:'smooth'})">
    Share your story →
  </button>
</header>

<main>
  <div class="section-heading">
    <div>
      <h2>Stories from the community</h2>
      <div class="subheading">Real thoughts, shared experiences, and human connections.</div>
    </div>
  </div>

  <div class="layout">
    <section id="stories">
      <div class="filter-row" id="filters">
        <button class="filter active" data-filter="All">All stories</button>
        <button class="filter" data-filter="Career & Future">Career</button>
        <button class="filter" data-filter="Relationships">Relationships</button>
        <button class="filter" data-filter="Self-Discovery">Self-discovery</button>
        <button class="filter" data-filter="Family & Personal Life">Family</button>
        <button class="filter" data-filter="Academic Pressure">Academic</button>
        <button class="filter" data-filter="Financial Matters">Finance</button>
        <button class="filter" data-filter="Everyday Thoughts">Everyday</button>
      </div>
      <div id="feed"></div>
    </section>

    <aside>
      <div class="panel" id="share">
        <h3>Your story matters.</h3>
        <div class="subheading">What's on your mind today?</div>

        <form id="storyForm">
          <label for="title">Give your story a title</label>
          <input id="title" maxlength="90" placeholder="A little about what I'm feeling..." required>

          <label for="category">Choose a category</label>
          <select id="category" required>
            <option value="">Select a topic</option>
            <option>Career & Future</option>
            <option>Family & Personal Life</option>
            <option>Relationships</option>
            <option>Self-Discovery</option>
            <option>Academic Pressure</option>
            <option>Financial Matters</option>
            <option>Everyday Thoughts</option>
          </select>

          <label for="story">Your story</label>
          <textarea id="story" maxlength="2000" placeholder="You can start wherever you feel comfortable..." required></textarea>
          <div class="hint">Maximum 2,000 characters. Please avoid sharing identifying or sensitive personal details.</div>

          <label>How would you like to share?</label>
          <div class="choice">
            <input type="radio" name="identity" value="anonymous" checked>
            <span>Share anonymously</span>
          </div>
          <div class="choice">
            <input type="radio" name="identity" value="profile">
            <span>Use a display name</span>
          </div>

          <div id="nameField" style="display:none">
            <label for="displayName">Your display name</label>
            <input id="displayName" maxlength="30" placeholder="Choose a nickname">
          </div>

          <button class="submit" type="submit">Share my story ♡</button>
        </form>
        <div class="notice">
          Prototype notice: stories are saved only in this browser.
          This is not yet a private or moderated public platform.
        </div>
      </div>

      <div class="side-box" id="about">
        <h3>A gentle reminder ♡</h3>
        <p>
          You don't have to have everything figured out.
          Your experiences matter, and it's okay to take your time.
        </p>
      </div>

      <div class="side-box">
        <h3>Our community values</h3>
        <ul>
          <li>Listen without judging.</li>
          <li>Respect different experiences.</li>
          <li>Be kind in every interaction.</li>
          <li>Protect each other's privacy.</li>
        </ul>
      </div>
    </aside>
  </div>
</main>

<footer>
  <strong>HEAR.</strong><br>
  Everyone deserves to be heard.<br>
  A little space to share, connect, and feel less alone.
</footer>

<script>
const initialStories = [
  {
    id: 1,
    title: "I feel like everyone is moving forward, except me.",
    category: "Career & Future",
    body: "I just graduated, and sometimes I feel lost about what to do next. Everyone seems to have their own plans. I'm trying to find my way, but I don't know where to start. I hope I'm not the only one feeling this way.",
    author: "Anonymous",
    reactions: { heard: 4, relate: 3, thanks: 1 },
    time: "Community example"
  },
  {
    id: 2,
    title: "Sometimes I just want someone to listen.",
    category: "Relationships",
    body: "I have friends, but I don't always feel comfortable sharing everything. Sometimes I don't need advice. I just want to talk without feeling like I'm being judged.",
    author: "A little voice",
    reactions: { heard: 5, relate: 4, thanks: 2 },
    time: "Community example"
  }
];

let stories = [];
let currentFilter = "All";

try {
  const saved = localStorage.getItem("hearStories");
  stories = saved ? JSON.parse(saved) : initialStories;
  if (!Array.isArray(stories)) stories = initialStories;
} catch (error) {
  stories = initialStories;
}

function saveStories() {
  try {
    localStorage.setItem("hearStories", JSON.stringify(stories));
  } catch (error) {
    alert("Unable to save in this browser. Please check your browser storage settings.");
  }
}

function escapeHTML(value) {
  return String(value).replace(/[&<>"']/g, char => ({
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#039;"
  })[char]);
}

function renderStories() {
  const feed = document.getElementById("feed");
  const visible = stories.filter(story =>
    currentFilter === "All" || story.category === currentFilter
  );

  if (visible.length === 0) {
    feed.innerHTML = '<div class="empty">No stories in this category yet. You can be the first to share. ♡</div>';
    return;
  }

  feed.innerHTML = visible.slice().reverse().map(story => `
    <article class="story-card">
      <div class="story-meta">
        <span>${escapeHTML(story.author)}</span>
        <span>${escapeHTML(story.time)}</span>
      </div>
      <span class="category">${escapeHTML(story.category)}</span>
      <h3>${escapeHTML(story.title)}</h3>
      <p>${escapeHTML(story.body)}</p>
      <div class="story-actions">
        <button class="react" onclick="reactTo(${story.id},'heard')">
          ♡ I hear you (${story.reactions.heard})
        </button>
        <button class="react" onclick="reactTo(${story.id},'relate')">
          ♡ I relate (${story.reactions.relate})
        </button>
        <button class="react" onclick="reactTo(${story.id},'thanks')">
          ♡ Thank you (${story.reactions.thanks})
        </button>
      </div>
    </article>
  `).join("");
}

function reactTo(id, type) {
  const story = stories.find(item => item.id === id);
  if (!story) return;

  if (!story.reactions) {
    story.reactions = { heard: 0, relate: 0, thanks: 0 };
  }

  story.reactions[type] = (story.reactions[type] || 0) + 1;
  saveStories();
  renderStories();
}

document.querySelectorAll('input[name="identity"]').forEach(input => {
  input.addEventListener("change", () => {
    document.getElementById("nameField").style.display =
      document.querySelector('input[name="identity"]:checked').value === "profile"
      ? "block" : "none";
  });
});

document.getElementById("storyForm").addEventListener("submit", event => {
  event.preventDefault();

  const title = document.getElementById("title").value.trim();
  const category = document.getElementById("category").value;
  const body = document.getElementById("story").value.trim();
  const identity = document.querySelector('input[name="identity"]:checked').value;
  const displayName = document.getElementById("displayName").value.trim();

  if (!title || !category || !body) {
    alert("Please complete all required fields.");
    return;
  }

  if (identity === "profile" && !displayName) {
    alert("Please enter a display name, or choose anonymous sharing.");
    return;
  }

  const newStory = {
    id: Date.now(),
    title,
    category,
    body,
    author: identity === "anonymous" ? "Anonymous" : displayName,
    reactions: { heard: 0, relate: 0, thanks: 0 },
    time: "Just now"
  };

  stories.push(newStory);
  saveStories();

  currentFilter = "All";
  document.querySelectorAll(".filter").forEach(button => {
    button.classList.toggle("active", button.dataset.filter === "All");
  });

  event.target.reset();
  document.getElementById("nameField").style.display = "none";
  renderStories();

  alert("Your story has been added to this browser's demo feed. Thank you for sharing. ♡");
  document.getElementById("stories").scrollIntoView({ behavior: "smooth" });
});

document.querySelectorAll(".filter").forEach(button => {
  button.addEventListener("click", () => {
    currentFilter = button.dataset.filter;
    document.querySelectorAll(".filter").forEach(item =>
      item.classList.toggle("active", item === button)
    );
    renderStories();
  });
});

renderStories();
</script>
</body>
</html>
