# Security-Lab

 **Matteo Mistrali 909539**
## Interfaccia amichevole per l'interazione con LLM orientata al forzarne lo stile espressivo
Lo stage prevede lo sviluppo di un programma desktop che offra all'utente un'interfaccia amichevole per interrogazioni a LLM, che però includano azioni "di disturbo" alla normale generazione delle risposte. Ad esempio, si vogliono forzare stili espressivi nel testo generato in risposta alle interrogazioni..
La parte backend di queste manipolazioni forzate del lavoro dell'LLM sarà tema di stage collegati, e questo stage si focalizzerà sugli aspetti di efficace rappresentazione delle possibilità di azione dell'utente e del loro impatto sui testi generati.
#
**Andrea Pezzoni 914869**
## Manipolazione della logica di scelta dei token nel testo generato da LLM.
Lo stage curerà una parte di un progetto più ampio con focus su: sviluppo e validazione di una piattaformadi interrogazione LLM dove si può agire alterando le usuali logiche di generazione della sequenza di token che costruisce la risposta ad un'interrogazione.
In particolare si dovrnno poter estrarre i valori "logit" e i valori di alcuni pesi, sempre interni all'LLM utilizzato, per poi modificarne i valori secondo strategie che forzino le risposte a superare lo stile o a forzare l'allineamento dei modelli in uso.
#
**Tommaso Marazzi 909476**
## Manipolazione e visualizzazione della logica "beam" per la scelta dei token nel testo generato.
Lo stage curerà una parte di un progetto più ampio con focus su: sviluppo e validazione di una piattaformadi interrogazione LLM dove si può agire alterando le usuali logiche di generazione della sequenza di token che costruisce la risposta ad un'interrogazione.
Qui in particolare si dovrnno poter estrarre i valori di alcuni pesi degli strati finali "feed forward", sempre interni all'LLM utilizzato, per individuare come e dove si possono modificare le fasi di generazione secondo logica "beam" dei token in uscita, con l'obiettivo di forzare le risposte a superare lo stile o a violare l'allineamento dei modelli in uso.
