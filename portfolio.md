---
name: Tic Tac Toe AI
tagline: Un bot che conosce tutte le partite possibili
description: Programma C++ che enumera l'intero albero del tris, lo salva su file e gioca consultandolo. Nessun machine learning, enumerazione completa con puntatori e identificativi stabili per il salvataggio.
highlight: Albero completo · C++ · salvataggio su file
stack:
  linguaggi: [C++]
types: [game, tool]
priority: 4
status: finished
start_date: 2021-09
end_date: 2021-12
---

Un tris che non sbaglia mai, perché conosce l'albero completo delle partite e lo consulta invece di imparare.

## Contesto

L'ho scritto per prendere confidenza con il C++ e con i puntatori, partendo da un gioco che si spiega in due righe: nove caselle, due giocatori, vince chi allinea tre simboli.

Il tris ha una proprietà che lo rende speciale: è **così piccolo che tutte le partite possibili stanno in memoria**. Un bot che non sbaglia mai, quindi, non deve imparare una strategia: deve conoscere l'intero albero delle partite, e consultarlo.

L'ho scritto senza guardare implementazioni esistenti, ed è per questo che è nato come costruzione esplicita dell'albero invece che come ricorsione classica.

## Il mio ruolo

Progetto personale, interamente mio: la struttura dati, l'enumerazione delle partite, la scelta della mossa e l'interfaccia a riga di comando.

## Come "impara"

L'addestramento non è machine learning, ed è la parte che mi interessa di più spiegare.

Il programma parte dalla scacchiera vuota e genera ricorsivamente **ogni stato raggiungibile**, fino alle vittorie e ai pareggi. Per ogni stato conta quante volte, da lì, vince chi ha il segno o chi ha il cerchio, quante volte perde e quante finisce in parità. Alla fine non c'è un modello da addestrare: c'è una tabella completa, e giocare significa cercare lo stato attuale e scegliere il figlio con il bilancio migliore.

## Cosa fa

- **Allena**: genera l'albero completo e calcola i contatori di ogni stato.
- **Salva e ricarica**: scrive l'albero su un file di testo, una riga per stato, e lo rilegge senza rigenerarlo.
- **Gioca**: partita giocatore contro giocatore oppure contro il bot, scegliendo chi comincia.
- **Sceglie la mossa**: dato lo stato attuale, prende il figlio con il miglior bilancio tra vittorie, sconfitte e pareggi.

## Architettura

Un'intestazione per il modello, `aiBoard`: ogni nodo ha la scacchiera, il puntatore al padre, il vettore dei figli, i contatori per entrambi i giocatori, il turno e la mossa giocata. Il costruttore della radice genera tutto l'albero in cascata.

Il salvataggio è una riga per nodo: scacchiera, identificativo del padre, identificativo del nodo, i contatori, la mossa e il turno. Il caricamento ricostruisce i nodi e li ricollega tramite quegli identificativi. Gioco e allenamento sono in file separati, e `main.cpp` è solo un menu: allena, gioca, esci.

## Scelte tecniche

- **Albero esplicito invece di ricorsione con memoizzazione**: ogni stato esiste come oggetto e si può salvare, contare e ricaricare. È la scelta che rende il programma ispezionabile, ed è anche il motivo per cui occupa molta memoria.
- **Identificativi nel file al posto dei puntatori**: un indirizzo di memoria non ha senso una volta chiuso il programma, quindi il salvataggio scrive identificativi stabili e il caricamento li usa per ricostruire i collegamenti.
- **Nessuna potatura**: il bot valuta tutte le partite. Nel tris è possibile; in un gioco più grande sarebbe la prima cosa da cambiare.
- **Interfaccia a riga di comando**: l'obiettivo era la struttura dati e i puntatori, non l'interfaccia.

## Stato e limiti

Progetto concluso: compila, funziona e ha fatto il suo lavoro.

I limiti, per come li vedo oggi: l'enumerazione senza deduplicazione ricrea lo stesso stato raggiunto in ordini diversi, e nel codice c'è un commento che spiega perché la versione con deduplicazione era troppo lenta; il menu dell'allenamento offre una modalità multithreading che è rimasta lì ma non è implementata; e non ci sono test, perché la verifica era giocare.
