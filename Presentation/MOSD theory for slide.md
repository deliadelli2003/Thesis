# Come funziona la simulazione MOSD

La simulazione segue questa sequenza:

**Onda prescritta → calcolo dello sforzo superficiale → evoluzione del flusso → calcolo delle statistiche turbolente.**

Il movimento dell’onda è imposto. Il solver calcola come il flusso risponde allo sforzo esercitato dalla superficie, insieme alle altre forze presenti nella simulazione.

## 1. Il movimento dell’onda è prescritto

La superficie ondosa è descritta da:

$$
\eta(x,t)=a\cos(k_wx-\omega t).
$$

I simboli rappresentano:

| Simbolo | Significato |
|---|---|
| $\eta(x,t)$ | Altezza della superficie rispetto al livello medio |
| $x$ | Coordinata nella direzione di propagazione |
| $t$ | Tempo |
| $a$ | Ampiezza dell’onda |
| $k_w$ | Numero d’onda |
| $\omega$ | Frequenza angolare |

L’ampiezza determina quanto l’onda si alza e si abbassa. Il numero d’onda determina la distanza tra le creste:

$$
\lambda=\frac{2\pi}{k_w}.
$$

La velocità con cui avanza una cresta è la velocità di fase:

$$
c=\frac{\omega}{k_w}.
$$

Nel mio caso:

$$
a=0.025,\qquad k_w=4,\qquad \omega=0.8,
$$

quindi:

$$
c=\frac{0.8}{4}=0.2.
$$

Questi valori sono prescritti e rimangono costanti. Il solver non calcola la crescita dell’onda o una variazione della sua velocità dovuta al vento.

A ogni passo temporale cambia la fase $k_wx-\omega t$: la forma dell’onda avanza e cambia la pendenza della superficie in ciascuna posizione.

**La griglia rimane ferma.** Il modello usa la geometria dell’onda per calcolare lo sforzo alla parete, senza deformare la griglia per seguire la superficie.

## 2. MOSD calcola lo sforzo superficiale

Lo sforzo MOSD è la somma di due contributi:

$$
\tau_{i3}^{\mathrm{MOSD}}
=
\tau_{i3}^{\mathrm{WPM}}
+
\tau_{i3}^{\mathrm{EQM}},
\qquad i=1,2.
$$

Qui:

- $i=1$ indica la direzione orizzontale $x$;
- $i=2$ indica la direzione orizzontale $y$;
- l’indice $3$ identifica la direzione verticale, normale alla parete inferiore.

Questi sforzi descrivono quindi lo scambio di quantità di moto orizzontale attraverso la superficie inferiore.

Nelle formule MOSD gli sforzi sono espressi **per unità di densità**, con unità di velocità al quadrato. Per ottenere uno sforzo dimensionale in pascal occorre moltiplicarli per la densità.

### Contributo WPM: effetto della geometria dell’onda

Il Windward Potential Flow Model rappresenta il contributo di form drag associato alla pressione sulla superficie inclinata.

La formula usata è:

$$
\tau_{i3}^{\mathrm{WPM}}
=
\frac{1}{\pi}
\left|
(\boldsymbol{u}^{\Delta}-\boldsymbol{C})
\cdot\widehat{\boldsymbol{n}}
\right|^2
|\nabla\eta|^2
H\left[
(\boldsymbol{u}^{\Delta}-\boldsymbol{C})\cdot\nabla\eta
\right]
\widehat n_i.
$$

Le quantità principali sono:

| Simbolo | Significato |
|---|---|
| $\boldsymbol{u}^{\Delta}$ | Velocità orizzontale LES alla quota usata dal wall model |
| $\boldsymbol{C}$ | Velocità di propagazione della superficie ondosa |
| $\nabla\eta$ | Gradiente orizzontale della superficie, cioè la sua pendenza e orientazione |
| $\widehat{\boldsymbol n}$ | Versore nella direzione di $\nabla\eta$ |
| $H$ | Funzione di Heaviside, che attiva il contributo sul lato sopravento |

Per l’onda che avanza soltanto lungo $x$:

$$
\boldsymbol C=(c,0).
$$

La differenza

$$
\boldsymbol{u}^{\Delta}-\boldsymbol C
$$

è la velocità del flusso vista rispetto all’onda.

Il modello usa questa velocità relativa e la pendenza locale per stimare lo sforzo. La funzione di Heaviside seleziona il lato sopravento rispetto al moto relativo.

### Contributo EQM: attrito della rugosità non risolta

L’Equilibrium Wall Model rappresenta l’effetto delle strutture superficiali più piccole, che la griglia non risolve:

$$
\tau_{i3}^{\mathrm{EQM}}
=
\frac12
c_f^{\mathrm{wm}}
\left(\mathrm{Re}_{\Delta},\frac{z_0}{\Delta}\right)
\widehat U_{\mathrm{LES}}^{\Delta}
\widehat u_i^{\Delta}.
$$

Qui:

- $\Delta$ è la quota alla quale il modello campiona la velocità;
- $z_0$ è la lunghezza di rugosità aerodinamica;
- $c_f^{\mathrm{wm}}$ è il coefficiente di attrito;
- $\widehat{\boldsymbol u}^{\Delta}$ è la velocità usata dall’EQM;
- $\widehat U_{\mathrm{LES}}^{\Delta}$ è il modulo di quella velocità.

Quando viene inclusa la velocità orbitale dell’acqua, questa viene sottratta alla velocità dell’aria per ottenere la velocità relativa usata dall’EQM.

I contributi WPM ed EQM vengono sommati e applicati come **condizione al contorno alla parete inferiore**.

## 3. Il solver aggiorna il campo di velocità

Nel caso MOSD non sono incluse Coriolis e buoyancy. L’equazione della quantità di moto filtrata è:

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

La tilde indica una quantità filtrata: in LES viene calcolato il moto risolto, mentre l’effetto dei moti più piccoli viene modellato.

Gli indici indicano le direzioni. Quando un indice compare due volte nello stesso termine, si somma sulle tre direzioni.

### Cambiamento locale nel tempo

$$
\frac{\partial\widetilde U_i}{\partial t}
$$

Descrive quanto cambia la velocità in una posizione fissa.

### Trasporto della velocità con il flusso

$$
\widetilde U_j
\frac{\partial\widetilde U_i}{\partial x_j}
$$

Una particella si sposta attraverso regioni con velocità diverse. Questo termine rappresenta il cambiamento associato al suo movimento, chiamato convezione.

### Gradiente di pressione

$$
-\frac{\partial p^{\mathrm{mod}}}{\partial x_i}
$$

Le differenze di pressione contribuiscono ad accelerare il flusso.

Qui $p^{\mathrm{mod}}$ è una pressione modificata divisa per la densità, che include anche la parte isotropa dello stress SGS.

La pressione viene determinata insieme alla velocità, rispettando la condizione di incomprimibilità:

$$
\frac{\partial\widetilde U_i}{\partial x_i}=0.
$$

### Diffusione molecolare

$$
\nu
\frac{\partial^2\widetilde U_i}{\partial x_j\partial x_j}
$$

La viscosità molecolare $\nu$ trasferisce quantità di moto tra zone vicine e tende a ridurre le differenze di velocità.

### Effetto dei moti non risolti

$$
-\frac{\partial\tau_{ij}^{r}}{\partial x_j}
$$

Questo termine rappresenta l’effetto degli sforzi SGS sul moto risolto.

Nel modello di Smagorinsky:

$$
\tau_{ij}^{r}=-2\nu_r\widetilde S_{ij}.
$$

La viscosità turbolenta modellata $\nu_r$ dipende dalla deformazione locale del flusso e dalla scala della griglia.

**Lo stress SGS nel dominio e lo stress MOSD alla parete non sono la stessa cosa:** il primo modella moti non risolti nel fluido, il secondo rappresenta l’interazione con la superficie.

### Body force

$$
(\widetilde f_1,\widetilde f_2,\widetilde f_3)
=
\left(
\frac{u_{\tau,\mathrm{ref}}^2}{h},0,0
\right).
$$

Con $u_{\tau,\mathrm{ref}}=0.1$ e $h=1$:

$$
\widetilde f_1=0.01.
$$

È un’accelerazione costante che fornisce quantità di moto lungo $x$. Non impone una velocità costante: il campo di velocità continua a evolvere.

### Collegamento con MOSD

Lo sforzo MOSD non compare come termine separato nell’equazione precedente perché entra attraverso la **condizione al contorno inferiore**.

Il solver usa l’equazione, la continuità e le condizioni al contorno per ottenere il campo di velocità al passo temporale successivo.

Poi MOSD usa la nuova velocità per aggiornare lo sforzo superficiale. Il procedimento viene ripetuto durante tutta la simulazione.

## 4. Dalla velocità si ottengono le statistiche turbolente

La LES produce un campo di velocità che varia nello spazio e nel tempo.

La fluttuazione risolta rispetto alla media è:

$$
u_i^{\mathrm{res}}
=
\widetilde U_i-\langle\widetilde U_i\rangle.
$$

Le parentesi $\langle\cdot\rangle$ indicano l’operatore di media, che deve essere specificato nell’analisi.

### Stress normali risolti

$$
\left\langle
u_i^{\mathrm{res}}u_i^{\mathrm{res}}
\right\rangle
\qquad \text{senza somma su } i
$$

Misurano l’intensità delle fluttuazioni in una singola direzione.

Per esempio, la componente streamwise è:

$$
\left\langle
u_1^{\mathrm{res}}u_1^{\mathrm{res}}
\right\rangle.
$$

### Stress di taglio risolto

$$
\left\langle
u_1^{\mathrm{res}}u_3^{\mathrm{res}}
\right\rangle
$$

Descrive la correlazione tra le fluttuazioni streamwise e verticali, associata al trasporto verticale di quantità di moto streamwise.

### Energia cinetica turbolenta risolta

$$
k_{\mathrm{res}}
=
\frac12
\left\langle
u_i^{\mathrm{res}}u_i^{\mathrm{res}}
\right\rangle
=
\frac12
\left(
\langle u_1^{\mathrm{res}}u_1^{\mathrm{res}}\rangle
+
\langle u_2^{\mathrm{res}}u_2^{\mathrm{res}}\rangle
+
\langle u_3^{\mathrm{res}}u_3^{\mathrm{res}}\rangle
\right).
$$

Qui l’indice ripetuto implica la somma sulle tre direzioni.

La TKE risolta misura l’energia delle fluttuazioni che la LES riesce a risolvere. Non include direttamente tutta l’energia dei moti SGS.

## 5. Cosa è imposto e cosa viene calcolato

| Imposto nella simulazione | Calcolato |
|---|---|
| Parametri e movimento dell’onda | Sforzo superficiale MOSD |
| Body force costante | Evoluzione di velocità e pressione |
| Griglia e condizioni al contorno | Stress SGS tramite il modello |
| Parametri del wall model e del modello SGS | Medie, stress di Reynolds risolti e TKE risolta |

Le statistiche turbolente risentono dell’intero flusso: onda, attrito, forcing, condizioni al contorno e sviluppo della turbolenza.

Perciò non rappresentano automaticamente il contributo della sola onda. Per isolare quell’effetto servirebbe un confronto o un’analisi dedicata.
