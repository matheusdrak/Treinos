:::writing{variant=“standard” id=“66128”}<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Treino do Matheus 💪</title>
<style>
body{font-family:Arial;background:#0f0f0f;color:#fff;margin:0}
h1{text-align:center;padding:10px}
.menu{display:flex;overflow:auto;padding:10px}
.menu button{margin-right:8px;padding:8px;border:none;border-radius:8px;background:#1e1e1e;color:#fff}
.active{background:#00c853}
.card{background:#1e1e1e;margin:10px;padding:12px;border-radius:10px}
button.action{margin-top:8px;background:#00c853}
button.remove{background:#d50000}
input{width:70px;margin-top:5px}
</style>
</head>
<body>
<h1>Treino do Matheus 💪</h1>
<div class="menu" id="menu"></div>
<div id="content"></div>
<script>
const treino = {
"Peito + Tríceps":[
["Supino reto máquina",2,20],
["Supino articulado",2,20],
["Crucifixo máquina",2,20],
["Flexão militar solo",2,15],
["Tríceps corda",2,20],
["Tríceps testa halter",2,20],
["Tríceps francês",2,20],
["Desenvolvimento halter",2,20],
["Elevação lateral halter",2,20]
],
"Costas + Bíceps":[
["Puxada frente",2,20],
["Remada baixa triângulo",2,20],
["Remada baixa barra",2,20],
["Crucifixo inverso",2,20],
["Rosca 21",2,21],
["Rosca martelo",2,20],
["Rosca scott",2,20]
],
"Quadríceps":[
["Agachamento peso corpo",2,25],
["Afundo",2,20],
["Cadeira extensora",2,20],
["Leg press 45",2,20],
["Afundo peso corpo",2,20],
["Cadeira adutora",2,20],
["Panturrilha livre",3,30]
],
"Posterior":[
["Agachamento sumô",2,30],
["Cadeira flexora",2,20],
["Mesa flexora",2,20],
["Flexora em pé",2,20],
["Cadeira abdutora",2,20],
["Stiff",2,20],
["Elevação pélvica",2,20],
["Panturrilha máquina",3,25]
],
"Abdômen + Cardio":[
["Abdominal curto",3,10],
["Abdominal infra",3,10],
["Abdominal remador",3,10],
["Abdominal oblíquo",3,10],
["Prancha",3,"1min"],
["Esteira",1,"20min"],
["Bike",1,"10min"]
]
};

let atual = Object.keys(treino)[0];

const menu = document.getElementById("menu");
const content = document.getElementById("content");

function renderMenu(){
menu.innerHTML="";
Object.keys(treino).forEach(cat=>{
let btn=document.createElement("button");
btn.innerText=cat;
if(cat===atual) btn.classList.add("active");
btn.onclick=()=>{atual=cat;render()};
menu.appendChild(btn);
});
}

function render(){
renderMenu();
content.innerHTML="";
treino[atual].forEach((e,i)=>{
let id=atual+i;
let done=localStorage.getItem(id);

let div=document.createElement("div");
div.className="card";

div.innerHTML=`
<b>${e[0]}</b><br>
${e[1]} séries x ${e[2]} reps<br>
Carga: <input placeholder="kg"><br>
<button class="action" onclick="check('${id}',this)">✔ Concluir</button>
<button class="remove" onclick="uncheck('${id}',this)">✖ Desfazer</button>
`;

if(done) div.style.opacity="0.5";

content.appendChild(div);
});
}

function check(id,btn){
localStorage.setItem(id,"1");
btn.parentElement.style.opacity="0.5";
}

function uncheck(id,btn){
localStorage.removeItem(id);
btn.parentElement.style.opacity="1";
}

render();
</script>
</body>
</html>
:::
