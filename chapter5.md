---
title: Mott physics and glassiness on the FCC lattice
bibliography:
  - references.bib
numbering:
  heading_1: true
  heading_2: true
  heading_3: true
  myst:
    enable_extensions: ["attrs_inline", "attrs_block"]
---


(chap-mott-fcc)=
# Mott physics and glassiness on the FCC lattice

In the previous chapter we saw how geometrical frustration in the triangular lattice disfavours Neel order and promotes complex non-collinear states. 
There are several families of compounds based on three dimensional frustrated lattices. The  complexity of the these structures has prevented a detailed exploration of Mott physics and the possible magnetic phases.


## Background

Unlike in two dimensions (2D), there is no organized body of work probing the interplay of geometric frustration and Mott physics in three dimensions (3D). In 3D there are intriguing experimental results on disparate systems (@148-jacs, @148-Nb-flux, @148-res-elm, @148-opt-phu, @c60-phd, @c60-rev, @c60-nat, @c60-nmr, @dp-CaRe, @dp-LiRuYRu, @dp-LiReYRe, @dp-YMo, @dp-InRe, @pyr-Mo-sf1, @pyr-Mo-sf2, @pyr-Mo, @pyr-Ir-msl, @pyr-Ir-jpsj, @pyr-Ir-anHall, @pyr-Ir-cdyn, @pyr-Ir), whose common features do not seem to have been noticed. The 3D frustrated Mott systems are realized on face centered cubic (FCC) and pyrochlore lattices. They both involve connected tetrahedra, disallowing Neel order in the insulating phase. The FCC examples include the Ga cluster compounds (@148-jacs, @148-Nb-flux, @148-res-elm, @148-opt-phu), alkali fullerides, A$_3$C$_{60}$ (@c60-phd, @c60-rev, @c60-nat, @c60-nmr), and the double perovskites (@dp-CaRe, @dp-LiRuYRu, @dp-LiReYRe, @dp-YMo, @dp-InRe). The pyrochlore examples include the rare earth molybdates (@pyr-Mo-sf1, @pyr-Mo-sf2, @pyr-Mo) and iridates (@pyr-Ir-msl, @pyr-Ir-jpsj, @pyr-Ir-anHall, @pyr-Ir-cdyn, @pyr-Ir). Most of these materials, at ambient pressure (@chem-press), are insulators close to a Mott insulator-metal transition (IMT). Despite the wide chemical variety, several striking features seem to be common:

1. _Magnetic state_: The Mott phase often has no long range magnetic order down to the lowest temperature, only short range antiferromagnetic correlations and sometimes a hint of 'spin freezing' (@dp-InRe, @dp-LiRuYRu, @dp-YMo, @dp-LiReYRe, @pyr-Mo-sf1, @pyr-Mo-sf2). However, many of these systems have large Weiss constant $\theta_{CW}$ (see @theta_cw), suggesting strong antiferromagnetic exchange. This indicates a high degree of frustration in such systems.
2. _Unusual metal_: The Mott insulator can be driven metallic by applying pressure. The resulting state is a  'non Fermi liquid' - with anomalously large low temperature resistivity and a negative temperature coefficient (@148-res-elm, @pyr-Mo, @pyr-Ir-cdyn, @pyr-Ir). At high pressure 'normal' metallic behaviour is observed.
3. _Anomalous Hall_: Several of these systems have non-coplanar antiferromagnetic correlation. For example GaNb$_4$Se$_8$ (@148-Nb-flux) exhibits long range non-coplanar antiferromagnetic order with $T_c\sim 30 K$. This can lead to anomalous Hall response, as already observed in the pyrochlore iridate Pr$_2$Ir$_2$O$_7$(@pyr-Ir-anHall).
4. _Spectral weight transfer_: The optical conductivity(@148-opt-phu, @pyr-Ir-cdyn) indicates that the insulator to metal transition involves transfer of spectral weight over a wide frequency window.
5. _Superconductivity_: Some of these systems, _e.g_, the cluster compounds (@148-res-elm) and the alkali fullerides (@c60-phd, @c60-rev, @c60-nat, @c60-nmr), show superconductivity at low temperature.

```{table}
:label: theta_cw

| Compound        | Structure  | $\theta_{CW}$ ($K$) | Reference               |
|---------------- | :--------: | :-----------------: | :---------------------: |
|GaNb$_4$Se$_8$   | FCC        | 300                 | @148-jacs, @148-Nb-flux |
|Cs$_3$C$_{60}$   | FCC        | 105                 | @c60-nat                |
|Ba$_2$YRuO$_6$   | FCC        | 571                 | @dp-LiRuYRu             |
|Sr$_2$InReO$_6$  | FCC        | 182                 | @dp-InRe                |
|Ba$_2$YMoO$_6$   | FCC        | 160                 | @dp-YMo                 |
|Y$_2$Mo$_2$O$_7$ | Pyrochlore | 200                 | @pyr-Mo-sf2             |

Curie constants $\theta_{\text{CW}}$ of some of the FCC and pyrochlore compounds.
```

The first three features  are direct consequences of frustration which promotes non-coplanarity and short range correlation, in contrast to collinear long range order. The last two are more generic to Mott physics. We will show that the single band Hubbard model on the FCC lattice helps us understand the connection between  magnetism and transport in a subset of these materials (@148-res-elm, @148-opt-phu). Based on our solution of the Mott problem on the FCC lattice we establish the following.

- In the ground state, increasing interaction leads, successively, to transition from a paramagnetic metal (PM) to a spin glass metal (SGM), a spin glass 'insulator' (SGI), and then an antiferromagnetic insulator (AFI). The spin glass arises without the presence of any _extrinsic disorder_, consistent with several frustrated materials. The AFI has flux like order (defined later) at weaker coupling, and 'C type' order in the very strong coupling Heisenberg limit.
- The $T_c$ scales in the ordered phase, as well as the notional glass transition temperature $T_{SG}$, are a tiny fraction, $\sim$ a few percent, of the hopping scale due to the frustration.
- While the AFI phase has a clear gap and divergent resistivity as temperature $ T \rightarrow 0$, the spin glass insulator has a pseudogap in the density of states, non Drude optical response in the optical conductivity, and _large but finite resistivity_ at $T=0$ with with negative temperature coefficient ($d\rho/dT<0$).

The results above, although obtained for the FCC lattice, have much in common with observations on the pyrochlores.

We have found  little theoretical work on the magnetic phases or the Mott transition in the FCC lattice. A very early calculation explored a restricted set of mean field states (@mf-fcc) but, in contrast to 2D, there does not seem to be any cluster dynamical mean field theory (C-DMFT) result handling the combination of correlation and frustration.

As before we study the following model at half filling:

\begin{equation}
H=-t\sum_{\langle ij\rangle\sigma}\left[c^{\dagger}_{i\sigma}c_{j\sigma}+\text{h.c.}\right]
-\mu\sum_i n_i
  + U\sum_{i}n_{i\uparrow}n_{i\downarrow}
\end{equation}

The $\langle ...\rangle$ denote nearest neighbours on the FCC lattice. We set $t=1$ as the reference energy scale. $\mu$ controls the electron density, which we maintain at half filling $n=1$. $U >0$ is the Hubbard repulsion. Using the Hubbard-Stratonovich (HS) approach used in the last chapter, we get the following effective Hamiltonian $H_{eff}$ which describes electrons moving in the spatially fluctuating background of classical ${\bf m}_i$ fields (where ${\tilde\mu} = \mu - \frac U2$)

\begin{equation}
H_{eff}=
-t\sum_{\langle ij\rangle\sigma}\left[c^{\dagger}_{i\sigma}c_{j\sigma}+\text{h.c.}\right]
- {\tilde \mu} N 
- \frac{U}{2}\sum_{i}{\bf m}_{i}\cdot\vec{\sigma}_{i}
+ \frac{U}{4}\sum_{i}{\bf m}_{i}^{2}
\end{equation}

We can write this as sum of electronic and classical part $H_{eff} = H_{el}\{{\bf m}_i\} + H_{cl}\{{\bf m}_i\}$, where $H_{cl}\{{\bf m}_i\}= \frac U4\sum_i {\bf m}_i^2$. The $\{{\bf m}_i\}$ configurations follow the distribution

\begin{equation}
P\{{\bf m}_i\} \propto 
\textrm{Tr}_{cc^{\dagger}} e^{-\beta (H_{el} +  H_{cl}) } 
\end{equation}

Retaining the spatial fluctuations of ${\bf m}_i$ allows us to estimate $T_c$ scales, and access the crucial thermal effects on transport. Within the static HS approximation $H_{eff}$ and $P\{{\bf m}_i\} $ define a coupled fermion-local moment problem. This is similar to the 'double exchange' problem,
with the crucial difference that the moments are self generated (and drive the Mott transition) and are not fixed in size.

As before we use a Monte Carlo technique, now on lattices upto $N=12 \times 12 \times 12$ in size, with clusters of size $N_c=4 \times 4 \times 4$.
For characterising the magnetic state we calculate the thermally averaged structure factor $S({\bf q})$ at each temperature. The onset of rapid growth in $S({\bf q})$ at some ${\bf q} = {\bf Q}$, say, with lowering $T$, indicates a magnetic transition. Electronic properties like density of states, optical conductivity etc, are calculated by diagonalizing $H_{el}$ on the full lattice for equilibrium $\{{\bf m}_i\}$ configurations. Since the MC
ground state can be affected by annealing protocol, wherever possible we have tested it against variational choices of $\{{\bf m}_i\}$.

In the next @chap5-gs, we discuss the ground state. In @chap5-thermal, we take up the finite temperature physics in detail, including the behaviour of the auxiliary fields, the  density of states across the Mott transition, and transport and optical properties. This is followed by a section comparing our results with recent measurements on the FCC based Ga cluster compounds. We then conclude the chapter.

(chap5-gs)=
## Ground state

At $T=0$, the Monte-Carlo based sampling becomes the minimization process

$$
{\delta \over {\delta {\bf m}_i}} \langle H_{eff}\{{\bf m}_i\} \rangle = 0
$$

Please note that ${\bf m}_i$ need not be periodic. We observe the following with growing $U/t$ in the ground state.

1. At low $U$ the minimization leads to a state with vanishing moments $m_i=\vert {\bf m}_i \vert = 0$. This holds for $U < U_{c1} \sim 4t$.
2. There is a weakly discontinuous transition to a state with non-zero $m_i$ at $U_{c1}$. For $U_{c1} < U < U_{c2}$, where $U_{c2} \sim 6.7t$, the ground state involves finite $m_i$, with a finite width distribution $P(m,U)$ (see later) but no long range order. The system behaves like a spin glass (SG) with short range 'flux like' correlations.
3. Beyond $U_{c2}$ the ground state has long range flux like order till $U \sim 20t$, beyond which the virtual hopping generated exchange is effectively nearest neighbour and we obtain 'C type' order, as expected (@gvoz) for the AF Heisenberg model on the FCC lattice.


```{figure}
:label: sqfcc2d-U5

(sqfcc2d-U5-a)=
![](./figures/mott_fcc/sqfcc2d-U5-Tp01.png)
(sqfcc2d-U5-b)=
![](./figures/mott_fcc/sqfcc2d-U7-Tp01.png)
(sqfcc2d-U5-c)=
![](./figures/mott_fcc/sqfcc2d-U20-Tp01.png)


Two dimensional cross sections of the structure factor data $S({\bf q})$ at low temperature, $T=0.01$ for: top row: $U=5$ in the spin-glass region, middle row: $U=7$ for flux like order, and bottom: $U =20$ for C type order. Each row has color plots of $S({\bf q})$ in the $q_x$, $q_y$ with selected $q_z=0,\pi,\frac{\pi}{2},\pi,\frac{3\pi}{2}..$.
```

@sqfcc2d-U5 shows the structure factor that emerges from annealing the system to low temperature at three values of $U$. For $U/t=5$, top row, the pattern does not show any signature of long range order but does have moments as @pm-dos-lowT reveals. At $U/t=7$ the structure factor (middle row) shows flux like order, with a fairly large moment, while at $U/t=20$ the magnetic order is C type.

At $U/t=5$ the density of states, @pm-dos-lowT right panel, is almost featureless. The system is a metal, to be cross checked later via actual resistivity calculation. At the two larger values of $U$ there is a clear gap in the spectrum and the system is an insulator. The DOS plots reveal that between the simple metal and the hard gap insulator there is a pseudogap phase. That turns out to have insulating resistivity as we will see later.

We now move to a quick analysis of the weak coupling and strong coupling phases using the same tools that we used for the triangular lattice.

```{figure}
:label: pm-dos-lowT

![](./figures/mott_fcc/pm_fcc_lowT.pdf)
![](./figures/mott_fcc/dos_fcc_lowT.pdf)

Low temperature behaviour: The left panel shows the distribution $P(m)$ of the magnitude of the moments. Right: the electronic DOS in the corresponding backgrounds. Notice the broad distribution with a small mean that arises at intermediate $U$, and the much sharper (ideally $\delta$ function) $P(m)$ at larger values of $U$. The DOS shows a pseudogap in the glassy phase.
```

### Weak Coupling

In the 2D triangular lattice we could get some insight about the low $U$ magnetic state by examining the RPA susceptibility based on $\chi_0({\bf q})$. In that problem the peak location of $\chi_0$ provided a hint about possible magnetic order.

We tried the same calculation in the FCC case but visualisation of the data is now more difficult. Instead of attempting to show a 3D plot of $\chi_0$
we have shown cross sections of $\chi_0({\bf q})$ in the $q_x,q_y$ plane for various choices of $q_z$. The two rows in @chi-scfcc show data for the FCC (top row) and the simple cubic lattice (bottom row). The simple cubic case has a clear peak at $(\pi,\pi,\pi)$ while the the FCC result shows a featureless $\chi_0$ with the value ranging from $0.1-0.2$ as one moves over the Brillouin zone.

```{figure}
:label: chi-scfcc

![](./figures/chi-fcc-2d.png)
![](./figures/chi-sc-2d.png)

2D cross sections of tight binding susceptibility $\chi_{0}({\bf q})$ for (Top) the FCC lattice and (Bottom) the simple cubic lattice. The figures are in $q_x,q_y$ planes, for selected $q_z$ values shown in the figures in the range [0, $2\pi$].
```

Remembering that at weak coupling we can use an effective model of the form

$$
H_{eff}({\bf m}) \sim 
\sum_{ij} (-\chi^0_{ij} {\bf m}_i.{\bf  m}_j +
{{ \vert {\bf m}_i \vert^2} \over U} \delta_{ij} )
=
 \sum_{q} ( - \chi_0({\bf q}) + {1 \over U} )
\vert {\vec m}_{\bf q} \vert^2
$$

to locate the instability, the $\chi_0$ result suggests that a simple ordered state may not be the optimal solution. What we discover instead is that for $U$ beyond a threshold $U_{c1}$ the system generates a small moment which freezes into a glassy state (with short range flux like correlations), see @sqfcc2d-U5-a.


The moment is not large enough, near $U_{c1}$, to kill the metallic state, but it generates a residual resistivity. With growing $U$ the density of states shows a pseudogap, and increasingly larger resistivity and for $U > U_{c2}$ the spectrum shows a hard gap. Within our resolution that is also where the moments order into a long range flux like pattern.

### Strong coupling

At very strong coupling, deep into the Mott phase, the leading order virtual hopping process generates the effective model

$$
H_{eff}({\bf m}) = 
\sum_{ij} {{t_{ij}^2} \over U} {\bf  m}_i.{\bf m}_j
$$

For nearest neighbour $t_{ij}$ this is the classical antiferromagnetic Heisenberg model on the FCC lattice. Had we retained the quantum dynamics of the ${\bf m}_i$ we would have obtained the $S=1/2$ quantum Heisenberg model.

The classical model has been well studied (@heis-fcc1, @heis-fcc2, @heis-fcc3, @heis-fcc4), and extensive Monte Carlo results suggest the occurence
of 'C type' order, see @conf-fcc, right. The nearest neighbour model has large degeneracy in $J({\bf q})$\cite{heis-fcc1}, however the thermal
effects, and a small next nearest neighbour coupling, select collinear configuration.

Our results in the large $U$ limit confirm this, and also generate the correct $T_c$ scale $\sim 0.6t^2/U$. At weaker coupling but still in the Mott state we obtain a flux like configuration, @conf-fcc left, as the ground state, probably because longer range hopping processes generate multispin couplings favouring non coplanar order.


```{figure}
:label: conf-fcc

| ![](./figures/mott_fcc/flux-1.png) | ![](./figures/mott_fcc/ctype-1.png) |
| ---------------------------------- | ----------------------------------- |

The ${\bf m}_i$ configuration in the flux state (left) and the C-type state (right). The FCC lattice points ${\bf X}_i$ are shown by green spheres, and the ${\bf m}_i$ fields by red arrows.
```


(chap5-thermal)=
## Finite temperature properties

### Phase diagram

The ground state, as we have discussed, involves the sequence PM $\rightarrow$ SGM $\rightarrow$ SGI $\rightarrow$ AFI (flux and then C type) with increasing interaction. The main issues of interest in characterising the finite $T$ phases are:

- The $T_c$, and glass transition scale $T_g$.
- The single particle DOS in terms of gap or pseudogap.
- The transport character, {\it i.e}, $d\rho/dT >0$ or $d\rho/dT <0$.

The nature of magnetic order and $T_c$ is established from the structure factor peak. In the absence of a ordering peak in the structure factor the 'relaxation time' yields an estimate of freezing temperature. These are discussed in the next section.


```{figure} ./figures/mott_fcc/phd_fcc.pdf
:label: phd-fcc
:width: 9.0cm

The $U-T$ phase diagram. In ground state, upon increasing $U/t$, the system goes from PM (with no local moments) to successively, spin glass SGM, SGI (with disordered local moments), then to ordered AFI. At finite temperature the system also has a paramagnetic (Mott) insulating (PI) phase. The magnetic transition temperature $T_c$, and the spin glass freezing temperature $T_{SG}$ (see text), are indicated. We show the extrapolation of the $T_c \sim 0.6\frac{t^2}{U}$ asymptote, that describes the $U/t \gg 1$ transition, to highlight the large deviation from the short range Heisenberg result. The PG region involves a pseudogap in the density of states.
```

Overall, the phase diagram @phd-fcc indicates that $T_c$ deep in the Mott phase follows the Heisenberg result, but is already significantly different by the time $U/t =10$. For $U \lesssim 9t$ the size of the local moment itself diminishes rapidly, due to increase in itinerancy, and the $T_c$ falls sharply.

Below $U_{c2} \sim 6.7t$ we have a glassy phase where, the ${\bf m}_i$ field seem to freeze at low temperature. We make a crude estimate of the
'freezing temperature' from the MC based local relaxation time (@binder-young), $\tau_{av}(T,U)$ (discussed in the next section @chap5-aux). If the system undergoes an ordering transition, on lowering $T$, there is a rapid growth in $\tau_{av}$ accompanied by a growth in the structure factor $S({\bf q})$ at the ${\bf q}$'s associated with long range order (LRO).

For a glass transition, one observes similar growth in $\tau_{av}$, without any signatures in  $S({\bf q})$. For $U > U_{c2}$ we observe LRO as well as a rapid increase in $\tau_{av}$ at a single temperature $T_c(U)$. For the window $U_{c1} < U < U_{c2}$, however, $\tau_{av}$ rises, at a temperature we call $T_{SG}(U)$, _without associated LRO_. We have also `heated' the system up from $T=0$ and discovered that any assumed ordered state is quickly destabilized, while the $m_i$ moments themselves survive. $T_{SG}$ varies in the manner shown in @phd-fcc, vanishing for $U < U_{c1}$ where there are no local moments. The freezing scale monotonically increases from $U/t \sim 4$ and matches the $T_c$ of the flux phase at $U/t \gtrsim 7$.

The large $U/t$ regime is obviously gapped due to the presence of large moments, which prevent double occupancy, and the small $U/t$ regime has a density of states that is weakly renormalised with respect to the band result. At intermediate $U$, where the moments are small {\bf and}
disordered the electron spectrum only shows a suppression of weight at the Fermi level and not a full gap. This window is marked as PG in the phase diagram. Any mean field treatment of the magnetic problem would have yielded a 'band structure' for the electrons. The novelty in the present case, with respect to the triangular lattice situation, is that the PG window survives down to $T=0$ due to the presence of disordered local moments. The DOS will be shown in detail in a later subsection.

```{figure} ./figures/mott_fcc/pm_fcc_Udep.pdf
:label: pm-fccU
:width: 9.4cm
:height: 5cm

$U$ dependence of the $P(m)$ distribution at (a) $T$=0.03$t$ showing weak $\bar{m}$, and broad distribution around it in the correlated metal to, progressively stronger $\bar{m}$, and sharper distribution in the AFI with increasing $U$. (b) The same for $T$=0.2$t$, where all the $U$ have progressively become broader and with higher $\bar{m}$, as compared to those in (a).
```

The 'metallic' and 'insulating' characterisation is done by examining the temperature derivative $d \rho/dT$. We will see the detailed resistivity later. For the moment notice that in addition to the obvious crossover from insulating to metallic behaviour with  decreasing interaction we can have an I-M crossover (in a narrow $U/t$ window) by increasing temperature as well.


(chap5-aux)=
### Auxiliary fields


We first consider the magnitude distribution of the auxiliary field. In @pm-fccU and @pm-fccT we have shown the evolution of $P(m)$ of the auxiliary fields ${\bf m}_i$. @pm-fccU(a) and @pm-fccU(b) show the $U$ dependence, respectively, at low temperature, $T=0.03$, and high temperature, $T=0.2$. 
@pm-fccT(a)-(c) shows the temperature evolution at three representative values of $U$, (a) $U=5.2t$ when the system is a SG metal, (b) $U$=$6.2t$, and
(c) $U$=$6.7t$ when in SG insulator. The trends in the broadening of the distribution with increasing temperature and interaction strength are qualitatively same as in two dimensions.

We calculate the structure factor $S(\bf q)$
$$
S({\bf q}) = \frac{1}{N^2}\sum_{ij}\langle{\bf m_{i}}
\cdot{\bf m_{j}}\rangle e^{i{\bf q}\cdot({\bf r}_i-{\bf r}_j)}
$$

for the angular spatial correlation, and the average relaxation time $\tau_{av}$ to get the correlation in the 'MC' time.

\begin{equation}
  \label{eq:tav}
  \tau_{av}(T,U) = \frac 1N\sum_i\int_0^{t_{max}} dt
  \langle {\bf m}_i(0).{\bf m}_i(t) \rangle
\end{equation}

```{figure} ./figures/mott_fcc/pm_fcc_Tdep.pdf
:label: pm-fccT
:width: 14.0cm
:height: 5cm

Temperature dependence of the $P(m)$ distribution at three fixed $U$ in the SG window. (a) $U=5.2t$, (b) $U$=$6.2t$ and (c) $U$=$6.7t$.
```

In @sq-corr-fcc we have shown the temperature dependence of the structure factor and the relaxation time. The onset of rapid growth in $S(\bf q)$ at some ${\bf q}$, defines onset of long range order, while the particular sets of ${\bf q}$s define the precise nature of the order. The onset of rapid growth in $\tau_{av}$, shows the tendency of 'freezing' of the auxiliary fields ${\bf m}_i$ in the `MC' time. The freezing temperatures, $T_{SG}$ and the magnetic transition temperature $T_{c}$ are marked in the figure as onset of growing $S({\bf q})$ and $\tau_{avg}$ respectively. Beyond $U_{c2}$, till $U\lesssim 20$, we get a 'flux', phase, after which we get the 'C type' antiferromagnetic phase, which have the growing set of ${\bf q}$ mentioned in the table \ref{tabqfcc}. The  nature of these states is shown in @conf-fcc.

```{table}
:label: tabqfcc


|Phase  | ${\bf q}$                                                                           |
| :---: | :---------------------------------------------------------------------------------: |
|Flux   | ($\pi$,$\pi$,0),(0,0,$\pi$),($\pi$,0,$\pi$),(0,$\pi$,0),(0,$\pi$,$\pi$),($\pi$,0,0) |
|C type | ($\pi$,$\pi$,0),(0,0,$\pi$)                                                         |

The ${\bf q}$s for the flux and C type.
```

```{figure} ./figures/mott_fcc/sq_corr_fcc.pdf
:label: sq-corr-fcc
:width: 9.0cm

Temperature dependence of $\tau_{av}(T,U)$, and $S({\bf q})$ at ${\bf q}_{flux}$. (a) $U=6$ where, $S({\bf q})$ shows no growth, down to $T=0$ for any ${\bf q}$, while $\tau_{av}$ starts growing around $T\sim 0.03$. (b)-(d) for $U=7,8,9$ respectively, where $S({\bf q})$ and $\tau_{av}$ both grow at the same temperature ($T_{c}=T_{SG}$).
```


(chap5-dospg)=
### Density of states


While in the insulating phase ($U > U_{c2}$) the system would have a gapped density of states (DOS), and in the metallic ($U < U_{c1}$) case is likely to have a featureless DOS, the glassy window in between may have unusual spectral features. @dos-fccU.(a)-(b) shows the DOS for varying $U/t$ at $T=0.03t$ and $T=0.20t$, respectively. For lack of space in the figure, the colour codes for $U/t$ are marked in panel (b) only. In panel (a), for $U \lesssim U_{c1}$ the DOS is featureless, but for $5.4 < U/t < 7.5$ it displays a pseudogap (PG), and for higher $U/t$ there is a clear gap. The large $U/t$ phase is magnetically ordered at this temperature. At the higher temperature in panel (b), where there is no trace of magnetic order, the PG feature extends over a much larger $U/t$ window. The weaker $U$ 'metals' in (b) have a deeper PG compared to panel (a), while the weak gap insulators now have a PG feature rather than a hard gap. Panel (b) essentially illustrates  the paramagnetic Mott transition on the FCC lattice.

```{figure} ./figures/mott_fcc/dos_fcc_Udep.pdf
:label: dos-fccU
:width: 10.0cm
:height: 5cm

$U$ dependence of density of states $N(\omega)$ at (a) $T$=0.03$t$ showing the crossover from correlated metal to AFI through a wide pseudogap window, and (b) $T$=0.2$t$, where the crossover is between the PM and a PI through a much wider pseudogap window.
```


```{figure} ./figures/mott_fcc/dos_fcc_Tdep.pdf
:label: dos-fccT
:width: 14.5cm
:height: 5cm

Temperature dependence of density of states $N(\omega)$ at three fixed $U$ in the SG window. See the thermally induced PG at weak $U=5.2t$ (a), the presence of the PG at $T=0$ itself for (b) $U$=$6.2t$ and (c) $U$=$6.7t$.
```

Panels @dos-fccT.(a)-(c) show the $T$ dependence of the DOS for three typical $U/t$ in the glassy window, where the ground state has frozen local moments. They all share the feature of thermally induced loss of low frequency weight which shows up at $\omega \sim U$. There is markedly less change with $T$ on the negative frequency side, particularly in panels (b) and (c), compared to positive frequencies. This is due to the large asymmetry in the tight binding DOS of the FCC lattice. There is a subtle low energy difference between panels (a)-(b) and panel (c). In (a)-(b) the loss in low frequency weight, within $\omega \sim \pm t$ is monotonic with $T$. In panel (c), however, which neighbours the AFI, the low frequency weight first _increases_ with $T$, upto $T \sim 0.1t$, and then again diminishes at higher temperature. Modest change of temperature, $T \sim 0.1t$, leads to large asymmetric shift of spectral weight from $\omega \sim 0$ to $\omega \sim U$.


(chap5-transport)=
### Transport and optics


@rho-fcc shows the resistivity $\rho(T,U)$. For $U < U_{c1}$ the resistivity is metallic ($\rho(T=0) = 0$) and and increases with temperature ($d\rho/dT>0$). For $U > U_{c2}$ the system is gapped at $T=0$, hence zero temperature resistivity diverges ($\rho(T = 0) \rightarrow \infty$), with negative temperature coefficient ($d\rho/dT<0$). These are the obvious metallic and insulating behaviour that one expects across a correlation driven transition.

```{figure} ./figures/mott_fcc/rho_fcc.pdf
:label: rho-fcc
:width: 10.0cm


(a)~$T$ and $U$ dependence of the resistivity, calculated in units of $\rho_0$=$\frac{{\hbar}a_0}{\pi e^2}$, $a_0$ being the lattice spacing (for $a_0\sim 3\AA$, $\rho_0\sim 60 \mu \Omega $cm). The PM window ($U < U_{c1}$) is metallic and the $T$=0 resistivity $\rho(0)$ vanishes.
In the SGM phase ($U_{c1} < U < U_c$) is metallic, but $\rho(0)$ is finite. In the SGI phase ($U_c < U < U_{c2}$) $\rho(0)$ is finite, insulating and rapidly grows with $U$. For $U > U_{c2}$ the ground state has 'flux' order and a gapped spectrum (insulating), $\rho(0)$ is infinite. For the weakly insulating ground states ($(U - U_c)/U_c \ll 1$) increasing $T$ leads to a crossover to metallic state. (b) The variation of the $\rho(0)$ with $U/t$. (c) The same for average moment $m$ at $T=0$.
```

For $U_{c1}<U<U_{c2}$, however, the $T=0$ resistivity is _finite_, with positive slope ($d\rho/dT >0$) for $U_{c1} <U<U_c$, where $U_c \approx 5.8t$, and with negative slope ($d\rho/dT <0$) for $U_c<U<U_{c2}$. This behaviour would usually not be expected in a translation invariant system, and arises because of the scattering of electrons from the 'frozen' local moments in the SG phase. The growth of $m(U)$, the mean magnitude of $m_i$, leads to the enhanced scattering with increasing $U$ and finally the divergence of $\rho(0)$ due to the opening of a gap. The variation of $\rho(0)$ and $m$ with $U/t$ are shown in panels (b) and (c) respectively. We characterize the system as metallic, at a given $T$ and $U$, when the slope $d\rho/dT>0$, and insulating when $d\rho/dT <0$. With this convention, an 'insulator' may have finite spectral weight at $\omega =0$ in the optical conductivity $\sigma(\omega)$.


```{figure} ./figures/mott_fcc/opt_fcc_Udep.pdf
:label: opt-fccU
:width: 10.0cm
:height: 5cm

Optical conductivity $\sigma(\omega)$ in units of $\sigma_0$=$\frac 1{\rho_0}$, on the same $U$,$T$ set as @dos-fccU(a)-(b). On increasing $U/t$, at low $T$ (a) the response evolves from a Drude metal to the Mott AFI through a non Drude regime, and at large $T$ (b) it shows similar evolution from the PM to a PI, where no Drude peak is visible down to $U=5t$. The peak locations have moved to higher $\omega$, and overall scales of $\sigma(\omega)$ are halved.
```

```{figure} ./figures/mott_fcc/opt_fcc_Tdep.pdf
:label: opt-fccT
:width: 14.5cm
:height: 5cm

Temperature dependence of the Optical conductivity $\sigma(\omega)$ at the same $U$ set as @dos-fccT(a)-(c) in the SG window. The weak moment system (a) shows essentially broadening of Drude response with increasing $T$. The larger moment system (b) shows a non Drude response with low $\omega$ weight suppressed with $T$. Panel (c) shows an SG with large $\rho(0)$. The very low $\omega$ weight (on the scale of the PG) _increases with $T$_, while the weight at $\omega\sim U$ reduces with increasing $T$.
```

@opt-fccU, and @opt-fccT show the optics for the same parameter choice as the DOS figure. Panels (a)-(b) show the evolution of $\sigma(\omega)$ across
the metal-insulator transition, between the PM and AFI at $T=0.03t$, and between the PM and PI at $T=0.20t$. There is a clear window of non Drude 
response at low $T$, roughly corresponding to the PG regime in @dos-fccU(a). In @opt-fccU(b) the non Drude window in $U/t$ has increased as in @dos-fccU(b) with a general suppression in the magnitude of $\sigma(\omega)$. The @opt-fccT(a)-(c) show the suppression of low frequency optical weight, with some of it appearing at $\omega \gtrsim U$. Unlike the single particle DOS, the total optical weight is not conserved and varies with the kinetic energy. At $U/t = 6.7$, the very low frequency optical response is non monotonic in $T$, showing a quick increase and then a gradual suppression. This directly relates to the behaviour of $\rho(T)$ in @rho-fcc(a).

### Discussion

We have highlighted a host of magnetic, transport and spectral features associated with Mott phenomena on the FCC lattice. However, like all many body methods, our approach too is approximate. We  touch upon the possible shortcomings before attempting to relate our results to experiments.


**Ground state:** The ground state that we access through MC is equivalent to the unrestricted Hartree-Fock (UHF) result, but _with no assumptions about translational symmetry_. It is easy to see some of the qualitative effects of dynamical fluctuations in ${\bf m}_i$ and $\phi_i$, that we have neglected, at $T=0$.
These would have the following consequences:

1. They would convert the $U < U_{c1}$ band metal to a correlated metal.
2. They would introduce quantum spin fluctuations in the large $U$ antiferromagnetic phases.
3. They would possibly shift $U_{c1}$ to a larger value, since the correlated metal competes better with the local moment phase, and would survive to larger $U$.
4. The intermediate window 'spin glass' that appears within the static approximation might be converted to a spin liquid with slowly fluctuating moments. A recent calculation on the triangular lattice demonstrates how longer range and multi-spin interactions arise on a frustrated Mott insulator and can lead to a spin liquid ground state (@pcut).

We have tried various Monte Carlo protocols, and they all seem to lead to a spin glass state at intermediate coupling. However, it would be useful
to check the size dependence in more detail, and also possible metastability of this state.

**Thermal effects:** Our approach captures the correct thermal fluctuations of the ${\bf m}_i$, without any assumption about long range order in the background. This in turn allows us to capture a $T_c$ that has the qualitatively correct $U$ dependence. With growing temperature, but staying at $T \ll U$, these classical thermal fluctuations should reasonably describe the magnetic background, and its effect on the electrons. Our results suggest the organization of a broad class of experiments.

1. We find that a non-coplanar spin configuration dominates the Mott phase, and pressure induced metalization leads to a weak moment 'spin frozen' state with short range non-coplanar correlations. This is consistent (@148-Nb-flux, @c60-nmr, @c60-phd) with observations on GaTa$_4$Se$_8$, FCC A$_3$C$_{60}$, and double perovskite materials.
2. Beyond the pressure driven IMT the materials exhibit (@148-res-elm, @pyr-Mo, @pyr-Ir-jpsj, @pyr-Ir-cdyn) very high $\rho(0)$, and $d\rho/dT < 0$. Our results show how this can arise from the presence of disordered local moments strongly coupled to the itinerant electrons, leading to large scattering. In the Ga cluster materials these local moments emerge from correlation effects, while in the pyrochlores(@pyr-Mo) they are already present as localized $a_{1g}$ electrons.
3. The very recent optical measurement (@148-opt-phu) in GaTa$_4$Se$_8$ shows pronounced non Drude character in the metal near the IMT. This is consistent with our optics results for the PM to PI transition.

The correspondence above allows us to make two broad predicitions about Mott transition in these frustrated systems: (i) There should be a wide PG regime beyond the insulator-metal transition, persisting to $T=0$. This should be visible in tunneling and photo-emission spectra, and (ii) the thermally induced shift of single particle spectral weight would be _extremely asymmetric_. Weight at low positive frequencies is shifted to the scale of $\omega \sim U$, while the negative frequency spectrum remains almost unaffected. We have not probed the anomalous Hall response due to flux like correlations or possible superconductivity.

Let us now move to a quantitative comparison of our results with data available on the FCC based Gallium cluster compounds.

(chap5-exp)=
## Comparison with experiments

### Parameter estimation

The recent optical experiments on the cluster compound GaTa$_4$Se$_8$ (@148-opt-phu) show confirmation of a pressure driven Mott transition, consistent with earlier resistivity results(@148-res-elm), and suggest the appropriateness of a single band description. They also allow an estimate of the interaction strength, through optical conductivity data. The electronically active Ta$_4$ clusters live on a face centered cubic (FCC) motif, providing a clean example of an IMT in a three dimensional frustrated structure in, apparently, a single band context.

GaTa$_4$Se$_8$ had recently attracted attention due to electric field induced insulator to metal switching. Much, however, remains unknown about these materials, except (i) the unusual low temperature transport feature, near the IMT (@148-res-elm), of very large residual resistivity with a negative temperature coefficient, and (ii) the possibility of a non-coplanar ('all in all out') order at $T \sim 30$K in GaNb$_4$Se$_8$. Neither of these
are commonplace for materials near a Mott transition, and, we argue, arise from the interplay of frustration and correlation effects.

In this section, we use the single band Hubbard description for these materials, and 'calibrate' the pressure $(P)$ dependence of electronic parameters (see later) based on the optical conductivity data.

The band structure calculations that accompany the recent optical measurement suggest that despite the complex chemistry _only one band_, arising primarily from Ta $5d$ levels, is adequate to describe the tight binding electronic structure. That does not necessarily mean that nearest neighbour (NN) hopping will describe the electronic structure in detail, but for simplicity we assume that only NN hopping provides an adequate starting point. The
next task is to obtain a pressure dependent calibration, $t(P)$, for the hopping and estimate the interaction strength $U$.

The experimental optical conductivity, $\sigma_{exp}(\omega,P)$, shows a peak at $\omega_{p} \approx 550$meV when $P=0$. The peak frequency reduces slowly as $P$ increases to $10$ Gpa. For the insulating $P=0$ sample $\sigma_{exp}(\omega)$ basically probes the inter Hubbard band transitions, prompting the authors to infer that $U \approx 550$meV. In principle $U$ could be pressure dependent but apparently the Ta$_4$ clusters, from which
the $U$ arises, do not significantly compress with $P$. In that case the $P$ driven  Mott transition would arise from changing bandwidth. The authors indeed provide GGA based results for the bandwidth and interpret their results for $\sigma_{exp}(\omega)$ in terms of single site dynamical mean field theory (DMFT).

```{figure} ./figures/mott_fcc/exp_th_opt_fcc.pdf
:label: expth-opt-fcc

:width: 13.0cm
:height: 6.8cm

Comparison of the optical conductivity for calibrating the electronic parameters. (a) Experimental result $\sigma_{exp}(\omega)$ measured in GaTa$_4$Se$_8$ at various pressures and $T=300$K. The data is obtained by subtracting out the inter-band contribution as quantified in the experimental paper. (b) Our result $\sigma_{th}(\omega)$ for $U=500$meV and hopping parameters $t$ chosen to mimic the pressure dependence in the experiments.
Insets to panel (a), (i): comparison of the mid infrared peak height in $\sigma(\omega_p)$ between theory and experiment, (ii): comparison of the peak location $\omega_p$. Inset to (b): our choice of hopping parameter $t$ as function of pressure.
```

We proceed slightly differently. We treat $U$ as a pressure independent constant, close to but not necessarily $550$meV. We treat $t$ as a $P$ dependent parameter so that the key features, _i.e_, (i) the peak location $\omega_p$, and (ii) the magnitude at the peak, $\sigma(\omega_p)$, match between $\sigma_{exp}(\omega)$ and the theory result $\sigma_{th}(\omega)$. Specifically, we want $\omega_p(P)\vert_{expt} \approx \omega_p(t(P),U)\vert_{th}$ and $\sigma_{exp}(\omega_p,P) \approx \sigma_{th}(\omega_p,t(P),U)$, at $T=300$K. The quality of the match, for our choice of $t(P)$ is shown in @expth-opt-fcc and discussed further on. We find that $U=500$meV, and $t(P)$ ranging from $50$meV at $P=0$ to $70$meV at $P=10$ Gpa leads to a reasonable
match. We use the estimated $U$ and $t(P)$ to fix a _temperature independent_ calibration for electronic parameters in terms of $P$. From now on we phrase the theory results directly in terms of absolute temperature (Kelvin) and pressure (GPa) without always referring to $U/t$.

@expth-opt-fcc shows the optical conductivity comparison. The left panel shows the measured value $\sigma_{exp}(\omega,P)$, where we have subtracted
a pressure independent high frequency contribution as quantified by the experimenters. This was suggested by them so that the result could be analyzed within a 'one band' scenario, removing Ta-$5d$ to Se-$4p$ transitions. The right panel shows our $\sigma_{th}(\omega,t(P))$, where $t(P)$ has been chosen as in the inset to panel (b), and $U=500$meV and $T=300$K. The $t(P)$ calibration has been chosen to get a reasonable fit to the peak location, inset (ii) in panel (a), and the peak height, inset (i) in panel (a). We had varied the choice of $U$ to optimize the overall fit. Although the peak features match, note that $\sigma_{exp}(\omega,P)$ has a slower fall at high frequency, compared to the theory result. This possibly arises from the background subtraction process mentioned earlier and highlights the difficulty of separating intra-band and inter-band effects at high frequency. Having determined the electronic parameters by fitting $\sigma(\omega)$ at high temperature we now test the usefulness of the FCC Hubbard description by comparing the _temperature dependence_ of the d.c resistivity between experiment and theory.


```{figure} ./figures/mott_fcc/exp_th_rho_fcc.pdf
:label: expth-rho-fcc

:width: 11.0cm
:height: 6.6cm

(a). The resistivity $\rho(T)$ in GaTa$_4$Se$_8$, normalized to its value at 300K, for different pressures. Notice the intermediate pressure window where $\rho(T)$ is headed for a finite value at $T=0$ with $d\rho/dT <0$. (b). The 'pressure' and temperature dependence of the theoretically estimated resistivity, using the calibration shown in @expth-opt-fcc (inset of (b)). The pressures that correspond to experiment are marked, and we also show data for intermediate pressure values in the anomalous regime. The inset to panel (b) shows the absolute value of the model resistivity at $T=0$ and $T=300$K. Note that we have no phonon contribution or impurity scattering in the theory.
```

### Comparing the resistivity

@expth-rho-fcc shows the resistivity, the left panel shows the experimental result $\rho_{exp}(T,P)$, normalized to $\rho_{exp}(300K,P)$, while the right panel shows the theoretical result $\rho_{th}(T,P)$ similarly normalized. Note that our fit to the high frequency feature in $\sigma(\omega)$
in no way constrains the d.c resistivity. First the obvious features: (i) At low pressure, $P=4.8$ Gpa, both $\rho_{exp}$ and $\rho_{th}$ diverge as $T \rightarrow 0$. The experimental charge gap is estimated at $100$meV, our estimate at low temperature is about $105$meV (it weakens slowly with $T$). 
(ii) For $P \gtrsim 15$ Gpa both $\rho_{exp}$ and $\rho_{th}$ show usual metallic behaviour with $d\rho/dT >0$. The experimental result has a higher $T \rightarrow 0$ value probably due to the presence of impurity scattering.

Over an intermediate pressure window, $8$ Gpa $\lesssim P \lesssim 14.0 $ Gpa, however, $\rho_{exp}$ shows a large $T \rightarrow 0$ value, with $d\rho/dT <0$. It seems some scattering or localization mechanism survives in the system even after the charge gap is destroyed by pressure. Our result $\rho_{th}$ has a similar window, over a slightly different pressure range, $11.6$ Gpa $\lesssim P \lesssim 16.0 $ Gpa. While the numerical values for $\rho_{th}$ and $\rho_{exp}$ at a given pressure differ, the match in the qualitative trend is remarkable. The inset to panel (b) shows the absolute value
of $\rho_{th}$ at $T=0$ and $T=300$K. The high $T$ resistivity decreases smoothly with increasing $P$, _i.e_, decreasing $U/t$. The low $T$ resistivity
varies more dramatically, with a metal-insulator transition at $P \sim 11.5$ Gpa and a 'bad metal' (or weak insulator) phase for $11.5 < P < 16$ Gpa.  
We feel the correspondence between $\rho_{exp}$ and $\rho_{th}$ is a strong test of the model. There is no way that just a fit to the high temperature $\sigma_{exp}(\omega)$ would automatically reproduce the complicated pressure and temperature dependence of $\rho_{exp}$. 'Impurity' and electron-phonon scattering are not included in our model.


```{figure} ./figures/mott_fcc/phd_fcc_clust.pdf
:label: clust-phd
:width: 9.0cm

The pressure-temperature phase diagram of GaTa$_4$Se$_8$ based on our result. The predicted ground state is a non-coplanar (flux) state for $0 < P < 11.5$ Gpa, and disordered local moment phase (spin glass) for $11.5 < P < 20$ Gpa. The spin glass would have insulating character for $ P < 16$GPa and metallic for $P > 16$ Gpa. At $P=0$ the flux phase has transition temperature $T_{AF}  \approx 23$K. The $T_{AF} $ slightly increases with $P$ and beyond $P \sim 10$ Gpa is replaced by a spin glass temperature $T_{SG}$. At high temperature the $P \lesssim 4$ Gpa phase would be a paramagnetic insulator (PI), the $P \gtrsim 20$ Gpa phase would be a paramagnetic metal, while the wide window in between would be pseudogapped (PG) with metallic or
insulating character as shown. Available data from experiments is marked in red: (i) the slightly lower bandwidth material GaNb$_4$Se$_8$ is believed to have flux like order with $T_{AF} \approx 30$K, (ii) the critical pressures $P_{c1}$ and $P_{c2}$ for change in transport character are indicated, (iii) The superconducting transition $T_{SC} \sim 6-8$K is marked.
```


### Predicted magnetic phases

@clust-phd shows our prediction for the $P-T$ phase diagram of GaTa$_4$Se$_8$ based on our solution of the FCC Mott problem and the $t(P)$ calibration.
We also superpose experimental data where available. Let us first comment on the ground state: (i) We suggest an antiferromagnetic insulating (AFI) state
with  non-coplanar 'flux' order for $P \lesssim P_{c1} \sim 11.5 $ Gpa. (ii) Beyond  $P_{c1}$ and upto $P \sim 20$ Gpa (beyond which we do not want to push $t(P)$) we see a disordered local moment (spin glass) phase. The magnitude of the moments decreases with increasing $P$. The spin glass would be insulating (SGI) for $P_{c1} < P < P_{c2}$, where $P_{c2} \sim 16$ Gpa, with an electronic pseudogap and $d\rho/dT <0$. Beyond $P_{c2}$ there should be
a spin glass metal (SGM) with a featureless density of states and $d\rho/dT >0$. Experimentally, the transport inferred $P_{c1} \sim 8$ Gpa, while $P_{c2} \sim 15$ Gpa. These are quite comparable to our $P_{c1} \sim 11.5$ GPa and $P_{c2} \sim 16$ GPa.



The transition temperature $T_{AF}$ at $P=0$ is $\approx 23$K, rises slightly with $P$, and beyond $P \sim 10$ Gpa is replaced by a spin glass transition temperature $T_{SG}$. While we do not know of measurements on the magnetic state in GaTa$_4$Se$_8$ the slightly smaller bandwidth GaNb$_4$Se$_8$ 'orders' at $T \sim 30$K at $P=0$, into, apparently, a flux like state. This point is marked at $P=0$, as suggestive of what one
could examine in GaTa$_4$Se$_8$.


```{figure} ./figures/mott_fcc/opt-dos-clust.pdf
:label: opt-dos-clust
:width: 14.0cm

Predicting the temperature dependence of the optical conductivity (top row) and the single particle density of states (bottom) in the vicinity of the insulator-metal transition. 5GPa is in the Mott phase and 18 GPa is in the metal.
```

### Predicted spectral features

@opt-dos-clust shows the temperature dependence of the optical conductivity and the DOS at three pressures. The three pressures we choose are (a) $P=18$ GPa, corresponding to a metallic ground state, (b) $P=13$ GPa, corresponding to a spin glass 'insulating' ground state, and (c) $P=5$ GPa where the ground state should be AFI. Note that the available optical data only shows the $P$ dependence at $T=300$K, so the results for $\sigma(\omega)$ in
@opt-dos-clust.(a)-(c) are detailed predictions for what to expect in the temperature dependence. The temperature legend, common to all panels, is shown
in panel (f).

Panel (c) shows the  behaviour of $\sigma(\omega)$ at $P=18$ GPa as $T$ increases from 20K to 200K. The low $T$ response is Drude like, with a peak at $\omega=0$, but for $T \ge 50$K there is the hint of the peak shifting to finite $\omega$ and the non Drude character is quite prominent at $T=200$K. 

## Conclusions

We have provided a comprehensive study of the Mott transition on the geometrically frustrated FCC lattice. Our results indicate that magnetic frustration can lead to a translation symmetry broken 'two fluid' state of itinerant electrons and disordered local moments between the paramagnetic metal and the antiferromagnetic insulator. The disordered phase involves an anomalously large residual resistivity, non Drude optical response, and a single particle pseudogap. The results establish a conceptual scheme for approaching 3D frustrated materials. We have made a quantitative description of the pressure driven Mott transition, in the cluster compounds AM$_4$X$_8$, based on the recent optical conductivity data, by calibrating the pressure
in terms of the bandwidth of the materials.

%%% Local Variables: 
%%% mode: latex
%%% TeX-master: "thesis_rajarshi"
%%% End: 
