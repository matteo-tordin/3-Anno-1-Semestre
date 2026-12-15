[[lab 11 - Linux realtime tunings.pdf|Slide di riferimento]]

Il tuning del sistema operativo è necessario per ottenere prestazioni real time.

I requisiti di un sistema operativo real time sono
* Comportamento temporale deterministico
* Task preemption
* Task priority (Inheritance/Ceiling) per evitare inversione di priorità

## Da Linux a Linux RT

Esistono diverse strategie, principalmente
* **Dual kernel**, in cui il sistema operativo viene diviso in una parte real time (micro kernel) e una parte standard.
* **Single kernel**, in cui si applica una patch per fornire un migliore sistema di scheduling e migliorare la preemption di tutte le funzioni del kernel.

*Vedi RTAI e Xenomai nelle slide per esempi di approccio dual kernel.*

### Problemi dell'approccio dual kernel

L'approccio dual kernel usa API speciali, richiede tool e librerie specializzate.
Il microkernel necessita di essere portato su tutte le architetture hardware e tutte le versioni di Linux.
Lo scaling su grandi piattaforme non è ottimale.

### Single kernel

La soluzione più diffusa è la **patch PREEMPT_RT**.

Attualmente, la patch è inclusa nella mainline del kernel dalla versione 6.12 (del 2024, dopo 20 anni di sviluppo paralello).

La patch rende le operazioni del kernel preemptible implementando spinlock e rtmutex.
Viene implementata la priority inheritance per semafori e spinlock del kernel.
Gli interrupt handlers vengono resi preemptible.

E' possibile compilare il kernel con alcune variabili per impostare i livelli di preemption del kernel fino a renderlo real time.
*Vedi [[lab 11 - Linux realtime tunings.pdf#page=12|slide 12]].*

### Scheduler di Linux

### O(n) scheduler

Usato tra Linux 2.4 e 2.6.
Lo scheduler itera su tutti i task e sceglie il prossimo da eseguire tramite una funzione di scelta.

### O(1) scheduler

Usato tra Linux 2.6 e 2.6.22.
Lo scheduler tiene traccia dei task runnable in una coda. Nello specifico, per ogni livello di priorità esistono una coda per processi attivi e una per processi non attivi.
Lo scheduler si limita ad eseguire una dequeue dalla coda attiva.

### CFS 

In uso dalla versione 2.6.23 alla 6.5.
Si basa sul concetto di fairness nel senso che cerca di mantenere bilanciato il tempo di esecuzione.
I processi vengono mantenuti in un red-black tree ordinato per vruntime (tempo di esecuzione nel processore aggiustato per valore nice).
Quando necessario, lo scheduler sceglie il nodo più a sinistra dell'albero (nodo con vruntime minore).

![[Pasted image 20261215131021.png|366]]

### Policies di scheduling

Esistono due tipi di policy
* **normali**
* **real time**

Quella **normale** è **SCHED_OTHER**.
Tutti i thread hanno priorità 0, che viene poi gestita in maniera dinamica dal kernel tramite CFS.

Quelle **real time** comprendono **SCHED_FIFO**, che prevede di assegnare un livello di priorità tra -1 e 99.
Un proesso SCHED_FIFO ha priorità sempre maggiore di uno SCHED_OTHER, e può essere interrotto solamente da processi SCHED_FIFO di priorità maggiore.

Per evitare problemi di fairness per processi SCHED_FIFO della stessa priorità, è possibile usare **SCHED_RR**, che assegna quanti temporali di CPU al processo tramite Round Robin.


## Sched.h

Possiamo usare la libreria **sched.h** per **cambiare la policy di sheduling**.
Si usano le funzioni 

```
int sched_setscheduler(pid_t pid, int policy, 
	const struct sched_param *param); 

int sched_getscheduler(pid_t pid);
```

Possiamo **impostare la priorità del processo** tramite le funzioni

```
int getpriority(int which, id_t who); 

int setpriority(int which, id_t who, int prio);
```

In cui which può assumere i valori PRIO_PROCESS, PRIO_PGRP, PRIO_USER ad indicare se considerare il valore di who come un pid, un gruppo oppure un utente.

Possiamo **modificare il valore nice** di un processo tramite

```
int nice(int inc);
```

Il valore nice va da -20 a 19.

In generale, vale che $$PR=20+NI$$

Nel caso in cui la priorità fosse negativa, allora significa che il processo è real time.
Un processo non real time può avere al massimo priorità 0 (nice -20).

![[Pasted image 20261215132853.png|413]]

## Avviare un processo real time

Si usa il comando **chrt** per rendere un processo real time.
Tra le possibili opzioni troviamo 
* -o per SCHED_OTHER
* -f per SCHED_FIFO
* -r per SCHED_RR

*Vedi slide 22.*

## rt-test

Una suite di test per le funzioni real time di Linux.

*Vedi slide da 25 a 31.*

## Tuning del BIOS

MI SONO ROTTO IL CAZZO NON SO SE VERRA' MAI FINITO, VEDI SLIDE.