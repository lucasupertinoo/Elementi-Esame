# Procedimento d'esame (2 ore)

Tempi indicativi: **15'** lettura + DB · **60'** punto 1 · **35'** punto 2 · **10'** errori finali.

## 1. Leggere e lanciare (≈ 10')
- Leggi tutto il README, poi concentrati sul punto 1 e prendi appunti.
- Sistema `database/connector.cnf` (nome del DB, password) e **lancia subito `main.py`**: l'app parte? Il DB si connette?
- Guarda la view: quali handler chiama (`on_click`, `on_select` dei dropdown, `on_change`)? **Quei nomi vanno tenuti** nel controller. Cosa manca nella view?
- Rispondi alle domande del `Catalogo richieste esame.md` → sezione 6.

## 2. Dati e classi (≈ 10')
- Dal README: cosa sono i **vertici**? cosa devo **stampare**? quali tabelle servono?
- Schema del DB + client SQL: **prova le query a mano** (nomi delle colonne, join, NULL, maiuscole/minuscole, numeri che tornano con gli esempi del README).
- Classi: una dataclass piatta per ogni entità che diventa nodo o che stampi (`model/nodo.py`: `__eq__`, `__hash__` sull'id e `__str__`). Numeri e aggregati → `dict` nel model, nessuna classe.

## 3. Lavorare a blocchi
Ogni bottone o dropdown della view è un blocco. Per ogni blocco:
- **penso dall'alto**: quale widget? cosa stampo? quale metodo del model mi serve? quale query? Mi scrivo il **contratto** `model.metodo(x) → cosa restituisce`;
- **scrivo dal basso**: DAO → model → controller → **provo subito nell'app**.

Split screen: DAO | model, poi model | controller. Non toccare il punto 2 finché il punto 1 non funziona tutto.

## 4. Chi fa cosa
- La **view** avvisa il controller (`on_click`/`on_select`). Il **controller** è l'unico che legge e scrive la view, e chiama il model. Il **model** chiama il DAO. Il **DAO** interroga il DB. Sotto il controller si scende soltanto, e i dati tornano su con i `return`.
- **DAO**: solo query. Parametri dentro, lista/dict/`None` fuori.
- **MODEL**: memoria (G, id_map, dict nell'`__init__`) + tutta la logica (grafo, pesi, ordinamenti, ricorsione). Restituisce risultati pronti. Niente `ft`, niente SQL, mai eccezioni.
- **CONTROLLER**: un `handle_` per widget, sempre in 5 passi: **leggo → controllo (alert + return) → model → scrivo nella view → update**. Controlla l'input *prima* del model e il risultato (vuoto? 0?) *dopo*.
- Dove metto una funzione nuova? SQL → DAO · `ft`/widget → controller · calcoli/grafo/memoria → model.

## 5. Punto 2 (ricorsione)
- Traduci ogni vincolo del README in una riga di codice (`Contenuti utili/Ricorsione/template_ricorsione.py`, tabella iniziale).
- Copia il template giusto nel model, adatta filtro e score, provalo con un `print`, poi scrivi l'handler.

## 6. Chiusura (≈ 10')
- Prova tutti gli errori: campi vuoti, lettere al posto dei numeri, valori fuori range, bottoni premuti prima di "Crea Grafo", grafo vuoto, nessuna soluzione.
- Confronta i risultati con le immagini di esempio del README.
- Nessuna eccezione nella console di PyCharm.
