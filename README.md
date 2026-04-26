<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gozzy Earn Hub</title>
<style>
body{font-family:Arial;margin:0;background:#0f172a;color:#e2e8f0}
header{background:#020617;padding:20px;text-align:center}
header h1{margin:0;color:#38bdf8}
nav{background:#020617;padding:10px;text-align:center}
nav a{color:#e2e8f0;margin:0 10px;text-decoration:none;font-weight:bold;cursor:pointer}
.container{padding:20px;max-width:900px;margin:auto}
.card{background:#1e293b;padding:20px;border-radius:12px;margin-bottom:20px}
.btn{display:inline-block;padding:10px 15px;background:#38bdf8;color:#000;text-decoration:none;border-radius:8px;margin-top:10px;cursor:pointer}
.ad{background:#020617;padding:15px;text-align:center;border:1px dashed #38bdf8;margin:20px 0}
footer{text-align:center;padding:15px;background:#020617;margin-top:20px}
.hidden{display:none}
input{padding:10px;width:100%;margin-top:10px;border-radius:6px;border:none}
</style>
</head>
<body>

<header>
<h1>💸 Gozzy Earn Hub</h1>
<p>Make money online in 2026 🚀</p>
</header>

<nav>
<a onclick="showPage('home')">Home</a>
<a onclick="showPage('blog')">Blog</a>
<a onclick="showPage('start')">Start Here</a>
<a onclick="showPage('contact')">Contact</a>
</nav>

<div class="container">

<!-- HOME -->
<div id="home">
<div class="card">
<h2>🔥 Welcome</h2>
<p>This site shows you legit ways to earn online even as a beginner in Nigeria.</p>
</div>

<div class="ad">🚀 Put Adsterra Code Here</div>

<div class="card">
<h2>💰 Latest Post</h2>
<p>7 Legit Websites That Pay You Daily</p>
<button class="btn" onclick="showPage('post1')">Read</button>
</div>
</div>

<!-- BLOG -->
<div id="blog" class="hidden">
<div class="card">
<h2>💰 7 Legit Websites That Pay You Daily</h2>
<button class="btn" onclick="showPage('post1')">Read</button>
</div>

<div class="card">
<h2>📱 Telegram Bots That Pay</h2>
<button class="btn" onclick="showPage('post2')">Read</button>
</div>
</div>

<!-- START HERE -->
<div id="start" class="hidden">
<div class="card">
<h2>🚀 Start Here</h2>
<p>Step 1: Create a blog<br>Step 2: Add content<br>Step 3: Add ads & affiliate links</p>
</div>
</div>

<!-- CONTACT -->
<div id="contact" class="hidden">
<div class="card">
<h2>📩 Contact Me</h2>
<input placeholder="Your email">
<input placeholder="Your message">
<button class="btn">Send</button>
</div>
</div>

<!-- POST 1 -->
<div id="post1" class="hidden">
<div class="card">
<h2>💰 7 Legit Websites That Pay You Daily</h2>
<p>1. Fiverr - Freelance work<br>2. Upwork - Remote jobs<br>3. SproutGigs - Small tasks<br><br>Add your affiliate links here 💸</p>
<div class="ad">💵 Insert affiliate link here</div>
</div>
</div>

<!-- POST 2 -->
<div id="post2" class="hidden">
<div class="card">
<h2>📱 Telegram Bots That Pay</h2>
<p>These bots help you earn by doing simple tasks. Promote your referral links to earn more.</p>
<div class="ad">📲 Put Telegram link here</div>
</div>
</div>

</div>

<footer>
<p>© 2026 Gozzy Earn Hub</p>
</footer>

<script>
function showPage(page){
let pages=['home','blog','start','contact','post1','post2'];
pages.forEach(p=>document.getElementById(p).classList.add('hidden'));
document.getElementById(page).classList.remove('hidden');
window.scrollTo(0,0);
}
</script>

</body>
</html>
