Este error es muy común cuando se utiliza bootstrap con su sistema de grids y puede acarrear muchos dolores de cabeza si no se tiene plena conciencia de como funciona. 

El error: 

El eje X del navegador se comporta como si algún contenedor estuviera definido con un width mayor a la resolución de la pantalla en la que se observa el documento. 

¿Por qué pasa? 
Como ya deberían de saber, bootstrap es un _framework_ o marco de trabajo para la consistencia de sitios web en cuanto a diseño y ciertas funcionalidades. 
Existen dos tipos de clases para organizar contenedores muy importantes y por las cuales este error aparece; **row** y **container**  estas dos clases definen muchos criterios para visualizar contenido de manera organizada. Entre esos criterios están los selectores de css **padding** y **width** además de estas dos formas de organización existen otras clases que debemos entender muy bien y pertenecen al sistema de grids de bootstrap:

col-lg-1
col-md-n
etc... 

Estas clases también tienen una definición de **padding** y **width** 

cuando tenemos:

`<div class="container">
     <div class="row">
         <div class="col-lg-12">
             Contenido
         </div>
     </div>
</div>
`

Aparte de ser sumamente redundante causa un conflicto en los selectores definidos haciendo que el padding definido del col-xx-n sobrepase los limites del **padding** definido en row

la forma correcta de usar el sistema de grids es:

`<div class="container">
         <div class="col-lg-12">
             Contenido
     </div>
</div>
`
Suprimimos el contenedor con la clase **row** porque no nos sirve de nada tenerlo definido siendo que el sistema de grids ya se ordena por filas y columnas.

Y así es como se soluciona ese error, como se puede prevenir y de donde sale. Como ultima recomendación les digo que es muy importante saber bien CSS antes de usar frameworks como bootstrap. 

Felices lineas de código :+1:   