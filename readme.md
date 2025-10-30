/*
======================================
README: Cifrador XOR Simple en Python
======================================

Este es un script de Python simple que demuestra el principio del 
cifrado XOR usando una clave de un solo carácter.

---
Descripción del Código
---

El script implementa un cifrado XOR básico, que es un tipo de 
cifrado simétrico. Utiliza la misma función y la misma clave 
tanto para cifrar como para descifrar, aprovechando que la 
operación XOR es su propia inversa.

(Texto_Plano ^ Clave) = Texto_Cifrado
(Texto_Cifrado ^ Clave) = Texto_Plano

---
Componentes
---

1. gen_llave()
   - Función: Genera una clave aleatoria.
   - Lógica: Escoge un número entero (0 o 1) al azar y lo 
     convierte a su representación en string ('0' o '1').
   - Retorna: El string '0' o el string '1'.

2. EncryptDencrypt(input, llave)
   - Función: Cifra o descifra un string de entrada.
   - Lógica:
     - Recorre cada carácter del 'input'.
     - Convierte el carácter a su valor numérico ASCII (ej: ord('h')).
     - Convierte la 'llave' a su valor numérico ASCII (ej: ord('0') u ord('1')).
     - Realiza una operación XOR (^) entre los dos números.
     - Convierte el número resultante de nuevo a un carácter (chr(...)).
     - Añade este nuevo carácter al resultado.
   - Retorna: El string cifrado o descifrado.

---
Flujo de Ejecución
---

1. Se genera UNA llave aleatoria ('0' o '1') y se guarda en la 
   variable 'llave'.
2. Se llama a `EncryptDencrypt` con el texto "hola" y la 'llave' 
   para CIFRAR el mensaje.
3. Se llama a `EncryptDencrypt` otra vez, usando el texto cifrado 
   y la MISMA 'llave' para DESCIFRAR el mensaje.
4. Se imprimen el texto cifrado (que se verá como texto basura si 
   la clave es '1') y el texto descifrado (que volverá a ser "hola").

---
Cómo usar
---

Guarda el código de Python como un archivo (ej: `cifrado.py`) y 
ejecútalo con Python 3:

$ python cifrado.py

---
Ejemplo de Salida
---

(La salida variará dependiendo de la llave aleatoria '0' o '1')

Si la llave generada es '1':
Cidrado:  gokb
Descifrado hola

Si la llave generada es '0':
Cidrado:  hola
Descifrado hola

*/