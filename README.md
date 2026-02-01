<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>For Maham ❤️</title>

<style>
    body {
        margin: 0;
        height: 100vh;
        background: linear-gradient(135deg, #ff758c, #ff7eb3);
        display: flex;
        justify-content: center;
        align-items: center;
        font-family: 'Comic Sans MS', cursive;
        overflow: hidden;
    }

    .container {
        background: white;
        padding: 40px;
        border-radius: 25px;
        text-align: center;
        box-shadow: 0 15px 40px rgba(0,0,0,0.25);
        position: relative;
    }

    h1 {
        color: #ff4d6d;
    }

    button {
        padding: 12px 30px;
        font-size: 18px;
        border-radius: 30px;
        border: none;
        cursor: pointer;
        margin: 10px;
        transition: 0.3s;
    }

    #yes {
        background: #ff4d6d;
        color: white;
    }

    #no {
        background: #ddd;
        position: absolute;
    }

    .love {
        display: none;
        text-align: center;
    }

    .love img {
        width: 260px;
        border-radius: 20px;
        margin-top: 20px;
    }
</style>
</head>

<body>

<!-- Background Music -->
<audio autoplay loop>
    <source src="https://docs.google.com/uc?export=download&id=1bQ9h5LZ4k2K1wzN8Lz9zGQJ0Z7zZ0x1K">
</audio>

<div class="container" id="questionBox">
    <h1>Maham 💖</h1>
    <h2>Will you be my Valentine? 🌹</h2>

    <button id="yes" onclick="yesClicked()">Yes ❤️</button>
    <button id="no" onmouseover="moveNo()">No 💔</button>
</div>

<div class="container love" id="loveBox">
    <h1>YAYYY 😭💘</h1>
    <p>You just made my heart the happiest, Maham ❤️</p>

    <img src="https://i.imgur.com/0XQ9Z0H.jpg" alt="Cute Love Meme">

    <h3>Happy Valentine’s Day 🥰</h3>
</div>

<script>
    function moveNo() {
        let x = Math.random() * (window.innerWidth - 150);
        let y = Math.random() * (window.innerHeight - 100);

        const noBtn = document.getElementById("no");
        noBtn.style.left = x + "px";
        noBtn.style.top = y + "px";
    }

    function yesClicked() {
        document.getElementById("questionBox").style.display = "none";
        document.getElementById("loveBox").style.display = "block";
    }
</script>

</body>
</html>
