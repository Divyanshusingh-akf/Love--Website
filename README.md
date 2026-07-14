# Love--<!DOCTYPE <!-- Envelope Popup -->
<div id="envelopeContainer">

<div id="envelope">

<div class="front"></div>

<div class="letter">

<h2>💌 Dear Cutie</h2>

<p>

Every picture here reminds me
how lucky I am.

You were the cutest little girl,
and today you've become
the most beautiful person
I've ever known.

Thank you for making my life
brighter every day.

I Love You ❤️

</p>

<button onclick="closeEnvelope()">

Close

</button>

</div>

</div>

</div>



<!-- Confetti -->

<div id="confetti"></div>
/* ========================= */
/* Envelope */
/* ========================= */

#envelopeContainer{

position:fixed;

top:0;
left:0;

width:100%;
height:100%;

background:rgba(255,192,220,.6);

backdrop-filter:blur(8px);

display:none;

justify-content:center;

align-items:center;

z-index:9999;

}

#envelope{

width:340px;

height:230px;

background:#ff9fc8;

border-radius:20px;

position:relative;

cursor:pointer;

transition:.6s;

box-shadow:0 15px 40px rgba(0,0,0,.2);

}

.front{

position:absolute;

bottom:0;

width:100%;

height:100%;

clip-path:polygon(0 0,50% 55%,100% 0,100% 100%,0 100%);

background:#ff7eb6;

}

.letter{

position:absolute;

left:20px;

right:20px;

top:20px;

background:white;

padding:20px;

border-radius:15px;

transform:translateY(120px);

transition:.8s;

opacity:0;

text-align:center;

}

#envelope:hover .letter{

transform:translateY(-40px);

opacity:1;

}

.letter h2{

color:#ff4d96;

margin-bottom:15px;

}

.letter p{

line-height:1.8;

font-size:16px;

}

.letter button{

margin-top:15px;

padding:10px 20px;

border:none;

border-radius:30px;

background:#ff5f9f;

color:white;

cursor:pointer;

}


/* ========================= */
/* Confetti */
/* ========================= */

.confetti{

position:fixed;

width:12px;

height:12px;

border-radius:50%;

animation:fall 4s linear forwards;

}

@keyframes fall{

0%{

transform:translateY(-100px);

}

100%{

transform:translateY(110vh);

}

}
// Envelope

gift.onclick=()=>{

document.getElementById("envelopeContainer").style.display="flex";

createConfetti();

}


function closeEnvelope(){

document.getElementById("envelopeContainer").style.display="none";

}



// Confetti

function createConfetti(){

for(let i=0;i<150;i++){

let c=document.createElement("div");

c.className="confetti";

c.style.left=Math.random()*100+"vw";

c.style.background=

["#ff5f9f","#ff9ac9","#ffd6e8","#ffffff","#ffe6f3"][Math.floor(Math.random()*5)];

c.style.animationDuration=(3+Math.random()*2)+"s";

document.body.appendChild(c);

setTimeout(()=>{

c.remove();

},5000);

}

}
/* ==========================================================
                PART 4 - SCRAPBOOK BOOK
========================================================== */

const book = document.querySelector(".flip-book");

const papers = document.querySelectorAll(".paper");

const prevBtn = document.getElementById("prevBtn");
const nextBtn = document.getElementById("nextBtn");

let currentLocation = 1;

let numOfPapers = papers.length;

let maxLocation = numOfPapers + 1;

function openBook(){

book.style.transform="translateX(50%)";

prevBtn.style.transform="translateX(-180px)";

nextBtn.style.transform="translateX(180px)";

}

function closeBook(isAtBeginning){

if(isAtBeginning){

book.style.transform="translateX(0%)";

}else{

book.style.transform="translateX(100%)";

}

prevBtn.style.transform="translateX(0px)";

nextBtn.style.transform="translateX(0px)";

}

nextBtn.addEventListener("click",goNextPage);

prevBtn.addEventListener("click",goPrevPage);

function goNextPage(){

if(currentLocation<maxLocation){

switch(currentLocation){

case 1:

openBook();

papers[0].classList.add("flipped");

papers[0].style.zIndex=1;

break;

case 2:

papers[1].classList.add("flipped");

papers[1].style.zIndex=2;

break;

case 3:

papers[2].classList.add("flipped");

papers[2].style.zIndex=3;

break;

case 4:

papers[3].classList.add("flipped");

papers[3].style.zIndex=4;

break;

case 5:

papers[4].classList.add("flipped");

papers[4].style.zIndex=5;

break;

case 6:

papers[5].classList.add("flipped");

papers[5].style.zIndex=6;

break;

case 7:

papers[6].classList.add("flipped");

papers[6].style.zIndex=7;

break;

case 8:

papers[7].classList.add("flipped");

papers[7].style.zIndex=8;

closeBook(false);

break;

}

currentLocation++;

}

}

function goPrevPage(){

if(currentLocation>1){

switch(currentLocation){

case 2:

closeBook(true);

papers[0].classList.remove("flipped");

papers[0].style.zIndex=8;

break;

case 3:

papers[1].classList.remove("flipped");

papers[1].style.zIndex=7;

break;

case 4:

papers[2].classList.remove("flipped");

papers[2].style.zIndex=6;

break;

case 5:

papers[3].classList.remove("flipped");

papers[3].style.zIndex=5;

break;

case 6:

papers[4].classList.remove("flipped");

papers[4].style.zIndex=4;

break;

case 7:

papers[5].classList.remove("flipped");

papers[5].style.zIndex=3;

break;

case 8:

papers[6].classList.remove("flipped");

papers[6].style.zIndex=2;

break;

case 9:

openBook();

papers[7].classList.remove("flipped");

papers[7].style.zIndex=1;

break;

}

currentLocation--;

}

}
</body>
<!-- ========================= -->
<!-- LOVE ENVELOPE -->
<!-- ========================= -->

<div id="letterPopup">

<div class="popup-bg"></div>

<div class="envelope">

<div class="lid"></div>

<div class="letter">

<h2>💖 Dear Cutie 💖</h2>

<p>

Every picture here reminds me how beautiful your journey has been.

From the cutest little girl...

to the most beautiful person I know today.

Thank you for making my days brighter,

my smile bigger,

and my heart happier.

I don't need a special day

to tell you how much you mean to me.

❤️

Forever Yours

</p>

<button id="closeLetter">

Close ❤️

</button>

</div>

</div>

</div>
/* ===============================
LETTER POPUP
=============================== */

#letterPopup{

position:fixed;

left:0;
top:0;

width:100%;
height:100%;

display:none;

justify-content:center;

align-items:center;

z-index:9999;

}

.popup-bg{

position:absolute;

width:100%;
height:100%;

background:rgba(255,210,230,.65);

backdrop-filter:blur(10px);

}

.envelope{

position:relative;

width:340px;

height:220px;

background:#ff8fc1;

border-radius:18px;

box-shadow:0 20px 60px rgba(0,0,0,.25);

overflow:hidden;

z-index:10;

}

.lid{

position:absolute;

top:0;

width:100%;

height:110px;

background:#ff74b2;

clip-path:polygon(0 0,100% 0,50% 100%);

transform-origin:top;

transition:.8s;

}

.letter{

position:absolute;

left:15px;

right:15px;

bottom:-220px;

background:white;

padding:20px;

border-radius:15px;

transition:1s;

box-shadow:0 10px 25px rgba(0,0,0,.15);

}

.letter h2{

color:#ff4d96;

text-align:center;

margin-bottom:15px;

}

.letter p{

line-height:1.8;

font-size:16px;

color:#555;

}

#closeLetter{

margin-top:20px;

width:100%;

padding:14px;

border:none;

border-radius:30px;

background:#ff5ea8;

color:white;

font-size:18px;

cursor:pointer;

transition:.3s;

}

#closeLetter:hover{

background:#ff3b91;

transform:scale(1.03);

}

.open .lid{

transform:rotateX(180deg);

}

.open .letter{

bottom:20px;

}
/* ===============================
LOVE LETTER
=============================== */

const popup=document.getElementById("letterPopup");

const envelope=document.querySelector(".envelope");

const closeLetter=document.getElementById("closeLetter");

gift.addEventListener("click",()=>{

popup.style.display="flex";

setTimeout(()=>{

envelope.classList.add("open");

},400);

});

closeLetter.addEventListener("click",()=>{

envelope.classList.remove("open");

setTimeout(()=>{

popup.style.display="none";

},600);

});
<div id="gift">

🎁

<p>Tap Me</p>

</div>
<div class="page final">
<section id="memories">

<h1>🌸 Our Beautiful Memories 🌸</h1>

<div class="gallery">

<div class="photo rotate1">
<img src="images/child1.jpg">
<p>Once upon a time... ❤️</p>
</div>

<div class="photo rotate2">
<img src="images/child2.jpg">
<p>Still the cutest 😊</p>
</div>

<div class="photo rotate3">
<img src="images/child3.jpg">
<p>That tiny smile 🧸</p>
</div>

<div class="photo rotate4">
<img src="images/child4.jpg">
<p>Growing beautifully 🌸</p>
</div>

<div class="photo rotate5">
<img src="images/child5.jpg">
<p>So adorable 💕</p>
</div>

<div class="photo rotate6">
<img src="images/current.jpg">
<p>Look at you now ❤️</p>
</div>

</div>

</section>
/* =======================
MEMORY GALLERY
======================= */

#memories{

padding:100px 20px;

text-align:center;

}

#memories h1{

font-family:'Pacifico';

color:#ff4d96;

font-size:45px;

margin-bottom:60px;

}

.gallery{

display:flex;

flex-wrap:wrap;

justify-content:center;

gap:40px;

}

.photo{

width:220px;

background:white;

padding:15px;

border-radius:18px;

box-shadow:0 15px 35px rgba(255,90,150,.2);

transition:.4s;

cursor:pointer;

}

.photo:hover{

transform:scale(1.08) rotate(0deg);

}

.photo img{

width:100%;

height:260px;

object-fit:cover;

border-radius:15px;

}

.photo p{

margin-top:15px;

font-weight:bold;

color:#ff5d9b;

}

.rotate1{

transform:rotate(-6deg);

}

.rotate2{

transform:rotate(5deg);

}

.rotate3{

transform:rotate(-4deg);

}

.rotate4{

transform:rotate(7deg);

}

.rotate5{

transform:rotate(-8deg);

}

.rotate6{

transform:rotate(4deg);

}
/* ============================
PHOTO ANIMATION
============================ */

const photos=document.querySelectorAll(".photo");

photos.forEach(photo=>{

photo.addEventListener("click",()=>{

photo.animate([

{

transform:"scale(1)"

},

{

transform:"scale(1.12)"

},

{

transform:"scale(1)"

}

],{

duration:500

});

});

});
setInterval(()=>{

let flower=document.createElement("div");

flower.innerHTML="🌸";

flower.style.position="fixed";

flower.style.left=Math.random()*100+"vw";

flower.style.top="-50px";

flower.style.fontSize=(20+Math.random()*15)+"px";

flower.style.pointerEvents="none";

flower.style.animation="fallFlower 8s linear";

document.body.appendChild(flower);

setTimeout(()=>{

flower.remove();

},8000);

},700);
@keyframes fallFlower{

0%{

transform:translateY(-50px) rotate(0deg);

opacity:1;

}

100%{

transform:translateY(110vh) rotate(360deg);

opacity:0;

}

}
<!-- ========================= -->
<!-- Reasons -->
<!-- ========================= -->

<section id="reasons">

<h1>100 Reasons Why You're Special ❤️</h1>

<div class="reason-grid">

<div class="reason">
😊
<p>Your Smile</p>
</div>

<div class="reason">
🌸
<p>Your Kindness</p>
</div>

<div class="reason">
🧸
<p>Your Cuteness</p>
</div>

<div class="reason">
💖
<p>Your Caring Heart</p>
</div>

<div class="reason">
🌷
<p>You Make Me Happy</p>
</div>

<div class="reason">
✨
<p>Everything About You</p>
</div>

</div>

</section>



<!-- Teddy -->

<div id="teddy">

🧸

<div id="bubble">

Hi Cutie ❤️

</div>

</div>



<div id="loveCounter">

❤️ Together Forever

</div>
/* =======================
REASONS
======================= */

#reasons{

padding:120px 20px;

text-align:center;

}

#reasons h1{

font-size:45px;

color:#ff4d96;

font-family:Pacifico;

margin-bottom:60px;

}

.reason-grid{

display:grid;

grid-template-columns:repeat(auto-fit,minmax(170px,1fr));

gap:25px;

}

.reason{

background:white;

padding:30px;

border-radius:25px;

box-shadow:0 12px 30px rgba(255,100,170,.2);

font-size:50px;

cursor:pointer;

transition:.4s;

}

.reason:hover{

transform:translateY(-12px) scale(1.05);

}

.reason p{

margin-top:15px;

font-size:18px;

color:#ff5d9b;

}



/* Teddy */

#teddy{

position:fixed;

bottom:20px;

left:20px;

font-size:70px;

z-index:999;

animation:bounce 2s infinite;

}

#bubble{

position:absolute;

left:75px;

top:-10px;

background:white;

padding:12px 18px;

border-radius:20px;

font-size:15px;

box-shadow:0 5px 15px rgba(0,0,0,.15);

color:#ff4d96;

white-space:nowrap;

}



/* Love Counter */

#loveCounter{

position:fixed;

top:25px;

left:20px;

background:white;

padding:12px 22px;

border-radius:40px;

font-weight:bold;

box-shadow:0 10px 25px rgba(0,0,0,.15);

color:#ff4d96;

}



@keyframes bounce{

0%,100%{

transform:translateY(0);

}

50%{

transform:translateY(-10px);

}

}
/* ===========================
Heart Trail
=========================== */

document.addEventListener("mousemove",e=>{

let heart=document.createElement("div");

heart.innerHTML="💖";

heart.style.position="fixed";

heart.style.left=e.clientX+"px";

heart.style.top=e.clientY+"px";

heart.style.pointerEvents="none";

heart.style.fontSize="18px";

heart.style.zIndex="9999";

heart.style.transition="1s";

document.body.appendChild(heart);

setTimeout(()=>{

heart.style.opacity="0";

heart.style.transform="translateY(-30px) scale(.4)";

},50);

setTimeout(()=>{

heart.remove();

},1000);

});



/* Teddy Messages */

const messages=[

"I Miss You ❤️",

"You're Cute 🥺",

"Smile 😊",

"I Love You 💖",

"Forever ❤️",

"You're Amazing 🌸"

];

setInterval(()=>{

document.getElementById("bubble").innerHTML=

messages[Math.floor(Math.random()*messages.length)];

},3000);



/* Reason Click */

document.querySelectorAll(".reason").forEach(card=>{

card.onclick=()=>{

card.animate([

{

transform:"scale(1)"

},

{

transform:"scale(1.1)"

},

{

transform:"scale(1)"

}

],{

duration:400

});

<!-- ===================== -->
<!-- GRAND SURPRISE -->
<!-- ===================== -->

<section id="surpriseSection">

<h1>🎁 One Last Surprise...</h1>

<p>Tap the gift below ❤️</p>

<div id="giftBox">

<div class="gift-lid"></div>

<div class="gift-body"></div>

<div class="gift-ribbon"></div>

</div>

<div id="finalMessage">

<h2>💖 Surprise! 💖</h2>

<p>

You make my world brighter every single day.

Every smile of yours is my favorite memory.

Thank you for being the most beautiful part of my life.

No matter what happens...

I'll always wish for your happiness.

❤️

</p>

<button id="showHearts">

Send Love 💕

</button>

</div>

</section>
/* =======================
SURPRISE SECTION
======================= */

#surpriseSection{

padding:120px 20px;

text-align:center;

}

#surpriseSection h1{

font-family:Pacifico;

font-size:45px;

color:#ff4d96;

margin-bottom:15px;

}

#giftBox{

position:relative;

width:180px;

height:180px;

margin:50px auto;

cursor:pointer;

transition:.5s;

}

.gift-body{

width:180px;

height:130px;

background:#ff78b7;

position:absolute;

bottom:0;

border-radius:15px;

}

.gift-lid{

width:190px;

height:45px;

background:#ff5ca4;

position:absolute;

top:0;

left:-5px;

border-radius:12px;

transition:.6s;

}

.gift-ribbon{

position:absolute;

left:84px;

top:0;

width:12px;

height:180px;

background:white;

}

#giftBox.open .gift-lid{

transform:translateY(-55px) rotate(-12deg);

}

#giftBox:hover{

transform:scale(1.05);

}

#finalMessage{

display:none;

margin-top:40px;

background:white;

padding:25px;

border-radius:25px;

box-shadow:0 10px 30px rgba(255,100,170,.25);

max-width:500px;

margin-left:auto;

margin-right:auto;

}

#showHearts{

margin-top:20px;

padding:14px 28px;

border:none;

border-radius:30px;

background:#ff5da8;

color:white;

font-size:18px;

cursor:pointer;

}
/* ===========================
PART 8
=========================== */

const giftBox=document.getElementById("giftBox");

const finalMessage=document.getElementById("finalMessage");

giftBox.addEventListener("click",()=>{

giftBox.classList.add("open");

setTimeout(()=>{

finalMessage.style.display="block";

createConfetti();

},600);

});

function createConfetti(){

for(let i=0;i<180;i++){

let c=document.createElement("div");

c.style.position="fixed";

c.style.left=Math.random()*100+"vw";

c.style.top="-20px";

c.style.width="10px";

c.style.height="10px";

c.style.borderRadius="50%";

c.style.background=

["#ff4d96","#ffd6e8","#ff9cc8","#ffffff","#ffc2de"][Math.floor(Math.random()*5)];

c.style.pointerEvents="none";

c.style.zIndex="99999";

document.body.appendChild(c);

let duration=3000+Math.random()*2000;

c.animate([

{transform:"translateY(0px) rotate(0deg)"},

{transform:`translateY(${window.innerHeight+100}px) rotate(720deg)`}

],{

duration:duration,

easing:"linear"

});

setTimeout(()=>{

c.remove();

},duration);

}

}

document.getElementById("showHearts").onclick=()=>{

for(let i=0;i<50;i++){

setTimeout(()=>{

let heart=document.createElement("div");

heart.innerHTML="💖";

heart.style.position="fixed";

heart.style.left=Math.random()*100+"vw";

heart.style.top=window.innerHeight+"px";

heart.style.fontSize=(20+Math.random()*25)+"px";

heart.style.pointerEvents="none";

heart.style.zIndex="9999";

document.body.appendChild(heart);

heart.animate([

{transform:"translateY(0)"},

{transform:"translateY(-110vh)"}

],{

duration:3500,

easing:"ease-out"

});

setTimeout(()=>heart.remove(),3500);

},i*80);

}

};
<!-- ========================= -->
<!-- Floating Music Player -->
<!-- ========================= -->

<div id="musicPlayer">

<button id="playBtn">🎵</button>

<div class="songInfo">

<h4>Our Song</h4>

<p>Playing...</p>

</div>

<audio id="bgMusic" loop>
<source src="music.mp3" type="audio/mp3">
</audio>

</div>


<!-- ========================= -->
<!-- Day / Night Toggle -->
<!-- ========================= -->

<button id="themeBtn">

🌙

</button>


<!-- ========================= -->
<!-- Memory Counter -->
<!-- ========================= -->

<div id="memoryCounter">

❤️ Memory Time

<div id="counter">

00 Days

</div>

</div>
/* ==================================== */
/* MUSIC PLAYER */
/* ==================================== */

#musicPlayer{

position:fixed;

bottom:20px;

right:20px;

display:flex;

align-items:center;

gap:12px;

background:white;

padding:12px 18px;

border-radius:40px;

box-shadow:0 10px 25px rgba(0,0,0,.15);

z-index:9999;

}

#playBtn{

width:55px;

height:55px;

border:none;

border-radius:50%;

background:#ff5da8;

color:white;

font-size:24px;

cursor:pointer;

transition:.3s;

}

#playBtn:hover{

transform:rotate(360deg);

}

.songInfo h4{

color:#ff4d96;

}

.songInfo p{

font-size:13px;

color:#777;

}



/* ==================================== */

#themeBtn{

position:fixed;

top:20px;

right:20px;

width:60px;

height:60px;

border:none;

border-radius:50%;

background:#ff5da8;

color:white;

font-size:24px;

cursor:pointer;

box-shadow:0 10px 25px rgba(0,0,0,.15);

z-index:999;

}



/* ==================================== */

.dark{

background:#2f2035 !important;

color:white;

transition:1s;

}

.dark .page{

background:#433145;

color:white;

}

.dark .reason{

background:#4b3650;

color:white;

}

.dark .photo{

background:#4b3650;

color:white;

}



/* ==================================== */

#memoryCounter{

position:fixed;

left:20px;

bottom:20px;

background:white;

padding:15px 20px;

border-radius:20px;

box-shadow:0 10px 25px rgba(0,0,0,.15);

text-align:center;

font-weight:bold;

color:#ff4d96;

}
/* =======================================
PART 9
======================================= */

const playBtn=document.getElementById("playBtn");

const music=document.getElementById("bgMusic");

let playing=false;

playBtn.onclick=()=>{

if(!playing){

music.play();

playBtn.innerHTML="⏸";

playing=true;

}

else{

music.pause();

playBtn.innerHTML="🎵";

playing=false;

}

};



const themeBtn=document.getElementById("themeBtn");

themeBtn.onclick=()=>{

document.body.classList.toggle("dark");

if(document.body.classList.contains("dark")){

themeBtn.innerHTML="☀️";

}

else{

themeBtn.innerHTML="🌙";

}

};



const startDate=new Date("2025-07-15");

const counter=document.getElementById("counter");

function updateCounter(){

const today=new Date();

const diff=today-startDate;

const days=Math.floor(diff/(1000*60*60*24));

counter.innerHTML=days+" Days ❤️";

}

updateCounter();

setInterval(updateCounter,60000);



setInterval(()=>{

let star=document.createElement("div");

star.innerHTML="✨";

star.style.position="fixed";

star.style.left=Math.random()*100+"vw";

star.style.top=Math.random()*100+"vh";

star.style.pointerEvents="none";

star.style.fontSize=(12+Math.random()*20)+"px";

star.style.opacity=.8;

document.body.appendChild(star);

star.animate([

{opacity:0},

{opacity:1},

{opacity:0}

],{

duration:2500

});

setTimeout(()=>{

star.remove();

},2500);

},600);
<!-- ========================= -->
<!-- Lock Screen -->
<!-- ========================= -->

<div id="lockScreen">

<div class="lockCard">

<h1>💖</h1>

<h2>For My Favorite Person</h2>

<p>Tap below to unlock our little world...</p>

<button id="unlockBtn">🔓 Unlock</button>

</div>

</div>
<!-- Final Message -->

<section id="ending">

<h1>💗 One Last Thing...</h1>

<p id="typewriter"></p>

<div class="endingHeart">❤️</div>

<p class="footerText">

Made with love, just for you.

</p>

</section>
/* ==============================
LOCK SCREEN
============================== */

#lockScreen{

position:fixed;

inset:0;

background:linear-gradient(135deg,#ffd6e8,#fff0f8);

display:flex;

justify-content:center;

align-items:center;

z-index:999999;

transition:1s;

}

.lockCard{

background:white;

padding:40px;

border-radius:25px;

text-align:center;

box-shadow:0 15px 40px rgba(255,90,150,.25);

max-width:350px;

}

.lockCard h1{

font-size:70px;

margin-bottom:10px;

}

.lockCard h2{

color:#ff4d96;

margin-bottom:15px;

}

.lockCard button{

margin-top:20px;

padding:15px 30px;

border:none;

border-radius:40px;

background:#ff5ea8;

color:white;

font-size:18px;

cursor:pointer;

transition:.3s;

}

.lockCard button:hover{

transform:scale(1.05);

}



/* ==============================
ENDING
============================== */

#ending{

padding:120px 25px;

text-align:center;

}

#ending h1{

font-family:Pacifico;

color:#ff4d96;

font-size:45px;

margin-bottom:25px;

}

#typewriter{

font-size:22px;

line-height:1.8;

max-width:700px;

margin:auto;

min-height:180px;

}

.endingHeart{

font-size:70px;

animation:pulse 1.5s infinite;

margin-top:25px;

}

.footerText{

margin-top:20px;

color:#888;

font-size:16px;

}

@keyframes pulse{

0%,100%{

transform:scale(1);

}

50%{

transform:scale(1.15);

}

}
/* ===============================
FINAL PART
=============================== */

const unlockBtn=document.getElementById("unlockBtn");
const lockScreen=document.getElementById("lockScreen");

unlockBtn.onclick=()=>{

lockScreen.style.opacity="0";

setTimeout(()=>{

lockScreen.style.display="none";

},800);

};



const message=

"I don't need a birthday or a special occasion to remind you how much you mean to me. Every photo here tells a story, every smile reminds me how lucky I am, and every memory makes me excited for the ones we'll create in the future. Thank you for being you. ❤️";

const type=document.getElementById("typewriter");

let i=0;

function write(){

if(i<message.length){

type.innerHTML+=message.charAt(i);

i++;

setTimeout(write,35);

}

}

write();






