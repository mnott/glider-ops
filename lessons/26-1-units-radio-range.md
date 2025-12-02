# 26. Unités en planeur, hauteur / Units in Gliding / Einheiten im Segelfliegen

**Reference:** PDF Part 3, Page 141 (Section 26.1)

## Introduction / Einführung

Understanding the different unit systems used in aviation is essential for glider pilots. While gliding typically uses metric units, powered aviation uses imperial units (feet, nautical miles). This knowledge is critical for radio communication, airspace management, and flight planning.

**Abbreviations:**
- **m** = mètre / meter / Meter
- **ft** = feet / pieds / Fuß (1 ft = 0.3048 m)
- **km** = kilomètre / kilometer / Kilometer
- **NM** = Nautical Miles / Milles nautiques / Seemeilen (1 NM = 1.852 km)
- **SM** = Statute Miles (USA) / Milles terrestres / Landmeilen (1 SM = 1.609 km)
- **FL** = Flight Level / Niveau de vol / Flughöhe
- **AGL** = Above Ground Level / Au-dessus du sol / Über Grund

## 26.1 Unités en planeur, hauteur / Units for Altitude

[Reference: PDF Part 3, Page 141]

### Gliding Units vs. Powered Aviation

**Gliding (Gliders):**
- Altitude: **meters [m]**
- Distance: **kilometers [km]**

**Powered Aviation:**
- Altitude: **feet [ft]**
- Distance: **Nautical Miles [NM]** or **Statute Miles [SM]** (USA only)

### Conversion Formulas

#### Altitude Conversions:
- **1 ft = 0.3048 m**
- **1 m = 3.281 ft**

**Example:** Convert 3050 m to feet:
```
3050 m ÷ 0.3048 = 10,000 ft
```

#### Distance Conversions:
- **1 NM = 1.852 km**
- **1 km = 0.540 NM**
- **1 SM = 1.609 km** (USA only)

### Flight Levels (FL)

Flight levels are expressed in hundreds of feet above the standard pressure datum (1013.25 hPa).

**Examples:**
- FL 100 = 10,000 ft
- FL 195 = 19,500 ft
- FL 065 = 6,500 ft

**Conversion from meters to FL:**
```
Altitude [m] ÷ 0.3048 = feet
feet ÷ 100 = FL
```

**Example:**
```
3050 m ÷ 0.3048 = 10,000 ft → FL 100
```

## Radio Range Calculation / Portée radio

[Reference: PDF Part 3, Page 141]

### Radio Line-of-Sight Formula

The range of VHF radio communication depends on your altitude. The higher you fly, the further you can communicate.

**Formula:**
```
Portée [NM] = 1.25 × √FL
```

Where:
- **Portée** = Range in Nautical Miles
- **FL** = Flight Level (in hundreds of feet)

**Simplified Formula:**
```
Range [NM] = 1.25 × √FL
```

### Practical Example

**Question:** What is your radio range when flying at 3050 m?

**Solution:**

**Step 1:** Convert altitude to Flight Level
```
3050 m ÷ 0.3048 = 10,000 ft
10,000 ft = FL 100
```

**Step 2:** Calculate range in Nautical Miles
```
Range = 1.25 × √FL
Range = 1.25 × √100
Range = 1.25 × 10
Range = 12.5 NM
```

**Step 3:** Convert to kilometers (optional)
```
12.5 NM × 1.852 = 23.15 km
```

**Answer:** At 3050 m (FL 100), your radio range is approximately **12.5 NM** or **23 km**.

### Why Altitude Affects Radio Range

VHF radio waves travel in straight lines (line-of-sight). The curvature of the Earth limits how far radio signals can travel. By flying higher, you increase your line-of-sight distance to ground stations and other aircraft.

**Key Points:**
- Radio communication requires **direct line of sight**
- The higher you fly, the greater the range
- Mountains and terrain can block radio signals
- This formula assumes **flat terrain** and **ideal conditions**

## Conversion Table / Tableau de conversion

| Meters (m) | Feet (ft) | Flight Level (FL) | Radio Range (NM) | Radio Range (km) |
|------------|-----------|-------------------|------------------|------------------|
| 305        | 1,000     | FL 010            | 3.95 NM          | 7.3 km           |
| 610        | 2,000     | FL 020            | 5.59 NM          | 10.4 km          |
| 915        | 3,000     | FL 030            | 6.85 NM          | 12.7 km          |
| 1,525      | 5,000     | FL 050            | 8.84 NM          | 16.4 km          |
| 2,286      | 7,500     | FL 075            | 10.83 NM         | 20.1 km          |
| 3,050      | 10,000    | FL 100            | 12.5 NM          | 23.2 km          |
| 4,575      | 15,000    | FL 150            | 15.31 NM         | 28.4 km          |
| 6,100      | 20,000    | FL 200            | 17.68 NM         | 32.7 km          |

## Practical Applications / Applications pratiques

### 1. Airspace Management

When flying near controlled airspace (CTR, TMA), you need to understand altitude limits expressed in feet:

**Example:**
- TMA Emmen 2: Lower limit is **3,500 ft** (north of the line)
- Convert to meters: 3,500 ft × 0.3048 = **1,067 m**

### 2. Cross-Country Flight Planning

When planning a cross-country flight and communicating with powered aircraft or ATC:

**Example:**
- You're at 2,500 m and want to report your altitude
- Convert: 2,500 m ÷ 0.3048 = 8,202 ft ≈ **FL 082**

### 3. Radio Communication Range

Before departing on a cross-country flight, calculate your expected radio range:

**Example:**
- You plan to fly at 1,800 m
- 1,800 m ÷ 0.3048 = 5,905 ft ≈ FL 059
- Radio range: 1.25 × √59 ≈ 1.25 × 7.68 ≈ **9.6 NM** ≈ **18 km**

### 4. International Operations

When flying near borders or international airspace:
- France, Germany, Austria use **feet** for altitude
- Switzerland uses **meters** for gliders but **feet** for controlled airspace
- Always clarify which units are being used during radio communication

## Safety Considerations / Considérations de sécurité

### Unit Confusion Risks

**Critical Safety Issue:** Confusion between meters and feet has caused serious incidents!

**Example of Dangerous Confusion:**
- Pilot thinks "3,500" means 3,500 meters
- ATC means 3,500 feet (1,067 meters)
- Result: Pilot flies 2,400 meters too high and violates airspace!

**Prevention:**
1. **Always clarify units** during radio communication
2. **Know the local standard** (meters or feet)
3. **Carry a conversion card** in the cockpit
4. **Double-check calculations** before entering controlled airspace
5. **Use altimeter correctly** (QNH, QFE, or standard setting)

### Communication Best Practices

**When communicating altitude:**
- State both units if any doubt exists
- Example: "HB-1630, altitude 2,500 meters, approximately FL 082"
- Listen carefully to ATC instructions
- Read back altitude clearances to confirm understanding

## Questions / Fragen / Questions

### Q1: What are the standard altitude units in gliding and powered aviation?

**A:** Gliding uses **meters (m)**, while powered aviation uses **feet (ft)**. Flight levels (FL) are always in hundreds of feet. This difference is important for radio communication and airspace management.

**DE:** Segelflug verwendet **Meter (m)**, während Motorflug **Fuß (ft)** verwendet. Flughöhen (FL) sind immer in Hunderten von Fuß. Dieser Unterschied ist wichtig für Funkverkehr und Luftraummanagement.

**FR:** Le vol à voile utilise des **mètres (m)**, tandis que l'aviation motorisée utilise des **pieds (ft)**. Les niveaux de vol (FL) sont toujours en centaines de pieds. Cette différence est importante pour la communication radio et la gestion de l'espace aérien.

### Q2: Convert 3,050 meters to feet and flight level.

**A:** 3,050 m ÷ 0.3048 = **10,000 ft** = **FL 100**

**DE:** 3.050 m ÷ 0,3048 = **10.000 ft** = **FL 100**

**FR:** 3.050 m ÷ 0,3048 = **10.000 ft** = **FL 100**

### Q3: What is the radio range when flying at 3,050 meters altitude?

**A:** First convert to FL: 3,050 m = FL 100. Then calculate: Range = 1.25 × √100 = 1.25 × 10 = **12.5 NM** = **23.2 km**. This is the line-of-sight range to a ground station in ideal conditions.

**DE:** Zuerst in FL umrechnen: 3.050 m = FL 100. Dann berechnen: Reichweite = 1,25 × √100 = 1,25 × 10 = **12,5 NM** = **23,2 km**. Dies ist die Sichtlinie zur Bodenstation unter idealen Bedingungen.

**FR:** D'abord convertir en FL : 3.050 m = FL 100. Puis calculer : Portée = 1,25 × √100 = 1,25 × 10 = **12,5 NM** = **23,2 km**. C'est la portée en ligne de vue vers une station au sol dans des conditions idéales.

### Q4: What are the distance units used in gliding vs. powered aviation?

**A:** Gliding uses **kilometers (km)**, powered aviation uses **Nautical Miles (NM)**, and USA aviation also uses **Statute Miles (SM)**. Conversions: 1 NM = 1.852 km, 1 SM = 1.609 km.

**DE:** Segelflug verwendet **Kilometer (km)**, Motorflug verwendet **Seemeilen (NM)**, und USA-Luftfahrt verwendet auch **Landmeilen (SM)**. Umrechnungen: 1 NM = 1,852 km, 1 SM = 1,609 km.

**FR:** Le vol à voile utilise des **kilomètres (km)**, l'aviation motorisée utilise des **Milles nautiques (NM)**, et l'aviation américaine utilise aussi des **Milles terrestres (SM)**. Conversions : 1 NM = 1,852 km, 1 SM = 1,609 km.

### Q5: Why does radio range increase with altitude?

**A:** VHF radio waves travel in straight lines (line-of-sight). Higher altitude increases the geometric horizon distance. The formula Range = 1.25 × √FL accounts for Earth's curvature. At FL 100 (10,000 ft), you can communicate about 23 km, while at FL 200 you can reach about 33 km.

**DE:** VHF-Funkwellen verlaufen geradlinig (Sichtlinie). Höhere Flughöhe erhöht die geometrische Horizontdistanz. Die Formel Reichweite = 1,25 × √FL berücksichtigt die Erdkrümmung. Bei FL 100 (10.000 ft) können Sie etwa 23 km kommunizieren, während Sie bei FL 200 etwa 33 km erreichen können.

**FR:** Les ondes radio VHF voyagent en ligne droite (ligne de vue). Une altitude plus élevée augmente la distance géométrique à l'horizon. La formule Portée = 1,25 × √FL tient compte de la courbure terrestre. À FL 100 (10.000 ft), vous pouvez communiquer environ 23 km, tandis qu'à FL 200 vous pouvez atteindre environ 33 km.

### Q6: If you're flying at 1,800 m and need to report your altitude to ATC, what flight level should you report?

**A:** Convert to feet: 1,800 m ÷ 0.3048 = 5,905 ft ≈ 5,900 ft. Report as **"FL 059"** or **"five thousand nine hundred feet"**. Always round to the nearest 100 feet for flight levels.

**DE:** In Fuß umrechnen: 1.800 m ÷ 0,3048 = 5.905 ft ≈ 5.900 ft. Melden als **"FL 059"** oder **"fünftausendneunhundert Fuß"**. Immer auf die nächsten 100 Fuß für Flughöhen runden.

**FR:** Convertir en pieds : 1.800 m ÷ 0,3048 = 5.905 ft ≈ 5.900 ft. Signaler comme **"FL 059"** ou **"cinq mille neuf cents pieds"**. Toujours arrondir aux 100 pieds les plus proches pour les niveaux de vol.

### Q7: What is the most common cause of altitude-related airspace violations?

**A:** **Confusion between meters and feet!** Pilots think an altitude restriction in feet is in meters, or vice versa. Always clarify units during radio communication. For example, if ATC says "3,500", ask: "Confirm 3,500 feet or meters?" This prevents serious airspace violations.

**DE:** **Verwechslung zwischen Metern und Fuß!** Piloten denken, eine Höhenbeschränkung in Fuß sei in Metern, oder umgekehrt. Immer Einheiten beim Funkverkehr klären. Wenn ATC zum Beispiel "3.500" sagt, fragen: "Bestätigen Sie 3.500 Fuß oder Meter?" Dies verhindert schwere Luftraumverletzungen.

**FR:** **Confusion entre mètres et pieds !** Les pilotes pensent qu'une restriction d'altitude en pieds est en mètres, ou vice versa. Toujours clarifier les unités lors de la communication radio. Par exemple, si l'ATC dit "3.500", demander : "Confirmez 3.500 pieds ou mètres ?" Cela évite les violations graves de l'espace aérien.

## External Resources / Ressources externes

### English Resources:
- [FAA Unit Conversions](https://www.faa.gov/air_traffic/publications/atpubs/aim_html/chap4_section_4.html) - Official FAA guidance on units and conversions
- [ICAO Annex 5 - Units of Measurement](https://www.icao.int/safety/airnavigation/NationalityMarks/annexes_booklet_en.pdf) - International standards for aviation units
- [Radio Range Calculator](https://www.csgnetwork.com/vhflosdistcalc.html) - Online VHF range calculator
- [Flight Level Explained](https://en.wikipedia.org/wiki/Flight_level) - Wikipedia article on flight levels

### German Resources:
- [Einheiten in der Luftfahrt - DAeC](https://www.daec.de/sportarten/segelflug) - Deutscher Aero Club guidance
- [Luftfahrt-Einheiten](https://de.wikipedia.org/wiki/Flugh%C3%B6he) - Wikipedia Artikel über Flughöhe
- [VHF Funkreichweite](https://www.dhv.de) - DHV information on radio range

### French Resources:
- [Unités aéronautiques - FFVV](https://www.ffvv.org/fr/reglementation) - Fédération Française de Vol à Voile
- [Niveaux de vol](https://fr.wikipedia.org/wiki/Niveau_de_vol) - Article Wikipédia sur les niveaux de vol
- [Portée radio VHF](https://www.aerovfr.com/2019/10/radio-vhf-portee/) - Calcul de portée radio
- [Guide de conversion - Skyguide](https://www.skyguide.ch) - Conversions d'unités aéronautiques

## Summary / Zusammenfassung / Résumé

**EN:** Gliding uses meters for altitude and kilometers for distance, while powered aviation uses feet and nautical miles. Critical conversions: 1 ft = 0.3048 m, 1 NM = 1.852 km. Flight levels (FL) are expressed in hundreds of feet. Radio range increases with altitude according to the formula: Range [NM] = 1.25 × √FL. At FL 100 (3,050 m), radio range is about 12.5 NM (23 km). Always clarify units during radio communication to prevent dangerous airspace violations. Confusion between meters and feet is a common cause of incidents.

**DE:** Segelflug verwendet Meter für Höhe und Kilometer für Distanz, während Motorflug Fuß und Seemeilen verwendet. Kritische Umrechnungen: 1 ft = 0,3048 m, 1 NM = 1,852 km. Flughöhen (FL) werden in Hunderten von Fuß ausgedrückt. Die Funkreichweite steigt mit der Höhe gemäß der Formel: Reichweite [NM] = 1,25 × √FL. Bei FL 100 (3.050 m) beträgt die Funkreichweite etwa 12,5 NM (23 km). Immer Einheiten beim Funkverkehr klären, um gefährliche Luftraumverletzungen zu verhindern. Verwechslung zwischen Metern und Fuß ist eine häufige Ursache von Zwischenfällen.

**FR:** Le vol à voile utilise des mètres pour l'altitude et des kilomètres pour la distance, tandis que l'aviation motorisée utilise des pieds et des milles nautiques. Conversions critiques : 1 ft = 0,3048 m, 1 NM = 1,852 km. Les niveaux de vol (FL) sont exprimés en centaines de pieds. La portée radio augmente avec l'altitude selon la formule : Portée [NM] = 1,25 × √FL. À FL 100 (3.050 m), la portée radio est d'environ 12,5 NM (23 km). Toujours clarifier les unités lors de la communication radio pour éviter les violations dangereuses de l'espace aérien. La confusion entre mètres et pieds est une cause fréquente d'incidents.

---

## Related Topics

Unit conversions and radio procedures are fundamental to safe airspace operations:

- [15-2: Circuit Summary & Radio](./15-2-circuit-summary-radio.md) - Radio communication procedures require clear unit understanding
- [25-1: Weather Instruments](./25-1-weather-instruments.md) - Altimeter settings and flight level conversions
- [11-1: FLARM System](./11-1-flarm-system.md) - Electronic systems display altitude in various unit systems
- [10-1: Airspace Surveillance](./10-1-airspace-surveillance.md) - Coordination with other traffic requires common unit understanding

---

**Keywords/Mots-clés/Schlüsselwörter:** units, altitude, feet, meters, nautical miles, flight level, FL, radio range, VHF, line-of-sight, conversion, unités, hauteur, pieds, mètres, milles nautiques, niveau de vol, portée radio, Einheiten, Höhe, Fuß, Meter, Seemeilen, Flughöhe, Funkreichweite, airspace, communication, safety, sécurité, Sicherheit
