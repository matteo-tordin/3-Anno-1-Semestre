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

### omp parallel

La direttiva basilare è `omp parallel`, che permette di parallelizzare un segmento di codice su un numero dato di threads:

![[Pasted image 20261201124159.png|415]]

Come notiamo dall'output, printf non è thread safe. 
La risorsa di I/O è condivisa senza locking ed entrambi i thread scrivono contemporaneamente.

Tra le possibili **clauses** assgnabili alla direttiva omp parallel troviamo

![[Pasted image 20261201124524.png|329]]

### omp parallel for

E' possibile usare la direttiva `omp parallel for` per parallelizzare un ciclo.
Nella definizione di un ciclo for parallelizzato è possibile aggiungere una **condizione** per la parallelizzazione.
E' anche possibile specificare se le variabili sono
* **private**: i riferimenti sono agli oggetti locali. I valori sono indefiniti all'ingresso e all'uscita del blocco parallelizzato.
* **shared**: i dati sono accessibili a tutti i thread nello stesso spazio di indirizzi. Devono essere protette in scrittura se c'è il rischio che vengano accedute da più thread contemporaneamente.

![[Pasted image 20261201125351.png|410]]

Abbiamo detto che le **variabili private** sono **indefinite in ingresso e in uscita** dalla regione parallelizzata.
Possiamo usare alcune clauses per gestire la cosa:
* **firstprivate**: le variabili specificate in questa lista sono inizializzate al valore dell'oggetto prima di entrare nella sezione parallelizzata. Sono quindi **definite in entrata**.
* **lastprivate**: le variabili specificate vengono aggiornate dal thread che esegue l'ultimo blocco (e quindi l'ultima iterazione). Sono quindi **definite in uscita**.

### nowait

Possiamo usare la clausola **nowait** per specificare di **non attendere tutti i thread prima di proseguire**.
Appena è disponibile un thread per eseguire il codice successivo, si procede.

Il comportamento di default è invece l'attesa.

### barrier

Al contrario della clausola nowait, la clausola **barrier** impone l'**attesa di tutti i thread**.

### critical e atomic

Le clausole critical e atomic permettono di **definire azioni atomiche** in modo da evitare eventuali race condition.
* critical protegge un blocco di codice.
* atomic protegge una sola operazione.

### schedule

Tramite la clausola **schedule** è possibile selezionare una **strategia di scheduling** e di **dimensionamento** dei vari task.
* **static \[, chunk]** permette di dividere le iterazioni in blocchi di dimensione chunk, oppure N/P nel caso di omissione di chunk, dove N è il numero di iterazioni e P il numero di thread. L'esecuzione avviene in stile Round-Robin.
* **dynamic \[, chunk]** permette di dividere il lavoro in porzioni di dimensioni chunk, oppure 1 nel caso di omissione di chunk. Quando un thread termina, inizia nella prossima sezione disponibile.
* **guided \[, chunk]** permette di seguire il comportamento dynamic con porzioni di lavoro di dimensione che decresce esponenzialmente verso chunk.
* **runtime** permette di definire a runtime il tipo di scheduling.

![[Pasted image 20261201132010.png|438]]

ATTENZIONE: l'uso di dynamic può portare ad un overhead eccessivo per i context switch molto frequenti.

Riassumendo:
* Per **iterazioni di durata costante** (o quasi) è conveniente usare **static**, in modo da ridurre l'overhead.
* Per **iterazioni di durata variabile** è conveniente usare **dynamic**, in modo da distribuire meglio il carico tra i thread.
* Usare **chunk** o lo scheduling **guided** permette di avere un trade-off tra le due soluzioni.

### sections

La direttiva **sections** permette di **definire blocchi di codice** che possono essere eseguiti in parallelo.
Ogni sezione è dichiarata da una direttiva **section**.

![[Pasted image 20261201133317.png|430]]

Quando l'esecuzione raggiunge la direttiva sections, assegna ad ogni processore disponibile una sezione da eseguire.

### task

La creazione di **task** permette di definire alcune attività da svolgere parallelamente.
Nel momento in cui l'esecuzione raggiunge un task, esso viene messo in coda per l'esecuzione e verrà eseguito non appena si libererà un processore.

### team

Il costrutto **teams** è usato per **definire una serie di team**, in cui il **thread iniziale di ogni team esegue la sezione di codice** specificata.


### Uso di task per unstructured parallelism

La definizione esplicita dei task è utile per casi in cui la **quantità di lavoro non è nota a priori**.
Ad esempio:
* **Cicli while**: Ogni iterazione può generare un task, in modo che ogni iterazione venga gestita parallelamente dai processori.
* **Funzioni ricorsive**: Ogni chiamata ricorsiva viene creata come task e parallelizzata.

ATTENZIONE: il comportamento di default dei task è essere **tied**. Questo significa che vengono tutti eseguiti dallo stesso thread.
Definire un task come **untied** gli permette di essere gestitito da un qualsiasi thread del team.

![[Pasted image 20261201135038.png|431]]

### Priorità dei task

E' possibile assegnare ai task un valore di priorità.
La coda dei task pronti per l'esecuzione viene creata tenendo conto del valore di priorità.

### Sincronizzazione dei task

Possiamo usare:
* **taskwait** per eseguire una **shallow synchronization**. Si attendono solo i task figli generati all'interno del task, ma non eventuali task ricorsive.
* **taskgroup** per forzare l'attesa di un blocco di task (**deep synchronization**), qualsiasi cosa succeda al suo interno.

![[Pasted image 20261201135825.png|527]]

![[Pasted image 20261201135840.png|536]]
