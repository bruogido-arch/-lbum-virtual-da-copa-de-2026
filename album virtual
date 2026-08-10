<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Meu Álbum Virtual 2026</title>

<style>

*{
    box-sizing:border-box;
}

body{
    margin:0;
    min-height:100vh;
    font-family:Arial, sans-serif;
    background:
        radial-gradient(circle at top,#4b5870,#161b25 70%);
    color:#222;
}

/* =========================
   TOPO
========================= */

.topo{
    height:70px;
    background:#101522;
    color:white;
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:0 25px;
    position:sticky;
    top:0;
    z-index:100;
    box-shadow:0 5px 20px #0008;
}

.logo{
    font-size:22px;
    font-weight:bold;
}

.moedas{
    background:#ffffff18;
    padding:10px 15px;
    border-radius:15px;
}


/* =========================
   ÁLBUM
========================= */

.album-container{
    width:min(1200px,95%);
    margin:35px auto;
}


/* =========================
   CAPA
========================= */

.capa{

    min-height:650px;

    border-radius:15px;

    padding:50px;

    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;

    text-align:center;

    color:white;

    background:
        linear-gradient(#0b193dcc,#142d70dd),
        radial-gradient(circle at 20% 20%,#ffe45c,transparent 25%);

    border:12px solid #b98732;

    box-shadow:
        0 20px 60px #000b,
        inset 0 0 40px #0008;

    position:relative;

    overflow:hidden;
}


.capa:before{

    content:"";

    position:absolute;

    inset:20px;

    border:3px solid #f4cf65;

    pointer-events:none;

}


.capa h1{

    font-size:70px;

    margin:0;

    text-shadow:
        4px 5px 0 #0008;

}


.capa h2{

    font-size:30px;

    letter-spacing:5px;

    margin:10px;

}


.bola{

    font-size:150px;

    animation:
        flutuar 3s infinite ease-in-out;

}


@keyframes flutuar{

    0%,100%{
        transform:translateY(0) rotate(-8deg);
    }

    50%{
        transform:translateY(-20px) rotate(8deg);
    }

}


.abrir{

    margin-top:30px;

    padding:16px 35px;

    border:0;

    border-radius:15px;

    background:#ffd735;

    color:#171717;

    font-size:20px;

    font-weight:bold;

    cursor:pointer;

    box-shadow:0 7px 0 #9e7410;

}


.abrir:active{

    transform:translateY(5px);

    box-shadow:0 2px 0 #9e7410;

}


/* =========================
   LIVRO
========================= */

.livro{

    display:none;

    perspective:2000px;

}


.pagina-dupla{

    display:grid;

    grid-template-columns:1fr 1fr;

    background:#d7b477;

    border-radius:10px;

    overflow:hidden;

    box-shadow:
        0 25px 60px #000b;

    border:8px solid #76501f;

}


/* =========================
   PÁGINAS
========================= */

.pagina{

    min-height:700px;

    padding:30px;

    position:relative;

    background:

        linear-gradient(
            90deg,
            #e7d5a9,
            #f5e8c4 50%,
            #d8bd83
        );

}


.pagina.esquerda{

    border-right:5px solid #7b5c32;

}


.pagina.direita{

    border-left:2px solid #b18a4d;

}


.titulo-pagina{

    text-align:center;

    font-family:Georgia,serif;

    font-size:28px;

    color:#49320e;

    margin-bottom:25px;

}


.numero-pagina{

    position:absolute;

    bottom:12px;

    color:#71562e;

    font-size:12px;

}


.numero-pagina.esq{
    left:20px;
}


.numero-pagina.dir{
    right:20px;
}


/* =========================
   QUADRINHOS
========================= */

.figurinhas{

    display:grid;

    grid-template-columns:
        repeat(3,1fr);

    gap:14px;

}


.espaco{

    height:190px;

    border-radius:7px;

    border:3px dashed #927443;

    background:#d5bc89;

    position:relative;

    display:flex;

    align-items:center;

    justify-content:center;

    overflow:hidden;

    box-shadow:
        inset 0 3px 8px #0003;

}


.espaco:before{

    content:"";

    position:absolute;

    inset:5px;

    border:1px solid #a58a5b;

}


.numero{

    color:#7c6337;

    font-size:22px;

    font-weight:bold;

}


/* =========================
   FIGURINHA COLADA
========================= */

.espaco.colada{

    border:3px solid #b98528;

    background:white;

    transform:rotate(-1deg);

}


.espaco.colada .numero{

    display:none;

}


.figurinhas-coladas{

    width:100%;

    height:100%;

    display:flex;

    flex-direction:column;

    align-items:center;

    justify-content:center;

    background:

        linear-gradient(
            135deg,
            #fff,
            #fff8d0
        );

}


.figurinhas-coladas .emoji{

    font-size:65px;

}


.figurinhas-coladas .nome{

    font-weight:bold;

    margin-top:7px;

    color:#3d2b0c;

}


.raridade{

    font-size:9px;

    margin-top:3px;

    padding:3px 7px;

    border-radius:20px;

    background:#222;

    color:white;

}


/* =========================
   BARRA DE CONTROLE
========================= */

.controles{

    display:flex;

    justify-content:center;

    align-items:center;

    gap:15px;

    margin-top:20px;

}


.controle{

    border:0;

    padding:13px 22px;

    border-radius:12px;

    background:#ffd43b;

    font-weight:bold;

    cursor:pointer;

}


.controle:disabled{

    opacity:.4;

    cursor:not-allowed;

}


.indicador{

    color:white;

    font-weight:bold;

    background:#101522;

    padding:10px 18px;

    border-radius:12px;

}


/* =========================
   MENU
========================= */

.menu{

    display:flex;

    justify-content:center;

    gap:10px;

    margin:20px 0;

    flex-wrap:wrap;

}


.menu button{

    border:0;

    padding:11px 16px;

    border-radius:12px;

    cursor:pointer;

    background:white;

    font-weight:bold;

}


/* =========================
   PACOTES
========================= */

.painel{

    display:none;

    background:#fff;

    padding:25px;

    border-radius:20px;

    margin-top:20px;

}


.painel h2{

    margin-top:0;

}


.pacote{

    width:170px;

    height:230px;

    margin:20px auto;

    border-radius:20px;

    background:
        linear-gradient(
            145deg,
            #ffd43b,
            #ff7043
        );

    display:flex;

    flex-direction:column;

    align-items:center;

    justify-content:center;

    box-shadow:
        0 15px 30px #0003;

}


.pacote span{

    font-size:60px;

}


.abrir-pacote{

    display:block;

    margin:auto;

    padding:13px 25px;

    border:0;

    border-radius:12px;

    background:#17233d;

    color:white;

    cursor:pointer;

    font-weight:bold;

}


/* =========================
   CÓDIGOS
========================= */

.codigo-box{

    display:flex;

    gap:10px;

}


.codigo-box input{

    flex:1;

    padding:13px;

    border:2px solid #ddd;

    border-radius:10px;

}


.codigo-box button{

    padding:13px 20px;

    border:0;

    border-radius:10px;

    background:#17233d;

    color:white;

    cursor:pointer;

}


/* =========================
   MODAL
========================= */

.modal{

    position:fixed;

    inset:0;

    background:#000b;

    display:none;

    align-items:center;

    justify-content:center;

    z-index:500;

    padding:20px;

}


.modal.ativo{

    display:flex;

}


.modal-conteudo{

    background:white;

    width:min(650px,100%);

    padding:30px;

    border-radius:25px;

    text-align:center;

}


.pacote-aberto{

    display:grid;

    grid-template-columns:
        repeat(5,1fr);

    gap:10px;

}


.nova-figurinha{

    background:#fff5bd;

    padding:10px;

    border-radius:12px;

}


.nova-figurinha .emoji{

    font-size:40px;

}


/* =========================
   RESPONSIVO
========================= */

@media(max-width:750px){

    .pagina-dupla{

        grid-template-columns:1fr;

    }

    .pagina.esquerda{

        border-right:0;

        border-bottom:5px solid #7b5c32;

    }

    .pagina{

        min-height:600px;

    }

    .capa h1{

        font-size:45px;

    }

    .figurinhas{

        grid-template-columns:
            repeat(2,1fr);

    }

    .espaco{

        height:170px;

    }

    .pacote-aberto{

        grid-template-columns:
            repeat(2,1fr);

    }

}

</style>
</head>


<body>


<header class="topo">

<div class="logo">
⚽ MEU ÁLBUM 2026
</div>

<div class="moedas">
🪙 <span id="moedas">250</span>
</div>

</header>



<div class="album-container">


<!-- =========================
     CAPA
========================= -->

<section
id="capa"
class="capa">

<div class="bola">
⚽
</div>

<h1>
ÁLBUM
</h1>

<h2>
2026
</h2>

<p>
MINHA COLEÇÃO VIRTUAL
</p>

<button
class="abrir"
onclick="abrirAlbum()">

📖 ABRIR ÁLBUM

</button>

</section>



<!-- =========================
     LIVRO
========================= -->

<section
id="livro"
class="livro">


<div class="menu">

<button onclick="mostrarPainel('album')">
📖 Álbum
</button>

<button onclick="mostrarPainel('pacotes')">
🎁 Pacotes
</button>

<button onclick="mostrarPainel('codigos')">
🔐 Códigos
</button>

</div>



<!-- =========================
     ÁLBUM FÍSICO
========================= -->

<div
id="painelAlbum"
class="painel"
style="display:block">


<div class="pagina-dupla">


<!-- PÁGINA ESQUERDA -->

<div
class="pagina esquerda">

<div class="titulo-pagina">
⭐ MINHA COLEÇÃO ⭐
</div>

<div
id="paginaEsquerda"
class="figurinhas">
</div>

<div class="numero-pagina esq">
Página 1
</div>

</div>


<!-- PÁGINA DIREITA -->

<div
class="pagina direita">

<div class="titulo-pagina">
⚽ GRANDES MOMENTOS ⚽
</div>

<div
id="paginaDireita"
class="figurinhas">
</div>

<div class="numero-pagina dir">
Página 2
</div>

</div>

</div>



<div class="controles">

<button
id="anterior"
class="controle"
onclick="paginaAnterior()">

⬅️ Anterior

</button>


<div
id="indicador"
class="indicador">

1 / 20

</div>


<button
id="proxima"
class="controle"
onclick="proximaPagina()">

Próxima ➡️

</button>

</div>

</div>



<!-- =========================
     PACOTES
========================= -->

<div
id="painelPacotes"
class="painel">


<h2>
🎁 Pacotes de figurinhas
</h2>

<p>
Você tem
<b id="quantidadePacotes">
3
</b>
pacotes.
</p>


<div class="pacote">

<span>
⚽
</span>

<b>
PACK
</b>

<small>
2026
</small>

</div>


<button
class="abrir-pacote"
onclick="abrirPacote()">

ABRIR PACOTE

</button>


</div>



<!-- =========================
     CÓDIGOS
========================= -->

<div
id="painelCodigos"
class="painel">


<h2>
🔐 Códigos secretos
</h2>

<p>
Digite um código para desbloquear
uma recompensa.
</p>


<div class="codigo-box">

<input
id="codigo"
placeholder="Digite o código...">

<button onclick="usarCodigo()">
RESGATAR
</button>

</div>


<p>

Códigos de exemplo:

<br><br>

<code>
ALBUM2026
</code>

<br>

<code>
GOLDEN
</code>

<br>

<code>
PACK5
</code>

</p>


</div>


</section>

</div>



<!-- =========================
     MODAL
========================= -->

<div
id="modal"
class="modal">


<div class="modal-conteudo">

<h2>
🎉 PACOTE ABERTO!
</h2>

<p>
Você encontrou:
</p>


<div
id="figurinhasNovas"
class="pacote-aberto">
</div>


<br>


<button
class="controle"
onclick="fecharModal()">

📖 Colar no álbum

</button>

</div>

</div>



<script>


/* =====================================
   FIGURINHAS
===================================== */

const figurinhas=[

["001","A Seleção","⚽","Comum"],
["002","Craque","🥇","Rara"],
["003","Torcida","📣","Comum"],
["004","Estádio","🏟️","Comum"],
["005","Camisa","👕","Comum"],
["006","Goleiro","🧤","Rara"],

["007","Artilheiro","🎯","Épica"],
["008","Bandeira","🚩","Comum"],
["009","Troféu","🏆","Lendária"],
["010","Capitão","⭐","Rara"],
["011","Chuteira","👟","Comum"],
["012","Apito","📯","Comum"],

["013","Defensor","🛡️","Rara"],
["014","Meia","🌀","Comum"],
["015","Atacante","🔥","Épica"],
["016","Mascote","🐯","Comum"],
["017","Festa","🎉","Comum"],
["018","Confete","🎊","Comum"],

["019","Ouro","✨","Lendária"],
["020","Glória","👑","Épica"],
["021","Fair Play","🤝","Rara"],
["022","Treino","🏃","Comum"],
["023","Final","🥅","Rara"],
["024","Hino","🎵","Comum"],

["025","Medalha","🏅","Épica"],
["026","Luva","🧤","Comum"],
["027","Bola","⚽","Comum"],
["028","Muralha","🧱","Rara"],
["029","Passe","↗️","Comum"],
["030","Drible","💫","Rara"],

["031","Gol","💥","Épica"],
["032","Campeão","🏆","Lendária"],
["033","União","❤️","Comum"],
["034","Resenha","😎","Comum"],
["035","Raiz","🌱","Comum"],
["036","Craque Mirim","🧒","Rara"],

["037","Lenda","🌟","Lendária"],
["038","Mestre","🎩","Épica"],
["039","Colecionador","📚","Rara"],
["040","A Última","🔒","Lendária"]

];


/* =====================================
   ESTADO
===================================== */

let dados =
JSON.parse(
localStorage.getItem("meuAlbum2026")
)
||
{

colecionadas:[],

moedas:250,

pacotes:3

};



let paginaAtual=0;

const totalPaginas=20;


/* =====================================
   ABRIR ÁLBUM
===================================== */

function abrirAlbum(){

document.getElementById(
"capa"
).style.display="none";


document.getElementById(
"livro"
).style.display="block";


renderizarAlbum();

}


/* =====================================
   RENDERIZAR PÁGINAS
===================================== */

function renderizarAlbum(){

const esquerda=
document.getElementById(
"paginaEsquerda"
);

const direita=
document.getElementById(
"paginaDireita"
);


esquerda.innerHTML="";

direita.innerHTML="";


/*

Cada página possui
6 espaços.

*/

const inicio=
paginaAtual*12;


for(
let i=0;
i<6;
i++
){

criarEspaco(
esquerda,
inicio+i
);

}


for(
let i=0;
i<6;
i++
){

criarEspaco(
direita,
inicio+6+i
);

}


document.getElementById(
"indicador"
).textContent=

`${paginaAtual+1} / ${totalPaginas}`;


document.getElementById(
"anterior"
).disabled=
paginaAtual===0;


document.getElementById(
"proxima"
).disabled=
paginaAtual===totalPaginas-1;

}


/* =====================================
   CRIAR ESPAÇO
===================================== */

function criarEspaco(
container,
indice
){

const div=
document.createElement("div");


div.className="espaco";


if(indice>=figurinhas.length){

div.innerHTML=
"<span>+</span>";

container.appendChild(div);

return;

}


const sticker=
figurinhas[indice];


const id=
sticker[0];


const possui=
dados.colecionadas.includes(id);


if(possui){

div.classList.add("colada");


div.innerHTML=`

<div class="figurinhas-coladas">

<div class="emoji">
${sticker[2]}
</div>

<div class="nome">
${sticker[1]}
</div>

<div class="raridade">
${sticker[3]}
</div>

</div>

`;

}else{

div.innerHTML=`

<div class="numero">
#${id}
</div>

`;

}


container.appendChild(div);

}


/* =====================================
   PRÓXIMA PÁGINA
===================================== */

function proximaPagina(){

if(
paginaAtual<
totalPaginas-1
){

paginaAtual++;

renderizarAlbum();

}

}


/* =====================================
   PÁGINA ANTERIOR
===================================== */

function paginaAnterior(){

if(
paginaAtual>0
){

paginaAtual--;

renderizarAlbum();

}

}


/* =====================================
   MOSTRAR PAINEL
===================================== */

function mostrarPainel(tipo){

document.getElementById(
"painelAlbum"
).style.display="none";


document.getElementById(
"painelPacotes"
).style.display="none";


document.getElementById(
"painelCodigos"
).style.display="none";


if(tipo==="album"){

document.getElementById(
"painelAlbum"
).style.display="block";

renderizarAlbum();

}


if(tipo==="pacotes"){

document.getElementById(
"painelPacotes"
).style.display="block";

atualizarPacotes();

}


if(tipo==="codigos"){

document.getElementById(
"painelCodigos"
).style.display="block";

}

}


/* =====================================
   ABRIR PACOTE
===================================== */

function abrirPacote(){

if(
dados.pacotes<=0
){

alert(
"Você não tem pacotes!"
);

return;

}


dados.pacotes--;


const novas=[];


for(
let i=0;
i<5;
i++
){

const sticker=
figurinhas[
Math.floor(
Math.random()*
figurinhas.length
)
];


novas.push(sticker);


if(
!dados.colecionadas.includes(
sticker[0]
)
){

dados.colecionadas.push(
sticker[0]
);

}else{

dados.moedas+=10;

}

}


salvar();


mostrarNovas(
novas
);


atualizarPacotes();

}


/* =====================================
   MOSTRAR NOVAS
===================================== */

function mostrarNovas(novas){

const area=
document.getElementById(
"figurinhasNovas"
);


area.innerHTML="";


novas.forEach(
sticker=>{

const div=
document.createElement("div");


div.className=
"nova-figurinha";


div.innerHTML=`

<div class="emoji">
${sticker[2]}
</div>

<b>
#${sticker[0]}
</b>

<br>

${sticker[1]}

`;

area.appendChild(div);

});


document.getElementById(
"modal"
).classList.add("ativo");

}


/* =====================================
   FECHAR MODAL
===================================== */

function fecharModal(){

document.getElementById(
"modal"
).classList.remove("ativo");

renderizarAlbum();

}


/* =====================================
   CÓDIGOS
===================================== */

function usarCodigo(){

const campo=
document.getElementById(
"codigo"
);


const codigo=
campo.value
.trim()
.toUpperCase();


if(codigo==="ALBUM2026"){

dados.moedas+=100;

alert(
"🎉 +100 moedas!"
);

}


else if(codigo==="PACK5"){

dados.pacotes+=5;

alert(
"🎁 +5 pacotes!"
);

}


else if(codigo==="GOLDEN"){

["009","019","032"]
.forEach(id=>{

if(
!dados.colecionadas.includes(id)
){

dados.colecionadas.push(id);

}

});

alert(
"✨ 3 figurinhas douradas foram liberadas!"
);

}


else{

alert(
"❌ Código inválido!"
);

return;

}


campo.value="";


salvar();

}


/* =====================================
   ATUALIZAR PACOTES
===================================== */

function atualizarPacotes(){

document.getElementById(
"quantidadePacotes"
).textContent=
dados.pacotes;


document.getElementById(
"moedas"
).textContent=
dados.moedas;

}


/* =====================================
   SALVAR
===================================== */

function salvar(){

localStorage.setItem(
"meuAlbum2026",
JSON.stringify(dados)
);


atualizarPacotes();

}


/* =====================================
   INICIALIZAÇÃO
===================================== */

atualizarPacotes();

</script>

</body>
</html>
