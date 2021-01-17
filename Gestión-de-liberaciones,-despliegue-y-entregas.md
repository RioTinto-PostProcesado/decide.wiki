En este apartado de la wiki se tratarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto.

Para desarrollar nuestra aplicación, una vez completada al 100% la rama develop, esta ha sido subida a master, desde la que hemos comenzado el despliegue en Heroku y seguido unos pasos:
* Actualización del requirements.txt del que tenemos una copia (requirementsDocker.txt):
~~~
Django==2.0
pycryptodome==3.6.6
djangorestframework==3.7.7
django-cors-headers==2.1.0
requests==2.18.4
django-filter==1.1.0
psycopg2-binary==2.7.4
django-rest-swagger==2.2.0
coverage==4.5.2
django-nose==1.4.6
jsonnet==0.12.1
~~~
* Modificamos el archivo Procfile
~~~
% prepara el repositorio para su despliegue. 
release: sh -c 'cd decide && python manage.py migrate'
% especifica el comando para lanzar Decide
web: sh -c 'cd decide && gunicorn decide.wsgi --log-file -'
~~~
* Cambio en el docker-compose.yml
~~~
services:
  db:
    restart: always
    container_name: decide_db
    image: postgres:10.15-alpine
    volumes:
      - db:/var/lib/postgresql/data
    networks:
      - decide
    environment:
      - POSTGRES_PASSWORD=postgres
~~~
* Agregamos cambio al docker-setting.py
~~~
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'postgres',
        'USER': 'postgres',
        'PASSWORD':'postgres',
        'HOST': 'db',
        'PORT': 5432,
    }
}

BASEURL = 'http://10.5.0.1:8000'

APIS = {
    'authentication': 'http://10.5.0.1:8000',
    'base': 'http://10.5.0.1:8000',
    'booth': 'http://10.5.0.1:8000',
    'census': 'http://10.5.0.1:8000',
    'mixnet': 'http://10.5.0.1:8000',
    'postproc': 'http://10.5.0.1:8000',
    'store': 'http://10.5.0.1:8000',
    'visualizer': 'http://10.5.0.1:8000',
    'voting': 'http://10.5.0.1:8000',
}
~~~
Y por último la actualización del Dockerfile
~~~
RUN git clone https://github.com/RioTinto-PostProcesado/decide.git .
RUN pip install -r requirementsDocker.txt
~~~
Una vez realizada las configuraciones oportunas, los últimos pasos a realizar serían:
~~~
heroku create decide-full-tinto-postproc
git push heroku master
~~~