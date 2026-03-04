<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mind vs Excuses 3.1</title>

<style>
body{
 margin:0;
 font-family:Arial;
 background:linear-gradient(270deg,#0f2027,#203a43,#2c5364);
 background-size:400% 400%;
 animation:bgmove 8s infinite alternate;
 color:white;
 text-align:center;
 overflow:hidden;
}

@keyframes bgmove{
 0%{background-position:left;}
 100%{background-position:right;}
}

.screen{
 position:absolute;
 width:100%;
 top:20%;
}

.hidden{display:none;}

button{
 padding:12px 20px;
 margin:10px;
 font-size:16px;
 border:none;
 border-radius:12px;
 background:linear-gradient(45deg,#ff512f,#dd2476);
 color:white;
 box-shadow:0 0 10px #ff512f;
}

.word{
 position:absolute;
 padding:10px 15px;
 border-radius:15px;
 background:linear-gradient(45deg,#00f260,#0575e6);
 box-shadow:0 0 15px #00f260;
 font-weight:bold;
}

#gameUI{
 position:absolute;
 top:10px;
 width:100%;
 display:none;
 font-size:14px;
}
</style>
</head>
<body>

<!-- MENU -->
<div id="menu" class="screen">
 <h1>🔥 Mind vs Excuses 🔥</h1>
 <button onclick="startGame()">Start Game</button>
 <button onclick="showLeaderboard()">Leaderboard</button>
</div>

<!-- GAME UI -->
<div id="gameUI">
 <span id="score">Score: 0</span> |
 <span id="coins">Coins: 0</span>
 <button onclick="endGame()">Exit</button>
</div>

<!-- LEADERBOARD -->
<div id="leaderboard" class="screen hidden">
 <h2>🏆 Top Scores</h2>
 <div id="leaderData"></div>
 <button onclick="backMenu()">Back</button>
</div>

<script>

let score=0;
let coins=parseInt(localStorage.getItem("coins"))||0;
let running=false;
let speed=2;

let words=["LAZINESS","DISTRACTION","EXCUSE"];

function startGame(){
 document.getElementById("menu").classList.add("hidden");
 document.getElementById("gameUI").style.display="block";
 running=true;
 score=0;
 spawn();
}

function spawn(){
 if(!running) return;

 let w=document.createElement("div");
 w.className="word";
 w.innerText=words[Math.floor(Math.random()*words.length)];
 w.style.left=Math.random()*(window.innerWidth-100)+"px";
 w.style.top="0px";

 w.onclick=function(){
   score+=10;
   coins+=2;
   updateUI();
   w.remove();
 };

 document.body.appendChild(w);

 let fall=setInterval(function(){
   w.style.top=w.offsetTop+speed+"px";
   if(w.offsetTop>window.innerHeight){
     clearInterval(fall);
     w.remove();
     endGame();
   }
 },20);

 setTimeout(spawn,800);
}

function updateUI(){
 document.getElementById("score").innerText="Score: "+score;
 document.getElementById("coins").innerText="Coins: "+coins;
 localStorage.setItem("coins",coins);
}

function endGame(){
 running=false;
 document.getElementById("gameUI").style.display="none";
 document.getElementById("menu").classList.remove("hidden");
 saveScore();
}

function saveScore(){
 let leaderboard=JSON.parse(localStorage.getItem("leaderboard"))||[];

 leaderboard.push(score);
 leaderboard.sort((a,b)=>b-a);
 leaderboard=leaderboard.slice(0,5);

 localStorage.setItem("leaderboard",JSON.stringify(leaderboard));
}

function showLeaderboard(){
 document.getElementById("menu").classList.add("hidden");
 document.getElementById("leaderboard").classList.remove("hidden");

 let leaderboard=JSON.parse(localStorage.getItem("leaderboard"))||[];

 if(leaderboard.length==0){
   document.getElementById("leaderData").innerHTML="<p>No scores yet 😅</p>";
   return;
 }

 let html="";
 leaderboard.forEach((s,i)=>{
   html+="<p>"+(i+1)+". "+s+" pts</p>";
 });

 document.getElementById("leaderData").innerHTML=html;
}

function backMenu(){
 document.getElementById("leaderboard").classList.add("hidden");
 document.getElementById("menu").classList.remove("hidden");
}

</script>

</body>
</html>
