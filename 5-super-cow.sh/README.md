# Scripting Oefening: De Ultieme ASCII-Boodschapper

**Doel:** Schrijf een script genaamd `super-cow.sh` dat een boodschap op verschillende manieren kan transformeren en tonen met behulp van tools zoals `cowsay`, `figlet` en `lolcat`.

## Vereisten & Logica:

1.  **De Case-Stack (Argumenten):**
    Het script moet de volgende vlaggen in **willekeurige volgorde** kunnen verwerken:
    - **`-m "boodschap"`**: De tekst die getoond moet worden. Als deze vlag ontbreekt, moet het script een willekeurige spreuk genereren met het commando `fortune`.
    - **`-a [dier]`**: (Animal) Bepaalt welk figuur `cowsay` gebruikt (bijv. `tux`, `dragon`, `moose`). Als deze vlag niet wordt meegegeven, wordt de standaard koe gebruikt.
    - **`-f [font]`**: (Figlet) Als deze vlag aanwezig is, moet de tekst eerst door `figlet` gehaald worden voordat deze in de tekstwolk van de koe verschijnt.
    - **`-c`**: (Color) Als deze vlag aanwezig is, moet de uiteindelijke output door `lolcat` gepijpt worden voor regenboogkleuren.
    - **`-v`**: (Verbose) Druk op `stderr` af welke transformaties er worden toegepast (bijv. "Animal set to tux", "Using figlet font X").
    - **`-h` | `--help`**: Toon een duidelijke handleiding met een **Here Document** en sluit af met exit-code 0.

2.  **Technische Implementatie:**
    - Gebruik een **`while`-lus** die blijft draaien zolang het aantal argumenten (`$#`) groter is dan 0.
    - Gebruik binnen de lus een **`case`-statement** om de vlaggen te herkennen.
    - Gebruik **`shift`** om na het verwerken van een vlag (en eventueel de bijbehorende waarde) de positionele parameters op te schuiven.
    - Controleer of een vlag die een waarde vereist (zoals `-m` of `-a`) ook daadwerkelijk een waarde heeft gekregen. Zo niet, geef een foutmelding naar `stderr`.

3.  **Functies en Modulariteit:**
    - Maak een functie `usage()` voor de helptekst.
    - Sla de gekozen instellingen op in **lokale variabelen** binnen een hoofdstructuur of een functie.

4.  **Idempotentie & Validatie:**
    - Als een gebruiker een onbekende vlag meegeeft (bijv. `-z`), moet het script een waarschuwing geven en de helptekst tonen.
    - Controleer aan het begin van het script of de benodigde commando's (`cowsay`, `figlet`, `fortune`, `lolcat`) wel geïnstalleerd zijn op het systeem. Zo niet, installeer deze dan (onafhankelijk van welke distro)
