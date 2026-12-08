[Regresar al índice](README.md)

# Selección y codificación de datos

**Diseño de Circuitos · Unidad 2 · Semana 5**
Decodificador, codificador, MUX, DEMUX y display de 7 segmentos

---

## 0. Objetivo y planteamiento

**Objetivo:** usar decodificadores, codificadores, multiplexores y demultiplexores para convertir y encaminar datos, implementar funciones lógicas sin simplificar y mostrar un número en un display de 7 segmentos.

**Problema de partida:** un teclado de 8 teclas (0 a 7) debe mostrar en un display el número de la tecla pulsada y, además, encender el LED que corresponde a esa tecla.

Con compuertas sueltas habría que obtener y cablear la lógica de cada salida por separado. Con los bloques de esta semana basta conectar cuatro integrados (se resuelve completo en la sección 8):

- un **codificador** convierte la tecla en un número binario,
- un **decodificador de 7 segmentos** muestra ese número en el display,
- un **decodificador 3 a 8** enciende el LED de esa tecla.

---

## 1. Visión general

Son cuatro bloques que se agrupan en dos parejas de funciones opuestas:

| Bloque | Qué hace | Su opuesto |
|---|---|---|
| Decodificador | convierte un número binario en una única línea activa | Codificador |
| Codificador | indica en binario cuál línea está activa | Decodificador |
| MUX (multiplexor) | elige una entre varias entradas y la lleva a la salida | DEMUX |
| DEMUX (demultiplexor) | lleva una entrada hacia una de varias salidas | MUX |

El decodificador y el codificador **convierten representaciones**; el MUX y el DEMUX **encaminan datos**.

```
 Decodificador:  n líneas  ──►  2ⁿ líneas   (solo una activa)
 Codificador:    2ⁿ líneas ──►  n líneas
 MUX:            2ⁿ datos  ──►  1 dato      (n líneas de selección)
 DEMUX:          1 dato    ──►  2ⁿ salidas  (n líneas de selección)
```

Su gran ventaja es que, en lugar de ingeniar un circuito con compuertas, se conecta directamente la tabla de verdad. Todos son circuitos **combinacionales**: la salida depende solo de las entradas presentes.

---

## 2. Decodificador

### 2.1 Idea básica

- Con `n` entradas ofrece `2ⁿ` salidas, y **solo una** está activa a la vez: la que corresponde al número binario de la entrada.
- Cada salida es un **minitérmino** de las entradas. Con 2 entradas (B, A):

| B | A | Y0 | Y1 | Y2 | Y3 |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

| Salida | Expresión |
|:-:|:-:|
| Y0 | B'A' |
| Y1 | B'A |
| Y2 | BA' |
| Y3 | BA |

- Ejemplo: con `BA = 10` (el número 2) solo `Y2 = 1`.

### 2.2 Cualquier función con un decodificador y una OR

Como cada salida es un minitérmino, para implementar una función basta unir con una OR las salidas cuyos minitérminos valen 1 en la tabla de verdad. No hace falta simplificar.

### 2.3 CI 74LS138 (decodificador 3 a 8)

| Característica | Detalle |
|---|---|
| Entradas | A, B, C (A es el bit menos significativo) |
| Salidas | Y0'…Y7', **activas en bajo**: la seleccionada vale 0 y las demás 1 |
| Habilitación | `G1 = 1`, `G2A' = 0` y `G2B' = 0` (el chip hace un AND interno de las tres) |
| Sin habilitar | todas las salidas quedan en 1 |

Distribución de pines:

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Señal | A | B | C | G2A' | G2B' | G1 | Y7' | GND |

| Pin | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Señal | Y6' | Y5' | Y4' | Y3' | Y2' | Y1' | Y0' | VCC |

- Ejemplo: con `CBA = 010` → `Y2' = 0` y el resto en 1.
- Como las salidas son activas en bajo, cada `Yi'` es el **complemento** del minitérmino: `Yi' = mi'`.

> **Ojo:** en TTL una entrada sin conectar (flotante) se lee como 1. Si `G2A'` queda al aire, el chip permanece deshabilitado.

### 2.4 Ampliar: dos 74LS138 forman un decodificador 4 a 16

Las habilitaciones sirven para unir varios chips. Con una cuarta variable D:

| Chip | Se habilita cuando | Conexión de habilitación | Salidas que cubre |
|---|:-:|---|:-:|
| 1 | D = 0 | `G1 = 1`, `G2B' = 0` y `G2A' = D` | 0 a 7 |
| 2 | D = 1 | `G2A' = G2B' = 0` y `G1 = D` | 8 a 15 |

Las entradas A, B y C se conectan en común a los dos chips.

---

## 3. Codificador

Hace el trabajo inverso al decodificador: informa en binario qué línea está activa.

### 3.1 Codificador simple

Un codificador de 8 a 3 se arma con tres compuertas OR, con una sola entrada activa a la vez:

```
A0 = I1 + I3 + I5 + I7
A1 = I2 + I3 + I6 + I7
A2 = I4 + I5 + I6 + I7
```

Cada salida es 1 cuando el número de la línea activa tiene ese bit en 1. Su debilidad: **si se activan dos entradas a la vez, entrega un código sin sentido** (por ejemplo, con I1 e I2 activas da `011`, que corresponde a I3).

### 3.2 Codificador con prioridad (74LS148)

Si hay varias entradas activas, gana la de **mayor número**. Sus entradas y salidas son **activas en bajo**: la tecla pone su entrada en 0 y el número sale **invertido**.

| Señal | Función |
|---|---|
| `EI'` | habilitación de entrada (activa en bajo); debe estar en 0 para trabajar |
| `A2'A1'A0'` | número de la entrada ganadora, en bajo (invertido) |
| `GS'` | vale 0 cuando al menos una tecla está presionada |
| `EO'` | habilitación de salida: sirve para conectar varios 148 en cascada |

Resultados con `EI' = 0` (las entradas activas valen 0):

| Entrada ganadora | `A2'A1'A0'` | Valor real | `GS'` |
|:-:|:-:|:-:|:-:|
| ninguna | 111 | — | 1 |
| 0 | 111 | 0 | 0 |
| 1 | 110 | 1 | 0 |
| 2 | 101 | 2 | 0 |
| 3 | 100 | 3 | 0 |
| 4 | 011 | 4 | 0 |
| 5 | 010 | 5 | 0 |
| 6 | 001 | 6 | 0 |
| 7 | 000 | 7 | 0 |

Observa que "ninguna tecla" y "tecla 0" dan la misma salida `111`; solo `GS'` las distingue.

- Ejemplo: se pulsan las teclas 3 y 6. Gana la 6 (`110`) y la salida es `A2'A1'A0' = 001`.

---

## 4. Multiplexor (MUX)

Elige **una** entre varias entradas y la envía a la salida. Las líneas de selección (`S1S0`) indican cuál.

| S1 | S0 | Y |
|:-:|:-:|:-:|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

Expresión booleana del MUX 4:1:

```
Y = S1'S0'·I0 + S1'S0·I1 + S1S0'·I2 + S1S0·I3
```

Cada término vale 1 solo cuando la selección coincide, y deja pasar a la entrada correspondiente.

- Ejemplo: con `S1S0 = 10` e `I3I2I1I0 = 0110`, la salida es `Y = I2 = 1`.
- Con `n` líneas de selección se manejan `2ⁿ` entradas.

### 4.1 Circuitos integrados

| CI | Contenido | Habilitación |
|---|---|---|
| 74LS153 | dos MUX 4:1 que comparten las selecciones | una por MUX, activa en bajo |
| 74LS151 | un MUX 8:1 | activa en bajo; entrega Y y su complemento W |

### 4.2 Aplicaciones

- **Selector de datos:** elegir cuál de varias fuentes llega a un circuito.
- **Conversión paralelo a serie:** un contador recorre las líneas de selección y el MUX envía los bits de uno en uno por una sola línea.
- **Implementar funciones lógicas:** se explica en la sección 7.

---

## 5. Demultiplexor (DEMUX)

El dato `D` aparece en **una sola** salida, la elegida por `S1S0`; las demás quedan en 0.

| S1 | S0 | Y0 | Y1 | Y2 | Y3 |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | D | 0 | 0 | 0 |
| 0 | 1 | 0 | D | 0 | 0 |
| 1 | 0 | 0 | 0 | D | 0 |
| 1 | 1 | 0 | 0 | 0 | D |

- Ejemplo: con `S1S0 = 10` → `Y2 = D` y `Y0 = Y1 = Y3 = 0`.

### Un decodificador con habilitación es un DEMUX

| En el DEMUX | En el decodificador |
|---|---|
| Dato `D` | Entrada de habilitación |
| Selección | Entradas A, B, C |

En el 74LS138 el dato entra por `G1`. Con la selección en 2, `Y2'` entrega el dato **invertido** (`G1 = 1` → `Y2' = 0`; `G1 = 0` → `Y2' = 1`) porque las salidas del 138 son activas en bajo; las demás salidas no cambian.

**Aplicación:** si se aplica una señal de 1 Hz a `G1`, solo parpadea el LED de la salida elegida. Cada LED se conecta con el ánodo a 5 V y una resistencia de 330 Ω hacia la salida, así que enciende cuando la salida vale 0, es decir, cuando `G1 = 1`.

---

## 6. Decodificador BCD a 7 segmentos

Recibe un número BCD de 4 bits (`DCBA`) y enciende los segmentos `a` a `g` que forman el dígito.

```
   ─ a ─
  f     b
   ─ g ─
  e     c
   ─ d ─
```

### 6.1 Segmentos de cada dígito

Con cátodo común, un 1 enciende el segmento:

| Dígito | a | b | c | d | e | f | g |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 6 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 7 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 8 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 9 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |

Con ánodo común, los valores se invierten (un 0 enciende).

### 6.2 Tipos de display y decodificadores

| | Ánodo común | Cátodo común |
|---|---|---|
| Terminal común | +5 V | GND |
| El segmento enciende con | 0 | 1 |
| Decodificador | 74LS47 | 74LS48 / CD4511 |

**Detalles del 74LS47:**

- Sus salidas son activas en bajo, por eso maneja displays de ánodo común.
- Tiene tres pines de control: `LT'` (prueba de lámparas), `RBI'` y `BI'/RBO'` (apagado). Para uso normal se dejan en **1**.
- Con entradas BCD mayores que 9 (10 a 15) muestra símbolos extraños, así que conviene que la entrada solo llegue hasta 9.

### 6.3 Resistencias

`R = (5 V − 2 V) / 10 mA = 300 Ω`, por lo que se usa **330 Ω en cada segmento** (corriente real ≈ 9 mA).

**Nunca una sola resistencia en el terminal común:** la corriente se reparte entre los segmentos encendidos, y el brillo cambiaría según el dígito (el 1 se vería más brillante que el 8).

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

### Forma 1 · Compuertas

Primero se simplifica con mapa de Karnaugh: `AB` (filas 6 y 7) + `BC'` (filas 2 y 6) + `A'B'C` (fila 1).

```
F = AB + BC' + A'B'C
```

Hacen falta ANDs, una OR e inversores: varios integrados y bastante cableado.

### Forma 2 · MUX 8:1 como tabla de consulta

`A`, `B` y `C` van a las selecciones y cada entrada recibe el valor de F de su fila, sin simplificar nada:

```
I0=0  I1=1  I2=1  I3=0  I4=0  I5=0  I6=1  I7=1
```

Comprobación: `ABC = 110` → fila 6 → `I6 = 1` → `F = 1` ✓

### Forma 3 · MUX 4:1 con variable residual

Como solo hay 2 selecciones, `A` y `B` eligen una pareja de filas y `C` entra por las entradas de datos. Cada entrada puede ser `0`, `1`, `C` o `C'`:

| AB | Filas | Comportamiento de F respecto a C | Entrada |
|:-:|:-:|---|:-:|
| 00 | 0 y 1 | igual a C | `I0 = C` |
| 01 | 2 y 3 | contraria a C | `I1 = C'` |
| 10 | 4 y 5 | siempre 0 | `I2 = 0` |
| 11 | 6 y 7 | siempre 1 | `I3 = 1` |

Solo se necesita un inversor. Comprobación: `ABC = 011` → `I1 = C' = 0` → `F = 0` ✓

**Método general:** en cada pareja de filas se compara F con C. Si F = C, la entrada es `C`; si F = C', es `C'`; si es 0 en ambas filas, `0`; y si es 1 en ambas, `1`.

### Forma 4 · 74LS138 + NAND

El 138 entrega los minitérminos en nivel bajo. Se toman `Y1'`, `Y2'`, `Y6'` e `Y7'`. Como F debe valer 1 cuando alguna de ellas vale 0, una NAND resuelve el resto:

```
F = NAND(Y1', Y2', Y6', Y7')
```

### Cuál conviene

| Forma | ¿Simplificar? | Integrados | Si la función cambia |
|---|:-:|:-:|---|
| Compuertas | Sí | 3 o más | Hay que rediseñar todo |
| MUX 8:1 | No | 1 | Se cambian los cables de datos |
| MUX 4:1 | No | 1 + inversor | Se cambian los cables de datos |
| 138 + NAND | No | 2 | Se cambia qué salidas entran a la NAND |

### Otro ejemplo con MUX 4:1: paridad par

**F(A,B,C) = Σm(0, 3, 5, 6)** vale 1 cuando el número de unos en ABC es par.

| AB | Filas | F en esas filas | Entrada |
|:-:|:-:|:-:|:-:|
| 00 | 0 y 1 | 1, 0 | `I0 = C'` |
| 01 | 2 y 3 | 0, 1 | `I1 = C` |
| 10 | 4 y 5 | 0, 1 | `I2 = C` |
| 11 | 6 y 7 | 1, 0 | `I3 = C'` |

Un solo inversor genera `C'` y se comparte entre `I0` e `I3`.

---

## 8. Ejemplo integrador: seguir la tecla 5

```
Tecla 5 → 74LS148 (010, GS'=0) → 74LS04 (invierte → 101) → 74LS47 → display muestra 5
                                                      └→ 74LS138 elige Y5' → LED 5
```

Paso a paso:

1. La tecla 5 pone en 0 la entrada 5 del 148. El 148 entrega `A2'A1'A0' = 010` y `GS' = 0`.
2. Las salidas están invertidas, así que un inversor 74LS04 las lleva a `101` (el 5 en binario).
3. Ese valor entra al 74LS47 junto con `D = 0`, y el display de ánodo común muestra 5.
4. El mismo `101` entra al 74LS138, que baja `Y5'` y enciende el LED 5.

Detalles de conexión:

- Una señal de 1 Hz en `G1` del 138 hace parpadear el LED.
- Conectar `GS'` a `G2A'` impide que algún LED parpadee cuando no hay ninguna tecla pulsada: sin tecla, `GS' = 1` deshabilita el 138.

---

## 9. Errores típicos al conectar

| Error | Cómo evitarlo |
|---|---|
| Entradas flotantes (en TTL valen 1) | Conectar todas las entradas o usar un pull-up de 10 kΩ |
| Habilitaciones mal puestas | 138: `G1 = 1` y `G2A' = G2B' = 0`; 153, 151 y 148: habilitación en 0 |
| Lógica activa en bajo (148, 138, 47) | Prever la salida invertida antes de medir |
| Olvidar el inversor entre el 148 y el 47 | El 148 entrega el número invertido; negarlo antes del decodificador |
| Pines de control del 47 al aire | `LT'`, `RBI'` y `BI'/RBO'` a 1 para uso normal |
| Alimentación | 138, 148, 153, 151 y 47: pin 16 a 5 V y pin 8 a GND. 74LS04 y 74LS00: pin 14 a 5 V y pin 7 a GND. En todos, 0,1 µF por integrado |
| Resistencia única en el común del display | Una de 330 Ω por cada segmento |

Antes de armar, revisa la distribución de pines en la hoja de datos de cada integrado.

---

## 10. Resumen

| Tema | Idea clave |
|---|---|
| Decodificador | n entradas dan 2ⁿ minitérminos; con una OR se obtiene cualquier función |
| 74LS138 | salidas activas en bajo; habilitación `G1 = 1`, `G2A' = G2B' = 0`; dos chips forman un 4 a 16 |
| Codificador 148 | da prioridad al mayor; entradas y salidas en bajo; `GS'` indica que hay tecla |
| MUX | la tabla de verdad se pasa a cables; con variable residual se usa un MUX más pequeño |
| DEMUX | es un decodificador que usa la habilitación como entrada de dato |
| 7 segmentos | 74LS47 (ánodo común), 74LS48/CD4511 (cátodo común); 330 Ω por segmento |
