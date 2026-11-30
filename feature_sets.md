
<details>
<summary>FeatureSets I – Tabellarische & relationale Verknüpfungen</summary>

![enter image description here](https://raw.githubusercontent.com/hrubyf/AGOL/refs/heads/master/popup_4.png)

Erweiterte Formatierung
```javascript
// 1. Status- und Dynamik-Badges
var  sk = $feature.SK;
var  dk = $feature.DK;
 
var  bgStatus = When(
	sk == "hoch", "#0d8c1cff",
	sk == "mittel", "#abdda4",
	sk == "niedrig", "#fdae61",
	sk == "sehr niedrig", "#d7191c",
	"#cccccc"
);
  
var  iconDyn = When(
	dk == "positiv", "↗ positiv",
	dk == "negativ", "↘ negativ",
	"→ stabil"
);
  
var  headerHtml = "<div style='display:flex; gap:8px; margin-bottom:12px; font-size:12px; font-weight:600;'>" +
				"<span style='background:" + bgStatus + "; color:#fff; padding:3px 8px; border-radius:4px;'>Status: " + Proper(sk) + "</span>" +
				"<span style='background:#f0f0f0; color:#333; padding:3px 8px; border-radius:4px; border:1px solid #ccc;'>Dynamik: " + iconDyn + "</span>" +
				"</div>";
 
// 2. Hilfsfunktion für die Zeilen (Balken ohne Kommafehler im CSS)
function  renderMetricRow(label, sVal, maxVal, dVal) {
	if (IsEmpty(sVal)) return  "";

	// Ganzzahlig gerundeter Prozentsatz verhindert das CSS-Kommaproblem
	var  pct = Text(Round(Min((sVal / maxVal) * 100, 100), 0), "#0");
	var  sFormatted = Text(Round(sVal, 2), "#,##0.00") + " %";

	// Vorzeichen und Farbkodierung der Dynamik
	var  dFormatted = "–";
	var  dCol = "#555555";
	if (!IsEmpty(dVal)) {
		var  dNum = Round(dVal, 2);
		var  sign = IIf(dNum > 0, "+", "");
		dCol = When(dNum > 0, "#b30000", dNum < 0, "#1b7837", "#555555");
		dFormatted = sign + Text(dNum, "#,##0.00") + " %-Pkt.";
	}
  
	return  "<tr style='border-bottom:1px solid #eee;'>" +
			"<td style='padding:6px 0; width:36%; font-size:12px;'>" + label + "</td>" +
			"<td style='padding:6px 8px; width:38%;'>" +
				"<div style='background:#eaeaea; height:8px; border-radius:4px; overflow:hidden; margin-bottom:2px;'>" +
					"<div style='background:#3182bd; width:" + pct + "%; height:100%;'></div>" +
				"</div>" +
				"<div style='font-size:11px; color:#444; text-align:right;'>" + sFormatted + "</div>" +
			"</td>" +
			"<td style='padding:6px 0; width:26%; text-align:right; font-size:12px; font-weight:600; color:" + dCol + ";'>" +
				dFormatted +
			"</td>" +
			"</tr>";
}
  
// 3. Tabellengerüst mit Referenz-Maximalwerten für Berlin
var  tableHtml = "<table style='width:100%; border-collapse:collapse;'>" +
				"<tr style='border-bottom:1px solid #ccc; font-size:11px; color:#777; text-align:left;'>" +
				"<th style='padding:4px 0;'>Indikator</th>" +
				"<th style='padding:4px 8px; text-align:center;'>Status</th>" +
				"<th style='padding:4px 0; text-align:right;'>Δ Trend</th>" +
				"</tr>" +
				renderMetricRow("Arbeitslose (SGB II)", $feature.S1, 17.0, $feature.D1) +
				renderMetricRow("Kinder v. Alleinerz.", $feature.S2, 47.0, $feature.D2) +
				renderMetricRow("Transfer (SGB II/XII)", $feature.S3, 36.0, $feature.D3) +
				renderMetricRow("Transfer < 15 Jahre", $feature.S4, 65.0, $feature.D4) +
"</table>";
  
// 4. Strukturierte Rückgabe für das Arcade-Inhaltselement
return {
	type: "text",
	text: headerHtml + tableHtml
};
```
</details>


<details>
<summary>FeatureSets II – Räumliche Operationen im Web-Client</summary>

![enter image description here](https://raw.githubusercontent.com/hrubyf/AGOL/refs/heads/master/popup_4.png)

Erweiterte Formatierung
```javascript
// 1. Status- und Dynamik-Badges
var  sk = $feature.SK;
var  dk = $feature.DK;
 
var  bgStatus = When(
	sk == "hoch", "#0d8c1cff",
	sk == "mittel", "#abdda4",
	sk == "niedrig", "#fdae61",
	sk == "sehr niedrig", "#d7191c",
	"#cccccc"
);
  
var  iconDyn = When(
	dk == "positiv", "↗ positiv",
	dk == "negativ", "↘ negativ",
	"→ stabil"
);
  
var  headerHtml = "<div style='display:flex; gap:8px; margin-bottom:12px; font-size:12px; font-weight:600;'>" +
				"<span style='background:" + bgStatus + "; color:#fff; padding:3px 8px; border-radius:4px;'>Status: " + Proper(sk) + "</span>" +
				"<span style='background:#f0f0f0; color:#333; padding:3px 8px; border-radius:4px; border:1px solid #ccc;'>Dynamik: " + iconDyn + "</span>" +
				"</div>";
 
// 2. Hilfsfunktion für die Zeilen (Balken ohne Kommafehler im CSS)
function  renderMetricRow(label, sVal, maxVal, dVal) {
	if (IsEmpty(sVal)) return  "";

	// Ganzzahlig gerundeter Prozentsatz verhindert das CSS-Kommaproblem
	var  pct = Text(Round(Min((sVal / maxVal) * 100, 100), 0), "#0");
	var  sFormatted = Text(Round(sVal, 2), "#,##0.00") + " %";

	// Vorzeichen und Farbkodierung der Dynamik
	var  dFormatted = "–";
	var  dCol = "#555555";
	if (!IsEmpty(dVal)) {
		var  dNum = Round(dVal, 2);
		var  sign = IIf(dNum > 0, "+", "");
		dCol = When(dNum > 0, "#b30000", dNum < 0, "#1b7837", "#555555");
		dFormatted = sign + Text(dNum, "#,##0.00") + " %-Pkt.";
	}
  
	return  "<tr style='border-bottom:1px solid #eee;'>" +
			"<td style='padding:6px 0; width:36%; font-size:12px;'>" + label + "</td>" +
			"<td style='padding:6px 8px; width:38%;'>" +
				"<div style='background:#eaeaea; height:8px; border-radius:4px; overflow:hidden; margin-bottom:2px;'>" +
					"<div style='background:#3182bd; width:" + pct + "%; height:100%;'></div>" +
				"</div>" +
				"<div style='font-size:11px; color:#444; text-align:right;'>" + sFormatted + "</div>" +
			"</td>" +
			"<td style='padding:6px 0; width:26%; text-align:right; font-size:12px; font-weight:600; color:" + dCol + ";'>" +
				dFormatted +
			"</td>" +
			"</tr>";
}
  
// 3. Tabellengerüst mit Referenz-Maximalwerten für Berlin
var  tableHtml = "<table style='width:100%; border-collapse:collapse;'>" +
				"<tr style='border-bottom:1px solid #ccc; font-size:11px; color:#777; text-align:left;'>" +
				"<th style='padding:4px 0;'>Indikator</th>" +
				"<th style='padding:4px 8px; text-align:center;'>Status</th>" +
				"<th style='padding:4px 0; text-align:right;'>Δ Trend</th>" +
				"</tr>" +
				renderMetricRow("Arbeitslose (SGB II)", $feature.S1, 17.0, $feature.D1) +
				renderMetricRow("Kinder v. Alleinerz.", $feature.S2, 47.0, $feature.D2) +
				renderMetricRow("Transfer (SGB II/XII)", $feature.S3, 36.0, $feature.D3) +
				renderMetricRow("Transfer < 15 Jahre", $feature.S4, 65.0, $feature.D4) +
"</table>";
  
// 4. Strukturierte Rückgabe für das Arcade-Inhaltselement
return {
	type: "text",
	text: headerHtml + tableHtml
};
```
</details>




