Mi plantilla para CV esta dividida en dos secciones del diferente ancho: 

* La parte izquierda (con color) que contiene la información personal, algunas distinciones y un itemize para poner información variada.
* La parte derecha (blanco) que contiene la información académica, experiencia laboral, conocimientos e intereses.

Aunque el orden en que se pongan es irrelevante, estos elementos no son simplemente intercambiables entre la columna puesto que el código no es dinámico pues los anchos para el texto esta fijo según la columna que corresponden.

En el preámbulo del script se definen los siguientes comandos:
* `\definecolor{colorcito}{RGB}{r,g,b}` que define el color de la barra izquierda.
* `\backgroundsetup{paramtros}` que define la imagen de fondo y su transparencia
* `\AddToShipoutPictureBG*{paramtros}` el imprime la barra de color, en los parámetros se define el tamaño de la barra `\rule{0.37\paperwidth}{\paperheight}` y el color de la barra `\color{colorcito}`
* `\profilephoto{name_image}` que asigna la imagen de perfil de nuestro CV.