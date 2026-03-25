Tarea #2
1. Díaz González Alejandra
2. Ramírez Rosales Ángel Yael
3. Vargas Ortíz Carlos "Lider"
4. Zamora Gómez Nery Gabriel

Respuestas al primer ejercicio

"""
Ejercicio 1: Evaluación de expresiones.
Evalúa las expresiones escribiendo paso a paso el cálculo.
Además, indica qué tipo de dato es el resultado (salida).
"""

# exp1
# (3**4 - 2//4.5) < (5*2**5 - 1.5) or (3/2 == 3//2)


# 1. (3**4 - 2//4.5) < (5*2**5 - 1.5)
# 3**4 = 81
# 2//4.5 = 0.0  (división entera (int) con float)
# 81 - 0.0 = 81.0

# 2**5 = 32
# 5 * 32 = 160
# 160 - 1.5 = 158.5

# Comparación
# 81.0 < 158.5 → True

# 2. (3/2 == 3//2)
# 3/2 = 1.5
# 3//2 = 1
# 1.5 == 1 →  False

# Resultado
# True or False → True

exp1 = True
# Tipo de dato: bool



# exp2
# 2.3 ** ((34 % 13) + .8) / (2 * 6) // 3.0


# 1. (34 % 13) + .8)
# 34 % 13 = 8
# 8 + 0.8 = 8.8

# 2. 2.3 ** ((34 % 13) + .8)
# 2.3 ** 8.8 ≈ 1524.0

# 3. 2.3 ** ((34 % 13) + .8) / (2 * 6)
# 2 * 6 = 12
# 1524.0 / 12 = 127.0

# 4. 3 ** ((34 % 13) + .8) / (2 * 6) // 3.0
# 127.0 // 3.0 = 42.0 (División entera (int) con float)

exp2 = 42.0
# Tipo de dato:  float



# exp3
# 3.0 != 3 and 2 // 2.0 == 2 / 2


# 3.0 != 3 → False

# 2 // 2.0 = 1.0
# 2 / 2 = 1.0
# 1.0 == 1.0 → True

# Resultado 
# False and True → False
# Como la primera parte del 'and' es False, el resultado es False

exp3 = False
# Tipo de dato: bool




# exp4
# 5 + 1**2 + 5/2 % -2


# 1**2 = 1
# 5 / 2 = 2.5

# 2.5 % -2 = -1.5

# 5 + 1 = 6
# 6 + (-1.5) = 4.5

exp4 = 4.5
# Tipo de dato: float




# exp5
# 3 - 2j + 5j

# -2j + 5j = 3j
# 3 + 3j

exp5 = 3 + 3j
# Tipo de dato: complex



# FIN DEL SCRIPT 
