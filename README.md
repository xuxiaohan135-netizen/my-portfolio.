# my-portfolio.
<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>作品集</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<!-- HERO -->
<section class="hero">
  <h1 class="fade">你的名字</h1>
  <p class="fade">视觉设计 / 视频创作</p>
  <button onclick="scrollToWorks()">查看作品</button>
</section>

<!-- WORKS -->
<section id="works">

  <div class="panel fade">
    <img src="images/1.jpg">
  </div>

  <div class="panel fade">
    <img src="images/2.jpg">
  </div>

  <div class="panel fade">
    <img src="images/3.jpg">
  </div>

</section>

<!-- VIDEO -->
<section class="video-section fade">
  <h2>视频作品</h2>

  <video controls src="videos/demo.mp4"></video>
</section>

<!-- ABOUT -->
<section class="about fade">
  <h2>关于我</h2>
  <p>视觉设计 / 视频剪辑 / 品牌视觉表达</p>
</section>

<script src="script.js"></script>
</body>
</html>
body {
  margin: 0;
  font-family: sans-serif;
  background: #0a0a0a;
  color: white;
}

/* HERO */
.hero {
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

/* 作品区 */
#works {
  padding: 80px 0;
}

.panel {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.panel img {
  width: 60%;
  border-radius: 20px;
  transition: 0.5s;
}

.panel img:hover {
  transform: scale(1.03);
  box-shadow: 0 0 40px rgba(255,255,255,0.1);
}

/* 视频 */
.video-section {
  padding: 100px;
  text-align: center;
}

video {
  width: 70%;
  border-radius: 15px;
}

/* 动画 */
.fade {
  opacity: 0;
  transform: translateY(40px);
  transition: 1s ease;
}

.fade.show {
  opacity: 1;
  transform: translateY(0);
}
const items = document.querySelectorAll('.fade');

const observer = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.classList.add('show');
    }
  });
});

items.forEach(i => observer.observe(i));

function scrollToWorks() {
  document.getElementById("works").scrollIntoView({ behavior: "smooth" });
}
