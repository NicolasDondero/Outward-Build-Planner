# Outward Build Planner

Aplicación de escritorio para planificar personajes de **[Outward](https://outward.fandom.com/wiki/)**:
armás un personaje, le equipás ítems y skills, y ves el daño, la defensa, las resistencias y el
impacto calculados con las fórmulas reales del juego.

**[⬇ Descargar la última versión (Windows)](https://github.com/NicolasDondero/Outward-Build-Planner/releases/latest)**

![Pestaña Ataque: daño por golpe contra un objetivo con protección y resistencias editables](docs/ataque.png)

## Qué hace

- **Equipamiento:** siete slots (cabeza, torso, botas, mochila, arma, secundaria y munición) con un
  buscador sobre **1287 ítems** y **164 skills** del juego. Al pasar por un ítem se ve cuánto cambia
  cada stat antes de equiparlo.
- **Durabilidad:** cada pieza tiene su desgaste, y la potencia baja por tramos como en el juego
  (×1.0, ×0.8, ×0.5 y ×0.15 rota).
- **Skills:** respeta las reglas de la partida (3 puntos de breakthrough y skills de tier 3 por
  entrenador). Las pasivas que dependen de una condición solo suman si la activás.
- **Ataque:** aplica los multiplicadores de 22 skills activas contra un enemigo con protección,
  barrier y resistencias editables.
- **Builds guardadas:** guardás y cargás tus personajes. Todo queda en tu PC.

## Cómo usarla

1. Bajá `Outward-Build-Planner-x.y.z-portable.exe` desde **[Releases](https://github.com/NicolasDondero/Outward-Build-Planner/releases/latest)**.
2. Abrilo. Es portable: no se instala y no necesita Node, ni base de datos, ni internet para calcular.
3. Windows va a mostrar *"Windows protegió su PC"* porque el ejecutable no está firmado con un
   certificado: entrá a **Más información → Ejecutar de todas formas**.

Tus builds se guardan en `%APPDATA%\outward-planner\builds.json`. Los íconos de los ítems se
cargan desde el wiki de Outward, así que para verlos sí hace falta conexión.

## Cómo está hecha

| Capa | Tecnología |
|---|---|
| Escritorio | Electron |
| Interfaz | React 19 + Vite |
| Backend | Node.js + Express, corriendo dentro del proceso principal de Electron |
| Datos | Tablas del wiki de Outward obtenidas por la API **Cargo** de MediaWiki y versionadas como JSON |
| Tests | `node:test` sobre el motor de cálculo, la normalización, la durabilidad y las reglas de skills |

Algunas decisiones:

- **Sin base de datos.** El catálogo cambia muy poco, así que viaja como JSON dentro del ejecutable y
  se normaliza en memoria al arrancar (≈60 ms). Las builds se guardan en un archivo con escritura
  atómica (temporal + renombrado), para que un cierre a destiempo no deje el archivo truncado.
- **Un solo motor de cálculo.** La fórmula vive en un módulo compartido entre el backend y la
  interfaz, así que la comparación de ítems y el total del personaje nunca dan números distintos:

  ```
  ((((base × multiplicador) + plano) × (1 + bonus)) − Protection/Barrier) × (1 − resistencia)
  ```

- **Datos limpios.** En el wiki las mismas columnas significan daño en un arma y resistencia en una
  armadura, y los efectos de las skills están escritos como texto. Un paso de normalización separa
  esos sentidos y los multiplicadores de skills están curados a mano. Lo que el wiki no publica se
  muestra como texto en lugar de inventar un número.

> El código fuente es privado. Este repositorio publica las versiones de la aplicación.

## Autor

**Diego Nicolás Dondero Scarponi** · Desarrollador Full Stack
[LinkedIn](https://www.linkedin.com/in/diego-nicolas-dondero-scarponi-b1b514259/) ·
[Portfolio](https://nicolasdondero.github.io/cvTecnico_NicolasDondero) ·
[GitHub](https://github.com/NicolasDondero)

Proyecto de fans sin relación con Nine Dots Studio ni con Deep Silver. Outward es una marca de sus
respectivos dueños. Los datos y las imágenes de ítems provienen del
[Outward Wiki](https://outward.fandom.com/wiki/) (CC BY-SA).
