**English** | [Español](PYTHON.es.md)

# 03 · From the screen to Python

These are excerpts from my original exercises. Spanish variable names and prompts preserve the original code. They are independent examples, not a complete release.

## August 11–12 · Can staff authorize a lesson?

The booking design requires payment, instructor availability and a valid package. On August 11 I wrote the condition `pago_confirmado and profesora_disponible and not paquete_vencido`. The next day I focused on validating the first two answers.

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

The loops accept only **si** or **no**. Package expiry is still outside this exercise.

## November 19 · What does one lesson mean?

The console collects the student, dance style, classes purchased and classes remaining. A single lesson needs its own messages before applying renewal rules.

```python
if clases_compradas == 1 and clases_disponibles == 1:
    print("Clase individual pendiente")

elif clases_compradas == 1 and clases_disponibles == 0:
    print("Clase individual tomada")
```

This excerpt assumes both counts have already been entered.

## November 26 · Can the balance be correct?

I limited purchases to five supported sizes and allowed a balance from zero to the size purchased, inclusive.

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

The loop checks a single package. It cannot reconcile multiple purchases. Non-numeric input still needs handling before integer conversion. The values describe the prototype’s choices, not a permanent pricing policy.

---

[Overview](README.md) · [Design](DESIGN.md) · [Timeline](HISTORY.md) · [Python](PYTHON.md) · [Tests](TESTS.md)
