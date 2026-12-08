[Regresar al índice](README.md)

# Latches y señal de reloj: el circuito que recuerda

**Diseño de Circuitos · Unidad 2: Análisis de la lógica secuencial · Semana 7**
Clase del lunes 30 de noviembre de 2026 · Docente: Luis Sinche Cueva

---

## 0. Objetivo y planteamiento

**Objetivo:** entender cómo un circuito con realimentación puede guardar un bit, construir los latches SR y D con compuertas universales, dibujar sus diagramas de tiempos y generar una señal de reloj con un NE555.

**Resultado de aprendizaje R2:** diseña e implementa circuitos lógicos secuenciales con técnicas de diseño clásico.

**Problema de partida:** se quiere un pulsador que encienda una lámpara al primer toque y la apague al segundo.

Con el pulsador suelto, la entrada vale lo mismo antes del primer toque que después del primero. Sin embargo, la salida debe ser distinta en cada caso: apagada la primera vez y encendida la segunda. Ninguna compuerta lógica sola puede hacerlo, porque una compuerta siempre da la misma salida para la misma entrada. Hace falta que el circuito **recuerde** lo que pasó antes, es decir, necesita **memoria**.

> Este problema se resuelve por completo con un flip-flop (ver sección 11). En esta semana se construye el ladrillo básico que lo hace posible: el latch.

---

## 1. Circuitos combinacionales y secuenciales

| | Combinacional | Secuencial |
|---|---|---|
| De qué depende la salida | solo de las entradas actuales | de las entradas y del estado almacenado |
| Modelo | `Y = f(X)` | `Y = f(X, estado)` |
| Cómo se consigue | no usa memoria | la salida se realimenta hacia la entrada |
| Ejemplos | decodificador, MUX, sumador | latch, flip-flop, contador, registro |

```
 Combinacional                 Secuencial

 X ──►[ Lógica ]──► Y          X ──►[ Lógica ]──► Y
                                      │     ▲
                                      ▼     │
                                    [ Memoria ]
```

**Idea clave:** el estado es la "memoria" del circuito. Con las mismas entradas, un circuito secuencial puede dar salidas diferentes según su historia.

---

## 2. Cómo se almacena un bit

### 2.1 El lazo de dos inversores

Si se conectan dos inversores en lazo (la salida de cada uno entra al otro), cada uno mantiene el valor del otro. El circuito queda en uno de dos estados estables:

| Estado | Q | Q' |
|:-:|:-:|:-:|
| 1 | 1 | 0 |
| 2 | 0 | 1 |

Un circuito con dos estados estables se llama **biestable** y guarda **1 bit**. Mientras tenga alimentación, mantiene su valor sin que nadie lo refresque.

El problema de este lazo es que no tiene entradas: no hay forma de elegir en qué estado queda. Las secciones siguientes resuelven eso.

### 2.2 Regla de paridad

Lo que decide si un lazo memoriza o oscila es la cantidad de inversores:

| Inversores en el lazo | Valor al regresar a la entrada | Resultado |
|:-:|---|---|
| Par | el mismo | estable: funciona como **memoria** |
| Impar | invertido | nunca se estabiliza: funciona como **oscilador** |

**Por qué un lazo impar oscila.** Con 3 inversores, se supone que la entrada del primero vale 1. Entonces el primero da 0, el segundo da 1 y el tercero da 0. Ese 0 vuelve a la entrada del primero y contradice la suposición inicial de 1. El valor cambia, da otra vuelta, vuelve a contradecirse, y así sin parar.

**Frecuencia de un lazo impar (oscilador en anillo).** Cada inversor tarda un tiempo `t_pd` en responder, y el cambio debe recorrer el lazo dos veces para completar un ciclo:

```
T ≈ 2 · n · t_pd        f ≈ 1 / (2 · n · t_pd)
```

*Ejemplo:* 3 inversores con `t_pd = 10 ns` dan `T ≈ 60 ns` y `f ≈ 16,7 MHz`. Esto muestra que el retardo de las compuertas, que normalmente es un defecto, puede aprovecharse para generar una señal.

---

## 3. NOR y NAND como inversores con control

Una compuerta NOR o NAND se comporta de dos maneras según el valor de una de sus entradas, a la que llamamos **entrada de control**:

| Compuerta | Control en reposo | Control activo |
|---|---|---|
| NOR | `0`: la otra entrada se invierte | `1`: la salida se fuerza a 0 |
| NAND | `1`: la otra entrada se invierte | `0`: la salida se fuerza a 1 |

Comprobación con las tablas de verdad:

- **NOR(A, 0) = A'**: invierte A. **NOR(A, 1) = 0**: siempre 0, sin importar A.
- **NAND(A, 1) = A'**: invierte A. **NAND(A, 0) = 1**: siempre 1, sin importar A.

Si en el lazo de dos inversores se reemplaza cada inversor por una NOR (o una NAND), la entrada libre de cada compuerta sirve de control. Así se obtiene un lazo de memoria que, además, se puede manejar desde afuera: eso es un **latch**.

---

## 4. Latch SR con compuertas NOR (activo en alto)

Dos NOR conectadas en cruz: la salida de cada una entra a la otra.

```
Q  = NOR(R, Q')  =  (R + Q')'
Q' = NOR(S, Q)   =  (S + Q)'
```

**Reposo:** `S = R = 0`. En ese caso las dos compuertas funcionan como inversores y el lazo conserva su valor.

| S | R | Q⁺ | Q'⁺ | Acción |
|:-:|:-:|:-:|:-:|---|
| 0 | 0 | Q | Q' | Memoria (conserva el valor) |
| 1 | 0 | 1 | 0 | Set (pone Q en 1) |
| 0 | 1 | 0 | 1 | Reset (pone Q en 0) |
| 1 | 1 | 0 | 0 | **Prohibido** |

`Q⁺` es el valor de Q después de aplicar las entradas; `Q` es el valor antes.

### 4.1 Paso a paso: cómo funciona el set

Se parte de `Q = 0`, `Q' = 1` y `R = 0`.

1. Se pone `S = 1`. La NOR de abajo tiene un 1 en la entrada, así que `Q' = 0`.
2. Ese 0 llega a la NOR de arriba, que ahora tiene `R = 0` y `Q' = 0`, por lo que `Q = 1`.
3. El 1 de Q vuelve a la NOR de abajo y refuerza `Q' = 0`.
4. Se suelta S (`S = 0`). La NOR de abajo sigue viendo `Q = 1` en su otra entrada, así que `Q'` se mantiene en 0.

El latch quedó en `Q = 1` aunque S volvió a 0. Ahí está la memoria: **un pulso breve en S basta para cambiar el estado, y el estado se queda**. El reset funciona igual, pero con R.

### 4.2 Ecuación característica

Reemplazando una ecuación en la otra:

```
Q⁺ = (R + Q')' = (R + (S + Q)')' = R' · (S + Q) = R'S + R'Q
```

Cuando `S·R = 0`, el término `R'S` se reduce a `S`, y queda:

```
Q⁺ = S + R'·Q      (válida con S·R = 0)
```

Se lee así: Q pasa a valer 1 si se hace set, o si ya valía 1 y no se hace reset.

### 4.3 Por qué no se debe usar S = R = 1

1. Q y Q' valen 0 al mismo tiempo, así que dejan de ser complementarias y el nombre "Q'" ya no tiene sentido: cada salida sale de su propia compuerta con su propia entrada.
2. Cuando S y R vuelven a 0 a la vez, las dos NOR ven entradas `(0, 0)` y quieren pasar a 1 al mismo tiempo. Con compuertas perfectamente idénticas, el latch oscilaría entre `11` y `00`. En la práctica una compuerta es un poco más rápida que la otra y "gana", pero **no se puede saber cuál**: el resultado es aleatorio (una **carrera**).
3. Regla de diseño: **`S·R = 0`** siempre, es decir, S y R nunca valen 1 a la vez.

### 4.4 Diagrama de tiempos de ejemplo

| Tramo | S | R | Q | Q' | Acción |
|---|:-:|:-:|:-:|:-:|---|
| Inicio | 0 | 0 | ? | ? | Estado desconocido al energizar |
| 1 | 1 | 0 | 1 | 0 | Set |
| 2 | 0 | 0 | 1 | 0 | Memoria |
| 3 | 0 | 1 | 0 | 1 | Reset |
| 4 | 0 | 0 | 0 | 1 | Memoria |
| 5 | 1 | 1 | 0 | 0 | **Prohibido** |
| 6 | 0 | 0 | ? | ? | **Indefinido**: se soltaron S y R a la vez |

Los tramos 1 a 4 en forma de onda (se supone `Q = 0` antes del tramo 1; el estado prohibido no se dibuja):

```
Tramo     1       2       3       4       
Acción    Set     Memoria Reset   Memoria 
S         ┌──────┐________________________
R         ________________┌──────┐________
Q         ┌──────────────┐________________
Q'        ________________┌───────────────
```

Dos observaciones útiles al leer el diagrama:

- Al encender el circuito, el latch arranca en un estado desconocido. Si importa el valor inicial, hay que forzarlo con un set o un reset.
- En el tramo 5, `Q` y `Q'` valen lo mismo (0 y 0). Esa es la señal de que se entró al estado prohibido.

---

## 5. Latch S'R' con compuertas NAND (activo en bajo)

El mismo lazo, pero con NAND:

```
Q  = NAND(S', Q')  =  (S' · Q')'
Q' = NAND(R', Q)   =  (R' · Q)'
```

**Reposo:** `S' = R' = 1` (las NAND funcionan como inversores).

| S' | R' | Q⁺ | Q'⁺ | Acción |
|:-:|:-:|:-:|:-:|---|
| 1 | 1 | Q | Q' | Memoria |
| 0 | 1 | 1 | 0 | Set |
| 1 | 0 | 0 | 1 | Reset |
| 0 | 0 | 1 | 1 | **Prohibido** |

Las entradas son **activas en bajo**: se actúa llevándolas a 0, y el reposo es 1.

### 5.1 NOR frente a NAND

| | Latch SR (NOR) | Latch S'R' (NAND) |
|---|---|---|
| Nivel de reposo | `S = R = 0` | `S' = R' = 1` |
| Nivel que actúa | 1 (activo en alto) | 0 (activo en bajo) |
| Estado prohibido | `S = R = 1` | `S' = R' = 0` |
| Salidas en el prohibido | `Q = Q' = 0` | `Q = Q' = 1` |
| Regla de diseño | `S·R = 0` | `S'+R' = 1` (no activar ambas) |

Ambos latches se comportan igual; solo cambia el nivel lógico con el que se les da la orden.

### 5.2 Aplicación: eliminar el rebote de un pulsador

Cuando se pulsa un interruptor mecánico, los contactos "rebotan": durante unos pocos milisegundos la señal salta entre 0 y 1 antes de estabilizarse. Para un circuito digital rápido, eso son muchos pulsos falsos.

Un latch S'R' lo corrige: se usa un interruptor de dos posiciones (inversor), con un contacto a `S'`, el otro a `R'` y el común a GND, y cada entrada con una resistencia de 10 kΩ a +5 V. Al tocar un contacto por primera vez, el latch cambia de estado; los rebotes posteriores solo llevan esa entrada de 0 a 1, que es la condición de memoria, y la salida queda limpia.

---

## 6. Latch D: sin estado prohibido

El latch SR tiene el inconveniente del estado prohibido. El latch D lo elimina anteponiendo al latch S'R' una etapa de control con dos NAND, de modo que `S'` y `R'` nunca se activen a la vez.

```
S' = NAND(D, EN)
R' = NAND(EN, S')
```

Valores internos:

| EN | D | S' | R' | Acción del latch S'R' | Q⁺ |
|:-:|:-:|:-:|:-:|---|:-:|
| 0 | x | 1 | 1 | Memoria | Q |
| 1 | 0 | 1 | 0 | Reset | 0 |
| 1 | 1 | 0 | 1 | Set | 1 |

Como `R'` depende de `S'`, es imposible que ambas valgan 0 al mismo tiempo.

| EN | D | Q⁺ | Acción |
|:-:|:-:|:-:|---|
| 0 | x | Q | Retiene el valor anterior |
| 1 | 0 | 0 | Copia D |
| 1 | 1 | 1 | Copia D |

- Con `EN = 1` el latch es **transparente**: Q sigue a D, y si D cambia, Q cambia también.
- Con `EN = 0` **retiene**: el último valor de D queda guardado y D ya no afecta a Q.
- El circuito completo usa 4 compuertas NAND, es decir, **un solo integrado 74LS00**.

**Latch D comerciales:** el 74LS75 trae cuatro latches D en un chip y el 74LS373 trae ocho (con salidas de tres estados). Son la forma habitual de guardar un dato de varios bits, por ejemplo para retener una lectura mientras se muestra en un display.

---

## 7. La señal de reloj

Es una onda cuadrada periódica que marca el ritmo de todo el sistema: indica cuándo los circuitos secuenciales pueden tomar o actualizar datos.

```
        ┌────┐    ┌────┐    ┌────┐
        │    │    │    │    │    │
   ─────┘    └────┘    └────┘    └────
        ↑    ↓
     subida  bajada
        |<-- T -->|
        |<t_H>|
```

| Concepto | Definición |
|---|---|
| Período `T` | tiempo que dura un ciclo completo (alto + bajo) |
| `t_H` y `t_L` | tiempo en nivel alto y tiempo en nivel bajo; `T = t_H + t_L` |
| Frecuencia `f` | ciclos por segundo: `f = 1 / T` |
| Ciclo de trabajo `D` | porcentaje del período en nivel alto: `D = (t_H / T) × 100 %` |
| Flanco de subida | cambio de 0 a 1 |
| Flanco de bajada | cambio de 1 a 0 |

*Ejemplo:* un reloj con `T = 2 ms` tiene `f = 500 Hz`. Si `t_H = 0,5 ms`, entonces `D = 25 %`.

Un ciclo de trabajo del 50 % significa que la señal pasa el mismo tiempo en alto que en bajo.

---

## 8. Tiempos que limitan a un latch

Un latch no responde instantáneamente, y el dato debe respetar ciertas ventanas de tiempo alrededor de la señal de habilitación.

| Parámetro | Qué significa |
|---|---|
| `t_pd` | retardo de propagación: lo que tarda un cambio en la entrada en aparecer en la salida |
| `t_su` (setup) | D debe estar estable **antes** de que EN baje |
| `t_h` (hold) | D debe mantenerse estable **después** de que EN baje |

```
 D   ─────────┐ ← debe estar fijo en t_su y t_h
              │
 EN  ─────────┘ ← EN baja: se guarda D
        |t_su|t_h|
```

Si D cambia justo dentro de esa ventana, el latch puede caer en **metaestabilidad**: la salida queda en un nivel intermedio o indeciso durante un tiempo antes de definirse en 0 o 1. Es como una pelota en la cima de una colina: puede caer a cualquier lado y tarda un tiempo impredecible en decidirse. En un sistema real, esto puede provocar errores difíciles de reproducir.

**Cómo evitarla:** respetar los tiempos `t_su` y `t_h` que da el fabricante en la hoja de datos, y no cambiar D en el momento exacto en que EN baja.

---

## 9. Generar el reloj con un NE555 (modo astable)

El NE555 es un integrado temporizador. En modo **astable** no tiene ningún estado estable: su salida pasa continuamente de 1 a 0 y de 0 a 1, generando una onda cuadrada que sirve de reloj.

### 9.1 Cómo funciona

El condensador `C` se carga y se descarga entre dos umbrales internos del 555: un tercio y dos tercios de VCC.

1. **Carga:** `C` se carga a través de `R1 + R2` hasta llegar a 2/3 de VCC. Durante este tiempo la salida está en alto (`t_H`).
2. **Descarga:** al llegar a 2/3, el pin 7 pone a tierra el nodo entre R1 y R2, y `C` se descarga solo a través de `R2` hasta 1/3 de VCC. La salida está en bajo (`t_L`).
3. Al llegar a 1/3, el ciclo vuelve a empezar.

Como la carga pasa por `R1 + R2` y la descarga solo por `R2`, el tiempo en alto siempre es mayor que el tiempo en bajo.

### 9.2 Fórmulas

```
t_H = 0,693 · (R1 + R2) · C
t_L = 0,693 · R2 · C
T   = t_H + t_L = 0,693 · (R1 + 2·R2) · C
f   = 1,44 / [(R1 + 2·R2) · C]
D   = (R1 + R2) / (R1 + 2·R2)
```

Con unidades: R en ohmios, C en faradios, tiempos en segundos y f en hercios.

El ciclo de trabajo siempre queda por encima del 50 %. Para acercarse a 50 %, se usa un `R2` mucho mayor que `R1`.

### 9.3 Ejemplo 1: calcular f y D

**Datos:** R1 = 10 kΩ, R2 = 68 kΩ, C = 10 µF

- `t_H = 0,693 · 78 kΩ · 10 µF ≈ 0,54 s`
- `t_L = 0,693 · 68 kΩ · 10 µF ≈ 0,47 s`
- `T ≈ 1,01 s`, entonces **f ≈ 0,99 Hz**
- `D = 78 / 146 ≈ 53 %`

Un LED conectado a la salida parpadea aproximadamente una vez por segundo.

### 9.4 Ejemplo 2: otros valores

**Datos:** R1 = 1 kΩ, R2 = 47 kΩ, C = 1 µF

- `R1 + 2·R2 = 95 kΩ`
- `T = 0,693 · 95 kΩ · 1 µF ≈ 65,8 ms`, entonces **f ≈ 15,2 Hz**
- `D = 48 / 95 ≈ 50,5 %`

Con R1 mucho menor que R2 el ciclo de trabajo queda casi en 50 %.

### 9.5 Ejemplo 3: diseño inverso

**Meta:** una señal de unos 1 kHz con C = 100 nF.

1. Se despeja la suma: `R1 + 2·R2 = 1,44 / (f · C) = 1,44 / (1000 · 100 nF) = 14,4 kΩ`.
2. Se elige `R1 = 1 kΩ`, entonces `R2 = (14,4 − 1) / 2 = 6,7 kΩ`; el valor comercial más cercano es 6,8 kΩ.
3. Comprobación: `f = 1,44 / (14,6 kΩ · 100 nF) ≈ 986 Hz` y `D = 7,8 / 14,6 ≈ 53 %`.

### 9.6 Conexiones

| Pin | Función | Conexión |
|:-:|---|---|
| 8 | VCC | +5 V |
| 4 | RST (reset) | +5 V (si queda al aire, el 555 puede detenerse) |
| 1 | GND | GND |
| 7 | DIS (descarga) | punto entre R1 y R2 |
| 6 | THR (umbral) | unido al pin 2 y al nodo R2/C |
| 2 | TRG (disparo) | unido al pin 6 |
| 3 | Salida | reloj; con un LED, usar una resistencia de unos 330 Ω |
| 5 | CTRL | condensador de 10 nF a GND (recomendado, reduce el ruido) |

El esquema es: `+5 V → R1 → R2 → C → GND`, con el pin 7 en la unión R1–R2 y los pines 6 y 2 en la unión R2–C.

---

## 10. Montaje práctico con el 74LS00

El 74LS00 contiene 4 compuertas NAND de 2 entradas. Con él se arman tanto el latch S'R' (2 compuertas) como el latch D (4 compuertas).

### 10.1 Distribución de pines

| Compuerta | Entradas | Salida |
|:-:|:-:|:-:|
| 1 | pines 1 y 2 | pin 3 |
| 2 | pines 4 y 5 | pin 6 |
| 3 | pines 9 y 10 | pin 8 |
| 4 | pines 12 y 13 | pin 11 |

Alimentación: **pin 14 a +5 V** y **pin 7 a GND**, con un condensador de 0,1 µF entre ambos cerca del integrado.

### 10.2 Latch S'R' con 2 NAND (compuertas 1 y 2)

| Conexión | Detalle |
|---|---|
| Entrada `S'` | pin 1 |
| Entrada `R'` | pin 5 |
| Salida `Q` | pin 3, que se realimenta al pin 4 |
| Salida `Q'` | pin 6, que se realimenta al pin 2 |

Se conecta un LED con resistencia de 330 Ω a cada salida para ver el estado. En reposo, `S'` y `R'` deben estar en 1; para probar, se llevan a 0 de a una (set o reset).

### 10.3 Latch D con 4 NAND (todo el 74LS00)

| Compuerta | Función | Entradas | Salida |
|:-:|---|---|:-:|
| 1 | `S' = NAND(D, EN)` | pin 1 = `D`, pin 2 = `EN` | pin 3 |
| 2 | `R' = NAND(EN, S')` | pin 4 = `EN` (unido al pin 2), pin 5 = `S'` (unido al pin 3) | pin 6 |
| 3 | `Q = NAND(S', Q')` | pin 9 = `S'` (unido al pin 3), pin 10 = `Q'` (unido al pin 11) | pin 8 |
| 4 | `Q' = NAND(R', Q)` | pin 12 = `Q` (unido al pin 8), pin 13 = `R'` (unido al pin 6) | pin 11 |

`D` y `EN` son las dos entradas del circuito; `Q` sale por el pin 8 y `Q'` por el pin 11. Prueba: con `EN = 1` y `D = 1` el latch queda en `Q = 1`; al bajar `EN` a 0, cambiar `D` ya no afecta a `Q`.

### 10.4 Errores frecuentes

| Error | Consecuencia | Solución |
|---|---|---|
| Entradas sin conectar | lecturas inestables por ruido (en TTL se leen como 1 pero no es confiable) | usar pull-up de 10 kΩ a +5 V |
| Probar S' = R' = 0 y soltar a la vez | resultado impredecible | soltar una entrada antes que la otra |
| Esperar que Q arranque en un valor fijo al energizar | el estado inicial es desconocido | hacer un set o un reset al inicio |
| Cambiar D mientras EN baja (latch D) | metaestabilidad | mantener D estable antes y después de bajar EN |
| Dejar el pin 4 del 555 al aire | el reloj puede detenerse | conectar el pin 4 a +5 V |
| Olvidar el GND común entre el 555 y el 74LS00 | señales sin referencia | unir todas las tierras |

---

## 11. Latch y flip-flop: qué viene después

El latch D es **sensible al nivel**: mientras `EN = 1` está abierto y Q sigue a D, así que una variación de D durante ese tiempo pasa directamente a la salida.

Un **flip-flop** es **sensible al flanco**: toma el valor de D solo en el instante de un flanco del reloj (por ejemplo, el de subida) y lo mantiene hasta el siguiente. Esto es mucho más predecible en circuitos grandes porque todos cambian a la vez, en un instante exacto.

| | Latch | Flip-flop |
|---|---|---|
| Se activa por | nivel de EN | flanco del reloj |
| Mientras está activo | transparente (Q sigue a D) | Q solo cambia en el flanco |
| Uso típico | retener un dato | contadores, registros, máquinas de estados |

**Volviendo al reto del pulsador:** si se conecta la salida `Q'` de un flip-flop a su entrada D, en cada flanco el flip-flop invierte su estado. Eso reproduce el comportamiento "primer toque enciende, segundo toque apaga". Con un latch D transparente esto no funciona: con `EN = 1`, el valor `Q'` vuelve a D y Q oscila sin control, porque el lazo se vuelve de número impar de inversiones.

En un montaje real, el pulsador debe pasar antes por el antirrebote de la sección 5.2; si no, los rebotes producirían varios flancos por cada toque y el estado cambiaría varias veces.

---

## 12. Resumen

| Tema | Idea clave |
|---|---|
| Realimentación | un lazo par guarda un bit; un lazo impar oscila |
| NOR y NAND | se comportan como inversores o se bloquean según una entrada de control |
| Latch SR (NOR) | activo en alto; reposo `S = R = 0`; nunca `S = R = 1` |
| Latch S'R' (NAND) | activo en bajo; reposo `S' = R' = 1`; nunca `S' = R' = 0` |
| Latch D | transparente con EN = 1, retiene con EN = 0; sin estado prohibido; un solo 74LS00 |
| Reloj | T, f, ciclo de trabajo, flancos; se genera con un NE555 astable |
| Tiempos | `t_pd`, `t_su` y `t_h`; incumplirlos produce metaestabilidad |
| Siguiente paso | el flip-flop reacciona al flanco del reloj y no al nivel |
