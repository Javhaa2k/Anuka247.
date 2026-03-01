<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>💖 Болзооны урилга</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;}

body{
    width:100vw;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#ff758c,#ff7eb3);
    font-family:sans-serif;
    overflow:hidden;
    text-align:center;
    transition:1s;
}

.container{
    padding:20px;
    width:100%;
}

h1{
    color:white;
    font-size:22px;
    margin-bottom:40px;
    line-height:1.4;
}

button{
    width:70%;
    max-width:250px;
    padding:15px;
    font-size:18px;
    border:none;
    border-radius:30px;
    margin:10px auto;
    display:block;
    font-weight:bold;
}

#yesBtn{
    background:#ff2e63;
    color:white;
}

#noBtn{
    background:white;
    color:#ff2e63;
    position:absolute;
}

#loveMessage{
    position:absolute;
    color:white;
    font-size:24px;
    padding:20px;
    display:none;
    z-index:10;
    animation:fadeIn 2s ease-in-out;
}

@keyframes fadeIn{
    from{opacity:0;transform:scale(0.5);}
    to{opacity:1;transform:scale(1);}
}

.heart{
    position:absolute;
    font-size:18px;
    animation:explode 2s ease-out forwards;
}

@keyframes explode{
    0%{transform:translate(0,0) scale(1);opacity:1;}
    100%{transform:translate(var(--x),var(--y)) scale(1.5);opacity:0;}
}
</style>
</head>

<body>

<div class="container" id="mainContent">
    <h1>3-р сарын 7-ны өдөр<br>надтай хамт болзоонд явах уу? 💌</h1>
    <button id="yesBtn">Тийм 💖</button>
    <button id="noBtn">Үгүй 😢</button>
</div>

<div id="loveMessage">
    Баярлалаа хайраа 💕<br>
    Уулзах өдрөө тэсэн ядан хүлээж байна ❤️
</div>

<script>
const noBtn=document.getElementById("noBtn");
const yesBtn=document.getElementById("yesBtn");
const mainContent=document.getElementById("mainContent");
const loveMessage=document.getElementById("loveMessage");

// Үгүй товч анхны байрлал
noBtn.style.top="60%";
noBtn.style.left="55%";

// Зугтаах (hover + touch)
function moveButton(){
    const x=Math.random()*(window.innerWidth-100);
    const y=Math.random()*(window.innerHeight-50);
    noBtn.style.left=x+"px";
    noBtn.style.top=y+"px";
}

noBtn.addEventListener("mouseover",moveButton);
noBtn.addEventListener("touchstart",moveButton);

// Тийм дархад scene солигдох
yesBtn.addEventListener("click",()=>{
    mainContent.style.display="none";
    document.body.style.background="black";
    loveMessage.style.display="block";
    createHeartFirework();
    setInterval(createHeartFirework,1500);
});

// Зүрхэн Firework
function createHeartFirework(){
    const centerX=window.innerWidth/2;
    const centerY=window.innerHeight/2;

    for(let i=0;i<70;i++){
        let heart=document.createElement("div");
        heart.classList.add("heart");
        heart.innerHTML="❤️";

        heart.style.left=centerX+"px";
        heart.style.top=centerY+"px";

        const angle=Math.random()*2*Math.PI;
        const radius=Math.random()*250;

        const x=Math.cos(angle)*radius+"px";
        const y=Math.sin(angle)*radius+"px";

        heart.style.setProperty("--x",x);
        heart.style.setProperty("--y",y);

        document.body.appendChild(heart);

        setTimeout(()=>{heart.remove();},2000);
    }
}
</script>

</body>
</html>
