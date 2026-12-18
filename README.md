# Juego de Trenes

> ⚠️ Estado: ***FINALIZADO*** Versión académica

Juego de mesa en Python para dos jugadores que compiten por ordenar siete cartas con lanzamientos de un dado.

## El problema

El problema del segundo tercio de Algoritmos y Programación pedía una versión del juego de mesa «Juego de Trenes»: cada jugador recibe siete cartas al azar entre 1 y 100, y gana el primero que las deje en orden ascendente. Había que resolverlo con subprogramas, parámetros y retornos, y arreglos.

## La propuesta

- **Reparto:** dos manos de siete cartas sin repetidos.
- **Dado de cinco caras:** cambia la primera, la del medio o la última carta por una nueva, asegura una carta o deja elegir una acción.
- **Acciones libres:** intercambiar dos cartas contiguas, intercambiar dos cartas separadas por una, o rotar la mano a la derecha o a la izquierda.
- **Cartas aseguradas:** cada jugador lleva las suyas, y una carta asegurada no se puede cambiar.
- **Turnos:** se alternan hasta que una mano queda ordenada; si las dos lo logran en la misma ronda, hay empate.

## Tecnologías

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## Estructura del proyecto

```
Juego-de-Trenes-AYPR/
├── src/
│   └── juego_de_trenes.py   ← reglas, turnos y partida
└── LICENSE
```

El historial muestra las dos versiones: la primera, con una sola lista de cartas aseguradas, y la entregada, que separa las de cada jugador y agrega la bienvenida.

## Requisitos

- Python 3, sin dependencias externas.

## Ejecución

```bash
git clone https://github.com/JuanGuayazanC/Juego-de-Trenes-AYPR.git
cd Juego-de-Trenes-AYPR
python src/juego_de_trenes.py
```

## Cómo se usa

Cada jugador presiona Enter para lanzar el dado. Si el dado pide asegurar una carta o elegir una acción, el programa pide la posición o la opción por consola.

## Pruebas

El repositorio no incluye pruebas unitarias.

## Estado y limitaciones conocidas

- Las acciones libres de intercambio fallan: `intercont` usa una posición que no recibe y la opción 2 llama a `interinter`, que no existe (la función se llama `cinterinter`). Las rotaciones sí funcionan.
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
