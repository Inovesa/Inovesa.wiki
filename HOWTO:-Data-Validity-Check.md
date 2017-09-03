A first measure to check the validity of your simulation results is to check whether the normalized charge density is still normalized (1). This can be seen in three places:
* In the **log output** "1-Q/Q_0=" should always be followed by approximately zero.
* As the **log file** contains the same content, of course, the above is also true here.
* In the **HDF5 file**, "/BunchPopulation/data" should contain numbers close to one.