# Love--<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>For My Cutie ❤️</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;600;700&family=Pacifico&display=swap" rel="stylesheet">

<link rel="stylesheet" href="style.css">
</head>

<body>

<div id="loading">

<div class="loader">

<h1>💗</h1>

<h2>Loading Memories...</h2>

<p>Made with lots of love ❤️</p>

</div>

</div>

<audio id="music" loop>
<source src="music.mp3">
</audio>

<button id="musicBtn">🎵</button>

<div class="hearts"></div>

<div class="container">

<section class="hero">

<div class="left">

<h1>Hey Cutiee 🌸</h1>

<p>

I made something only for you...

Not because today is special,

but because YOU are.

</p>

<button id="startBtn">

Open Our Story ❤️

</button>

</div>

<div class="right">

<img src="images/current.jpg" class="mainPhoto">

</div>

</section>

<section class="book hidden" id="book">

<div class="page">

<h2>👶 Once Upon A Time...</h2>

<img src="images/child1.jpg">

<p>

There was the cutest little girl...

</p>

</div>

<div class="page">

<h2>🧸 Growing Up</h2>

<img src="images/child2.jpg">

<p>

She became even more adorable...

</p>

</div>

<div class="page">

<h2>🌸 Beautiful Smile</h2>

<img src="images/child3.jpg">

<p>

Your smile always makes everything brighter.

</p>

</div>

<div class="page">

<h2>🌷 Childhood Memories</h2>

<img src="images/child4.jpg">

<p>

Every picture tells a beautiful story.

</p>

</div>

<div class="page">

<h2>🌈 Little Princess</h2>

<img src="images/child5.jpg">

<p>

You were precious then...

and you're precious now.

</p>

</div>

<div class="page">

<h2>✨ Then ➜ Now</h2>

<div class="compare">

<img src="images/child6.jpg">

<span>❤️</span>

<img src="images/current.jpg">

</div>

</div>

<div class="page">

<h2>💌 A Letter</h2>

<div class="letter">

Dear Cutie,

<br><br>

Looking at these memories makes me smile.

The little girl in these photos grew into

someone who brightens my life every day.

Thank you for existing.

Thank you for being YOU.

❤️

</div>

</div>

<div class="page">

<h2>🌸 Reasons I Like You</h2>

<div class="cards">

<div class="card">

😊

<p>Your Smile</p>

</div>

<div class="card">

🩷

<p>Your Kindness</p>

</div>

<div class="card">

🌼

<p>Your Cuteness</p>

</div>

<div class="card">

🐻

<p>Everything About You</p>

</div>

</div>

</div>

<div class="page">

<h2>🎁 One Last Thing...</h2>

<div id="gift">

🎁

</div>

<p>

Tap the gift ❤️

</p>

</div>

<div class="page final">

<h1>

I Love You ❤️

</h1>

<p>

From childhood...

to today...

and hopefully forever.

</p>

<h2>

∞

</h2>

</div>

</section>

</div>

<script src="script.js"></script>

</body>

</html>
/* ---------- GOOGLE FONTS ---------- */
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

html{
    scroll-behavior:smooth;
}

body{
    font-family:'Quicksand',sans-serif;
    background:linear-gradient(135deg,#ffd6e8,#ffe9f5,#fff5fb);
    overflow-x:hidden;
    color:#5f3b52;
}

/* ---------- LOADING ---------- */

#loading{
    position:fixed;
    inset:0;
    background:#ffd4e8;
    display:flex;
    justify-content:center;
    align-items:center;
    z-index:999;
}

.loader{
    text-align:center;
}

.loader h1{
    font-size:70px;
    animation:float 2s infinite;
}

.loader h2{
    margin-top:15px;
    color:#ff5e9f;
}

.loader p{
    margin-top:10px;
    color:#777;
}

/* ---------- MUSIC ---------- */

#musicBtn{
    position:fixed;
    right:20px;
    top:20px;
    width:55px;
    height:55px;
    border:none;
    border-radius:50%;
    background:#ff6ca9;
    color:white;
    font-size:24px;
    cursor:pointer;
    z-index:100;
    box-shadow:0 8px 20px rgba(0,0,0,.15);
}

/* ---------- HERO ---------- */

.hero{
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    gap:70px;
    padding:60px;
}

.left{
    width:420px;
}

.left h1{
    font-size:60px;
    color:#ff4d96;
    font-family:'Pacifico',cursive;
}

.left p{
    margin-top:25px;
    font-size:22px;
    line-height:1.8;
}

.left button{
    margin-top:35px;
    padding:18px 40px;
    border:none;
    border-radius:40px;
    background:#ff5f9f;
    color:white;
    cursor:pointer;
    font-size:20px;
    transition:.3s;
}

.left button:hover{
    transform:scale(1.08);
}

.mainPhoto{
    width:320px;
    height:420px;
    object-fit:cover;
    border-radius:35px;
    border:8px solid white;
    box-shadow:0 20px 50px rgba(255,94,159,.25);
}

/* ---------- BOOK ---------- */

.book{
    width:92%;
    margin:auto;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(330px,1fr));
    gap:40px;
    padding:80px 30px;
}

.page{
    background:white;
    border-radius:30px;
    padding:30px;
    box-shadow:0 12px 40px rgba(255,130,180,.18);
    transition:.4s;
}

.page:hover{
    transform:translateY(-10px);
}

.page h2{
    color:#ff4f95;
    text-align:center;
    margin-bottom:20px;
}

.page img{
    width:100%;
    border-radius:20px;
    height:360px;
    object-fit:cover;
    margin-bottom:20px;
}

.page p{
    text-align:center;
    font-size:18px;
    line-height:1.8;
}

.compare{
    display:flex;
    justify-content:center;
    align-items:center;
    gap:15px;
}

.compare img{
    width:140px;
    height:200px;
}

.compare span{
    font-size:35px;
}

/* ---------- LETTER ---------- */

.letter{
    background:#fff5fb;
    border-radius:20px;
    padding:25px;
    line-height:2;
    font-size:18px;
    box-shadow:0 5px 20px rgba(255,140,180,.15);
}

/* ---------- CARDS ---------- */

.cards{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:20px;
}

.card{
    background:#ffe4f1;
    border-radius:25px;
    padding:25px;
    text-align:center;
    font-size:42px;
    transition:.35s;
}

.card:hover{
    transform:scale(1.08);
}

.card p{
    margin-top:12px;
    font-size:17px;
}

/* ---------- GIFT ---------- */

#gift{
    width:130px;
    height:130px;
    margin:30px auto;
    background:#ff5e9f;
    color:white;
    display:flex;
    justify-content:center;
    align-items:center;
    border-radius:30px;
    font-size:70px;
    cursor:pointer;
    transition:.3s;
}

#gift:hover{
    transform:rotate(-10deg) scale(1.08);
}

/* ---------- FINAL ---------- */

.final{
    text-align:center;
}

.final h1{
    font-size:48px;
    color:#ff3e8d;
}

.final h2{
    margin-top:20px;
    font-size:60px;
}

/* ---------- HEARTS ---------- */

.hearts{
    position:fixed;
    inset:0;
    overflow:hidden;
    pointer-events:none;
}

.hearts span{
    position:absolute;
    color:#ff6ca9;
    animation:rise linear forwards;
}

/* ---------- ANIMATIONS ---------- */

@keyframes rise{

0%{
transform:translateY(100vh);
opacity:1;
}

100%{
transform:translateY(-120vh);
opacity:0;
}

}

@keyframes float{

0%,100%{
transform:translateY(0);
}

50%{
transform:translateY(-15px);
}

}

/* ---------- RESPONSIVE ---------- */

@media(max-width:900px){

.hero{
flex-direction:column;
padding:40px 20px;
text-align:center;
}

.left{
width:100%;
}

.left h1{
font-size:44px;
}

.left p{
font-size:18px;
}

.mainPhoto{
width:260px;
height:340px;
}

.book{
grid-template-columns:1fr;
padding:40px 15px;
}

.compare{
flex-direction:column;
}

.compare img{
width:200px;
height:250px;
}

}
// Loading Screen
window.addEventListener("load", () => {
    setTimeout(() => {
        document.getElementById("loading").style.opacity = "0";

        setTimeout(() => {
            document.getElementById("loading").style.display = "none";
        }, 700);

    }, 1800);
});


// Music

const music = document.getElementById("music");
const musicBtn = document.getElementById("musicBtn");

let playing = false;

musicBtn.onclick = () => {

    if (!playing) {

        music.play();

        musicBtn.innerHTML = "⏸";

        playing = true;

    } else {

        music.pause();

        musicBtn.innerHTML = "🎵";

        playing = false;

    }

};


// Open Story

document.getElementById("startBtn").onclick = () => {

    document.getElementById("book").scrollIntoView({

        behavior: "smooth"

    });

};


// Floating Hearts

const hearts = document.querySelector(".hearts");

function createHeart() {

    let heart = document.createElement("span");

    heart.innerHTML = ["💖","💕","💗","💘","🌸","🩷"][Math.floor(Math.random()*6)];

    heart.style.left = Math.random()*100 + "%";

    heart.style.fontSize = (18 + Math.random()*25) + "px";

    heart.style.animationDuration = (5 + Math.random()*4) + "s";

    hearts.appendChild(heart);

    setTimeout(()=>{

        heart.remove();

    },9000);

}

setInterval(createHeart,350);


// Gift Surprise

const gift = document.getElementById("gift");

gift.onclick = () => {

    gift.innerHTML = "💝";

    gift.style.transform = "scale(1.25) rotate(15deg)";

    setTimeout(()=>{

        alert("❤️ Surprise!\n\nThank you for being the most beautiful part of my life.\n\nI love you forever. 🌸");

    },500);

};


// Fade Pages

const observer = new IntersectionObserver(entries=>{

entries.forEach(entry=>{

if(entry.isIntersecting){

entry.target.style.opacity="1";

entry.target.style.transform="translateY(0px)";

}

});

});

document.querySelectorAll(".page").forEach(page=>{

page.style.opacity="0";

page.style.transform="translateY(80px)";

page.style.transition=".8s";

observer.observe(page);

});


// Sparkles

setInterval(()=>{

const sparkle=document.createElement("div");

sparkle.innerHTML="✨";

sparkle.style.position="fixed";

sparkle.style.left=Math.random()*100+"vw";

sparkle.style.top=Math.random()*100+"vh";

sparkle.style.fontSize="18px";

sparkle.style.pointerEvents="none";

sparkle.style.opacity=".9";

sparkle.style.transition="2s";

document.body.appendChild(sparkle);

setTimeout(()=>{

sparkle.style.opacity="0";

sparkle.style.transform="translateY(-40px)";

},100);

setTimeout(()=>{

sparkle.remove();

},2200);

},1200);


// Cute Welcome Popup

setTimeout(()=>{

alert("🌸 Welcome Cutie ❤️\n\nI made this little website just for you.\nEvery photo here reminds me how lucky I am.");

},2600);

