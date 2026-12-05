#Tis1 
[[TI]]

---
# Evaluación de desempeños de un sistemas de información
## 1. Desempeño de un sistema y carga del sistema
Es la capacidad que tiene un sistema de TI para realizar sus funciones de meneara eficiente, rápida y confiable.

**La evaluación de desempeño**
- Cualitativa: Se apoya en la observación
- Cuantitativa: La Evaluación de recursos utilizados

Ejemplos 
Cualitativa
1. Calidad visual UX/UI, usabilidad de la interfaz.
2. Sensación de fluidez del sistema
3. Claridad de errores
Cuantitativa
4. El tiempo de respuesta
5. Uso de CPU
6. Tasa de errores

**Carga del sistema**
Es la cantidad de trabajo de procesos o solicitudes que un sistema de TI debe atender
en un momento determinado.

La carga y el desempeño están directamente relacionados ya que la cantidad de trabajo influye en el uso de recursos y en su capacidad para responder cuando la carga aumenta, el sistema necesita mas recursos para atender las tareas. si supera su capacidad disponible, puede representar tiempos de respuesta más largos, lentitud o interrupciones.

## 2. Que es una métrica de desempeño
El tiempo de respuesta es el intervalo total que transcurre desde que un usuario o un componente del sistema envía una solicitud hasta que recibe la respuesta completa.

Se mide en mili-segundos (ms) o segundos (s). Se utiliza para establecer umbrales de rendimientos, Paginas web en menos de 2s, y APIs en menos de 200ms.
Los equipos de Ti  gestionan implementando mecanismos como uso de sistemas de cache, optimizan de consultas SQL, balanceo de carga y escalado horizontal o vertical de la infraestructura de servidores.

**clasificación**
es una métrica de cuanto tarda el sistema en responder.
Depende de la carga representando un volumen de trabajo impuesto al sistema.
Se evalúa mediante técnicas de carga, análisis, etc.

ejemplos:
1. Carga se introducen 15000 alumnos intentando consultar el catalogo de materias
2. Métrica debido al volumen masivo el sistema registra que el tiempo de respuesta para procesar una inscripción asa de promedio normal.
3. Análisis
4. Entender por que ocurrió este retraso, el equipo de sistema análisis por que ocurrió este incidente

## 3. Métrica Throughput y la métrica de utilización
**throughput**: se utiliza para saber que tanto trabajo realiza un sistema durante cantidad de tiempo.

THR = request/time

**Utilizacion**: se engarga de evaluar los recursos que se ha utilizado en contraste con los que se tiene

utilizacion %= (utiilizacion/disponible) *100.

## 4. Métrica de confiabilidad
**confiabilidad**
Es una métrica que indica y mide la capacidad de un sistema, realice sus funciones previstas de manera estable, sin fallar y bajo las condiciones especificadas durante un periodo de tiempo determinado.
- MTBF
- MTTR
- Disponibilidad

Se aplica en diferentes disciplinas, donde el fallo de un sistema tiene un alto costo.

**Disponibilidad**
Es un indicador de rendimiento que cuantifica el porcentaje de tiempo de un sistema se mantiene accesible para los usuarios.

disponibilidad=tiempo real en operación / tiempo total en horas

Evalúa principalmente el tiempo de actividad útil (up-time), se utiliza en el entorno Cloud computing, DevOps.

## 5. Propósito del análisis de sistemas y la meta de comparación de alternativas
**Análisis de sistemas**
ES el proceso de analizar y examinar un sistema para proponer ares de mejoras, su propósito es diagnosticar la situación actual de una organización, identificar falla u oportunidades de mejora y deseñar soluciones tecnológicas.

Analiza la evaluación factibilidad antes de que una empresa invierta recursos financieros y de personal en el desarrollo.

Meta de comparación de alternativas: es el objetivo de contrastar diferentes soluciones, diseños o propuestas viables, maximizando los recursos, tomando en cuenta decisiones objetivas. Se evalúan compromisos sopesan las compensaciones entre deferentes variables como menor costo inicial versus mayor mantenimiento futuro

Criterios clave: para cumplir esta media se comparan en 4 
1. Factibilidad Técnica
2. Factibilidad Económica
3. Factibilidad Operativa
4. Tiempo y Escalabilidad

## 6. (Me)
## 7. Técnicas de análisis de desempeño y, para que se utiliza la técnica de medición del desempeño.
Son conjuntos de métodos, métricas y herramientas que se utilizan para medir,evaluar y optimizar sistemas tecnológicos.
Sirven para detectar errores, etc.

Un ejemplo es un sistema informático que almacena información de clientes pero los

**técnica de medición de desempeño**:
Es un procedimiento para medir y evaluar el rendimiento de los equipos, programas, servidores y redes mediante.


## 8. (jairo)
## 9. Cuales son los errores comunes del análisis y evaluación del desempeño
Son equivocaciones al seleccionar indicadores, al establecer objetivos o recopilar datos.
- Medir aspectos irrelevantes
- Objetivos pocos claros
- Mediciones ineficientes
- Condiciones fuera del uso habitual
En que consisten al interpretar, se utilizan para llegar a conclusiones equivocadas.
- Confiar en promedios
- Ignorar factores externos
- Confundir correlación con causalidad
- Realizar comparaciones injustas
Errores en pruebas y análisis
Cuando las pruebas no se diseñan adecuadamente o cuando se omiten factores que influyan en el comportamiento.
-  Carga de trabajo irreal
- Ignorar la variabilidad
- Omitir factores iportantes
- Presentar resultados incompletos

**Caso practico**
1. una escuela evalúa su plataforma de inscripciones y concluye que funciona correctamente en función de su tiempo de respuesta promedio.
2. Solo se considero el promedio de respuesta no se midieron los errores de acceso ni l a saturación del servidor
3. Simular una cantidad realista de usuario simultáneos.
4. Identificar la lentitud.

## 10. Pasos para el método de análisis de evaluación
Es un proceso que permite conocer y analizar el rendimiento de un sistema informático para comprobar si funciona correctamente y cumple con sus objetivos
1. Identificar los objetivos
2. Definir el sistema
3. Seleccionar las métricas
4. Determinar la carga de trabajo
5. Seleccionar la técnica de evaluación
6. Recopilar Información
	1. Obtener y registrar los datos necesarios para conocer como funciona el sistema durante la evaluacion
7. Análisis de resultados (interpretar los datos)
8. Conclusiones y recomendaciones
	1. Presentar los resultados, Consiste en presentar la conclusiones de la evaluación y proponer soluciones a los problemas encontrados

**Ejemplo practico**
Estudiantes consultan calificaciones en la plataforma universitaria, se vuelve lenta cuando muchos usuarios ingresan
1. Mejorar la velocidad de la plataforma
2. Identificar la plataforma universitaria
3. Medir el tiempo de respuesta
4. Analizar la cantidad de usuarios
5. utilizar mediciones 
6. Registrar tiempos de carga y errores
7. identificar las causa de la lentitud 
8. proponer mejoras para su funcionamiento.





---


# Disciplinas

## Ciencia cognitiva en las TI
las ciencia cognitivas analizan como los seres humanos perciben, aprende, recuerdan, razonan, toman acciones.
Se relacione ayudando a comprender como las personas utilizan la tecnología procesan datos y se comunica con os sistemas digitales
interviene en:
- Inteligencia artificial
- UI/UX
- Procesamiento del lenguaje natural
- Tecnologías educativas
- Diseño de interfaces

Se utiliza como base para analizar como las personas interactuan con los sistemas tecnológicos.

1. IA y asistentes virtuales
2. Diseño UI/UX
3. Plataformas educativas
4. Reconocimiento de voz

No basta con desarrolla un sistema que funciones: también es necesario que las persona puedan utilizarlo y comprender como funcionan

## Ciencias de la computación
Las ciencias de computación son un conjunto que se encarga de estudiar los fundamentos de la información computación y sus aplicaciones practicas.
dentro de esta existen diferentes ramas de estudio con gráficos por computadora, algoritmos utilizados por las computadoras.

### Computologo
Se le llama a los científicos de la computación, una persona con conocimientos adquiridos por la ciencia de la computación., Se centran en el software

Su perfil de egreso tiene conocimientos en fundamentos de algo nmms este wey habla bien pinche rapido y mal **(Checar presentación)**


## Profesional de TI
Es la persona encargada de diseñar, mantener, Administrar y proteger los sistemas informáticos, las redes el software y el hardware.

- Ciencias básicas y matemáticas
- Programación y desarrollo
- Infraestructura redes y sistema
- seguridad y tecnologías emergentes
- gestión y negocios

**Sus principales roles:**
- soporte técnico
- administrador de redes y telecomunicaciones
- desarrolladores de software/web
- Especialista en Ciberseguridad
- administrador de bases de datos
- gerente o líder de TI 

**Hard skills**
- sistemas operativos
- Redes y colectividad
- Ciberseguridad
- CLoud computing
- Bases de datos
- automatización y scripting

**Soft skills**
- Resolución de problemas
- Comunicación asertiva
- adaptabilidad y aprendizaje

**Sectores e industrias**
- Empresas de tecnología y software
- comercio electrónico y retail
- salud y hospitales
- banca, finanzas finetech
- industria manufacturera

## Matemáticas y Estadística
Componen la base fundamental de toda la computación, las matemáticas diseña y arquitectura del harreare y software, a través de la lógica booleana, compuertas lógicas, grafos y los números binarios

**criptografía** 
	Mediante aritmética modular y números primos, por funciones Hash.
	Utiliza la función XOR, dando 1 si son diferentes y 0 si los dos números son iguales.
	Al aplicar la misma llave te manda la información.
**Big Data**
	Utiliza la estadística para convertir datos crudos en datos organizados que significan algo. 
**IA**
	utiliza la probabilidad y el álgebra lineal para reconocer patrones y predecir acciones, como la carpeta de SPAM en e-mail, que calcula la probabilidad de que un mensaje sea basura
**Gráficos por computadora**
	utiliza geometría analítica para rotar, escalar e iluminar y proyectar objetos tridimensionales
## Sistemas comunicacionales 
Un ingeniero en sistemas comunicacionales es un arquitecto que Diseña, conecta, y mantiene funcionando el software y hardware y redes de una organización.
**Estudia**
	- Desarrollo y datos
	- Infraestructura de computadoras
	- Base y seguridad
	- Gestión y administración de proyectos tecnológicos
**Trabajan en**
	- Desarrollo de software
	- Infraestructura y nube
	- Datos e IA
	- Ciberseguridad
	- Gestión y consultor

Se le relaciona a las TI es la creación de operación, se encarga de programar el software, mientras que el área de TI se enfoca en mantener, administras y dar soporte a los sistemas
## Usabilidad en TI
Mide la calidad de la experiencia que tiene una persona al utilizar una herramienta tecnológica. Básicamente UI/UX

**se evalúa en**:
- usabilidad: fácil de usar
- Eficiencia: realizar tareas con el menor costo de recursos
- Eficacia: objetivos y metas
- Satisfacción: Agrado al usuario

Radica en que garantiza en que la tecnología sea realmente útil para el usuario y no acumule software basura y/o obsoleto.
## Psicología y ciencias naturales
Son un punto de convergencia multidisciplinario.
Las Ti's:
	- Psicología: investigación de usuarios
	- Sociología: Análisis de actores y stakeHolders, quienes las usan y quien no
	- Lingüística: claridad de texto, búsqueda semítica y generación de texto
	- Ciencias naturales: influyen en hardware y sensores, ciencia de datos y redes neuronales.

En un videojuego, la psicología influye en como percibimos el juego y el sentimiento, la sociología en como se relaciona con las diferentes facciones del vídeojuego, la lingüística influye en la interfaz del videojuego, ciencias naturales no suelen influir en hardware, mas bien en como esta creado los escenarios.  

## Sistemas de Información
Estudia como recopilar, almacenar y distribuir información para apoyar las actividades y decisiones de una organización.

Las organizaciones utilizan la tecnología para administra información y mejorar procesos.

## Software Engineer
La ingenieria de software aplica a principios cientificos, matematicos y tecnicos para diseñar mantener e implementar tecnologías.
Un ingeniero de software analiza las necesidades del usuario y diseña el sistema según estos requisitos.

