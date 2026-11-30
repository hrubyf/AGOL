
<details>
<summary>FeatureSets I – Tabellarische & relationale Verknüpfungen</summary>

![enter image description here](https://raw.githubusercontent.com/hrubyf/AGOL/refs/heads/master/feature_Set1.png)

Aggregation von PLR-Daten (542 Kieze) auf Prognoseräume
```javascript
// 1. Zugriff auf den Planungsraum-Layer (Name muss exakt dem Titel in der WebMap entsprechen)
// Falls deine Einwohnerspalte anders heißt (z. B. EW_GESAMT statt EW), hier anpassen:
var  plrLayer = FeatureSetByName($map, "Berlin_LOR_MSS_2025", ["PLR_ID", "EW", "S2"], false);
  
// 2. 4-stelligen Schlüssel des angeklickten Prognoseraums auslesen (z. B. "0320")
var  aktuellePGR = Text($feature.PGR_ID);

// 3. Alle Planungsräume filtern, deren PLR_ID mit der 4-stelligen PGR_ID beginnt
var  sqlFilter = "PLR_ID LIKE '" + aktuellePGR + "%'";
var  zugehoerigePLR = Filter(plrLayer, sqlFilter);

// 4. Aggregationsvariablen initialisieren
var  anzahlKieze = Count(zugehoerigePLR);
var  summeEinwohner = 0;
var  summeTransferAbsolut = 0;
var  summeQuotenUngewichtet = 0;
var  gueltigeKieze = 0;

// 5. Schleife über alle untergeordneten Planungsräume des Prognoseraums
for (var  plr  in  zugehoerigePLR) {
	var  ew = DefaultValue(plr.EW, 0);
	var  quote = plr.S2; // S2 = Transferbezug (SGB II) in % (für Arbeitslosigkeit auf plr.S1 ändern)

	summeEinwohner += ew;

	if (!IsEmpty(quote) && ew > 0) {
		// Rückrechnung von Prozentquote auf absolute Personen im Planungsraum
		summeTransferAbsolut += (quote / 100.0) * ew;
		summeQuotenUngewichtet += quote;
		gueltigeKieze += 1;
	}
}
  
// 6. Gewichteten vs. ungewichteten Mittelwert berechnen
var  gewichteteQuote = IIf(summeEinwohner > 0, (summeTransferAbsolut / summeEinwohner) * 100, 0);
var  ungewichteteQuote = IIf(gueltigeKieze > 0, summeQuotenUngewichtet / gueltigeKieze, 0);
  
// 7. Reinen Text-String zurückgeben (kompatibel mit Attributausdrücken)
return  `Aggregierte Sozialdaten (${anzahlKieze} Planungsräume):
• Einwohner im Prognoseraum: ${Text(summeEinwohner, "#,##0")}
• Transferempfänger (SGB II, ca.): ${Text(Round(summeTransferAbsolut, 0), "#,##0")}
• SGB-II-Quote (gewichtet): ${Text(gewichteteQuote, "0.00")} %
• Ungewichteter Mittelwert: ${Text(ungewichteteQuote, "0.00")} %`;
```
</details>


<details>
<summary>FeatureSets II – Räumliche Operationen im Web-Client</summary>

![enter image description here](https://raw.githubusercontent.com/hrubyf/AGOL/refs/heads/master/feature_Set2.png)

Verknüpfung von Punktdaten aus einem WFS (im Beispiel: Jugendfreizeiteinrichtungen)
```javascript
// 1. Geometrie des aktuellen Planungsraums prüfen (fängt leere Testdaten im Editor ab!)
var  kiezGeom = Geometry($feature);
if (IsEmpty(kiezGeom)) {
	return {
		type: "text",
		text: "<i>Hinweis: Im Editor-Testmodus hat $feature keine Geometrie – bitte direkt in der Karte auf einen Planungsraum klicken.</i>"
	};
}
  
// 2. WFS-Layer inkl. Geometrie laden
var  jfeLayer = FeatureSetByName($map, "Jugendfreizeiteinrichtungen", ["*"], true);

// 3. Räumliche Prüfung (umgeht den WFS-Invalid-Parameter-Fehler bei direktem FeatureSet-Intersect)
var  anzahlImKiez = 0;
var  anzahlUmgebung = 0;
var  listeNamen = [];
var  moeglicheFelder = ["NAME", "name", "EINRICHTUNG", "einrichtung", "BEZEICHNUNG", "bezeichnung", "JFE_NAME", "jfe_name"];
  
for (var  f  in  jfeLayer) {
	var  pt = Geometry(f);
	if (IsEmpty(pt)) { continue; }

	// Direkter Treffer im Planungsraum
	if (Intersects(kiezGeom, pt)) {
		anzahlImKiez += 1;

		var  titel = "";
		for (var  i  in  moeglicheFelder) {
			var  feldName = moeglicheFelder[i];
			if (HasKey(f, feldName) && !IsEmpty(f[feldName])) {
				titel = Text(f[feldName]);
				break;
			}
		}
		Push(listeNamen, IIf(titel != "", titel, "JFE"));
	}
	// Außerhalb des Kiezes, aber innerhalb von 500 m Abstand zur Kiezgrenze
	else  if (Distance(kiezGeom, pt, "meters") <= 500) {
		anzahlUmgebung += 1;
	}
}
 
var  namenText = IIf(Count(listeNamen) > 0, Concatenate(listeNamen, ", "), "keine");
var  anzahlGesamt500m = anzahlImKiez + anzahlUmgebung;
  
// 4. Versorgungsquote berechnen
var  ew = 0;
if (HasKey($feature, "EW") && !IsEmpty($feature["EW"])) {
	ew = $feature["EW"];
} else  if (HasKey($feature, "EW 2") && !IsEmpty($feature["EW 2"])) {
	ew = $feature["EW 2"];
}
  
var  versorgung = IIf(
	anzahlGesamt500m > 0 && ew > 0,
	Text(Round(ew / anzahlGesamt500m, 0), "#,##0") + " Einw. / Einrichtung",
	"keine Einrichtung im 500 m-Radius"
);
  
// 5. Ergebnis für das Arcade-Pop-up-Element zurückgeben
return {
	type: "text",
	text: `<div style="font-family: sans-serif; font-size: 13px; line-height: 1.5;">
		<b>Jugendfreizeiteinrichtungen (GDI Berlin WFS):</b><br>
		• Direkt im Planungsraum: <b>${anzahlImKiez}</b> (${namenText})<br>
		• Zusätzlich im 500 m-Umkreis: <b>${anzahlUmgebung}</b><br>
		• Versorgungsrelation (inkl. 500 m): <b>${versorgung}</b>
	</div>`
};
```
</details>




