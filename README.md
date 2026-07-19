# love-letter-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Little Surprise For You ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

body{
    background:linear-gradient(135deg,#ffafbd,#ffc3a0);
    overflow:hidden;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.envelope{
    position:relative;
    width:320px;
    height:220px;
    cursor:pointer;
    transition:.8s;
}

.back{
    position:absolute;
    width:100%;
    height:100%;
    background:#ff6f91;
    border-radius:8px;
}

.flap{
    position:absolute;
    width:100%;
    height:110px;
    background:#ff85a2;
    clip-path:polygon(0 0,100% 0,50% 100%);
    transform-origin:top;
    transition:1s;
    z-index:3;
}

.letter{
    position:absolute;
    width:92%;
    height:360px;
    background:white;
    left:4%;
    bottom:0;
    border-radius:10px;
    padding:25px;
    text-align:center;
    color:#444;
    transition:1s;
    overflow:auto;
}

.open .flap{
    transform:rotateX(180deg);
}

.open .letter{
    transform:translateY(-220px);
}

h1{
    color:#ff4f81;
    margin-bottom:15px;
}

p{
    line-height:1.8;
    margin-bottom:15px;
}

button{
    margin-top:15px;
    padding:12px 25px;
    border:none;
    background:#ff4f81;
    color:white;
    border-radius:30px;
    cursor:pointer;
    font-size:16px;
}

button:hover{
    background:#ff2d68;
}

.heart{
    position:absolute;
    color:white;
    animation:float linear infinite;
}

@keyframes float{
    from{
        transform:translateY(100vh);
        opacity:1;
    }
    to{
        transform:translateY(-100px);
        opacity:0;
    }
}

.finalMessage{
    display:none;
    margin-top:20px;
    color:#ff4f81;
    font-weight:bold;
    animation:fade .8s;
}

@keyframes fade{
    from{opacity:0;}
    to{opacity:1;}
}
</style>

</head>
<body>

<div class="envelope" onclick="openLetter()">

<div class="back"></div>

<div class="flap"></div>

<div class="letter">

<h1>Hi, Baby ❤️</h1>

<p>

If you're reading this, congratulations...
You just opened a little piece of my heart.

I know we're still getting to know each other, and I don't want to rush anything.

I simply want you to know that meeting you has been one of the happiest parts of my days.

Your smile, your kindness, and even our simple conversations mean more to me than you probably realize.

Thank you for letting me get to know you a little more each day.

</p>

<p>

I promise to keep showing my sincerity—not just through words, but through my actions.

Whether it takes weeks, months, or longer, I'll continue choosing you every day.

</p>

<button onclick="showLove(event)">
💖 Continue Reading 💖
</button>

<div class="finalMessage" id="love">

No pressure...

I just hope that one day,
you'll allow me to become someone special in your life.

Until then...

I'll continue courting you with all the sincerity my heart can give.

Thank you for being you.

🌷❤️

</div>

</div>

</div>

<!-- Replace "music.mp3" with your favorite romantic song -->
<audio autoplay loop>
<source src="music.mp3" type="audio/mpeg">
</audio>

<script>

function openLetter(){
document.querySelector(".envelope").classList.add("open");
}

function showLove(e){
e.stopPropagation();
document.getElementById("love").style.display="block";
}

function hearts(){

const heart=document.createElement("div");

heart.className="heart";

heart.innerHTML="❤";

heart.style.left=Math.random()*100+"vw";

heart.style.fontSize=(15+Math.random()*20)+"px";

heart.style.animationDuration=(5+Math.random()*4)+"s";

document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},9000);

}

setInterval(hearts,250);

</script>

</body>
</html>
