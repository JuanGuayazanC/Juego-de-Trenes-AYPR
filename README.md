# Juego de Trenes

> ⚠️ Estado: ***FINALIZADO*** Versión académica

Juego de mesa en Python para dos jugadores que compiten por ordenar siete cartas con lanzamientos de un dado.

## El problema

El problema del segundo tercio de Algoritmos y Programación pedía una versión del juego de mesa «Juego de Trenes»: cada jugador recibe siete cartas al azar entre 1 y 100, y gana el primero que las deje en orden ascendente. Había que resolverlo con subprogramas, parámetros y retornos, y arreglos.

## La propuesta

Cada jugador lanza un dado por turno y el resultado decide qué puede hacer con sus cartas. Los turnos se alternan hasta que una mano queda ordenada, y si las dos lo logran en la misma ronda hay empate.

- **Reparto:** dos manos de siete cartas; si una mano sale con cartas repetidas, se vuelve a repartir.
- **Dado de cinco caras:** cambia la primera, la del medio o la última carta por una nueva, asegura una carta o deja elegir una acción libre.
- **Acciones libres:** intercambiar dos cartas contiguas, intercambiar dos cartas separadas por una, o rotar la mano a la derecha o a la izquierda.
- **Cartas aseguradas:** cada jugador lleva las suyas, y los cambios del dado no tocan una carta asegurada.

## Tecnologías

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## Estructura del proyecto

```
📦 Juego-de-Trenes-AYPR
 ┣ 📂 src/
 ┃ ┗ 📜 juego_de_trenes.py   # Reglas, turnos y partida
 ┣ ⚙️ .gitignore             # Archivos que git ignora
 ┣ 📄 LICENSE                # Licencia MIT
 ┗ 📄 README.md              # Este archivo
```

El historial muestra las dos versiones: la primera, con una sola lista de cartas aseguradas, y la entregada, que separa las de cada jugador y agrega la bienvenida.

## Requisitos

- Python 3, sin dependencias externas.

Probado con Python 3.14 en Windows 11, el 2026-12-18.

## Ejecución

```bash
git clone https://github.com/JuanGuayazanC/Juego-de-Trenes-AYPR.git
cd Juego-de-Trenes-AYPR
python src/juego_de_trenes.py
```

## Cómo se usa

Cada jugador presiona Enter para lanzar el dado. Si el dado pide asegurar una carta o elegir una acción, el programa pide la posición o la opción por consola. Inicio de una partida, con el primer turno del jugador 1:

```text
Bienvenido al JUEGO DE TRNES
REGLAS
1. Cambiar primera carta (izquierda) por una nueva al azar
2. Cambiar carta de la mitad por una nueva al azar
3. Cambiar última carta (derecha) por una nueva al azar
4. Asegurar una carta
Baraja jugador 1
[50, 98, 54, 6, 34, 66, 63]
Baraja jugador 2
[52, 39, 62, 46, 75, 28, 65]
-----------------------------------------
Jugador 1, presione enter para su turnoJUGADOR 1
El numero del dado es 2
[False, False, False, False, False, False, False]
[50, 98, 54, 69, 34, 66, 63]
```

Las cartas y el dado cambian en cada partida. La primera lista del turno muestra las cartas aseguradas y la segunda, la mano después de la jugada.

## Pruebas

Este repositorio no tiene pruebas automatizadas.

## Estado y limitaciones conocidas

- Cuando una mano sale con cartas repetidas, `baraja` la vuelve a repartir pero no devuelve la nueva, así que el jugador queda sin cartas y la partida termina con `TypeError`. En 40 partidas de prueba pasó en 10.
- Los dos intercambios de las acciones libres siempre responden «Bloqueada», porque revisan las cartas en vez de las cartas aseguradas. Si pasaran ese control, también fallarían: `intercont` usa una posición que no recibe y la opción 2 llama a `interinter`, que no existe (la función se llama `cinterinter`).
- Las rotaciones funcionan, pero también mueven las cartas aseguradas.
- No valida las posiciones ni las opciones que escribe el jugador.

## Autores

CLAUDIA PATRICIA CASTAÑEDA BERMÚDEZ  
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)
* LAURA VALENTINA TORRES CÁRDENAS

Algoritmos y Programación (AYPR-62 LEC y AYPR-6201 LAB)  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios de Fundamentos de Computación  
Ingeniería de Sistemas y Matemáticas  
Escuela Colombiana de Ingeniería Julio Garavito  
2023-2, segundo tercio

## Estadísticas del repositorio

![Tamaño del código](https://img.shields.io/github/languages/code-size/JuanGuayazanC/Juego-de-Trenes-AYPR?style=flat-square&label=tama%C3%B1o%20del%20c%C3%B3digo)

## Licencia

El código se distribuye bajo la licencia MIT. Ver [LICENSE](LICENSE).
