### Introduzione
TCP sta per Transmission Control Protocol e fornisce un servizio byte-stream,cioè indica che i dati da e per i livelli superiori vengono presentati e ricevuti come un unico flusso di byte, e non come pacchetti.
### spiegazione 
Quando noi avviamo il client (con gia il server attivo se no non funzionerebbe) "ClientTesto.java" che ci servirebbe a connetterci ad un Server usando i socket ed inviare il testo ricevuto dalla linea di comando. Si utilizza un thread per ricevere i messaggi provenienti dal Server. 
eventi che esegue il ClientTesto.java: 
     * prende l'indirizzo IP del server; * crea il socket;
     * visualizza istruzioni
     * connessione al socket per ricevere i dati dal Server (viene eseguito contemporaneamente agli altri sockets)
     * connessione al socket per inviare i dati al server
     * connessione allo StdIn per inserire il testo dalla linea di comando
     * scrittura del messaggio da spedire nel socket
     * e in fine la chiusura del tutto.
### classe runnable "Listener.java"
Il client può solo inviare messaggi, per questo bisogna creare una seconda classe che riceva i messaggi.
Il funzionamento è molto simile:
     * connesione al socket per ricevere i dati sal server
     * si mette a video il testo ricevuto

### Il server e cosa fa in dettaglio
E' un ServerTCP MultiThreaded che attende le richieste di connessioni da diversi Client e li gestisce in modo contemporaneo generando un socket "worker" per ogni connessione, cioè detto in modo semplice puo' gestire piu' di due client alla volta. Il progetto esegue in modo sequenziale queste azioni:
    * metto il server in ascolto alla porta desiderata;
    * si crea un ciclo per creareun Socket Worker 
    * il worker sarebbe accetta la connessione del client, 
    * si crea un Worker per avere il collegamento attivo, 
    * si genera un thread per tenere il Worker attivo,
    * si esegue il tutto.
    * Si crea una piccola classe per la gestione di tutti i Worker
    * con l'arrayList vengono continuamente aggiunti e rimossi i Worker, dipende da quanti client si sono connessi.
    * si crea un piccolo thread "syncronized" per evitare i conflitti tra i vari Worker
 "SocketWorker.java"
    * si crea un metodo per ricevere il messaggio appena ricevuto da un client;
    * si crea un thread per la gestione dei messaggi in input ed in output
    * e in fine con il thread operativo si aspetta l'arrivo dei messaggi dai client presi dalla variabile messaggio


