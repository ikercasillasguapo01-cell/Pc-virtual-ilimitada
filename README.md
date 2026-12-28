
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Saturn Cloud</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#080d1c;
 color:white;
 font-family:Arial,sans-serif;
 text-align:center;
 padding:25px 15px;
}
.container{
 max-width:430px;
 margin:40px auto;
 background:#121b30;
 padding:25px;
 border-radius:20px;
 border:1px solid #263a60;
}
h1{color:#58a6ff}
input,button{
 width:100%;
 padding:15px;
 margin-top:12px;
 border:0;
 border-radius:10px;
 font-size:16px;
}
input{background:#080d1c;color:white}
button{
 background:#2478ed;
 color:white;
 font-weight:bold;
 cursor:pointer;
}
.result{
 background:#080d1c;
 padding:15px;
 margin-top:15px;
 border-radius:10px;
 overflow-wrap:anywhere;
}
small{color:#9baecb}
</style>
</head>
<body>
<div class="container">
<h1>☁ SATURN CLOUD</h1>
<p>WINDOWS VIRTUAL PC</p>
<p>Acceso de 14 horas</p>

<button onclick="generar()">GENERAR MI ACCESO</button>

<div class="result">
<p>Nombre de PC</p>
<strong id="nombre">---</strong>
<p>Llave de acceso</p>
<strong id="llave">---</strong>
<p>Tiempo de sesión</p>
<h2 id="tiempo">14:00:00</h2>
</div>
<small>Saturn Cloud © 2026</small>
</div>

<script>
let intervalo;

function generar(){
 clearInterval(intervalo);

 const aleatorio=()=>Math.random()
 .toString(36).substring(2,8).toUpperCase();

 document.getElementById("nombre").textContent=
 "SATURN-PC-"+aleatorio();

 document.getElementById("llave").textContent=
 "SAT-"+aleatorio()+"-"+aleatorio();

 let restante=14*60*60;

 function actualizar(){
  let h=Math.floor(restante/3600);
  let m=Math.floor((restante%3600)/60);
  let s=restante%60;

  document.getElementById("tiempo").textContent=
  [h,m,s].map(n=>String(n).padStart(2,"0")).join(":");

  if(restante<=0){
   clearInterval(intervalo);
   document.getElementById("tiempo").textContent="SESIÓN FINALIZADA";
   return;
  }
  restante--;
 }
 actualizar();
 intervalo=setInterval(actualizar,1000);
}
</script>
</body>
</html>
