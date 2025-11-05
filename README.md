# simplewar

# SimpleWar – Manifesto Tecnico

##Referenze
recoil https://github.com/beyond-all-reason/RecoilEngine
https://github.com/beyond-all-reason/Beyond-All-Reason
https://github.com/ZeroK-RTS/Zero-K
https://github.com/springraaar/metal_factions
https://github.com/SpringMCLegacy/SpringMCLegacy/wiki
https://github.com/DarkBlueDiamond/VroomRTS
https://github.com/FLOZi/SpringABC
https://github.com/spring-archive/springtutorialgame.sdd

## 1. Obiettivo del Gioco
SimpleWar è un RTS modulare basato sul Recoil Engine. Il gioco punta a combinare:
- **Fazioni multiple** con unità specializzate.
- **Laboratori anfibi** per produzione flessibile.
- **Commander evolvibili** con albero evolutivo RPG-like.
- **Strategia profonda** e trade-off tattici e economici.
- **Sorpresa strategica**: le prime unità sono identiche, la specializzazione avviene solo con l’evoluzione.

L’obiettivo principale è creare un gioco **bilanciato, modulare e rigiocabile**, con possibilità di espansione futura senza modifiche sostanziali al core engine.

---

## 2. Struttura Fazioni e Unità

### 2.1 Unità di Base Comuni
- Tutte le fazioni iniziano con:
  - **Base economica**: pannelli solari, turbine eoliche, magazzino energia.
  - **Difese primarie**: torrette terra e aria.
  - **Unità mobili iniziali**: 4–5 unità di base comuni.
  - **Prima fabbrica**: permette la costruzione delle prime unità mobili.
- Questa scelta garantisce **sorpresa tattica** e uniformità iniziale.

### 2.2 Specializzazione Fazionale
- Dopo le unità di base, le fazioni si distinguono per **abilità uniche**.
- Esempi:
  - **Fazione 0**: nessuna caratteristica speciale.
  - **Fazione 1**: stealth e invisibilità.
  - **Fazione 2**: armi congelanti, respingenti e scudi energetici.
  - **Fazione 3**: unità autocuranti e autoriproducenti.
  - **Fazione 4**: capacità di resurrectare unità morte o catturare unità avversarie.

### 2.3 Numero di Unitá
- Circa 50 unità specializzate per fazione.
- Molte fazioni, ma poche unità per aumentarne la rigiocabilità.
- Contrasto con giochi come BAR o Zero-K dove poche fazioni hanno molte unità.

---

## 3. Laboratori

### 3.1 Caratteristiche del Laboratorio
- Punto cruciale di produzione e evoluzione.
- Costi iniziali: 100 metallo e 200 energia.
- Produce unità anfibie: terra, acqua o misto.
- Unitá base disponibili inizialmente:
  1. Costruttore anfibio / hovercraft.
  2. Aereo da combattimento aria-aria.
  3. Veicolo terrestre.
  4. Nave.

### 3.2 Evoluzioni
- **Evoluzione economica**: aumenta buildpower.
- **Evoluzione tattica**: sblocca unità specializzate e abilità fazionali.
- Possibilità di scelta tra **1 laboratorio veloce o 2 lenti**, senza vantaggio intrinseco.
- Evoluzione economica lineare: es. 100M + 200E → raddoppia la produzione.

### 3.3 Gestione anfibia
- Laboratorio deve funzionare in:
  - Terra.
  - Acqua.
  - Zona mista.
- Script complesso necessario per spawn unità senza collisioni o errori.

---

## 4. Commander

### 4.1 Albero Evolutivo
- Evoluzione verticale: più HP, armi più pesanti.
- Evoluzione orizzontale: movimento (ali, gambe all-terrain, hovercraft).
- Trade-off: scelta esclusiva tra opzioni incompatibili.
- Evoluzioni condizionate dalla fazione scelta:
  - Stealth → evoluzioni invisibilità.
  - Area control / resurrect → non disponibili per stealth.

### 4.2 Strategie e Scelte
- Alcune evoluzioni possono convivere:
  - Più buildpower + più HP.
- Alcune sono esclusive:
  - Ali → niente gambe all-terrain.
  - Velocità alta → meno HP.
- Scelte costano tempo e risorse, creando **decisioni strategiche significative**.

---

## 5. Dinamiche di Gioco

### 5.1 Early Game
- Tutti iniziano con unità comuni.
- Espansione economica e costruzione difese.
- Scouting iniziale per capire posizione nemica.

### 5.2 Mid Game
- Inizio delle evoluzioni: laboratori e commander.
- Divergenza fazionale chiara.
- Scelta tra **produzione di massa o unità specializzate**.

### 5.3 Late Game
- Fazioni completamente specializzate.
- Pieno utilizzo delle abilità fazionali.
- Strategia basata su combinazione laboratorio-unità-commander.

### 5.4 Effetto Sorpresa
- Le prime unità comuni nascondono le intenzioni del giocatore.
- Solo evolvendo si rivela la strategia.
- Incrementa profondità strategica e rigiocabilità.

---

## 6. Bilanciamento e Scalabilità

### 6.1 Trade-off
- 1 laboratorio livello 2 ≈ 2 laboratori livello 1.
- Scelta strategica tra quantità e velocità.
- Evoluzioni commander influenzano tattica globale.

### 6.2 Evoluzioni Fazionali
- Evoluzioni economiche lineari.
- Evoluzioni tattiche variabili per costo e potenza.
- Compatibilità condizionata dalla fazione scelta.

### 6.3 Scalabilità
- Nuove fazioni e unità aggiungibili senza modifiche al core.
- Tag `factionType` filtra abilità e unità.
- Sistema modulare facilita modding.

---

## 7. Produzione e Buildpower

- Buildpower determina velocità e quantità produzione.
- Evoluzione economica: incrementa lineare buildpower.
- Evoluzione tattica: sblocca unità avanzate, non aumenta buildpower.
- Bilanciamento per evitare vantaggi ingiusti.

---

## 8. Strategia Fazionale

- Fazioni non cumulative: scelta di una esclude le altre.
- Commander evolvibile solo con evoluzioni compatibili alla fazione.
- Scelte strategiche tra stealth, area control, resurrect, etc.
- La combinazione di laboratorio, commander e unità specializzate crea profondità tattica.

---

## 9. Dinamiche Tattiche

### 9.1 Early Game
- Uniformità iniziale per effetto sorpresa.
- Obiettivi: espansione economica e prime difese.

### 9.2 Mid Game
- Evoluzioni di laboratorio e commander.
- Divergenza fazionale.
- Produzione di massa vs unità specializzate.

### 9.3 Late Game
- Uso avanzato delle abilità fazionali.
- Strategia basata su combinazione completa laboratorio-unità-commander.

### 9.4 Effetto Surprise
- Inizio uniforme nasconde strategie.
- Evoluzioni rivelano intenzioni.

---

## 10. Bilanciamento e Scalabilità

### 10.1 Numero di unità e fazioni
- Circa 50 unità per fazione.
- Molte fazioni disponibili.
- Trade-off quantità vs specializzazione.

### 10.2 Bilanciamento della produzione
- 1 laboratorio veloce ≈ 2 lenti.
- Scelta tattica senza vantaggio intrinseco.

### 10.3 Evoluzioni del commander
- Albero RPG-like con trade-off strategici.
- Evoluzioni condizionate dalla fazione scelta.

### 10.4 Scalabilità del gioco
- Nuove fazioni aggiungibili senza riscrivere codice.
- Economia e produzione modulabili.

---

## 11. Implementazione Tecnica

### 11.1 Laboratorio Anfibio
- Funziona su terra, acqua, misto.
- Costruzione senza collisioni.
- Evoluzioni economiche e tattiche filtrate per fazione.

### 11.2 Script Lua e Modularità
- File principali:
  - `UnitDefs/`, `UnitMorph/`, `LuaRules/`.
- Moduli separati per base, fazioni e commander.
- Facilità di aggiunta nuove fazioni e unità.

### 11.3 Bilanciamento tecnico
- Buildpower lineare per evoluzioni economiche.
- Evoluzioni tattiche condizionate e variabili per costo.
- Testing automatico per compatibilità evoluzioni.

### 11.4 Interazioni tra laboratori e commander
- Laboratorio produce unità avanzate in base a evoluzioni tattiche.
- Evoluzioni del commander condizionate dalla fazione.
- Scelte strategiche influenzano economia e battaglie.

### 11.5 Script modulari
- Moduli separati per unità, evoluzioni e comportamenti.
- Possibilità di caricare dinamicamente in base alla fazione.
- Facilita espansioni e modding.

### 11.6 Bilanciamento tecnico avanzato
- Sistema lineare buildpower.
- Evoluzioni tattiche diverse per ogni fazione.
- Test per evitare combinazioni sbilanciate.

### 11.7 Scalabilità del codice
- Aggiunta di nuove fazioni e unità senza riscrivere logica core.
- Tag `factionType` applicato a laboratori, unità e commander.
- Supporto completo per modding community.

---

## 12. Appendice

### 12.1 Glossario
- **Buildpower**, **Fazione**, **Laboratorio**, **Commander**, **Evoluzione tattica**, **Evoluzione economica**, **Unità anfibia**, **Trade-off strategico**.

### 12.2 Note di sviluppo
- Priorità iniziale: laboratorio anfibio, unità comuni.
- Successivamente: fazioni, evoluzioni commander, bilanciamento.
- Test continui per rigiocabilità e trade-off.

### 12.3 Considerazioni estetiche
- Differenziazione visiva chiara per fazioni.
- Feedback visivi e sonori coerenti con abilità.
- Coerenza tra design, gameplay e narrativa visiva.
