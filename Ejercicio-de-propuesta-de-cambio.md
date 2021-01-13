Para llevar a cabo un cambio en el repositorio, los pasos a seguir son los siguientes:

*  Crear una issue con el cambio correspondiente a realizar. (En este ejemplo, Issue creada "Método de testeo de recuento borda")
*  Una vez hecho el paso anterior, la persona encargada del cambio creará una rama propia para trabajar. (postproc-uvus)
*  Realizar la implementación/cambio en donde se requiera.
*  Ejecutamos el test creado, en la consola:
~~~
./manage.py test --exe postproc         
//postproc porque es el subsistema con el que trabajamos en este equipo y donde tenemos los tests
~~~
*  Una vez pasado el test:
~~~
git add .
git commit 
git push "postproc-uvus"
~~~

*  Utilizar Travis para comprobar que no hay errores y la build se pasa correctamente
*  Unir la rama de cada miembro a la rama develop
~~~
git merge develop
~~~
*  Crear un pull request de la rama para que sea revisada por otros integrantes.
*  Si se aprueba la revisión, hacer merge de la rama con develop.
*  Una vez unido con develop, se podrá dar la issue por concluida.
