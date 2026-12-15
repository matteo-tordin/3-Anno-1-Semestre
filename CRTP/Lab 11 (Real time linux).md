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