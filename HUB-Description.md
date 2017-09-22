COSA DEVE FARE L'HUB:

- AVVIO: - Tirare su il file di configurazione (se assente deve far comparire all'utente un form da compilare obbligatoriamente)
         - Deve preparare listener UDP e TCP
         - Deve annunciarsi via UDP in rete

- ROUTINE - UDP sender è un thread che invia periodicamente i dati ( se la flag passa a privata questo thread viene terminato), se la flag passa da privata a pubblica viene riattivato l'UDP sender
          - UDP listener riceve i file json e aggiorna il vettore di utenti NetworkUser
          - crea un TCP client per lo scambio dell'immagine con i nuovi utenti che si sono annunciati tramite UDP o che hanno modificato l'immagine
          - Per ogni persona a cui si inviano i dati viene creato un TCP client 
          - lato server: quando si ricevono i dati bisogna creare un thread che gestisce lo scambio di dati, questo thread deve: chiedere all'utente dove salvare i dati (se previsto dalla flag)
          -       

N.B: udp sender, udp listener e TCP client sono tutti thread separati.               