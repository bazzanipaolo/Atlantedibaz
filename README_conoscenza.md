# Atlante 4D · Conoscenza

Trasforma le conversazioni con un'IA (per esempio ChatGPT) da striscia lineare a **mappa spaziale**:

- ogni scambio domanda-risposta e' un **nodo**;
- i **concetti** che tornano sono nodi piu' grandi che collegano gli scambi;
- il **tempo e' la quarta dimensione**: con la linea del tempo (o "Riavvolgi") vedi la conoscenza crescere;
  la vista "Tempo" ruota il piano XW e trasforma l'asse del tempo in un asse orizzontale;
- piu' conversazioni si fondono nello stesso spazio: i concetti condivisi fanno da ponte tra giorni e argomenti diversi.

Si possono salvare **stelle** e **note personali** sui nodi, cercare, isolare un nodo con i suoi vicini, esportare e importare la mappa.

## Privacy

Tutto avviene nel browser: le conversazioni non vengono inviate a nessun server. Restano salvate nel browser che usi
(archiviazione locale, non cifrata): usa "Svuota tutto" sui dispositivi condivisi. Non c'e' nessun contatore di visite.
Non e' affiliato a OpenAI. Usa solo le tue conversazioni e rispetta le condizioni d'uso di ChatGPT.

## Come portare una conversazione nell'Atlante

1. **Incolla il testo**: in ChatGPT (dal browser) seleziona tutta la chat, copia, poi Archivio -> "Da appunti" o "Incolla testo".
   Riconosce "Hai detto:" / "ChatGPT ha detto:" ("You said:" / "ChatGPT said:").
2. **Esportazione ufficiale**: ChatGPT -> Impostazioni -> Controlli dati -> Esporta dati; carica `conversations.json`
   e scegli quali conversazioni aggiungere.
3. **Segnalibro** (facoltativo): il pannello ingranaggio genera un segnalibro che invia all'Atlante la chat aperta in ChatGPT.
   Dipende dalla struttura della pagina di ChatGPT e potrebbe essere bloccato o smettere di funzionare: il metodo 1 e' quello affidabile.

## Istruzioni per ChatGPT

Incolla il testo di `istruzioni-chatgpt.txt` nelle Istruzioni personalizzate: ChatGPT aggiunge in fondo a ogni risposta una riga
`ATLANTE | tema: ... | concetti: ... | legami: a > b` che l'Atlante usa per costruire la mappa (e nasconde dal testo).
Senza la riga, i concetti sono ricavati dalle parole piu' caratteristiche (TF-IDF): funziona, ma e' piu' grezzo.

## Limiti onesti

- L'analisi locale non "capisce" il testo: conta parole. La qualita' dipende molto dalla riga ATLANTE.
- Oltre 180 scambi la mappa mostra un campione distribuito su tutto il periodo.
- L'archivio nel browser ha un limite di circa 5 MB.

## Pubblicare

E' un solo file HTML: caricalo su GitHub Pages (meglio in un repository a parte, come `index.html`).

## Licenza

Codice open source con licenza **MIT** (file `LICENSE`). Usa Three.js (MIT), caricata da unpkg.com.
