## Proceso de integración continua
Los integrantes del subsistema utilizan este repositorio, el cual es un fork del principal. Cada miembro trabaja con ramas propias en las que van incluyendo e incrementando las funcionalidades y desde la cual realizan un pull request, esta una vez aceptada mostrará uno indicadores que provienen de Travis, estos son el resultado de los tests que han pasado (en Travis) y pueden tener resultado positivo (passed) o negativo (failed).

Los commits tienen un apartado indicando cuales han sido los tests que Travis ha pasado y cuales no. Si todos los tests tienen un resultado satisfactorio, se procede a realizar una build en Travis para el despliegue en Heroku.


## Herramientas usadas

* [Heroku (actualizar al desplegar la app)](heroku.com) para desplegar al aplicación.
* [Travis](https://travis-ci.com/) para pasar pruebas a la rama y comprobar que todo funciona correctamente.
* [Codacy](https://app.codacy.com/) para garantizar unos mínimos de calidad respecto al código.

## Indicadores de calidad
Los indicadores que este equipo ha usado para la calidad de los build son:
**En Travis**
* Tener las pruebas pasadas.

**En Codacy**

* Que los tests tengan un porcentaje alto de cobertura.
* Que los tests estén pasados con un porcentaje elevado.
* El código duplicado sea ínfimo
* Igual para el código sin usar.