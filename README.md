# Testování REST API

Projekt obsahuje manuální testování REST API pro správu studentů v testovacím prostředí Engeto. Pomocí Postmanu jsem odesílala HTTP požadavky a kontrolovala odpovědi API. Uložená data jsem ověřovala SQL dotazy v DBeaveru. Součástí projektu jsou testovací scénáře, testovací případy, výsledky jejich provedení, bug reporty a důkazní snímky.


## Technologie

- Postman 12.39.6
- DBeaver 26.2.0
- PostgreSQL a SQL
- REST API, HTTP a JSON
- MS Office Word 2408


## Struktura projektu

- Screenshots/
    - BUG-10_HTTPValidationError.png
    - BUG-13_HTTPValidationError.png
    - TC-01_DB_overeni_hodnot.png
    - TC-01_DB_po_POST.png
    - TC-01_DB_pred_POST.png
    - TC-01_opakovani_DB_po_POST.png
    - TC-01_opakovani_DB_pred_POST.png
    - TC-01_opakovani_POST_request_response.png
    - TC-01_POST_request_response.png
    - TC-02_DB_kontrola.png
    - TC-02_GET_request_response.png
    - TC-03_DB_neexistujici_ID.png
    - TC-03_GET_request_response.png
    - TC-03_opakovani_DB.png
    - TC-03_opakovani_GET.png
    - TC-04_DB_po_POST.png
    - TC-04_DB_pred_POST.png
    - TC-04_POST_request_response.png
    - TC-05_DB_po_POST.png
    - TC-05_DB_pred_POST.png
    - TC-05_POST_request_response.png
    - TC-06_DB_po_PUT.png
    - TC-06_DB_pred_PUT.png
    - TC-06_PUT_request_response.png
    - TC-07_DB_po_PUT.png
    - TC-07_DB_pred_PUT.png
    - TC-07_PUT_request_response.png
    - TC-08_DB_po_PUT.png
    - TC-08_DB_pred_PUT.png
    - TC-08_PUT_request_response.png
    - TC-09_GET_No_Auth.png
    - TC-09_opakovani_GET_No_Auth.png
    - TC-10_GET_neplatny_token.png
    - TC-11_DB_po_DELETE.png
    - TC-11_DB_pred_DELETE.png
    - TC-11_DELETE_request_response.png
    - TC-12_DB_neexistujici_ID.png
    - TC-12_DELETE_request_response.png
    - TC-13_DB_po_POST.png
    - TC-13_DB_pred_POST.png
    - TC-13_POST_No_Auth.png
    - TC-13_POST_request_response.png
    - TC-14_GET_neplatne_ID.png
    - TC-14_opakovani_GET_neplatne_ID.png
    - TC-15_DB_po_PUT.png
    - TC-15_DB_pred_PUT.png
    - TC-15_PUT_No_Auth.png
    - TC-15_PUT_request_response.png
    - TC-16_DB_po_PUT.png
    - TC-16_DB_pred_PUT.png
    - TC-16_PUT_request_response.png
    - TC-17_DB_po_DELETE.png
    - TC-17_DB_pred_DELETE.png
    - TC-17_DELETE_No_Auth.png
    - TC-18_DELETE_neplatne_ID.png
    - TC-19_GET_overeni_tokenu.png
    - TC-19_POST_login_response.png
    - TC-20_POST_login_nespravne_heslo.png
    - TC-21_POST_login_chybejici_heslo.png
- LICENSE
- README.md
- Testovani_REST_API.pdf


## Testovací scénáře

Celkem 21 testovacích případů je rozděleno do 6 testovacích scénářů:

- **TS-01:** Vytvoření studenta s platnými a neplatnými údaji (metoda POST).
- **TS-02:** Načtení studenta a validace ID (metoda GET).
- **TS-03:** Úprava studenta a validace změn (metoda PUT).
- **TS-04:** Ochrana studentských endpointů před přístupem bez platné autorizace (všechny metody CRUD).
- **TS-05:** Smazání studenta a validace ID (metoda DELETE).
- **TS-06:** Přihlašování a získání přístupového tokenu (Auth).

Testy zahrnují platné i neplatné vstupy, kontrolu stavových kódů a těl odpovědí i ověření dat v databázi. Přístup do databáze sloužil pouze ke čtení, změny byly prováděny prostřednictvím API.


## Výsledky testování

- **9 testovacích případů PASS a 12 FAIL.**
- **13 zpracovaných bug reportů** s kroky k reprodukci, očekávanými a skutečnými výsledky, závažností, pozorovanou četností výskytu a návrhem nápravy.
- **4 doplňující opakování** případů TC-01, TC-03, TC-09 a TC-14 potvrdila původní zjištění. Nejsou započítána jako nové testovací případy.

Zjištěné chyby se týkají ukládání a změn údajů studenta, nefunkčního smazání, nesprávných stavových kódů a nesouladu struktury odpovědí s dokumentací.


## Jak se s projektem seznámit

1. Otevřete soubor Testovani_REST_API.pdf, který obsahuje kompletní zpracování projektu včetně souhrnných tabulek.
2. Projděte části **Testovací scénáře**, **Exekuce testů** a **Bug report**.
3. Důkazy uvedené u jednotlivých TC a bugů vyhledejte podle názvu souboru ve složce Screenshots.

Přihlašovací údaje a platné přístupové tokeny nejsou součástí zveřejněných podkladů. Opakování testů vyžaduje vlastní oprávněný přístup k testovacímu prostředí a přípravu dat podle předpokladů jednotlivých případů.
