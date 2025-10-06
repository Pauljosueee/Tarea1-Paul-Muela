# Práctica: Comandos de Linux

## 1. Título
Creación y manipulación de archivos y carpetas en Linux mediante línea de comandos

## 2. Tiempo de duración
90 minutos

## 3. Fundamentos

Linux es un sistema operativo de código abierto que se caracteriza por su estabilidad, seguridad y flexibilidad. Una de sus principales fortalezas es la capacidad de ejecutar tareas mediante la **línea de comandos**, lo cual permite al usuario realizar acciones de manera más rápida y precisa que utilizando interfaces gráficas.

En esta práctica se utilizaron comandos básicos de Linux para crear, modificar, copiar, mover y eliminar archivos y carpetas dentro del sistema. Estos comandos son esenciales para administrar un entorno Linux, ya que permiten controlar completamente el sistema desde el terminal.

Por ejemplo, el comando `mkdir` permite **crear directorios**, mientras que `cd` sirve para **moverse entre ellos**. Con `echo` se puede **imprimir texto o crear archivos**, y `cp` permite **copiar archivos de un lugar a otro**. A su vez, `mv` mueve o renombra archivos, `rm` los elimina y `cat` muestra o combina contenidos de archivos.

También se exploraron los conceptos de **redirección** (`>`, `>>`) y **concatenación**, que permiten enviar la salida de un comando a un archivo o añadir información sin sobrescribir el contenido existente. Estas herramientas son ampliamente utilizadas por administradores de sistemas y desarrolladores para automatizar procesos o generar registros.

Comprender el funcionamiento de estos comandos facilita la administración de servidores, la manipulación de archivos de configuración y la interacción con contenedores o entornos de desarrollo.

## 4. Conocimientos previos

Para realizar esta práctica, el estudiante necesita tener claros los siguientes temas:
- Conocimiento básico de comandos de Linux.
- Uso de terminal o consola (Git Bash o Ubuntu WSL).
- Comprensión del sistema de archivos en Linux.

## 5. Objetivos a alcanzar

- Practicar la creación y manipulación de archivos y carpetas desde la línea de comandos.  
- Comprender el uso de comandos como `mkdir`, `cp`, `mv`, `cat`, `rm` y `history`.  
- Aplicar redirección y concatenación de archivos en Linux.  

## 6. Equipo necesario

- Computador con sistema operativo Windows, Linux o MacOS.  
- Terminal Bash (Git Bash, Ubuntu WSL o similar).  
- Conexión a internet (para documentación y repositorio).  
- Cuenta en GitHub para subir el informe.  

## 7. Material de apoyo

- Fundamentación teórica - Línea de comandos 
- Guía de la asignatura "Tendencias Tecnológicas"  
- Ejemplos y prácticas de terminal Bash     

## 8. Procedimiento

**Paso 1:** Crear la carpeta principal y las subcarpetas necesarias.

**Figura 1-1.** Ejemplo de estructura
![Figura 1-1] (./evidencias/estructura.png)

**Paso 2:** Crear archivo notas.txt y agregar 3 lineas de texto.

**Figura 1-2.** Manipulacion de datos
![Figura 1-2] (./evidencias/manipulacion.png)

**Paso 3:** Copiar el archivo notas.txt a la carpeta scripts y cambia su nombre a backup_notas.txt. Mover el archivo backup_notas.txt a la carpeta imágenes.

**Figura 1-3.** Copiar, cambiar, mover
![Figura 1-3] (./evidencias/copiar.png)

**Paso 4:** Crear un archivo llamado resumen.txt en documentos despues redireccionar el contenido de notas.txt a resumen.txt y por ultimo añadir una nueva línea de texto a resumen.txt sin sobrescribir su contenido.

**Figura 1-4.** Copiar, cambiar, mover
![Figura 1-4] (./evidencias/crear.png)

**Paso 5:** Eliminar el archivo backup_notas.txt de la carpeta imágenes.

**Figura 1-5.** Copiar, cambiar, mover
![Figura 1-4] (./evidencias/eliminar.png)

## 9. Resultados esperados

9. Resultados esperados

Al finalizar la práctica, se obtiene una estructura de carpetas correctamente creada y manipulada.
El archivo notas.txt contiene tres líneas de texto, mientras que resumen.txt incluye las mismas líneas más una adicional.
Se generó el archivo tarea-s1-paul_muela.txt con el historial completo de comandos ejecutados.

El resultado demuestra el dominio de comandos básicos de Linux y la correcta aplicación de redirección, copia, movimiento y eliminación de archivos mediante la terminal.

## 10. Bibliografia
Guru99. (2024). Linux Commands Cheat Sheet. Recuperado de https://www.guru99.com/linux-commands-cheat-sheet.html