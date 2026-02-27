<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Qui veut passer en 4ᵉ année ?</title>
<script src="https://cdn.tailwindcss.com"></script>

<style>
body{
font-family:Arial, sans-serif;
background:radial-gradient(circle at center,#1a237e 0%,#000000 100%);
color:white;
min-height:100vh;
}
.hidden{display:none;}
.lifeline{
background:#ffd700;
color:black;
padding:8px 12px;
border-radius:8px;
margin:5px;
cursor:pointer;
font-weight:bold;
}
.lifeline:disabled{
opacity:0.5;
cursor:not-allowed;
}
.answer{
background:#2563eb;
padding:10px;
border-radius:8px;
cursor:pointer;
transition:0.3s;
}
.answer:hover{
background:#1d4ed8;
}
.correct{background:#16a34a !important;}
.wrong{background:#dc2626 !important;}
</style>
</head>

<body class="flex items-center justify-center">

<div class="text-center w-full max-w-2xl p-4">

<h1 class="text-4xl font-bold text-yellow-400 mb-4">
QUI VEUT PASSER EN 4ᵉ ANNÉE ?
</h1>

<div id="start-screen">
<p class="mb-4">Spécial Chimie Analytique</p>
<input type="text" id="pseudo" placeholder="Votre pseudo"
class="text-black p-2 rounded mb-4">
<br>
<button onclick="startGame()" 
class="bg-yellow-400 text-black px-6 py-2 rounded font-bold">
COMMENCER
</button>
</div>

<div id="game-screen" class="hidden">

<div class="flex justify-between mb-4 text-sm">
<div>Question <span id="q-number"></span>/<span id="total-questions"></span></div>
<div>Score : <span id="score">0</span> €</div>
<div>Temps : <span id="timer">0</span>s</div>
</div>

<h2 id="question" class="mb-6 text-xl"></h2>

<div id="answers" class="space-y-2 mb-6"></div>

<div class="mb-6">
<button id="fifty" class="lifeline" onclick="use5050()">50:50</button>
<button id="public" class="lifeline" onclick="usePublic()">Vote du public</button>
<button id="call" class="lifeline" onclick="useCall()">Appel à un ami</button>
</div>

<p id="help-result" class="text-yellow-300 font-bold whitespace-pre-line"></p>

</div>

<div id="end-screen" class="hidden">
<h2 class="text-2xl mb-4">Fin du jeu</h2>
<p id="final-message" class="mb-4"></p>
<button onclick="sendResults()" 
class="bg-green-500 px-4 py-2 rounded">
Envoyer au professeur
</button>
<br><br>
<button onclick="location.reload()" 
class="bg-blue-500 px-4 py-2 rounded">
Rejouer
</button>
</div>

</div>

<script>

const GOOGLE_SCRIPT_URL="https://script.google.com/macros/s/AKfycbwhW-UZMVgzYlaMYiAgQdSbpwuTVWKVFRyod8kdU-bIKwnv0VCb9j9MojlLT5d1rTMi/exec";

const questions=[

{q:"La chromatographie est une technique qui permet principalement :",answers:["La synthèse des composés","La séparation des constituants d’un mélange","La neutralisation des solutions","La dilution des analytes"],correct:1},

{q:"La chromatographie en phase gazeuse est adaptée surtout aux composés :",answers:["Ionisés","Non volatils","Volatils et thermostables","Insolubles"],correct:2},

{q:"Une extraction liquide–liquide nécessite obligatoirement :",answers:["Deux solvants miscibles","Deux solvants non miscibles","Un solide et un liquide","Une réaction chimique"],correct:1},

{q:"Dans une extraction, le soluté se répartit entre deux phases selon :",answers:["Sa masse molaire","Sa couleur","Sa solubilité relative","Son volume"],correct:2},

{q:"Le partage d’un soluté correspond :",answers:["À sa dégradation dans l’eau","À sa répartition entre deux phases liquides","À sa volatilisation","À sa réaction avec le solvant"],correct:1},

{q:"Un acide organique est mieux extrait par un solvant organique lorsqu’il est :",answers:["Ionisé","Sous forme de sel","Non ionisé","Complexé"],correct:2},

{q:"En chromatographie gazeuse, la phase mobile est :",answers:["Un liquide","Un solide","Un gaz","Un gel"],correct:2},

{q:"Une augmentation du débit de la phase mobile entraîne généralement :",answers:["Une augmentation du temps de rétention","Une diminution du temps de rétention","Aucune influence","Une disparition des pics"],correct:1},

{q:"La séparation en chromatographie gazeuse dépend principalement :",answers:["Du volume injecté uniquement","De la volatilité et de la polarité","De la couleur des composés","Du rendement d’extraction"],correct:1},

{q:"Une phase stationnaire polaire est plus adaptée à la séparation de composés :",answers:["Apolaires","Très lourds","Polaires ou moyennement polaires","Ionisés uniquement"],correct:2},

{q:"Le coefficient de partage d’un soluté dépend principalement :",answers:["Du nombre d’extractions","De la nature des solvants et de la température","Du rendement expérimental","Du volume de la phase aqueuse"],correct:1},

{q:"Effectuer deux extractions successives avec un petit volume est généralement :",answers:["Moins efficace qu’une seule extraction","Aussi efficace","Plus efficace","Sans influence sur le rendement"],correct:2},

{q:"L’analogie de polarité entre l’analyte et la phase stationnaire permet :",answers:["D’augmenter la volatilité","De réduire le temps d’analyse","De renforcer les interactions et améliorer la séparation","D’éliminer les impuretés"],correct:2},

{q:"En chromatographie gazeuse, un débit de phase mobile trop élevé entraîne :",answers:["Une meilleure résolution","Une perte d’efficacité de séparation","Une augmentation du nombre de plateaux","Une meilleure symétrie des pics"],correct:1},

{q:"La méthode de l’étalon interne est utilisée afin de :",answers:["Supprimer la phase stationnaire","Corriger les variations liées à l’injection et à la matrice","Éviter toute courbe d’étalonnage","Augmenter la volatilité de l’analyte"],correct:1}

];

let index=0;
let score=0;
let pseudo="";
let startTime;
let timerInterval;

function startGame(){
pseudo=document.getElementById("pseudo").value.trim();
if(pseudo.length<2){alert("Pseudo invalide");return;}

document.getElementById("total-questions").innerText = questions.length;

startTime=Date.now();
timerInterval=setInterval(updateTimer,1000);

document.getElementById("start-screen").classList.add("hidden");
document.getElementById("game-screen").classList.remove("hidden");

loadQuestion();
}

function updateTimer(){
document.getElementById("timer").innerText=
Math.floor((Date.now()-startTime)/1000);
}

function loadQuestion(){
document.getElementById("help-result").innerText="";
let q=questions[index];
document.getElementById("q-number").innerText=index+1;
document.getElementById("question").innerText=q.q;

let container=document.getElementById("answers");
container.innerHTML="";
q.answers.forEach((a,i)=>{
let btn=document.createElement("div");
btn.innerText=a;
btn.className="answer";
btn.onclick=()=>checkAnswer(i,btn);
container.appendChild(btn);
});
}

function checkAnswer(i,btn){
let correct=questions[index].correct;
let buttons=document.querySelectorAll(".answer");
buttons.forEach(b=>b.onclick=null);

if(i===correct){
btn.classList.add("correct");
score+=100;
document.getElementById("score").innerText=score;
}else{
btn.classList.add("wrong");
buttons[correct].classList.add("correct");
}

setTimeout(()=>{
index++;
if(index<questions.length){
loadQuestion();
}else{
endGame();
}
},1500);
}

function endGame(){
clearInterval(timerInterval);
document.getElementById("game-screen").classList.add("hidden");
document.getElementById("end-screen").classList.remove("hidden");

if(score>=1000){
document.getElementById("final-message").innerText=
"🎉 Félicitations "+pseudo+" ! Vous passez en 4ᵉ année !";
}else{
document.getElementById("final-message").innerText=
"❌ Résultat insuffisant... Travaillez davantage 😅";
}
}

function use5050(){
let correct=questions[index].correct;
let removed=0;
document.querySelectorAll(".answer").forEach((btn,i)=>{
if(i!==correct && removed<2){
btn.style.visibility="hidden";
removed++;
}
});
document.getElementById("fifty").disabled=true;
}

function usePublic(){
let correct=questions[index].correct;
let percentCorrect=Math.floor(Math.random()*20)+60;
let remaining=100-percentCorrect;
let result="Vote du public :\n";

questions[index].answers.forEach((a,i)=>{
if(i===correct){
result+=a+" : "+percentCorrect+"%\n";
}else{
result+=a+" : "+Math.floor(remaining/3)+"%\n";
}
});
document.getElementById("help-result").innerText=result;
document.getElementById("public").disabled=true;
}

function useCall(){
let correct=questions[index].correct;
let chance=Math.random();
let message;

if(chance<0.8){
message="Votre ami pense que la bonne réponse est : "+
questions[index].answers[correct];
}else{
let random=Math.floor(Math.random()*4);
message="Votre ami hésite mais dit : "+
questions[index].answers[random];
}
document.getElementById("help-result").innerText=message;
document.getElementById("call").disabled=true;
}

function sendResults(){
fetch(GOOGLE_SCRIPT_URL,{
method:"POST",
headers:{"Content-Type":"application/json"},
body:JSON.stringify({
pseudo:pseudo,
score:score,
timeSpent:Math.floor((Date.now()-startTime)/1000)
})
})
.then(response=>response.text())
.then(data=>{
alert("Résultats envoyés au professeur !");
})
.catch(error=>{
alert("Erreur lors de l'envoi !");
});
}

</script>

</body>
</html>
