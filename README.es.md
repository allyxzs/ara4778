# Guía de Danza-Teatro · ARA 4778

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4778/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4778/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Danza-Teatro logo">

**Guía interactiva de danza-teatro con orientación educativa, mitos y verdades y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de danza-teatro con orientación educativa, mitos y verdades y preguntas frecuentes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Enseña el primer paso jugable, no toda la obra: quien llega aprende haciendo una escena bien hecha, con la guía abierta junto al escenario.
- La danza-teatro deja que el cuerpo argumente: construye frases desde una imagen clara, repite con un cambio y calienta las articulaciones antes que la emoción.
- El progreso es información, no presión: una semana de ensayo más lenta es un dato para el plan, y el descanso y el calentamiento van antes que la prisa por el estreno.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus producciones o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:47780> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Temas por aprender (escenas de danza)** = `42.0`
- **Temas ya cubiertos** = `10.5`
- **Temas por semana** = `1.0`
- **Semanas de estudio** = `6.0`

Salidas:

- **Temas restantes**: `31.5`
- **Necesario por semana**: `5.25`
- **Proyección de cubiertos**: `16.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4778 demo
Dance Theatre Guide
{"agent": "ara4778", "name": "Dance Theatre Guide", "inputs": [42.0, 10.5, 1.0, 6.0], "result": [31.5, 5.25, 16.5, 25.0]}
$ ./bin/ara4778 calculate 42.0 10.5 1.0 6.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4778","port":47780}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus datos de escenario nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo. Las obras y textos protegidos aparecen solo en fragmentos cortos con crédito; verifica los derechos de representación antes de montar cualquier obra que no sea tuya. La danza-teatro deja que el cuerpo argumente: construye frases desde una imagen clara, repite con un cambio y calienta las articulaciones antes que la emoción.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (47xx · Teatro, Escenario y Performance).
