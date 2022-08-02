Para crear un proyecto de Angular necesitamos previamente instalar:

**NodeJS**,  dado que el compilador de TypeScript (lenguaje de programación en el que está desarrollado Angular) está desarrollado en NodeJS.

**AngularCli**, herramienta que nos permitirá, a través de la línea de comandos, crear proyectos de angular, generar componentes, módulos, entre otros muchos. así como también ejecutar tareas de desarrollo, como pruebas, agrupación e implementación.

### ¿Cómo instalar NodeJS?

Para ello, seguir los siguientes pasos:

* Descargar del sitio oficial [https://nodejs.org/es/](https://nodejs.org/es/) el instalador acorde a su sistema operativo.

* Instalar NodeJs. 
- Si tienes Windows o Mac, simplemente ejecuta el instalador y ¡listo!
- Si tienes Linux, la página de instalación de NodeJS ofrece los comandos para instalar en Linux. Es relativamente sencillo. 

Evaluar que la instalación fue exitosa. Para ello, ir a la línea de comandos del sistema e introducir el comando node. A continuación, el sistema mostrará por pantalla la versión de NodeJS instalada como sigue:

![image](https://user-images.githubusercontent.com/63177312/174877565-b7baca4a-1ada-4bc2-b560-6d2ca1354ccc.png)

### Instalación de NodeJS por línea de comandos
A continuación enumeramos los pasos para instalar NodeJS por línea de comandos:

* Ir a la consola **DOS** o “Símbolo del Sistema”.
* Ejecutar el comando: **npm install -g npm@latest**

A fin de no generar conflictos y se usen los archivos actuales y no unos viejos que puede tener instalados con anterioridad, ejecutar el comando: **npm cache clean --force**

![image](https://user-images.githubusercontent.com/63177312/174877727-8a269bdd-f065-4537-9f19-ae757e7185fe.png)

Si en el proceso de instalación existen errores que impiden que se instalen algunos paquetes, puedes desactivar las auditorías npm ya que cuando se descargan paquetes pasan por una auditoría propia de npm y puede llegar a impedir que se instalen algunos paquetes de internet. Para ello ejecutar: **npm set audit false**

![image](https://user-images.githubusercontent.com/63177312/174877794-8e3ba3b1-25c6-4a0f-aec8-d9eec951cf3e.png)

![image](https://user-images.githubusercontent.com/63177312/182285562-c1cf0e9c-e9c5-4d6c-ba9c-0f9c57b0b98d.png)


### ¿Cómo instalar AngularCli?
Para ello, seguir los siguientes pasos:

Ir a la consola **DOS** o “Símbolo del Sistema”.
Ejecutar el comando: **npm install -g @angular/cli **

![image](https://user-images.githubusercontent.com/63177312/182285333-d6d1d1b4-f583-4676-ae0c-bfc56188e937.png)


Evaluar que la instalación fue exitosa. Para ello ejecutar el comando: **ng --version**

![image](https://user-images.githubusercontent.com/63177312/182285428-25ddb586-0d52-4dc2-a1a0-6621a46cf7a9.png)

