## Descripción del sistema 

Distintas implementaciones realizadas

## **Ley d'Hont**

Es un sistema de reparto de escaños entre los distintos partidos participantes en una votación, en nuestro caso son las opciones.
A continuación mostramos la función desarrollada:

`def dhont(self, options, escanio):
        #Añadimos escaños para todas las opciones
        for opt in options:
            opt['escanio'] = 0

        #Para cada escaño se hacen los calculos para averiguar que opción corresponde con el escaño
        for i in range(escanio):
            max(options, 
                key = lambda x : x['votes'] / (x['escanio'] + 1.0))['escanio'] += 1

        #Se ordenan las opciones según los escaños
        options.sort(key=lambda x: -x['escanio'])
        return Response(options)`

Para comprobar los resultados

# Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

Las distintas modificaciones e incrementos del sistema se ha ido realizando a lo largo de una serie de milestones.

## M1 ## 

En este primer incremento se ha explicado a nuestro tutor los cambios que esperamos poder realizar a lo largo del desarrollo en los diferentes milestones

## M2 ## 

1. **Ley d'Hont.** Realizado por Pablo Leal Díaz y Fernando López Morato

## M3 ## 
## M4 ## 

## Entorno de desarrollo (800 palabras aproximadamente)

Para el entorno de desarrollo el equipo ha trabajado con distintas herramientas, como primer objetivo ha tenido que tener descargado [Virtual Box](https://www.virtualbox.org/), es necesario tener un entorno Linux virtualizado para trabajar con Decide. También ha sido necesario el registro en [Travis ](https://travis-ci.com/) para realizar distintos tests sobre nuestro trabajar y poder encontrar errores. Ha sido necesario el uso de [heroku](https://dashboard.heroku.com/apps) para que fuese posible desplegar la aplicación. Por último, el equipo ha utilizado Visual Studio Code como entorno de desarrollo para hacer los cambios necesarios de código.