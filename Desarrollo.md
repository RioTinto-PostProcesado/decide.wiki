# Descripción del sistema 

Distintas implementaciones realizadas

## **Aplicar paridad a los resultados.**

~~~
def paridad(self, options):
        """
            * Definicion: Devuelve la lista de candidatos intercalando hombres y mujeres en el caso de que se cumpla la paridad
            * Entrada: Json de la votacion
            * Salida: Lista de candidatos ordenada si hay paridad, mensaje de error si no hay paridad
        """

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
            h = 0
            m = 0
            paridad = True

            # Almacenamos en dos listas los hombres y las mujeres
            for candi in candidatos:
                if candi['sexo'] == 'hombre':
                    listaHombres.append(candi)
                elif candi['sexo'] == 'mujer':
                    listaMujeres.append(candi)

            check = self.checkPorcentajeParidad(listaHombres, listaMujeres)

            if not check:
                out = {'message': 'No se cumplen los ratios de paridad 60%-40%'}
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

## **Ley d'Hondt**

~~~
def dhondt(self, options, seats):
        """
            * Definicion: Asigna escaños en las listas electorales
            * Entrada: Json de la votación asignando los escaños según corresponda
            * Salida: Lista de la opciones ordenadas según el número de escaños que posean,
            de mayor a menor
        """
        
        #Para cada opcion se le añaden escaños
        for opt in options:
            opt['postproc'] = 0

        #Para asignar escaños, se realiza la división entre los vosotros que tiene cada opción y los escaños (inicialmente se divide entre 1)
        #El mayor cociente se lleva el escaño
        for i in range(seats):
            max(options, 
                key = lambda x : x['votes'] / (x['postproc'] + 1.0))['postproc'] += 1

        #Se ordenan las opciones según los escaños
        options.sort(key=lambda x: -x['postproc'])
        out = options

        print(out)

        a = len(options)-1
        b = 0
        c = True

        while b < a:
            if(options[b]['votes'] == options[b+1]['votes']):
                c = True
            else:
                c=False
                break
            b = b+1

        if(seats == 0):
            out = {'message': 'Los escaños son insuficientes'}
        elif(c == True):
            out = {'message': 'No hay votos'}
        elif(len(options) < 2):
            out = {'message': 'No hay opciones suficientes'}

        return out
~~~


## **Algoritmo Recuento borda.**

~~~
def groups(self, options):

        """
            * Definicion: Agrupa cada options segun su grupo de votación
            * Entrada: Json de la votacion
            * Salida: Diccionario cuya llave son los grupos de votación y el valor listas de candidatos
        """

        groups = set()
        grpOptions = {}
        
        #Obtener grupos
        for opt in options:
            groups.add(opt["group"])
             
        #Inicializar listas de opciones
        for group in groups:
            grpOptions[group] = []      

        #Categorizar opciones por grupo
        for opt in options:
            grpOptions[opt.get("group")].append(opt)

        return grpOptions
        

def borda(self, options):

        """
            * Definicion: Aplica el algoritmo de recuento Borda 
            * Entrada: Json de la votacion
            * Salida: Lista de candidatos con un nuevo parametro que supone el valor de sus votos tras aplicar borda
        """
        #Comprobamos que options tiene el atributo groups
        if not 'group' in options[0]:
            res = {'message': 'Los votos no se pueden agrupar'}
        else:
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
            * Definicion: Calcula los miembros electos
            * Entrada: Json de la votacion procesada
            * Salida: Lista de candidatos ordenada
        """

        out = []

        for opt in options:

            out.append({
                **opt,
                'paridad': [],
            })

        for i in out:

            escanyos = i['postproc']
            presentados = i['candidatos']
            x = 0

            while escanyos > 0:
              
                i['paridad'].append(presentados[x])
                x = x + 1

                escanyos = escanyos - 1 

        return out  
~~~

## **Verificación del porcentaje representado en las elecciones.**

~~~
def checkPorcentajeParidad(self, hombres, mujeres):
        """
            * Definicion: Comprueba si se cumplen los porcentajes minimos de hombres y mujeres
            * Entrada: Lista de hombres y de mujeres en la votacion
            * Salida: True si se cumple la paridad, False si no se cumple
        """
        total = len(hombres)+len(mujeres)

        porcentajeHombres = len(hombres)/total
        porcentajeMujeres = len(mujeres)/total

        return not (porcentajeMujeres < 0.4 or porcentajeHombres < 0.4)
~~~

## **Método Sainte-Laguë.**

~~~
def sainteLague(self, options, seats):
        """
            * Definicion: Dado un numero de partido con sus votos correspondientes, devuelve los escaños
            o asientos asignados a cada uno utilizando el algoritmo de SainteLague.
            * Entrada: Json de la votacion, y asientos a dividir.
            * Salida: Asientos divididos entre los partidos según sus votos.
        """

        out = []

        for opt in options:

            out.append({
                **opt,

                'postproc': 0,
            })

        out.sort(key=lambda x: -x['votes'])

        asientos = seats

        if(asientos <= 0):

            out = {'message': 'Los escaños son insuficientes'}

            return out

        while asientos > 0:

            actual = 0

            i = 1

            odd = 1

            while i < len(out):

                # Calcula los escaños de los partidos selecionados

                primerValor = out[actual]['votes'] / \
                    (out[actual]['postproc'] + odd)

                segundoValor = out[i]['votes'] / (out[i]['postproc'] + odd)

                if (primerValor >= segundoValor):

                    # Compara el valor de los partidos selecionados

                    i = i + 1

                    odd = odd+2

                else:

                    # Pasa a comparar a los siguientes partidos

                    actual = i

                    i = i + 1

                    odd = odd+2

            out[actual]['postproc'] = out[actual]['postproc'] + \
                1  # Asigna un escaño al partido correspondiente

            asientos = asientos - 1  # Descuenta un asiento a los totales
        
        if(len(options) < 2):
            out = {'message': 'No hay opciones suficientes'}

        return out
~~~

## **Ordenar las votaciones.**

~~~
def order(self, options):
        """
            * options: [
                {
                 option: str,
                 number: int,
                 votes: int,
                 ...extraparams
                }
            * Definición: Método que devolverá el resultado de las votaciones, asignando mayor valor de
            postprocesado a aquellas opciones con las posiciones más altas en votación. La votación de orden
            consistirá en ordenar las opciones sugeridas siguiendo un criterio determinado (por ejemplo,
            preferencia). En caso de que todas las opciones empataran por una cantidad de votos menor a la suma
            de todas las puntuaciones posibles (por ejemplo, para 3 opciones, menos de 6 votos), devolverá un
            mensaje de error.
            * Entrada: votos totales por cada eleccion (es decir, la suma total de los puestos obtenidos por
            cada opción en las votaciones, de forma que las opciones con menos votos serán las que obtuvieran
            posiciones más altas).
            * Salida: lista con las opciones y sus valores de postprocesado correspondientes.
        """

        out = []

        for opt in options:
            out.append({
                **opt,
                'postproc': 0,
            })

        out.sort(key=lambda x: -x['votes'])

        max = len(options)*1000

        a = 0
        b = len(options)
        c = 0
        d = False
        e = 0

        while b != 0:
            c = c+b
            b = b-1

        while e < (len(out)-1):
            if(out[e]['votes'] == out[e+1]['votes'] and out[e]['votes'] < c):
                d=True
            else:
                d=False
                break
            e = e+1

        while a < len(out):
            postproc_a = max-out[a]['votes']
            out[a]['postproc'] = postproc_a
            a = a+1

        if d:
            out = {'message': 'Los escaños son insuficientes'}
        elif(len(options) < 2):
            out = {'message': 'No hay opciones suficientes'}

        return out
~~~

## **Reparto de escaños simple.**

~~~
def simple(self, options, seats):

        """
            * Definicion: Devuelve el número de escaños de una votación según los votos recibidos y los escaños a dividir
            * Entrada: Json de la votacion y número de escaños disponibles
            * Salida: Lista ordenada con los resultados de la votación según los escaños conseguidos
        """

        out = []

        for opt in options:

            out.append({
                **opt,
                'postproc': 0,
            })

        out.sort(key=lambda x: -x['votes'])

        numeroEscanyos = seats
        numeroVotos = 0

        for votes in out:
            numeroVotos= numeroVotos + votes['votes']

        # Valor del escaño es igual al número de votos entre el número de escaños
        valor_escanyo = numeroVotos/numeroEscanyos

        x = 0;        

        #Mientras el número de escaños sea mayor a cero
        while numeroEscanyos > 0:
            
            #Si contador es menor que la longitud de out que intuyo es la cantidad de partidos que se presentan
            if x < len(out):
                
                #Los escaños se sacan truncando los votos entre el valor del escaño 
                escanyos = math.trunc(out[x]['votes']/valor_escanyo)

                #Voy asignando los escaños según el contador
                out[x]['postproc'] = escanyos

                #Actualizo el número de escaños
                numeroEscanyos = numeroEscanyos - escanyos 
                
                #Actualizo el contador
                x = x + 1
           
            else:

                #Controlo el partido actual
                actual = 0
                i = 1

                while i < len(out):

                    #El valor actual es el valor de los votos del partido del valor actual del escaño menos los escaños actuales del partido 
                    valor_Actual = out[actual]['votes']/valor_escanyo - out[actual]['postproc']
                    valor_Comparado = out[i]['votes']/valor_escanyo - out[i]['postproc']

                    if (valor_Actual >= valor_Comparado):

                        i = i + 1

                    else:

                        actual = i
                        i = i + 1


                out[actual]['postproc'] = out[actual]['postproc'] + 1

                numeroEscanyos = numeroEscanyos - 1

        if(len(options) < 2):
            out = {'message': 'No hay opciones suficientes'}

        return out
~~~


# Visión global del proceso de desarrollo 

Las distintas modificaciones e incrementos del sistema se ha ido realizando a lo largo de una serie de milestones.

## M1 ## 

En este primer incremento se ha explicado a nuestro tutor los cambios que esperamos poder realizar a lo largo del desarrollo en los diferentes milestones

## M2 ## 
Para poder implementar e integrar los datos, se realizan una serie de test para introducir los datos que deseemos y sus resultados esperados y probar el funcionamiento de los métodos:

1. **Algoritmo Recuento borda.** Realizado por Pablo Leal Díaz 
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
5. **Método Sainte-Laguë.** Realizado por Guillermo Pavón Vargas 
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
6. **Ordenar las votaciones.** Realizado por Jose Manuel Escobar Ruesga y Fernando López Morato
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
Continuación con las pruebas de los métodos ya definidos

1. **Ordenar los votos.** 
~~~
def test_order_noVotes(self):
        """
            * Definicion: Test para mostrar que aquellas opciones con más votos,en esta ocasion no hay votos
            * Entrada: Votacion
                - Number: id del partido
                - Option: nombre de la opcion
                - Votes: Numero de votos que recibe en la votación
            * Salida: los datos de entrada junto con el postprocesado, apareciendo primero el partido mas votado, que es a su vez el menos favorito por tener menos postprocesado
        """        

        data = {
            'type': 'ORDER',
            'options': [
                {  'number': 1,'option': 'Option 1', 'votes': 0 },
                {  'number': 2,'option': 'Option 2', 'votes': 0 },
                {  'number': 3,'option': 'Option 3', 'votes': 0 },
                
            ]
        }

        expected_result = {
            'message': 'Los escaños son insuficientes'
        }

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

    def test_order_error(self):
        """
            * Definicion: Test para mostrar que aquellas opciones con más votos, son las que menos postprocesado tienen y por tanto son las menos preferidas
            * Entrada: Votacion
                - Number: id del partido
                - Option: nombre de la opcion
                - Votes: Numero de votos que recibe en la votación
            * Salida: Codigo 404
        """        

        data = {
            'type': 'ORDER',
            'options': [
                {  'number': 1,'option': 'Option 1', 'votes': 2 },
                {  'number': 2,'option': 'Option 2', 'votes': 5 },
                {  'number': 3,'option': 'Option 3', 'votes': 1 },
                
            ]
        }

        response = self.client.post('/postproci/', data, format='json')
        self.assertEqual(response.status_code, 404)

    def test_order_tie_littleVotes(self):
        """
            * Definición: Test para mostrar que aquellas opciones con más votos. En esta ocasión, hay
            empate (entre todas las opciones) a una cantidad de votos menor a la suma de todas
            las puntuaciones posibles a recibir por cada opción
            * Entrada: Votación
                - Number: id del partido
                - Option: nombre de la opcion
                - Votes: Numero de votos que recibe en la votación
            * Salida: Código 200 con mensaje de que no hay escaños suficientes para repartir
        """        

        data = {
            'type': 'ORDER',
            'options': [
                {  'number': 1,'option': 'Option 1', 'votes': 2 },
                {  'number': 2,'option': 'Option 2', 'votes': 2 },
                {  'number': 3,'option': 'Option 3', 'votes': 2 },
                
            ]
        }

        expected_result = {
            'message': 'Los escaños son insuficientes'
        }

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

    def test_order_littleOptions(self):
        """
            * Definición: Test de algoritmo de orden con una votación con sólo una opción
            * Entrada: Votación
                - Number: id del partido
                - Option: nombre de la opción
                - Votes: Número de votos que recibe en la votación
            * Salida: Mensaje de error indicando que no hay opciones suficientes
        """
        data = {
            'type': 'ORDER',
            'options': [
                {  'number': 1,'option': 'Option 1', 'votes': 2 },
            ]
        }

        expected_result = {
            'message': 'No hay opciones suficientes'}

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~

2. **Sistema d'Hondt.** 
~~~
def test_dhondt_error(self):
        """
            * Definicion: Test negativo que no recibe escaños
            * Entrada: Votacion
                - Number: id del partido
                - Option: nombre de la opcion
                - Votes: Numero de votos que recibe en la votación
            * Salida: Codigo 200 con mensaje de que no hay escaños suficientes para repartir
        """

        data = {
            "type": "DHONDT",
            "seats": 0,
            "options": [
                { "option": "Option 1", "number": 1, "votes": 10 },
                { "option": "Option 2", "number": 2, "votes": 0 },
                { "option": "Option 3", "number": 3, "votes": 0 },
                { "option": "Option 4", "number": 4, "votes": 1 },
                { "option": "Option 5", "number": 5, "votes": 4 },
                { "option": "Option 6", "number": 6, "votes": 2 },
            ]
        }
        
        expected_result = {
            'message': 'Los escaños son insuficientes'
        }
        
        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result) 

    def test_dhondt_mal(self):
        """
            * Definicion: Test negativo que no recibe escaños
            * Entrada: Votacion
                - Number: id del partido
                - Option: nombre de la opcion
                - Votes: Numero de votos que recibe en la votación
            * Salida: Codigo 404
        """

        data = {
            "type": "DHONDT",
            "options": [
                { "option": "Option 1", "number": 1, "votes": 10 },
                { "option": "Option 2", "number": 2, "votes": 0 },
                { "option": "Option 3", "number": 3, "votes": 0 },
                { "option": "Option 4", "number": 4, "votes": 1 },
                { "option": "Option 5", "number": 5, "votes": 4 },
                { "option": "Option 6", "number": 6, "votes": 2 },
            ]
        }
        
        response = self.client.post('/postproci/', data, format='json')
        self.assertEqual(response.status_code, 404)
    
    def test_dhondt_noVotes(self):
        """
            * Definición: Test negativo que no recibe votos
            * Entrada: Votación
                - Number: id del partido
                - Option: nombre de la opción
                - Votes: Numero de votos que recibe en la votación
            * Salida: Código 200 con los datos de entrada junto con el postprocesado, de forma
            que ningún partido recibe escaños
        """

        data = {
            "type": "DHONDT",
            "seats": 8,
            "options": [
                { "option": "Option 1", "number": 1, "votes": 0 },
                { "option": "Option 2", "number": 2, "votes": 0 },
                { "option": "Option 3", "number": 3, "votes": 0 },
                { "option": "Option 4", "number": 4, "votes": 0 },
                { "option": "Option 5", "number": 5, "votes": 0 },
                { "option": "Option 6", "number": 6, "votes": 0 },
            ]
        }
        
        expected_result = {
            'message': 'No hay votos'
        }
   
        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~

3. **Test simple y sin paridad.** 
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
                {'option': 'Partido rojo', 'number': 1, 'votes': 120, 'postproc': 4, 'candidatos': [
                 {'sexo': 'hombre', 'id': '1'}, {'sexo': 'hombre', 'id': '2'}, {
                     'sexo': 'hombre', 'id': '3'}, {'sexo': 'hombre', 'id': '4'}
                 ]},
                {'option': 'Partido azul', 'number': 2, 'votes': 89, 'postproc': 3, 'candidatos': [
                 {'sexo': 'hombre', 'id': '1'}, {'sexo': 'mujer', 'id': '2'}, {
                     'sexo': 'mujer', 'id': '3'}, {'sexo': 'mujer', 'id': '4'}
                 ]},
                {'option': 'Partido naranja', 'number': 3, 'votes': 10, 'postproc': 2, 'candidatos': [
                 {'sexo': 'hombre', 'id': '1'}, {'sexo': 'mujer', 'id': '2'}, {
                     'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '4'}
                 ]},
                {'option': 'Partido morado', 'number': 4, 'votes': 26, 'postproc': 1, 'candidatos': [
                 {'sexo': 'hombre', 'id': '1'}, {'sexo': 'mujer', 'id': '2'}, {
                     'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '4'}
                 ]},
            ]
        }

        expected_result = {
            'message': 'No se cumplen los ratios de paridad 60%-40%'}

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

def test_simple(self):

        """
            * Definicion: Comprueba que el método simple devuelva los resultados esperados
            * Entrada: Json de la votacion
            * Salida: Codigo 200 y Json con el resultado de la votación
        """
        data = {
            'type': 'SIMPLE',
            'seats':10,
            'options': [
                { 'option': 'Mortadelo', 'number': 1, 'votes': 5 },
                { 'option': 'Filemon', 'number': 2, 'votes': 2 },
                { 'option': 'Bacterio', 'number': 3, 'votes': 4 },
                { 'option': 'Ofelia', 'number': 4, 'votes': 3 },
                { 'option': 'Super', 'number': 5, 'votes': 5 },
                { 'option': 'Botones Sacarino', 'number': 6, 'votes': 1 },
        
            ]
        }

        expected_result = [
            { 'option': 'Mortadelo', 'number': 1, 'votes': 5, 'postproc': 3 },
            { 'option': 'Super', 'number': 5, 'votes': 5, 'postproc': 3 },
            { 'option': 'Bacterio', 'number': 3, 'votes': 4, 'postproc': 2 },
            { 'option': 'Ofelia', 'number': 4, 'votes': 3, 'postproc': 1 },
            { 'option': 'Filemon', 'number': 2, 'votes': 2, 'postproc': 1 },
            { 'option': 'Botones Sacarino', 'number': 6, 'votes': 1, 'postproc': 0 },
            

        ]

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)


       
def test_simple_grande(self):
        """
            * Definicion: Comprueba que el método simple devuelva los resultados esperados 
            * Entrada: Json de la votacion
            * Salida: Codigo 200 y Json con el resultado de la votación
        """
        data = {
            'type': 'SIMPLE',
            'seats': 500,
            'options': [
                { 'option': 'Mortadelo', 'number': 1, 'votes': 10000 },
                { 'option': 'Filemon', 'number': 2, 'votes': 20000 },
                { 'option': 'Bacterio', 'number': 3, 'votes': 500 },
                { 'option': 'Ofelia', 'number': 4, 'votes':  400},
                { 'option': 'Super', 'number': 5, 'votes': 15000 },
                { 'option': 'Botones Sacarino', 'number': 6, 'votes': 4100 },

            ]
        }

        expected_result = [
            { 'option': 'Filemon', 'number': 2, 'votes': 20000, 'postproc': 200 },
            { 'option': 'Super', 'number': 5, 'votes': 15000, 'postproc': 150 },
            { 'option': 'Mortadelo', 'number': 1, 'votes': 10000, 'postproc':  100},
            { 'option': 'Botones Sacarino', 'number': 6, 'votes': 4100, 'postproc': 41 },
            { 'option': 'Bacterio', 'number': 3, 'votes': 500, 'postproc': 5 },
            { 'option': 'Ofelia', 'number': 4, 'votes': 400, 'postproc': 4 },
        ]
        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

def testSimpleFalla(self):
        
        """
            *Definicion: Comprueba que si no se accede correctamente a la url el método devuelve un 404
            *Entrada: Json de la votacion
            *Salida: Codigo 404
        """

        data = {
            'type': 'SIMPLE',
            'seats':1,
            'options': [
                { 'option': 'Mortadelo', 'number': 1, 'votes': 5 }
            ]
        }

        
        response = self.client.post('/postproci/', data, format='json')
        self.assertEqual(response.status_code, 404)

def test_simple_sin_paridad(self):
        
        """
            * Definicion: Comprueba que el método sin_paridad devuelve los candidatos electos correctos 
            * Entrada: Json de la votacion
            * Salida: Codigo 200 y Json con el resultado de la votación y los candidatos electos
        """

        data = {
            'type': 'SIMPLE_SIN_PARIDAD',
            'seats':5,
            'options': [
                { 'option': 'Mortadelo', 'number': 1, 'votes': 50,'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ]}, 
                { 'option': 'Filemon', 'number': 2, 'votes': 30,'candidatos': [
                {'sexo':'mujer','id':'1'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ]}
            ]
        }

        expected_result = [

            { 'option': 'Mortadelo', 'number': 1, 'votes': 50, 'postproc': 3, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ], 
                'paridad': [
                {'sexo':'hombre','id':'1'},
                {'sexo':'mujer','id':'2'},
                {'sexo':'hombre','id':'3'}
                ]
            },
              
            { 'option': 'Filemon', 'number': 2, 'votes': 30, 'postproc': 2 , 'candidatos': [
                 {'sexo':'mujer','id':'1'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ], 
                'paridad': [
                {'sexo':'mujer','id':'1'},
                {'sexo':'hombre','id':'2'},
                ]
            }
        ]
        

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.maxDiff = None
        self.assertEqual(values, expected_result)



def test_simple_sin_paridad_grande(self):
        
        """
            * Definicion: Comprueba que el método sin_paridad devuelve los candidatos electos correctos
            * Entrada: Json de la votacion
            * Salida: Codigo 200 y Json con el resultado de la votación y los candidatos electos
        """

        data = {
            'type': 'SIMPLE_SIN_PARIDAD',
            'seats':10,
            'options': [
                { 'option': 'Mortadelo', 'number': 1, 'votes': 5,'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ]}, 
                { 'option': 'Filemon', 'number': 2, 'votes': 2,'candidatos': [
                 {'sexo':'mujer','id':'1'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ]},
                { 'option': 'Bacterio', 'number': 3, 'votes': 4, 'candidatos': [
                 {'sexo':'mujer','id':'1'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ]}, 
                { 'option': 'Ofelia', 'number': 4, 'votes': 3,'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ] },
                { 'option': 'Super', 'number': 5, 'votes': 5 ,'candidatos': [
                 {'sexo':'mujer','id':'1'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ]},
                { 'option': 'Botones Sacarino', 'number': 6, 'votes': 1 ,'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ]},
        
            ]
        }

        expected_result = [

            { 'option': 'Mortadelo', 'number': 1, 'votes': 5, 'postproc': 3, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ], 
                'paridad': [
                {'sexo':'hombre','id':'1'},
                {'sexo':'mujer','id':'2'},
                {'sexo':'hombre','id':'3'}
                ]
            },
              
            { 'option': 'Super', 'number': 5, 'votes': 5, 'postproc': 3 , 'candidatos': [
                 {'sexo':'mujer','id':'1'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ], 
                'paridad': [
                {'sexo':'mujer','id':'1'},
                {'sexo':'hombre','id':'2'},
                {'sexo':'hombre','id':'3'}
                ]
            },
            { 'option': 'Bacterio', 'number': 3, 'votes': 4, 'postproc': 2 , 'candidatos': [
                 {'sexo':'mujer','id':'1'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ], 
                'paridad': [
                {'sexo':'mujer','id':'1'},
                {'sexo':'hombre','id':'2'}
                ]
            },
            { 'option': 'Ofelia', 'number': 4, 'votes': 3, 'postproc': 1 , 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ], 
                'paridad': [
                {'sexo':'hombre','id':'1'}
                ]
            },
            { 'option': 'Filemon', 'number': 2, 'votes': 2, 'postproc': 1 , 'candidatos': [
                {'sexo':'mujer','id':'1'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ], 
                'paridad': [
                    {'sexo':'mujer','id':'1'}
                ]},
            { 'option': 'Botones Sacarino', 'number': 6, 'votes': 1, 'postproc': 0 , 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ], 
                'paridad': [
                ]
            }
        ]
        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)


def test_simple_littleOptions(self):
        """
            * Definición: Test de algoritmo simple con una votación con sólo una opción
            * Entrada: Votación
                - Number: id del partido
                - Option: nombre de la opción
                - Votes: Número de votos que recibe en la votación
            * Salida: Mensaje de error indicando que no hay opciones suficientes
        """
        data = {
            'type': 'SIMPLE',
            'seats':10,
            'options': [
                { 'option': 'Mortadelo', 'number': 1, 'votes': 5 },
            ]
        }

        expected_result = {
            'message': 'No hay opciones suficientes'}

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~
4. **Test Sainte_Lague.** 
~~~
def test_SainteLague1(self):
        data = {
            'type': 'SAINTE',
            'seats': 12,
            'options': [
                {'option': 'Partido 1', 'number': 1, 'votes': 50},
                {'option': 'Partido 2', 'number': 2, 'votes': 10},
                {'option': 'Partido 3', 'number': 3, 'votes': 34},
                {'option': 'Partido 4', 'number': 4, 'votes': 25},
                {'option': 'Partido 5', 'number': 5, 'votes': 56},
                {'option': 'Partido 6', 'number': 6, 'votes': 170},
            ]
        }

        expected_result = [
            {'option': 'Partido 6', 'number': 6, 'votes': 170, 'postproc': 9},
            {'option': 'Partido 5', 'number': 5, 'votes': 56, 'postproc': 2},
            {'option': 'Partido 1', 'number': 1, 'votes': 50, 'postproc': 1},
            {'option': 'Partido 3', 'number': 3, 'votes': 34, 'postproc': 0},
            {'option': 'Partido 4', 'number': 4, 'votes': 25, 'postproc': 0},
            {'option': 'Partido 2', 'number': 2, 'votes': 10, 'postproc': 0},
        ]

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

def test_SainteLague2(self):
        data = {
            'type': 'SAINTE',
            'seats': 15,
            'options': [
                {'option': 'Partido 1', 'number': 1, 'votes': 50},
                {'option': 'Partido 2', 'number': 2, 'votes': 10},
                {'option': 'Partido 3', 'number': 3, 'votes': 34},
                {'option': 'Partido 4', 'number': 4, 'votes': 25},
                {'option': 'Partido 5', 'number': 5, 'votes': 56},
                {'option': 'Partido 6', 'number': 6, 'votes': 170},
                {'option': 'Partido 7', 'number': 7, 'votes': 90},

            ]
        }

        expected_result = [
            {'option': 'Partido 6', 'number': 6, 'votes': 170, 'postproc': 9},
            {'option': 'Partido 7', 'number': 7, 'votes': 90, 'postproc': 4},
            {'option': 'Partido 5', 'number': 5, 'votes': 56, 'postproc': 1},
            {'option': 'Partido 1', 'number': 1, 'votes': 50, 'postproc': 1},
            {'option': 'Partido 3', 'number': 3, 'votes': 34, 'postproc': 0},
            {'option': 'Partido 4', 'number': 4, 'votes': 25, 'postproc': 0},
            {'option': 'Partido 2', 'number': 2, 'votes': 10, 'postproc': 0},
        ]

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

def test_SainteLague3(self):

        """
            * Definicion: Comprueba que el método SainteLague devuelve los asientos correctos
            * Entrada: Json de la votacion
            * Salida: Codigo 200 y Json con el resultado de la votación y los asientos correctos
        """

        
        data = {
            'type': 'SAINTE',
            'seats': 15,
            'options': [
                {'option': 'Partido 1', 'number': 1, 'votes': 50},
                {'option': 'Partido 2', 'number': 2, 'votes': 10},
                {'option': 'Partido 3', 'number': 3, 'votes': 5},
                {'option': 'Partido 4', 'number': 4, 'votes': 25},
                {'option': 'Partido 5', 'number': 5, 'votes': 56},
                {'option': 'Partido 6', 'number': 6, 'votes': 120},
                {'option': 'Partido 7', 'number': 7, 'votes': 45},
            ]
        }

        expected_result = [
            {'option': 'Partido 6', 'number': 6, 'votes': 120, 'postproc': 8},
            {'option': 'Partido 5', 'number': 5, 'votes': 56, 'postproc': 3},
            {'option': 'Partido 1', 'number': 1, 'votes': 50, 'postproc': 2},
            {'option': 'Partido 7', 'number': 7, 'votes': 45, 'postproc': 2},
            {'option': 'Partido 4', 'number': 4, 'votes': 25, 'postproc': 0},
            {'option': 'Partido 2', 'number': 2, 'votes': 10, 'postproc': 0},
            {'option': 'Partido 3', 'number': 3, 'votes': 5, 'postproc': 0},
        ]

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

def test_SainteLague4(self):

        """
            * Definicion: Comprueba que el método SainteLague devuelve los asientos correctos
            * Entrada: Json de la votacion
            * Salida: Codigo 200 y Json con el resultado de la votación y los asientos correctos
        """

        data = {
            'type': 'SAINTE',
            'seats': 7,
            'options': [
                {'option': 'Partido 1', 'number': 1, 'votes': 50},
                {'option': 'Partido 2', 'number': 2, 'votes': 10},
                {'option': 'Partido 3', 'number': 3, 'votes': 5},
                {'option': 'Partido 4', 'number': 4, 'votes': 25},
                {'option': 'Partido 5', 'number': 5, 'votes': 56},
                {'option': 'Partido 6', 'number': 6, 'votes': 120},
                {'option': 'Partido 7', 'number': 7, 'votes': 45},

            ]
        }

        expected_result = [

            {'option': 'Partido 6', 'number': 6, 'votes': 120, 'postproc': 4},
            {'option': 'Partido 5', 'number': 5, 'votes': 56, 'postproc': 2},
            {'option': 'Partido 1', 'number': 1, 'votes': 50, 'postproc': 1},
            {'option': 'Partido 7', 'number': 7, 'votes': 45, 'postproc': 0},
            {'option': 'Partido 4', 'number': 4, 'votes': 25, 'postproc': 0},
            {'option': 'Partido 2', 'number': 2, 'votes': 10, 'postproc': 0},
            {'option': 'Partido 3', 'number': 3, 'votes': 5, 'postproc': 0},
        ]

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

def test_SainteLagueURL(self):

        """
            *Definicion: Comprueba que si no se accede correctamente a la url el método devuelve un 404
            *Entrada: Json de la votacion
            *Salida: Codigo 404
        """
        data = {
            'type': 'SAINTE',
            'seats': 7,
            'options': [
                {'option': 'Partido 1', 'number': 1, 'votes': 50},
                {'option': 'Partido 2', 'number': 2, 'votes': 10},
                {'option': 'Partido 3', 'number': 3, 'votes': 5},
                {'option': 'Partido 4', 'number': 4, 'votes': 25},
                {'option': 'Partido 5', 'number': 5, 'votes': 56},
                {'option': 'Partido 6', 'number': 6, 'votes': 120},
                {'option': 'Partido 7', 'number': 7, 'votes': 45},
            ]
        }

        

        response = self.client.post('/postproco/', data, format='json')

        self.assertEqual(response.status_code, 404)

def test_SainteLagueMal(self):
        data = {
            'type': 'SAINTE',
            'seats': 0,
            'options': [
                {'option': 'Partido 1', 'number': 1, 'votes': 50},
                {'option': 'Partido 2', 'number': 2, 'votes': 10},
                {'option': 'Partido 3', 'number': 3, 'votes': 34},
                {'option': 'Partido 4', 'number': 4, 'votes': 25},
                {'option': 'Partido 5', 'number': 5, 'votes': 56},
                {'option': 'Partido 6', 'number': 6, 'votes': 170},
                {'option': 'Partido 7', 'number': 7, 'votes': 90},
            ]
        }

        expected_result = {
            'message': 'Los escaños son insuficientes'}

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

def test_SainteLague_littleOptions(self):
        """
            * Definición: Test de algoritmo de Sainte Lague con una votación con sólo una opción
            * Entrada: Votación
                - Number: id del partido
                - Option: nombre de la opción
                - Votes: Número de votos que recibe en la votación
            * Salida: Mensaje de error indicando que no hay opciones suficientes
        """
        data = {
            'type': 'SAINTE',
            'seats': 12,
            'options': [
                {'option': 'Partido 1', 'number': 1, 'votes': 50},
            ]
        }

        expected_result = {
            'message': 'No hay opciones suficientes'}

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)


def test_saint_lague_sin_paridad(self):
        
        """
            * Definicion: Comprueba que el método sin_paridad devuelve los candidatos electos correctos con el algoritmo Saint Lague
            * Entrada: Json de la votacion
            * Salida: Codigo 200 y Json con el resultado de la votación y los candidatos electos
        """

        data = {
            'type': 'SAINTE_LAGUE_SIN_PARIDAD',
            'seats':12,
            'options': [
                { 'option': 'Partido 1', 'number': 1, 'votes': 50,'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ]}, 
                { 'option': 'Partido 2', 'number': 2, 'votes': 10,'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ]},
                {'option': 'Partido 3', 'number': 3, 'votes': 34, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ]}, 
                { 'option': 'Partido 4', 'number': 4, 'votes': 25,'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ] },
                { 'option': 'Partido 5', 'number': 5, 'votes': 56,'candidatos': [
                {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ]},
                { 'option': 'Partido 6', 'number': 6, 'votes': 170,'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ,{'sexo':'hombre','id':'7'}
                ,{'sexo':'mujer','id':'8'}
                ,{'sexo':'hombre','id':'9'}
                ,{'sexo':'mujer','id':'10'}
                ,{'sexo':'hombre','id':'11'}
                ,{'sexo':'mujer','id':'12'}
                ]},
        
            ]
        }

        expected_result = [

            { 'option': 'Partido 6', 'number': 6, 'votes': 170, 'postproc': 9, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ,{'sexo':'hombre','id':'7'}
                ,{'sexo':'mujer','id':'8'}
                ,{'sexo':'hombre','id':'9'}
                ,{'sexo':'mujer','id':'10'}
                ,{'sexo':'hombre','id':'11'}
                ,{'sexo':'mujer','id':'12'}
                ], 
                'paridad': [
                {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ,{'sexo':'hombre','id':'7'}
                ,{'sexo':'mujer','id':'8'}
                ,{'sexo':'hombre','id':'9'}
                ]
            },
              
            {'option': 'Partido 5', 'number': 5, 'votes': 56, 'postproc': 2, 'candidatos': [
                {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ], 
                'paridad': [
                {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ]
            },
            { 'option': 'Partido 1', 'number': 1, 'votes': 50, 'postproc': 1, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ], 
                'paridad': [{'sexo':'hombre','id':'1'}]
            },
            { 'option': 'Partido 3', 'number': 3, 'votes': 34, 'postproc': 0 , 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ], 
                'paridad': []
            },
            { 'option': 'Partido 4', 'number': 4, 'votes': 25, 'postproc': 0, 'candidatos': [
                {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ], 
                'paridad': []
                },
            { 'option': 'Partido 2', 'number': 2, 'votes': 10, 'postproc': 0 , 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'5'}
                ,{'sexo':'mujer','id':'6'}
                ], 
                'paridad': []
            }
            
        ]
        

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~
5. **Test Recuento Borda.** 
~~~
def test_bordaGrupoUnico(self):
        """
            * Definicion: Test donde solo existe un grupo de votación
            * Entrada: Votacion
                - Number: id del partido
                - Option: nombre de la opcion
                - Votes: Numero de votos que recibe en la votación
                - Group: Grupo de votación al que pertenece
            * Salida: los datos de entrada con un nuevo parámetro llamado total
            que supone el valor de esa opción tras aplicar el algoritmo
        """        
        data = {
            "type": "BORDA",	
            "options": [
                { "option": "Option 2", "number": 2, "votes": 10, "group":"g1" },
                { "option": "Option 3", "number": 3, "votes": 7, "group":"g1" },
                { "option": "Option 1", "number": 4, "votes": 8, "group":"g1" }
                 ]
        }

        expected_result = [

                { "option": "Option 2", "number": 2, "votes": 10, "group":"g1", "total":75 },
                { "option": "Option 1", "number": 4, "votes": 8, "group":"g1", "total": 50},
                { "option": "Option 3", "number": 3, "votes": 7, "group":"g1", "total":25}   
            ]

        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

def test_bordaNoGroup(self):
        """
            * Definicion: Test donde los votos no estan agrupados
            * Entrada: Votacion
                - Number: id del partido
                - Option: nombre de la opcion
                - Votes: Numero de votos que recibe en la votación
            * Salida: mensaje de error
        """

        data = {
            "type": "BORDA",	
            "options": [
                { "option": "Option 2", "number": 2, "votes": 10},
                { "option": "Option 1", "number": 1, "votes": 5},
                { "option": "Option 3", "number": 3, "votes": 7},
                { "option": "Option 1", "number": 4, "votes": 8},
                { "option": "Option 2", "number": 5, "votes": 3},
                { "option": "Option 3", "number": 6, "votes": 2} 
            ]
        }

        expected_result = {'message': 'Los votos no se pueden agrupar'}

        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

def test_bordaMulti(self):
        data = {
            "type": "BORDA",	
            "options": [
                { "option": "Option 2", "number": 2, "votes": 105, "group":"g1" },
                { "option": "Option 1", "number": 1, "votes": 453, "group":"g1" },
                { "option": "Option 3", "number": 3, "votes": 242, "group":"g1" },
                { "option": "Option 1", "number": 4, "votes": 67, "group":"g2" },
                { "option": "Option 2", "number": 5, "votes": 23, "group":"g2" },
                { "option": "Option 3", "number": 6, "votes": 45, "group":"g2" },
                { "option": "Option 1", "number": 7, "votes": 230, "group":"g3" },
                { "option": "Option 2", "number": 8, "votes": 334, "group":"g3" },
                { "option": "Option 3", "number": 9, "votes": 234, "group":"g3" }
                
            ]
        }
        expected_result = [
                { "option": "Option 1", "number": 1, "votes": 453, "group":"g1", "total":2400},
                { "option": "Option 2", "number": 8, "votes": 334, "group":"g3", "total":2394},
                { "option": "Option 3", "number": 3, "votes": 242, "group":"g1", "total":1600},
                { "option": "Option 3", "number": 9, "votes": 234, "group":"g3", "total":1596},
                { "option": "Option 2", "number": 2, "votes": 105, "group":"g1", "total":800},
                { "option": "Option 1", "number": 7, "votes": 230, "group":"g3", "total":798},
                { "option": "Option 1", "number": 4, "votes": 67, "group":"g2","total":405},
                { "option": "Option 3", "number": 6, "votes": 45, "group":"g2", "total":270},
                { "option": "Option 2", "number": 5, "votes": 23, "group":"g2", "total":135}
                
            ]


        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

def test_bordaNoType(self):
        """
            * Definicion: Test donde no se especifica type en el json de entrada
            * Entrada: Votacion
                - Number: id del partido
                - Option: nombre de la opcion
                - Votes: Numero de votos que recibe en la votación
                - Group: Grupo de votación al que pertenece
            * Salida: los datos de entrada tras aplicarle el type por defecto que es
            la función identity
        """        
        data = {	
            "options": [
                { "option": "Option 2", "number": 1, "votes": 10, "group":"g1" },
                { "option": "Option 3", "number": 2, "votes": 7, "group":"g1" },
                { "option": "Option 1", "number": 3, "votes": 8, "group":"g1" }
                ]
        }

        expected_result = [
            { "option": "Option 2", "number": 1, "votes": 10, "group":"g1", "postproc":10},
            { "option": "Option 1", "number": 3, "votes": 8, "group":"g1" , "postproc":8},
            { "option": "Option 3", "number": 2, "votes": 7, "group":"g1" , "postproc":7} 
            ]

        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

def test_bordaWrongPath(self):
        """
            * Definicion: Test que verifica que obtenemos un not found al realizar
            un post a una página que no existe
            * Entrada: Votacion
                - Number: id del partido
                - Option: nombre de la opcion
                - Votes: Numero de votos que recibe en la votación
                - Group: Grupo de votación al que pertenece
            * Salida: 404, not found
        """        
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

        response = self.client.post("/postprocesado/", data, format="json")
        self.assertEqual(response.status_code, 404)
~~~
6. **Test Paridad.** 
~~~
def testParidad2(self):
        """
            * Definicion: Test positivo con 2 hombres y 3 mujeres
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
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'mujer','id':'5'}
                ]}
            ]
        }

        expected_result = [
            { 'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 5, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'2'}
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

    
def testParidad3(self):
        """
            * Definicion: Test positivo con 3 hombres y 2 mujeres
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
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'mujer','id':'5'}
                ]}

            ]
        }

        expected_result = [
            { 'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 5, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'mujer','id':'5'}
                ],
                'paridad': [
                 {'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'5'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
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
                {'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 5, 'candidatos': [
                 {'sexo': 'hombre', 'id': '1'}, {'sexo': 'mujer', 'id': '2'}, {
                     'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '4'}, {'sexo': 'mujer', 'id': '5'}
                 ]}
            ]
        }

        response = self.client.post('/postproci/', data, format='json')
        self.assertEqual(response.status_code, 404)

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
                {'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 5, 'candidatos': [
                 {'sexo': 'hombre', 'id': '1'}, {'sexo': 'mujer', 'id': '2'}, {
                     'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '4'}, {'sexo': 'mujer', 'id': '5'}
                 ]}

            ]
        }


        expected_result = [
            {'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 5, 'candidatos': [
                {'sexo': 'hombre', 'id': '1'}, {'sexo': 'mujer', 'id': '2'}, {
                    'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '4'}, {'sexo': 'mujer', 'id': '5'}
            ],
                'paridad': [
                {'sexo': 'mujer', 'id': '2'}, {'sexo': 'hombre', 'id': '1'}, {
                    'sexo': 'mujer', 'id': '4'}, {'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '5'}
            ]}
        ]

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)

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
                {'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 1, 'candidatos': [
                 {'sexo': 'hombre', 'id': '1'}, {'sexo': 'mujer', 'id': '2'}, {
                     'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '4'}, {'sexo': 'mujer', 'id': '5'}
                 ]}
            ]
        }


        expected_result = [
            {'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 1, 'candidatos': [
                {'sexo': 'hombre', 'id': '1'}, {'sexo': 'mujer', 'id': '2'}, {
                    'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '4'}, {'sexo': 'mujer', 'id': '5'}
            ],
                'paridad': [
                {'sexo': 'mujer', 'id': '2'}
            ]}
        ]

        response = self.client.post('/postproc/', data, format='json')

        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~
7. **Test de Identidad.** 
~~~
def test_identity_littleOptions(self):
        """
            * Definición: Test de algoritmo de identidad con una votación con sólo una opción
            * Entrada: Votación
                - Number: id del partido
                - Option: nombre de la opción
                - Votes: Número de votos que recibe en la votación
            * Salida: Mensaje de error indicando que no hay opciones suficientes
        """
        data = {
            'type': 'IDENTITY',
            'options': [
                {'option': 'Option 1', 'number': 1, 'votes': 5},
            ]
        }

        expected_result = {
            'message': 'No hay opciones suficientes'}

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~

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