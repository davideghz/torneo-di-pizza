# 🍕 I 4 ristoranti — la miglior pizza di Milano e provincia

Web app statica (un solo `index.html`, nessun database) per il torneo di pizza tra 4 squadre.

👉 **https://torneo-di-pizza.vercel.app**

<p align="center">
  <img src="docs/screenshots.png" alt="L'app su mobile: la classifica di una squadra, la pagina Consegna con il QR, la rivelazione del vincitore e la classifica finale con podio (nomi oscurati)" width="880">
</p>

- Ogni squadra, dopo ogni cena, inserisce la pizzeria assaggiata nella propria classifica per ogni criterio (Bontà, Presentazione, Innovazione, Servizio) e la riordina trascinando.
- I dati restano nel browser (localStorage), con backup/ripristino in JSON.
- A fine torneo ogni squadra consegna la sua classifica: chi presenta inquadra con la fotocamera il QR nella pagina **Consegna** di ogni telefono (oppure incolla il codice di 5 caratteri, che non lascia leggere la classifica), poi rivela i risultati.

**Punteggio:** 1° = 3 punti, 2° = 2, 3° = 1. Spareggi: più primi posti → scontri diretti → punti in Bontà.

## 📲 Installare l'app sul telefono

L'app è una PWA: si installa dal browser, senza passare dagli store, e compare sulla schermata Home con la sua icona. Si apre a schermo intero e funziona anche senza connessione.

### iPhone / iPad
1. Aprite il link con **Safari** (da Chrome o da altre app l'opzione potrebbe non esserci).
2. Toccate **Condividi** ⬆︎ nella barra in basso.
3. Scorrete e scegliete **«Aggiungi alla schermata Home»**, poi **Aggiungi**.

### Android
1. Aprite il link con **Chrome**.
2. Nella prima schermata («Chi siete?») toccate **«Installa l'app sul telefono»**, oppure dal menu ⋮ scegliete **«Installa app»** (o «Aggiungi a schermata Home»).
3. Confermate con **Installa**.

### Da sapere
- Le classifiche sono salvate **solo su quel telefono**. Su iPhone, inoltre, l'app installata **non vede i dati inseriti in Safari** (e viceversa): installatela **prima** di iniziare a compilare la classifica, oppure usate *Backup → Scarica backup* in Safari e poi *Carica backup* nell'app installata. Su Android con Chrome i dati sono condivisi.
- Gli aggiornamenti arrivano da soli: basta aprire l'app con la connessione attiva.

## Sviluppo

QR di test per provare lo scanner e la classifica finale: https://torneo-di-pizza.vercel.app/test-qr.html

Per provarla in locale: `python3 -m http.server` e aprite http://localhost:8000.

Librerie incluse in `vendor/`: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT) per creare i QR e [jsQR](https://github.com/cozmo/jsQR) (Apache 2.0) per leggerli dalla fotocamera.

Ogni push su `main` viene pubblicato automaticamente su Vercel.
