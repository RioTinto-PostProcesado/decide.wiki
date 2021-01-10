Para llevar a cabo un cambio en el repositorio, los pasos a seguir son los siguientes:

1. Crear una issue con el cambio correspondiente a realizar.
2. Una vez hecho el paso anterior, la persona encargada del cambio creará una rama propia para trabajar.
3. Realizar el cambio en donde se requiera
4. Ejecutamos el test creado, en la consola:
~~~
./manage.py test --exe postproc         
//postproc porque es el subsistema con el que trabajamos en este equipo y donde tenemos los tests
~~~
5. Una vez pasado el test:
~~~
git add .
git commit 
git push "postproc-uvus"
~~~

6. Utilizar Travis para comprobar que no hay errores
7. Unir la rama de cada miembro a la rama develop
~~~
git merge develop
~~~
8. Crear un pull request de nuestra rama a develop
9. Utilizar Travis para comprobar que la rama develop (finalizada al 100%) no contiene errores
10. Unir la rama develop con la rama master
11. Se procede a hacer una pull request con Decide-RioTinto
