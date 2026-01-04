# Scripting Oefening: De Server Gezondheids-Check (Health Monitor)

**Doel:** Schrijf een robuust script genaamd `check-system.sh` dat de status van een server controleert. Het script moet modulair zijn opgebouwd en verschillende systeemlagen valideren (Netwerk, Services, Beveiliging).

## Pre-requirements

- je kan een webserver & mysql mariadb server opstellen. maar moet niet persé, je kan ook gewoon foutmelding checken if lazy.

## Vereisten & Logica:

1.  **Argumentenbeheer met `case`:**
    - Het script moet reageren op de volgende vlaggen:
      - `-a` of `--all`: Voer alle controles uit.
      - `-n` of `--network`: Voer enkel netwerkcontroles uit.
      - `-s` of `--services`: Voer enkel servicecontroles uit.
      - `-h` of `--help`: Toon een helptekst via een **Here Document** en stop met exit-status 0.
    - Indien er geen of een ongeldig argument wordt meegegeven, moet het script een foutmelding geven naar `stderr` en afsluiten met een foutcode.

2.  **Modulariteit met Functies:**
    - Gebruik functies voor elk onderdeel van de check. Gebruik binnen deze functies **lokale variabelen**.

3.  **Netwerk Audit Functie:**
    - Controleer of de machine een IP-adres heeft op de interface die verbonden is met het interne netwerk (bijv. `eth1` of `enp0s8`).
    - Probeer de default gateway te pingen om connectiviteit te testen.
    - Druk enkel een korte status af: "Netwerk: OK" of "Netwerk: FAIL".

4.  **Service & Poort Audit Functie:**
    - Controleer of de webserver (`httpd`) en de database (`mariadb`) momenteel actief (running) zijn.
    - Controleer of er daadwerkelijk een proces luistert op poort 80 (HTTP) en poort 3306 (MySQL).
    - Gebruik tekstfilters om enkel de relevante statusinformatie te tonen, zonder de volledige output van systeemcommando's.

5.  **Beveiligings Audit Functie:**
    - Controleer of de **Firewall** actief is en of de service `http` is toegestaan in de huidige zone.
    - Vraag de huidige status van **SELinux** op (Enforcing/Permissive).
    - Druk een tabel af met alle gebruikers die momenteel een actieve `ssh` verbinding hebben met de server.

6.  **Rapportage & Formatting:**
    - Verzamel alle bevindingen in een tabelvorm. Gebruik een specifiek commando om de output netjes uit te lijnen in kolommen.
    - Gebruik **I/O Redirection** om het volledige rapport ook weg te schrijven naar een logbestand in `/var/log/system_audit.log`. Zorg dat het script ook op het scherm blijft tonen wat het doet.

7.  **Foutafhandeling & Idempotentie:**
    - Het script moet controleren of het met de juiste rechten (root/sudo) wordt uitgevoerd, aangezien sommige controles dit vereisen.
    - Zorg dat het script niet crasht als een commando faalt, maar geef een nette foutmelding.
