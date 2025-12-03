# 1. Página Principal (Home)









## Título del Proyecto
Parchís – Implementación con Arquitectura Blackboard

## Nombre del Curso
Arquitectura de Software

## Integrantes del Equipo
- Nombre completo – ID – Rol
(Agregar aquí)

## Enlace al Repositorio del Código
(Agregar aquí)

## Descripción Breve del Proyecto
Juego de Parchís desarrollado en Java, utilizando el estilo arquitectónico Blackboard. El sistema administra jugadores, fichas, turnos y reglas a través de un módulo central, además de incluir interfaz gráfica y controladores independientes.

md
Copiar código
# 2. Arquitectura del Sistema

## 2.1 Diagrama de Componentes
(Añadir imagen aquí)

## 2.2 Diagrama de Despliegue
(Añadir imagen aquí)

## 2.3 Descripción del Estilo Arquitectónico Asignado
El proyecto utiliza la arquitectura Blackboard. Este estilo se basa en un espacio central de datos (Blackboard) donde diversos módulos colaboran depositando información parcial para resolver un problema.

## 2.4 Aplicación del Estilo Arquitectónico al Proyecto
- El Blackboard mantiene el estado del juego: tablero, fichas, turnos, y reglas.
- Los módulos colaboradores interpretan los datos y realizan operaciones (validar movimiento, aplicar reglas, actualizar posiciones).
- El flujo no es secuencial, sino colaborativo según el estado del Blackboard.

## 2.5 Componentes Principales y Responsabilidades

| Componente | Responsabilidad | Tecnología utilizada |
|-----------|------------------|----------------------|
| Servidor de Juego (Blackboard) | Estado global del juego | Java |
| Cliente | Interfaz gráfica de usuario | Java Swing / JavaFX |
| Gestor de Partidas | Sesiones, estado de partidas | SessionManager.java |
| Controlador de Juego | Manejo de eventos | ControladorJuego.java |
| Motor de Reglas | Validación de reglas del Parchís | Java |
| Módulo de Dado | Generación de tiradas | Random |

md
Copiar código
# 3. Patrones de Diseño Aplicados

## 3.1 Patrón MVC

### 3.1.1 Diagrama UML
(Añadir imagen aquí)

### 3.1.2 Clases del Modelo
- Jugador
- Ficha
- Tablero
- Dado
- Partida
- Turno
- Estado central (Blackboard)

### 3.1.3 Clases de la Vista
- VistaConsola
- VistaGrafica
- Pantallas de UI

### 3.1.4 Clases del Controlador
- ControladorJuego
- ControladorTurno
- ControladorTablero

### 3.1.5 Justificación del Uso de MVC
El patrón MVC separa la lógica, la interfaz y el control. Reduce acoplamiento, mejora la mantenibilidad y permite modificar partes del sistema sin afectar otras.

## 3.2 Patrón Dispatcher (Front Controller)

### 3.2.1 Descripción
El Dispatcher centraliza todas las acciones del usuario desde la vista, decidiendo qué controlador maneja cada evento.

### 3.2.2 Ejemplo de Uso
Cuando un jugador presiona “Lanzar Dado”:
1. La Vista envía el evento al Dispatcher.
2. El Dispatcher identifica la acción.
3. Llama a ControladorJuego.
4. Se actualiza el Blackboard.
5. La Vista se actualiza con la nueva información.

### 3.2.3 Beneficios
- Centralización
- Seguridad
- Control de acciones
- Trazabilidad

md
Copiar código
# 4. Diseño del Modelo Arquitectónico

## 4.1 Diagrama de Clases UML
(Agregar imagen)

## 4.2 Atributos y Métodos Clave

### Jugador
Atributos: nombre, color, fichas  
Métodos: moverFicha(), lanzarDado()

### Ficha
Atributos: posición, estado  
Métodos: mover(), entrarMeta()

### Tablero
Atributos: casillas, zonasSeguras  
Métodos: validarMovimiento(), obtenerCasilla()

### Dado
Atributos: valor  
Métodos: lanzar()

### Partida
Atributos: jugadores, turnoActual  
Métodos: iniciar(), cambiarTurno(), verificarGanador()

### Turno
Atributos: jugadorActual  
Métodos: avanzar(), esTurno()

## 4.3 Relaciones Entre Clases
- Partida contiene Jugadores.
- Jugador tiene Fichas.
- Ficha pertenece a Jugador.
- Tablero contiene posiciones y reglas.
- Turno administra quién juega.
- Dado apoya la lógica de turno.

## 4.4 Reglas de Negocio Implementadas
- Una ficha solo sale con un 5.
- No puede moverse una ficha que está en meta.
- Si una ficha cae en otra enemiga, la come.
- Las casillas seguras no permiten capturas.
- Todas las fichas en meta = victoria del jugador.