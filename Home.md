<!DOCTYPE html>
<html lang="en">
<head>
<meta name="yandex-verification" content="d30870d738e58186" />
<meta charset="UTF-8">
    <link rel="STYLESHEET" type="text/css" href="estilo.css">
</head>
<body>
    <div id="container">
        <div id="header">
        <h1><a href="" title="Manual">
        <span>Sistema Escolar</span></a></h1>
        </div>
        <ul id="nav">
            <li class="current"><a href="Menu.html">Estudiantes</a></li>
            <li><a href="Menu2.Html" >Profesores</a></li>
            <li><a href="Menu3.Html" >Materias</a></li>
            <li><a href="Menu4.Html" >Grupos</a></li>
        </ul>
        <div id="main">
        <center><h2>Gestion de estudiantes</h2></center>
        <hr>
        <h3 id="Aquel"></h3>
        <blockquote>
        <html>
        <head>
        <body background-color="Green">
        <form name="frmOperadores">
        <FIELDSET>
        <Legend><h3>Introduce los datos del estudiante</h3></legend>
            <table>
                <tr class="head">
                    <td>Clave</td>
                    <td>Nombre</td>
                    <td>Apellido paterno</td>
                    <td>Apellido materno</td>
                    <td>Direccion</td>
                    <td>Telefono</td>
                    <td colspan="2">Acción</td>
                </tr>
                <tbody id="tablaRepartidor"></tbody>
            </table>
            <input type="text" placeholder="Clave" id="clave"></br></br>
            <input type="text" placeholder="Nombre" id="nombre"></br></br>
            <input type="text" placeholder="Apellido paterno" id="apellidop"></br></br>
            <input type="text" placeholder="Apellido materno" id="apellidom"></br></br>
            <input type="text" placeholder="Direccion" id="direccion"></br></br>
            <input type="text" placeholder="Telefono" id="telefono"></br></br>
            <input id="botonRegistrar" type="button" value="Registrar" onclick="insertTask()">
            <input id="botonModificar" type="button" value="Modificar" onclick="actualizarRegistro()">
        </blockquote>
        </div>
        <div id ="footer">
        <h3>Pie de pagina</h3>
        <p>
        Elaborado por: Israel Figueroa de la Cruz 
        </p>
        </div>
        </div>  
</body>
</html>