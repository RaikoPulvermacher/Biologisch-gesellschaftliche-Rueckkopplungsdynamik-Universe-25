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


## Literaturgestützte Erweiterung (vorläufig)
C(t): subjektives Crowding, getrennt von P (Stokols R02). M als Vektor aus Sensitivität, Effizienz und Bias (Fleming & Lau R25); individuelle Messung ist nicht gleich gesellschaftliche Steuerungsfähigkeit. R: religiös-kulturelle Normierung; I: gesellschaftliche Integration.
A(t): kumulierte Belastung, motiviert durch McEwen R04. Modellvorschlag: dA/dt = q(C,B,N,t) - δ_A A, mit q ≥ 0 und δ_A ≥ 0; nicht aus der Quelle übernommene oder geschätzte Gleichung. P,N,S,R,F,V,B,K,I,M,C,A können als Zustandsblöcke X zusammengeführt werden: dX/dt = Φ(X,t). Scheffer R21 motiviert Untersuchung von Autokorrelation und Erholungsraten nahe geeigneten Bifurkationen; keine pauschale Krisenprognose. Flavell R24 motiviert Trennung von Selbsteinschätzung und Leistung. Parameter, Messskalen und Wirkungsrichtungen offen.


## Dynamische Kopplung und lokale Stabilität
Wingfield R06 und Oliveira R07 motivieren bidirektionale Kopplung dN/dt=f_N(N,S,...), dS/dt=f_S(S,N,...). Hines R08 motiviert entwicklungszeitabhängige Funktionen und getrennte genetische Einflussgrößen. Für differenzierbares autonomes Gesamtmodell am Gleichgewicht X*: J_ij = ∂Φ_i/∂X_j (X*); lokale asymptotische Stabilität bei max Re λ(J)<0. Positive Realteile implizieren Instabilität. May R22 motiviert Vergleich von Kopplungsdichte und Stärke; Zufallsmatrixannahmen nicht auf Gesellschaft übertragen. Gegenarbeit 1985 DOI 10.1016/S0022-5193(85)80081-3 dokumentiert Grenzen. Keine empirisch geschätzten Koeffizienten.
