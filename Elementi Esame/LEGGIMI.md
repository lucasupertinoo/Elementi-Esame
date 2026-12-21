# Repo esame: Programmazione Avanzata

## Cartelle
- **`Struttura esame/`**: lo scheletro del progetto d'esame, con la stessa struttura dei progetti ufficiali 2026-27 (laboratori Lab10-Lab12 del GitHub Programmazione-Avanzata-2026-27).
  - `main.py`, `UI/alert.py`, `database/DB_connect.py`, `requirements.txt`: **copiati identici** dai progetti ufficiali 2026-27 (flet 1.0.4).
  - `database/dao.py`, `model/model.py`, `model/nodo.py`, `UI/controller.py`, `UI/view.py`: scheletri commentati con le varianti più probabili, da adattare.
  - `PROCEDIMENTO.md`: i passi da seguire durante le 2 ore.
- **`Contenuti utili/`**: comandi e schemi pronti da copiare. Parti da `Contenuti utili/LEGGIMI.md` e da `Catalogo richieste esame.md`.

## Versioni verificate
Python 3.11 · **flet 1.0.4** · networkx 3.5 · mysql-connector-python 8.4 (dai `requirements.txt` ufficiali 2026-27).
Ogni file `.py` di `Contenuti utili` è stato eseguito con queste versioni; ogni query SQL è stata eseguita sui database ufficiali del corso (con `ONLY_FULL_GROUP_BY` attivo, come in MySQL 8).

## Il giorno dell'esame
1. Fai il fork del progetto d'esame come da README.
2. Apri questa repo in una **seconda finestra** di PyCharm (o in split screen).
3. Copia dalla `Struttura esame` solo i pezzi che mancano al progetto base: **non sostituire** i file del progetto base, perché view e handler hanno i loro nomi.
4. Se copi codice da soluzioni vecchie (progetti 2025-26, TdP), traduci i nomi Flet con la tabella in cima a `Contenuti utili/Flet/utile_view.py`.
