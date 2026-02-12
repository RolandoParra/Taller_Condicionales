# Precio/Ganancia
 - programa en Python para determinar la ganancia de los productos de reventa de una tienda

## Análisis:
### Variable de entrada:
 - $P$ (Precio)

### Proceso:
 - $P > 3000$
 - true:
     - $G = P * 0.15$
     - $c = P + G$
 - False:
     - $P > 6000$
     - True:
         - $G = P * 0.25$
         - $c = P + G$
     - False:
         - $c = P + 500$

### Varaible de salida:
 - $c$

## Diseño:
![alt text](diagrama.png)

## Estructura:
 - Código implementado en el archivo "programa.py"