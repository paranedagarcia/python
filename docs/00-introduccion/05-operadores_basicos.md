---
id: operadores
title: "Operadores básicos"
sidebar_label: "🖥️ Operadores básicos"
description: "Operaciones básicos"
---

## **Operadores aritméticos**
:::info[Codigo:]
- https://colab.research.google.com/drive/1PBjQ5QWjprbD8ruNbMt2Z_TufHtEViZ7
:::

<PyEditor
  env="operadores"
  setup
  code={`numero1 = 20\nnumero2 = 7\nes_soleado = True\nes_fin_de_semana = False\nhay_oferta = True\nedad = 25`}
/>

```python run env="operadores" title="Operaciones aritméticas"
print("--- Ejemplos de Operaciones Aritméticas ---")

# Definimos dos números para las operaciones
numero1 = 20
numero2 = 7

# Suma
resultado_suma = numero1 + numero2
print(f"Suma de {numero1} y {numero2}: {resultado_suma}") 

# Resta
resultado_resta = numero1 - numero2
print(f"Resta de {numero1} y {numero2}: {resultado_resta}") 

```
Multiplicación de números.

```python run env="operadores" title="Multiplicación"
# Multiplicación
resultado_multiplicacion = numero1 * numero2
print(f"Multiplicación de {numero1} y {numero2}: {resultado_multiplicacion}") 
```
La división siempre devuelve un valor flotante (float).

```python run env="operadores" title="División"
# División
resultado_division = numero1 / numero2
print(f"División de {numero1} y {numero2}: {resultado_division}") 
```
La división entera (//) descarta la parte decimal.

```python run env="operadores" title="División Entera"
# División Entera
resultado_division_entera = numero1 // numero2
print(f"División Entera de {numero1} y {numero2}: {resultado_division_entera}") 
```

El módulo entrega el resto de la división.

```python run env="operadores" title="Módulo"
# Módulo
resultado_modulo = numero1 % numero2
print(f"Módulo de {numero1} y {numero2}: {resultado_modulo}") 
```
Potencia (**), el numero1 elevado a la potencia de el numero2).

```python run env="operadores" title="Potencia"
# Potencia (numero1 elevado a la potencia de numero2)
resultado_potencia = numero1 ** 2 # 20 elevado a la 2
print(f"Potencia de {numero1} al cuadrado: {resultado_potencia}") 

```

### Jerarquía de operaciones

```python run env="operadores" title="Jerarquía  de operadores"
# Jerarquía PEMDAS
# P: Parentesis
# E: exponenciacion
# M: multiplicacion
# D: division
# A: Adicion
# S: Sustracción
print((2 + 3) * (5 + 5))
```

## **Operaciones Lógicas**

Las operaciones lógicas evalúan condiciones y solo devuelven valores booleanos (True o False).

```python run env="operadores" title="Operaciones lógicas"
print("--- Ejemplos de Operaciones Lógicas ---")

# Variables booleanas para demostración
es_soleado = True
es_fin_de_semana = False
hay_oferta = True
edad = 25

```

**AND**

Todas las condiciones deben ser verdaderas (True)
```python run env="operadores" title="AND"
# Operador 'and' (Y lógico)
# Devuelve True si ambas condiciones son True
print(f"¿Es soleado Y es fin de semana? {es_soleado and es_fin_de_semana}") 
```
**OR**

Al menos una de las condiciones debe ser verdadera (True)
```python run env="operadores" title="OR"

# Operador 'or' (O lógico)
# Devuelve True si al menos una de las condiciones es True
print(f"¿Es soleado O hay oferta? {es_soleado or hay_oferta}") 

print(f"¿Es fin de semana O hay oferta? {es_fin_de_semana or hay_oferta}") 

```
**NOT**

```python run env="operadores" title="NOT"
# Operador 'not' (Negación lógica)
# Invierte el valor booleano (True se vuelve False, False se vuelve True)
print(f"¿NO es soleado? {not es_soleado}") 
print(f"¿NO es fin de semana? {not es_fin_de_semana}") 

```

Combinación de operadores lógicos y de comparación.
```python run env="operadores" title="Combinación de operadores"
# Una persona es apta si tiene más de 18 Y hay oferta
es_apto = (edad > 18) and hay_oferta
print(f"¿Es apto (mayor de 18 y hay oferta)? {es_apto}") 

```

Una persona puede ir a la playa si es soleado O si hay oferta (para comprar algo)
```python run env="operadores" title="Operadores"
# 
puede_ir_playa = es_soleado or hay_oferta
print(f"¿Puede ir a la playa (es soleado o hay oferta)? {puede_ir_playa}") 
```

Combinación de Operaciones Aritméticas y Lógicas en una Función.
```python run env="operadores" title="Operaciones Aritméticas y Lógicas"

def analizar_numero(numero):
    # Operación aritmética: duplicar el número
    numero_duplicado = numero * 2
    print(f"  Número original: {numero}")
    print(f"  Número duplicado: {numero_duplicado}")

    # Operaciones lógicas y aritméticas para determinar propiedades
    es_par = (numero % 2 == 0) # Comprueba si el número es par usando el módulo y comparación
    es_mayor_que_diez = (numero > 10) # Comprueba si es mayor que 10 usando comparación
    es_duplicado_interesante = (numero_duplicado > 20) and (not es_par) # Lógica con el duplicado

    # Usamos operaciones lógicas para decidir el mensaje de retorno
    if es_par and es_mayor_que_diez:
        return f"El número {numero} es PAR y MAYOR que 10. Su duplicado es {numero_duplicado}."
    elif not es_par and es_duplicado_interesante:
        return f"El número {numero} es IMPAR y su duplicado ({numero_duplicado}) es INTERESANTE (mayor que 20)."
    elif es_par:
        return f"El número {numero} es PAR pero no mayor que 10. Su duplicado es {numero_duplicado}."
    else: # Si es impar y su duplicado no es interesante
        return f"El número {numero} es IMPAR, y su duplicado ({numero_duplicado}) no es mayor que 20."


# Demostración de la función con varios números
print("\n--- Ejemplos de uso de la función ---")
print(analizar_numero(12)) # Par y mayor que 10
print(analizar_numero(7))  # Impar, duplicado 14 (no > 20)
print(analizar_numero(15)) # Impar, duplicado 30 ( > 20)
print(analizar_numero(6))  # Par y no mayor que 10

```

## **Ejemplos**

