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