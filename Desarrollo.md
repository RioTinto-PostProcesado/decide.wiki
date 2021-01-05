## Descripción del sistema 

Distintas implementaciones realizadas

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

## **Ley d'Hont**


Es un sistema de reparto de escaños entre los distintos partidos participantes en una votación, en nuestro caso son las opciones.
A continuación mostramos la función desarrollada:

Para comprobar los resultados

## **Aplicar paridad a los resultados.**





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