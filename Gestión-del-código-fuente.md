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

## Guía y gestión del repositorio

A la hora de trabajar, cada miembro del equipo se creará su propia rama siguiendo la nomenclatura postproc-uvus, para así centrarnos primero en nuestro subsistema y segundo para que cada componente del equipo pueda trabajar en sus funciones asignadas sin molestar a nigún compañero o que le dificulten el trabajo.

Una vez cada componente realice sus tareas asignadas, el código se corregirá por el resto de miembros del equipo y se pondrá en común en la rama develop, para así de nuevo una vez juntado todo y revisado, se pondrá en común con los otros 3 subsistemas con los que trabajamos en la rama master.  