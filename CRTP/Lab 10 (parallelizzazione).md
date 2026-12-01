[[lab10 - OpenMP.pdf|Slide di riferimento]]

## OpenMP

Open Multi-Processing.
Si tratta di una API che supporta la programmazione multiprocessore, con memoria condivisa e multi piattaforma in C, C++ e Fortran.

La libreria è pensata principalmente per l'**esecuzione parallela di task indipendenti**.

Nella sintassi C e C++, la libreria OpenMP usa \#pragma.
Dunque, si tratta di una libreria da aggiungere alla compilazione.

```
$ gcc -fopenmp hello.c -o hello 
```

L'uso della libreria all'interno del codice è del tipo

```
#pragma omp <directive-name> [<clause>, <clause>, ...]
```

In cui **omp** è necessario a identificare l'infrastruttura di OpenMP.