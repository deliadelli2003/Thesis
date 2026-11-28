# Come funziona la simulazione MOSD

La simulazione segue questa sequenza:

**Onda prescritta → sforzo superficiale → evoluzione della velocità → statistiche della turbolenza.**

L’onda è imposta, mentre il campo di velocità dell’aria viene calcolato dal solver. MOSD collega i due: usa la forma dell’onda e la velocità dell’aria per calcolare lo sforzo da applicare alla superficie.

## 1. L’onda è prescritta

L’elevazione della superficie è descritta da:

$$
\eta(x,t)=a\cos(k_w x-\omega t).
$$

Le variabili sono:

- $\eta(x,t)$: elevazione dell’onda nella posizione $x$ e al tempo $t$;
- $a$: ampiezza dell’onda;
- $k_w$: numero d’onda;
- $\omega$: frequenza angolare;
- $x$: coordinata nella direzione di propagazione;
- $t$: tempo.

Il numero d’onda è legato alla lunghezza d’onda $\lambda$:

$$
k_w=\frac{2\pi}{\lambda}.
$$

La velocità di fase, cioè la velocità con cui avanza una cresta, è:

$$
c=\frac{\omega}{k_w}.
$$

Nel mio caso, nelle unità della simulazione:

$$
a=0.025,
\qquad
k_w=4,
\qquad
\omega=0.8,
$$

quindi:

$$
c=\frac{0.8}{4}=0.2.
$$

Questi parametri restano fissati. Con il passare del tempo, l’onda avanza e la sua pendenza cambia in ogni posizione.

Per esempio, la pendenza nella direzione $x$ è:

$$
\frac{\partial\eta}{\partial x}
=
-a k_w\sin(k_w x-\omega t).
$$

**Il vento risponde all’onda, ma l’onda prescritta non viene modificata dal vento.** In questa configurazione, la sua azione è rappresentata dal modello di parete su una griglia fissa.

## 2. MOSD calcola lo sforzo superficiale

Il modello combina due contributi:

$$
\tau_{i3}^{\mathrm{MOSD}}
=
\tau_{i3}^{\mathrm{WPM}}
+
\tau_{i3}^{\mathrm{EQM}},
\qquad i=1,2.
$$

Qui:

- $i=1$ indica la direzione streamwise, cioè $x$;
- $i=2$ indica la direzione spanwise, cioè $y$;
- l’indice $3$ indica la direzione verticale, cioè $z$;
- $\tau_{13}$ e $\tau_{23}$ descrivono lo scambio di quantità di moto orizzontale attraverso la superficie.

Nelle formule del modello, questi sono **sforzi cinematici**, cioè sforzi divisi per la densità. Hanno quindi unità di $\mathrm{m^2\,s^{-2}}$. Moltiplicandoli per $\rho$ si ottengono gli sforzi in pascal.

### 2.1 Il contributo WPM

Il contributo WPM rappresenta il form drag associato all’onda prescritta:

$$
\tau_{i3}^{\mathrm{WPM}}
=
\frac{1}{\pi}
\left|
(\boldsymbol{u}_{\Delta}-\boldsymbol{C})
\cdot\widehat{\boldsymbol{n}}
\right|^2
|\nabla\eta|^2
H\left[
(\boldsymbol{u}_{\Delta}-\boldsymbol{C})
\cdot\nabla\eta
\right]
\widehat n_i.
$$

I simboli indicano:

- $\boldsymbol{u}_{\Delta}$: velocità orizzontale risolta dell’aria all’altezza di campionamento $\Delta$ del modello;
- $\boldsymbol{C}$: velocità orizzontale di propagazione dell’onda;
- $\boldsymbol{u}_{\Delta}-\boldsymbol{C}$: velocità dell’aria rispetto all’onda;
- $\nabla\eta$: gradiente orizzontale dell’elevazione, che descrive la pendenza della superficie;
- $\widehat{\boldsymbol{n}}$: versore orizzontale nella direzione del gradiente della superficie;
- $\widehat n_i$: componente di questo versore nella direzione $i$;
- $H$: funzione di Heaviside, che attiva il contributo sul lato esposto al flusso relativo.

Per un’onda che si propaga lungo $x$:

$$
\boldsymbol{C}=(c,0).
$$

**Attenzione:** $\boldsymbol{C}$ è la velocità dell’onda e non è il termine di Coriolis $C_i$.

Il prodotto scalare:

$$
(\boldsymbol{u}_{\Delta}-\boldsymbol{C})
\cdot\widehat{\boldsymbol{n}}
$$

seleziona la componente della velocità relativa nella direzione della pendenza.

Il suo quadrato determina quanto è intenso il contributo legato alla velocità relativa. Il fattore:

$$
|\nabla\eta|^2
$$

introduce l’effetto della pendenza dell’onda.

La funzione $H$ distingue invece il lato esposto al flusso relativo da quello sottovento. Il modello trascura il contributo sul lato sottovento attraverso l’ipotesi di separazione del flusso.

In parole semplici: **WPM usa la velocità dell’aria rispetto all’onda e la pendenza locale per stimare il form drag.**

### 2.2 Il contributo EQM

Il contributo EQM rappresenta l’attrito superficiale trattato dal modello di equilibrio:

$$
\tau_{i3}^{\mathrm{EQM}}
=
\frac{1}{2}c_f\widehat U\,\widehat u_i.
$$

Qui:

- $c_f$: coefficiente di attrito;
- $\widehat u_i$: componente della velocità orizzontale usata dal modello EQM;
- $\widehat U$: modulo di questa velocità.

Il modulo è:

$$
\widehat U
=
\sqrt{\widehat u_1^2+\widehat u_2^2}.
$$

Quando è inclusa la correzione per il moto orbitale dell’onda, la velocità usata da EQM tiene conto di tale correzione.

**WPM ed EQM rappresentano quindi due contributi diversi allo stesso sforzo superficiale totale.**

### 2.3 Come entra questo sforzo nella simulazione?

Lo sforzo MOSD viene applicato come **condizione al contorno inferiore**.

Questo significa che stabilisce lo scambio di quantità di moto tra la superficie e l’aria. Il solver usa questa condizione insieme alle equazioni del moto per calcolare la risposta del flusso.

Non è un termine MOSD aggiunto in ogni cella del dominio.

## 3. Il solver aggiorna il campo di velocità

Nel caso MOSD, Coriolis e buoyancy non sono inclusi:

$$
C_i=B_i=0.
$$

L’equazione della quantità di moto filtrata diventa:

$$
\frac{\partial\widetilde U_i}{\partial t}
+
\widetilde U_j
\frac{\partial\widetilde U_i}{\partial x_j}
=
-\frac{\partial p^{\mathrm{mod}}}{\partial x_i}
+
\nu
\frac{\partial^2\widetilde U_i}{\partial x_j\partial x_j}
-
\frac{\partial\tau_{ij}^{r}}{\partial x_j}
+
\widetilde f_i.
$$

La velocità deve anche soddisfare la continuità incompressibile:

$$
\frac{\partial\widetilde U_i}{\partial x_i}=0.
$$

Gli indici ripetuti implicano una somma sulle tre direzioni spaziali.

### 3.1 Velocità filtrata

La variabile:

$$
\widetilde U_i
$$

è la componente della velocità risolta dalla LES nella direzione $i$.

La LES calcola l’evoluzione delle strutture turbolente risolte dalla griglia. L’effetto delle scale più piccole viene rappresentato dal modello SGS.

### 3.2 Variazione nel tempo

Il termine:

$$
\frac{\partial\widetilde U_i}{\partial t}
$$

descrive come cambia la velocità nel tempo in un punto fisso.

È il termine che permette al campo di velocità di evolvere durante la simulazione.

### 3.3 Trasporto da parte del flusso

Il termine:

$$
\widetilde U_j
\frac{\partial\widetilde U_i}{\partial x_j}
$$

rappresenta l’advezione: il flusso trasporta quantità di moto da una regione all’altra.

Quindi, quello che succede vicino alla superficie può influenzare altre zone attraverso il movimento del fluido.

### 3.4 Gradiente di pressione

Il termine:

$$
-\frac{\partial p^{\mathrm{mod}}}{\partial x_i}
$$

rappresenta l’accelerazione associata al gradiente della pressione modificata.

Nella notazione usata:

$$
p^{\mathrm{mod}}
=
\frac{\widetilde P}{\rho}
+
\frac{2}{3}k_r.
$$

Qui:

- $\widetilde P$: pressione filtrata;
- $\rho$: densità;
- $k_r$: energia cinetica residua associata allo stress SGS.

La pressione è già divisa per la densità nella definizione di $p^{\mathrm{mod}}$, quindi davanti al suo gradiente non compare un ulteriore fattore $1/\rho$.

Il campo di pressione viene determinato insieme alla velocità per soddisfare anche la condizione di divergenza nulla.

### 3.5 Diffusione viscosa

Il termine:

$$
\nu
\frac{\partial^2\widetilde U_i}{\partial x_j\partial x_j}
$$

rappresenta la diffusione dovuta alla viscosità molecolare.

Il simbolo $\nu$ è la viscosità cinematica.

Questo processo trasferisce quantità di moto tra regioni vicine e tende a ridurre le differenze di velocità.

### 3.6 Effetto delle scale non risolte

Il termine:

$$
-\frac{\partial\tau_{ij}^{r}}{\partial x_j}
$$

rappresenta l’effetto degli stress SGS sul moto risolto.

Con il modello di Smagorinsky:

$$
\tau_{ij}^{r}
=
-2\nu_r\widetilde S_{ij},
$$

dove:

$$
\nu_r=(C_s\Delta)^2|\widetilde S|.
$$

Qui:

- $\nu_r$: viscosità turbolenta del modello SGS;
- $C_s$: coefficiente di Smagorinsky;
- $\Delta$: larghezza del filtro, legata alla dimensione della griglia;
- $\widetilde S_{ij}$: tensore di deformazione del campo di velocità filtrato.

Il tensore di deformazione è:

$$
\widetilde S_{ij}
=
\frac{1}{2}
\left(
\frac{\partial\widetilde U_i}{\partial x_j}
+
\frac{\partial\widetilde U_j}{\partial x_i}
\right),
$$

e il suo modulo è:

$$
|\widetilde S|
=
\sqrt{2\widetilde S_{ij}\widetilde S_{ij}}.
$$

**Il modello SGS agisce nel dominio, mentre MOSD fornisce lo sforzo al contorno inferiore.**

Il simbolo $\Delta$ compare in entrambi i contesti, ma qui indica la larghezza del filtro SGS; nella descrizione del modello di parete indicava l’altezza di campionamento.

### 3.7 Forzante che mantiene il flusso

Il termine:

$$
\widetilde f_i
$$

è un’accelerazione imposta.

Nel mio caso:

$$
(\widetilde f_1,\widetilde f_2,\widetilde f_3)
=
\left(
\frac{u_{\tau,\mathrm{ref}}^2}{h},
0,
0
\right).
$$

Le variabili sono:

- $u_{\tau,\mathrm{ref}}$: velocità di attrito di riferimento;
- $h$: altezza del mezzo canale.

Con i valori usati:

$$
u_{\tau,\mathrm{ref}}=0.1,
\qquad
h=1,
$$

si ottiene:

$$
\widetilde f_1
=
\frac{0.1^2}{1}
=
0.01.
$$

Questa forzante fornisce continuamente quantità di moto nella direzione $x$, mentre lo sforzo superficiale esercita la resistenza del fondo.

Il valore $u_{\tau,\mathrm{ref}}$ è un parametro di riferimento imposto: non va automaticamente interpretato come una misura istantanea dello sforzo effettivo durante la simulazione.

### 3.8 Il collegamento tra i passaggi

Durante l’evoluzione:

1. l’onda avanza secondo la formula prescritta;
2. MOSD usa la pendenza dell’onda e la velocità del flusso per calcolare lo sforzo superficiale;
3. questo sforzo viene applicato al contorno inferiore;
4. il solver aggiorna velocità e pressione usando le equazioni del moto e la continuità;
5. la nuova velocità entra nel successivo calcolo dello sforzo MOSD.

**La velocità influenza lo sforzo calcolato da MOSD, e lo sforzo influenza la successiva evoluzione della velocità.**

La forma e la propagazione dell’onda rimangono invece prescritte.

## 4. Dalla velocità alle statistiche della turbolenza

Una volta disponibile il campo di velocità, si possono calcolare le sue statistiche.

### 4.1 Velocità media

La media della velocità filtrata è:

$$
\left\langle\widetilde U_i\right\rangle.
$$

Le parentesi angolari indicano l’operatore di media scelto.

A seconda del risultato analizzato, la media può essere temporale, spaziale oppure una combinazione delle due. Per questo è necessario specificare quale media viene usata nei grafici.

### 4.2 Fluttuazioni risolte

Le fluttuazioni risolte sono:

$$
u_i^{\mathrm{res}}
=
\widetilde U_i
-
\left\langle\widetilde U_i\right\rangle.
$$

Questa differenza misura quanto la velocità risolta si discosta dal suo valore medio.

Per esempio, nella direzione $x$:

$$
u_1^{\mathrm{res}}
=
\widetilde U_1
-
\left\langle\widetilde U_1\right\rangle.
$$

**Queste sono fluttuazioni risolte, non le velocità SGS eliminate dal filtro.**

### 4.3 Stress di Reynolds risolti

Gli stress di Reynolds risolti sono le correlazioni:

$$
R_{ij}^{\mathrm{res}}
=
\left\langle
u_i^{\mathrm{res}}u_j^{\mathrm{res}}
\right\rangle.
$$

Le componenti normali sono:

$$
\left\langle
(u_1^{\mathrm{res}})^2
\right\rangle,
\qquad
\left\langle
(u_2^{\mathrm{res}})^2
\right\rangle,
\qquad
\left\langle
(u_3^{\mathrm{res}})^2
\right\rangle.
$$

Misurano l’intensità delle fluttuazioni nelle tre direzioni.

Una componente di taglio importante è:

$$
\left\langle
u_1^{\mathrm{res}}u_3^{\mathrm{res}}
\right\rangle,
$$

che descrive il trasporto verticale di quantità di moto streamwise dovuto alle fluttuazioni risolte.

Queste correlazioni hanno unità di $\mathrm{m^2\,s^{-2}}$.

### 4.4 Energia cinetica turbolenta risolta

La TKE risolta è:

$$
k_{\mathrm{res}}
=
\frac{1}{2}
\left\langle
u_i^{\mathrm{res}}u_i^{\mathrm{res}}
\right\rangle.
$$

Qui l’indice $i$ è ripetuto, quindi si somma sulle tre direzioni:

$$
k_{\mathrm{res}}
=
\frac{1}{2}
\left[
\left\langle (u_1^{\mathrm{res}})^2\right\rangle
+
\left\langle (u_2^{\mathrm{res}})^2\right\rangle
+
\left\langle (u_3^{\mathrm{res}})^2\right\rangle
\right].
$$

È l’energia cinetica media delle fluttuazioni risolte per unità di massa e ha unità di $\mathrm{m^2\,s^{-2}}$.

**Non è la stessa quantità di $k_r$:**

- $k_{\mathrm{res}}$ riguarda le fluttuazioni del campo di velocità risolto;
- $k_r$ riguarda il contributo residuo SGS.

## 5. Normalizzazione dei risultati

Per confrontare risultati e riferimenti, le quantità vengono rese adimensionali.

La velocità media viene divisa per la velocità di attrito di riferimento:

$$
\frac{\left\langle\widetilde U_i\right\rangle}
{u_{\tau,\mathrm{ref}}}.
$$

Gli stress risolti vengono divisi per il suo quadrato:

$$
\frac{
\left\langle u_i^{\mathrm{res}}u_j^{\mathrm{res}}\right\rangle
}{
u_{\tau,\mathrm{ref}}^2
}.
$$

Anche la TKE risolta viene divisa per lo stesso quadrato:

$$
\frac{k_{\mathrm{res}}}{u_{\tau,\mathrm{ref}}^2}.
$$

Per esempio, se uno stress cinematico vale $0.04$ e $u_{\tau,\mathrm{ref}}=0.1$:

$$
\frac{0.04}{0.1^2}=4.
$$

Il valore normalizzato è quindi $4$, senza unità.

## 6. Cosa è imposto e cosa viene calcolato?

| Quantità | Ruolo nella simulazione |
|---|---|
| Ampiezza, numero d’onda e frequenza dell’onda | Imposti |
| Propagazione dell’onda | Prescritta dalla formula di $\eta(x,t)$ |
| Velocità di attrito di riferimento | Imposta |
| Forzante streamwise | Imposta |
| Sforzo superficiale MOSD | Calcolato dal modello di parete |
| Velocità e pressione del flusso | Calcolate dal solver |
| Stress di Reynolds risolti | Calcolati dalle statistiche della velocità |
| TKE risolta | Calcolata dalle varianze della velocità |

**Le statistiche descrivono la risposta complessiva del flusso alla forzante, alla superficie e alla dinamica turbolenta. Non isolano automaticamente il solo effetto dell’onda.**
