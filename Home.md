Welcome to the Palabas_Prohibidas wiki!
<h3>Palabras prohibidas</h3></br>
</br>
<p> En esta aplicación se intenta crear el gran juego del tabú a plataforma móvil, para jugar he creado un layout en el cual encontraremos dos fragments:</p></br>

* <b>word_layout</b>:
Aquí encontraremos 6 TextViews, de los cuales una sera la palabra a adivinar y las demas serán prohibidas.</br>
Las palabras se recogen desde una base de datos remota mysql.</br>
* <b>chat_layout</b>:
Un WebView que nos dejara ver la página del chat, que se usará para ver los mensajes.<br/>

Este proyecto tiene varias clases java, entre ellas:<br/>
* <b>Palabras</b>:Extiende un fragment y en el ejecuta el hilo que recoge de la base de datos.
* <b>chat</b>:Extiende un fragment y recoge una url, que es la dirección del chat en la red.

Para poder realizar esta aplicación se ha tenido que implementar y compilar la libreria jdbc.mysql en android y realizar la conexión hacia la página deonde se encuentra la base de datos.<br/>
La conexión la he realizado a través del método AsyncTask.<br/>
Y el chat, que lo tienes en internet, se trata de un de un proyecto en node.js absolutamente anonimo.<br/>

<br/>
<b>Los mayores problemas</b><br/>
Es la conexion a la base de datos remota desde android ya que da muchos errores, por ejemplo, permisos o drivers
