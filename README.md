# Trabajo-Programacion-lll
Trabajo de classroom
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Calculadora jQuery</title>
<!-- Librería jQuery -->
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
<style>
body{
font-family: Arial;
text-align: center;
margin-top: 50px;
}
.calculadora{
width: 300px;
margin: auto;
padding: 20px;
border: 2px solid black;
border-radius: 10px;
}
input, select, button{
margin: 10px;
padding: 8px;
width: 80%;
}
#resultado{
font-size: 20px;
margin-top: 15px;
font-weight: bold;
}
</style>
</head>
<body>
<div class="calculadora">
<h2>Calculadora Básica</h2>
<input type="number" id="num1" placeholder="Primer número">
<input type="number" id="num2" placeholder="Segundo número">
<select id="operacion">
<option value="+">Suma</option>
<option value="-">Resta</option>
<option value="*">Multiplicación</option>
<option value="/">División</option>
</select>
<button id="calcular">Calcular</button>
<div id="resultado"></div>
</div>
<script>
$("#calcular").click(function(){
let n1 = parseFloat($("#num1").val());
let n2 = parseFloat($("#num2").val());
let op = $("#operacion").val();
let resultado;
if(op == "+"){
resultado = n1 + n2;
}
else if(op == "-"){
resultado = n1 - n2;
}
else if(op == "*"){
resultado = n1 * n2;
}
else if(op == "/"){
if(n2 == 0){
resultado = "No se puede dividir entre 0";
} else {
resultado = n1 / n2;
}
}
$("#resultado").text("Resultado: " + resultado);
});
</script>
</body>
</html>