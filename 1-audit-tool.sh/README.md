# Scripting Oefening: De Systeem- en Beveiligingsauditor

**Doel:** Schrijf een script genaamd `audit-tool.sh` dat een gezondheids- en beveiligingsrapport genereert voor een specifieke gebruiker of service op het systeem.

## Vereisten & Logica:

1.  **Initialisatie & Best Practices:**
    - Begin met de juiste shebang.
    - Gebruik `set -o errexit`, `set -o nounset` en `set -o pipefail` om robuuste code te schrijven.

2.  **Positionele Parameters & Validatie:**
    - Het script moet één verplicht argument accepteren: een **gebruikersnaam**.
    - Als er geen argument of meer dan één argument wordt meegegeven, druk dan een "Usage" melding af naar **stderr** en sluit af met exit-code 1.
    - Controleer of de opgegeven gebruiker daadwerkelijk bestaat op het systeem (gebruik `getent` of `/etc/passwd`). Indien niet: foutmelding naar stderr en stop.

3.  **Modulariteit met Functies:**
    - Deel je script op in functies (bijv. `check_disk_usage`, `check_logs`, `check_processes`).
    - Gebruik **lokale variabelen** binnen je functies om scope-problemen te voorkomen.

4.  **De Audit-onderdelen:**
    - **Disk Audit:** Bereken hoeveel schijfruimte de home-directory van de gebruiker inneemt. Als de gebruiker meer dan 500MB verbruikt, geef dan een waarschuwing in de kleur rood (gebruik ANSI-codes).
    - **Log Audit:** Gebruik `journalctl` om te zoeken naar mislukte inlogpogingen (`denied` of `failed`) voor deze gebruiker in de laatste 24 uur. Filter de output zodat je alleen de tijdstippen en de bron-IP-adressen (indien beschikbaar) overhoudt.
    - **Proces Audit:** Toon alle actieve processen die momenteel door deze gebruiker worden uitgevoerd. Gebruik `awk` om alleen de PID en het commando-naam weer te geven.

5.  **Rapportage & Formatting:**
    - In plaats van alles direct naar het scherm te printen, moet het script alle resultaten verzamelen in een tijdelijk bestand `/tmp/audit_[USER]_[DATUM].log`.
    - Gebruik `tee` om de belangrijkste samenvatting zowel op het scherm te tonen als naar het logbestand te schrijven.
    - Gebruik `column -t` om de proceslijst in een mooie tabelvorm in het rapport te zetten.

6.  **Idempotentie & Opschonen:**
    - Zorg dat het script een eventueel oud audit-bestand van dezelfde dag overschrijft zonder foutmeldingen (idempotentie).
    - **Extra uitdaging:** Voeg een optie `-c` of `--cleanup` toe die alle audit-logs in `/tmp/` ouder dan 7 dagen verwijdert.

7.  **Output op stdout/stderr:**
    - Zorg dat alle informatieve meldingen naar **stdout** gaan.
    - Zorg dat alle waarschuwingen en foutmeldingen naar **stderr** gaan.
