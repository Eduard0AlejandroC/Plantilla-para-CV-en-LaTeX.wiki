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
* El ambiente `\begin{experience}...\end{experience}` abre el listado con el encabezado de experiencia y el comando `\jobs{information}` añade el icono de portafolios e imprime la información del argumento.
* El ambiente `\begin{projects}...\end{projects}` abre el listado con el encabezado de proyectos y el comando `\project{information}` añade el icono de proyecto e imprime la información del argumento.
* El ambiente `\begin{knowledges}...\end{knowledges}` abre el listado con el encabezado de conocimientos y el comando `\knowlendge{information}` añade el icono del cerebro e imprime la información del argumento.
* El ambiente `\begin{interest}...\end{interest}` abre el listado con el encabezado de intereses y el comando `\insterest{information}` añade el icono de la palomilla encerrada e imprime la información del argumento.
* Adicionalmente al igual que el comando `\study{arg}` están predefinidos los comandos `\pythonimg,\excelimg,\datacampcourse` que añaden la imagen de la que se menciona y admiten un argumento que acompaña al icono. Yo los uso para enlistar mis certificaciones en el ambiente de `studies`.
* Finalmente, si queda suficiente espacio en la parte derecha. Podemos quitar nuestro nombre de la parte izquierda y usar el comando `\nameheader{nombres}{apellidos}` que imprime en grande nuestros nombres y apellidos como un encabezado del documento. El tamaño de este encabezado se puede editar en modificando el comando `\fontsize{28}{28}` en la definición de `\nameheader`
 
Si se quiere agregar un nuevo tipo de viñeta con imagen como la de python, excel o datacamp, se puede copiar la definición de cualquiera de estos y ser modificada, por ejemplo, para agregar una viñeta de SQL hay que poner la imagen (de preferencia de 10x10 cm) y definir el nuevo comando
`\providecommand{\sqlimg}[1]{
	\vspace{0.1cm}	
	\begin{tabular}{m{0.9cm} m{10.5cm}}\includegraphics[width=0.9cm]{sql.png}&#1\end{tabular}
}`

Al final nuestro CV se vería como sigue

