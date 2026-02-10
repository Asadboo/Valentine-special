# Index.html  
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Haneen My Love ❤️</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
  
<style>  
body {  
    margin: 0;  
    font-family: 'Segoe UI', sans-serif;  
    background: radial-gradient(circle at top, #ff5f8a, #7b002c);  
    height: 100vh;  
    overflow: hidden;  
    color: white;  
    display: flex;  
    justify-content: center;  
    align-items: center;  
}  
  
/* Fireworks canvas */  
canvas {  
    position: fixed;  
    top:0;  
    left:0;  
    z-index:0;  
}  
  
/* Floating hearts */  
.heart {  
    position:absolute;  
    font-size:22px;  
    animation: float 6s linear infinite;  
    opacity:.7;  
}  
  
@keyframes float {  
    0% {transform:translateY(100vh);}  
    100% {transform:translateY(-10vh);}  
}  
  
/* Card */  
.card {  
    background: rgba(255,255,255,.18);  
    padding: 35px;  
    border-radius: 25px;  
    text-align:center;  
    max-width:420px;  
    backdrop-filter: blur(12px);  
    box-shadow:0 0 35px rgba(255,0,80,.8);  
    z-index:5;  
}  
  
h1 {  
    font-size:2.6em;  
}  
  
img {  
    width:150px;  
    height:150px;  
    border-radius:50%;  
    object-fit:cover;  
    border:4px solid white;  
    margin:15px 0;  
}  
  
/* Buttons */  
.buttons {  
    margin-top:20px;  
}  
  
button {  
    padding:12px 28px;  
    border:none;  
    border-radius:30px;  
    font-size:1em;  
    cursor:pointer;  
}  
  
#yesBtn {  
    background:#fff;  
    color:#d6004f;  
}  
  
#noBtn {  
    background:#333;  
    color:white;  
    position:relative;  
}  
  
/* Question text */  
#question {  
    font-size:1.2em;  
    margin-top:15px;  
}  
  
/* Music note */  
.musicHint {  
    font-size:.9em;  
    opacity:.9;  
}  
</style>  
</head>  
  
<body>  
  
<canvas id="fireworks"></canvas>  
  
<div class="card">  
    <h1>Haneen ❤️ My Love</h1>  
  
    <!-- YOUR PHOTO -->  
    <img src="yourphoto.jpg" alt="Our Photo">  
  
    <p id="question">Will you be my Valentine forever? 💕</p>  
  
    <div class="buttons">  
        <button id="yesBtn">YES 😍</button>  
        <button id="noBtn">NO 🙈</button>  
    </div>  
  
    <p id="reply"></p>  
    <p class="musicHint">🎵 Music will play automatically</p>  
</div>  
  
<!-- BACKGROUND MUSIC -->  
<audio id="music" autoplay loop>  
    <source src="music.mp3" type="audio/mp3">  
</audio>  
  
<script>  
/* QUESTIONS */  
const questions = [  
    "Will you be my Valentine forever? 💕",  
    "Do you love me more than chocolate? 🍫",  
    "Are we soulmates? 😘",  
    "Will you marry me someday? 💍"  
];  
  
let qIndex = 0;  
  
/* YES BUTTON */  
document.getElementById("yesBtn").onclick = () => {  
    qIndex++;  
  
    if(qIndex < questions.length){  
        document.getElementById("question").innerText = questions[qIndex];  
    } else {  
        document.getElementById("question").innerText =  
        "I knew it! I love you endlessly Haneen 😭❤️";  
        document.getElementById("reply").innerHTML = "💍🎆 FOREVER TOGETHER 🎆💍";  
    }  
};  
  
/* NO BUTTON MOVING */  
let noClicks = 0;  
const noBtn = document.getElementById("noBtn");  
  
noBtn.addEventListener("mouseenter", moveNo);  
noBtn.addEventListener("click", moveNo);  
  
function moveNo(){  
    noClicks++;  
  
    const x = Math.random() * 200 - 100;  
    const y = Math.random() * 200 - 100;  
  
    noBtn.style.transform = `translate(${x}px,${y}px)`;  
  
    if(noClicks > 6){  
        noBtn.disabled = true;  
        noBtn.innerText = "😆 NO Disabled";  
    }  
}  
  
/* FLOATING HEARTS */  
function createHeart(){  
    const h = document.createElement("div");  
    h.className="heart";  
    h.innerText="❤️";  
    h.style.left=Math.random()*100+"vw";  
    h.style.animationDuration=(Math.random()*3+4)+"s";  
    document.body.appendChild(h);  
    setTimeout(()=>h.remove(),6000);  
}  
setInterval(createHeart,400);  
  
/* FIREWORKS */  
const canvas = document.getElementById("fireworks");  
const ctx = canvas.getContext("2d");  
  
function resize(){  
    canvas.width=innerWidth;  
    canvas.height=innerHeight;  
}  
resize();  
window.onresize=resize;  
  
let fireworks=[];  
  
function createFirework(){  
    fireworks.push({  
        x:Math.random()*canvas.width,  
        y:Math.random()*canvas.height/2,  
        particles:Array.from({length:40},()=>({  
            x:0,  
            y:0,  
            dx:(Math.random()-0.5)*7,  
            dy:(Math.random()-0.5)*7,  
            life:60  
        }))  
    });  
}  
setInterval(createFirework,1300);  
  
function drawFireworks(){  
    ctx.clearRect(0,0,canvas.width,canvas.height);  
  
    fireworks.forEach((f,i)=>{  
        f.particles.forEach(p=>{  
            p.x+=p.dx;  
            p.y+=p.dy;  
            p.life--;  
  
            ctx.beginPath();  
            ctx.arc(f.x+p.x,f.y+p.y,2,0,Math.PI*2);  
            ctx.fillStyle=`hsl(${Math.random()*360},100%,70%)`;  
            ctx.fill();  
        });  
  
        f.particles=f.particles.filter(p=>p.life>0);  
        if(f.particles.length===0) fireworks.splice(i,1);  
    });  
  
    requestAnimationFrame(drawFireworks);  
}  
drawFireworks();  
</script>  
  
</body>  
</html>  
