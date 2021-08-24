Mi plantilla para CV esta dividida en dos secciones del diferente ancho: 

* La parte izquierda (con color) que contiene la información personal, algunas distinciones y un itemize para poner información variada.
* La parte derecha (blanco) que contiene la información académica, experiencia laboral, conocimientos e intereses.

Aunque el orden en que se pongan es irrelevante, estos elementos no son simplemente intercambiables entre la columna puesto que el código no es dinámico pues los anchos para el texto esta fijo según la columna que corresponden.

En el preámbulo del script se definen los siguientes comandos:
* El argumento del package babel funciona en ingles o español, dependiendo del idioma los encabezados de la parte de la derecha estarán en el idioma solicitado a babel.
* `\definecolor{colorcito}{RGB}{r,g,b}` que define el color de la barra izquierda.
* `\backgroundsetup{paramtros}` que define la imagen de fondo y su transparencia
* `\AddToShipoutPictureBG*{paramtros}` el imprime la barra de color, en los parámetros se define el tamaño de la barra `\rule{0.37\paperwidth}{\paperheight}` y el color de la barra `\color{colorcito}`
* `\profilephoto{name_image}` que asigna la imagen de perfil de nuestro CV.
* `\divisionrule` simplemente imprime la división blanca entre listados de la parte izquierda.
* `\personal{arg}` imprime el icono que uso para escribir mi nombre.
* `\birthday` imprime el icono que uso para escribir mi fecha de nacimiento.
* `\location` imprime el icono que uso para escribir el lugar donde resido actualmente.
* `\mail` imprime el icono que uso para escribir mi email. Este comando esta referenciado con hyperref.
* `\celphone` imprime el icono que uso para escribir mi número de móvil.
* `\acknowledgment` imprime el icono que uso para escribir algún premio o distinción.
* `\datacamp` imprime el icono de datacamp con el tamaño adecuado para que sea insertado en la parte izquierda.
* `\good` imprimen el icono circular con una palomilla con el tamaño adecuado para que sea insertado en la parte izquierda.
* `` imprime el icono que uso para escribir algún premio o distinción.
* El ambiente `\begin{studies}...\end{studies}` abre el listado con el encabezado de estudios y el comando `\study{information}` añade el icono de libro e imprime la información del argumento.
* `\acknowledgment` imprime el icono que uso para escribir algún premio o distinción.
* `\acknowledgment` imprime el icono que uso para escribir algún premio o distinción.

