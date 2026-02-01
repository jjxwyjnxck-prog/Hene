# Hene
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>For Harman ❤️</title>

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #ff758c, #ff7eb3);
  height: 100vh;
  overflow: hidden;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
}

/* Floating hearts */
.heart {
  position: absolute;
  color: rgba(255,255,255,0.7);
  font-size: 20px;
  animation: float 6s infinite ease-in;
}
@keyframes float {
  0% { transform: translateY(100vh) scale(0.6); opacity: 0; }
  20% { opacity: 1; }
  100% { transform: translateY(-10vh) scale(1.2); opacity: 0; }
}

/* Card */
.card {
  background: rgba(255,255,255,0.18);
  padding: 35px;
  border-radius: 22px;
  text-align: center;
  max-width: 420px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.25);
  animation: fadeIn 1.5s ease;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

h1 {
  font-size: 2.3em;
  margin-bottom: 10px;
}
p {
  font-size: 1.1em;
  line-height: 1.6;
}
button {
  margin-top: 20px;
  background: #ff4b5c;
  border: none;
  padding: 14px 26px;
  border-radius: 30px;
  font-size: 1.1em;
  color: white;
  cursor: pointer;
  animation: pulse 1.8s infinite;
}
@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.08); }
  100% { transform: scale(1); }
}
</style>
</head>

<body>

<div class="card" id="card">
  <h1>Hey Harman ❤️</h1>
  <p>
    Somehow, you became my favorite part of every day.<br>
    Every smile, every moment — it all feels better with you.
  </p>
  <h2>Will you be my Valentine? 💌</h2>
  <button onclick="yes()">YES 💖</button>
</div>

<script>
function yes() {
  document.getElementById("card").innerHTML = `
    <h1>YAY HARMAN 💕</h1>
    <p>
      I knew it 😌<br><br>
      Thank you for being you.<br>
      You make my world softer, warmer, and happier.
    </p>
    <h2>Happy Valentine’s Day ❤️</h2>
  `;
}

/* Create floating hearts */
setInterval(() => {
  const heart = document.createElement("div");
  heart.className = "heart";
  heart.innerHTML = "❤️";
  heart.style.left = Math.random() * 100 + "vw";
  heart.style.fontSize = (Math.random() * 20 + 10) + "px";
  document.body.appendChild(heart);
  setTimeout(() => heart.remove(), 6000);
}, 400);
</script>

</body>
</html>
