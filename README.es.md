# Carpintería · Planificador de proyecto · ARA 3200

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planifica cuánto tabla de roble necesita un proyecto de carpintería, con margen de desperdicio y costo.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planifica cuánto tabla de roble necesita un proyecto de carpintería, con margen de desperdicio y costo. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Mide dos veces, corta una: revisa el bruto antes de pedir.
- El margen cubre recortes, defectos y un error honesto.
- Redondea a unidades enteras: el proveedor rara vez divide.
- Guarda los sobrantes etiquetados; serán el próximo proyecto.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:32000> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Piezas a hacer** = `12.0`
- **Material por pieza (unidades de rendimiento)** = `0.84`
- **Margen de desperdicio (%)** = `12.0`
- **Precio por unidad de tabla de roble** = `38.0`

Salidas:

- **boards a comprar**: `5.0`
- **Costo del material**: `190.0`
- **Material bruto (unidades)**: `10.08`
- **Horas de taller**: `9.0`

```console
$ ./bin/ara3200 demo
Carpentry Project Planner
{"agent": "ara3200", "name": "Carpentry Project Planner", "inputs": [12.0, 0.84, 12.0, 38.0], "result": [5.0, 190.0, 10.08, 9.0]}
$ ./bin/ara3200 calculate 12.0 0.84 12.0 38.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3200","port":32000}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda de planificación, no sustituye la experiencia de taller: rendimientos, pérdidas y precios son tus entradas, y el material real varía. Verifica las cifras críticas con una pieza de prueba antes de comprometer material caro. La moneda no tiene unidad: usa la tuya.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
