Welcome to the Taller-2 wiki!
1.    Clonar (git clone) el repositorio en sus máquinas personales; usar git-bash
![Captura de pantalla 2024-10-17 201027](https://github.com/user-attachments/assets/6cba732e-fa89-4831-b15d-db502075d0a5)

2.    Crear un proyecto con el IDE de programación Netbeans, llamado proyecto01, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.
![PROYECTO 01](https://github.com/user-attachments/assets/6d829bd0-035d-4c09-8714-e3b140138f50)

3.    En la clase Java (.java) creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente dicha información al ejecutar el programa:

Ejemplo básico de Java
Versionado a través de Git
Manejado desde GitHub
Recuerde usar la sentencia

System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");
![PASO 3 NETBEANS](https://github.com/user-attachments/assets/bdd73bff-5feb-401e-971d-f383c3dc602c)

4.    Regresar al git-bash (verificar que estemos dentro de la carpeta clonada, pwd)
![PASO 4](https://github.com/user-attachments/assets/222b931c-b7cd-48da-b3b0-3f6e80d91a1a)

5.    Ejecutar el comando

git status
![PASO 5](https://github.com/user-attachments/assets/b1c7f6de-28c8-46b1-8a2a-8a92d58269d8)

Analizar la salida en consola

6.    Ejecutar el comando

git 
![PASO 6](https://github.com/user-attachments/assets/eaeeed0b-06f8-45b0-8944-0c27e6e9a7ff)
add .

7.    Ejecutar el comando

git commit -a -m "primer commit"
![PASO 7](https://github.com/user-attachments/assets/0c5d1215-9b78-41e4-9ce7-69ba03daa215)


8.    Ejecutar el comando

git push

Es posible que deba usar el proceso de autenticación con el token (creado previamente)
![PASO 8](https://github.com/user-attachments/assets/1376623e-2e1e-471f-bc12-7c21cdface2c)

9.    Verificar que el repositorio en su cuenta de GitHub esté actualizado; en caso de no estar actualizado, debe revisar los casos previos.
![PASO 9](https://github.com/user-attachments/assets/4e006f30-c757-46c5-bfce-15f7bbd5353f)

10.   Modificar la clase de Java creada en el proyecto de Netbeans, con el siguiente texto, para que se muestre cuando se ejecute el programa:

Ejemplo de Java
Manejado desde GitHub
Versionado a través de Git
Creado por <ubicar su usuario de github>
![PASO 10](https://github.com/user-attachments/assets/60a2ff84-b763-465d-acc0-eb7696f821a5)

11.Ejecutar el comando

git add .

En esta circunstacia el comando git add sería opcional; pues, no hay archivos nuevos que gestionar, solo archivos modificados.
![PASO 10](https://github.com/user-attachments/assets/410369e7-959c-4024-842b-1c762d3747a3)

12.Ejecutar el comando

git commit -a -m "segundo commit"
![PASO 12](https://github.com/user-attachments/assets/45d58db6-9809-4789-80e8-70288b790e62)

13.  Ejecutar el comando

git push
![PASO 13](https://github.com/user-attachments/assets/70c3239f-2260-4df9-b92f-ab7e248ab25c)

14.  Verificar que el repositorio en su cuenta de github esté actualizado.
![PASO 14](https://github.com/user-attachments/assets/b8537497-f3da-435c-8dca-1e9a81e03eec)

15.  Crear un proyecto con el IDE de programación Netbeans, llamado proyecto02, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.
![PASO 15](https://github.com/user-attachments/assets/27d7273b-86e0-4303-8dac-e538f10a74d9)

16.  En la clase de Java creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente al ejecutar el programa:

Ejemplo dos básico de Java
Versionado a través de Git
Manejado desde GitHub
Además se usar GitHubClassroom
![PASO 16](https://github.com/user-attachments/assets/b23b9af5-c2cf-432b-8489-60e68da76733)

17.  Regresar al git-bash (verificar que estemos dentro de la carpeta clonada)
![PASO 17](https://github.com/user-attachments/assets/f01f91cc-b278-4c1b-94db-aeb9edb62e2c)

18.  Ejecutar el comando

git status

Analizar la salida en consola
![PASO 18](https://github.com/user-attachments/assets/f5310f27-385d-47e0-8ffe-9edcaca5ff20)

19.  Ejecutar el comando

git add .
![PASO 19](https://github.com/user-attachments/assets/d881dc0f-1f1f-43e5-aeca-f92639bdb183)

20.  Ejecutar el comando

git commit -a -m "tercer commit, trabajando con Git y GitHubClassroom"
![PASO 20](https://github.com/user-attachments/assets/82eb7f4c-23ce-4368-ba81-2a15a1a4be57)

21.  Ejecutar el comando

git push
![PASO 21](https://github.com/user-attachments/assets/24260ec7-2279-41ed-adb0-7de2e6660999)

22.  Verificar que el repositorio en su cuenta de github esté actualizado.
![PASO 22](https://github.com/user-attachments/assets/cde30209-ba3b-4c2f-8681-78d27b3a568e)

A continuación, se resume/ lista los comandos más usados en Git. Si alguno de ellos, le resulta nuevo, se sugiere ejecutarlo y analizar la salida.

CONFIGURACIÓN BÁSICA

Configurar nombre que salen en los commits
git config --global user.name "Nombre Usuario"

Configurar Email
git config --global user.email userName@gmail.com

INICIANDO REPOSITORIO

Iniciamos GIT en la carpeta donde esta el proyecto
git init

Clonamos el repositorio de github o bitbucket
git clone <url>

Añadimos todos los archivos para el commit
git add .

Aplicamos  el primer commit
git commit -m "Texto que identifique por que se hizo el commit"

Subimos al repositorio
git push origin master

GIT LOG

Muestra los logs de los commits
git log

Muestras los cambios en los commits
git log --oneline --stat

Muestra graficos de los commits
git log --oneline --graph