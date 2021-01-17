## Resumen ejecutivo 

En el repositorio de este equipo se ha subido el proyecto del equipo Decide-RioTinto-PostProcesado en el cuál se pretende dar solución añadir funcionalidad respecto a:

* Paridad de resultados: este método se encarga de ordenar los resultados teniendo siempre en cuenta que debe haber una proporción entre el 60% y 40% de representación masculina y femenina.
* Sistema d'Hondt: Sistema d'Hondt es un método para asignar escaños en las listas electorales. Se caracteriza por dividir sucesivamente los totales de los votos obtenidos por los distintos partidos y asignándo los escaños a los promedios más altos.
* Algoritmo recuento borda: proceso electoral, cuyo algoritmo consiste en elegir un número n igual o inferior al número de candidatos. Cada elector hace una lista de n candidatos por orden de preferencia. Al primero de la lista se le atribuyen n puntos, al segundo n - 1 y así sucesivamente, hasta el n de la lista al que se asigna 1 punto. El resultado de cada candidato es la suma de los puntos que haya obtenido. Será elegido el o los candidatos que obtengan mayor número de puntos.
* Método sin paridad de los resultados: metodo que devolverá el resultado de las votaciones sin tener en cuenta la paridad de las personas presentadas a la votación.
* Verificación del porcentaje representado en las elecciones:  este método se encarga de verificar si se cumple un porcentaje equilibrado entre hombres y mujeres (40% - 60%)
* Método Sainte-Laguë:  este método devuelve el resultado de las votaciones ordenando los resultados por escaños o asientos, pero usando como divisores los números impares.
* Diferentes tipos de votación: método que devolverá el resultado de las votaciones, asignando mayor valor de postprocesado a aquellas opciones con las posiciones más altas en votación. La votación de orden consistirá en ordenar las opciones sugeridas siguiendo un criterio determinado. En caso de que todas las opciones empataran por una cantidad de votos menor a la suma de todas las puntuaciones posibles devolverá un mensaje de error.
            
Estas funciones se encontrarán más detalladamente en el apartado de [Desarrollo](https://github.com/RioTinto-PostProcesado/decide/wiki/Desarrollo)

### Indicadores del proyecto

| Miembro del equipo | Horas | Commits | Loc | Test | Issues | Incremento |
| --- | --- | --- | --- | --- | --- | --- |
| José Manuel Escobar Ruesga | 63 | 33 | Loc | 6 | 6 | Ordenar las votaciones |
| Alejandro Gómez Caballero | 60 | 23 | Loc | 6 | 8 | Paridad de Resultados |
| Pablo Leal Díaz | 57 | 17 | Loc | 6 | 8 | Recuento Borda y D'hondt |
| Fernando López Morato | 59 | 13 | Loc | 6 | 9 | D'hondt y Ordenar las votaciones  |
| Antonio Javier Moreno González | 58 | 22 | Loc | 6 | 6 | No paridad en resultados |
| Guillermo Pavón Vargas | 62 | 27 | Loc | 6 | 6 | Sainte-Laguë |
| **TOTAL** | 359 | 135 | Loc | 36 | 43 | Incremento |

* **Loc:** habiendo realizado de media una 340 líneas de código cada integrante del equipo y habiendo trabajado todos por igual, se considera que se ha superado el mínimo establecido de 240 líneas por miembro.

