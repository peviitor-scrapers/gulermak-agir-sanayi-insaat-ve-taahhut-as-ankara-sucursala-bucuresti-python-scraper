# gulermak-agir-sanayi-insaat-ve-taahhut-as-ankara-sucursala-bucuresti-python-scraper

Scraper Python pentru joburile **GULERMAK AGIR SANAYI INȘAAT VE TAAHHUT A.Ș. ANKARA - SUCURSALA BUCUREȘTI** (CIF `44091833`), trimise catre
[peviitor.ro](https://peviitor.ro).

Sursa: https://www.ejobs.ro/company/gulermak-agir-sanayi-insaat-ve-taahhut-a-s-ankara-sucursala-bucuresti/335089

Repo dedicat deoarece runnerul central nu livreaza joburile acestei firme in API
(`/v1/scraper/jobs/?cif=44091833` -> 404 la data verificarii).

## Rulare

```bash
python scraper.py            # dry run
python scraper.py --upload   # trimite joburile catre API
```

Workflow-ul `.github/workflows/scrape.yml` ruleaza zilnic si la `workflow_dispatch`.
