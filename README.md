<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Baby Mom Foodies</title>
<style>
body { font-family: 'Poppins', sans-serif; margin:0; background:#fff; color:#333; }
header { background:#fff; color:#e75480; display:flex; flex-direction:column; align-items:center; padding:15px; position:sticky; top:0; z-index:1000; border-bottom:3px solid #e75480; box-shadow:0 2px 5px rgba(0,0,0,0.05);}
header h1 { font-size:36px; margin:0; font-weight:700; }
header p { font-size:16px; margin:5px 0 0 0; font-weight:500; color:#555; }
.search-bar { display:flex; align-items:center; margin-top:10px; background:#fff0f5; border-radius:30px; padding:5px 10px; border:1px solid #e75480; }
.search-bar input { border:none; outline:none; padding:5px 10px; border-radius:30px; width:200px; }
.search-bar button { background:#e75480; border:none; color:white; cursor:pointer; font-size:16px; padding:5px 15px; border-radius:20px; margin-left:5px;}
.search-bar button:hover { background:#d94b75; }
aside { position:fixed; top:0; left:-280px; width:260px; height:100%; background:#fff0f5; padding:20px; box-shadow:3px 0 8px rgba(0,0,0,0.1); overflow-y:auto; transition:0.3s; z-index:999;}
aside.active { left:0;}
aside h2 { color:#e75480; font-size:20px; margin-top:10px;}
aside a, .age-btn { display:block; width:100%; text-align:left; background:#fff; border:1px solid #f2d7e2; padding:8px 10px; margin:5px 0; border-radius:8px; cursor:pointer; text-decoration:none; color:#333; transition:0.3s;}
aside a:hover, .age-btn:hover { color:#e75480; border-color:#e75480; }
.panel { display:none; padding-left:10px; margin-bottom:10px; background:#ffe6f0; border-radius:8px; }
.menu-toggle { position:fixed; top:20px; left:15px; font-size:26px; cursor:pointer; background:none; border:none; color:#e75480; z-index:1001; }
main { padding:20px; margin-left:0; transition:0.3s;}
aside.active + main { margin-left:260px;}
.recipe { background:#fff; border:1px solid #f0f0f0; border-radius:12px; padding:15px; margin-bottom:15px;}
.recipe h3 { color:#e75480; margin-top:0; }
.right-bottom { background:#fff0f5; padding:20px; border-radius:12px; margin-top:20px;}
.right-bottom h3, .right-bottom h4 { color:#e75480; }
.subscribe-btn { background:#ff0000; color:white; border:none; padding:10px 25px; font-size:16px; border-radius:25px; cursor:pointer; margin-top:10px;}
.subscribe-btn:hover { background:#cc0000;}
.follow-links a { display:inline-block; margin-right:10px; text-decoration:none; font-weight:bold; vertical-align:middle; padding:5px 10px; border-radius:5px; color:white;}
.follow-links a img { width:20px; height:20px; vertical-align:middle; margin-right:5px;}
.follow-links .facebook { background-color:#1877F2; }
.follow-links .youtube { background-color:#FF0000; }
.follow-links .instagram { background: radial-gradient(circle at 30% 107%, #fdf497 0%, #fd5949 45%, #d6249f 60%, #285AEB 90%);}
.follow-links .tiktok { background-color:#010101;}
footer { background:#e75480; color:white; text-align:center; padding:20px; margin-top:20px; }
@media(max-width:768px){ header h1{font-size:28px;} header p{font-size:14px;} .search-bar input{width:120px;} .follow-links a img{width:18px;height:18px;}}
</style>
</head>
<body>

<button class="menu-toggle" onclick="toggleMenu()">☰</button>

<aside id="sidebar">
  <h2>Menu</h2>
  <a href="#">Home</a>
  <a href="#">শিশু স্বাস্থ্য টিপস</a>
  <a href="#">গর্ভকালীন খাবার প্ল্যান</a>
  <a href="#">গর্ভকালীন টিপস</a>
  <a href="#">প্যারেন্টিং সম্পর্কে</a>
  <a href="#">আমাদের সম্পর্কে</a>

  <h2>বাচ্চাদের বয়স অনুযায়ী</h2>
  <button class="age-btn" onclick="togglePanel(this)">৬ মাস থেকে ১২ মাস</button>
  <div class="panel">
    <h4>রুটিন</h4>
    <ul>
      <li>সকাল: ওটস ও দুধ</li>
      <li>দুপুর: সবজি পিউরি</li>
      <li>বিকেল: ফলের পিউরি</li>
      <li>রাত: দুধ/মিল্ক ফর্মুলা</li>
    </ul>
    <h4>রেসিপি</h4>
    <ul>
      <li>গাজর সাবুদানা</li>
      <li>কুমড়োর পিউরি</li>
      <li>আপেলের পিউরি</li>
    </ul>
  </div>

  <button class="age-btn" onclick="togglePanel(this)">১ বছর থেকে ২ বছর</button>
  <div class="panel">
    <h4>রুটিন</h4>
    <ul>
      <li>সকাল: ওটস/ডিম</li>
      <li>দুপুর: ভাত + ডাল</li>
      <li>বিকেল: ফল/দুধ</li>
      <li>রাত: সবজি স্যুপ</li>
    </ul>
    <h4>রেসিপি</h4>
    <ul>
      <li>ডাল ভাত</li>
      <li>সবজি কুচি</li>
      <li>ফল কেক</li>
    </ul>
  </div>

  <button class="age-btn" onclick="togglePanel(this)">২ বছর থেকে ৫ বছর</button>
  <div class="panel">
    <h4>রুটিন</h4>
    <ul>
      <li>সকাল: দুধ + রুটি/ডিম</li>
      <li>দুপুর: ভাত + মাংস/সবজি</li>
      <li>বিকেল: ফল বা দই</li>
      <li>রাত: সবজি বা চিকেন স্যুপ</li>
    </ul>
    <h4>রেসিপি</h4>
    <ul>
      <li>চিকেন পিউরি</li>
      <li>সবজি স্যুপ</li>
      <li>ফল সালাদ</li>
    </ul>
  </div>
</aside>

<header>
  <h1>Baby Mom Foodies</h1>
  <p>মা ও শিশুর খাবার ও স্বাস্থ্য বিষয়ক ব্লগ</p>
  <div class="search-bar">
    <input type="text" placeholder="Search recipes or tips...">
    <button>🔍</button>
  </div>
</header>

<main id="main-content">
  <div class="recipe">
    <h3>স্বাগত!</h3>
    <p>Sidebar থেকে বয়স নির্বাচন করুন এবং রেসিপি দেখুন।</p>
  </div>
</main>

<div class="right-bottom">
  <h3>About Us</h3>
  <p>আমরা “Baby Mom Foodies” পরিবারের পক্ষ থেকে মা ও শিশুর জন্য স্বাস্থ্যকর রেসিপি ও টিপস শেয়ার করি।</p>
  <h4>Subscribe</h4>
  <button class="subscribe-btn">Subscribe 💌</button>
  <h4>Follow Us</h4>
  <div class="follow-links">
    <a class="facebook" href="#"><img src="https://cdn.jsdelivr.net/gh/simple-icons/simple-icons/icons/facebook.svg" alt="Facebook">Facebook</a>
    <a class="youtube" href="#"><img src="https://cdn.jsdelivr.net/gh/simple-icons/simple-icons/icons/youtube.svg" alt="YouTube">YouTube</a>
    <a class="instagram" href="#"><img src="https://cdn.jsdelivr.net/gh/simple-icons/simple-icons/icons/instagram.svg" alt="Instagram">Instagram</a>
    <a class="tiktok" href="#"><img src="https://cdn.jsdelivr.net/gh/simple-icons/simple-icons/icons/tiktok.svg" alt="TikTok">TikTok</a>
  </div>
</div>

<footer>
  <p>⚠️ এখানে দেওয়া সকল টিপস ও রেসিপি শুধুমাত্র তথ্যের উদ্দেশ্যে। <br>যদি শিশুর বা মায়ের স্বাস্থ্যের অতিরিক্ত সমস্যা হয়, অবশ্যই চিকিৎসকের পরামর্শ নিন।</p>
  <p>© 2025 <strong>Baby Mom Foodies</strong> | Developed by <strong>Afroza</strong></p>
</footer>

<script>
function toggleMenu(){ document.getElementById("sidebar").classList.toggle("active"); }
function togglePanel(btn){
  var panel = btn.nextElementSibling;
  panel.style.display = (panel.style.display === "block") ? "none" : "block";
}
</script>
</body>
</html>
