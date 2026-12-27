[English](PYTHON.md) | **Español**

# 03 · De la pantalla a Python

Estos fragmentos conservan los nombres y mensajes originales de mis ejercicios. Son ejemplos independientes. La aplicación completa sigue pendiente.

## 11 y 12 de agosto · ¿Se puede autorizar una clase?

El diseño de reservas exige pago, disponibilidad y vigencia. El 11 escribí la condición `pago_confirmado and profesora_disponible and not paquete_vencido`. Al día siguiente me concentré en validar las dos primeras respuestas.

```python
pago = ""
profesora_disponible = ""

while pago != "si" and pago != "no":
    pago = input("¿Se realizo el pago? si/no: ").lower()
while profesora_disponible != "si" and profesora_disponible != "no":
    profesora_disponible = input("¿La profesora está disponible? si/no: ").lower()

if pago == "si":
    pago = True
else:
    pago = False
if profesora_disponible == "si":
    profesora_disponible = True
else:
    profesora_disponible = False

if pago and profesora_disponible:
    print ("Clase autorizada")
else:
    print ("Clase no autorizada")
```

Los ciclos solo aceptan **si** o **no**. La comprobación del vencimiento quedó fuera de ese ejercicio.

## 19 de noviembre · ¿Qué significa que quede una clase?

La consola pide alumno, estilo, clases compradas y clases disponibles. Una clase individual requiere mensajes propios antes de aplicar las reglas de renovación.

```python
if clases_compradas == 1 and clases_disponibles == 1:
    print("Clase individual pendiente")

elif clases_compradas == 1 and clases_disponibles == 0:
    print("Clase individual tomada")
```

Este fragmento supone que ya se ingresaron ambas cantidades.

## 26 de noviembre · ¿Es válido el saldo?

Limité la compra a cinco tamaños admitidos y acepté un saldo entre cero y la cantidad comprada, incluidos ambos extremos.

```python
paquetes_validos = [1, 5, 10, 15, 20]

while True:
    clases_compradas = int(input("¿Cuántas clases compró el alumno? "))
    if clases_compradas not in paquetes_validos:
        print(f"Error: {clases_compradas} no es un paquete válido. Solo se permiten paquetes de {paquetes_validos}.")
    else:
        print(f"¡Ok! Compra registrada por {clases_compradas} clases.")
        break

clases_disponibles = int(input("¿Cuántas clases tiene disponibles? "))

while clases_disponibles < 0 or clases_disponibles > clases_compradas:
    print(f"Error: Las clases disponibles deben estar entre 0 y {clases_compradas} (el paquete comprado).")
    clases_disponibles = int(input("Valide nuevamente las clases disponibles: "))
```

El ciclo valida un solo paquete. Queda por resolver cómo conciliar varias compras y manejar texto antes de convertirlo en entero. Los valores corresponden al prototipo. La configuración comercial definitiva queda pendiente.

---

[Inicio](README.es.md) · [Diseño](DESIGN.es.md) · [Cronología](HISTORY.es.md) · [Python](PYTHON.es.md) · [Pruebas](TESTS.es.md)
