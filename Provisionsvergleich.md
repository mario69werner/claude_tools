# Provisionsvergleich: Fixbetrag plus Prozentsatz

Stand: 16.12.2026
Status: Vorschlag, noch nicht mit der bestehenden Exponentialformel des Kunden verglichen.

## Ausgangslage

Der Kunde zahlt umsatzbezogene Provision mit einem Exponentialfaktor. Dieser ist schwer nachzurechnen und für Verkäufer nicht transparent. Außerdem erreicht er die gewünschte Wirkung nicht: Günstige Fahrzeuge sollen pro Euro Umsatz stärker belohnt werden als teure.

## Ziel

- Polo, 10.000 € Verkaufspreis: 200 € Provision
- R8, 100.000 € Verkaufspreis: 800 € Provision

## Vorschlag

Provision = 133,33 € + 0,667 % vom Verkaufspreis

Probe:
- Polo: 133,33 € + 66,67 € = 200 €
- R8: 133,33 € + 666,67 € = 800 €

## Wirkung über die Preisspanne

| Verkaufspreis | Provision | Effektiver Satz |
|---|---|---|
| 10.000 € | 200 € | 2,00 % |
| 20.000 € | 266,67 € | 1,33 % |
| 50.000 € | 466,67 € | 0,93 % |
| 100.000 € | 800 € | 0,80 % |

Der effektive Satz sinkt mit dem Preis, wie gewünscht.

## Vorteile

- Für Verkäufer im Kopf überschlagbar und nachvollziehbar
- Beide Zielpunkte werden exakt getroffen
- Keine Sprünge an Stufengrenzen

## Alternativen

- **Staffel:** Einfach zu erklären, hat aber Sprünge an den Stufengrenzen. Ein Fahrzeug knapp über einer Grenze bringt weniger als eines knapp darunter.
- **Potenzfunktion (Provision = c × Preis^0,602):** Trifft die Zielpunkte, ist aber für Verkäufer schwer durchschaubar.

## Offene Punkte

- Die genaue bestehende Exponentialformel liegt noch nicht vor. Sie muss später für einen Vergleich geprüft werden.
- Die Werte zwischen den Beispielpunkten sind eine Annahme. Der Kunde sollte bestätigen, ob sie so gewollt sind.
- Die Zahl 133,33 € ist eine Ableitung aus den zwei Zielpunkten. Ob sie dem Kunden passt, ist eine Geschäftsentscheidung.

## Nächster Schritt

Testlauf mit einer Tabelle von etwa zehn Fahrzeugen, Vergleich mit der Exponentialformel, sobald diese vorliegt.
