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
