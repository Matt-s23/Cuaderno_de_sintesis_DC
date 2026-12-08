[Regresar al índice](README.md)

# Selección y codificación de datos

**Diseño de Circuitos · Unidad 2 · Semana 5**
Decodificador, codificador, MUX, DEMUX y display de 7 segmentos

---

## 1. Visión general

Cuatro bloques que forman dos parejas de funciones opuestas:

| Bloque | Qué hace | Opuesto |
|---|---|---|
| Decodificador | número binario → una línea activa | Codificador |
| Codificador | línea activa → número binario | Decodificador |
| MUX (multiplexor) | varias entradas → una salida | DEMUX |
| DEMUX (demultiplexor) | una entrada → varias salidas | MUX |

Los dos primeros **convierten representaciones**; los otros dos **encaminan datos**.
Ventaja: en lugar de ingeniar un circuito con compuertas, se conecta directamente la tabla de verdad.

---

## 2. Decodificador

- `n` entradas generan `2ⁿ` salidas y **solo una** está activa a la vez.
- Cada salida es un **minitérmino**. Para 2 entradas (B, A):

| Salida | Expresión |
|:-:|:-:|
| Y0 | B'A' |
| Y1 | B'A |
| Y2 | BA' |
| Y3 | BA |

- Consecuencia práctica: **decodificador + compuerta OR = cualquier función lógica** (se unen solo los minitérminos que valen 1).
- Ejemplo: `BA = 10` (el número 2) → solo `Y2 = 1`.

### CI 74LS138 (3 a 8)

| Característica | Detalle |
|---|---|
| Entradas | A, B, C |
| Salidas | Y0'…Y7', **activas en bajo** (la elegida vale 0, las demás 1) |
| Habilitación | `G1 = 1`, `G2A' = 0`, `G2B' = 0` (AND interna de las tres) |
| Si no se habilita | todas las salidas quedan en 1 |

- Ejemplo: `CBA = 010` → `Y2' = 0`, el resto en 1.

> ⚠️ En TTL una entrada **flotante se lee como 1**; una `G2A'` sin conectar deja el chip deshabilitado.

---

## 3. Codificador

Hace lo inverso: informa en binario cuál línea está activa.

- **Codificador simple:** si se activan dos entradas a la vez, entrega un código sin sentido.
- **Codificador con prioridad (74LS148):** si hay varias activas, gana la de **mayor número**.
  - Entradas y salidas **activas en bajo**: la tecla pone su entrada en 0 y el número sale **invertido**.
  - `GS' = 0` indica que al menos una tecla está presionada.
- Ejemplo: se pulsan las teclas 3 y 6 → gana la 6 (`110`) → la salida es `A2'A1'A0' = 001`.

---

## 4. Multiplexor (MUX)

Escoge **una** de varias entradas y la envía a la salida; las líneas de selección (`S1S0`) indican cuál.

| S1 | S0 | Y |
|:-:|:-:|:-:|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

- Ejemplo: `S1S0 = 10` con `I3I2I1I0 = 0110` → `Y = I2 = 1`.
- Circuitos integrados: **74LS153** (dos MUX 4:1) y **74LS151** (MUX 8:1).

---

## 5. Demultiplexor (DEMUX)

El dato `D` aparece en **una sola** salida, la elegida por `S1S0`; las demás quedan en 0.

- Ejemplo: `S1S0 = 10` → `Y2 = D`; `Y0 = Y1 = Y3 = 0`.

### Un decodificador con habilitación ES un DEMUX

| En el DEMUX | En el decodificador |
|---|---|
| Dato `D` | Entrada de habilitación |
| Selección | Entradas A, B, C |

En el 74LS138 el dato entra por `G1`. Con la selección en 2, `Y2'` sigue a `G1` y las otras no cambian.
Aplicación: con una señal de 1 Hz en `G1`, solo parpadea el LED de la salida elegida (LED con ánodo a 5 V y 330 Ω; enciende cuando la salida vale 0).

---

## 6. Decodificador BCD a 7 segmentos

Recibe un número BCD de 4 bits (`DCBA`) y enciende los segmentos `a`–`g` que forman el dígito.

```
   ─ a ─
  f     b
   ─ g ─
  e     c
   ─ d ─
```

- Cátodo común (1 enciende): el `0` usa `abcdef = 1, g = 0`; el `1` usa solo `b` y `c`.

| | Ánodo común | Cátodo común |
|---|---|---|
| Terminal común | +5 V | GND |
| Segmento enciende con | 0 | 1 |
| Decodificador | 74LS47 | 74LS48 / CD4511 |

**Resistencias:** `R = (5 V − 2 V) / 10 mA = 300 Ω` → se usa **330 Ω, una por segmento** (nunca una sola en el terminal común).

---

## 7. Caso de estudio: una función, cuatro implementaciones

**F(A,B,C) = Σm(1, 2, 6, 7)**

| Fila | ABC | F |
|:-:|:-:|:-:|
| 0 | 000 | 0 |
| 1 | 001 | 1 |
| 2 | 010 | 1 |
| 3 | 011 | 0 |
| 4 | 100 | 0 |
| 5 | 101 | 0 |
| 6 | 110 | 1 |
| 7 | 111 | 1 |

**Forma 1 · Compuertas.** Hay que simplificar con mapa K: `AB` (filas 6,7) + `BC'` (filas 2,6) + `A'B'C` (fila 1).

```
F = AB + BC' + A'B'C
```

Requiere ANDs, OR e inversores: varios integrados y mucho cableado.

**Forma 2 · MUX 8:1 como tabla de consulta.** `A,B,C` van a las selecciones y cada entrada recibe el valor de F de su fila, sin simplificar:

```
I0=0  I1=1  I2=1  I3=0  I4=0  I5=0  I6=1  I7=1
```

Prueba: `ABC = 110` → fila 6 → `I6 = 1` → `F = 1` ✓

**Forma 3 · MUX 4:1 con variable residual.** Solo hay 2 selecciones, así que `A,B` eligen una pareja de filas y `C` entra por los datos (cada entrada puede ser `0`, `1`, `C` o `C'`):

| AB | Filas | F respecto a C | Entrada |
|:-:|:-:|---|:-:|
| 00 | 0 y 1 | igual a C | `I0 = C` |
| 01 | 2 y 3 | contraria a C | `I1 = C'` |
| 10 | 4 y 5 | siempre 0 | `I2 = 0` |
| 11 | 6 y 7 | siempre 1 | `I3 = 1` |

Solo hace falta un inversor. Prueba: `ABC = 011` → `I1 = C' = 0` → `F = 0` ✓

**Forma 4 · 74LS138 + NAND.** El 138 entrega los minitérminos en bajo. Se toman `Y1', Y2', Y6', Y7'`; como F = 1 cuando alguna vale 0, basta una NAND:

```
F = NAND(Y1', Y2', Y6', Y7')
```

### ¿Cuál conviene?

| Forma | ¿Simplificar? | Integrados | Si la función cambia |
|---|:-:|:-:|---|
| Compuertas | Sí | 3 o más | Rediseñar todo |
| MUX 8:1 | No | 1 | Cambiar cables de datos |
| MUX 4:1 | No | 1 + inversor | Cambiar cables de datos |
| 138 + NAND | No | 2 | Cambiar qué salidas entran a la NAND |

---

## 8. Ejemplo integrador: seguir la tecla 5

```
Tecla 5 → 74LS148 (010, GS'=0) → 74LS04 (invierte → 101) → 74LS47 → display muestra 5
                                                      └→ 74LS138 elige Y5' → LED 5
```

- Una señal de 1 Hz en `G1` del 138 hace parpadear el LED.
- Conectar `GS'` a `G2A'` evita que parpadee algún LED cuando no hay tecla pulsada.

---

## 9. Errores típicos al conectar

| Error | Qué hacer |
|---|---|
| Entradas flotantes (en TTL valen 1) | Conectar todas las entradas o usar pull-up de 10 kΩ |
| Habilitaciones | 138: `G1 = 1`, `G2A' = G2B' = 0`; 153 y 148: enable en 0 |
| Lógica activa en bajo (148, 138, 47) | Predecir la salida invertida antes de medir |
| Alimentación | Pin 16 a 5 V, pin 8 a GND, con 0,1 µF por integrado |
| Resistencia única en el común del display | Una de 330 Ω por cada segmento |

---

## 10. Resumen

| Tema | En una línea |
|---|---|
| Decodificador | n entradas → 2ⁿ minitérminos; con OR se obtiene cualquier función |
| Codificador 148 | prioridad al mayor; entradas y salidas en bajo |
| MUX | tabla de verdad por cables; con variable residual se reduce el tamaño |
| DEMUX | es un decodificador con la habilitación como dato |
| 7 segmentos | 74LS47 (ánodo común), 74LS48/CD4511 (cátodo común); 330 Ω por segmento |

## 11. Autoevaluación

1. ¿Qué entrada del 74LS138 se usa como dato cuando funciona como DEMUX?
2. En el 74LS148, ¿qué sale si se pulsan las teclas 2 y 5?
3. Implementa `F = Σm(0, 3, 5)` con un MUX 4:1 usando C como variable residual.
4. ¿Por qué no basta una sola resistencia en el terminal común de un display?
