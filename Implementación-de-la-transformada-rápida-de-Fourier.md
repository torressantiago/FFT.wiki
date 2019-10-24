# Objetivo
El objetivo de este proyecto es implementar la transformada de Fourier discreta en el DSP LCDK 6748 de Texas Instruments. Este proyecto implementa el algoritmo base 2 de diezmado en tiempo. El sistema cumple con los siguientes objetivos:
1. Se debe realizar la adquisición de las muestras requeridas por el puerto de audio de la tarjeta de desarrollo del DSP 6748 y ajustarlas al formato correspondiente.
2. La adquisición de las muestras y el cálculo de la transformada se debe realizar cada vez que se oprima el pulsador disponible para el usuario de la tarjeta.
3. Se deben adquirir N muestras por canal, la transformación solo se debe realizar por uno de los canales, no se realiza ninguna transmisión por el puerto de audio.
4. El número de muestras a implementar es N = 1024,2048 y 4096.  Este número puede ser seleccionable desde los interruptores externos – si se usan los interruptores fijar el valor antes de tomar una nueva muestra. (Observación: Inicialmente el sistema debe funcionar con 1024, si este funciona sin problemas se exploran los tamaños de 2048 y 4096).
5. Se debe crear el algoritmo asignado para el cálculo de la FFT. (diezmado en tiempo o en frecuencia)
6. Los puntos correspondientes a la magnitud y/o la fase de la FFT deben ser enviados por el puerto serial de la tarjeta de desarrollo al computador. Se debe poder seleccionar si se requiere el envío de la fase, de la magnitud o de ambos.
7. Los datos transmitidos al computador deben almacenar y graficar, para poder verificar que corresponde con la transformada de Fourier esperada.
8. Adicionalmente se debe medir los siguientes tiempos de ejecución:

     a. El tiempo requerido por el sistema para realizar la adquisición de las N muestras.

     b. El tiempo de ejecución necesario para el cálculo de la FFT.

     c. El tiempo empleado para el envío de la magnitud.

     d. El tiempo empleado para el envío de la fase.

     e. El tiempo empleado para el envío de la magnitud y la fase.

# Protocolo de pruebas del sistema
Para comprobar los tiempos de demora de los procesos, conociendo la ausencia de temporizadores en el DSP, se optó por medir un pin del GPIO y cambiar su estado entre operaciones. Este cambio de estado se midió con la ayuda de un osciloscopio para determinar la diferencia de tiempo entre el flanco de subida y el flanco de bajada de la señal resultante.

Respecto de la obtención y comparación de datos de las operaciones, se utilizó Realterm como aplicación de recepción serial. Realterm permite exportar a un archivo separado por comas los valores que reciba en formato ASCII. Al transformar los datos utilizando la función sprintf de stdio.h, este paso era sencillo de lograr.

# Resultados de las pruebas analizadas
|                                            	| DSP       	| MATLAB     	|
|--------------------------------------------	|-----------	|------------	|
|  Tiempo de adquisición de muestras         	| 0.00238 s 	| N.A.       	|
| Tiempo para el cálculo de la FFT           	| 1.050 s   	| 0.073751 s 	|
| Tiempo para el envío de la magnitud        	| 1.620 s   	| N.A.       	|
| Tiempo para el envío de la fase            	| 1.340 s   	| N.A.       	|
| Tiempo para el envío de la fase y magnitud 	| 2.96 s    	| N.A.       	|

En la tabla anterior se observa los tiempos resultantes de la prueba descrita en la sección anterior. Se observa la limitación de tiempo que otorga el DSP, donde inclusive en MATLAB es más rápido el mismo algoritmo que luego fue implementado en c para el DSP.

![FFT comparison](https://i.imgur.com/PybIHy9.jpg)

Respecto de la imagen es donde brilla el real poder del DSP, es acá donde se observa que a sacrificio de tiempo de cómputo, se logran resultados muy precisos que permiten una precisión en los datos de doble precisión para toda muestra de la transformada.

# Conclusiones
Si bien el algoritmo de diezmado en tiempo implementado en el DSP se demora más que a través de MATLAB, se repite que al tener un dato de precisión doble como resultado es algo bueno. Si bien, MATLAB también tiene esa ventaja, computar la transformada rápida de Fourier en un sistema embebido cuyo footprint es mucho menor al de un computador, es una ventaja computacional grande para sistemas que la requieren.