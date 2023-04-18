Welcome to the gleaksoft wiki!
<!-- Esto es el panel principal del Administrador -->
<?php

include('app/config.php');
include('layout/admin/datos_usuario_sesion.php');

    session_start();
    if(isset($_SESSION['usuario_sesion'])){
      
        ?>
            <!DOCTYPE html>
            <html lang="es">
            <head>
                <?php  include('layout/admin/head.php');?>
            </head>
            <body class="hold-transition sidebar-mini">
            <div class="wrapper">
              <!-- MESta parte esta en menu.php-->
              <?php  include('layout/admin/menu.php');?>

                <div class="content-wrapper">

                  <h1>Bienvenido Administrador</h1>


                  <?php 
    include("./CRUD/conexion.php");
    $con=conectar();

    $sql="SELECT *  FROM alumno";
    $query=mysqli_query($con,$sql);
?>
<!DOCTYPE html>
<html lang="en">
    <head>
        <title> Ingreso Y Salida de Vehiculos</title>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <link href="css/style.css" rel="stylesheet">
        <link href="./css/bootstrap.min.css" rel="stylesheet" integrity="sha384-giJF6kkoqNQ00vy+HMDP7azOuL0xtbfIcaT9wjKHr8RbDVddVHyTfAAsrekwKmP1" crossorigin="anonymous">
        <h2>INGRESO Y SALIDA DE VEHICULOS    </h2>
    </head>
    <body>
     
            <div class="container mt-5">
                    <div class="row"> 
                        
                        <div class="col-md-3">
                            <h3>Ingrese datos Entrada</h3>
                                <form action="insertar.php" method="POST">

                                    <input type="text" class="form-control mb-3" name="cod_estudiante" placeholder="Codigo Automovil">
                                    <input type="text" class="form-control mb-3" name="dni" placeholder="Placa Auto ejm: xxxx-klm">
                                    <input type="text" class="form-control mb-3" name="nombres" placeholder="Nombre Cliente">
                                    <input type="text" class="form-control mb-3" name="apellidos" placeholder="Apellido Cliente">
                                    
                                    <input type="submit" class="btn btn-primary" value="Registrar">
                                </form>
                        </div>

                        <div class="col-md-8">
                            <table class="table" >
                                <thead class="table-success table-striped" >
                                    <tr>
                                        <th>Codigo</th>
                                        <th>Placa</th>
                                        <th>Nombres</th>
                                        <th>Apellidos</th>
                                        <th></th>
                                        <th></th>
                                    </tr>
                                </thead>

                                <tbody>
                                        <?php
                                            while($row=mysqli_fetch_array($query)){
                                        ?>
                                            <tr>
                                                <th><?php  echo $row['cod_estudiante']?></th>
                                                <th><?php  echo $row['dni']?></th>
                                                <th><?php  echo $row['nombres']?></th>
                                                <th><?php  echo $row['apellidos']?></th>    
                                                <th><a href="./CRUD/actualizar.php?id=<?php echo $row['cod_estudiante'] ?>" class="btn btn-info">Editar</a></th>
                                                <th><a href="./CRUD/delete.php?id=<?php echo $row['cod_estudiante'] ?>" class="btn btn-danger">Salida</a></th>                                        
                                            </tr>
                                        <?php 
                                            }
                                        ?>
                                </tbody>
                            </table>
                        </div>
                    </div>  
            </div>
    </body>
</html>

