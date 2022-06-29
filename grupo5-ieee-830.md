# Especificación de requisitos de software
Proyecto:

Gestión de Ventas
(Sistema de Ventas-Facturación)

## Participantes

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Fecha | Revisión | Autor | Verificado dep. Calidad.
-- | -- | -- | --
21-jun-2022 | REV-01 | Gonzalez Mario A | Development Team
21-jun-2022 | REV-01 | Ferreyra Gastón A | Scrum Master
21-jun-2022 | REV-01 | Clavaguera Abri | Development Team
21-jun-2022 | REV-01 | Zapata, Mónica V | Development Team
21-jun-2022 | REV-01 | Monica Beatriz ANTICH | Development Team

<!--EndFragment-->
</body>
</html>

## Introducción

Este documento es una Especificación de Requisitos Software (ERS) para el Sistema de información para la gestión de procesos y control de inventarios. Esta especificación se ha estructurado basándose en las directrices dadas por el estándar IEEE Práctica Recomendada para Especificaciones de Requisitos Software ANSI/IEEE 830, 1998.

## Propósito

Este sistema fue creado con el objetivo de brindar una solución tecnológica para el área de gestión administrativa de tu empresa o emprendimiento de manera virtual utilizando el woocommerce, en donde el uso de software o tablas de Excel que no son funcionales a la hora de facturar.
Bajo esta problemática se creó un sistema online, para poder ingresar desde cualquier lugar, adaptable a la tienda virtual, al sistematizar los datos se logrará un trabajo más eficiente.

## Alcance

El sistema de facturación está apuntado a toda persona que tiene comercio online, como woocommerce, alguna tienda virtual desde la plantillas de wordpress, sincronizando la base de datos existente del mismo woocommerce con el sistema de G.P, manteniendo así todo el historial de ventas, presupuestos, nota de crédito o la cartera de clientes.

### Personal involucrado

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Nombre | Gonzalez Mario A.
-- | --
Rol | Scrum Master
Categoría Profesional | Estudiante de Desarrollo Web y Aplicaciones Móviles
Responsabilidad | front end y back end
Información de contacto | mario.gonzalez@hotmail.com.ar

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Nombre | Clavaguera Abril
-- | --
Rol | Agile Team
Categoría Profesional | Estudiante de Desarrollo Web y Aplicaciones Móviles
Responsabilidad | front end.
Información de contacto | abrilclavaguera@gmail.com

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Nombre | Monica Beatriz ANTICH
-- | --
Rol | Agile Team
Categoría Profesional | Estudiante de Desarrollo Web y Aplicaciones Móviles
Responsabilidad | back end
Información de contacto | moniantich@yahoo.com.ar

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Nombre | Zapata, Mónica Valeria.
-- | --
Rol | Agile Team
Categoría Profesional | Estudiante de Desarrollo Web y Aplicaciones Móviles
Responsabilidad | front end
Información de contacto | profemonicazapata@gmail.com

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Nombre | Ferreyra Gastón Alejandro
-- | --
Rol | Agile Team
Categoría Profesional | Estudiante de Desarrollo Web y Aplicaciones Móviles
Responsabilidad | front end y back end
Información de contacto | ferreyragaston351@gmail.com

<!--EndFragment-->
</body>
</html>

## Definiciones, acrónimos y abreviaturas

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Título del Documento | Referencia
-- | --
Usuario | Persona que usará el sistema para gestionar procesos
G.D | Gestión de depósito
ERS | Especificación de Requisitos Software
RF | Requerimiento Funcional
RNF | Requerimiento No Funcional
FTP | Protocolo de Transferencia de Archivos
Sis.Fac | Sistema de Facturación
TAC | Tareas o Actividades a realizar

<!--EndFragment-->
</body>
</html>

## Referencias
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Título del Documento | Referencia
-- | --
tandard IEEE 830 - 1998 | IEEE

<!--EndFragment-->
</body>
</html>

## Resumen

Sis.Venta online, es un complemento de tu tienda virtual, donde podes realizar todo el sistema de facturación de forma virtual, generando facturas digitales y manejando los stock y el inventario de tu depósito.

# Descripción general

## Perspectiva del producto

El sistema será un producto diseñado para trabajar en entornos WEB, lo que facilita la manera de trabajar, manejando la facturación y el inventario del mismo, manejo de proveedores. también como punto importante tendrá un control de stock y estará vinculado con la tienda virtual realizando los cambios correspondientes.

## Características de los usuarios

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Tipo de usuario | Administrador
-- | --
Formación | Manejo de herramientas informáticas y conocimiento de sistemas
Actividades | Es el encargado de dar los privilegios a cada usuario

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Tipo de usuario | usuario-administrativo
-- | --
Formación | Personal Administrativo
Actividades | Responsable de las tareas administrativas como facturación o la realización de los presupuestos.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Tipo de usuario | usuario-deposito
-- | --
Formación | Personal de Depósito
Actividades | Realiza la recepción y el despacho de pedido, haciendo el seguimiento a cada producto o pedido realizado.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Tipo de usuario | usuario-cliente
-- | --
Formación | visitante
Actividades | Son los usuarios de paso o posibles clientes

<!--EndFragment-->
</body>
</html>

##  Restricciones

* Interfaz para ser usada con internet (solamente o puede ser de escritorio).
* Lenguajes y tecnologías en uso: HTML, JavScript, Css, MySql.
* Servicio de comunicaciones.
* Política de la empresa.
* Necesita ser almacenado en un hosting.
* La comunicación se deberá establecerse a través de protocolos HTTP.
* Validación de login.

# Requisitos específicos

## Product Backlog

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Código del Requerimiento | TAC0-01
-- | --
Nombre | Registrar Usuarios.
Características: | Creación de los usuarios y Privilegios administrativos
Descripción | El sistema ademas de realizar el registro, se concederá privilegios como usuario o administrador

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Código del Requerimiento | TAC0-02
-- | --
Nombre | Validaciones
Características: | Las Validaciones serán realizadas por el administrador
Descripción | El administrador verificara los posibles usuarios o administradores verificando el Cuit o la relación que existe con el sistema.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Código del Requerimiento | TAC0-03
-- | --
Nombre | Deposito - Stock
Características: | Registrar y controlar el deposito o Almacén
Descripción | Mantendrá un Stock controlado con los ingreso egresos y sus devoluciones.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Código del Requerimiento | TAC0-04
-- | --
Nombre | Deposito - Gestor
Características: | Registrar y controlar las ventas efectuadas
Descripción | Todos los pedidos se podrán hacer un seguimiento de estado, para que el cliente puede visualizar en que estado esta su pedido.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Código del Requerimiento | TAC0-05
-- | --
Nombre | Consulta Deuda
Características: | Almacenamiento de datos de clientes
Descripción | Se llevara un registro de todos los cliente y sus cuenta corrientes efectuadas, como también los pago y el debe de cada uno.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Código del Requerimiento | TAC0-06
-- | --
Nombre | Información
Características: | Almacenamiento de información
Descripción | Se llevara un registro de todos los registro tanto proveedores como clientes, pero también se podrán editar para futuras actualizaciones.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Código del Requerimiento | TAC0-07
-- | --
Nombre | Almacén
Características: | Almacenamiento de Productos
Descripción | Al ingresar cada producto se generara una barra de código asignándole un lugar en el deposito, dando como prioridad a elementos con vencimientos para poder hacer la rotación adecuada (FIFO).

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Código del Requerimiento | TAC0-08
-- | --
Nombre | Alerta
Características: | Alerta de productos faltantes
Descripción | EL sistema automáticamente reportara mediante una alerta la faltante de algún producto incorporando mínimos y máximos para poder hacer el pedido correspondientes.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Código del Requerimiento | TAC0-09
-- | --
Nombre | Seguimiento
Características: | Seguimiento de pedidos
Descripción | Cada usuario tendrá un apartado donde tendrá una forma mas directa de comunicarse con el área administrativa, también podrá visualizar todo el historial y su deuda pendiente si hubiera.

<!--EndFragment-->
</body>
</html>

