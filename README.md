# detection-as-code-lab
Detection-as-Code laboratory: Sigma/YARA rules, CI/CD validation with GitHub Actions, inspired by Google SecOps workflow.

<img width="602" height="85" alt="image" src="https://github.com/user-attachments/assets/3afb7045-f04c-4740-a980-6b49c1aa58b1" />


Detection-as-Code Lab
Obiettivo

Repository dedicato alla creazione e validazione di regole di detection (Sigma/YARA) seguendo l’approccio Detection-as-Code.
Il progetto prende ispirazione dal workflow di Google SecOps e adotta pipeline automatizzate per il testing e la validazione.

Struttura del repository

rules → regole Sigma organizzate per categoria.

samples → dataset in formato NDJSON contenente eventi benigni e malevoli utilizzati per il testing.

tools → script Python per eseguire validazione e test locali (test_scan.py).

workflows → pipeline GitHub Actions per validazione CI/CD.

Esecuzione locale

Per validare le regole contro i sample:

python .\tools\test_scan.py .\samples\windows_process_creation.json

