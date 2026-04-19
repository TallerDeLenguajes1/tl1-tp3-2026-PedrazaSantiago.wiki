## 5)
### ¿Qué es una Wiki?
Una Wiki es una herramienta de colaboración web que permite a los usuarios crear, editar y organizar contenido . En GitHub, cada repositorio tiene una sección de Wiki dedicada a la documentación que es demasiado extensa para un archivo README.md

### ¿Para qué suele usarse?
* Documentación Técnica: Explicación detallada de la arquitectura del software y diagramas de flujo
* Manuales de Usuario: Guías paso a paso para instalar y ejecutar el programa
* Glosario de Términos: Definición de conceptos clave utilizados en el código 
* Registro de Decisiones: Documentar por qué se eligió una tecnología o método específico 

## 6)
### Diferencia
La diferencia fundamental es el momento en que se reserva el espacio en la memoria RAM y quién es el responsable de gestionarla.

### Características principales

#### Memoria Estática
* Asignación: Se define en tiempo de compilación
* Ubicación: Se almacena en el Stack 
* Control: El sistema operativo se encarga de reservarla y liberarla automáticamente
* Rigidez: Su tamaño no puede cambiar durante la ejecución del programa

#### Memoria Dinámica
* Asignación: Se solicita en tiempo de ejecución 
* Ubicación: Se almacena en el Heap 
* Control: El programador debe gestionarla manualmente 
* Flexibilidad: Permite ajustar el tamaño de las estructuras según las necesidades actuales

### ¿Cuándo usar cada una?
* Uso de Memoria Estática: Se recomienda cuando conocemos con exactitud la cantidad de datos a procesar y este volumen es pequeño o constante
* Uso de Memoria Dinámica: Es indispensable cuando el volumen de datos es impredecible o depende de la entrada del usuario
