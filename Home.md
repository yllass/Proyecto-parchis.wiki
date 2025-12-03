# 1. Página Principal (Home)
## Título del Proyecto<br>
Parchís – Implementación con Arquitectura Blackboard

## Nombre del Curso
Arquitectura de Software


## Integrantes del Equipo
- Nombre completo – ID – Rol
(Agregar aquí)


## Enlace al Repositorio del Código
[text](url)https://github.com/yllass/Proyecto-parchis
## Descripción Breve del Proyecto
Juego de Parchís desarrollado en Java, utilizando el estilo arquitectónico Blackboard. El sistema administra jugadores, fichas, turnos y reglas a través de un módulo central, además de incluir interfaz gráfica y controladores independientes.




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