# 🍕 I 4 ristoranti — la miglior pizza di Milano e provincia

Web app statica (un solo `index.html`, nessun database) per il torneo di pizza tra 4 squadre.

👉 **https://torneo-di-pizza.vercel.app**

<p align="center">
  <img src="screenshot.png" alt="L'app su mobile: a sinistra la classifica di una squadra, a destra la rivelazione del vincitore" width="560">
</p>

- Ogni squadra, dopo ogni cena, inserisce la pizzeria assaggiata nella propria classifica per ogni dimensione (Bontà, Presentazione, Innovazione, Servizio) e la riordina trascinando.
- I dati restano nel browser (localStorage), con backup/ripristino in JSON.
- A fine torneo ogni squadra consegna un codice; chi presenta raccoglie i 4 codici e rivela i risultati.

**Punteggio:** 1° = 3 punti, 2° = 2, 3° = 1. Spareggi: più primi posti → scontri diretti → punti in Bontà.

## 📲 Installare l'app sul telefono

L'app è una PWA: si installa dal browser, senza passare dagli store, e compare sulla schermata Home con la sua icona. Si apre a schermo intero e funziona anche senza connessione.

Per aprire il link al volo, toccate **▦ QR** in alto a destra in un telefono dove l'app è già aperta e inquadrate il codice con la fotocamera.

### iPhone / iPad
1. Aprite il link con **Safari** (da Chrome o da altre app l'opzione potrebbe non esserci).
2. Toccate **Condividi** ⬆︎ nella barra in basso.
3. Scorrete e scegliete **«Aggiungi alla schermata Home»**, poi **Aggiungi**.

### Android
1. Aprite il link con **Chrome**.
2. Toccate **▦ QR** → **«📲 Installa l'app sul telefono»**, oppure dal menu ⋮ scegliete **«Installa app»** (o «Aggiungi a schermata Home»).
3. Confermate con **Installa**.

### Da sapere
- Le classifiche sono salvate **solo su quel telefono**. Su iPhone, inoltre, l'app installata **non vede i dati inseriti in Safari** (e viceversa): installatela **prima** di iniziare a compilare la classifica, oppure usate *Backup → Scarica backup* in Safari e poi *Carica backup* nell'app installata. Su Android con Chrome i dati sono condivisi.
- Gli aggiornamenti arrivano da soli: basta aprire l'app con la connessione attiva.

## Sviluppo

Per provarla in locale: `python3 -m http.server` e aprite http://localhost:8000.

Ogni push su `main` viene pubblicato automaticamente su Vercel.
