# surprise-for u
open it 


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Little Surprise For You 💗</title>
<style>
*{box-sizing:border-box}
body{
 margin:0; min-height:100vh;
 font-family:Georgia,serif;
 background:linear-gradient(135deg,#ffe0ec,#f9c5d5,#fce4ec);
 color:#8b3155;text-align:center;
 overflow-x:hidden;
}
main{padding:45px 18px;max-width:650px;margin:auto}
h1{font-size:clamp(30px,8vw,45px)}
p{font-size:18px;line-height:1.7}
.card{
 background:#ffffffc9;padding:28px 20px;
 border-radius:25px;margin:22px auto;
 box-shadow:0 8px 30px #bd648544;
}
button{
 border:0;border-radius:30px;padding:14px 24px;
 background:#e85d91;color:white;font-size:16px;
 cursor:pointer;margin:10px;
 box-shadow:0 5px 15px #d76b9b66;
}
button:active{transform:scale(.97)}
#letter{display:none;white-space:pre-line}
.gift{font-size:85px;cursor:pointer;animation:bounce 1.5s infinite}
@keyframes bounce{50%{transform:translateY(-12px)}}
.heart{
 position:fixed;bottom:-30px;pointer-events:none;
 animation:float 7s linear forwards;opacity:.7
}
@keyframes float{
 to{transform:translateY(-110vh) rotate(360deg);opacity:0}
}
footer{padding:25px;font-size:14px}
</style>
</head>
<body>
<main>
 <h1>Hey Baby! 💗</h1>
 <p>I made something special just for you...</p>

 <section class="card">
  <h2>A Little Gift For You 🎀</h2>
  <div class="gift" onclick="openGift()">🎁</div>
  <p id="giftText">Tap the gift to open your surprise!</p>
 </section>

 <section class="card">
  <h2>Our Little Friendship 🌷</h2>
  <p>2–3 years of memories, laughter, silly talks and beautiful moments.</p>
  <p>Some people make ordinary days feel special. 💕</p>
 </section>

 <section class="card">
  <h2>A Letter For You 💌</h2>
  <button onclick="showLetter()">Open Your Letter</button>
  <p id="letter">Dear Anjali,

You are one of those special people who make life a little brighter.

Thank you for every laugh, every conversation and every little memory.

No matter how busy life gets, I hope our friendship always stays this beautiful.

Keep smiling, keep shining and always be happy!

With lots of friendship and best wishes babu💗

Your friend ❤️</p> samjh jaoo 

 </section>

 <footer>Made with lots of love & friendship 💗</footer>
</main>

<script>
function openGift(){
 document.getElementById("giftText").innerText=
 "Surprise! 🎉 You are truly a special person. Never stop smiling! 💗";
}
function showLetter(){
 document.getElementById("letter").style.display="block";
}
function makeHeart(){
 const h=document.createElement("div");
 h.className="heart";
 h.innerText=["💗","💕","🌸","💖""😘," ][Math.floor(Math.random()*4)];
 h.style.left=Math.random()*100+"vw";
 h.style.fontSize=(18+Math.random()*20)+"px";
 document.body.appendChild(h);
 setTimeout(()=>h.remove(),7000);
}
setInterval(makeHeart,700);
</script>
</body>
</html>
