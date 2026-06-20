# -
Nuestro tiempo juntos ❤️💗 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nuestro Tiempo</title>

<style>
body{
    margin:0;
    background:#111;
    color:white;
    font-family:Arial,sans-serif;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    text-align:center;
}

.contenedor{
    padding:20px;
}

h1{
    font-size:2rem;
}

#contador{
    font-size:2.5rem;
    margin-top:20px;
    font-weight:bold;
}
</style>
</head>
<body>

<div class="contenedor">
    <h1>❤️ Tiempo transcurrido desde el 26 de marzo de 2025 ❤️</h1>
    <div id="contador"></div>
</div>

<script>
const fechaInicio = new Date("2025-03-26T00:00:00");

function actualizar(){
    const ahora = new Date();
    const diferencia = ahora - fechaInicio;

    const dias = Math.floor(diferencia / (1000*60*60*24));
    const horas = Math.floor((diferencia/(1000*60*60)) % 24);
    const minutos = Math.floor((diferencia/(1000*60)) % 60);
    const segundos = Math.floor((diferencia/1000) % 60);

    document.getElementById("contador").innerHTML =
        `${dias} días<br>
         ${horas} horas<br>
         ${minutos} minutos<br>
         ${segundos} segundos`;
}

actualizar();
setInterval(actualizar, 1000);
</script>

</body>
</html>
