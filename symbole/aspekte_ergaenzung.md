# Aspektkatalog – Ergänzung v0.2

> Ergänzt den Aspektkatalog aus `10_recherche/H_symbole_icons.md` (Teil 4.4) um Aspekte, die der Vorzeige-Fall 05 braucht.
> Gleiches Format, gleicher Status: Jeder Eintrag ist ein **Vorschlag** und einzeln diskutierbar.
> `werkzeuge/gen_symbole.py` liest beide Dateien.
>
> Neue Diagrammkürzel: **FBR** Familienbrett · **BED** Bedingungsmodell (SORKC, Teufelskreis) · **MET** Metapherbild (Kawa) ·
> **RAU** Sozialraumkarte · **WOC** Wochenplan · **MAT** Prioritätenmatrix · **VER** Verlauf (Zeitreihe) · **BOG** Bogen/Fragebogen

##### ASP-value – Wert/Überzeugung · v0.1 · vorgeschlagen

**Bedeutung:** Was der Person wichtig ist (Fairness, Treue, Familie …), als Selbst- oder Fremdbeschreibung.  
**Alternativen:** als Treibholz im Kawa-Modell, als Knoten in der Ressourcenkarte.  
**Offene Fragen:** Gemeinsame Werteliste (z. B. nach Schwartz) oder frei formuliert?  

```yaml
id: ASP-value
version: '0.1'
status: vorgeschlagen
name: {de: Wert/Überzeugung, en: value/belief}
kernmodell: Assertion(property=prop.value)
anwendbar_auf: [BAS-person, BAS-value-node]
slot: node.badge.W
diagramme: {PRF: ●, RES: ●, MET: ○, ATM: ○}
herkunft: [Projekt]
```

##### ASP-trait – Persönlichkeitseigenschaft · v0.1 · vorgeschlagen

**Bedeutung:** Beschriebene Eigenschaft (neugierig, impulsiv, hilfsbereit) – immer mit Perspektive und Zeitraum, nie als festes Etikett.  
**Konflikte:** Gefahr der Etikettierung; deshalb nur mit statedBy/perspective anzeigen.  

```yaml
id: ASP-trait
version: '0.1'
status: vorgeschlagen
name: {de: Persönlichkeitseigenschaft, en: personality trait}
kernmodell: Assertion(property=prop.trait)
anwendbar_auf: [BAS-person, BAS-value-node]
slot: node.badge.W
diagramme: {PRF: ●, MET: ○}
herkunft: [Projekt]
```

##### ASP-inner-part – Innerer Anteil · v0.1 · vorgeschlagen

**Bedeutung:** Selbstbeschriebener innerer Anteil („der Wütende“, „der Beschützer“), z. B. Inneres Team nach Schulz von Thun.  
**Alternativen:** als OtherActor(kind=other.inner) mit eigenen Beziehungen, wenn Anteile untereinander dargestellt werden sollen.  

```yaml
id: ASP-inner-part
version: '0.1'
status: vorgeschlagen
name: {de: Innerer Anteil, en: inner part}
kernmodell: Assertion(property=prop.innerPart)
anwendbar_auf: [BAS-person, BAS-value-node]
slot: node.badge.W
diagramme: {PRF: ●, ATM: ○}
herkunft: [Schulz von Thun, Projekt]
```

##### ASP-mood – Stimmung (Zahl) · v0.1 · vorgeschlagen

**Bedeutung:** Stimmung 0–10 als wiederholte Messung (Stimmungstagebuch). Selbst- und Fremdeinschätzung sind getrennte Aussagen.  
**Konflikte:** Badge E ist mit „Gefühl“ geteilt; im Knoten nur der letzte Wert.  

```yaml
id: ASP-mood
version: '0.1'
status: vorgeschlagen
name: {de: Stimmung (Zahl), en: mood rating}
kernmodell: Assertion(property=prop.mood, valueNumber)
anwendbar_auf: [BAS-person]
slot: node.badge.E
diagramme: {PRF: ●, VER: ●, LBL: ○, MET: ○}
herkunft: [Projekt]
```

##### ASP-participation – Teilhabe (ICF) · v0.1 · vorgeschlagen

**Bedeutung:** ICF-Domäne aus Aktivität und Teilhabe mit Beurteilungsmerkmal 0–4.  
**Offene Fragen:** Vollständige ICF-CY-Liste als eigene Codeliste übernehmen?  

```yaml
id: ASP-participation
version: '0.1'
status: vorgeschlagen
name: {de: Teilhabe (ICF), en: participation (ICF)}
kernmodell: Assertion(property=prop.participation, valueConcept=icf.*, valueNumber=0..4)
anwendbar_auf: [BAS-person]
slot: node.badge.SE
diagramme: {PRF: ●, HPL: ○, VER: ○}
herkunft: [WHO ICF-CY]
```

##### ASP-activity – Aktivität im Alltag · v0.1 · vorgeschlagen

**Bedeutung:** Wiederkehrende Aktivität (Training, Therapie, Umgang). Der Rhythmus steht in validTime.recurrence.  

```yaml
id: ASP-activity
version: '0.1'
status: vorgeschlagen
name: {de: Aktivität im Alltag, en: daily activity}
kernmodell: Assertion(property=prop.activity, validTime.recurrence)
anwendbar_auf: [BAS-person]
slot: node.badge.W
diagramme: {WOC: ●, RAU: ○, OEK: ○}
herkunft: [Projekt]
```

##### ASP-sorkc-role – Rolle in der Bedingungskette (S, O, R, K, C) · v0.1 · vorgeschlagen

**Bedeutung:** Ordnet eine Aussage einer Spalte des SORKC-Modells zu. S = Situation, O = Organismus (Vorerfahrungen, Belastungen), R = Reaktion (Gedanke, Gefühl, Körper, Verhalten), C = Konsequenz. K (Kontingenz) steht an der Einflusskante.  
**Alternativen:** 5P-Modell (predisposing, precipitating, perpetuating, protective, presenting) als zweite Zuordnung derselben Aussagen.  

```yaml
id: ASP-sorkc-role
version: '0.1'
status: vorgeschlagen
name: {de: Rolle in der Bedingungskette, en: SORKC role}
kernmodell: Assertion.property ∈ {prop.situation, prop.thought, prop.emotion, prop.bodily, prop.behaviour, prop.consequence, prop.burden, prop.risk.factor}
anwendbar_auf: [BAS-value-node]
slot: node.label.prefix
diagramme: {BED: ●}
herkunft: [Kanfer & Saslow, Projekt]
```

##### ASP-edge-coalition – Koalition gegen Dritte · v0.1 · vorgeschlagen

**Bedeutung:** Zwei Personen verbünden sich gegen eine dritte (Strukturkarte nach Minuchin). Die dritte Person steht in valueSubject.  
**Konflikte:** Doppellinie ist im Genogramm „nah“ → nur mit Pfeil zur dritten Person.  

```yaml
id: ASP-edge-coalition
version: '0.1'
status: vorgeschlagen
name: {de: Koalition gegen Dritte, en: coalition against}
kernmodell: Assertion(subject=Relationship, property=rq.coalition, valueSubject)
anwendbar_auf: [BAS-edge-emotional, BAS-edge-partner, BAS-edge-descent]
slot: edge.style
diagramme: {STR: ●, GEN: ○}
herkunft: [Minuchin]
```

##### ASP-edge-alliance – Bündnis · v0.1 · vorgeschlagen

**Bedeutung:** Gemeinsames Interesse zweier Personen, nicht gegen Dritte gerichtet (Minuchin).  

```yaml
id: ASP-edge-alliance
version: '0.1'
status: vorgeschlagen
name: {de: Bündnis, en: alliance}
kernmodell: Assertion(subject=Relationship, property=rq.alliance)
anwendbar_auf: [BAS-edge-emotional, BAS-edge-partner]
slot: edge.style
diagramme: {STR: ●}
herkunft: [Minuchin]
```

##### ASP-priority – Priorität (Wichtigkeit × Dringlichkeit) · v0.1 · vorgeschlagen

**Bedeutung:** Wichtigkeit und Dringlichkeit eines Ziels oder einer Maßnahme, je Perspektive. Die Prioritätenmatrix zeigt dieselben Ziele aus verschiedenen Sichten.  

```yaml
id: ASP-priority
version: '0.1'
status: vorgeschlagen
name: {de: Priorität, en: priority}
kernmodell: Assertion(subject=Goal|Action, property=prop.priority.importance|prop.priority.urgency, perspective)
anwendbar_auf: [BAS-goal]
slot: node.badge.SE
diagramme: {HPL: ●, MAT: ●}
herkunft: [Eisenhower-Matrix, Projekt]
```

##### ASP-place-relation – Ortsbezug · v0.1 · vorgeschlagen

**Bedeutung:** Wie eine Person mit einem Ort verbunden ist: wohnt dort, hält sich dort auf, meidet ihn (Angstort).  

```yaml
id: ASP-place-relation
version: '0.1'
status: vorgeschlagen
name: {de: Ortsbezug, en: relation to place}
kernmodell: Relationship(family=relf.place), Episode.type ∈ rel.place.*
anwendbar_auf: [BAS-edge-institutional]
slot: edge.style
diagramme: {RAU: ●, OEK: ○}
herkunft: [Sozialraumorientierung, Projekt]
```

##### ASP-kawa-element – Kawa-Element · v0.1 · vorgeschlagen

**Bedeutung:** Ordnet vorhandene Aussagen den Elementen des Kawa-Modells zu: Wasser = Stimmung/Lebensfluss, Felsen = Belastungen, Treibholz = persönliche Eigenschaften, Ufer und Boden = Umfeld, Zwischenräume = Chancen.  
**Offene Fragen:** Größe der Felsen aus valueNumber oder aus der Zahl verbundener Aussagen?  

```yaml
id: ASP-kawa-element
version: '0.1'
status: vorgeschlagen
name: {de: Kawa-Element, en: Kawa element}
kernmodell: Projektion vorhandener Assertions nach property
anwendbar_auf: [BAS-value-node]
slot: node.position
diagramme: {MET: ●}
herkunft: [Iwama 2006]
```

##### ASP-figure-orientation – Blickrichtung (Familienbrett) · v0.1 · vorgeschlagen

**Bedeutung:** Blickrichtung einer Figur auf dem Familienbrett bzw. in der Aufstellung. Gehört der Ansicht (NodePosition.angle), nicht der Person.  

```yaml
id: ASP-figure-orientation
version: '0.1'
status: vorgeschlagen
name: {de: Blickrichtung, en: figure orientation}
kernmodell: NodePosition.angle
anwendbar_auf: [BAS-person]
slot: node.position
diagramme: {FBR: ●}
herkunft: [Ludewig Familienbrett]
```

##### ASP-radial-offset – Lage im Kreis (stufenlos) · v0.1 · vorgeschlagen

**Bedeutung:** Verfeinert ASP-radial-distance: wie weit innen oder außen jemand **innerhalb** seines Kreises steht. Skala wie der Kreis, aber stufenlos: 0 = Mitte, 1 und 2 = Kreisgrenzen, 3 = Außenrand (1,2 = Kreis 2, nah am inneren Rand).  
**Alternativen:** nur Kreise (ASP-radial-distance) – reicht für Konvoi-Modell und Kreis-Zählungen.  
**Offene Fragen:** Soll auch der Winkel (Lage im Sektor) festgehalten werden? Bisher automatisch verteilt.  

```yaml
id: ASP-radial-offset
version: '0.1'
status: vorgeschlagen
name: {de: Lage im Kreis (stufenlos), en: radial offset}
kernmodell: Assertion(property=rq.radius, perspective, validTime wie die Erhebung)
anwendbar_auf: [BAS-person, BAS-organisation, BAS-other-actor]
slot: node.position
glyph: konzentrische Kreise
diagramme: {NWK: ●, ATM: ●}
herkunft: [Pantuček (Abstand frei gesetzt), Moreno (soziales Atom)]
```

##### BAS-note – Notiz (zeitbezogener Vermerk) · v0.1 · vorgeschlagen

**Bedeutung:** Beobachtung, Gesprächs-/Telefonnotiz, Absprache, Hypothese zu einem Zeitpunkt (auch mit Uhrzeit) oder Zeitraum, bezogen auf Personen oder die ganze Akte. Auf Zeitachsen als Marke, im Inspektor als Liste.  
**Alternativen:** als Ereignis (Event) – aber eine Notiz behauptet nichts über die Welt, sie dokumentiert eine Wahrnehmung oder Absprache.  
**Offene Fragen:** Sollen Notizen in Diagrammen (z. B. an einer Person im Genogramm) als Badge erscheinen?  

```yaml
id: BAS-note
version: '0.1'
status: vorgeschlagen
name: {de: Notiz (Vermerk), en: note}
kernmodell: Note(text, kind, about, validTime, recordedBy, statedBy/perspective, sensitivity)
anwendbar_auf: [—]
slot: timeline
glyph: Dokument
diagramme: {LBL: ●, FAL: ●}
herkunft: [Projekt; Aktenvermerk in der Jugendhilfe]
```
