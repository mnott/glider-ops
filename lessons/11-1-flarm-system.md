# 11. Le FLARM, voyants / FLARM System Indicators / FLARM-System Anzeigen

**Reference:** PDF Part 2, Pages 65-69 (Sections 11.1-11.5)

## Introduction / Einführung

**FLARM** (FLight alARM - a collision avoidance system specifically designed for general aviation and gliders) uses a proprietary protocol to broadcast position information and receive data from other FLARM-equipped aircraft, providing visual and audible warnings of potential collisions. Understanding FLARM indications is critical for modern glider operations, but it's essential to remember that **FLARM is a supplementary aid, not a replacement for visual lookout**.

**Abbreviations:**
- **FLARM** = FLight alARM (collision avoidance system)
- **LED** = Light Emitting Diode (small indicator light)
- **AGL** = Above Ground Level (altitude measured from the terrain directly below)
- **GPS** = Global Positioning System (satellite-based navigation and positioning system)
- **OGN** = Open Glider Network (community network for sharing FLARM data)

**CRITICAL SAFETY NOTE:** FLARM software must be kept up-to-date. Outdated software can cause system malfunctions, leading to missed warnings and potentially catastrophic accidents.

---

## Section 11.1 Le FLARM - Introduction et Mises à Jour

**Reference:** PDF Part 2, Page 65

### FLARM System Overview

FLARM is a collision warning system that:
1. **Broadcasts** your position, altitude, and velocity
2. **Receives** similar data from other FLARM-equipped aircraft
3. **Calculates** potential collision trajectories
4. **Warns** the pilot of threats through visual and audible alerts

### System Components

A typical FLARM installation includes:
- **FLARM unit** (orange box shown in PDF page 65)
- **GPS antenna** (receives signals from satellites to determine position and altitude data)
- **LED display panel** (12 LEDs arranged in a compass rose pattern - circular arrangement showing all directions)
- **Audio output** (beeping warnings synchronized with visual alerts)
- **Power connection** (aircraft electrical system)

### CRITICAL: Software Updates

**Le software du FLARM doit être mis à jour → sinon risque de dysfonctionnement → accident!**

**Why Updates Are Critical:**

1. **Algorithm Improvements**
   - Collision prediction algorithms are continuously refined
   - False alarm reduction
   - Better trajectory calculation

2. **Obstacle Database Updates**
   - Over 35,000 obstacles in the .ob2 database (a file containing positions of towers, cables, and other aerial hazards)
   - New towers, wind turbines, power lines added regularly
   - Geographic coverage expansion

3. **Protocol Changes**
   - Compatibility with newer FLARM versions
   - Integration with other systems (OGN, PilotAware, etc.)

4. **Bug Fixes**
   - Critical safety-related bugs are fixed
   - Performance improvements

### How to Update FLARM

1. **Check Current Version**
   - Power up FLARM
   - Check firmware version number
   - Compare with latest available at https://flarm.com/

2. **Download Update**
   - Visit official FLARM website
   - Download appropriate firmware for your model
   - Read release notes carefully

3. **Install Update**
   - Follow manufacturer instructions precisely
   - Usually requires SD card or USB connection
   - Never interrupt update process

4. **Verify Installation**
   - Check firmware version after update
   - Perform system self-test
   - Verify all functions operational

**Update Frequency:** Check for updates at least annually, preferably at start of soaring season.

---

## Section 11.2 Indication Horizontale

**Reference:** PDF Part 2, Page 66

### The 12-LED Compass Rose Display

The FLARM display uses **12 bicolor LEDs** arranged in a compass rose pattern, providing a "bird's eye view" of traffic relative to your aircraft.

#### Display Layout

```
         12 (Top/Track-up)
    11          1
 10                 2
9                     3
 8                 4
    7          5
         6 (Bottom)
```

**Important:** The display shows traffic in a **track-up orientation** (the top of the display points in your current direction of travel, not magnetic north) - 12 o'clock is your flight direction, NOT north.

### Horizontal Indication Principles

**Each LED covers a 30° horizontal sector:**
- LED 1: 0° to 30° right of track
- LED 2: 30° to 60° right of track
- LED 3: 60° to 90° right of track
- etc.

**The twelve bicolor LED show a compass rose, i.e. the birds view on the traffic situation. 'Top' is track-up according the own aircraft. Each LED covers an equal-sized horizontal sector of 30°.**

### Threat Level Indication

The LED display uses **flash rate** (the speed at which the LEDs blink on and off) to indicate threat level:

#### 1. Moderate Threat (19-25 seconds to collision)
- **Single LED** lights up
- **Slow flash at 2Hz** (Hz = Hertz, flashes per second - twice per second)
- Time to take avoiding action

#### 2. Medium Threat (14-18 seconds to collision)
- **Two adjacent LEDs** light up
- **Medium flash at 4Hz** (4 times per second)
- Requires immediate attention

#### 3. Imminent Threat (6-8 seconds to collision)
- **Three adjacent LEDs** light up
- **Rapid flash at 6Hz** (6 times per second)
- Emergency - immediate evasive action required

### Threat Location on Display

**The threat is at the center of the illuminated block.**

For example:
- If LEDs 1-2 are lit → threat is between 1 and 2 o'clock
- If LEDs 11-12-1 are lit → threat is straight ahead (12 o'clock)
- If LEDs 5-6-7 are lit → threat is directly behind

### Multiple Threats

If multiple threats exist:
- FLARM displays the most critical threat first
- After addressing that threat, next threat will display
- Audio warning prioritizes highest threat level

---

## Section 11.3 Exemples de Menaces

**Reference:** PDF Part 2, Page 67

### Detailed Threat Examples

The PDF page 67 shows six threat scenarios:

#### Scenario 1: Moderate Threat from 3 o'clock
- **Indication:** Single LED at position 3
- **Flash Rate:** Slow (2Hz)
- **Time to Collision:** 19-25 seconds
- **Action:** Begin monitoring, prepare to maneuver

#### Scenario 2: Moderate Threat from 1-2 o'clock
- **Indication:** Single LED between 1 and 2
- **Flash Rate:** Slow (2Hz)
- **Time to Collision:** 19-25 seconds
- **Action:** Increase scan rate in that direction

#### Scenario 3: Medium Threat from 1 o'clock
- **Indication:** Two LEDs at 12 and 1 o'clock
- **Flash Rate:** Medium (4Hz)
- **Time to Collision:** 14-18 seconds
- **Action:** Visually acquire target, prepare evasive maneuver

#### Scenario 4: Imminent Threat from 1-2 o'clock
- **Indication:** Three LEDs (12, 1, 2 o'clock)
- **Flash Rate:** Rapid (6Hz)
- **Time to Collision:** 6-8 seconds
- **Action:** IMMEDIATE evasive action - do not wait for visual contact

#### Scenario 5: Medium Threat from Rear (5-7 o'clock)
- **Indication:** Two LEDs at 6 o'clock area
- **Flash Rate:** Medium (4Hz)
- **Time to Collision:** 14-18 seconds
- **Action:** Maintain course, other aircraft should maneuver around you if you're slower

#### Scenario 6: Moderate Threat from Rear Right (4-5 o'clock)
- **Indication:** Single LED at 5 o'clock
- **Flash Rate:** Slow (2Hz)
- **Time to Collision:** 19-25 seconds
- **Action:** Monitor situation, check over right shoulder

### Understanding Closure Geometry

**Head-on Conflicts (most dangerous):**
- Highest closure rate (sum of both speeds)
- Shortest reaction time
- Usually display at 12 o'clock or close to it
- Require immediate action

**Overtaking Conflicts:**
- Lower closure rate (difference in speeds)
- More time to react
- Usually display at 6 o'clock
- Faster aircraft has responsibility to avoid

**Crossing Conflicts:**
- Moderate closure rate
- Display at 3 or 9 o'clock positions
- Right-of-way rules apply

---

## Section 11.4 Indication Verticale et Avertissements d'Obstacles

**Reference:** PDF Part 2, Page 68

### Vertical Indication

In addition to horizontal bearing, FLARM indicates the **vertical position** of the threat using a **vertical line of four red LEDs**.

#### Vertical LED Display

```
[LED] ← Above
[LED]
[LED]
[LED] ← Below
```

**How It Works:**
- The vertical bearing is indicated relative to a horizontal plane through your aircraft
- **Independent of aircraft climb angle** - always shows relative to horizon, not to your nose
- The uppermost or lowermost LEDs illuminate when bearing exceeds 14°
- Flash frequency is identical and synchronous with horizontal display

**Examples:**
- Top LED lit → threat is >14° above your horizon
- Bottom LED lit → threat is >14° below your horizon
- Middle LEDs → threat is approximately same altitude (±14°)

### 12. Obstacle Warnings / Avertissements d'Obstacles

**Reference:** PDF Part 2, Page 68 (Section 12)

FLARM includes an obstacle database with over **35,000 obstacles** worldwide.

#### Obstacle Database (.ob2 file)

**The .ob2 obstacle data bank has over 35,000 obstacles. The current data bank can be purchased on FLARM webshop (http://shop.flarm.com).**

Includes:
- High-voltage power lines
- Transmission towers
- Wind turbines
- Cable car/ski lift cables
- Tall buildings
- Other aerial obstacles

#### Obstacle Warning Characteristics

**Critical Difference from Aircraft Warnings:**

**"The FLARM display flashes when there is warning of obstacles. The warning always relates to obstacles straight in-line with the current flight heading. In other words there is no horizontal or vertical bearing given to the obstacle."**

**How Obstacle Warnings Work:**

1. **Straight In-Line Only**
   - No bearing information provided
   - Warning only if obstacle is directly ahead
   - Assumes you're flying straight

2. **Toggling Pair of LEDs**
   - Two LEDs flash alternately
   - Creates a distinctive "toggling" pattern
   - Different from aircraft warnings

3. **Time-Based Warning Levels**
   - Similar to aircraft threats
   - Flash frequency increases with proximity
   - Warning levels: 19s, 14s, 9s

4. **Audio Warning**
   - Beep synchronized with LED flash
   - Same time-to-impact warnings as aircraft threats

#### Obstacle Warning Limitations

**Important Limitations:**

1. **Database Currency**
   - Database may not include newest obstacles
   - Updates required regularly
   - No guarantee of completeness

2. **Straight Flight Only**
   - No prediction during turns
   - Warning may disappear in turn even if threat remains

3. **GPS Accuracy**
   - Depends on GPS position accuracy
   - Obstacle position accuracy varies
   - Errors can cause false alarms or missed warnings

4. **Not a Substitute for Visual Avoidance**
   - Many obstacles not in database
   - Visual scanning still primary method

#### Example Obstacles

- Power lines crossing valleys
- Cable cars in ski areas
- Wind farms in mountain regions
- Radio towers on ridges

---

## Section 11.5 Mode "Nearest" - Indication de Trafic

**Reference:** PDF Part 2, Page 69

### Traffic Indication (Non-Threat Mode)

**Traffic indication (only in Nearest-mode)**

When no collision threat exists, FLARM can display nearby traffic in "Nearest-mode" for situational awareness.

#### Nearest-Mode Characteristics

**"In Nearest-mode the closest aircraft is shown in green as long as no warning is necessary. Traffic indications don't flash, there is no sound and the distance is not shown."**

**Key Features:**
1. **Green LED** (not red like warnings)
2. **Steady light** (no flashing)
3. **No audio warning**
4. **No distance information**
5. **Shows only closest aircraft**

#### Display Examples (from PDF page 69)

**Traffic around 2 o'clock:**
- Single green LED at position 2
- No flashing
- Indicates another aircraft in that direction
- No immediate threat

**Traffic around 7 o'clock:**
- Single green LED at position 7
- No flashing
- Aircraft behind and to the left
- No immediate threat

### Practical Use of Nearest-Mode

**Benefits:**
1. **Situational Awareness**
   - Know where other traffic is located
   - Helps maintain separation in busy areas
   - Useful in thermals with multiple gliders

2. **Early Threat Detection**
   - Monitor traffic before it becomes a threat
   - Time to plan avoiding action
   - Reduces surprise encounters

3. **Traffic Pattern Awareness**
   - See aircraft in circuit
   - Identify traffic conflicts early
   - Better sequencing decisions

**Limitations:**
1. **Shows Only One Aircraft**
   - Only nearest displayed
   - Other traffic may be present
   - Don't rely solely on FLARM

2. **No Range Information**
   - Could be 100m or 2km away
   - Must still use visual scanning
   - Distance affects urgency

3. **Direction Only**
   - No altitude information in nearest-mode
   - Could be well above or below
   - Vertical separation unknown

### FLARM as Part of Collision Avoidance Strategy

**Remember the Priority:**

1. **PRIMARY: Visual Lookout**
   - See and avoid is your primary responsibility
   - FLARM supplements, does not replace
   - Not all aircraft have FLARM

2. **SECONDARY: FLARM Warnings**
   - Provides early warning
   - Helps in blind spots
   - Useful in poor visibility

3. **TERTIARY: Other Systems**
   - ADS-B (if equipped)
   - Radio communication
   - Standard traffic patterns

---

## Questions / Fragen / Questions

### Q1: Why is it critical to keep FLARM software updated?

**A:** FLARM software must be kept current because: (1) Algorithm improvements enhance collision prediction accuracy and reduce false alarms, (2) The obstacle database (.ob2) is continuously updated with new towers, wind turbines, and power lines, (3) Protocol changes ensure compatibility with other FLARM units and systems, (4) Critical safety bugs are fixed. Outdated software can cause system malfunctions leading to missed warnings and potential accidents.

**DE:** FLARM-Software muss aktuell gehalten werden, weil: (1) Algorithmus-Verbesserungen die Kollisionsvorhersage-Genauigkeit verbessern und Fehlalarme reduzieren, (2) Die Hindernisdatenbank (.ob2) wird kontinuierlich mit neuen Türmen, Windkraftanlagen und Stromleitungen aktualisiert, (3) Protokolländerungen gewährleisten Kompatibilität mit anderen FLARM-Einheiten und Systemen, (4) Kritische Sicherheitsfehler werden behoben. Veraltete Software kann Systemfehlfunktionen verursachen, die zu verpassten Warnungen und potentiellen Unfällen führen.

**FR:** Le logiciel FLARM doit être maintenu à jour car: (1) Les améliorations d'algorithme augmentent la précision de prédiction de collision et réduisent les fausses alarmes, (2) La base de données d'obstacles (.ob2) est continuellement mise à jour avec de nouvelles tours, éoliennes et lignes électriques, (3) Les changements de protocole assurent la compatibilité avec d'autres unités FLARM et systèmes, (4) Les bugs de sécurité critiques sont corrigés. Un logiciel obsolète peut causer des dysfonctionnements système menant à des avertissements manqués et des accidents potentiels.

---

### Q2: Explain the three threat levels displayed by FLARM and their corresponding flash rates.

**A:** FLARM indicates three threat levels:
1. **Moderate Threat (19-25 seconds):** Single LED, slow flash at 2Hz
2. **Medium Threat (14-18 seconds):** Two LEDs, medium flash at 4Hz
3. **Imminent Threat (6-8 seconds):** Three LEDs, rapid flash at 6Hz
The threat is always at the center of the illuminated LED block, and flash frequency increases as collision time decreases.

**DE:** FLARM zeigt drei Bedrohungsstufen an:
1. **Moderate Bedrohung (19-25 Sekunden):** Einzelne LED, langsames Blinken mit 2Hz
2. **Mittlere Bedrohung (14-18 Sekunden):** Zwei LEDs, mittleres Blinken mit 4Hz
3. **Unmittelbare Bedrohung (6-8 Sekunden):** Drei LEDs, schnelles Blinken mit 6Hz
Die Bedrohung befindet sich immer in der Mitte des beleuchteten LED-Blocks, und die Blinkfrequenz erhöht sich, wenn die Kollisionszeit abnimmt.

**FR:** FLARM indique trois niveaux de menace:
1. **Menace Modérée (19-25 secondes):** LED unique, clignotement lent à 2Hz
2. **Menace Moyenne (14-18 secondes):** Deux LEDs, clignotement moyen à 4Hz
3. **Menace Imminente (6-8 secondes):** Trois LEDs, clignotement rapide à 6Hz
La menace est toujours au centre du bloc LED illuminé, et la fréquence de clignotement augmente lorsque le temps de collision diminue.

---

### Q3: How do obstacle warnings differ from aircraft warnings on FLARM?

**A:** Obstacle warnings differ significantly from aircraft warnings: (1) They relate only to obstacles **straight in-line** with current flight heading - no horizontal or vertical bearing is given, (2) The display shows a **toggling pair of LEDs** rather than the compass-rose pattern, (3) The obstacle database must be updated regularly as it may not include newest structures, (4) Warnings assume straight flight and may disappear in turns even if the threat remains, (5) Not all obstacles are in the database, so visual scanning remains essential.

**DE:** Hindernisswarnungen unterscheiden sich signifikant von Flugzeugwarnungen: (1) Sie beziehen sich nur auf Hindernisse **direkt in der Fluglinie** mit aktuellem Flugkurs - keine horizontale oder vertikale Peilung wird gegeben, (2) Das Display zeigt ein **alternierendes LED-Paar** statt des Kompassrosen-Musters, (3) Die Hindernisdatenbank muss regelmäßig aktualisiert werden, da sie möglicherweise nicht die neuesten Strukturen enthält, (4) Warnungen setzen Geradeausflug voraus und können in Kurven verschwinden, auch wenn die Bedrohung bleibt, (5) Nicht alle Hindernisse sind in der Datenbank, daher bleibt visuelles Scannen wesentlich.

**FR:** Les avertissements d'obstacles diffèrent significativement des avertissements d'aéronefs: (1) Ils se rapportent uniquement aux obstacles **directement en ligne** avec le cap de vol actuel - aucun relèvement horizontal ou vertical n'est donné, (2) L'affichage montre une **paire de LEDs alternantes** plutôt que le motif de rose des vents, (3) La base de données d'obstacles doit être mise à jour régulièrement car elle peut ne pas inclure les structures les plus récentes, (4) Les avertissements supposent un vol en ligne droite et peuvent disparaître en virage même si la menace demeure, (5) Tous les obstacles ne sont pas dans la base de données, donc le balayage visuel reste essentiel.

---

### Q4: What information does FLARM display in "Nearest-mode" and what are its limitations?

**A:** In Nearest-mode, FLARM displays the closest aircraft as a **green LED** (steady, not flashing) with **no audio warning** and **no distance information**. Limitations include: (1) Shows only the single nearest aircraft - other traffic may be present, (2) No range information - could be 100m or 2km away, (3) No altitude information in this mode - vertical separation is unknown, (4) Traffic indication does not replace visual lookout - not all aircraft have FLARM.

**DE:** Im Nearest-Modus zeigt FLARM das nächste Flugzeug als **grüne LED** (stetig, nicht blinkend) mit **keiner Audiowarnung** und **keiner Entfernungsinformation**. Einschränkungen umfassen: (1) Zeigt nur das einzelne nächste Flugzeug - anderer Verkehr kann vorhanden sein, (2) Keine Entfernungsinformation - könnte 100m oder 2km entfernt sein, (3) Keine Höheninformation in diesem Modus - vertikale Trennung ist unbekannt, (4) Verkehrsanzeige ersetzt nicht visuellen Ausguck - nicht alle Flugzeuge haben FLARM.

**FR:** En mode Nearest, FLARM affiche l'aéronef le plus proche comme une **LED verte** (constante, pas clignotante) sans **avertissement audio** et sans **information de distance**. Les limitations incluent: (1) Affiche seulement le seul aéronef le plus proche - d'autres trafics peuvent être présents, (2) Pas d'information de portée - pourrait être à 100m ou 2km, (3) Pas d'information d'altitude dans ce mode - la séparation verticale est inconnue, (4) L'indication de trafic ne remplace pas la surveillance visuelle - tous les aéronefs n'ont pas FLARM.

---

### Q5: If you see three rapidly flashing LEDs at the 12, 1, and 2 o'clock positions, what should you do?

**A:** Three rapidly flashing LEDs (6Hz) indicate an **IMMINENT THREAT** with only **6-8 seconds to collision**. The threat is directly ahead (centered at 1 o'clock). You must take **IMMEDIATE evasive action** - do NOT wait for visual contact. Appropriate actions: (1) Immediate turn away from the threat (turn left or right depending on circumstances), (2) If in a climb, consider pushing over to descend below the threat, (3) If appropriate, deploy spoilers to reduce speed and aid maneuvering, (4) After maneuver, visually clear the area and re-check FLARM, (5) Report the near-miss incident after landing.

**DE:** Drei schnell blinkende LEDs (6Hz) zeigen eine **UNMITTELBARE BEDROHUNG** mit nur **6-8 Sekunden bis zur Kollision** an. Die Bedrohung ist direkt voraus (zentriert bei 1 Uhr). Sie müssen **SOFORTIGE Ausweichmanöver** durchführen - warten Sie NICHT auf visuellen Kontakt. Geeignete Maßnahmen: (1) Sofortige Kurve weg von der Bedrohung (links oder rechts je nach Umständen), (2) Wenn im Steigflug, erwägen Sie, vorzudrücken, um unter der Bedrohung zu sinken, (3) Wenn angemessen, Bremsklappen ausfahren, um Geschwindigkeit zu reduzieren und Manövrieren zu unterstützen, (4) Nach dem Manöver visuell den Bereich freigeben und FLARM erneut prüfen, (5) Beinahe-Kollisionsvorfall nach der Landung melden.

**FR:** Trois LEDs clignotant rapidement (6Hz) indiquent une **MENACE IMMINENTE** avec seulement **6-8 secondes jusqu'à la collision**. La menace est directement devant (centrée à 1 heure). Vous devez prendre une **action d'évitement IMMÉDIATE** - n'attendez PAS le contact visuel. Actions appropriées: (1) Virage immédiat loin de la menace (tourner à gauche ou à droite selon les circonstances), (2) Si en montée, envisager de pousser pour descendre sous la menace, (3) Si approprié, sortir les aérofreins pour réduire la vitesse et aider la manœuvre, (4) Après la manœuvre, dégager visuellement la zone et revérifier FLARM, (5) Signaler l'incident de quasi-collision après l'atterrissage.

---

## External Resources / Ressources externes

### English Resources:
- [FLARM Official Website](https://flarm.com/) - Product information and firmware downloads
- [FLARM Technology White Paper](https://flarm.com/technology/) - Technical details of the system
- [OGN - Open Glider Network](https://www.glidernet.org/) - FLARM data sharing network
- [BGA FLARM Guide](https://www.gliding.co.uk/bgainfo/safety/flarm/) - British Gliding Association FLARM information
- [FLARM Shop](http://shop.flarm.com/) - Obstacle database and accessories

### German Resources:
- [FLARM Deutschland](https://flarm.de/) - Deutsche FLARM-Informationen
- [DAeC FLARM-Infos](https://www.daec.de/) - Deutscher Aero Club FLARM-Richtlinien
- [FLARM Obstacle Database](https://flarm.com/support/obstacle-database/) - Hindernisdatenbank-Updates

### French Resources:
- [FLARM Suisse](https://flarm.ch/) - Informations FLARM Suisse
- [FFVV FLARM](https://www.ffvv.org/) - Fédération Française de Vol à Voile
- [Base de données d'obstacles FLARM](https://flarm.com/fr/support/obstacle-database/) - Mises à jour de la base de données

---

## Summary / Zusammenfassung / Résumé

**EN:** FLARM is a collision avoidance system providing visual and audio warnings of threats. The system must be kept updated to function correctly. The 12-LED display shows traffic in a compass-rose pattern with threat levels indicated by flash rate: 2Hz (19-25s), 4Hz (14-18s), and 6Hz (6-8s). Vertical position is shown on a 4-LED vertical display. Obstacle warnings appear as toggling LEDs for obstacles straight ahead only. Nearest-mode shows the closest aircraft in green with no warnings. FLARM supplements but does not replace visual lookout - not all aircraft are FLARM-equipped.

**DE:** FLARM ist ein Kollisionsvermeidungssystem, das visuelle und akustische Warnungen vor Bedrohungen bietet. Das System muss aktualisiert werden, um korrekt zu funktionieren. Das 12-LED-Display zeigt Verkehr in einem Kompassrosen-Muster mit Bedrohungsstufen, die durch Blinkrate angezeigt werden: 2Hz (19-25s), 4Hz (14-18s) und 6Hz (6-8s). Die vertikale Position wird auf einem 4-LED-Vertikaldisplay angezeigt. Hindernisswarnungen erscheinen als alternierende LEDs nur für Hindernisse direkt voraus. Der Nearest-Modus zeigt das nächste Flugzeug in Grün ohne Warnungen. FLARM ergänzt, ersetzt aber nicht den visuellen Ausguck - nicht alle Flugzeuge sind FLARM-ausgestattet.

**FR:** FLARM est un système d'évitement de collision fournissant des avertissements visuels et sonores de menaces. Le système doit être maintenu à jour pour fonctionner correctement. L'affichage à 12 LED montre le trafic dans un motif de rose des vents avec des niveaux de menace indiqués par le taux de clignotement: 2Hz (19-25s), 4Hz (14-18s) et 6Hz (6-8s). La position verticale est affichée sur un affichage vertical à 4 LED. Les avertissements d'obstacles apparaissent comme des LEDs alternantes uniquement pour les obstacles directement devant. Le mode Nearest montre l'aéronef le plus proche en vert sans avertissements. FLARM complète mais ne remplace pas la surveillance visuelle - tous les aéronefs ne sont pas équipés FLARM.

---

## Related Topics

FLARM electronic collision avoidance complements visual surveillance and traffic management:

- [10-1: Airspace Surveillance](./10-1-airspace-surveillance.md) - Visual scanning techniques remain primary; FLARM provides supplementary awareness
- [17-1: Air Traffic Priorities](./17-1-air-traffic-priorities.md) - Right-of-way rules apply even when FLARM detects conflicting traffic
- [01-1: Wake Turbulence](./01-1-wake-turbulence.md) - FLARM helps maintain separation from towplanes and other aircraft generating wake
- [28-1: Airspace Tactics](./28-1-airspace-tactics.md) - Strategic use of FLARM information for airspace management

---

**Keywords/Mots-clés/Schlüsselwörter:** FLARM, collision avoidance, LED display, threat levels, obstacle warning, nearest mode, software update, compass rose, peripheral vision, traffic indication, Kollisionsvermeidung, avertissement de collision, système d'alerte, indicateurs LED, base de données d'obstacles
