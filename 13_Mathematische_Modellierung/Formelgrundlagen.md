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


## Regelqualität und Minderheitenstress (Modellvorschlag)
Merton R18 und Bozeman R17 motivieren eine Unterteilung des als Regelbestand operationalisierten F = F_u + F_d in funktionale und dysfunktionale Regeln. Vorschlag: dF_u/dt = h_u - μ_u F_u - κ_ud F_u + κ_du F_d; dF_d/dt = h_d - μ_d F_d + κ_ud F_u - κ_du F_d. h sind Neuzugänge, μ Abbauraten, κ Übergangsraten; alle nichtnegativ, zeit- und kontextabhängig möglich. Addition ergibt dF/dt = h_u+h_d-μ_u F_u-μ_d F_d. Klassifikation benötigt explizites Organisationsziel und Messkriterien. Ostrom R15 motiviert positive institutionelle Wirkungen und Regelgestaltung als Moderator. Hendricks & Testa R11 motiviert zusätzliche Belastungskomponente q_ms in q für A, getrennt von Geschlechtsidentität selbst; Resilienz als Moderator. Ristori R09 motiviert Entwicklungs- und genetische Einflussparameter. Gleichungen sind eigene unkalibrierte Hypothesen, nicht aus den Quellen übernommen.


## Rechtsnetz und adaptive Kopplungen
Koniaris R28 motiviert gerichteten Graph G_F(t)=(V_F,E_F), Knoten Rechtsakte, Kanten dokumentierte Verweise. V_F ist Knotenmenge, nicht Verwaltungsaufwand V. Bei n>1 und ohne Selbstkanten: Dichte ρ_F=|E_F|/[n(n−1)]. Tatsächliche Kanten getrennt von möglichen Kanten. Modellvorschlag B=f_B(F,ρ_F,...), kein belegtes Vorzeichen. March/Simon R19 und Holland R23 motivieren zeitvariable Kopplungen; optional W-dot=Ψ(W,X,t), W als Kopplungsmatrix, keine empirische Schätzung. Meyer R10 motiviert differenzierte soziale Stresskomponenten für A. Iyer R27 verwendet biexponentielle Konzentrationsanpassung C_T(t)=a exp(−bt)+c exp(−dt); Parameter substanz- und applikationsspezifisch, nicht auf Estradiol übertragbar. Keine klinische Dosierungsempfehlung.


## Soziale Hierarchiestruktur
Williamson et al. (2017) motivieren einen Moderator D_H(t) für Despotismus (z.B. Konzentration agonistischer Interaktionen, operationalisieren). N-dot = f_N(P,C,S,D_H,N,t); S-dot = f_S(P,C,N,D_H,S,t). De Catanzaro (1987) motiviert direkte soziale Pfade unabhängig von testikulären Hormonen. Calhoun (1973), S.85,88, motiviert getrennte Verhaltenszustände und Stress- versus Sexualhormonparameter; keine Gleichsetzung mit menschlicher Geschlechtsidentität. Eigene unkalibrierte Modellstruktur.


## Zeitverzögerungen und administrative Teilkosten
Sterman (2000), Kap.17.4, motiviert eigene verzögerte Modellstruktur X-dot(t)=Φ(X(t),X(t−τ₁),…,X(t−τ_m),t), τ_j≥0. Für zeitverzögerte Systeme reicht die bisherige gewöhnliche Jacobi-Eigenwertprüfung nicht aus. Beispiel skalare negative Rückkopplung x-dot(t)=−k x(t−τ), k>0: Gleichgewicht asymptotisch stabil für 0≤kτ<π/2, darüber Instabilität; kein empirisch geschätztes Gesellschaftsmodell. Moynihan et al. motivieren B als Vektor (B_learning,B_compliance,B_psychological); skalarer Index nur mit normierten Skalen und expliziten Gewichten. Nanda motiviert kulturbezogene Operationalisierung von I; Vaucher motiviert getrennte lokale Rezeptor- und systemische Hormonpfade N. Keine klinische Dosierungsableitung. Quellen: https://mitmgmtfaculty.mit.edu/jsterman/business-dynamics/ ; https://doi.org/10.1093/jopart/muu009 ; https://doi.org/10.1371/journal.pone.0092425 .


### Diagramm: zeitverzögerte Rückkopplung

```mermaid
flowchart LR
 A[Intervention] -->|Wirkungsverzögerung τ| B[Verzögerte Wirkung]
 B --> C[Erneute Reaktion des Systems]
 C --> A
```

Die Schleife zeigt eine mögliche Rückkopplungsstruktur, nicht zwingend eine destabilisierende Wirkung.

$$
\dot{\mathbf X}(t)=\boldsymbol{\Phi}(\mathbf X(t),\mathbf X(t-\tau_1),\ldots,\mathbf X(t-\tau_m),t)
$$

$$
\tau_j\geq 0
$$


## Verhaltensdimensionen und kulturelle Moderation
Nakata et al. 2018 motivieren getrennte beobachtbare Verhaltensdimensionen statt einer eindimensionalen Aggressions-Fürsorge-Achse. Vasey & VanderLaan 2010 motivieren getrennte Messung berichteter Verwandtenfürsorge und tatsächlicher Hilfe. Besnier & Alexeyeff 2014 motivieren kulturabhängige Integrationsfunktionen. Korpaisarn & Safer 2019: externe Entstehung von Geschlechtsidentität nicht belegt; Identität nicht aus Sozialverhalten ableiten.

$$
\mathbf S=(S_{agon},S_{pro},S_{kin})^T
$$

$$
\dot{\mathbf S}=\mathbf f_S(P,C,N,D_H,\mathbf S,t)
$$

Eigener Modellvorschlag, Dimensionen operationalisieren, keine vorgegebenen Vorzeichen.

```mermaid
flowchart LR
 N[Neuroendokrine Regulation] --> A[Agonistisches Verhalten]
 N --> B[Prosoziales Verhalten]
 C[Kultureller Kontext] --> D[Verwandtenfürsorge]
 C --> I[Gesellschaftliche Integration]
```

Pfeile sind Prüfpfade, kein Nachweis einer Kausalwirkung auf jedem Pfad.


## Reversible endokrine Anpassung
Hiadlovská et al. (2026), [PMID 42836921](https://pubmed.ncbi.nlm.nih.gov/42836921/), DOI [10.1007/s10886-026-01768-6](https://doi.org/10.1007/s10886-026-01768-6). PubMed-Abstract am 28.11.2026 über Suchindex verifiziert; direkter Seitenabruf unvollständig. Zwei Hausmausunterarten, wiederholte Messungen: frühe soziale Exposition erhöht Testosteron- und Corticosteronmetaboliten; männliche Tiere zeigen Abnahme innerhalb 24 h nach erneuter Isolation. Unter stabilen sozialen Bedingungen keine Assoziation dieser Metaboliten mit aktueller Reproduktion. Pro soziale endokrine Plastizität, differenzierend hinsichtlich Richtung und Reproduktion. Kein direkter Dichte- oder Identitätstest; Volltext offen.

Eigener Modellvorschlag für Hormonmetabolitenvektor N_h und sozialen Kontext u:

$$
\dot{\mathbf N}_h=\Lambda(u)(\mathbf N_h^*(u)-\mathbf N_h)
$$

Lambda als positive diagonale Ratenmatrix im vereinfachten Modell; Zielwerte und Raten empirisch zu bestimmen. Beobachtete Änderung innerhalb 24 h ist keine geschätzte Zeitkonstante.

```mermaid
flowchart LR
 A[Einzelhaltung] --> B[Soziale Exposition]
 B --> C[Erhöhte Hormonmetaboliten]
 C --> D[Erneute Isolation]
 D --> E[Abnahme bei männlichen Mäusen innerhalb 24 h]
```
