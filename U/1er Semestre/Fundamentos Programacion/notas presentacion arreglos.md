[[Fundamentos programacion]]
#fp 

- **Diapositiva 2 Concepto de Arreglos y Tipos**
    
    - Definición: Un arreglo guarda varios datos que pertenecen a una misma especificación en un solo lugar.
        
    - Analogía de la caja: Espacio con divisiones para meter, sacar y ver datos cuando se necesiten.
        
    - Analogía del archivero: Cada dato conserva su lugar exacto; si sacas uno y no es el que buscas, lo guardas igual.
        
    - Unidimensional o Vector: Datos organizados en línea recta ya sea en horizontal o vertical en una sola dimensión.
        
    - Bidimensional o Matriz: Filas y columnas organizadas como una hoja de Excel, equivalente a varios vectores juntos.
        
- **Diapositiva 3 Vectores Estructura de una dimensión**
    
    - Tipo de dato: Define qué tipo de datos guarda como por ejemplo números enteros.
        
    - Variable y nombre: Se declara y se identifica con un nombre como por ejemplo edades.
        
    - Longitud: Indica cuántos datos puede guardar como por ejemplo cinco posiciones.
        
    - Posiciones: Empiezan estrictamente en cero por lo que el último índice disponible es longitud menos uno.
        
    - Requisito técnico: En PSeInt es necesario configurar el lenguaje en modo estricto para que los vectores funcionen correctamente.
        
- **Diapositiva 4 PSeInt y Vectores**
    
    - Paso uno definir la variable: Declarar el tipo de dato que guardará el vector.
        
    - Paso dos nombre y longitud: Usar la instrucción Dimension para fijar cuántas posiciones tendrá.
        
    - Paso tres asignar valores: Cada posición recibe un dato asignado del tipo definido.
        
    - Paso cuatro comprobar: Imprimir el valor de la posición deseada.
        
- **Diapositiva 5 Ejemplo 1 Promedio de calificaciones**
    
    - Propósito: El usuario ingresa una cantidad de calificaciones y el programa las guarda, suma y promedia.
        
    - Estructura lógica: Utiliza variables reales y enteras, solicita la cantidad de notas, dimensiona el arreglo dinámicamente y emplea un ciclo Para desde cero hasta la cantidad menos uno para la lectura y acumulación de la suma antes de calcular el promedio final.
        
- **Diapositiva 6 Ejemplo 2 Llenar y mostrar un vector**
    
    - Propósito: Demostrar el flujo clásico de un arreglo utilizando dos ciclos independientes.
        
    - Primer ciclo: Guarda los números ingresados por el usuario en cada posición del arreglo a uno.
        
    - Segundo ciclo: Recorre el arreglo ya lleno para imprimir en pantalla el contenido de cada índice.
        
- **Diapositiva 7 Matriz Dos índices**
    
    - Funcionamiento: Utiliza dos direcciones para ubicar una sola celda identificada como matriz de i y j.
        
    - Coordenadas: El primer índice i elige la fila y el segundo j elige la columna.
        
    - Ejemplo visual: Una cuadrícula de tres por tres contiene nueve posiciones en total.
        
- **Diapositiva 8 Recorrido de una Matriz**
    
    - Dimensiones y elementos: Una matriz de cuatro filas por tres columnas da un total de doce elementos.
        
    - Direccionalidad: El índice i avanza verticalmente en las filas y el índice j avanza horizontalmente en las columnas para permitir un recorrido sistemático.
        
- **Diapositiva 9 Arreglo 3D Tridimensional**
    
    - Estructura: Añade una tercera dimensión que simula un volumen o cubo de datos.
        
    - Sintaxis de coordenadas: Se rige bajo la estructura de Cubo con profundidad, fila y columna.
        
    - Aplicación: Permite señalar una celda exacta dentro de un espacio de tres coordenadas como por ejemplo cubo uno uno dos.
        
- **Diapositiva 10 Ejemplo Práctico Matriz 3x3**
    
    - Algoritmo completo: Utiliza ciclos anidados con un Para dentro de otro Para para interactuar con las filas i y las columnas j.
        
    - Llenado: Lee los valores ingresados por el usuario mediante la lectura directa en la posición i y j de la matriz.
        
    - Impresión: Muestra los datos en pantalla utilizando la instrucción Escribir Sin Saltar para conservar la estructura de filas y columnas.
        
- **Diapositiva 11 Acumuladores en Matrices**
    
    - Concepto de acumulación: Cada celda procesada alimenta de forma continua a una misma variable acumuladora mediante la fórmula suma asigna suma más el valor de la matriz en i y j.
        
    - Regla de oro: Acumular equivale a recordar el valor anterior más actualizar con el nuevo valor de la celda.
        
- **Diapositiva 12 Aplicaciones y Ventajas**
    
    - Videojuegos: Mapas, tableros y mundos virtuales con coordenadas de fila y columna.
        
    - Imágenes: Manejo de alto, ancho y color mediante píxeles.
        
    - Ciencia de datos: Organización de observaciones y variables.
        
    - Algoritmos de rutas: Costos y estados dinámicos.
        
    - Ventajas principales: Menos variables necesarias, agrupación de datos relacionados y procesamiento repetible automatizado.