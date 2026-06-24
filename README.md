# Sghiwra
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>💖 Romantic Date</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}
body{
height:100vh;
overflow:hidden;
display:flex;
justify-content:center;
align-items:center;
background:linear-gradient(135deg,#ffd6e7,#fff);
position:relative;
}
/* Floating hearts */
.hearts{
position:absolute;
width:100%;
height:100%;
overflow:hidden;
pointer-events:none;
}
.heart{
position:absolute;
bottom:-20px;
color:#ff6b9f;
font-size:20px;
animation:float 7s linear infinite;
opacity:0.7;
}
@keyframes float{
0%{transform:translateY(0) rotate(0deg);opacity:0;}
20%{opacity:1;}
100%{transform:translateY(-110vh) rotate(360deg);opacity:0;}
}
/* Card */
.card{
background:rgba(255,255,255,0.8);
backdrop-filter:blur(12px);
padding:35px;
border-radius:25px;
text-align:center;
box-shadow:0 10px 40px rgba(0,0,0,0.1);
width:90%;
max-width:420px;
animation:fadeIn 1s ease;
}
h1{
color:#ff4f93;
font-size:22px;
margin-bottom:20px;
}
/* Buttons */
.buttons{
display:flex;
gap:15px;
justify-content:center;
margin-top:20px;
}
button{
padding:12px 25px;
border:none;
border-radius:50px;
cursor:pointer;
font-size:16px;
transition:0.3s;
}
.yes{
background:#ff4f93;
color:white;
box-shadow:0 0 15px #ff4f93;
}
.no{
background:#ffe0ec;
}
button:hover{
transform:scale(1.1);
}
/* Date page */
.hidden{display:none;}
input{
width:100%;
padding:10px;
margin-top:10px;
border-radius:10px;
border:2px solid #ffd6e7;
}
.confirm{
margin-top:15px;
background:#ff4f93;
color:white;
width:100%;
}
.popup{
position:fixed;
top:20px;
left:50%;
transform:translateX(-50%);
background:white;
padding:12px 20px;
border-radius:15px;
box-shadow:0 5px 20px rgba(0,0,0,0.2);
animation:fadeIn 0.3s;
}
@keyframes fadeIn{
from{opacity:0;transform:translate(-50%,-20px);}
to{opacity:1;transform:translate(-50%,0);}
}
.big{
transform:scale(1.4);
box-shadow:0 0 30px #ff4f93;
}
</style>
</head>
<body>
<div class="hearts" id="hearts"></div>
<div class="card" id="main">
<h1>Do you wanna go out with me on a date, Alghziwra? 💖</h1>
<div class="buttons">
<button class="yes" id="yesBtn">YES 💕</button>
<button class="no" id="noBtn">NO 😒</button>
</div>
</div>
<div class="card hidden" id="datePage">
<h1>Yaaay 💖 Choose our date</h1>
<input type="date" id="date">
<input type="time" id="time">

Confirm 💕

<p id="msg" style="margin-top:15px;color:#ff4f93;"></p>
</div>
<script>
let noClicks = 0;
const noBtn = document.getElementById("noBtn");
const yesBtn = document.getElementById("yesBtn");
function popup(text){
let p=document.createElement("div");
p.className="popup";
p.innerText=text;
document.body.appendChild(p);
setTimeout(()=>p.remove(),2000);
}
noBtn.addEventListener("click",()=>{
noClicks++;
if(noClicks==1) popup("Answer seriously 😒");
else if(noClicks==2) popup("Astaghfirullah 😭 Think about it!");
else if(noClicks==3){
popup("Siri tqawdi...");
setTimeout(()=>{
popup("Kan d7k a lghzala 😂💕 Ma3ndek mnin tharbi mni");
noBtn.style.display="none";
yesBtn.classList.add("big");
},2000);
}
});
yesBtn.addEventListener("click",()=>{
for(let i=0;i<30;i++) createHeart();
document.getElementById("main").classList.add("hidden");
document.getElementById("datePage").classList.remove("hidden");
});
function confirmDate(){
document.getElementById("msg").innerText =
"Perfect 💕 I can't wait to see you, Alghziwra 🌸💖";
for(let i=0;i<40;i++) createHeart();
}
function createHeart(){
let h=document.createElement("div");
h.className="heart";
h.innerHTML="💖";
h.style.left=Math.random()*100+"%";
h.style.fontSize=(Math.random()*20+10)+"px";
h.style.animationDuration=(Math.random()*5+4)+"s";
document.getElementById("hearts").appendChild(h);
setTimeout(()=>h.remove(),8000);
}
setInterval(createHeart,600);
</script>
</body>
</html>
