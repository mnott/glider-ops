# 22. Wind Gradient Effects / Gradient de Vent / Windgradient

**Reference:** PDF Part 3, Pages 120-122 (Sections 22.1-22.3)

## Introduction / Einführung

Wind gradient is one of the most dangerous phenomena affecting gliders during approach and landing. Understanding this effect is **critical for safe operations**, especially when landing with headwinds. The wind gradient effect causes your **indicated airspeed to drop** as you descend through the boundary layer near the ground, potentially bringing you dangerously close to stall speed at low altitude where recovery is impossible.

This topic explains the physics behind wind gradient, provides practical calculations showing the danger, and demonstrates why proper speed management during final approach is a matter of **life and death**.

**Abbreviations explained:**
- **IAS** = Indicated Airspeed (vitesse indiquée, angezeigte Geschwindigkeit) - what your airspeed indicator shows
- **GS** = Ground Speed (vitesse sol, Geschwindigkeit über Grund) - your actual speed over the ground
- **AGL** = Above Ground Level (au-dessus du sol, über Grund)
- **Vstall** = Stall Speed (vitesse de décrochage, Überziehgeschwindigkeit) - minimum flying speed
- **kt** = knots (1 kt = 1.852 km/h)

---

## Section 22.1: What is Wind Gradient and Why Does It Occur?

**Reference:** PDF Part 3, Page 120, Section 22.1

### The Physics of Wind Gradient

Wind gradient (gradient de vent, Windgradient) refers to the **variation in wind speed with altitude**, particularly near the ground. This phenomenon occurs due to **friction** between the moving air mass and the Earth's surface.

**Key principle:** The wind speed increases with altitude above the ground, following this pattern:

| Altitude AGL | Approximate Wind Speed |
|-------------|------------------------|
| Ground level (0m) | ~0% of gradient wind (nearly calm) |
| 10m AGL | ~30-50% of gradient wind |
| 50m AGL | ~70-80% of gradient wind |
| 100m AGL | ~85-95% of gradient wind |
| 500m+ AGL | ~100% of gradient wind (full speed) |

### Why This Matters for Glider Pilots

When you're on final approach with a **headwind**, you're maintaining a certain IAS by flying into the wind. As you descend:

1. **The headwind decreases** due to ground friction
2. **Your ground speed increases** (less headwind resistance)
3. **But your IAS drops** because there's less relative wind
4. **You can approach stall speed** without realizing it

This is **extremely dangerous** because:
- You're already at low altitude (no room for recovery)
- The effect happens gradually (difficult to perceive)
- If you stall at 20m AGL, you will crash before recovering

### Visual Representation

```
500m AGL:  Wind = 40 km/h  ←←←←←←←  (Full headwind)
200m AGL:  Wind = 35 km/h  ←←←←←    (Gradient begins)
100m AGL:  Wind = 30 km/h  ←←←←     (Noticeable effect)
 50m AGL:  Wind = 20 km/h  ←←←      (Dangerous zone!)
 20m AGL:  Wind = 10 km/h  ←←       (Critical - stall risk!)
Ground:     Wind = 0 km/h            (Nearly calm)

             ✈️ Glider descending through gradient
```

### External Factors Affecting Wind Gradient

The strength of the wind gradient effect depends on:

1. **Surface roughness:**
   - Smooth surfaces (water, flat fields): weaker gradient
   - Rough surfaces (forest, buildings, mountains): stronger gradient

2. **Wind strength:**
   - Stronger winds create more pronounced gradients

3. **Atmospheric stability:**
   - Stable conditions: stronger gradients
   - Unstable/turbulent conditions: weaker but less predictable gradients

4. **Time of day:**
   - Morning/evening: stronger gradients (stable air)
   - Midday: weaker gradients (thermal mixing)

---

## Section 22.2: Practical Landing Example with Calculations

**Reference:** PDF Part 3, Pages 120-121, Section 22.2

### The Scenario

Let's analyze a realistic landing scenario that demonstrates the **danger** of wind gradient:

**Initial conditions at 200m AGL:**
- **IAS:** 90 km/h (you're flying at this speed)
- **Headwind:** 40 km/h (strong headwind component)
- **Ground Speed:** 90 - 40 = **50 km/h**
- **Vstall (ASK-21):** approximately 65 km/h

**Your safety margin:** 90 km/h IAS - 65 km/h Vstall = **25 km/h above stall** ✅ (Safe)

### What Happens During Descent

As you descend through the gradient:

**At 50m AGL (approaching threshold):**
- **Headwind reduces to:** ~20 km/h (gradient effect)
- **Your ground speed increases to:** ~70 km/h
- **But your IAS drops to:** ~85 km/h (because headwind decreased)

**At 20m AGL (over threshold):**
- **Headwind reduces to:** ~10 km/h (strong gradient effect)
- **Your ground speed increases to:** ~80 km/h
- **Your IAS drops to:** ~**75 km/h** ⚠️

**Your new safety margin:** 75 km/h IAS - 65 km/h Vstall = **only 10 km/h above stall!** ⚠️

### The Critical Danger

You've lost **15 km/h of IAS** (90 → 75 km/h) just by descending through the wind gradient, even though you didn't change your pitch attitude!

**If you don't compensate by:**
1. Increasing your approach speed at altitude (add +10 km/h minimum)
2. Pushing the stick forward slightly as you descend
3. Monitoring your airspeed indicator constantly

**You risk stalling at 20m AGL** where recovery is impossible!

### The Calculation Explained

The relationship between IAS, wind, and ground speed:

```
Ground Speed (GS) = IAS ± Wind
(+ for tailwind, - for headwind)

At 200m AGL:
GS = 90 km/h - 40 km/h = 50 km/h

At 20m AGL (wind reduced to 10 km/h):
If you maintain same GS of 80 km/h:
IAS = GS + Headwind = 80 + 10 = 90 km/h (you'd need to speed up)

But if you don't compensate:
The aircraft naturally tries to maintain pitch attitude
This causes IAS to drop as headwind decreases
Result: IAS drops to ~75 km/h (dangerous!)
```

### Recommended Approach Speed Corrections

**For headwind landings, add to your normal approach speed:**

| Headwind Strength | Additional Speed |
|-------------------|------------------|
| 10-15 km/h | +5 km/h |
| 15-25 km/h | +10 km/h |
| 25-35 km/h | +15 km/h |
| 35+ km/h | +20 km/h (half the headwind) |

**Example for ASK-21:**
- Normal approach speed: 85 km/h
- With 40 km/h headwind: 85 + 20 = **105 km/h IAS** on final at 200m AGL
- This gives you margin for the gradient effect reducing your IAS by 15 km/h

---

## Section 22.3: Extreme Example - Zero Finesse Scenario

**Reference:** PDF Part 3, Page 122, Section 22.3

### The Thought Experiment

To truly understand the dramatic effect of wind gradient, consider this extreme theoretical scenario:

**Conditions:**
- **IAS:** 100 km/h
- **Headwind:** 100 km/h (hurricane-force winds)
- **Ground Speed:** 100 - 100 = **0 km/h** (you're hovering over the ground!)

**Your glide ratio (finesse):**
- Horizontal distance covered: **ZERO**
- Vertical distance descended: still descending normally
- **Finesse = 0/1 = 0** (infinite sink rate relative to ground)

### What This Demonstrates

Even though you're flying at a normal IAS of 100 km/h with normal glide performance in the air mass:

1. **You're not moving forward over the ground** (0 km/h GS)
2. **You're descending straight down** relative to ground features
3. **You cannot reach any landing area** ahead of you
4. **Your only option:** turn 180° and land downwind

### Practical Implications

While 100 km/h headwinds are unrealistic for glider operations, this demonstrates the principle:

**Strong headwinds dramatically reduce your effective finesse over the ground:**

| Headwind | IAS | Ground Speed | Effective Finesse Loss |
|----------|-----|--------------|------------------------|
| 0 km/h | 100 km/h | 100 km/h | 0% (finesse ~40) |
| 20 km/h | 100 km/h | 80 km/h | 20% (finesse ~32) |
| 40 km/h | 100 km/h | 60 km/h | 40% (finesse ~24) |
| 60 km/h | 100 km/h | 40 km/h | 60% (finesse ~16) |
| 80 km/h | 100 km/h | 20 km/h | 80% (finesse ~8) |
| 100 km/h | 100 km/h | 0 km/h | 100% (finesse = 0!) |

### Why This Is Critical for Decision-Making

When approaching to land with strong headwinds:

1. **Your glide performance over the ground is severely degraded**
2. **You need more altitude** to reach the same ground distance
3. **If wind gradient reduces your headwind near the ground:**
   - Your ground speed increases
   - Your IAS decreases
   - You risk stalling at low altitude
4. **Always maintain extra speed margin** (half the headwind component minimum)

**Remember:** Wind gradient doesn't just reduce your safety margin—it can reduce your effective glide ratio to nearly zero in extreme headwinds, making it impossible to reach your intended landing area!

---

## Questions / Fragen / Questions

### Q1: What causes wind gradient near the ground?

**A:** Wind gradient is caused by **friction** between the moving air mass and the Earth's surface. The friction slows down the air closest to the ground, while air higher up moves faster. This creates a gradient where wind speed increases with altitude, particularly in the lowest 100-200 meters AGL. The roughness of the surface (smooth fields vs. forests) affects the strength of this gradient.

**DE:** Der Windgradient wird durch **Reibung** zwischen der sich bewegenden Luftmasse und der Erdoberfläche verursacht. Die Reibung verlangsamt die bodennahe Luft, während die Luft in größerer Höhe schneller strömt. Dies erzeugt einen Gradienten, bei dem die Windgeschwindigkeit mit der Höhe zunimmt, besonders in den untersten 100-200 Metern über Grund.

**FR:** Le gradient de vent est causé par le **frottement** entre la masse d'air en mouvement et la surface terrestre. Le frottement ralentit l'air proche du sol, tandis que l'air en altitude se déplace plus rapidement. Cela crée un gradient où la vitesse du vent augmente avec l'altitude, particulièrement dans les 100-200 mètres les plus bas au-dessus du sol.

---

### Q2: In the practical example (Section 22.2), you start at 200m AGL with 90 km/h IAS and 40 km/h headwind. What is your IAS at 20m AGL if you don't compensate?

**A:** Your IAS drops to approximately **75 km/h** at 20m AGL. This happens because the headwind decreases from 40 km/h to only 10 km/h due to ground friction (wind gradient). Your ground speed increases, but your indicated airspeed decreases. This represents a **15 km/h loss of IAS**, reducing your safety margin from 25 km/h above stall to only 10 km/h—a dangerous situation at low altitude!

**DE:** Die angezeigte Geschwindigkeit sinkt auf etwa **75 km/h** in 20m über Grund. Dies geschieht, weil der Gegenwind durch Bodenreibung (Windgradient) von 40 km/h auf nur 10 km/h abnimmt. Die Geschwindigkeit über Grund steigt, aber die angezeigte Geschwindigkeit sinkt. Dies bedeutet einen **Verlust von 15 km/h IAS**, wodurch die Sicherheitsmarge von 25 km/h über Überziehgeschwindigkeit auf nur 10 km/h reduziert wird—eine gefährliche Situation in niedriger Höhe!

**FR:** La vitesse indiquée chute à environ **75 km/h** à 20m au-dessus du sol. Cela se produit parce que le vent contraire diminue de 40 km/h à seulement 10 km/h à cause du frottement au sol (gradient de vent). La vitesse sol augmente, mais la vitesse indiquée diminue. Cela représente une **perte de 15 km/h IAS**, réduisant la marge de sécurité de 25 km/h au-dessus du décrochage à seulement 10 km/h—une situation dangereuse à basse altitude!

---

### Q3: How much additional speed should you add to your approach speed when landing with a 40 km/h headwind?

**A:** You should add approximately **+20 km/h** to your normal approach speed (roughly **half the headwind component**). For an ASK-21 with normal approach speed of 85 km/h, this means flying at **105 km/h IAS** on final approach at 200m AGL. This extra speed provides a safety margin that compensates for the 15-20 km/h loss of IAS you'll experience descending through the wind gradient. Without this compensation, you could approach stall speed at low altitude where recovery is impossible.

**DE:** Man sollte etwa **+20 km/h** zur normalen Anfluggeschwindigkeit hinzufügen (ungefähr **die Hälfte der Gegenwindkomponente**). Für eine ASK-21 mit normaler Anfluggeschwindigkeit von 85 km/h bedeutet dies **105 km/h IAS** im Endanflug in 200m über Grund. Diese zusätzliche Geschwindigkeit bietet eine Sicherheitsmarge, die den Verlust von 15-20 km/h IAS kompensiert, den man beim Sinken durch den Windgradienten erfährt.

**FR:** Il faut ajouter environ **+20 km/h** à la vitesse d'approche normale (environ **la moitié de la composante de vent contraire**). Pour un ASK-21 avec vitesse d'approche normale de 85 km/h, cela signifie voler à **105 km/h IAS** en finale à 200m au-dessus du sol. Cette vitesse supplémentaire fournit une marge de sécurité qui compense la perte de 15-20 km/h IAS que vous subirez en descendant à travers le gradient de vent.

---

### Q4: In the extreme example (Section 22.3), what happens to your glide ratio (finesse) if you fly at 100 km/h IAS with a 100 km/h headwind?

**A:** Your effective glide ratio becomes **ZERO** (finesse = 0). Even though you're flying at normal IAS with normal aerodynamic performance, your ground speed is 0 km/h (100 km/h IAS - 100 km/h headwind = 0). You're essentially **hovering over the ground** while descending, meaning you cover zero horizontal distance while losing altitude. You cannot reach any landing area ahead of you—your only option would be to turn 180° and land downwind. This extreme example demonstrates that **strong headwinds dramatically reduce your effective glide performance over the ground**.

**DE:** Die effektive Gleitzahl wird **NULL** (Finesse = 0). Obwohl man mit normaler IAS und normaler aerodynamischer Leistung fliegt, ist die Geschwindigkeit über Grund 0 km/h (100 km/h IAS - 100 km/h Gegenwind = 0). Man **schwebt praktisch über dem Boden** während man sinkt, was bedeutet, dass man keine horizontale Strecke zurücklegt während man Höhe verliert. Man kann kein Landefeld vor sich erreichen—die einzige Option wäre eine 180°-Wende und Rückenwindlandung.

**FR:** Le taux de finesse effectif devient **ZÉRO** (finesse = 0). Bien que vous voliez à une IAS normale avec des performances aérodynamiques normales, votre vitesse sol est de 0 km/h (100 km/h IAS - 100 km/h vent contraire = 0). Vous êtes essentiellement en **vol stationnaire au-dessus du sol** tout en descendant, ce qui signifie que vous ne parcourez aucune distance horizontale tout en perdant de l'altitude. Vous ne pouvez atteindre aucune zone d'atterrissage devant vous—votre seule option serait de faire demi-tour à 180° et d'atterrir vent arrière.

---

### Q5: At what altitude range is wind gradient most pronounced and most dangerous for landing gliders?

**A:** Wind gradient is most pronounced and dangerous in the **lowest 100m AGL**, with the critical zone being the **last 50m AGL** during final approach and landing. This is where the wind speed drops most rapidly from the gradient wind aloft to near-calm conditions at ground level. The danger is greatest here because:

1. You're at very low altitude (no room for recovery if you stall)
2. The IAS drop happens gradually and may not be immediately noticeable
3. You're focused on landing tasks (threshold, lineup, flare) and may not monitor airspeed closely
4. Any stall at this altitude is likely fatal

Always maintain **extra speed margin** throughout this critical altitude band, especially in final approach from 100m down to flare.

**DE:** Der Windgradient ist am stärksten und gefährlichsten in den **untersten 100m über Grund**, wobei die kritische Zone die **letzten 50m über Grund** während des Endanflugs und der Landung ist. Hier fällt die Windgeschwindigkeit am schnellsten vom Gradientwind in der Höhe auf nahezu Windstille am Boden. Die Gefahr ist hier am größten, weil man in sehr niedriger Höhe ist (keine Möglichkeit zur Erholung bei Überziehen), der IAS-Abfall allmählich erfolgt und möglicherweise nicht sofort bemerkt wird, und ein Überziehen in dieser Höhe wahrscheinlich tödlich ist.

**FR:** Le gradient de vent est le plus prononcé et dangereux dans les **100m AGL les plus bas**, avec la zone critique étant les **derniers 50m AGL** pendant l'approche finale et l'atterrissage. C'est là que la vitesse du vent chute le plus rapidement du vent de gradient en altitude aux conditions presque calmes au niveau du sol. Le danger est le plus grand ici car vous êtes à très basse altitude (aucune marge pour récupérer d'un décrochage), la chute d'IAS se produit graduellement et peut ne pas être immédiatement perceptible, et tout décrochage à cette altitude est probablement fatal.

---

### Q6: Why does your IAS decrease when descending through a wind gradient during a headwind landing?

**A:** Your IAS decreases because the **headwind component reduces** as you descend through the gradient. Here's why:

**Physics explanation:**
- IAS (Indicated Airspeed) measures the **relative wind** over your wings
- When flying into a headwind, part of your IAS comes from the headwind itself
- As you descend, ground friction reduces the headwind (gradient effect)
- With less headwind, there's less relative wind over your wings
- Therefore, your IAS drops even if you maintain the same pitch attitude

**Example:**
- At 200m AGL: 90 km/h IAS with 40 km/h headwind
- At 20m AGL: headwind drops to 10 km/h (30 km/h reduction)
- Your IAS drops by ~15 km/h to 75 km/h (dangerous!)

This is why you must **add speed for headwind** and **push forward** slightly as you descend through the gradient to maintain safe IAS.

**DE:** Die IAS nimmt ab, weil die **Gegenwindkomponente** beim Sinken durch den Gradienten abnimmt. Die IAS misst den **relativen Wind** über den Tragflächen. Beim Fliegen gegen den Wind kommt ein Teil der IAS vom Gegenwind selbst. Beim Sinken reduziert Bodenreibung den Gegenwind (Gradienteffekt). Mit weniger Gegenwind gibt es weniger relativen Wind über den Tragflächen, daher sinkt die IAS, selbst wenn man die gleiche Fluglage beibehält.

**FR:** La IAS diminue parce que la **composante de vent contraire se réduit** en descendant à travers le gradient. La IAS mesure le **vent relatif** sur les ailes. En volant contre le vent, une partie de la IAS provient du vent contraire lui-même. En descendant, le frottement au sol réduit le vent contraire (effet de gradient). Avec moins de vent contraire, il y a moins de vent relatif sur les ailes, donc la IAS chute même si on maintient la même assiette.

---

### Q7: If you're approaching with a 30 km/h headwind and your normal approach speed is 90 km/h, what should your IAS be on final approach at 200m AGL?

**A:** Your IAS on final approach should be approximately **105 km/h**. Calculation:

**Rule of thumb:** Add approximately **half the headwind component** to your normal approach speed.

- Normal approach speed: 90 km/h
- Headwind component: 30 km/h
- Additional speed required: 30 ÷ 2 = +15 km/h
- **Target IAS: 90 + 15 = 105 km/h**

Alternative using the graduated scale from Section 22.2:
- For 25-35 km/h headwind: add +15 km/h
- Target IAS: 90 + 15 = 105 km/h ✓

This extra 15 km/h provides the safety margin needed to compensate for the IAS loss (approximately 10-12 km/h) you'll experience descending through the wind gradient from 200m AGL to ground level. Without this compensation, you could end up dangerously close to stall speed at low altitude.

**DE:** Die IAS im Endanflug sollte etwa **105 km/h** betragen. Berechnung: Normale Anfluggeschwindigkeit (90 km/h) + halbe Gegenwindkomponente (30 ÷ 2 = 15 km/h) = 105 km/h. Diese zusätzlichen 15 km/h bieten die Sicherheitsmarge, die benötigt wird, um den IAS-Verlust (etwa 10-12 km/h) zu kompensieren, den man beim Sinken durch den Windgradienten von 200m bis zum Boden erfährt.

**FR:** La IAS en approche finale devrait être environ **105 km/h**. Calcul: Vitesse d'approche normale (90 km/h) + moitié de la composante de vent contraire (30 ÷ 2 = 15 km/h) = 105 km/h. Ces 15 km/h supplémentaires fournissent la marge de sécurité nécessaire pour compenser la perte d'IAS (environ 10-12 km/h) que vous subirez en descendant à travers le gradient de vent de 200m jusqu'au sol.

---

## External Resources / Ressources externes

### English Resources:
- [Wind Gradient Effect - Wikipedia](https://en.wikipedia.org/wiki/Wind_gradient) - Comprehensive explanation of wind gradient physics
- [FAA: Wind Shear and Wind Gradient](https://www.faa.gov/regulations_policies/handbooks_manuals/aviation/phak/media/09_phak_ch7.pdf) - Pilot's Handbook Chapter 7, pages on wind gradient
- [BGA: Wind Gradient Awareness](https://members.gliding.co.uk/library/safety-and-training/) - British Gliding Association safety articles
- [ASI Safety: Wind Gradient Accidents](https://soaring.org/safety) - Aviation Safety Institute analysis of wind gradient accidents
- [Skybrary: Wind Shear](https://skybrary.aero/articles/wind-shear) - Aviation knowledge resource
- [OSTIV: Wind Gradient Studies](http://www.ostiv.org/) - Organization Scientifique et Technique Internationale du Vol à Voile
- [Low-Level Wind Shear - NTSB](https://www.ntsb.gov/) - Safety recommendations and accident reports

### German Resources:
- [Windgradient - Wikipedia](https://de.wikipedia.org/wiki/Windprofil) - Erklärung des Windprofils und Windgradienten
- [DAeC: Windgradient beim Endanflug](https://www.daec.de/) - Deutscher Aero Club Sicherheitshinweise
- [Segelflug Wiki: Windgradient](http://www.segelflug.de/wiki/) - Segelflug-spezifische Erklärungen
- [DHV: Sicherheit bei Wind](https://www.dhv.de/) - Deutscher Hängegleiterverband Sicherheitsinformationen
- [BWLV: Flugsicherheit](https://www.bwlv.de/) - Baden-Württembergischer Luftfahrtverband

### French Resources:
- [Gradient de vent - Wikipedia](https://fr.wikipedia.org/wiki/Gradient_de_vent) - Explication physique du gradient de vent
- [FFVV: Sécurité et gradient de vent](https://www.ffvv.org/) - Fédération Française de Vol à Voile articles de sécurité
- [Aéro-Club de France: Gradient de vent](https://aeroclub.com/) - Documentation technique
- [Météo-France: Vent et couche limite](https://meteofrance.fr/) - Explication météorologique de la couche limite atmosphérique
- [SESE: Rapports d'accidents](https://www.bfu.admin.ch/) - Service suisse d'enquête de sécurité, rapports en français
- [AéroThèque: Mécanique du vol](https://www.aerotheque.fr/) - Documentation technique en français

---

## Summary / Zusammenfassung / Résumé

**EN:** Wind gradient is the variation in wind speed with altitude caused by ground friction. It is most dangerous during headwind landings when descending through the lowest 100m AGL. The headwind decreases near the ground, causing your IAS to drop by 15-20 km/h even if you maintain the same pitch attitude. This can bring you dangerously close to stall speed at low altitude where recovery is impossible. **Always add extra speed for headwind landings** (approximately half the headwind component) and monitor your airspeed closely throughout the final approach. In extreme headwinds, your effective glide ratio over the ground can be severely degraded or even reduced to zero, making it impossible to reach your intended landing area. Wind gradient awareness and proper speed management are critical survival skills for safe glider operations.

**DE:** Der Windgradient ist die Änderung der Windgeschwindigkeit mit der Höhe, verursacht durch Bodenreibung. Er ist am gefährlichsten bei Gegenwindlandungen beim Sinken durch die untersten 100m über Grund. Der Gegenwind nimmt bodennah ab, wodurch die IAS um 15-20 km/h sinkt, selbst wenn man die gleiche Fluglage beibehält. Dies kann einen gefährlich nahe an die Überziehgeschwindigkeit in niedriger Höhe bringen, wo Erholung unmöglich ist. **Immer zusätzliche Geschwindigkeit für Gegenwindlandungen hinzufügen** (etwa die Hälfte der Gegenwindkomponente) und die Geschwindigkeit während des gesamten Endanflugs genau überwachen. Bei extremem Gegenwind kann die effektive Gleitzahl über Grund stark reduziert oder sogar auf Null reduziert werden. Windgradienten-Bewusstsein und richtige Geschwindigkeitsverwaltung sind kritische Überlebensfähigkeiten für sichere Segelflugoperationen.

**FR:** Le gradient de vent est la variation de la vitesse du vent avec l'altitude causée par le frottement au sol. Il est le plus dangereux lors des atterrissages par vent contraire en descendant à travers les 100m AGL les plus bas. Le vent contraire diminue près du sol, provoquant une chute de l'IAS de 15-20 km/h même si vous maintenez la même assiette. Cela peut vous amener dangereusement près de la vitesse de décrochage à basse altitude où la récupération est impossible. **Toujours ajouter de la vitesse supplémentaire pour les atterrissages par vent contraire** (environ la moitié de la composante de vent contraire) et surveiller votre vitesse de près tout au long de l'approche finale. En cas de vent contraire extrême, votre finesse effective au-dessus du sol peut être gravement dégradée ou même réduite à zéro. La conscience du gradient de vent et une gestion appropriée de la vitesse sont des compétences de survie critiques pour des opérations de vol à voile sûres.

---

## Related Topics

Wind gradient effects combine with other wind phenomena to create challenging conditions:

- [06-1: Winch Launch](./06-1-winch-launch.md) - Wind gradient particularly critical during steep winch launch climb and descent
- [12-1: Mountain Pass Strategy](./12-1-mountain-pass-strategy.md) - Downdrafts and rotors create extreme wind gradients near mountain terrain
- [16-1: Wind Direction Determination](./16-1-wind-direction-determination.md) - Understanding wind direction helps anticipate gradient effects
- [21-1: Stall/Spin Recovery](./21-1-stall-spin-recovery.md) - Wind gradient can induce inadvertent stalls during final approach

---

**Keywords/Mots-clés/Schlüsselwörter:** wind gradient, gradient de vent, Windgradient, boundary layer, couche limite, Grenzschicht, IAS loss, perte de vitesse, Geschwindigkeitsverlust, headwind landing, atterrissage vent contraire, Gegenwindlandung, approach speed, vitesse d'approche, Anfluggeschwindigkeit, stall margin, marge de décrochage, Überziehgeschwindigkeitsmarge, ground friction, frottement au sol, Bodenreibung, final approach, approche finale, Endanflug, low altitude hazard, danger à basse altitude, Gefahr in niedriger Höhe, glide ratio degradation, dégradation de la finesse, Gleitzahlverschlechterung
