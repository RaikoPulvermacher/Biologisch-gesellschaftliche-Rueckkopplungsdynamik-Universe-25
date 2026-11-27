# Mathematische Modellierung

## Verbindliche Symboldefinition

**F(t) = Formalismus zum Zeitpunkt t**, operationalisiert als wirksamer Bestand formaler Regeln, Vorbehalte und Abhängigkeiten. F ist eine eigenständige Zustandsvariable, nicht synonym mit Verwaltungsaufwand V oder bürokratischen Hürden B.

Weitere Zustandsgrößen: K = Krisenbelastung, P = Populationsbedingungen, N = neuroendokrine Regulation, S = Sozialverhalten, M = metakognitive Gegensteuerung. Diese zusätzlichen Größen benötigen noch messbare Definitionen.

## Originalgleichungen aus der Formalismus-Arbeit

Quelle: Raiko Pulvermacher, 31.10.2026, https://doi.org/10.5281/zenodo.23840784, bereitgestellte Forschungsdokumentation, Seiten 5, 6, 8 und 29.

$$\frac{dY}{dt}=rY,\qquad Y(t)=Y_0 e^{rt}$$

$$\frac{dV}{dt}=aV+bB,\qquad \frac{dB}{dt}=cV-dB$$

$$\frac{dV}{dt}=aV+bB+cK-rV$$
$$\frac{dB}{dt}=dV+eK-fB$$
$$\frac{dK}{dt}=gB+hV-iK$$

Hier sind d und f in den Originalgleichungen Koeffizienten, nicht Differentialoperatoren oder die Zustandsvariable F. Bei der Erweiterung werden Koeffizienten eindeutig indiziert.

$$F(t+1)=F(t)+H(t+1)-D(t+1)$$

H bezeichnet neue Hedging-Elemente, D weggefallene Elemente. Diese diskrete Bestandsbilanz bleibt unverändert erhalten.

## Erweiterung als neue Hypothese

Ein kontinuierliches, zunächst lineares Teilmodell mit eigenständigem Formalismus:

$$\dot F=\alpha_{FV}V+\alpha_{FK}K-\delta_F F$$
$$\dot V=\alpha_{VF}F+\alpha_{VB}B+\alpha_{VK}K-\delta_V V$$
$$\dot B=\alpha_{BF}F+\alpha_{BV}V+\alpha_{BK}K-\delta_B B$$
$$\dot K=\alpha_{KF}F+\alpha_{KB}B+\alpha_{KV}V-\delta_K K$$

Die Größen sind als Abweichungen von einem Referenzzustand interpretierbar. Koeffizienten sind ungeschätzt; ihre Vorzeichen und mögliche Nullwerte sind empirisch zu prüfen. Das kontinuierliche Modell ist eine neue Modellhypothese, keine exakte Umformung der diskreten Bestandsbilanz. Biologische und soziale Kopplungen werden nach Operationalisierung ergänzt. Stabilität des linearen Systems kann anhand der Eigenwerte seiner Koeffizientenmatrix untersucht werden.

Lizenz: PORL v1.0.
