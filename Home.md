<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Home – Proyecto Parchís (Arquitectura Blackboard)</h1>
<h2><strong>Título del Proyecto</strong></h2>
<p><strong>Parchís Multiplayer – Sistema basado en Arquitectura Blackboard</strong></p>
<h2><strong>Curso</strong></h2>
<p>Arquitectura de Software</p>
<h2><strong>Integrantes del equipo</strong></h2>

Nombre Completo | ID | Rol
-- | -- | --
Esther Alicia Félix Gil | 252369| Programador 
Javier Sabdiel Zamudio Corona | 251925| Programador


<hr>
https://github.com/yllass/Proyecto-parchis/wiki/2.-Arquitectura-del-Sistema
<h1>3. Patrones de Diseño Aplicados</h1>
<h2><strong>a. Patrón MVC</strong></h2>
<h3><strong>Diagrama UML sencillo</strong></h3>
<p><em>(Enlaza o sube una imagen con un diagrama simple: Modelo – Vista – Controlador)</em></p>
<h3><strong>¿Qué pertenece al Modelo?</strong></h3>
<ul>
<li>
<p>Jugador</p>
</li>
<li>
<p>Ficha</p>
</li>
<li>
<p>Tablero</p>
</li>
<li>
<p>Dado</p>
</li>
<li>
<p>Casilla</p>
</li>
<li>
<p>Partida</p>
</li>
<li>
<p>Turno</p>
</li>
</ul>
<h3><strong>¿Qué pertenece a la Vista?</strong></h3>
<ul>
<li>
<p>Interfaz gráfica</p>
</li>
<li>
<p>Render del tablero</p>
</li>
<li>
<p>Botones para lanzar dado y mover fichas</p>
</li>
</ul>
<h3><strong>¿Qué pertenece al Controlador?</strong></h3>
<ul>
<li>
<p>ControladorJuego (interpreta movimientos, recibe clics, llama a BlackBoard)</p>
</li>
<li>
<p>ControlShell (administra turnos y ejecución)</p>
</li>
</ul>
<h3><strong>Justificación — ¿Cómo ayuda MVC?</strong></h3>
<ul>
<li>
<p>Separa la lógica de negocio del diseño visual.</p>
</li>
<li>
<p>Permite cambiar la interfaz sin tocar reglas.</p>
</li>
<li>
<p>Reduce acoplamiento entre componentes.</p>
</li>
</ul>
<hr>
<h2><strong>b. Patrón Dispatcher</strong></h2>
<h3><strong>Descripción del Dispatcher / Front Controller</strong></h3>
<p>El Dispatcher recibe todas las solicitudes del usuario y decide qué controlador debe ejecutarse.</p>
<h3><strong>Ejemplo de uso</strong></h3>
<p>"Cuando un jugador hace clic en <strong>Lanzar Dado</strong>, el evento va al <strong>Dispatcher</strong>, quien decide activar KS-Dado, el cual genera un valor y lo registra en el Blackboard. Luego el ControlShell notifica a KS-Reglas para calcular los movimientos permitidos."</p>
<h3><strong>Beneficios</strong></h3>
<ul>
<li>
<p><strong>Centralización:</strong> toda solicitud pasa por un solo punto.</p>
</li>
<li>
<p><strong>Seguridad:</strong> más fácil validar entradas.</p>
</li>
<li>
<p><strong>Trazabilidad:</strong> permite registrar todo lo que pide el usuario.</p>
</li>
</ul>
<hr>
<h1>4. Diseño del Modelo Arquitectónico</h1>
<h2><strong>a. Diagrama de clases UML mínimo</strong></h2>
<p><em>(Aquí colocarás una imagen con las clases: Jugador, Ficha, Tablero, Dado, Partida, Turno)</em></p>
<h2><strong>b. Atributos y métodos clave</strong></h2>
<h3><strong>Clase Jugador</strong></h3>
<ul>
<li>
<p>Atributos: nombre, color, fichas</p>
</li>
<li>
<p>Métodos: <code inline="">moverFicha()</code>, <code inline="">obtenerMovimientos()</code></p>
</li>
</ul>
<h3><strong>Clase Ficha</strong></h3>
<ul>
<li>
<p>Atributos: id, color, posición, estado</p>
</li>
<li>
<p>Métodos: <code inline="">mover()</code>, <code inline="">reset()</code></p>
</li>
</ul>
<h3><strong>Clase Tablero</strong></h3>
<ul>
<li>
<p>Atributos: casillas, rutas por color</p>
</li>
<li>
<p>Métodos: <code inline="">obtenerCasilla()</code>, <code inline="">esSegura()</code>, <code inline="">moverFicha()</code></p>
</li>
</ul>
<h3><strong>Clase Dado</strong></h3>
<ul>
<li>
<p>Atributos: valor actual</p>
</li>
<li>
<p>Métodos: <code inline="">tirar()</code></p>
</li>
</ul>
<h3><strong>Clase Partida</strong></h3>
<ul>
<li>
<p>Atributos: jugadores, turnoActual, tablero, estado</p>
</li>
<li>
<p>Métodos: <code inline="">cambiarTurno()</code>, <code inline="">aplicarMovimiento()</code></p>
</li>
</ul>
<h3><strong>Clase Turno</strong></h3>
<ul>
<li>
<p>Atributos: jugadorActual</p>
</li>
<li>
<p>Métodos: <code inline="">siguiente()</code></p>
</li>
</ul>
<h2><strong>c. Relaciones entre clases</strong></h2>
<ul>
<li>
<p>Partida <strong>compone</strong> Turno</p>
</li>
<li>
<p>Jugador <strong>posee</strong> 4 Fichas</p>
</li>
<li>
<p>Tablero <strong>contiene</strong> múltiples Casillas</p>
</li>
<li>
<p>Ficha <strong>está asociada</strong> al Tablero mediante su posición</p>
</li>
</ul>
<h2><strong>d. Reglas de negocio implementadas</strong></h2>
<ul>
<li>
<p>Una ficha <strong>solo puede salir</strong> con <strong>5</strong> (dependiendo variante).</p>
</li>
<li>
<p>Si una ficha está en <strong>meta</strong>, <strong>no puede moverse</strong>.</p>
</li>
<li>
<p>Si la casilla es <strong>segura</strong>, <strong>no se puede capturar</strong>.</p>
</li>
<li>
<p>Si hay un <strong>bloqueo doble</strong>, ninguna ficha puede pasar.</p>
</li>
<li>
<p>Con un <strong>6</strong>, el jugador repite turno.</p>
</li>
<li>
<p>Con <strong>tres 6 seguidos</strong>, la ficha regresa a casa.</p>
</li>
</ul>
<hr>
<p><em>(Fin del wiki solicitado. Si deseas, puedo generar los diagramas y agregarlos al documento.)</em></p></body></html><!--EndFragment-->
</body>
</html>