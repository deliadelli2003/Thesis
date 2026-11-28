# Come funziona la simulazione ABL di Ravenna

La sequenza è:

**Condizioni iniziali e superficie → forze sul flusso → evoluzione di velocità e temperatura → statistiche della turbolenza.**

Il solver calcola come evolve il vento sotto l’effetto della superficie, della rotazione terrestre e della forzante atmosferica.

## 1. Quale situazione viene rappresentata?

La simulazione rappresenta lo strato limite atmosferico, cioè la parte più bassa dell’atmosfera, direttamente influenzata dalla superficie.

Nel caso Ravenna:

- il dominio rappresenta una porzione di atmosfera sopra il mare;
- la superficie esercita uno sforzo sul vento;
- Coriolis rappresenta l’effetto della rotazione terrestre;
- una forzante mantiene il vento medio prescritto a un’altezza di riferimento;
- viene risolta anche la temperatura potenziale.

**Le onde non vengono rappresentate esplicitamente.** L’effetto della superficie marina viene descritto attraverso la rugosità e il modello di parete.

Le coordinate sono:

```math
(x_1,x_2,x_3)=(x,y,z).
```

Le direzioni sono:

- $x$: est;
- $y$: nord;
- $z$: verticale positiva verso l’alto.

Le componenti della velocità sono:

```math
(U_1,U_2,U_3)=(U,V,W).
```

Una componente $U$ negativa indica moto verso ovest. Una componente $V$ negativa indica moto verso sud.

## 2. Dominio e condizioni iniziali

Le dimensioni del dominio sono:

```math
L_x=2560\,\mathrm{m},
\qquad
L_y=2560\,\mathrm{m},
\qquad
L_z=1280\,\mathrm{m}.
```

La griglia contiene:

```math
N_x=224,\qquad N_y=224,\qquad N_z=112.
```

Le dimensioni delle celle sono circa:

```math
\Delta x=\Delta y=\Delta z
\simeq11.43\,\mathrm{m}.
```

Il solver calcola la velocità sulla griglia. Gli effetti delle scale più piccole vengono rappresentati dal modello SGS.

### 2.1 Velocità iniziale

La velocità di riferimento impostata è:

```math
(U_0,V_0,W_0)
=
(-4.081863,-2.242462,0)
\;\mathrm{m\,s^{-1}}.
```

Il vento ha componenti verso ovest e verso sud.

Vengono inoltre introdotte perturbazioni iniziali nelle componenti orizzontali nella parte bassa del dominio.

**Le perturbazioni favoriscono lo sviluppo del moto turbolento.** Il campo evolve poi secondo le equazioni del moto.

### 2.2 Temperatura potenziale iniziale

La temperatura potenziale iniziale è uniforme:

```math
\theta_0=300.15\,\mathrm{K}.
```

La temperatura potenziale è la temperatura che una particella d’aria avrebbe se fosse portata a una pressione di riferimento attraverso una trasformazione adiabatica.

Permette di confrontare particelle d’aria che si trovano a pressioni diverse.

Un profilo verticale uniforme di temperatura potenziale rappresenta una stratificazione iniziale neutra.

## 3. La superficie esercita uno sforzo sul vento

Lo scambio di quantità di moto con la superficie rallenta il vento vicino al mare.

La griglia non risolve direttamente tutti i processi molto vicini alla superficie. Si utilizza quindi un modello di parete basato sulla Monin–Obukhov similarity theory, o MOST.

La rugosità aerodinamica imposta è:

```math
z_0=0.0002\,\mathrm{m}.
```

Il parametro $z_0$ descrive l’effetto aerodinamico della superficie. Non rappresenta l’altezza di un’onda risolta.

### 3.1 Velocità di attrito

La relazione del modello di parete ha la forma:

```math
u_\tau
=
\frac{\kappa\langle s\rangle}
{\ln(z_b/z_0)-\psi_m}.
```

Qui:

- $u_\tau$: velocità di attrito;
- $\kappa=0.41$: costante di von Kármán usata nella configurazione;
- $s$: modulo della velocità orizzontale all’altezza di campionamento;
- $\langle s\rangle$: media orizzontale di questo modulo;
- $z_b$: altezza di riferimento del modello di parete;
- $z_0$: lunghezza di rugosità;
- $\psi_m$: correzione per la stabilità atmosferica.

Il modulo della velocità orizzontale è:

```math
s=\sqrt{\widetilde U^2+\widetilde V^2}.
```

In condizioni neutre:

```math
\psi_m=0.
```

Quindi:

```math
u_\tau
=
\frac{\kappa\langle s\rangle}
{\ln(z_b/z_0)}.
```

**Il modello usa il vento vicino alla superficie per stimare l’intensità dello scambio di quantità di moto con il mare.**

L’altezza $z_b$ del modello di parete e l’altezza della forzante atmosferica a $100\,\mathrm{m}$ hanno ruoli diversi.

### 3.2 Collegamento con lo sforzo

La velocità di attrito è legata al modulo dello sforzo superficiale:

```math
u_\tau
=
\sqrt{\frac{|\boldsymbol{\tau}_0|}{\rho}}.
```

Equivalentemente:

```math
|\boldsymbol{\tau}_0|=\rho u_\tau^2.
```

Qui:

- $\boldsymbol{\tau}_0$: sforzo superficiale in pascal;
- $\rho$: densità dell’aria;
- $u_\tau$: scala di velocità associata allo sforzo.

**La velocità di attrito non è lo sforzo stesso:** ne rappresenta l’intensità attraverso una scala di velocità.

Lo sforzo viene applicato come condizione al contorno inferiore.

## 4. Equazioni che aggiornano il vento

L’equazione della quantità di moto filtrata è:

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
+C_i+B_i+\widetilde f_i.
\end{aligned}
```

La continuità incompressibile è:

```math
\frac{\partial\widetilde U_i}{\partial x_i}=0.
```

Gli indici ripetuti implicano una somma sulle tre direzioni spaziali.

### 4.1 Variazione temporale

```math
\frac{\partial\widetilde U_i}{\partial t}
```

Descrive come cambia la velocità nel tempo in un punto fisso.

### 4.2 Advezione

```math
\widetilde U_j
\frac{\partial\widetilde U_i}{\partial x_j}
```

Descrive il trasporto di quantità di moto da parte del flusso.

Il vento trasporta quindi le variazioni di velocità tra regioni diverse.

### 4.3 Pressione modificata

```math
-\frac{\partial p^{\mathrm{mod}}}{\partial x_i}
```

Rappresenta l’accelerazione associata al gradiente di pressione modificata.

La definizione è:

```math
p^{\mathrm{mod}}
=
\frac{\widetilde P}{\rho}
+\frac{2}{3}k_r.
```

La pressione è già divisa per la densità e include la parte isotropa dello stress SGS.

Nella formulazione atmosferica, la pressione utilizzata qui esclude il contributo idrostatico di riferimento.

Il contributo di buoyancy associato alle differenze di temperatura viene rappresentato separatamente.

### 4.4 Diffusione viscosa

```math
\nu
\frac{\partial^2\widetilde U_i}{\partial x_j\partial x_j}
```

Descrive la diffusione molecolare della quantità di moto.

La viscosità cinematica è:

```math
\nu=\frac{\mu}{\rho}.
```

Con:

```math
\mu=1.85\times10^{-5}\,\mathrm{Pa\,s},
\qquad
\rho=1.19\,\mathrm{kg\,m^{-3}},
```

si ottiene:

```math
\nu\simeq1.55\times10^{-5}\,\mathrm{m^2\,s^{-1}}.
```

La diffusione viscosa tende a ridurre le differenze di velocità tra regioni vicine.

### 4.5 Modello SGS

```math
-\frac{\partial\tau_{ij}^{r}}{\partial x_j}
```

Rappresenta l’effetto delle scale non risolte sul campo risolto.

Con Smagorinsky:

```math
\tau_{ij}^{r}=-2\nu_r\widetilde S_{ij},
```

dove:

```math
\nu_r=(C_s\Delta)^2|\widetilde S|.
```

Qui:

- $\nu_r$: viscosità turbolenta SGS;
- $C_s=0.135$: coefficiente utilizzato nel caso ABL;
- $\Delta$: larghezza del filtro legata alla griglia;
- $\widetilde S_{ij}$: tensore di deformazione.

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

**Il modello di parete rappresenta lo scambio con la superficie. Il modello SGS rappresenta l’effetto delle scale non risolte nel dominio.**

## 5. Forze specifiche della configurazione ABL

### 5.1 Coriolis

L’accelerazione di Coriolis è:

```math
C_i=-2\epsilon_{ijk}\Omega_j\widetilde U_k.
```

Qui:

- $\epsilon_{ijk}$: simbolo di Levi-Civita, che seleziona i prodotti tra componenti e i loro segni;
- $\Omega_j$: componente della velocità angolare terrestre;
- $\widetilde U_k$: componente della velocità filtrata.

In forma vettoriale:

```math
\boldsymbol{C}
=
-2\boldsymbol{\Omega}\times\widetilde{\boldsymbol{U}}.
```

Il termine descrive la deviazione del moto nel sistema di riferimento che ruota con la Terra.

La latitudine utilizzata è:

```math
\varphi=44.43^\circ.
```

**Coriolis modifica la direzione del moto e non rappresenta l’attrito superficiale.**

### 5.2 Buoyancy

Il termine di buoyancy è:

```math
B_i=-g_i\beta(\widetilde\theta-\theta_0),
```

con:

```math
\beta\simeq\frac{1}{\theta_0}.
```

Qui:

- $g_i$: componente dell’accelerazione gravitazionale;
- $\beta$: coefficiente di espansione termica;
- $\widetilde\theta$: temperatura potenziale filtrata;
- $\theta_0$: temperatura potenziale di riferimento.

La gravità è:

```math
\boldsymbol{g}
=
(0,0,-9.81)\,\mathrm{m\,s^{-2}}.
```

Se:

```math
\widetilde\theta>\theta_0,
```

il contributo verticale è diretto verso l’alto.

Se:

```math
\widetilde\theta<\theta_0,
```

è diretto verso il basso.

Nel caso neutro, con temperatura potenziale uniforme e senza forzante termica superficiale, le differenze sono assenti o trascurabili:

```math
B_i\simeq0.
```

**Il termine è attivato nella configurazione, ma non produce necessariamente una buoyancy significativa nel caso neutro.**

### 5.3 Forzante ABL

La quantità $\widetilde f_i$ rappresenta la forzante atmosferica.

Questa mantiene il vento medio prescritto all’altezza:

```math
z_f=100\,\mathrm{m}.
```

Le componenti obiettivo sono:

```math
U_{\mathrm{target}}
=
-4.081863\,\mathrm{m\,s^{-1}},
```

```math
V_{\mathrm{target}}
=
-2.242462\,\mathrm{m\,s^{-1}}.
```

Il solver determina la forzante necessaria a mantenere il vento medio verso questi valori all’altezza di riferimento.

**Non viene semplicemente imposto lo stesso body force costante del caso MOSD.**

La forzante ABL mantiene il vento medio, mentre la superficie esercita uno sforzo che influenza soprattutto la regione vicina al fondo.

## 6. Trasporto della temperatura potenziale

L’equazione è:

```math
\begin{aligned}
\frac{\partial\widetilde\theta}{\partial t}
+
\frac{\partial(\widetilde U_j\widetilde\theta)}{\partial x_j}
&=
-\frac{\partial\tau_{\theta j}}{\partial x_j}\\
&\quad
+\frac{\nu}{\mathrm{Pr}}
\frac{\partial^2\widetilde\theta}{\partial x_j\partial x_j}.
\end{aligned}
```

### 6.1 Variazione temporale

```math
\frac{\partial\widetilde\theta}{\partial t}
```

Descrive come cambia la temperatura potenziale nel tempo.

### 6.2 Advezione

```math
\frac{\partial(\widetilde U_j\widetilde\theta)}{\partial x_j}
```

Descrive il trasporto della temperatura potenziale da parte del vento risolto.

### 6.3 Trasporto SGS

```math
-\frac{\partial\tau_{\theta j}}{\partial x_j}
```

Descrive il contributo delle scale non risolte.

Il flusso SGS è:

```math
\tau_{\theta j}
=
\widetilde{\theta U_j}
-
\widetilde\theta\,\widetilde U_j.
```

### 6.4 Diffusione molecolare

```math
\frac{\nu}{\mathrm{Pr}}
\frac{\partial^2\widetilde\theta}{\partial x_j\partial x_j}
```

Descrive la diffusione molecolare della temperatura potenziale.

Nella configurazione:

```math
\mathrm{Pr}=0.7.
```

Il rapporto $\nu/\mathrm{Pr}$ è la diffusività termica molecolare.

**Con temperatura potenziale inizialmente uniforme e senza flusso termico superficiale, non ci si aspetta un gradiente termico significativo.**

L’equazione viene comunque risolta, anche quando il risultato rimane quasi costante.

## 7. Condizioni ai contorni

### 7.1 Periodicità orizzontale

Le direzioni $x$ e $y$ sono periodiche.

Il campo su un lato del dominio si collega al lato opposto. Questo rappresenta una porzione di superficie che si ripete orizzontalmente.

La periodicità non impone un campo uniforme: possono svilupparsi strutture turbolente e variazioni spaziali.

### 7.2 Superficie inferiore

Al fondo viene applicato lo sforzo del modello di parete.

La velocità influenza lo sforzo calcolato, e lo sforzo influenza la successiva evoluzione della velocità.

### 7.3 Contorno superiore

Il contorno superiore è di tipo slip/symmetry:

```math
W=0,
```

```math
\frac{\partial U}{\partial z}
=
\frac{\partial V}{\partial z}
=
0.
```

Quindi:

- il fluido non attraversa il contorno superiore;
- le componenti orizzontali hanno gradiente verticale nullo al contorno.

La temperatura potenziale ha gradiente normale nullo.

## 8. Collegamento tra i processi

Durante la simulazione:

1. il solver dispone del campo attuale di velocità e temperatura;
2. il modello di parete calcola lo sforzo superficiale;
3. la forzante ABL mantiene il vento medio obiettivo a $100\,\mathrm{m}$;
4. Coriolis introduce la deviazione dovuta alla rotazione terrestre;
5. la temperatura potenziale determina l’eventuale buoyancy;
6. il modello SGS rappresenta le scale non risolte;
7. il solver aggiorna velocità, pressione e temperatura potenziale.

Il processo viene ripetuto ai successivi passi temporali.

**Nel caso neutro la turbolenza è principalmente associata allo shear del vento, mentre il contributo della buoyancy è trascurabile.**

Lo shear indica una variazione della velocità con la posizione. Per esempio:

```math
\frac{\partial\langle U\rangle}{\partial z}
```

descrive come cambia la velocità media con l’altezza.

## 9. Statistiche della turbolenza

### 9.1 Velocità media

```math
\left\langle\widetilde U_i\right\rangle.
```

Le parentesi indicano la media scelta.

Una media orizzontale produce un profilo in funzione dell’altezza, che può ancora cambiare nel tempo.

Una media temporale descrive il comportamento durante un intervallo selezionato.

**Un profilo mediato orizzontalmente a un istante non è la stessa cosa di un profilo mediato anche nel tempo.**

### 9.2 Fluttuazioni risolte

```math
u_i^{\mathrm{res}}
=
\widetilde U_i
-
\left\langle\widetilde U_i\right\rangle.
```

Misurano lo scostamento della velocità dal valore medio.

### 9.3 Stress di Reynolds risolti

```math
R_{ij}^{\mathrm{res}}
=
\left\langle
u_i^{\mathrm{res}}u_j^{\mathrm{res}}
\right\rangle.
```

Le componenti normali misurano le varianze delle fluttuazioni nelle tre direzioni.

Le componenti:

```math
\left\langle
u_1^{\mathrm{res}}u_3^{\mathrm{res}}
\right\rangle
```

e:

```math
\left\langle
u_2^{\mathrm{res}}u_3^{\mathrm{res}}
\right\rangle
```

descrivono il trasporto verticale delle due componenti orizzontali della quantità di moto.

### 9.4 TKE risolta

```math
k_{\mathrm{res}}
=
\frac{1}{2}
\left\langle
u_i^{\mathrm{res}}u_i^{\mathrm{res}}
\right\rangle.
```

Esplicitando la somma:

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

È l’energia cinetica media delle fluttuazioni risolte per unità di massa.

Ha unità di:

```math
\mathrm{m^2\,s^{-2}}.
```

Un valore maggiore indica fluttuazioni risolte complessivamente più intense rispetto alla media utilizzata.

## 10. Intervallo temporale di analisi

La simulazione arriva a:

```math
t_{\mathrm{end}}=23400\,\mathrm{s}.
```

L’accumulo delle statistiche considerate inizia a:

```math
t_{\mathrm{start}}=16200\,\mathrm{s}.
```

L’intervallo è:

```math
T=23400-16200
=7200\,\mathrm{s}
=2\,\mathrm{h}.
```

La parte iniziale permette al flusso di svilupparsi dalle condizioni iniziali.

**La scelta di un intervallo di media non dimostra da sola la convergenza delle statistiche.** Questa va valutata osservando la loro evoluzione.

## 11. Cosa è imposto e cosa viene calcolato?

| Quantità | Ruolo |
|---|---|
| Dominio e griglia | Imposti |
| Velocità e perturbazioni iniziali | Imposte |
| Vento medio obiettivo a $100\,\mathrm{m}$ | Imposto |
| Temperatura potenziale iniziale | Imposta |
| Rugosità superficiale | Imposta |
| Latitudine | Imposta |
| Forzante necessaria a mantenere il vento obiettivo | Determinata durante la simulazione |
| Sforzo e velocità di attrito | Calcolati dal modello di parete |
| Velocità, pressione e temperatura potenziale | Calcolate dal solver |
| Stress di Reynolds e TKE risolti | Calcolati dalle statistiche |

## 12. Confronto con MOSD

| Aspetto | Ravenna ABL | MOSD |
|---|---|---|
| Superficie | Rugosità e modello MOST | Onda prescritta e modello MOSD |
| Coriolis | Incluso | Assente |
| Buoyancy | Attivata, ma trascurabile nel caso neutro | Assente |
| Temperatura potenziale | Equazione risolta | Non utilizzata nel caso considerato |
| Forzante | Mantiene il vento medio a un’altezza di riferimento | Accelerazione streamwise costante |
| Velocità di attrito | Calcolata dal modello di parete | Presente anche un valore di riferimento imposto |

**In entrambi i casi il solver calcola il vento, mentre il modello di parete descrive lo scambio di quantità di moto con la superficie.**
