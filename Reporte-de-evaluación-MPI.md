#### Para la evaluación, se solicitó encender un Led del nodo esclavo

1. Se realizó la conexión por medio de ssh desde a la raspberry 2 agregando la llave e ingresando la contraseña
![ssh](https://github.com/htapialaniamca/reporte-de-evaluacion-Luisl170/blob/master/Images/ssh.png)
![ssh2](https://github.com/htapialaniamca/reporte-de-evaluacion-Luisl170/blob/master/Images/ssh2.png)
![ssh3](https://github.com/htapialaniamca/reporte-de-evaluacion-Luisl170/blob/master/Images/ssh3.png)

1. Se accedió a la ruta ~/comades/python
![cd](https://github.com/htapialaniamca/reporte-de-evaluacion-Luisl170/blob/master/Images/cd.png)

1. Se creó el archivo **machinefile** definiendo el nodo maestro (rpi-lania2) y el nodo esclavo (rpi-lania4)
![nano](https://github.com/htapialaniamca/reporte-de-evaluacion-Luisl170/blob/master/Images/nano.png)
![machinefile](https://github.com/htapialaniamca/reporte-de-evaluacion-Luisl170/blob/master/Images/machinefile.png)

1. Se creó el archivo **ledequipo2-1.py** con la siguiente estructura para encender el led del nodo esclavo
![nano2](https://github.com/htapialaniamca/reporte-de-evaluacion-Luisl170/blob/master/Images/nano.png)
![ledequipo](https://github.com/htapialaniamca/reporte-de-evaluacion-Luisl170/blob/master/Images/ledequipo.png)

1. Se ejecutó el comando **scp** para generar una copia en el nodo esclavo
![scp](https://github.com/htapialaniamca/reporte-de-evaluacion-Luisl170/blob/master/Images/scp.png)

1. Se el comando **mpirun.openmpi** para ejecutar el script por medio de MPI
![mpi](https://github.com/htapialaniamca/reporte-de-evaluacion-Luisl170/blob/master/Images/mpi.png)