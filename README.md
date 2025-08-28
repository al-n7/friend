# friend
<!DOCTYPE<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>هدية لك 🌹</title>
<style>
  body {
    margin: 0;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(120deg, #ff9a9e, #fad0c4, #fad0c4, #ffdde1);
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    overflow: hidden;
  }
  h1 {
    color: #fff;
    font-size: 3rem;
    text-align: center;
    text-shadow: 2px 2px 10px #ff6f91;
  }
  .heart {
    position: absolute;
    font-size: 2rem;
    animation: float 4s infinite;
  }
  @keyframes float {
    0% { transform: translateY(0) rotate(0deg); opacity: 1; }
    50% { transform: translateY(-300px) rotate(180deg); opacity: 0.6; }
    100% { transform: translateY(0) rotate(360deg); opacity: 0; }
  }
</style>
</head>
<body>
<audio autoplay loop>
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>

<h1>إلى صديقتي� 💖</h1>

<script>
  const colors = ["#ff6f91", "#ff9472", "#ffc75f", "#f9f871"];
  function createHeart() {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.style.left = Math.random() * window.innerWidth + "px";
    heart.style.color = colors[Math.floor(Math.random() * colors.length)];
    heart.textContent = "❤️";
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 4000);
  }
  setInterval(createHeart, 300);
</script>
</body>
</html> document.createElement("div");
    heart.className = "heart";
    heart.style.left = Math.random() * window.innerWidth + "px";
    heart.style.color = colors[Math.floor(Math.random() * colors.length)];
    heart.textContent = "❤️";
    document.body.appendC
