Sourse code 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cute Couple 💖</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;600&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Poppins', sans-serif;
}

body {
  height: 100vh;
  background: linear-gradient(135deg, #ff9a9e, #fad0c4);
  display: flex;
  justify-content: center;
  align-items: center;
}

/* Card Design */
.container {
  background: rgba(255,255,255,0.2);
  backdrop-filter: blur(10px);
  padding: 40px;
  border-radius: 20px;
  text-align: center;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
  animation: fadeIn 1.5s ease;
}

/* Image */
.container img {
  width: 150px;
  border-radius: 50%;
  margin-bottom: 20px;
  animation: float 3s infinite ease-in-out;
}

/* Text */
h1 {
  font-size: 28px;
  color: #fff;
}

p {
  color: #fff;
  margin: 10px 0 20px;
}

/* Button */
button {
  padding: 10px 20px;
  border: none;
  border-radius: 25px;
  background: #ff4b5c;
  color: white;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  background: #ff1e3c;
  transform: scale(1.1);
}

/* Animations */
@keyframes fadeIn {
  from {opacity: 0; transform: translateY(20px);}
  to {opacity: 1; transform: translateY(0);}
}

@keyframes float {
  0%, 100% {transform: translateY(0);}
  50% {transform: translateY(-10px);}
}
</style>

</head>
<body>

<div class="container">
  <img src="https://i.imgur.com/6VBx3io.png" alt="couple">
  
  <h1>Our Love Story 💕</h1>
  <p>Every moment with you is special ❤️</p>
  
  <button onclick="showMessage()">Click Me 💌</button>
</div>

<script>
function showMessage() {
  alert("You are my forever ❤️🥰");
}
</script>

</body>
</html>
