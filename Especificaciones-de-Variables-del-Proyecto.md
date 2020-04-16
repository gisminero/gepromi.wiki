Las  variables deben contener  solo  letras  minúsculas, usar separadores  de  guión  bajo  y  tener un nombre  razonable  para  indicar su  propósito  y  contenido. Las  variables  muy  cortas, que  no  son de  palabras, solo  deben  usarse como  iteradores  en  los bucles  for (). 

INCORRECTO: 

$j =  'foo';          //  letras simples  solo  para  for()  y  otros  loops 
         
$Str                 //  No  colocar mayusculas  al  inicio  en las variables    
  
$bufferedText         // No  delimiter  palabras con  mayusculas en  medio  de  la  variale       
    
$groupid                //  Para  agrupar dos  palabras usar  guion  bajo

$nombre_de_ultima_ciudad_usada        //  Demasiado  larga 

CORRECTO:

 for ($j =  0;  $j <  10;  $j++)

 $str

 $buffer 

 $group_id

 $ultima_ciudad 
