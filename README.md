<!DOCTYPE html>
<html>
<head>

<meta charset="UTF-8">
<title>Clássico Guloso</title>

<style>

body{
font-family:Arial;
background:#0f172a;
color:white;
text-align:center;
}

input{
padding:6px;
margin:4px;
border-radius:6px;
border:none;
}

button{
padding:6px 10px;
margin:5px;
border:none;
border-radius:6px;
background:#22c55e;
color:white;
cursor:pointer;
}

button:hover{
background:#16a34a;
}

.jogo{
background:#1e293b;
padding:10px;
margin:10px;
border-radius:10px;
}

</style>

</head>

<body>

<h1>⚽ Clássico Guloso</h1>

<h2>Adicionar jogo</h2>

<input id="time1" placeholder="Time 1">
<br>

<input id="tecnico1" placeholder="Técnico do time 1">

<br><br>

<input id="placar1" type="number" placeholder="Gols">

X

<input id="placar2" type="number" placeholder="Gols">

<br><br>

<input id="time2" placeholder="Time 2">

<br>

<input id="tecnico2" placeholder="Técnico do time 2">

<br><br>

<button onclick="adicionarJogo()">Adicionar jogo</button>

<h2>Jogos</h2>

<div id="listaJogos"></div>

<h2>🏆 Artilheiro</h2>

<input id="nomeArtilheiro" placeholder="Nome do jogador">
<input id="golsArtilheiro" type="number" placeholder="Gols">

<button onclick="salvarArtilheiro()">Salvar</button>

<div id="artilheiro"></div>

<h2>📊 Estatísticas</h2>

<div id="estatisticas"></div>

<script>

let jogos = JSON.parse(localStorage.getItem("jogos")) || [];
let artilheiro = JSON.parse(localStorage.getItem("artilheiro")) || null;

function adicionarJogo(){

let time1 = document.getElementById("time1").value;
let time2 = document.getElementById("time2").value;

let tecnico1 = document.getElementById("tecnico1").value;
let tecnico2 = document.getElementById("tecnico2").value;

let placar1 = Number(document.getElementById("placar1").value);
let placar2 = Number(document.getElementById("placar2").value);

let jogo = {
time1,
time2,
tecnico1,
tecnico2,
placar1,
placar2
};

jogos.push(jogo);

localStorage.setItem("jogos", JSON.stringify(jogos));

mostrarJogos();
atualizarEstatisticas();

}

function mostrarJogos(){

let lista = document.getElementById("listaJogos");

lista.innerHTML = "";

jogos.forEach((jogo,index)=>{

lista.innerHTML += `

<div class="jogo">

<b>${jogo.time1}</b>
<br>
<small>Técnico: ${jogo.tecnico1}</small>

<br><br>

${jogo.placar1} x ${jogo.placar2}

<br><br>

<b>${jogo.time2}</b>
<br>
<small>Técnico: ${jogo.tecnico2}</small>

<br><br>

<button onclick="excluirJogo(${index})">Excluir</button>

</div>

`;

});

}

function excluirJogo(index){

jogos.splice(index,1);

localStorage.setItem("jogos", JSON.stringify(jogos));

mostrarJogos();
atualizarEstatisticas();

}

function atualizarEstatisticas(){

let totalJogos = jogos.length;
let totalGols = 0;

jogos.forEach(j => {

totalGols += j.placar1 + j.placar2;

});

let media = totalJogos ? (totalGols/totalJogos).toFixed(2) : 0;

document.getElementById("estatisticas").innerHTML = `

Jogos: ${totalJogos} <br>
Gols totais: ${totalGols} <br>
Média de gols: ${media}

`;

}

function salvarArtilheiro(){

let nome = document.getElementById("nomeArtilheiro").value;
let gols = document.getElementById("golsArtilheiro").value;

artilheiro = {nome,gols};

localStorage.setItem("artilheiro", JSON.stringify(artilheiro));

mostrarArtilheiro();

}

function mostrarArtilheiro(){

if(!artilheiro) return;

document.getElementById("artilheiro").innerHTML =

`🏆 ${artilheiro.nome} - ${artilheiro.gols} gols`;

}

mostrarJogos();
atualizarEstatisticas();
mostrarArtilheiro();

</script>

</body>
</html>
