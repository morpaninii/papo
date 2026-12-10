# papoi
papoi

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Um convite para Isabelly ❤️</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #ffd6e7, #e8d5ff, #ffc9dc);
    overflow: hidden;
    padding: 20px;
}

.card {
    background: rgba(255,255,255,0.9);
    max-width: 440px;
    width: 100%;
    padding: 40px 28px;
    border-radius: 28px;
    text-align: center;
    box-shadow: 0 15px 45px rgba(180,90,140,0.2);
    position: relative;
    z-index: 2;
}

.heart {
    font-size: 55px;
    animation: pulse 1.4s infinite;
}

h1 {
    color: #d94f88;
    margin: 18px 0;
    font-size: 30px;
}

p {
    color: #75566c;
    line-height: 1.7;
    margin-bottom: 18px;
    font-size: 16px;
}

.phrase {
    background: #fff0f6;
    padding: 18px;
    border-radius: 18px;
    color: #bd467b;
    font-weight: 600;
    margin: 22px 0;
}

h2 {
    color: #d94f88;
    font-size: 21px;
    margin: 20px 0;
}

button {
    border: none;
    padding: 14px 22px;
    border-radius: 30px;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
    margin: 7px;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.06);
}

.yes {
    background: #ed75a8;
    color: white;
}

.more {
    background: #f2e3f7;
    color: #a14e91;
}

#response {
    color: #d94f88;
    font-weight: bold;
    margin-top: 20px;
    min-height: 45px;
}

.floating {
    position: absolute;
    bottom: -30px;
    animation: float 8s linear infinite;
    opacity: 0.7;
    z-index: 1;
}

@keyframes pulse {
    50% { transform: scale(1.15); }
}

@keyframes float {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}
</style>
</head>

<body>

<div class="card">
    <div class="heart">💗</div>

    <h1>Oi, Isabelly!</h1>

    <p>
        Eu tenho uma coisa para te falar...
        E prometo que dessa vez não vou enrolar tanto. ❤️
    </p>

    <div class="phrase">
        "É mais fácil tirar a cor de um suco de tomate
        do que conversar com você, e é mais difícil ainda
        conseguir sair com você..."
    </div>

    <p>
        Eu criei esse site pra ver se consigo te conquistar
        de algum jeito... (mas, se eu conseguir pelo menos
        chamar sua atenção, já tá ótimo KKKKK) ❤️
    </p>

    <h2>Plmds, aceita sair cmg 🥹</h2>

    <button class="yes" onclick="accept()">
        SIM ❤️
    </button>

    <button class="more" onclick="moreInfo()">
        Quero saber mais 👀
    </button>

    <div id="response"></div>
</div>

<script>
function accept() {
    document.getElementById("response").innerHTML =
    "AAAAAA! ❤️ Agora só falta escolher o dia! 🥰";
}

function moreInfo() {
    document.getElementById("response").innerHTML =
    "Prometo que sou mais legal pessoalmente KKKKK 💗";
}

function createHeart() {
    const heart = document.createElement("div");
    heart.className = "floating";
    heart.innerHTML = Math.random() > 0.5 ? "❤️" : "💗";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (15 + Math.random() * 20) + "px";
    heart.style.animationDuration = (5 + Math.random() * 5) + "s";

    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 10000);
}

setInterval(createHeart, 500);
</script>

</body>
</html>
