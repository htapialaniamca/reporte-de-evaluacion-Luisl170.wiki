#### Para la evaluación, se solicitó encender un Led del nodo esclavo

1. Se realizó la conexión por medio de ssh desde a la raspberry 2 agregando la llave e ingresando la contraseña

1. Se accedió a la ruta ~/comades/python

1. Se creó el archivo **machinefile** definiendo el nodo maestro (rpi-lania2) y el nodo esclavo (rpi-lania4)

1. Se creó el archivo **ledequipo2-1.py** con la siguiente estructura para encender el led del nodo esclavo

1. Se ejecutó el comando **scp** para generar una copia en el nodo esclavo

1. Se el comando **mpirun.openmpi** para ejecutar el script por medio de MPI