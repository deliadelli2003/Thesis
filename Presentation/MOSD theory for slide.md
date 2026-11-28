# Come funziona la simulazione MOSD

La sequenza è:

**Onda prescritta → sforzo superficiale → evoluzione della velocità → statistiche della turbolenza.**

L’onda è imposta, mentre la velocità dell’aria viene calcolata dal solver. MOSD collega le due: usa la forma dell’onda e la velocità dell’aria per calcolare lo sforzo superficiale.

## 1. L’onda è prescritta

L’elevazione della superficie è:

```math
\eta(x,t)=a\cos(k_w x-\omega t).
```

Le variabili sono:

- $\eta(x,t)$: elevazione dell’onda nella posizione $x$ e al tempo $t$;
- $a$: ampiezza dell’onda;
- $k_w$: numero d’onda;
- $\omega$: frequenza angolare;
- $x$: coordinata nella direzione di propagazione;
- $t$: tempo.

Il numero d’onda è legato alla lunghezza d’onda $\lambda$:

```math
k_w=\frac{2\pi}{\lambda}.
```

La velocità di fase, cioè la velocità con cui avanza una cresta, è:

```math
c=\frac{\omega}{k_w}.
```

Nelle unità della simulazione:

```math
a=0.025,\qquad k_w=4,\qquad \omega=0.8.
```

Quindi:

```math
c=\frac{0.8}{4}=0.2.
```

I parametri restano fissati. Cambiando il tempo, cambia la posizione dell’onda e quindi la pendenza della superficie in ogni punto:

```math
\frac{\partial\eta}{\partial x}
=-a k_w\sin(k_w x-\omega t).
```

**Il vento risponde all’onda, ma l’onda prescritta non viene modificata dal vento.**

La griglia rimane fissa: l’effetto dell’onda viene rappresentato attraverso lo sforzo del modello di parete.

## 2. MOSD calcola lo sforzo superficiale

Lo sforzo totale è la somma di due contributi:

```math
\tau_{i3}^{\mathrm{MOSD}}
=
\tau_{i3}^{\mathrm{WPM}}
+
\tau_{i3}^{\mathrm{EQM}},
\qquad i=1,2.
```

Qui:

- $i=1$ indica la direzione streamwise, cioè $x$;
- $i=2$ indica la direzione spanwise, cioè $y$;
- l’indice $3$ indica la direzione verticale.

Le componenti $\tau_{13}$ e $\tau_{23}$ descrivono lo scambio di quantità di moto orizzontale attraverso la superficie.

Nelle formule MOSD, gli sforzi sono espressi in forma cinematica, cioè divisi per la densità. Le loro unità sono $\mathrm{m^2\,s^{-2}}$.

Moltiplicandoli per la densità $\rho$, si ottengono gli sforzi in pascal.

### 2.1 Contributo WPM

WPM rappresenta il form drag associato all’onda prescritta:

```math
\begin{aligned}
\tau_{i3}^{\mathrm{WPM}}
&=
\frac{1}{\pi}
\left|
(\boldsymbol{u}_{\Delta}-\boldsymbol{C})
\cdot\widehat{\boldsymbol{n}}
\right|^2
|\nabla\eta|^2\\
&\quad\times
H\left[
(\boldsymbol{u}_{\Delta}-\boldsymbol{C})
\cdot\nabla\eta
\right]
\widehat n_i.
\end{aligned}
```

Le variabili sono:

- $\boldsymbol{u}_{\Delta}$: velocità orizzontale risolta all’altezza di campionamento del modello;
- $\boldsymbol{C}$: velocità di propagazione dell’onda;
- $\boldsymbol{u}_{\Delta}-\boldsymbol{C}$: velocità dell’aria rispetto all’onda;
- $\nabla\eta$: gradiente orizzontale dell’elevazione, che descrive la pendenza;
- $\widehat{\boldsymbol{n}}$: versore orizzontale nella direzione del gradiente della superficie;
- $\widehat n_i$: componente di questo versore;
- $H$: funzione di Heaviside, che seleziona il lato esposto al flusso relativo.

Per un’onda che avanza lungo $x$:

```math
\boldsymbol{C}=(c,0).
```

Il prodotto scalare:

```math
(\boldsymbol{u}_{\Delta}-\boldsymbol{C})
\cdot\widehat{\boldsymbol{n}}
```

seleziona la componente della velocità relativa nella direzione della pendenza.

Il suo quadrato determina l’intensità del contributo associato alla velocità relativa.

Il fattore:

```math
|\nabla\eta|^2
```

introduce l’effetto della pendenza dell’onda.

La funzione $H$ attiva il contributo sul lato esposto al flusso relativo. Il modello trascura il contributo sottovento attraverso l’ipotesi di separazione del flusso.

**In parole semplici: WPM usa velocità relativa e pendenza per stimare il form drag.**

### 2.2 Contributo EQM

EQM rappresenta il contributo di attrito superficiale descritto dal modello di equilibrio:

```math
\tau_{i3}^{\mathrm{EQM}}
=
\frac{1}{2}c_f\widehat U\,\widehat u_i.
```

Qui:

- $c_f$: coefficiente di attrito;
- $\widehat u_i$: componente della velocità orizzontale usata da EQM;
- $\widehat U$: modulo di questa velocità.

Il modulo è:

```math
\widehat U
=
\sqrt{\widehat u_1^2+\widehat u_2^2}.
```

Quando viene inclusa la correzione per la velocità orbitale dell’onda, la velocità utilizzata da EQM tiene conto di questa correzione.

WPM ed EQM vengono sommati per ottenere lo sforzo superficiale totale.

### 2.3 Applicazione dello sforzo

**Lo sforzo MOSD viene applicato come condizione al contorno inferiore.**

Stabilisce lo scambio di quantità di moto tra superficie e aria. Il solver usa questa condizione insieme alle equazioni del moto.

Non è un termine MOSD aggiunto in ogni cella del dominio.

## 3. Il solver aggiorna la velocità

Nel caso MOSD, Coriolis e buoyancy non sono inclusi:

```math
C_i=B_i=0.
```

L’equazione della quantità di moto filtrata diventa:

```math
\begin{aligned}
\frac{\partial\widetilde U_i}{\partial t}
+\widetilde U_j
\frac{\partial\widetilde U_i}{\partial x_j}
&=
-\frac{\partial p^{\mathrm{mod}}}{\partial x_i}
+\nu
\frac{\partial^2\widetilde U_i}{\partial x_j\partial x_j}\\
&\quad
-\frac{\partial\tau_{ij}^{r}}{\partial x_j}
+\widetilde f_i.
\end{aligned}
```

La continuità incompressibile richiede:

```math
\frac{\partial\widetilde U_i}{\partial x_i}=0.
```

Gli indici ripetuti implicano una somma sulle tre direzioni spaziali.

### 3.1 Velocità filtrata

La quantità $\widetilde U_i$ è la componente della velocità risolta dalla LES nella direzione $i$.

La LES calcola l’evoluzione delle strutture turbolente risolte dalla griglia. Gli effetti delle scale più piccole vengono rappresentati dal modello SGS.

### 3.2 Variazione temporale

```math
\frac{\partial\widetilde U_i}{\partial t}
```

Questo termine descrive come cambia la velocità nel tempo in un punto fisso.

### 3.3 Advezione

```math
\widetilde U_j
\frac{\partial\widetilde U_i}{\partial x_j}
```

Questo termine descrive il trasporto di quantità di moto da parte del flusso.

Le variazioni di velocità vengono quindi trasportate tra regioni diverse del dominio.

### 3.4 Pressione

```math
-\frac{\partial p^{\mathrm{mod}}}{\partial x_i}
```

Questo termine rappresenta l’accelerazione associata al gradiente di pressione modificata.

La definizione utilizzata è:

```math
p^{\mathrm{mod}}
=
\frac{\widetilde P}{\rho}
+\frac{2}{3}k_r.
```

Qui:

- $\widetilde P$: pressione filtrata;
- $\rho$: densità;
- $k_r$: energia cinetica residua associata allo stress SGS.

La pressione è già divisa per la densità nella definizione di $p^{\mathrm{mod}}$.

Il solver determina il campo di pressione insieme alla velocità per soddisfare la continuità incompressibile.

### 3.5 Diffusione viscosa

```math
\nu
\frac{\partial^2\widetilde U_i}{\partial x_j\partial x_j}
```

Questo termine descrive la diffusione molecolare della quantità di moto.

La viscosità cinematica $\nu$ tende a ridurre le differenze di velocità tra regioni vicine.

### 3.6 Effetto delle scale non risolte

```math
-\frac{\partial\tau_{ij}^{r}}{\partial x_j}
```

Questo termine rappresenta l’effetto degli stress SGS sul moto risolto.

Con Smagorinsky:

```math
\tau_{ij}^{r}
=
-2\nu_r\widetilde S_{ij},
```

dove:

```math
\nu_r=(C_s\Delta)^2|\widetilde S|.
```

Le variabili sono:

- $\nu_r$: viscosità turbolenta SGS;
- $C_s$: coefficiente di Smagorinsky;
- $\Delta$: larghezza del filtro, legata alla griglia;
- $\widetilde S_{ij}$: tensore di deformazione della velocità filtrata.

Il tensore è:

```math
\widetilde S_{ij}
=
\frac{1}{2}
\left(
\frac{\partial\widetilde U_i}{\partial x_j}
+
\frac{\partial\widetilde U_j}{\partial x_i}
\right).
```

Il suo modulo è:

```math
|\widetilde S|
=
\sqrt{2\widetilde S_{ij}\widetilde S_{ij}}.
```

**Il modello SGS agisce nel dominio; MOSD fornisce lo sforzo al contorno inferiore.**

Qui $\Delta$ indica la larghezza del filtro SGS. Nel contesto del modello di parete, lo stesso simbolo può indicare l’altezza di campionamento.

### 3.7 Forzante streamwise

La forzante imposta è:

```math
(\widetilde f_1,\widetilde f_2,\widetilde f_3)
=
\left(
\frac{u_{\tau,\mathrm{ref}}^2}{h},
0,
0
\right).
```

Qui:

- $u_{\tau,\mathrm{ref}}$: velocità di attrito di riferimento;
- $h$: altezza del mezzo canale.

Con:

```math
u_{\tau,\mathrm{ref}}=0.1,
\qquad h=1,
```

si ottiene:

```math
\widetilde f_1
=
\frac{0.1^2}{1}
=
0.01.
```

La forzante fornisce quantità di moto nella direzione $x$, mentre la superficie esercita la resistenza del fondo.

**Il valore di riferimento imposto non è automaticamente uguale alla velocità di attrito istantanea ricavata dallo sforzo effettivo.**

## 4. Come si collegano i passaggi?

Durante la simulazione:

1. l’onda avanza secondo la formula prescritta;
2. MOSD usa pendenza e velocità dell’aria per calcolare lo sforzo;
3. lo sforzo viene applicato alla superficie inferiore;
4. il solver aggiorna velocità e pressione;
5. la nuova velocità viene usata nel successivo calcolo dello sforzo.

**La velocità influenza lo sforzo MOSD, e lo sforzo influenza la successiva evoluzione della velocità.**

L’onda rimane invece prescritta.

## 5. Dalla velocità alla turbolenza risolta

### 5.1 Velocità media

La velocità media filtrata è:

```math
\left\langle\widetilde U_i\right\rangle.
```

Le parentesi angolari indicano l’operatore di media.

La media può essere temporale, spaziale oppure una combinazione delle due. È quindi necessario specificare quale viene utilizzata nei risultati.

### 5.2 Fluttuazioni risolte

```math
u_i^{\mathrm{res}}
=
\widetilde U_i
-
\left\langle\widetilde U_i\right\rangle.
```

Le fluttuazioni misurano quanto la velocità si discosta dal valore medio.

**Sono fluttuazioni del campo risolto, non le velocità SGS eliminate dal filtro.**

### 5.3 Stress di Reynolds risolti

```math
R_{ij}^{\mathrm{res}}
=
\left\langle
u_i^{\mathrm{res}}u_j^{\mathrm{res}}
\right\rangle.
```

Le componenti normali sono:

```math
\left\langle(u_1^{\mathrm{res}})^2\right\rangle,
\qquad
\left\langle(u_2^{\mathrm{res}})^2\right\rangle,
\qquad
\left\langle(u_3^{\mathrm{res}})^2\right\rangle.
```

Misurano l’intensità delle fluttuazioni nelle tre direzioni.

La componente di taglio:

```math
\left\langle
u_1^{\mathrm{res}}u_3^{\mathrm{res}}
\right\rangle
```

descrive il trasporto verticale di quantità di moto streamwise dovuto alle fluttuazioni risolte.

### 5.4 TKE risolta

```math
k_{\mathrm{res}}
=
\frac{1}{2}
\left\langle
u_i^{\mathrm{res}}u_i^{\mathrm{res}}
\right\rangle.
```

L’indice ripetuto implica la somma:

```math
\begin{aligned}
k_{\mathrm{res}}
=
\frac{1}{2}\Big[
&\left\langle(u_1^{\mathrm{res}})^2\right\rangle
+\left\langle(u_2^{\mathrm{res}})^2\right\rangle\\
&+\left\langle(u_3^{\mathrm{res}})^2\right\rangle
\Big].
\end{aligned}
```

È l’energia cinetica media delle fluttuazioni risolte per unità di massa. Ha unità di $\mathrm{m^2\,s^{-2}}$.

Non è la stessa quantità di $k_r$:

- $k_{\mathrm{res}}$ riguarda le fluttuazioni risolte;
- $k_r$ riguarda il contributo residuo SGS.

## 6. Normalizzazione

La velocità media viene normalizzata come:

```math
\frac{\left\langle\widetilde U_i\right\rangle}
{u_{\tau,\mathrm{ref}}}.
```

Gli stress risolti vengono normalizzati come:

```math
\frac{
\left\langle u_i^{\mathrm{res}}u_j^{\mathrm{res}}\right\rangle
}{
u_{\tau,\mathrm{ref}}^2
}.
```

La TKE risolta viene normalizzata come:

```math
\frac{k_{\mathrm{res}}}{u_{\tau,\mathrm{ref}}^2}.
```

Per esempio:

```math
\frac{0.04}{0.1^2}=4.
```

Il risultato normalizzato è adimensionale.

## 7. Cosa è imposto e cosa viene calcolato?

| Quantità | Ruolo |
|---|---|
| Parametri dell’onda | Imposti |
| Propagazione dell’onda | Prescritta |
| Velocità di attrito di riferimento | Imposta |
| Forzante streamwise | Imposta |
| Sforzo MOSD | Calcolato dal modello di parete |
| Velocità e pressione | Calcolate dal solver |
| Stress di Reynolds risolti | Calcolati dalle statistiche |
| TKE risolta | Calcolata dalle statistiche |

**Le statistiche descrivono la risposta complessiva del flusso. Non isolano automaticamente il solo effetto dell’onda.**
