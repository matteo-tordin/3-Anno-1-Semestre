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

### Omp parallel

La direttiva basilare è `omp parallel`, che permette di parallelizzare un segmento di codice su un numero dato di threads:

![[Pasted image 20261201124159.png|415]]

Come notiamo dall'output, printf non è thread safe. 
La risorsa di I/O è condivisa senza locking ed entrambi i thread scrivono contemporaneamente.

Tra le possibili **clauses** assgnabili alla direttiva omp parallel troviamo

![[Pasted image 20261201124524.png|329]]

