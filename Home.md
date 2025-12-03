# DOCUMENTACIÓN DEL PROYECTO – PARCHÍS (ARQUITECTURA BLACKBOARD)

(Archivo completo para luego separar en páginas del Wiki)

## 1. Página Principal (Home)
Título del Proyecto


Parchís – Implementación con Arquitectura Blackboard


Nombre del Curso


Arquitectura de Software


Integrantes del Equipo


Nombre completo – ID – Rol
(Agregar tus nombres aquí)


Enlace al Repositorio del Código

(Agregar el enlace aquí)

Descripción Breve del Proyecto


Juego de Parchís desarrollado en Java, aplicando la arquitectura Blackboard. El sistema permite gestionar jugadores, fichas, movimientos, turnos y reglas del juego. Incluye interfaz gráfica, controladores y un módulo central (Blackboard) que coordina todos los componentes.


## 2. Arquitectura del Sistema

### 2.1 Diagrama de Componentes


(Aquí debes añadir tu imagen del diagrama)


### 2.2 Diagrama de Despliegue


### (Aquí debes añadir tu imagen del diagrama)


### 2.3 Descripción del Estilo Arquitectónico Asignado


La arquitectura utilizada en el proyecto es Blackboard.
Este estilo se basa en un espacio de datos central (el Blackboard) donde los componentes especializados depositan y consultan información para resolver un problema colaborativamente.


### 2.4 Aplicación de la Arquitectura Blackboard en el Proyecto


El Blackboard funciona como el estado central del juego: tablero, turnos, posiciones de fichas y reglas.


Los módulos colaboradores (controladores, lógica de movimiento, reglas, validaciones) leen y escriben información en el Blackboard.


El sistema avanza cuando los colaboradores detectan que su condición se cumple y aportan una solución parcial (movimiento válido, captura, salida de base, llegada a meta, etc.).


El flujo del juego es emergente a partir de las contribuciones de los módulos.


### 2.5 Componentes Principales y sus Responsabilidades
Componente	Responsabilidad	Tecnología utilizada
Servidor de Juego (Blackboard)	Mantiene estado del tablero, fichas, turnos, reglas	Java
Cliente	Interfaz gráfica del usuario	Java Swing / JavaFX
Gestor de Partidas	Control de sesiones, estado de partidas	SessionManager.java
Controlador de Juego	Manejo de eventos, coordinación entre vista y modelo	ControladorJuego.java
Motor de Reglas	Verifica movimientos válidos, colisiones, salidas	Java
Módulo de Dado	Genera tiradas aleatorias	Java (Random)

(Puedes añadir o quitar según tu proyecto.)

## 3. Patrones de Diseño Aplicados

### 3.1 Patrón MVC

### 3.1.1 Diagrama UML (Modelo, Vista, Controlador)


(Coloca tu diagrama aquí.)


### 3.1.2 Clases que pertenecen al Modelo

Jugador

Ficha

Tablero

Dado

Partida

Turno

Estado del Blackboard


### 3.1.3 Clases que pertenecen a la Vista

VistaConsola

VistaGrafica

Pantallas y elementos de UI


### 3.1.4 Clases que pertenecen al Controlador

ControladorJuego

ControladorTablero

ControladorTurno


### 3.1.5 Justificación del Patrón MVC

MVC permite separar la lógica del juego, la interfaz gráfica y los controladores.
Esto reduce el acoplamiento, facilita actualizaciones independientes y mejora la mantenibilidad del proyecto.


### 3.2 Patrón Dispatcher (Front Controller)

### 3.2.1 Descripción del Patrón

El Dispatcher controla todas las peticiones desde la vista hacia el sistema.
Centraliza la ejecución de eventos del usuario y decide qué componente debe responder.


### 3.2.2 Ejemplo de Uso

Cuando un jugador hace clic en Lanzar Dado:

La Vista envía la acción al Dispatcher.

El Dispatcher identifica el evento.

El ControladorJuego ejecuta la acción.

El Blackboard se actualiza con el resultado.

La Vista muestra el nuevo estado del juego.



### 3.2.3 Beneficios del Dispatcher

Centralización del flujo

Mayor seguridad al validar acciones

Registro y trazabilidad de movimientos

Manejo uniforme de eventos



## 4. Diseño del Modelo Arquitectónico

### 4.1 Diagrama de Clases UML


(Añadir la imagen del diagrama aquí)

Clases mínimas requeridas:

Jugador

Ficha

Tablero

Dado

Partida

Turno



### 4.2 Atributos y Métodos Clave
Jugador

Atributos: nombre, color, fichas
Métodos: moverFicha(), lanzarDado()

Ficha

Atributos: posición, estado (base, camino, meta)
Métodos: mover(), entrarMeta()

Tablero

Atributos: casillas, zonasSeguras, casas
Métodos: validarMovimiento(), obtenerCasilla()

Dado

Atributos: valor
Métodos: lanzar()

Partida

Atributos: jugadores, turnoActual, estado
Métodos: iniciar(), cambiarTurno(), verificarGanador()

Turno

Atributos: jugadorActual
Métodos: avanzar(), esTurno()

### 4.3 Relaciones entre las clases

Partida contiene Jugadores.

Jugador tiene varias Fichas.

Ficha pertenece a un Jugador.

Tablero gestiona posiciones de Fichas.

Turno controla el jugador actual.

Dado apoya la lógica del turno.



### 4.4 Reglas de negocio implementadas

Una ficha solo sale con un 5.

No se puede mover una ficha que ya está en meta.

Si una ficha cae sobre otra enemiga, la come y la regresa a casa.

En casillas seguras no se pueden capturar fichas.

Si todas las fichas están en meta, el jugador gana.

El turno cambia luego de un movimiento válido.