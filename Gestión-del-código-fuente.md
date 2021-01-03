## Guía y gestión de los commits 
El equipo  tiene establecido que cada vez que realice una función, añada mas métodos o nuevas funcionalidades a código ya escrito, realice un commit para subir esta nueva información al repositorio, usando como formato el siguiente:

~~~
<type>: <subject> [; <issue>]

<body>
~~~

En donde:
1.  **Type**: tipo de cambio que se va a realizar, podemos encontrar:
* Feature: una nueva funcionalidad.
* Fix: cuando se va a subir alguna corrección.
* Docs: solo para los cambios en los documentos.
* Style: el código no se afectado por estos cambios. Sólo es para cambiar la estructura.
* Refactor: mejora en el código.
* Test: creación o mejora del test.

2. **Subject**: el tema del que trata el commit.
3. **Issue**: issue del repositorio a la que hace referencia.
4. **Body**: se usa en caso de que el commit requiera una explicacion y contexto.

**Ejemplo:**
~~~
Feature: Método sin_paridad impletado por completo; #5

El método sin_paridad(self,options) ha sido completamente implementado
~~~

