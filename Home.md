<html>
<body>
<!--StartFragment--><h1 data-start="263" data-end="333"><strong data-start="265" data-end="331">DOCUMENTACIÓN DEL PROYECTO – PARCHÍS (ARQUITECTURA BLACKBOARD)</strong></h1>
<p data-start="334" data-end="393"><em data-start="334" data-end="393">(Archivo completo para luego separar en páginas del Wiki)</em></p>
<hr data-start="395" data-end="398">
<h1 data-start="400" data-end="432"><strong data-start="402" data-end="432">1. Página Principal (Home)</strong></h1>
<h2 data-start="434" data-end="462"><strong data-start="437" data-end="460">Título del Proyecto</strong></h2>
<p data-start="463" data-end="515">Parchís – Implementación con Arquitectura Blackboard</p>
<h2 data-start="517" data-end="542"><strong data-start="520" data-end="540">Nombre del Curso</strong></h2>
<p data-start="543" data-end="567">Arquitectura de Software</p>
<h2 data-start="569" data-end="600"><strong data-start="572" data-end="598">Integrantes del Equipo</strong></h2>
<ul data-start="601" data-end="660">
<li data-start="601" data-end="660">
<p data-start="603" data-end="660">Nombre completo – ID – Rol<br data-start="629" data-end="632">
<em data-start="632" data-end="660">(Agregar tus nombres aquí)</em></p>
</li>
</ul>
<h2 data-start="662" data-end="703"><strong data-start="665" data-end="701">Enlace al Repositorio del Código</strong></h2>
<p data-start="704" data-end="730"><em data-start="704" data-end="730">(Agregar el enlace aquí)</em></p>
<h2 data-start="732" data-end="771"><strong data-start="735" data-end="769">Descripción Breve del Proyecto</strong></h2>
<p data-start="772" data-end="1045">Juego de Parchís desarrollado en Java, aplicando la arquitectura Blackboard. El sistema permite gestionar jugadores, fichas, movimientos, turnos y reglas del juego. Incluye interfaz gráfica, controladores y un módulo central (Blackboard) que coordina todos los componentes.</p>
<hr data-start="1047" data-end="1050">
<h1 data-start="1052" data-end="1085"><strong data-start="1054" data-end="1085">2. Arquitectura del Sistema</strong></h1>
<h2 data-start="1087" data-end="1123"><strong data-start="1090" data-end="1121">2.1 Diagrama de Componentes</strong></h2>
<p data-start="1124" data-end="1168"><em data-start="1124" data-end="1168">(Aquí debes añadir tu imagen del diagrama)</em></p>
<h2 data-start="1170" data-end="1205"><strong data-start="1173" data-end="1203">2.2 Diagrama de Despliegue</strong></h2>
<p data-start="1206" data-end="1250"><em data-start="1206" data-end="1250">(Aquí debes añadir tu imagen del diagrama)</em></p>
<h2 data-start="1252" data-end="1311"><strong data-start="1255" data-end="1309">2.3 Descripción del Estilo Arquitectónico Asignado</strong></h2>
<p data-start="1312" data-end="1556">La arquitectura utilizada en el proyecto es <strong data-start="1356" data-end="1370">Blackboard</strong>.<br data-start="1371" data-end="1374">
Este estilo se basa en un espacio de datos central (el Blackboard) donde los componentes especializados depositan y consultan información para resolver un problema colaborativamente.</p>
<h2 data-start="1558" data-end="1626"><strong data-start="1561" data-end="1624">2.4 Aplicación de la Arquitectura Blackboard en el Proyecto</strong></h2>
<ul data-start="1627" data-end="2138">
<li data-start="1627" data-end="1739">
<p data-start="1629" data-end="1739">El <strong data-start="1632" data-end="1646">Blackboard</strong> funciona como el estado central del juego: tablero, turnos, posiciones de fichas y reglas.</p>
</li>
<li data-start="1740" data-end="1875">
<p data-start="1742" data-end="1875">Los módulos colaboradores (controladores, lógica de movimiento, reglas, validaciones) leen y escriben información en el Blackboard.</p>
</li>
<li data-start="1876" data-end="2057">
<p data-start="1878" data-end="2057">El sistema avanza cuando los colaboradores detectan que su condición se cumple y aportan una solución parcial (movimiento válido, captura, salida de base, llegada a meta, etc.).</p>
</li>
<li data-start="2058" data-end="2138">
<p data-start="2060" data-end="2138">El flujo del juego es emergente a partir de las contribuciones de los módulos.</p>
</li>
</ul>
<h2 data-start="2140" data-end="2198"><strong data-start="2143" data-end="2198">2.5 Componentes Principales y sus Responsabilidades</strong></h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Componente | Responsabilidad | Tecnología utilizada
-- | -- | --
Servidor de Juego (Blackboard) | Mantiene estado del tablero, fichas, turnos, reglas | Java
Cliente | Interfaz gráfica del usuario | Java Swing / JavaFX
Gestor de Partidas | Control de sesiones, estado de partidas | SessionManager.java
Controlador de Juego | Manejo de eventos, coordinación entre vista y modelo | ControladorJuego.java
Motor de Reglas | Verifica movimientos válidos, colisiones, salidas | Java
Módulo de Dado | Genera tiradas aleatorias | Java (Random)

</div></div>
<p data-start="2807" data-end="2852"><em data-start="2807" data-end="2852">(Puedes añadir o quitar según tu proyecto.)</em></p>
<hr data-start="2854" data-end="2857">
<h1 data-start="2859" data-end="2896"><strong data-start="2861" data-end="2896">3. Patrones de Diseño Aplicados</strong></h1>
<h2 data-start="2898" data-end="2919"><strong data-start="2901" data-end="2919">3.1 Patrón MVC</strong></h2>
<h3 data-start="2921" data-end="2978"><strong data-start="2925" data-end="2976">3.1.1 Diagrama UML (Modelo, Vista, Controlador)</strong></h3>
<p data-start="2979" data-end="3007"><em data-start="2979" data-end="3007">(Coloca tu diagrama aquí.)</em></p>
<h3 data-start="3009" data-end="3056"><strong data-start="3013" data-end="3054">3.1.2 Clases que pertenecen al Modelo</strong></h3>
<ul data-start="3057" data-end="3145">
<li data-start="3057" data-end="3068">
<p data-start="3059" data-end="3068">Jugador</p>
</li>
<li data-start="3069" data-end="3078">
<p data-start="3071" data-end="3078">Ficha</p>
</li>
<li data-start="3079" data-end="3090">
<p data-start="3081" data-end="3090">Tablero</p>
</li>
<li data-start="3091" data-end="3099">
<p data-start="3093" data-end="3099">Dado</p>
</li>
<li data-start="3100" data-end="3111">
<p data-start="3102" data-end="3111">Partida</p>
</li>
<li data-start="3112" data-end="3121">
<p data-start="3114" data-end="3121">Turno</p>
</li>
<li data-start="3122" data-end="3145">
<p data-start="3124" data-end="3145">Estado del Blackboard</p>
</li>
</ul>
<h3 data-start="3147" data-end="3195"><strong data-start="3151" data-end="3193">3.1.3 Clases que pertenecen a la Vista</strong></h3>
<ul data-start="3196" data-end="3259">
<li data-start="3196" data-end="3212">
<p data-start="3198" data-end="3212">VistaConsola</p>
</li>
<li data-start="3213" data-end="3229">
<p data-start="3215" data-end="3229">VistaGrafica</p>
</li>
<li data-start="3230" data-end="3259">
<p data-start="3232" data-end="3259">Pantallas y elementos de UI</p>
</li>
</ul>
<h3 data-start="3261" data-end="3313"><strong data-start="3265" data-end="3311">3.1.4 Clases que pertenecen al Controlador</strong></h3>
<ul data-start="3314" data-end="3376">
<li data-start="3314" data-end="3334">
<p data-start="3316" data-end="3334">ControladorJuego</p>
</li>
<li data-start="3335" data-end="3357">
<p data-start="3337" data-end="3357">ControladorTablero</p>
</li>
<li data-start="3358" data-end="3376">
<p data-start="3360" data-end="3376">ControladorTurno</p>
</li>
</ul>
<h3 data-start="3378" data-end="3422"><strong data-start="3382" data-end="3420">3.1.5 Justificación del Patrón MVC</strong></h3>
<p data-start="3423" data-end="3616">MVC permite separar la lógica del juego, la interfaz gráfica y los controladores.<br data-start="3504" data-end="3507">
Esto reduce el acoplamiento, facilita actualizaciones independientes y mejora la mantenibilidad del proyecto.</p>
<hr data-start="3618" data-end="3621">
<h2 data-start="3623" data-end="3670"><strong data-start="3626" data-end="3670">3.2 Patrón Dispatcher (Front Controller)</strong></h2>
<h3 data-start="3672" data-end="3710"><strong data-start="3676" data-end="3708">3.2.1 Descripción del Patrón</strong></h3>
<p data-start="3711" data-end="3876">El Dispatcher controla todas las peticiones desde la vista hacia el sistema.<br data-start="3787" data-end="3790">
Centraliza la ejecución de eventos del usuario y decide qué componente debe responder.</p>
<h3 data-start="3878" data-end="3908"><strong data-start="3882" data-end="3906">3.2.2 Ejemplo de Uso</strong></h3>
<p data-start="3909" data-end="3956">Cuando un jugador hace clic en <strong data-start="3940" data-end="3955">Lanzar Dado</strong>:</p>
<ol data-start="3958" data-end="4184">
<li data-start="3958" data-end="4002">
<p data-start="3961" data-end="4002">La Vista envía la acción al Dispatcher.</p>
</li>
<li data-start="4003" data-end="4043">
<p data-start="4006" data-end="4043">El Dispatcher identifica el evento.</p>
</li>
<li data-start="4044" data-end="4087">
<p data-start="4047" data-end="4087">El ControladorJuego ejecuta la acción.</p>
</li>
<li data-start="4088" data-end="4137">
<p data-start="4091" data-end="4137">El Blackboard se actualiza con el resultado.</p>
</li>
<li data-start="4138" data-end="4184">
<p data-start="4141" data-end="4184">La Vista muestra el nuevo estado del juego.</p>
</li>
</ol>
<h3 data-start="4186" data-end="4227"><strong data-start="4190" data-end="4225">3.2.3 Beneficios del Dispatcher</strong></h3>
<ul data-start="4228" data-end="4368">
<li data-start="4228" data-end="4256">
<p data-start="4230" data-end="4256">Centralización del flujo</p>
</li>
<li data-start="4257" data-end="4296">
<p data-start="4259" data-end="4296">Mayor seguridad al validar acciones</p>
</li>
<li data-start="4297" data-end="4339">
<p data-start="4299" data-end="4339">Registro y trazabilidad de movimientos</p>
</li>
<li data-start="4340" data-end="4368">
<p data-start="4342" data-end="4368">Manejo uniforme de eventos</p>
</li>
</ul>
<hr data-start="4370" data-end="4373">
<h1 data-start="4375" data-end="4416"><strong data-start="4377" data-end="4416">4. Diseño del Modelo Arquitectónico</strong></h1>
<h2 data-start="4418" data-end="4453"><strong data-start="4421" data-end="4451">4.1 Diagrama de Clases UML</strong></h2>
<p data-start="4454" data-end="4492"><em data-start="4454" data-end="4492">(Añadir la imagen del diagrama aquí)</em></p>
<p data-start="4494" data-end="4520">Clases mínimas requeridas:</p>
<ul data-start="4521" data-end="4585">
<li data-start="4521" data-end="4532">
<p data-start="4523" data-end="4532">Jugador</p>
</li>
<li data-start="4533" data-end="4542">
<p data-start="4535" data-end="4542">Ficha</p>
</li>
<li data-start="4543" data-end="4554">
<p data-start="4545" data-end="4554">Tablero</p>
</li>
<li data-start="4555" data-end="4563">
<p data-start="4557" data-end="4563">Dado</p>
</li>
<li data-start="4564" data-end="4575">
<p data-start="4566" data-end="4575">Partida</p>
</li>
<li data-start="4576" data-end="4585">
<p data-start="4578" data-end="4585">Turno</p>
</li>
</ul>
<h2 data-start="4587" data-end="4623"><strong data-start="4590" data-end="4623">4.2 Atributos y Métodos Clave</strong></h2>
<h3 data-start="4625" data-end="4642"><strong data-start="4629" data-end="4640">Jugador</strong></h3>
<p data-start="4643" data-end="4713">Atributos: nombre, color, fichas<br data-start="4675" data-end="4678">
Métodos: moverFicha(), lanzarDado()</p>
<h3 data-start="4715" data-end="4730"><strong data-start="4719" data-end="4728">Ficha</strong></h3>
<p data-start="4731" data-end="4812">Atributos: posición, estado (base, camino, meta)<br data-start="4779" data-end="4782">
Métodos: mover(), entrarMeta()</p>
<h3 data-start="4814" data-end="4831"><strong data-start="4818" data-end="4829">Tablero</strong></h3>
<p data-start="4832" data-end="4921">Atributos: casillas, zonasSeguras, casas<br data-start="4872" data-end="4875">
Métodos: validarMovimiento(), obtenerCasilla()</p>
<h3 data-start="4923" data-end="4937"><strong data-start="4927" data-end="4935">Dado</strong></h3>
<p data-start="4938" data-end="4974">Atributos: valor<br data-start="4954" data-end="4957">
Métodos: lanzar()</p>
<h3 data-start="4976" data-end="4993"><strong data-start="4980" data-end="4991">Partida</strong></h3>
<p data-start="4994" data-end="5092">Atributos: jugadores, turnoActual, estado<br data-start="5035" data-end="5038">
Métodos: iniciar(), cambiarTurno(), verificarGanador()</p>
<h3 data-start="5094" data-end="5109"><strong data-start="5098" data-end="5107">Turno</strong></h3>
<p data-start="5110" data-end="5166">Atributos: jugadorActual<br data-start="5134" data-end="5137">
Métodos: avanzar(), esTurno()</p>
<h2 data-start="5168" data-end="5208"><strong data-start="5171" data-end="5206">4.3 Relaciones entre las clases</strong></h2>
<ul data-start="5209" data-end="5434">
<li data-start="5209" data-end="5242">
<p data-start="5211" data-end="5242">Partida <em data-start="5219" data-end="5229">contiene</em> Jugadores.</p>
</li>
<li data-start="5243" data-end="5277">
<p data-start="5245" data-end="5277">Jugador <em data-start="5253" data-end="5260">tiene</em> varias Fichas.</p>
</li>
<li data-start="5278" data-end="5313">
<p data-start="5280" data-end="5313">Ficha <em data-start="5286" data-end="5297">pertenece</em> a un Jugador.</p>
</li>
<li data-start="5314" data-end="5358">
<p data-start="5316" data-end="5358">Tablero <em data-start="5324" data-end="5334">gestiona</em> posiciones de Fichas.</p>
</li>
<li data-start="5359" data-end="5398">
<p data-start="5361" data-end="5398">Turno <em data-start="5367" data-end="5377">controla</em> el jugador actual.</p>
</li>
<li data-start="5399" data-end="5434">
<p data-start="5401" data-end="5434">Dado <em data-start="5406" data-end="5413">apoya</em> la lógica del turno.</p>
</li>
</ul>
<h2 data-start="5436" data-end="5480"><strong data-start="5439" data-end="5478">4.4 Reglas de negocio implementadas</strong></h2>
<ul data-start="5481" data-end="5800">
<li data-start="5481" data-end="5518">
<p data-start="5483" data-end="5518">Una ficha solo sale con un <strong data-start="5510" data-end="5515">5</strong>.</p>
</li>
<li data-start="5519" data-end="5571">
<p data-start="5521" data-end="5571">No se puede mover una ficha que ya está en meta.</p>
</li>
<li data-start="5572" data-end="5641">
<p data-start="5574" data-end="5641">Si una ficha cae sobre otra enemiga, la come y la regresa a casa.</p>
</li>
<li data-start="5642" data-end="5695">
<p data-start="5644" data-end="5695">En casillas seguras no se pueden capturar fichas.</p>
</li>
<li data-start="5696" data-end="5751">
<p data-start="5698" data-end="5751">Si todas las fichas están en meta, el jugador gana.</p>
</li>
<li data-start="5752" data-end="5800">
<p data-start="5754" data-end="5800">El turno cambia luego de un movimiento válido.</p></li></ul><!--EndFragment-->
</body>
</html>