# Scripting Oefening: De Projectomgeving Manager

**Doel:** Schrijf een script genaamd `manage-project.sh` dat een gedeelde werkomgeving opzet voor een specifiek projectteam. Het script moet de structuur aanmaken, gebruikers toevoegen en zorgen dat de permissies zo zijn ingesteld dat teamleden optimaal kunnen samenwerken zonder elkaars werk onbedoeld te verwijderen.

## pre-requirements

### 1. De Projectgroep aanmaken

Voordat je het script runt, moet er een groep bestaan (tenzij je script dit automatisch doet). Gebruik hiervoor `groupadd`:

```bash
sudo groupadd project_alpha
```

### 2. Testgebruikers aanmaken

Je kunt een paar standaardgebruikers aanmaken om te zien of je script ze correct toevoegt aan de groep. Gebruik `useradd`:

```bash
sudo useradd -m sven
sudo useradd -m lars
sudo useradd -m ann
```

### 3. Wachtwoorden instellen (Optioneel)

Hoewel voor de groepstesten een wachtwoord niet direct nodig is, kun je dit doen met `passwd`:

```bash
sudo passwd sven
```

### 4. Controleren of ze bestaan

Voordat je het script uitvoert, kun je controleren of de gebruikers en de groep correct in de systeemconfiguratie staan via de bestanden `/etc/passwd` en `/etc/group`. Je kunt ook de commando's `id` of `getent` gebruiken om de informatie op te vragen:

```bash
# Controleer of gebruiker 'sven' bestaat
getent passwd sven

# Controleer de groeps-ID van de nieuwe groep
getent group project_alpha
```

### Toepassing in je Script-test

Als je de gebruikers hebt aangemaakt, kun je jouw script als volgt aanroepen om de logica te testen:

```bash
sudo ./manage-project.sh "MijnProject" "project_alpha" "sven" "lars" "ann" "niet_bestaande_user"
```

**Logica-check:**

- **sven, lars en ann** zouden nu lid moeten worden van de aanvullende groep `project_alpha` via `usermod -aG`.
- Voor **"niet_bestaande_user"** moet je script een foutmelding geven op `stderr`, omdat `getent passwd` voor deze gebruiker zal falen.
- De directory `/srv/projects/MijnProject` moet de juiste **SGID** en **Sticky Bit** permissies krijgen, zoals beschreven in de bronnen over speciale permissies.

## De Opdracht:

1.  **Argumentenverwerking:**
    - Het script accepteert twee verplichte argumenten: de **projectnaam** ($1) en de **groepsnaam** ($2).
    - Alle daaropvolgende argumenten ($3, $4, ...) zijn de **gebruikersnamen** die aan het project moeten worden toegevoegd.
    - Valideer dat er minimaal drie argumenten in totaal zijn (project, groep, en minstens één gebruiker). Stop met een foutmelding naar de juiste stream als dit niet zo is.

2.  **Groeps- en Gebruikerslogica:**
    - Controleer of de opgegeven groep reeds bestaat op het systeem.
    - Indien de groep niet bestaat: maak deze aan.
    - Loop door de lijst met opgegeven gebruikersnamen:
      - Controleer of de gebruiker bestaat.
      - Indien de gebruiker bestaat: voeg de gebruiker toe aan de projectgroep als secundaire groep (zorg dat bestaande groepslidmaatschappen behouden blijven).
      - Indien de gebruiker niet bestaat: geef een waarschuwing en ga verder met de volgende.

3.  **Directory Structuur & Speciale Permissies:**
    - Maak een directory aan op het pad `/srv/projects/[PROJECTNAAM]`.
    - Stel de eigenaar in op `root` en de groep op de projectgroep.
    - Stel de permissies zodanig in dat:
      - De eigenaar en de groep volledige rechten hebben (lezen, schrijven, uitvoeren).
      - Anderen ("others") geen enkele toegang hebben.
      - **Cruciaal:** Zorg via een speciale permissie dat elk nieuw bestand dat in deze map wordt aangemaakt, automatisch de projectgroep als groepseigenaar krijgt.
      - **Cruciaal:** Zorg via een speciale permissie dat gebruikers in de map wel elkaars bestanden kunnen lezen en bewerken, maar dat alleen de eigenaar van een bestand (of root) zijn eigen bestand kan verwijderen.

4.  **Rapportage (De "Audit"):**
    - Genereer aan het eind een overzicht op het scherm dat de volgende kolommen bevat: `Gebruikersnaam`, `UID`, en `Primaire Groep` voor alle gebruikers die succesvol aan het project zijn toegevoegd.
    - Formatteer dit overzicht als een nette tabel.
    - Sla ditzelfde overzicht ook op in een logbestand binnen de projectmap genaamd `project_audit.log`.

5.  **Foutafhandeling:**
    - Zorg dat het script stopt als een kritiek commando (zoals het aanmaken van de directory) faalt.
    - Alle statusmeldingen ("Groep aangemaakt", "Gebruiker X toegevoegd") moeten naar de standaard uitvoer.
    - Alle kritieke fouten ("Groep aanmaken mislukt", "Gebruiker bestaat niet") moeten naar de error-stroom.
