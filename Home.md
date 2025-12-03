<html>
<body>
<!--StartFragment--><html><head></head><body><h1>1. Página Principal (Home)</h1>
<blockquote>
<p><strong>Aquí debes completar lo que diga: (añadir)</strong></p>
</blockquote>
<h2><strong>1.1 Título del Proyecto</strong></h2>
<p><strong>Parchís Multiplayer – Arquitectura Blackboard</strong></p>
<h2><strong>1.2 Nombre del Curso</strong></h2>
<p><strong>(Añadir aquí el nombre exacto del curso)</strong></p>
<h2><strong>1.3 Integrantes del Equipo</strong></h2>

Nombre Completo | ID | Rol
-- | -- | --
Esther Alicia Félix Gil | 252369 | Programador
Javier Sabdiel Zamudio Corona | 251925 | Programador

<html>
<body>
<!--StartFragment--><h2 data-pm-slice="1 3 []"><strong><span>1.4 Enlace al Repositorio</span></strong></h2><blockquote><p><strong><span>Pega aquí el link del repo de GitHub</span></strong></p></blockquote><h2><strong><span>1.5 Descripción Breve del Proyecto</span></strong></h2><p><span>Este proyecto implementa el juego </span><strong><span>Parchís</span></strong><span> utilizando la </span><strong><span>arquitectura Blackboard</span></strong><span>, donde un repositorio central almacena el estado del juego y varias fuentes de conocimiento procesan la información para determinar reglas, movimientos, interfaz y turnos.</span></p><div><hr></div><h1><span>2. Arquitectura del Sistema</span></h1><p><em><span>(Esta será una página distinta en tu Wiki)</span></em></p><h2><strong><span>2.1 Diagrama de Componentes</span></strong></h2><blockquote><p><strong><span>Añadir imagen del diagrama</span></strong></p></blockquote><h2><strong><span>2.2 Diagrama de Despliegue</span></strong></h2><blockquote><p><strong><span>Añadir imagen del diagrama</span></strong></p></blockquote><h2><strong><span>2.3 Estilo Arquitectónico Asignado</span></strong></h2><p><strong><span>Blackboard</span></strong></p><h2><strong><span>2.4 Explicación del Estilo Arquitectónico y su Aplicación al Proyecto</span></strong></h2><p><span>El estilo </span><strong><span>Blackboard</span></strong><span> organiza al sistema en:</span></p><ul data-spread="false"><li><p><span>Un </span><em><span>Blackboard</span></em><span> que contiene el estado del juego.</span></p></li><li><p><span>Varias </span><em><span>Knowledge Sources</span></em><span> (módulos especializados).</span></p></li><li><p><span>Un </span><em><span>Control Shell</span></em><span> que decide qué módulo se activa según el estado.</span></p></li></ul><h3><span>Aplicado a Parchís:</span></h3><ul data-spread="false"><li><p><strong><span>Blackboard:</span></strong><span> estado del juego (fichas, tablero, turno, dado).</span></p></li><li><p><strong><span>KS-Reglas:</span></strong><span> valida movimientos.</span></p></li><li><p><strong><span>KS-Dado:</span></strong><span> genera tiradas.</span></p></li><li><p><strong><span>KS-Turno:</span></strong><span> cambia turno.</span></p></li><li><p><strong><span>KS-UI:</span></strong><span> comunica acciones desde la vista.</span></p></li><li><p><strong><span>ControlShell:</span></strong><span> coordina qué KS se activa y cuándo.</span></p></li></ul><h2><strong><span>2.5 Componentes y Responsabilidades</span></strong></h2>
Componente | Responsabilidad | Tecnología
-- | -- | --
Servidor de Juego | Gestiona reglas y movimientos | Java
Cliente | Interfaz del jugador | JavaFX / HTML-CSS-JS
Gestor de Partidas | Control de sesiones y estado | SessionManager.java
ControlShell | Coordina ejecución | Java
KS-Reglas | Valida acciones del jugador | Java
KS-Dado | Maneja el dado | Java
KS-UI | Comunicación con usuario | JavaFX

<!--EndFragment-->
</body>
</html>

<hr>
<h1>3. Patrones de Diseño Aplicados</h1>
<p><em>(Página separada en tu Wiki)</em></p>
<h2><strong>3.1 Patrón MVC</strong></h2>
<h3><strong>3.1.1 Diagrama UML</strong></h3>
<blockquote>
<p><strong>Añadir imagen del diagrama Modelo–Vista–Controlador</strong></p>
</blockquote>
<h3><strong>3.1.2 Modelo (Clases del modelo)</strong></h3>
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
<h3><strong>3.1.3 Vista</strong></h3>
<ul>
<li>
<p>Tablero gráfico</p>
</li>
<li>
<p>Ventanas del juego</p>
</li>
<li>
<p>Botones de acciones</p>
</li>
</ul>
<h3><strong>3.1.4 Controlador</strong></h3>
<ul>
<li>
<p>ControladorJuego</p>
</li>
<li>
<p>ControlShell (coordinación)</p>
</li>
</ul>
<h3><strong>3.1.5 Justificación del uso de MVC</strong></h3>
<p>MVC ayuda a:</p>
<ul>
<li>
<p>Separar reglas del diseño visual.</p>
</li>
<li>
<p>Reducir acoplamiento.</p>
</li>
<li>
<p>Facilitar pruebas y mantenimiento.</p>
</li>
</ul>
<hr>
<h2><strong>3.2 Patrón Dispatcher (Front Controller)</strong></h2>
<h3><strong>3.2.1 Descripción del Dispatcher</strong></h3>
<p>Centraliza las peticiones del usuario y las dirige al controlador adecuado.</p>
<h3><strong>3.2.2 Ejemplo (obligatorio)</strong></h3>
<p>"Cuando el jugador hace clic en <strong>Lanzar Dado</strong>, el Dispatcher recibe el evento y activa KS-Dado. Luego el ControlShell evalúa el estado y notifica a KS-Reglas para determinar los movimientos válidos."</p>
<h3><strong>3.2.3 Beneficios</strong></h3>
<ul>
<li>
<p>Centralización</p>
</li>
<li>
<p>Seguridad</p>
</li>
<li>
<p>Trazabilidad</p>
</li>
</ul>
<hr>
<h1>4. Diseño del Modelo Arquitectónico</h1>
<p><em>(Página separada en tu Wiki)</em></p>
<h2><strong>4.1 Diagrama de Clases UML</strong></h2>
<blockquote>
<p><strong>Añadir imagen del diagrama con:</strong> Jugador, Ficha, Tablero, Dado, Partida, Turno</p>
</blockquote>
<h2><strong>4.2 Atributos y Métodos Clave por Clase</strong></h2>
<h3><strong>Jugador</strong></h3>
<ul>
<li>
<p>Atributos: nombre, color, fichas</p>
</li>
<li>
<p>Métodos: moverFicha(), puedeMover()</p>
</li>
</ul>
<h3><strong>Ficha</strong></h3>
<ul>
<li>
<p>Atributos: id, color, posición</p>
</li>
<li>
<p>Métodos: mover(), volverACasa()</p>
</li>
</ul>
<h3><strong>Tablero</strong></h3>
<ul>
<li>
<p>Atributos: casillas, rutas</p>
</li>
<li>
<p>Métodos: obtenerCasilla(), moverFicha()</p>
</li>
</ul>
<h3><strong>Dado</strong></h3>
<ul>
<li>
<p>Atributos: valor</p>
</li>
<li>
<p>Métodos: tirar()</p>
</li>
</ul>
<h3><strong>Partida</strong></h3>
<ul>
<li>
<p>Atributos: jugadores, tablero, turnoActual</p>
</li>
<li>
<p>Métodos: cambiarTurno(), aplicarMovimiento()</p>
</li>
</ul>
<h3><strong>Turno</strong></h3>
<ul>
<li>
<p>Atributos: jugadorActual</p>
</li>
<li>
<p>Métodos: siguiente()</p>
</li>
</ul>
<h2><strong>4.3 Relaciones entre Clases</strong></h2>
<ul>
<li>
<p>Jugador tiene 4 Fichas</p>
</li>
<li>
<p>Tablero contiene Casillas</p>
</li>
<li>
<p>Partida contiene Turno</p>
</li>
<li>
<p>Ficha pertenece a un Jugador</p>
</li>
</ul>
<h2><strong>4.4 Reglas de Negocio Implementadas</strong></h2>
<ul>
<li>
<p>La ficha sale con 5</p>
</li>
<li>
<p>No se mueve si está en meta</p>
</li>
<li>
<p>Casillas seguras no permiten capturas</p>
</li>
<li>
<p>Bloqueo doble no permite pasar</p>
</li>
<li>
<p>Con 6 repite turno</p>
</li>
<li>
<p>Tres 6 seguidos regresan ficha a casa</p>
</li>
</ul>
<hr>
<p><em>(Documento actualizado y listo para separarse por páginas en tu Wiki.)</em></p></body></html><!--EndFragment-->
</body>
</html>