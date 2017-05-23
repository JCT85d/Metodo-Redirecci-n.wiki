<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="">
    <meta name="author" content="">
    <link rel="icon" href="../../favicon.ico">

<title>Metodo redirección</title>

<!-- Bootstrap core CSS -->
    <link href="css/bootstrap.min.css" rel="stylesheet">

    <!-- IE10 viewport hack for Surface/desktop Windows 8 bug -->
    <link href="css/ie10-viewport-bug-workaround.css" rel="stylesheet">

    <!-- Custom styles for this template -->
    <link href="css/starter-template.css" rel="stylesheet">

    <!-- Just for debugging purposes. Don't actually copy these 2 lines! -->
    <!--[if lt IE 9]><script src="../../assets/js/ie8-responsive-file-warning.js"></script><![endif]-->
    <script src="js/ie-emulation-modes-warning.js"></script>

    <!-- HTML5 shim and Respond.js for IE8 support of HTML5 elements and media queries -->
    <!--[if lt IE 9]>
      <script src="https://oss.maxcdn.com/html5shiv/3.7.2/html5shiv.min.js"></script>
      <script src="https://oss.maxcdn.com/respond/1.4.2/respond.min.js"></script>
    <![endif]-->
</head>

<body>
<div class="franja">
  <div class="container">
     
        <div class="firtslogo">
        <img src="img/juancarlos.png" class="img-responsive"/>
        </div>
        <div class="firtslogo1">
        <div class="col-lg-4"> 
        <div class="candado"><img src="img/candado.png" class="img-responsive"/></div> 
        <div class="pagoseguro"><p>Paga seguro con</p></div>   
        </div>
        <div class="col-lg-8">
        <img src="img/logoplace.png" class="img-responsive"/>
        </div>
        </div>
</div>
</div><!--Cabecera-->
   

<div class="container">
<div class="row row-offcanvas row-offcanvas-right">

<div class="col-xs-12 col-sm-9">

<div class="row">

<div class="tusdatos">
   <div class="circuleuno">
   <img src="img/first.png" class="img-responsive"/></div>
   <div class="textuno">
  
    <p> Resumen de la compra  </p></div>
   </div>
 
</div>  <!--Titulo resumen de compra-->
<div class="row">
   <div class="ref">
   <ul><li>Referencia 42</li><li>Valor a pagar................$135.0000.ooo</li><li>Descripción del pago: Aplicacion para el desorrollo de mediciones de usabilidad</li></ul>
 
   </div>
</div><!--Descripción resumen de compra-->
<div class="row">
  <div class="tusdatos">
   <div class="circuleuno">
   <img src="img/uno.png" class="img-responsive"/></div>
   <div class="textuno">
  
    <p> Tus datos  </p></div>
   </div>
  
</div><!--Titulo "Tus datos"-->
<div class="row">
  <div class="datos">
  <div class="datoperf">
    <img src="img/datos.png" class="img-responsive"/>
  </div>
  <div class="textdatos">
    <p>Pedro Pérez</p><p>pedroperez@micomercio.com</p>
  </div>
  
  </div>
</div><!--Descripción tus datos-->
<div class="row">
  <div class="mediopago">
   <div class="circuleuno">
   <img src="img/dos.png" class="img-responsive"/></div>
   <div class="textuno">
   <p> Selecciona medio de pago  </p>
  </div>
  </div>
</div><!--Titulo "medios de pago"-->
<div class="row">
<div class="cardsother">
      <div class="container">
<p>Tarjetas de credito</p>

      <div class="boxcard">
            <button type="button" class="boton" data-toggle="modal" data-target="#exampleModal" data-whatever="Master Card"> 
             <a data-toggle="tab" href="#stripe"><img src="img/masterweb.png" class="img-responsive"/></a>
          </button>
          
          </div>  
      <div class="boxcard">
             <button type="button" class="boton" data-toggle="modal" data-target="#exampleModal" data-whatever="Visa"><a data-toggle="tab" href="#stripe"><img src="img/visaweb.png" class="img-responsive"/></a>
            </button>
          </div>
      <div class="boxcard">
             <button type="button" class="boton" data-toggle="modal" data-target="#exampleModal" data-whatever="Diners Club"><a data-toggle="tab" href="#stripe"><img src="img/dinersweb-1.png" class="img-responsive"/></a>
            </button>
          </div>
      <div class="boxcard">
             <button type="button" class="boton" data-toggle="modal" data-target="#exampleModal" data-whatever="American Express"><a data-toggle="tab" href="#stripe"><img src="img/americanweb.png" class="img-responsive"/></a>
            </button>
          </div>
    
      </div> 
     
   
         
     
      
      <hr>
      <div class="container"><p>Debito Bancario PSE</p>
      <div class="cardspse3"><a href=""><img src="img/pse2.png" class="img-responsive"/></a></div>
      
      </div>
      
      <hr>
      <div class="container"><p>Pago en efectivo</p>
      <div class="otrosmedios"><a href=""><img src="img/efectivo-1.png" class="img-responsive"/></a></div>
      
      </div>
      <hr>
      <div class="container"><p>Pago en bancos</p>
      <div class="bancos"><a href=""><img src="img/logo_davivienda.png" class="img-responsive"/></a></div>
      <div class="bancos"><a href=""><img src="img/bancolombia.png" class="img-responsive"/></a></div>
      <div class="bancos"><a href=""><img src="img/Banco_de_Bogotá.png" class="img-responsive"/></a></div>
      
      </div>
      <br>
      <br>
</div>
</div><!--cierre row / espacio para tarjetas de credito-->
</div>

<div class="col-xs-6 col-sm-3 sidebar-offcanvas" id="sidebar">
         
          <div class="boxlateral"><p><i>Bienvenidos!</i></p></div>
          <div class="inforihgt"><img src="img/como-funciona.png" class="img-responsive"/></div>
         
        </div><!--canvas-->


</div>
</div>



<br>
<div class="modal fade" id="exampleModal" tabindex="-1" role="dialog" aria-labelledby="exampleModalLabel">
  <div class="modal-dialog" role="document">
    <div class="modal-content">
      <div class="modal-header">
        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">&times;</span></button>
        <h4 class="modal-title" id="exampleModalLabel">New message</h4>
      </div>
      <div class="modal-body">
        <form>
       
          <div class="form-group ">
                                    <label for="cardExpiry"><span class="hidden-xs">Nombres</span></label>
                                    <input type="tel" class="form-control" name="cardExpiry" placeholder="Nombres" autocomplete="cc-exp" required />
                                    
          </div> 
          <div class="form-group ">
                                    <label for="cardExpiry"><span class="hidden-xs">Apellidos</span></label>
                                    <input type="tel" class="form-control" name="cardExpiry" placeholder="Apellidos" autocomplete="cc-exp" required />
                                    
          </div> 
            <div class="form-group ">
                                    <label for="cardExpiry"><span class="hidden-xs">Telefono</span></label>
                                    <input type="tel" class="form-control" name="cardExpiry" placeholder="Telefono" autocomplete="cc-exp" required />
                                    
          </div> 
           <div class="form-group ">
                                    <label for="cardExpiry"><span class="hidden-xs">Email</span></label>
                                    <input type="tel" class="form-control" name="cardExpiry" placeholder="Email" autocomplete="cc-exp" required />
                                    
          </div>                          
          <div class="form-group ">
                                     <label class='control-label'>Codigo de seguridad CVV/CVC</label>
                                     <input autocomplete='off' class='form-control card-cvc' placeholder='ex. 311' size='4' type='text'>
          </div>
          <div class="form-group ">
                                     <label class='control-label'>Fecha de vencimiento</label>
                                     <input class='form-control card-expiry-month' placeholder='MM' size='2' type='text'>
          </div>
          
          <div class="form-group ">
                                    <label for="cardExpiry"><span class="hidden-xs">Numero de tarjeta</span></label>
                                    <input type="tel" class="form-control" name="cardExpiry" placeholder="#" autocomplete="cc-exp" required />
                                    
          </div>                            
                                        
              <div class="control-group">
            <label class="control-label" for="password">Cuotas</label>
            <div class="controls">
              <select class="span3" name="expiry_month" id="expiry_month">
                <option></option>
                <option value="01">01</option>
                <option value="02">02</option>
                <option value="03">03</option>
                <option value="04">04</option>
                <option value="05">05</option>
                <option value="06">06</option>
                <option value="07">07</option>
                <option value="08">08</option>
                <option value="09">09</option>
                <option value="10">10</option>
                <option value="11">11</option>
                <option value="12">12</option>
                <option value="13">13</option>
                <option value="14">14</option>
                <option value="15">15</option>
                <option value="16">16</option>
                <option value="17">17</option>
                <option value="18">18</option>
                <option value="19">19</option>
                <option value="20">20</option>
                <option value="21">21</option>
                <option value="22">22</option>
                <option value="23">23</option>
                <option value="24">24</option>
                <option value="25">25</option>
                <option value="26">26</option>
                <option value="27">27</option>
                <option value="28">28</option>
                <option value="29">29</option>
                <option value="30">30</option>
                <option value="31">31</option>
                <option value="32">32</option>
                <option value="33">33</option>
                <option value="34">34</option>
                <option value="35">35</option>
                <option value="36">36</option>
               
              </select>
             
            </div>
          </div>                          
                                        
                                        
                             
          
        </form>
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-default" data-dismiss="modal">Cambiar</button>
        <button type="button" class="btn btn-success">Pagar</button>
      </div>
    </div>
  </div>
</div><!--post-->
<footer class="footeredit">
<p>Place to Pay &copy; 2017 - Prueba diseñador web</a>.</p>
 <p>
             </p></footer>
    

    <!-- Bootstrap core JavaScript
    ================================================== -->
    <!-- Placed at the end of the document so the pages load faster -->
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
    <script>window.jQuery || document.write('<script src="js/jquery.min.js"><\/script>')</script>
    <script src="js/bootstrap.min.js"></script>
    <!-- IE10 viewport hack for Surface/desktop Windows 8 bug -->
    <script src="js/ie10-viewport-bug-workaround.js"></script>
    <script src="js/offcanvas.js"></script>
    <script src="js/post.js"></script>
        
</body>
</html>

