## Descripción del sistema 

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
ef porcentaje_hombre_mujer(self, hombres, mujeres):
        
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



# Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

Las distintas modificaciones e incrementos del sistema se ha ido realizando a lo largo de una serie de milestones.

## M1 ## 

En este primer incremento se ha explicado a nuestro tutor los cambios que esperamos poder realizar a lo largo del desarrollo en los diferentes milestones

## M2 ## 

1. **Algoritmo Recuento borda.** Realizado por Pablo Leal Díaz y Guillermo Pavón Vargas
2. **Ley d'Hont.** Realizado por Pablo Leal Díaz y Fernando López Morato
3. **Aplicar paridad a los resultados.** Realizado por Alejandro Gómez Caballero y Antonio Javier Moreno González


## M3 ## 
## M4 ## 

## Entorno de desarrollo (800 palabras aproximadamente)

Para el entorno de desarrollo el equipo ha trabajado con distintas herramientas, como primer objetivo ha tenido que tener descargado [Virtual Box](https://www.virtualbox.org/), es necesario tener un entorno Linux virtualizado para trabajar con Decide. También ha sido necesario el registro en [Travis ](https://travis-ci.com/) para realizar distintos tests sobre nuestro trabajar y poder encontrar errores. Ha sido necesario el uso de [heroku](https://dashboard.heroku.com/apps) para que fuese posible desplegar la aplicación. Por último, el equipo ha utilizado Visual Studio Code como entorno de desarrollo para hacer los cambios necesarios de código.