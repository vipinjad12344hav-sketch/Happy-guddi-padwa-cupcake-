# Happy-guddi-padwa-cupcake-💗🤚
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Gudi Padwa 💛</title>
<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(to right, #ffecd2, #fcb69f);
    text-align: center;
    color: #333;
}

.container {
    padding: 40px;
}

h1 {
    font-size: 40px;
    color: #b22222;
    animation: glow 2s infinite alternate;
}

@keyframes glow {
    from { text-shadow: 0 0 10px #ff9a9e; }
    to { text-shadow: 0 0 20px #ff3d68; }
}

.heart {
    font-size: 30px;
    animation: beat 1s infinite;
}

@keyframes beat {
    0%,100% { transform: scale(1); }
    50% { transform: scale(1.2); }
}

.card {
    background: white;
    margin: 30px auto;
    padding: 20px;
    border-radius: 20px;
    width: 80%;
    box-shadow: 0 5px 15px rgba(0,0,0,0.2);
}

button {
    padding: 12px 20px;
    font-size: 16px;
    border: none;
    border-radius: 25px;
    background: #ff4d6d;
    color: white;
    cursor: pointer;
}

button:hover {
    background: #e63950;
}

.hidden {
    display: none;
    margin-top: 20px;
    font-size: 18px;
    color: #444;
}
</style>
</head>

<body>

<div class="container">
    <h1>🌸 Happy Gudi Padwa, My Love 🌸</h1>
    <p class="heart">❤️</p>

    <div class="card">
        <h2>Our First Gudi Padwa Together 💫</h2>
        <p>
            This is our first Gudi Padwa together, and it already feels so special because of YOU.
        </p>
    </div>

    <div class="card">
        <h2>For You 💛</h2>
        <p>
            Tu majhya ayushyatil saglyat sundar gosht ahes ❤️  
            Tujhya sobat pratyek divas festival sarkha vatato 💫  
            Majhya hrudayat tujhya sathi khup prem aahe... ani te kadhi kami honar nahi 💛  
        </p>
    </div>

    <button onclick="showMessage()">Click for Surprise 🎁</button>

    <div id="msg" class="hidden">
        <p>
            Happy Gudi Padwa, meri jaan 💕  
            I promise ki har Gudi Padwa aaplyasobat celebrate karaycha ❤️  
            Tu ahes mhanun mi complete aahe 💫  
        </p>
    </div>
</div>

<script>
function showMessage() {
    document.getElementById("msg").style.display = "block";
}
</script>

</body>
</html>
