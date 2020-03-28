### Introduzione
TCP sta per Transmission Control Protocol e fornisce un servizio byte-stream,cioè indica che i dati da e per i livelli superiori vengono presentati e ricevuti come un unico flusso di byte, e non come pacchetti.
### spiegazione 
Quando noi avviamo il client (con gia il server attivo se no non funzionerebbe) "ClientTesto.java" che ci servirebbe a connetterci ad un Server usando i socket ed inviare il testo ricevuto dalla linea di comando. Si utilizza un thread per ricevere i messaggi provenienti dal Server. 
eventi che esegue il ClientTesto.java:
    ### *  
prende l'indirizzo IP del server;
    ### * 
crea il socket;
    ### * 
visualizza istruzioni
    ### * 
connessione al socket per ricevere i dati dal Server (viene eseguito contemporaneamente agli altri sockets)
    ### * 
connessione al socket per inviare i dati al server
    ### * 
connessione allo StdIn per inserire il testo dalla linea di comando
    ### * 
scrittura del messaggio da spedire nel socket
    ### * 
e in fine la chiusura del tutto.
### classe runnable "Listener.java"
Il client può solo inviare messaggi, per questo bisogna creare una seconda classe che riceva i messaggi.
Il funzionamento è molto simile:
    ### * 
connesione al socket per ricevere i dati sal server
    ### * 
si mette a video il testo ricevuto

