# Come funziona la simulazione ABL di Ravenna

La simulazione segue questa sequenza:

**Condizioni iniziali e superficie → forze sul flusso → evoluzione di velocità e temperatura → statistiche della turbolenza.**

Il solver calcola come evolve il vento sotto l’effetto della superficie, della rotazione terrestre e della forzante atmosferica.

## 1. Quale situazione viene rappresentata?

La simulazione rappresenta un atmospheric boundary layer, cioè lo strato più basso dell’atmosfera, direttamente influenzato dalla superficie.

Nel caso Ravenna:

- il dominio rappresenta una porzione di atmosfera sopra il mare;
- la superficie esercita uno sforzo sul vento;
- la rotazione terrestre introduce l’accelerazione di Coriolis;
- una forzante mantiene la velocità media prescritta a un’altezza di riferimento;
- viene risolta anche un’equazione per la temperatura potenziale.

**Le onde non sono rappresentate esplicitamente.** L’effetto della superficie marina sullo sforzo viene descritto attraverso un modello di parete e una lunghezza di rugosità.

Le coordinate sono:

$$
(x_1,x_2,x_3)=(x,y,z),
$$

dove:

- $x$: direzione est;
- $y$: direzione nord;
- $z$: direzione verticale, positiva verso l’alto.

Le componenti della velocità sono:

$$
(U_1,U_2,U_3)=(U,V,W).
$$

Una componente $U$ negativa indica quindi moto verso ovest; una componente $V$ negativa indica moto verso sud.

## 2. Dominio e condizioni iniziali

Il dominio ha dimensioni:

$$
L_x=2560\,\mathrm{m},
\qquad
L_y=2560\,\mathrm{m},
\qquad
L_z=1280\,\mathrm{m}.
$$

La griglia contiene:

$$
N_x=224,
\qquad
N_y=224,
\qquad
N_z=112.
$$

La dimensione delle celle è quindi circa:

$$
\Delta x=\Delta y=\Delta z
\simeq11.43\,\mathrm{m}.
$$

Il solver calcola il campo di velocità sulle celle della griglia. Le strutture turbolente più piccole della risoluzione vengono rappresentate dal modello SGS.

### 2.1 Velocità iniziale

La velocità di riferimento usata nella configurazione è:

$$
(U_0,V_0,W_0)
=
(-4.081863,\,-2.242462,\,0)
\;\mathrm{m\,s^{-1}}.
$$

Il vento ha quindi componenti verso ovest e verso sud.

Vengono inoltre introdotte perturbazioni iniziali nelle componenti orizzontali, nella parte bassa del dominio.

**Le perturbazioni servono a favorire lo sviluppo del moto turbolento.** Successivamente il campo evolve secondo le equazioni del moto.

### 2.2 Temperatura potenziale iniziale

La temperatura potenziale iniziale è uniforme:

$$
\theta_0=300.15\,\mathrm{K}.
$$

La temperatura potenziale è la temperatura che una particella d’aria avrebbe se fosse portata a una pressione di riferimento attraverso una trasformazione adiabatica.

È utile per descrivere la stabilità atmosferica perché permette di confrontare particelle d’aria che si trovano a pressioni diverse.

Un profilo verticale uniforme di temperatura potenziale rappresenta una condizione iniziale di stratificazione neutra.

## 3. La superficie esercita uno sforzo sul vento

Vicino al mare, lo scambio di quantità di moto con la superficie rallenta il flusso.

Le celle della griglia non risolvono direttamente tutti i processi molto vicini alla superficie. Per questo viene utilizzato un modello di parete basato sulla Monin–Obukhov similarity theory, o MOST.

La lunghezza di rugosità imposta è:

$$
z_0=0.0002\,\mathrm{m}.
$$

Il parametro $z_0$ descrive la rugosità aerodinamica della superficie. Non è l’altezza di un’onda risolta.

### 3.1 Calcolo della velocità di attrito

La relazione utilizzata dal modello ha la forma:

$$
u_\tau
=
\frac{\kappa\langle s\rangle}
{\ln(z_b/z_0)-\psi_m}.
$$

Qui:

- $u_\tau$: velocità di attrito;
- $\kappa$: costante di von Kármán, pari a $0.41$ nella configurazione;
- $s$: modulo della velocità orizzontale all’altezza di riferimento del modello;
- $\langle s\rangle$: media orizzontale di questo modulo;
- $z_b$: altezza di riferimento del modello di parete;
- $z_0$: lunghezza di rugosità;
- $\psi_m$: correzione dovuta alla stabilità atmosferica.

Il modulo della velocità orizzontale è:

$$
s=\sqrt{\widetilde U^2+\widetilde V^2}.
$$

In condizioni neutre, la correzione di stabilità si annulla:

$$
\psi_m=0.
$$

La relazione diventa quindi:

$$
u_\tau
=
\frac{\kappa\langle s\rangle}
{\ln(z_b/z_0)}.
$$

**Il modello usa la velocità del vento vicino alla superficie per stimare l’intensità dello scambio di quantità di moto con il mare.**

L’altezza $z_b$ del modello di parete e l’altezza di $100\,\mathrm{m}$ della forzante atmosferica hanno ruoli diversi.

### 3.2 Collegamento tra velocità di attrito e sforzo

La velocità di attrito è legata al modulo dello sforzo superficiale:

$$
u_\tau
=
\sqrt{\frac{|\boldsymbol{\tau}_0|}{\rho}}.
$$

Quindi:

$$
|\boldsymbol{\tau}_0|
=
\rho u_\tau^2.
$$

Qui:

- $\boldsymbol{\tau}_0$: sforzo superficiale, espresso in pascal;
- $\rho$: densità dell’aria;
- $u_\tau$: scala di velocità associata allo sforzo.

**La velocità di attrito non è lo sforzo stesso:** è una velocità che ne rappresenta l’intensità.

Lo sforzo calcolato viene applicato come condizione al contorno inferiore.

## 4. Il solver calcola l’evoluzione del vento

L’equazione della quantità di moto filtrata è:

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
C_i+B_i+\widetilde f_i.
$$

La continuità incompressibile è:

$$
\frac{\partial\widetilde U_i}{\partial x_i}=0.
$$

Gli indici ripetuti implicano una somma sulle tre direzioni spaziali.

### 4.1 Evoluzione temporale e advezione

Il termine:

$$
\frac{\partial\widetilde U_i}{\partial t}
$$

descrive come cambia la velocità nel tempo in un punto fisso.

Il termine:

$$
\widetilde U_j
\frac{\partial\widetilde U_i}{\partial x_j}
$$

descrive il trasporto di quantità di moto da parte del flusso.

Il vento trasporta quindi le variazioni di velocità da una regione all’altra.

### 4.2 Pressione modificata

Il termine:

$$
-\frac{\partial p^{\mathrm{mod}}}{\partial x_i}
$$

rappresenta l’accelerazione associata al gradiente di pressione modificata.

La pressione modificata include la parte isotropa dello stress SGS ed è espressa come pressione divisa per densità:

$$
p^{\mathrm{mod}}
=
\frac{\widetilde P}{\rho}
+
\frac{2}{3}k_r.
$$

Nella formulazione atmosferica, la pressione usata qui esclude il contributo idrostatico di riferimento.

Questo permette di trattare separatamente il contributo di buoyancy associato alle differenze di temperatura rispetto allo stato di riferimento.

### 4.3 Diffusione viscosa

Il termine:

$$
\nu
\frac{\partial^2\widetilde U_i}{\partial x_j\partial x_j}
$$

descrive la diffusione molecolare della quantità di moto.

La viscosità cinematica è:

$$
\nu=\frac{\mu}{\rho},
$$

dove:

- $\mu$: viscosità dinamica;
- $\rho$: densità.

Nella configurazione:

$$
\mu=1.85\times10^{-5}\,\mathrm{Pa\,s},
\qquad
\rho=1.19\,\mathrm{kg\,m^{-3}},
$$

quindi:

$$
\nu\simeq1.55\times10^{-5}\,\mathrm{m^2\,s^{-1}}.
$$

La diffusione viscosa tende a ridurre le differenze di velocità tra regioni vicine.

### 4.4 Modello SGS

Il termine:

$$
-\frac{\partial\tau_{ij}^{r}}{\partial x_j}
$$

rappresenta l’effetto delle scale non risolte sul campo di velocità risolto.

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

- $\nu_r$: viscosità turbolenta SGS;
- $C_s=0.135$: coefficiente di Smagorinsky usato nel caso ABL;
- $\Delta$: larghezza del filtro, legata alla griglia;
- $\widetilde S_{ij}$: tensore di deformazione del campo risolto.

Il tensore è:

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

con modulo:

$$
|\widetilde S|
=
\sqrt{2\widetilde S_{ij}\widetilde S_{ij}}.
$$

**Il modello di parete rappresenta lo scambio con la superficie; il modello SGS rappresenta l’effetto delle scale non risolte nel dominio.**

## 5. Le forze specifiche della configurazione ABL

### 5.1 Accelerazione di Coriolis

Il termine di Coriolis è:

$$
C_i
=
-2\epsilon_{ijk}\Omega_j\widetilde U_k.
$$

Qui:

- $\epsilon_{ijk}$: simbolo di Levi-Civita, che seleziona i prodotti tra componenti e i loro segni;
- $\Omega_j$: componente del vettore di velocità angolare terrestre;
- $\widetilde U_k$: componente della velocità filtrata.

La stessa relazione in forma vettoriale è:

$$
\boldsymbol{C}
=
-2\boldsymbol{\Omega}\times\widetilde{\boldsymbol{U}}.
$$

Questo termine descrive la deviazione del moto osservata nel sistema di riferimento che ruota con la Terra.

Nella configurazione viene utilizzata la latitudine di Ravenna:

$$
\varphi=44.43^\circ.
$$

**Coriolis modifica la direzione del moto; non rappresenta l’attrito con la superficie.**

### 5.2 Buoyancy

Il termine di buoyancy è:

$$
B_i
=
-g_i\beta(\widetilde\theta-\theta_0),
$$

con:

$$
\beta\simeq\frac{1}{\theta_0}.
$$

Qui:

- $g_i$: componente dell’accelerazione gravitazionale;
- $\beta$: coefficiente di espansione termica;
- $\widetilde\theta$: temperatura potenziale filtrata;
- $\theta_0$: temperatura potenziale di riferimento.

L’accelerazione gravitazionale è:

$$
\boldsymbol{g}=(0,0,-9.81)\,\mathrm{m\,s^{-2}}.
$$

Se una regione ha:

$$
\widetilde\theta>\theta_0,
$$

il contributo verticale di buoyancy è diretto verso l’alto.

Se invece:

$$
\widetilde\theta<\theta_0,
$$

è diretto verso il basso.

Nella configurazione neutra, con temperatura potenziale uniforme e senza forzante termica superficiale, le differenze di temperatura potenziale sono assenti o trascurabili. Di conseguenza:

$$
B_i\simeq0.
$$

**Il termine è incluso nella formulazione e attivato nella configurazione, ma questo non significa che produca una buoyancy significativa nel caso neutro.**

### 5.3 Forzante atmosferica

Il termine:

$$
\widetilde f_i
$$

rappresenta la forzante ABL.

Nella configurazione, la forzante mantiene la velocità media orizzontale prescritta all’altezza:

$$
z_f=100\,\mathrm{m}.
$$

Le componenti obiettivo sono:

$$
U_{\mathrm{target}}=-4.081863\,\mathrm{m\,s^{-1}},
$$

$$
V_{\mathrm{target}}=-2.242462\,\mathrm{m\,s^{-1}}.
$$

Il solver determina la forzante necessaria per mantenere il vento medio verso questi valori all’altezza di riferimento.

**A differenza del caso MOSD, qui non viene semplicemente imposto un body force streamwise costante pari a $0.01$.**

La forzante ABL e lo sforzo superficiale hanno ruoli diversi:

- la forzante mantiene il vento medio prescritto;
- la superficie scambia quantità di moto con il flusso e lo rallenta vicino al fondo.

## 6. Trasporto della temperatura potenziale

Per il caso ABL viene risolta anche:

$$
\frac{\partial\widetilde\theta}{\partial t}
+
\frac{\partial(\widetilde U_j\widetilde\theta)}{\partial x_j}
=
-\frac{\partial\tau_{\theta j}}{\partial x_j}
+
\frac{\nu}{\mathrm{Pr}}
\frac{\partial^2\widetilde\theta}{\partial x_j\partial x_j}.
$$

Questa equazione descrive come viene trasportata la temperatura potenziale.

### 6.1 Variazione temporale

Il termine:

$$
\frac{\partial\widetilde\theta}{\partial t}
$$

descrive il cambiamento della temperatura potenziale nel tempo.

### 6.2 Trasporto da parte del vento

Il termine:

$$
\frac{\partial(\widetilde U_j\widetilde\theta)}{\partial x_j}
$$

descrive il trasporto della temperatura potenziale da parte del moto risolto.

### 6.3 Trasporto SGS

Il termine:

$$
-\frac{\partial\tau_{\theta j}}{\partial x_j}
$$

rappresenta il contributo delle scale non risolte.

Il flusso SGS di temperatura potenziale è:

$$
\tau_{\theta j}
=
\widetilde{\theta U_j}
-
\widetilde\theta\,\widetilde U_j.
$$

### 6.4 Diffusione molecolare

Il termine:

$$
\frac{\nu}{\mathrm{Pr}}
\frac{\partial^2\widetilde\theta}{\partial x_j\partial x_j}
$$

descrive la diffusione molecolare della temperatura potenziale.

Il numero di Prandtl laminare è:

$$
\mathrm{Pr}=0.7.
$$

Il rapporto $\nu/\mathrm{Pr}$ è la diffusività termica molecolare usata nell’equazione.

**Se la temperatura potenziale è inizialmente uniforme e non viene introdotto un flusso termico, non ci si aspetta lo sviluppo di un gradiente termico significativo.**

L’equazione viene comunque risolta, anche se il suo risultato può rimanere quasi costante.

## 7. Condizioni ai contorni

### 7.1 Direzioni orizzontali periodiche

Le direzioni $x$ e $y$ sono periodiche.

Il campo su un lato del dominio si collega a quello sul lato opposto. Questo permette di rappresentare una porzione di superficie che si ripete orizzontalmente.

La periodicità non impone un campo uniforme: all’interno del dominio possono svilupparsi strutture turbolente e variazioni spaziali.

### 7.2 Superficie inferiore

Al fondo viene applicato lo sforzo calcolato dal modello di parete.

Il vento vicino alla superficie influenza lo sforzo, e lo sforzo influenza la successiva evoluzione del vento.

### 7.3 Contorno superiore

Il contorno superiore è di tipo slip/symmetry:

$$
W=0,
$$

$$
\frac{\partial U}{\partial z}
=
\frac{\partial V}{\partial z}
=
0.
$$

Questo significa che:

- non c’è flusso attraverso il contorno superiore;
- le componenti orizzontali hanno gradiente verticale nullo al contorno.

Per la temperatura potenziale viene imposto gradiente normale nullo.

## 8. Come si collegano tutti i processi?

Durante l’evoluzione:

1. il solver dispone del campo attuale di velocità e temperatura potenziale;
2. il modello di parete calcola lo sforzo superficiale;
3. la forzante ABL mantiene la velocità media obiettivo a $100\,\mathrm{m}$;
4. Coriolis introduce la deviazione dovuta alla rotazione terrestre;
5. la temperatura potenziale determina l’eventuale contributo di buoyancy;
6. il modello SGS rappresenta l’effetto delle scale non risolte;
7. il solver aggiorna velocità, pressione e temperatura potenziale rispettando la continuità.

Il processo viene ripetuto per i successivi passi temporali.

**Nel caso neutro, la turbolenza è principalmente legata allo shear del vento, mentre la produzione associata alla buoyancy è trascurabile.**

Lo shear è la variazione della velocità con la posizione. Per esempio:

$$
\frac{\partial\langle U\rangle}{\partial z}
$$

descrive come la componente media streamwise cambia con l’altezza.

## 9. Dalla velocità alle statistiche della turbolenza

### 9.1 Media della velocità

La velocità media filtrata è:

$$
\left\langle\widetilde U_i\right\rangle.
$$

Le parentesi angolari rappresentano l’operatore di media scelto.

Una media orizzontale produce un profilo che dipende dall’altezza e, se non è stata effettuata anche una media temporale, dal tempo.

Una media temporale descrive invece il comportamento medio durante un intervallo selezionato.

**Un profilo mediato orizzontalmente a un certo istante e un profilo mediato anche nel tempo non sono la stessa cosa.**

### 9.2 Fluttuazioni risolte

Le fluttuazioni risolte sono:

$$
u_i^{\mathrm{res}}
=
\widetilde U_i
-
\left\langle\widetilde U_i\right\rangle.
$$

Misurano quanto la velocità si discosta dal valore medio scelto.

### 9.3 Stress di Reynolds risolti

Gli stress risolti sono:

$$
R_{ij}^{\mathrm{res}}
=
\left\langle
u_i^{\mathrm{res}}u_j^{\mathrm{res}}
\right\rangle.
$$

Le componenti normali misurano le varianze delle fluttuazioni nelle tre direzioni.

Le componenti:

$$
\left\langle
u_1^{\mathrm{res}}u_3^{\mathrm{res}}
\right\rangle
$$

e:

$$
\left\langle
u_2^{\mathrm{res}}u_3^{\mathrm{res}}
\right\rangle
$$

descrivono il trasporto verticale delle due componenti orizzontali della quantità di moto dovuto alle fluttuazioni risolte.

### 9.4 TKE risolta

L’energia cinetica turbolenta risolta è:

$$
k_{\mathrm{res}}
=
\frac{1}{2}
\left\langle
u_i^{\mathrm{res}}u_i^{\mathrm{res}}
\right\rangle.
$$

Esplicitando la somma:

$$
k_{\mathrm{res}}
=
\frac{1}{2}
\left[
\left\langle(u_1^{\mathrm{res}})^2\right\rangle
+
\left\langle(u_2^{\mathrm{res}})^2\right\rangle
+
\left\langle(u_3^{\mathrm{res}})^2\right\rangle
\right].
$$

Rappresenta l’energia cinetica media delle fluttuazioni risolte per unità di massa.

Le sue unità sono:

$$
\mathrm{m^2\,s^{-2}}.
$$

Un valore maggiore indica fluttuazioni risolte complessivamente più intense rispetto alla media utilizzata.

## 10. Intervallo temporale di analisi

La simulazione arriva fino a:

$$
t_{\mathrm{end}}=23400\,\mathrm{s}.
$$

L’accumulo delle statistiche considerate inizia a:

$$
t_{\mathrm{start}}=16200\,\mathrm{s}.
$$

L’intervallo è quindi:

$$
T=23400-16200=7200\,\mathrm{s}=2\,\mathrm{h}.
$$

La parte iniziale permette al flusso di svilupparsi a partire dalle condizioni imposte.

**La scelta di un intervallo di media non dimostra da sola che tutte le statistiche siano convergenti.** La convergenza va valutata osservando la loro evoluzione.

## 11. Cosa è imposto e cosa viene calcolato?

| Quantità | Ruolo nella simulazione |
|---|---|
| Dimensioni del dominio e griglia | Imposte |
| Velocità e perturbazioni iniziali | Imposte |
| Velocità media obiettivo a $100\,\mathrm{m}$ | Imposta |
| Temperatura potenziale iniziale | Imposta |
| Rugosità superficiale $z_0$ | Imposta |
| Latitudine per Coriolis | Imposta |
| Forzante necessaria a mantenere il vento obiettivo | Determinata durante la simulazione |
| Sforzo superficiale | Calcolato dal modello di parete |
| Velocità di attrito $u_\tau$ | Calcolata dal modello di parete |
| Velocità, pressione e temperatura potenziale | Calcolate dal solver |
| Stress di Reynolds e TKE risolti | Calcolati dalle statistiche della velocità |

## 12. Differenza principale rispetto al caso MOSD

| Aspetto | Ravenna ABL | MOSD |
|---|---|---|
| Superficie | Rappresentata attraverso rugosità e modello MOST | Onda prescritta rappresentata nel modello MOSD |
| Coriolis | Incluso | Assente |
| Buoyancy | Incluso nella formulazione, trascurabile nel caso neutro | Assente |
| Temperatura potenziale | Equazione risolta | Non utilizzata nel caso considerato |
| Forzante | Mantiene il vento medio prescritto a un’altezza di riferimento | Accelerazione streamwise costante |
| Velocità di attrito | Calcolata dal modello di parete | Presente anche un valore di riferimento imposto per forzante e normalizzazione |

**In entrambi i casi il solver calcola l’evoluzione del vento; i modelli di parete stabiliscono come la superficie scambia quantità di moto con il flusso.**
