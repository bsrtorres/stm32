# Simulador BIOS_STM32 · Nucleo-L053R8

**Dept de Electrónica · IES SANJE** (Alcantarilla, Murcia)

Simulador para practicar programación en C con la placa **Nucleo-L053R8** y el shield **BIOS_STM32** (modalidad 16 Electrónica de RMSkills / SpainSkills). Funciona en el navegador, sin instalar nada y sin conexión a Internet.

## Abrir el simulador

- **En línea:** https://bsrtorres.github.io/stm32/ (cuando GitHub Pages esté activado)
- **Sin Internet:** descarga [`index.html`](index.html) y ábrelo con doble clic.

## Qué incluye

- Placa y shield: pulsadores P1, P2 y P3, LED D1 a D4, LED bicolor, zumbador, potenciómetro, LDR, TMP36, servo, ultrasonidos, DHT11, pantalla OLED 128×64 y LCD I2C (16×2 y 20×4).
- Editor de código en C con las funciones de la librería `skills_todo.h` y las principales de la HAL de ST.
- Ejemplos listos para cargar, entre ellos la prueba P1B de SpainSkills 2026 (juego de tenis).
- 39 ejercicios guiados en cuatro bloques (tipos de datos, estructuras de control, entradas y salidas), cada uno con su solución.

## Pasar el código a la placa real

En STM32CubeIDE, copia la plantilla `plantilla_skills` y pega el código del simulador en `main.c`:

| Simulador | `main.c` |
|---|---|
| `#define`, variables globales y funciones | `USER CODE BEGIN 0` |
| Lo que se hace una vez al empezar | `USER CODE BEGIN 2` |
| Lo que se repite | `USER CODE BEGIN 3`, dentro del `while (1)` |

## Fotos

| Placa real | Monitor en Processing |
|---|---|
| ![Nucleo-L053R8 con el shield BIOS_STM32](fotos/placa_nucleo_shield.jpg) | ![Monitor Skills en Processing](fotos/monitor_processing.png) |
