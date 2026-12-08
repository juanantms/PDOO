# 🏴‍☠️ Civitas · Programación y Diseño Orientado a Objetos

**Grado en Ingeniería Informática · Universidad de Granada · Curso 2020/21**

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Ruby](https://img.shields.io/badge/Ruby-CC342D?logo=ruby&logoColor=white)
![Swing](https://img.shields.io/badge/interfaz-Swing-555)

**Civitas** es un juego de mesa al estilo del Monopoly que desarrollé a lo largo de las prácticas de la asignatura. En mi versión, el tablero está ambientado en **One Piece**: las calles son lugares como Alabasta, Impel Down, Enies Lobby, Marineford, Dressrosa o Wano.

## ✨ Qué incluye

- **Reglas completas del juego:** tirar el dado, comprar calles, construir casas y hoteles, pagar alquileres e impuestos, ir a la cárcel y salir de ella.
- **Cartas sorpresa** de varios tipos: pagar o cobrar, ir a una casilla, ir a la cárcel, salir de la cárcel, por cada casa u hotel, por jugador…
- **Jugador especulador:** un tipo de jugador con reglas propias, implementado por herencia.
- **Interfaz gráfica en Swing** con el tablero, los paneles de jugadores y propiedades, el diario de la partida y los diálogos de gestión.

## 🧩 Conceptos de diseño aplicados

- **Herencia y polimorfismo:** jerarquías de `Casilla` (calle, impuesto, juez, sorpresa), de `Sorpresa` y de `Jugador`.
- **Separación modelo-vista-controlador:** la lógica en el paquete `civitas` y la interfaz en `GUI`, conectadas por un `Controlador`.
- **Gestión de estados del juego** con un `GestorEstados` que decide qué operación toca en cada turno.
- **El mismo diseño en dos lenguajes:** Java (completo) y Ruby (versión parcial).

## 🚀 Ejecución

```bash
java -jar civitas/dist/civitas.jar
```

También se puede abrir `civitas/` como proyecto de NetBeans.

## 📁 Estructura

```
PDOO/
├── civitas/       Versión en Java con interfaz gráfica (proyecto NetBeans)
└── civitasRuby/   Versión en Ruby (incompleta)
```
