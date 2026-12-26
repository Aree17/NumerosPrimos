# Números primos

Programa en Java que lee números de un archivo de texto, identifica los primos, los muestra y cuenta cuántos hay. Fue desarrollado para la materia de Estructura de Datos.

## Cómo funciona

1. Cuenta las líneas de [`data.txt`](practica_1/src/data.txt) para crear un arreglo del tamaño justo.
2. Guarda los números en el arreglo.
3. Comprueba si cada número es primo buscando sus divisores.
4. Muestra los primos encontrados y su total.

| Clase | Función |
|---|---|
| [Controlador](practica_1/src/controller/ClasificarNumero.java) | Lee el archivo y clasifica los números |
| [Vista](practica_1/src/vista/vista.java) | Inicia el programa |

## Ejecución

Necesitas un JDK. Ejecuta los comandos desde `practica_1`, porque el programa busca los datos en `src/data.txt`:

```bash
git clone https://github.com/Aree17/NumerosPrimos.git
cd NumerosPrimos/practica_1
javac -encoding UTF-8 -sourcepath src -d bin src/vista/vista.java
java -cp bin vista.vista
```

Con los datos incluidos, el programa encuentra 1864 números primos, contando los repetidos.

## Participantes

- Arelys Ajila
- María Chuico
