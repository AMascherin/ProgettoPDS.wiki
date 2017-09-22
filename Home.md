PROGETTO MALNATI 2016/2017

COSA DEVE FARE IL SERVER:

- Acquisire l'indirizzo multicast
- Occuparsi della ricezione dei file (L'interfaccia grafica comunica direttamente con il server)
- Creare un client per l'invio dei dati
- Deve esserci una gestione della configurazione dell'utente (flag private/public, nomeutente, immagine, percorso di salvataggio dei dati). Quando viene cambiato il flag un evento risveglia il thread che invia messaggi UDP ogni tot.
- Gestione del database degli utenti connessi in rete. Il database conterrà (timestamp, nomeutente, immagine, indirizzo IP)


COSA DEVE FARE IL CLIENT: 

- Inviare i dati (per ogni coppia sender/receiver si ha un thread diverso)
- Visualizzare la barra di avanzamento e una stima del tempo residuo 



ALTRE ANNOTAZIONI:

- Serve un UDP listener che ascolta in rete su un indirizzo apposito
- Per risolvere il problema di più file con lo stesso nome si crea un'unica cartella abilitata FTP e al suo interno una cartella per ogni utente
- Useremo la classe WebClient (incapsula FTP)
- Per salvare la configurazione dell'utente su disco usiamo System.IO.StreamWrite.
- Tramite UDP si mandano file JSON con la configurazione dell'utente
- Useremo SQL Server Express