[Regresar al índice](README.md)

# Latches y señal de reloj: el circuito que recuerda

**Diseño de Circuitos · Unidad 2 · Semana 7**
Clase del lunes 30 de noviembre de 2026 · Docente: Luis Sinche Cueva

---

## 0. Objetivo y reto inicial

**Objetivo:** explicar cómo un circuito con realimentación almacena un bit, construir los latches SR y D con compuertas universales y trazar su diagrama de tiempos, incluida la señal de reloj generada con un 555.

**Resultado de aprendizaje R2:** diseña e implementa circuitos lógicos secuenciales utilizando técnicas de diseño clásico.

**Reto:** un pulsador debe encender una lámpara con el primer toque y apagarla con el segundo. Con el pulsador suelto la entrada es la misma en ambos casos, pero la salida es distinta → hace falta **memoria**.

---

## 1. Combinacional vs. secuencial

| | Combinacional | Secuencial |
|---|---|---|
| La salida depende de | solo las entradas presentes | entradas + estado guardado |
| Modelo | `Y = f(X)` | `Y = f(X, estado)` |
| Cómo se logra | — | realimentación: la salida vuelve a entrar |

---

## 2. Cómo se guarda un bit

- Dos inversores en lazo se sostienen mutuamente → **dos estados estables** (Q = 1 o Q = 0) = **biestable** = **1 bit**.
- Regla de paridad del lazo:

| Nº de inversores | El valor regresa | Resultado |
|:-:|---|---|
| Par | igual | estable → **memoria** |
| Impar | invertido | nunca se estabiliza → **oscilador** |

### NOR y NAND como "inversores con interruptor"

| Compuerta | Control en reposo | Control activo |
|---|---|---|
| NOR | `0` → invierte la otra entrada | `1` → fuerza la salida a 0 |
| NAND | `1` → invierte la otra entrada | `0` → fuerza la salida a 1 |

Esto permite construir lazos de memoria que además se controlan desde fuera.

---

## 3. Latch SR con compuertas NOR (activo en alto)

Reposo: `S = R = 0`.

| S | R | Q⁺ | Q'⁺ | Acción |
|:-:|:-:|:-:|:-:|---|
| 0 | 0 | Q | Q' | Memoria |
| 1 | 0 | 1 | 0 | Set |
| 0 | 1 | 0 | 1 | Reset |
| 1 | 1 | 0 | 0 | **Prohibido** |

Ecuación característica: `Q⁺ = S + R'·Q` (con `S·R = 0`)

### ¿Por qué S = R = 1 está prohibido?

1. Q y Q' valen 0 a la vez: dejan de ser complementarias.
2. Q' ya no sale de un inversor, sino de otra compuerta con su propia entrada.
3. Al soltar S y R simultáneamente hay una **carrera** y el resultado es aleatorio.
4. Regla de diseño: **`S·R = 0`**.

### Diagrama de tiempos

Secuencia: inicio (Q indefinido) → **set** → memoria → **reset** → memoria → **prohibido** (Q = Q' = 0) → al soltar ambos, **indefinido**.

---

## 4. Latch S'R' con compuertas NAND (activo en bajo)

Reposo: `S' = R' = 1`.

| S' | R' | Q⁺ | Q'⁺ | Acción |
|:-:|:-:|:-:|:-:|---|
| 1 | 1 | Q | Q' | Memoria |
| 0 | 1 | 1 | 0 | Set |
| 1 | 0 | 0 | 1 | Reset |
| 0 | 0 | 1 | 1 | **Prohibido** |

Simetría: en el NOR el prohibido da Q = Q' = 0; en el NAND da Q = Q' = 1.

---

## 5. Latch D: sin estado prohibido

Se antepone al latch S'R' una etapa de control con dos NAND, de modo que S' y R' nunca se activen a la vez.

| EN | D | Q⁺ | Acción |
|:-:|:-:|:-:|---|
| 0 | x | Q | Retiene |
| 1 | 0 | 0 | Copia D |
| 1 | 1 | 1 | Copia D |

- `EN = 1` → **transparente** (Q sigue a D).
- `EN = 0` → **retiene** el último valor.
- Usa 4 NAND = un solo **74LS00**.

---

## 6. La señal de reloj

Señal cuadrada periódica que sincroniza el sistema.

| Concepto | Definición |
|---|---|
| Período `T` | duración de un ciclo completo |
| Frecuencia | `f = 1 / T` |
| Ciclo de trabajo | `D = (t_H / T) × 100 %` |
| Flanco de subida | transición 0 → 1 |
| Flanco de bajada | transición 1 → 0 |

---

## 7. Tiempos que limitan a un latch

| Parámetro | Significado |
|---|---|
| `t_pd` | retardo de propagación entrada → salida |
| `t_su` (setup) | D debe estar estable **antes** de que EN baje |
| `t_h` (hold) | D debe seguir estable **después** de que EN baje |

Si no se respetan `t_su` y `t_h` aparece la **metaestabilidad**: la salida queda indeterminada durante un tiempo.

---

## 8. Generar el reloj con NE555 (modo astable)

```
t_H = 0,693 · (R1 + R2) · C
t_L = 0,693 · R2 · C
f   = 1,44 / [(R1 + 2·R2) · C]
```

**Ejemplo:** R1 = 10 kΩ, R2 = 68 kΩ, C = 10 µF

- `t_H = 0,693 · 78 kΩ · 10 µF ≈ 0,54 s`
- `t_L = 0,693 · 68 kΩ · 10 µF ≈ 0,47 s`
- **f ≈ 0,99 Hz** y **D ≈ 53 %** → un LED parpadea aproximadamente una vez por segundo.

**Montaje:** pin 8 (VCC) y pin 4 (RST) a +5 V; pin 1 a GND; pin 7 entre R1 y R2; pines 6 y 2 unidos a R2/C; salida en el pin 3; capacitor de 10 nF en el pin 5 (recomendado).

---

## 9. Taller resuelto: diagrama de tiempos del latch S'R'

| Intervalo | S' | R' | Acción | Q | Q' |
|:-:|:-:|:-:|---|:-:|:-:|
| 1 | 1 | 1 | inicio (indefinido) | ? | ? |
| 2 | 0 | 1 | set | 1 | 0 |
| 3 | 1 | 1 | memoria | 1 | 0 |
| 4 | 1 | 0 | reset | 0 | 1 |
| 5 | 1 | 1 | memoria | 0 | 1 |
| 6 | 0 | 1 | set | 1 | 0 |
| 7 | 0 | 0 | **prohibido** | 1 | 1 |
| 8 | 1 | 0 | reset | 0 | 1 |

Claves: en el intervalo 7, Q = Q' = 1; en el 8, R' sigue en 0, así que el reset queda definido (Q = 0). Si S' y R' se soltaran a la vez, el resultado sería indefinido.

---

## 10. Tarea y práctica de la semana

- **Aprendizaje autónomo:** lectura de latches y biestables asíncronos (texto base) y cuestionario de autoevaluación N.º 06 en el aula virtual.
- **APE 06 · Almacenamiento de un bit:** martes 1/dic montaje en laboratorio; miércoles 2/dic demostración por grupo.
- **Material por grupo:** 1 × 74LS00, 1 × NE555 y los componentes de la guía.

---

## 11. Resumen

| Tema | En una línea |
|---|---|
| Realimentación | lazo par guarda un bit; lazo impar oscila |
| Latch SR | NOR activo en alto, NAND activo en bajo; evitar S y R activos a la vez |
| Latch D | transparente con EN = 1, retiene con EN = 0; un solo 74LS00 |
| Reloj | T, f, ciclo de trabajo, t_pd, t_su, t_h; NE555 astable |

## 12. Autoevaluación

1. ¿Qué pasa en un lazo de 4 inversores? ¿Y en uno de 5?
2. Completa Q y Q' de un latch SR con NOR para `S: 0,1,0,0,1` y `R: 0,0,0,1,1`.
3. ¿Por qué el latch D no tiene estado prohibido?
4. Calcula f y D de un 555 astable con R1 = 1 kΩ, R2 = 10 kΩ y C = 100 µF.
