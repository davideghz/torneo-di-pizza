# 🍕 I 4 ristoranti — la miglior pizza di Milano e provincia

Web app statica (un solo `index.html`, nessun database) per il torneo di pizza tra 4 squadre.

- Ogni squadra, dopo ogni cena, inserisce la pizzeria assaggiata nella propria classifica per ogni dimensione (Bontà, Presentazione, Innovazione, Servizio) e la riordina trascinando.
- I dati restano nel browser (localStorage), con backup/ripristino in JSON.
- A fine torneo ogni squadra consegna un codice; chi presenta raccoglie i 4 codici e rivela i risultati.

**Punteggio:** 1° = 3 punti, 2° = 2, 3° = 1. Spareggi: più primi posti → scontri diretti → punti in Bontà.

Per provarla in locale: `python3 -m http.server` e apri http://localhost:8000.
