# Descripción del sistema 

Distintas implementaciones realizadas

## **Aplicar paridad a los resultados.**

~~~
def paridad(self, options):

        out = []

        for opt in options:
            out.append({
                **opt,
                'paridad': [],
            })
                    
        for i in out:
            escanios = i['postproc']
            candidatos = i['candidatos']
            listaHombres = []
            listaMujeres = []
            h=0
            m=0
            paridad = True

            # Almacenamos en dos listas los hombres y las mujeres
            for candi in candidatos:
                if candi['sexo'] == 'hombre':
                    listaHombres.append(candi)
                elif candi['sexo'] == 'mujer':
                    listaMujeres.append(candi)

            check = self.checkPorcentajeParidad(listaHombres, listaMujeres)

            if ~check:
                out = {'message' : 'No se cumplen los ratios de paridad 60%-40%'}
                break

            # Recorremos todos los escanios disponibles      
            while escanios > 0:
                # Si existe paridad en ese momento
                if paridad:
                    # Si la cantidad de mujeres incluidas es menor que la cantidad de mujeres
                    if m < len(listaMujeres):
                        i['paridad'].append(listaMujeres[m])
                        m = m + 1
                    # Si no, se aniade un hombre y se pone la paridad a False
                    else:
                        i['paridad'].append(listaHombres[h])
                        h = h + 1
                    paridad = False
               
                # Si no existe paridad en ese momento   
                else:
                    # Si el numero de hombres es menor que el numero de hombres en la lista, se aniade un hombre
                    if h < len(listaHombres):
                        i['paridad'].append(listaHombres[h])
                        h = h + 1
                    # En caso contrario, se aniade una mujer y vuelve a existir paridad en la lista
                    else:
                        i['paridad'].append(listaMujeres[m])
                        m = m + 1  
                    paridad = True
                    
                # Cuenta regresiva de los escanios    
                escanios -= 1
        return out
~~~

## **Ley d'Hont**

~~~
def dhondt(self, options, escanio):
        """
        Sistema d'Hondt es un método para asignar escaños en las listas electorales. 
        Se caracteriza por dividir sucesivamente los totales de los votos obtenidos por los distintos partidos
        y asignándo los escaños a los promedios más altos.
         *escanio:10 
         * options: [
            {
             option: Option 1,
             number: 1,
             votes: 20,
            }
           ]
        """
        #Para cada opcion se le añaden escaños
        for opt in options:
            opt['escanio'] = 0

        #Para asignar escaños, se realiza la división entre los vosotros que tiene cada opción y los escaños (inicialmente se divide entre 1)
        #El mayor cociente se lleva el escaño
        for i in range(escanio):
            max(options, 
                key = lambda x : x['votes'] / (x['escanio'] + 1.0))['escanio'] += 1

        #Se ordenan las opciones según los escaños
        options.sort(key=lambda x: -x['escanio'])
        return Response(options)
~~~


## **Algoritmo Recuento borda.**

~~~
def borda(self, options):
        #Añadimos total para todas las opciones
        for opt in options:
            opt['total'] = 0
        #Agrupamos las opciones segun su grupo de votación
        grp = self.groups(options)
        res = []
        #Ordenamos las opciones según el número de votos 
        for g in grp:
            lista = sorted(grp[g], key = lambda x:x["votes"])
            votosTotales = 0
            #Obtenemos la suma todos los votos
            for lis in lista:
                votosTotales +=  lis["votes"]

            cont = 1
            #Aplicamos el algoritmo de borda
            for l in lista:
                tot = votosTotales * cont
                l['total'] = tot
                res.append(l)
                cont += 1

        #Ordenamos todos los votos según su valot total tras aplicar borda
        res.sort(key=lambda x : x['total'],reverse=True)
        return Response(res)
~~~


## **Método sin paridad de los resultados.**

~~~
def sin_paridad(self, options):

        """
        Metodo que devolverá el resultado de las votaciones sin tener en 
        cuenta la paridad de las personas presentadas a la votación
        * options: [
            {
             option: str,
             number: int,
             votes: int,
             ...extraparams
            }
        """

        out = []

        for opt in options:

            out.append({
                **opt,
                'paridad': [],
            })

        for i in out:

            escanyos = i['postproc']
            presentados = i['presentados']
            x = 0

            while escanyos > 0:
              
                i['paridad'].append(presentados[x])
                x = x + 1

                escanyos = escanyos - 1 

        return out
~~~

## **Verificación del porcentaje representado en las elecciones.**

~~~
def porcentaje_hombre_mujer(self, hombres, mujeres):
        
        """
        Metodo que devolverá:
            True: Si el porcentaje de hombres y mujeres está equilibrado entre 60%-40%
            False: En caso contrario
        Inputs: 
            hombres: Array con los hombres candidatos en la votación
            mujeres: Array con las mujeres candidatas en la votación
        """

        #Obtenemos el total de participantes y sus porcentajes según sexo
        total = len(hombres) + len(mujeres)
        porcentaje_hombres = len(hombres)/total
        porcentaje_mujeres = len(mujeres)/total

        #Si se cumplen las estadísticas determinadas devolveremos True, en caso contrario, False
        if (porcentaje_hombres < 0.4) | (porcentaje_mujeres < 0.4):
            return False
        else:
            return True
~~~

## **Método Sainte-Laguë.**

~~~
def sainteLague(self, options, seats):


    """
        Metodo que devolverá el resultado de las votaciones ordenando los resultados
        por escaños o asientos, pero usando como divisores los números impares.
        * options: [
            {
             option: str,
             number: int,
             votes: int,
             ...extraparams
            }
    """

        out = []

        for opt in options:
            out.append({
                **opt,
                'postproc': 0,
            })

        out.sort(key=lambda x: -x['votes'])

        se = seats;       #Numero de escaños (asientos) totales

        while se > 0:

            i = 1;

            odd= 1;      #Genera que los dividores sean siempre impares

            actual = 0;

            while i < len(out):

                valor1 = out[actual]['votes'] / (out[actual]['postproc'] + odd);

                comparador = out[i]['votes'] / (out[i]['postproc'] + odd);

                if (valor1 >= comparador):

                    i = i + 1;

                    odd= odd + 2;

                else:

                    actual = i;

                    odd= odd + 2;

                out[actual]['postproc'] = out[actual]['postproc'] + 1;  #Le concede un escaño a la opcion

            se = se - 1;     #Va descontando escaños

        return out    
~~~

## **Soportar distintos tipos de votaciones.**

~~~
def order(self, options):
        out = []

        for opt in options:
            out.append({
                **opt,
                'postproc': 0,
            });

        out.sort(key=lambda x: -x['votes'])

        max=len(options)*1000

        a=0

        while a < len(out):
            postproc_a=max-out[a]['votes']
            out[a]['postproc']=postproc_a
            a=a+1

        return out
~~~



# Visión global del proceso de desarrollo 

Las distintas modificaciones e incrementos del sistema se ha ido realizando a lo largo de una serie de milestones.

## M1 ## 

En este primer incremento se ha explicado a nuestro tutor los cambios que esperamos poder realizar a lo largo del desarrollo en los diferentes milestones

## M2 ## 
Para poder implementar e integrar los datos, se realizan una serie de test para introducir los datos que deseemos y sus resultados esperados y probar el funcionamiento de los métodos:

1. **Algoritmo Recuento borda.** Realizado por Pablo Leal Díaz y Guillermo Pavón Vargas
~~~
def test_borda(self):
        data = {
            "type": "BORDA",	
            "options": [
                { "option": "Option 2", "number": 2, "votes": 10, "group":"g1" },
                { "option": "Option 1", "number": 1, "votes": 5, "group":"g1" },
                { "option": "Option 3", "number": 3, "votes": 7, "group":"g1" },
                { "option": "Option 1", "number": 4, "votes": 8, "group":"g2" },
                { "option": "Option 2", "number": 5, "votes": 3, "group":"g2" },
                { "option": "Option 3", "number": 6, "votes": 2, "group":"g2" }
                
            ]
        }

        expected_result = [
                { "option": "Option 2", "number": 2, "votes": 10, "group":"g1", "total":66 },
                { "option": "Option 3", "number": 3, "votes": 7, "group":"g1", "total":44},
                { "option": "Option 1", "number": 4, "votes": 8, "group":"g2", "total": 39},
                { "option": "Option 2", "number": 5, "votes": 3, "group":"g2", "total": 26},
                { "option": "Option 1", "number": 1, "votes": 5, "group":"g1", "total": 22},
                { "option": "Option 3", "number": 6, "votes": 2, "group":"g2", "total": 13}
                
            ]
~~~
2. **Ley d'Hont.** Realizado por Pablo Leal Díaz y Fernando López Morato
~~~
def test_dhondt(self):
        data = {
            "type": "DHONDT",
            "escanio": "8",
            "options": [
                { "option": "Option 1", "number": 1, "votes": 5 },
                { "option": "Option 2", "number": 2, "votes": 0 },
                { "option": "Option 3", "number": 3, "votes": 3 },
                { "option": "Option 4", "number": 4, "votes": 2 },
                { "option": "Option 5", "number": 5, "votes": 5 },
                { "option": "Option 6", "number": 6, "votes": 1 },
            ]
        }

        expected_result = [
                { "option": "Option 1", "number": 1, "votes": 20, "escanio": 5 },
                { "option": "Option 2", "number": 2, "votes": 11, "escanio": 2 },
                { "option": "Option 4", "number": 4, "votes": 10, "escanio": 2 },
                { "option": "Option 5", "number": 5, "votes": 5, "escanio": 1 },
                { "option": "Option 3", "number": 3, "votes": 0, "escanio": 0 },
        ]

        data = {
            "type": "DHONDT",
            "escanio": "10",
            "options": [
                { "option": "Option 1", "number": 1, "votes": 20 },
                { "option": "Option 2", "number": 2, "votes": 11 },
                { "option": "Option 3", "number": 3, "votes": 0 },
                { "option": "Option 4", "number": 4, "votes": 10 },
                { "option": "Option 5", "number": 5, "votes": 5 },
            ]
        }

        expected_result = [
                { "option": "Option 1", "number": 1, "votes": 5, "escanio": 3 },
                { "option": "Option 5", "number": 5, "votes": 5, "escanio": 3 },
                { "option": "Option 3", "number": 3, "votes": 3, "escanio": 1 },
                { "option": "Option 4", "number": 4, "votes": 2, "escanio": 1 },
                { "option": "Option 2", "number": 2, "votes": 0, "escanio": 0 },
                { "option": "Option 6", "number": 6, "votes": 1, "escanio": 0 },
        ]
~~~
3. **Aplicar paridad a los resultados.** Realizado por Alejandro Gómez Caballero 
~~~
def testParidadBien(self):
        """
            * Definicion: Test positivo para una votacion que cumple la paridad
            * Entrada: Votacion (Json)
                - Option: Nombre del partido
                - Number: Id de la opcion
                - Votes: Numero de votos de esa votacion
                - PostProc: Numero de personas que van a ir en la lista una vez aplicada la paridad
                - Candidatos: Sexo e ID de los candidatos
            * Salida: Codigo 200 y json de la paridad
        """
        data = {
            'type': 'PARIDAD',
            'options': [
                { 'option': 'Partido Unico', 'number': 1, 'votes': 5 , 'postproc': 5, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'mujer','id':'5'}
                ]}
            ]
        }

        expected_result = [
            { 'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 5, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'mujer','id':'5'}
                ],
                'paridad': [
                 {'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'5'}
                ]}
        ]
        
        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

    
    def testParidadFalla(self):
        """
            * Definicion: Test negativo por poner mal la URL
            * Entrada: Votacion (Json)
                - Option: Nombre del partido
                - Number: Id de la opcion
                - Votes: Numero de votos de esa votacion
                - PostProc: Numero de personas que van a ir en la lista una vez aplicada la paridad
                - Candidatos: Sexo e ID de los candidatos
            * Salida: Codigo 404
        """
        data = {
            'type': 'PARIDAD',
            'options': [
                { 'option': 'Partido Unico', 'number': 1, 'votes': 5 , 'postproc': 5, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'mujer','id':'5'}
                ]}
            ]
        }

        response = self.client.post('/postproci/', data, format='json')
        self.assertEqual(response.status_code, 404)


    def testParidad1Elemento(self):
        """
            * Definicion: Test positivo con solo un candidato de todos los posibles
            * Entrada: Votacion (Json)
                - Option: Nombre del partido
                - Number: Id de la opcion
                - Votes: Numero de votos de esa votacion
                - PostProc: Numero de personas que van a ir en la lista una vez aplicada la paridad
                - Candidatos: Sexo e ID de los candidatos
            * Salida: Codigo 200 y json de la paridad
        """
        data = {
            'type': 'PARIDAD',
            'options': [
                { 'option': 'Partido Unico', 'number': 1, 'votes': 5 , 'postproc': 1, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'mujer','id':'5'}
                ]}
            ]
        }

        expected_result = [
            { 'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 1, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'mujer','id':'5'}
                ],
                'paridad': [
                 {'sexo':'mujer','id':'2'}
                ]}
        ]
        
        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~

4. **Método sin paridad de los resultados.** Realizado por Antonio Javier Moreno González
~~~
def testNoParidad(self):
        """
            * Definicion: Test negativo para verificar que no acepta una votacion que no cumple paridad
            * Entrada: Votacion
                - Option: Nombre del partido
                - Number: Id de la opcion
                - Votes: Numero de votos de esa votacion
                - PostProc: Numero de personas que van a ir en la lista una vez aplicada la paridad
                - Candidatos: Sexo e ID de los candidatos
            * Salida: Codigo 200 con mensaje de que no se cumple la paridad
        """
        data = {
            'type': 'PARIDAD',
            'options': [
                { 'option': 'Partido rojo', 'number': 1, 'votes': 120 , 'postproc': 4, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'hombre','id':'4'}
                ]},
                { 'option': 'Partido azul', 'number': 2, 'votes': 89, 'postproc': 3, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'mujer','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ]},
                { 'option': 'Partido naranja', 'number': 3, 'votes': 10, 'postproc': 2, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ]},
                { 'option': 'Partido morado', 'number': 4, 'votes': 26, 'postproc': 1, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ]},
            ]
        }

        expected_result = {'message' : 'No se cumplen los ratios de paridad 60%-40%'}
~~~
5. **Verificación del porcentaje representado en las elecciones.** Realizado por Alejandro Gómez Caballero 
6. **Método Sainte-Laguë.** Realizado por Guillermo Pavón Vargas 
~~~
def test_SainteLague1(self):
        data = {
            'type': 'SAINTE',
            'seats': 12,
            'options': [
                { 'option': 'Partido 1', 'number': 1, 'votes': 50 },
                { 'option': 'Partido 2', 'number': 2, 'votes': 60 },
                { 'option': 'Partido 3', 'number': 3, 'votes': 35 },
                { 'option': 'Partido 4', 'number': 4, 'votes': 15 },
                { 'option': 'Partido 5', 'number': 5, 'votes': 56 },
                { 'option': 'Partido 6', 'number': 6, 'votes': 180 },
            ]
        }

        expected_result = [
            { 'option': 'Partido 6', 'number': 6, 'votes': 180, 'postproc': 5 },
            { 'option': 'Partido 2', 'number': 2, 'votes': 60, 'postproc': 2 },
            { 'option': 'Partido 5', 'number': 5, 'votes': 56, 'postproc': 2 },
            { 'option': 'Partido 1', 'number': 1, 'votes': 50, 'postproc': 2 },
            { 'option': 'Partido 3', 'number': 3, 'votes': 35, 'postproc': 1 },
            { 'option': 'Partido 4', 'number': 4, 'votes': 15, 'postproc': 0 },
        ]

def test_SainteLague2(self):
        data = {
            'type': 'SAINTE',
            'seats': 12,
            'options': [
                { 'option': 'Partido 1', 'number': 1, 'votes': 50 },
                { 'option': 'Partido 2', 'number': 2, 'votes': 10 },
                { 'option': 'Partido 3', 'number': 3, 'votes': 34 },
                { 'option': 'Partido 4', 'number': 4, 'votes': 25 },
                { 'option': 'Partido 5', 'number': 5, 'votes': 56 },
                { 'option': 'Partido 6', 'number': 6, 'votes': 170 },
            ]
        }

        expected_result = [
            { 'option': 'Partido 6', 'number': 6, 'votes': 170, 'postproc': 6 },
            { 'option': 'Partido 5', 'number': 5, 'votes': 56, 'postproc': 2 },
            { 'option': 'Partido 1', 'number': 1, 'votes': 50, 'postproc': 2 },
            { 'option': 'Partido 3', 'number': 3, 'votes': 34, 'postproc': 1 },
            { 'option': 'Partido 4', 'number': 4, 'votes': 25, 'postproc': 1 },
            { 'option': 'Partido 2', 'number': 2, 'votes': 10, 'postproc': 0 },
        ]
~~~
7. **Soportar diferentes tipos de votaciones.** Realizado por Jose Manuel Escobar Ruesga y Fernando López Morato
~~~
def test_order(self):
        """
            * Definicion: Test para mostrar que aquellas opciones con más votos, son las que menos postprocesado tienen 
            y por tanto son las menos preferidas
            * Entrada: Votacion
                - Number: id del partido
                - Option: nombre de la opcion
                - Votes: Numero de votos que recibe en la votación
            * Salida: los datos de entrada junto con el postprocesado, apareciendo primero el partido mas votado, 
            que es a su vez el menos favorito por tener menos postprocesado
        """        

        data = {
            'type': 'ORDER',
            'options': [
                {  'number': 1,'option': 'Option 1', 'votes': 2 },
                {  'number': 2,'option': 'Option 2', 'votes': 5 },
                {  'number': 3,'option': 'Option 3', 'votes': 1 },
                
            ]
        }

        expected_result = [            
            
            
           
            { 'number': 2,'option': 'Option 2', 'votes': 5,  'postproc': 2995 },
            { 'number': 1,'option': 'Option 1', 'votes': 2,  'postproc': 2998 },
            { 'number': 3,'option': 'Option 3', 'votes': 1, 'postproc': 2999 },
        ]
~~~


## M3 ## 
## M4 ## 

# Entorno de desarrollo 

* Para el entorno de desarrollo el equipo ha trabajado con distintas herramientas: como primera herramienta a usar se ha elegido [Virtual Box](https://www.virtualbox.org/), es necesario tener un entorno Linux virtualizado para trabajar con Decide. 
* También ha sido necesario el registro en [Travis ](https://travis-ci.com/) para realizar distintos tests sobre nuestro trabajar y poder encontrar errores. 
* Se ha necesitado usar [heroku](https://dashboard.heroku.com/apps) para que fuese posible desplegar la aplicación. 
* Como IDE, hemos utilizamosVisual Studio Code como entorno de desarrollo para hacer los cambios necesarios de código.

Para la instalación de nuestro entorno de desarrollo se han seguido una serie de instrucciones:

* Instalar pip, ya que será necesario en el futuro
~~~
sudo apt-get install python3 python3-venv python3-pip postgresql libpq-dev 
~~~
Modificar el archivo requirements.txt
~~~
Django==2.0
pycryptodome==3.6.6
djangorestframework==3.7.7
django-cors-headers==2.1.0
requests==2.18.4
django-filter==1.1.0
psycopg2==2.8.4
django-rest-swagger==2.2.0
coverage==4.5.2
django-nose==1.4.6
jsonnet==0.12.1
~~~
Y su posterior instalación
~~~
pip install -r requirements.txt 
~~~
Crear un entorno virtual para aislar el trabajo que hagamos
~~~
python3 -m venv "Nombre del entorno"
source "Nombre del entorno"/bin/activate
~~~
Otro paso importante es crear nuestra base de datos postgreSQL con un usuario y una base da datos
~~~
sudo su - postgres  
psql -c "create user decide with password 'decide'"
psql -c "create database decidedb owner decide"
psql -c "ALTER ROLE decide CREATEDB"
~~~ 
El siguiente paso será realizar la primera migración para preparar la base dedatos que utilizaremos:
~~~ 
./manage.py migrate
./manage.py createsuperuser
~~~ 
Por último, hay que modificar local_settings.py
~~~ 
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'decidedb',
        'USER': 'decide',
        'PASSWORD': 'decide',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
BASEURL = 'http://localhost:8000'
APIS = {
    'authentication': BASEURL,
    'base': BASEURL,
    'booth': BASEURL,
    'census': BASEURL,
    'mixnet': BASEURL,
    'postproc': BASEURL,
    'store': BASEURL,
    'visualizer': BASEURL,
    'voting': BASEURL,
}
~~~ 