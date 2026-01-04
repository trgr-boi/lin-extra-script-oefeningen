# Scripting Oefening: De Geautomatiseerde Resource & Backup Manager

**Doel:** Schrijf een script genaamd `manage-resources.sh` dat een specifieke werkomgeving monitort, oude bestanden archiveert op basis van grootte en een gedetailleerd statistisch rapport genereert.

## De Opdracht:

1.  **Strict Mode & Validatie:**
    - Zorg dat het script stopt bij fouten, ongedefinieerde variabelen of falende pipes.
    - Het script accepteert twee argumenten: een **doelmap** (`TARGET_DIR`) en een **maximum grootte** in Kilobytes (`MAX_SIZE`).
    - Controleer of de doelmap bestaat en of de gebruiker schrijfrechten heeft. Zo niet: foutmelding naar **stderr** en exit.
    - Valideer of `MAX_SIZE` een positief getal is (gebruik een reguliere expressie of een test-commando).

2.  **Bestandsanalyse met een Loop:**
    - Loop door alle reguliere bestanden in de `TARGET_DIR`.
    - Gebruik een commando (zoals `stat`) om de grootte van elk bestand in bytes op te vragen.
    - **Logica:** Als een bestand groter is dan de opgegeven `MAX_SIZE`:
      - Verplaats het bestand naar een submap genaamd `archive/` binnen de doelmap.
      - Comprimeer het bestand (bijv. met `gzip`) in de archive-map.
      - Zorg dat dit proces **idempotent** is: als het bestand al gecomprimeerd in de archive-map staat, mag het script geen foutmelding geven of het proces onnodig herhalen.

3.  **Berekeningen (Arithmetic Expansion):**
    - Houd tijdens de loop een teller bij van het **totaal aantal bytes** dat is verplaatst naar het archief.
    - Houd bij hoeveel bestanden er in totaal zijn verwerkt en hoeveel er zijn gearchiveerd.
    - Bereken aan het einde het percentage van de bestanden dat gearchiveerd is.

4.  **Systeem Audit (Proces & Disk):**
    - Zoek uit welke 3 processen momenteel het meeste geheugen verbruiken op het systeem.
    - Gebruik `awk` om alleen de procesnaam en het geheugengebruik (RSS) uit de output te filteren.
    - Controleer het vrije schijfpercentage van de partitie waar de `TARGET_DIR` op staat.

5.  **Rapportage via Here Document:**
    - Genereer een rapport op het scherm met een **Here Document**.
    - Het rapport moet bevatten:
      - De huidige datum en tijd.
      - Statistieken over de gearchiveerde bestanden (aantal, totale grootte in MB).
      - De top 3 geheugenvretende processen in een tabelvorm.
      - Een waarschuwing in een opvallende kleur als de schijf meer dan 90% vol is.

6.  **Scheduling (Eenmalige taak):**
    - Zorg dat het script zichzelf inplant om over exact 24 uur opnieuw te draaien via het `at` commando.

7.  **Functies & Scope:**
    - Verdeel de logica in minstens drie functies (bijv. `validate_input`, `archive_files`, `generate_report`).
    - Gebruik **lokale variabelen** binnen de functies om interferentie met de globale scope te voorkomen.
