# Guía de Salud en el Barrio · ARA 6074

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6074/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6074/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Salud en el Barrio logo">

**Guía de servicios de salud pública de la ciudad.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía de servicios de salud pública de la ciudad. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Cataloga por necesidad, no por alfabeto: urgencia, atención primaria, farmacia, salud mental, odontología — la guía responde '¿a dónde voy para esto?'
- Los servicios cambian horarios y puertas: fecha cada registro y vuelve a confirmar antes de un viaje largo por la ciudad.
- El progreso es información, no presión: una semana más lenta es un dato para el plan, y la vida real marca el ritmo antes que cualquier plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:60740> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Servicios públicos por catalogar en la guía** = `60.0`
- **Ya catalogados** = `24.0`
- **Servicios catalogados por semana** = `4.0`
- **Semanas de catalogación** = `6.0`

Salidas:

- **Falta catalogar**: `36.0`
- **Necesario por semana**: `6.0`
- **Proyección de catalogados**: `48.0`
- **Progreso hasta aquí (%)**: `40.0`

```console
$ ./bin/ara6074 demo
Guía de Salud en el Barrio
{"agent": "ara6074", "name": "Neighborhood Health Guide", "inputs": [60.0, 24.0, 4.0, 6.0], "result": [36.0, 6.0, 48.0, 40.0]}
$ ./bin/ara6074 calculate 60.0 24.0 4.0 6.0 1
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6074","port":60740}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números. Ruta desconocida responde JSON 404, método incorrecto en ruta conocida JSON 405, entrada inválida JSON 400.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus datos nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Organizador educativo y local: sin cuentas, sin rastreo, y ningún dato de salud sale de este dispositivo. No reemplaza a un profesional de salud ni a los servicios de emergencia y no da recomendación médica personalizada. En una emergencia, llama a los servicios de emergencia. Los servicios cambian horarios y puertas: fecha cada registro y vuelve a confirmar antes de un viaje largo por la ciudad.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de variante, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (60xx · Barrio, Ciudad y Vida Urbana).
