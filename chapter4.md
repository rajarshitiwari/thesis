---
title: Mott transition on the anisotropic triangular lattice
bibliography:
  - references.bib
numbering:
  heading_1: true
  heading_2: true
  heading_3: true
  myst:
    enable_extensions: ["attrs_inline", "attrs_block"]
---

(chap-mott-tri)=
# Mott transition on the anisotropic triangular lattice

In chapter @chap-intro we qualitatively described the emergence of a Mott insulating state due to increasing interaction in the half-filled Hubbard model. This chapter discusses the Mott transition on the anisotropic triangular lattice in detail.
The lattice we use is shown in the @draw_tb. In terms of electron hopping it is equivalent to a square lattice with nearest neighbour
hopping $t$, and next neighbour hopping $t'$ along the (1,1) direction only. $t'=0$ leads to the usual square lattice, while $t'=t$ is the isotropic triangular lattice. $t'/t$ defines the degree of hopping anisotropy in the triangular lattice.

```{figure}
:label: draw_tb

| (a)                                 | (b)                        |
|---                                  |---                         |
| ![](./figures/draw_tb_triangle.pdf) | ![](./figures/draw_tb.pdf) |

Left: The triangular lattice with anisotropic hoppings $t$ and $t'$. Right: The equivalent square lattice with the same set of hoppings.
```


## Background

The Mott transition from a metal to an insulator, with increasing interaction strength, $U$, occurs at 'integer' filling in electron
systems (@mott-rev0). In the absence of magnetic instabilities this should occur when the interaction strength becomes comparable
to the bare bandwidth. In most cases, however, this strong coupling effect is pre-empted by a magnetic instability, which occurs when
the magnetic susceptibility $\chi({\bf q})$ diverges. Within the random phase approximation (RPA), which arises naturally in the static Hubbard-Stratanovich scheme, the magnetic susceptibility is given by

\begin{equation}
\label{susc}
 \chi({\bf q}) = {\chi_{0}({\bf q})\over {1 - U \chi_{0}({\bf q})}}
\end{equation}

If $\chi_0({\bf q})$ has a peak at ${\bf q} = {\bf Q}$, then RPA predicts an instability at this wavevector at $U_c = 1/\chi_0({\bf Q})$. If the predicted $U_c$ is large then RPA may not be a good guide to the susceptibility of the interacting electron system. Also,
if $\chi_0({\bf q})$ is featureless in terms of its ${\bf q}$ dependence the instability argument is not useful.

The simplest case of a square lattice with nearest neighbour hopping $t$ is well understood. There $\chi_0$ diverges at ${\bf q} = (\pi,\pi)$ at $T=0$ due to perfect nesting of the Fermi surface. As a result the magnetic instability occurs for infinitesimal $U$
to a ${\bf Q} = (\pi,\pi)$ spin density wave state. The large $U$ problem on this lattice also favours  ${\bf Q} = (\pi,\pi)$ (Neel) 
order. The ground state turns out to be an antiferromagnetic insulator at all $U$, with the magnitude of the moment, and the single particle gap, increasing monotonically with $U/t$.

The presence of $t'$ as in @draw_tb, has the following effects:

- There is no longer any divergence in $\chi_0({\bf q})$.
- For $t'/t$ in the range $t'/t=0-0.7$, the peak in $\chi_0({\bf q})$ is still at ${\bf Q} = (\pi,\pi)$ (@2dsusc0 upper panel) and the system still prefers Neel order but beyond  $U_c = 1/\chi_0({\bf Q})$.
- For for $t'>0.7t$, however, the maximum  shifts significantly away from ${\bf Q} = (\pi,\pi)$ (@2dsusc0 lower panel), so, as we will discover, the system may exhibit spiral order.
- At strong coupling $U/t \gg 1$, the Mott localized phase is described by a $S=1/2$ Heisenberg model. On the square lattice the resulting order is again at $(\pi,\pi)$. With growing $t'/t$ the progressively more frustrated structure reduces the stability of the Neel state. A spiral state may emerge at large $t'/t$.
- At a given $t'/$, the weak coupling and strong coupling wavevectors are in general not the same.


```{figure}
:label: 2dsusc0

| | | | |
|---                                     |---                                     |---                                     |---                                     |
| ![](./figures/mott_tri/susc_tp0p0.png) | ![](./figures/mott_tri/susc_tp0p2.png) | ![](./figures/mott_tri/susc_tp0p4.png) | ![](./figures/mott_tri/susc_tp0p6.png) |
| ![](./figures/mott_tri/susc_tp0p7.png) | ![](./figures/mott_tri/susc_tp0p8.png) | ![](./figures/mott_tri/susc_tp0p9.png) | ![](./figures/mott_tri/susc_tp1p0.png) |

Non-interacting magnetic susceptibility $\chi_{0}({\bf q})$ for anisotropic triangular lattice. We have $q_x$, $q_y$ on the $x$ and $y$ axes, in units of $\pi$ for each plot. The upper panel is for $t'=0,0.2,0.4,0.6$ where the maxima lies on, or around $\{\pi,\pi\}$, while in lower panel for $t'=0.7,0.8,0.9,1$ the maxima has shifted to incommensurate ${\bf q}$.
```

So, in contrast to the bipartite case, the dominant magnetic wave vector ${\bf Q}$ evolves from ${\bf Q}_0$ to ${\bf Q}_{\infty}$ as $U/t$ changes at finite $t'$. When ${\bf Q}$ is typically incommensurate, as we will see later, it generates smaller gap compared to Neel order (for moments of the same size). This leads to the possibility of a magnetic metal at intermediate coupling.

In a two dimensional system thermal fluctuations prevent long range order at finite temperature, and quantum fluctuations could suppress order even at $T=0$. Nevertheless an approximate solution of the magnetic problem, retaining classical thermal fluctuations can lead to valuable insight. In the present chapter we provide a comprehensive study of the Hubbard model in the anisotropic triangular lattice in the full $t'/t$ range of [0-1] over a wide range of $U/t$.

We use a real space new approach to the Mott transition, using auxiliary fields, that emphasizes the role of spatial correlations near the metal-insulator transition
(MIT). Our principal results, based on a combination of Monte Carlo (MC) on large lattices and variational minimization, are the following.

- We establish a ground state magnetic phase diagram in the $U/t-t'/t$ plane, and explore the finite temperature Mott transition by calculating transport and spectral functions at four representative cross sections of $t'/t=0,0.4,0.8,1$.
- The $U-T$ phase diagram is established for selected choice of $t'/t$. For $t'/t=0.8$, relevant for the $\kappa$-BEDT compounds, our results bear a strong resemblance to properties measured in these organics.
- At intermediate temperature, in the magnetically disordered regime, we obtain a strongly non Drude optical response in the metal, and predict a pseudogap (PG) phase over a wide interaction and temperature window.
- The electronic spectral function $A({\bf k},\omega)$ is _anisotropic_ on the Fermi surface, with both the damping rate and PG formation showing a clear angular dependence arising from coupling to incommensurate magnetic fluctuations.

We start with the Hubbard model defined on the anisotropic triangular lattice, defined as in @draw_tb and use the square lattice geometry with anisotropic hopping $t$ for nearest neighbours and $t'$ for the next nearest neighbours. As discussed in section @sec-meth-hubb, we used Hubbard Stratonovich transformation to decouple the interaction term, and after a sets of approximation, we have the following effective Hamiltonian equivalent to equation @eq-hs for the given hoppings:

\begin{eqnarray}\nonumber
  H_{eff}=-t\sum_{\langle ij\rangle\sigma}
\left[c^{\dagger}_{i\sigma}c_{j\sigma}+\textrm{h.c.}\right]
  -t'\sum_{(ij)\sigma}
\left[c^{\dagger}_{i\sigma}c_{j\sigma}+\textrm{h.c.}\right]\\
  +\sum_{i\sigma}(\frac{U}{2}-\mu)n_{i\sigma}
  -\frac{U}{2}\sum_{i}{\bf m}_{i}\cdot\vec{\sigma}_{i}
  +\frac{U}{4}\sum_{i}{\bf m}_{i}^{2}
\end{eqnarray}

We will set $t=1$ as the reference energy scale. $t'=0$ corresponds to the square lattice, and $t'=t$ to the isotropic  triangular lattice. The first two terms are just the tight binding parts for the anisotropic triangular lattice. Third term has constant shift of on-site energy. The last two terms are of crucial importance, in which the first term couples the electrons to the classical fields ${\bf m}_i$ with coupling $U/2$, and splits the on-site energy for two spins state by $\pm \frac{U|{\bf m}_i|}{2}$. The magnitude of the ${\bf m}_i$ field is controlled by the last term. $\mu$ controls the electron density, which we maintain at half-filling, $n=1$. $U > 0$ is the Hubbard repulsion.


(sec-gs2d)=
## Ground state phase diagram


```{figure}
:label: gs2dmott
:align: center

| (a)                                 | (b)                                |
| :---:                               | :---:                              |
| ![](./figures/mott_tri/gs_2d.pdf)   | ![](./figures/mott_tri/U_tp_m.png) |


Left/Top: The ground state phase diagram. The blue region denotes the Neel state characterized by ${\bf q}=(\pi,\pi)$. The thin red strip along $t'=1$ denotes the three sub-lattice $120^0$
spiral for which ${\bf q}=(\frac{2\pi}{3},\frac{2\pi}{3})$. The pink region represents incommensurate spirals at generic ${\bf q}$. A reduced scale of ${\bf q}-(\pi,\pi)$ shown as
green arrows is drawn as illustration in the spiral region. The black line is the metal insulator boundary based on gap in the state, so that region below it is gapless/metallic.
The lower white portion gives the non-magnetic $m=0$ solution. Right/Bottom: The color plot of the optimal $m$ in the $U-t'$ plane. The contours are visual guide to constant $m$.
```

First, let study the ground state (T=0) behaviour of the system for generic value of $U/t$, and $t'/t$. As mentioned in the section @sec-vm-gs, in order to get the ground state, one has to
minimize the total energy at half filling $E\{{\bf m}_i\} = E_{el}\{{\bf m}_i\} + E_{cl}\{{\bf m}_i\}$ with respect to the ${\bf m}_i$ fields. In a brute force minimization, for $N$ site lattice,
this would result in minimizing a function of $3N$ variable, which is an N-P hard problem, not to mention that calculation of the energy would involve numerical diagonalization for each
${\bf m}_i$ field. However, If we look for periodic solutions, the number of parameter to minimize with, becomes small and independent of system size $N$. Motivated by the simplicity
to solve and generality, we chose the variational set described by ${\bf m}_{i}=m(\cos{\bf q}\cdot{\bf x}_i,\sin{\bf q}\cdot{\bf x}_i,0)$ which describes a periodic field configuration, in which the
magnitude of the field at each lattice site is $m$, and its angular direction have periodicity of the period vector ${\bf q}$. Once we restrict to this set, the total energy becomes the function of the magnitude $m$ and the period ${\bf q}$, i.e., $E = E(m,{\bf q})$. Besides its calculation is fairly easy and we discussed it in section @sec-vm-gs. For a given $(U/t,t'/t)$, one gets the optimal $(m,{\bf q})$
after minimizing the total energy, which characterizes the electronic nature of the state.

```{figure}
:label: gnd-state-q

| (a) | (b) | (c) |
|---                                |---                                     |---                                  |
| ![](./figures/mott_tri/varQ0.pdf) | ![](./figures/mott_tri/chi_inv_tr.pdf) | ![](./figures/mott_tri/varQinf.pdf) |

The magnetic instability wavevector inferred in the weak coupling limit (panel (a)), the corresponding $\chi_0^{-1}\sim U_c$ (panel (b)), and the Heisenberg limit wavevector (panel (c)). These results set the rough `analytic' limits of the theory. A full optimisation based on the MC is needed at intermediate coupling. $\chi_0^{-1}$ should fall to zero as $t'/t \rightarrow 0$, accessing that requires calculation on much bigger lattices.
```

### Magnetic phases

In @gs2dmott (top/left) we have shown the ground state phase diagram, which summarizes the magnetic nature of the states in the $U-t'$ plane. The primary phases are collinear Neel order (G-type),
incommensurate spiral (SP) and three sub-lattice $120^0$ (at $t'=1$), which have non zero $m$ and ${\bf q}$ solutions. At lower $U$ and larger $t'$ one gets $m=0$ solutions giving uncorrelated metallic (non-magnetic) state. The $t'=0$ line stays at Neel order (G-type) for all $U/t$ values upto $U/t=0$, which continuously shrinks from the low $U$ side following the MIT line, and eventually is destabilized against spirals at $t'\approx 0.7$. Beyond $t'\approx 0.7$, we have spiral whose period ${\bf q}$ gradually shifts from ${\bf q}=(\pi,\pi)$ to ${\bf q}=(\frac{2\pi}{3},\frac{2\pi}{3})$, which is the ground
state for large $U$ limit for triangular lattice $t'=1$. In fact, at large $U$ it shifts along straight line connecting $(\pi,\pi)$ and $(\frac{2\pi}{3},\frac{2\pi}{3})$. The right panel of the figure
we have shown the optimal $m$ in the $U-t'$ plane. At lower $U$, the $m$ stays constant in the Neel region, and starts decreasing once in the spiral region, and eventually vanishes. Thus in general,
spiral phases have lower $m$ as compared to Neel phase at given moderate $U$.

A quick understanding can be obtained by examining the weak coupling and strong coupling limits. Within the RPA scheme the peak in $\chi_0({\bf q})$ decides the instability, as we have discussed before. 
Panel (a) in @gnd-state-q shows this wavevector ${\bf Q}_0(t'/t)$. Notice that it stays close to $(\pi, \pi)$ for $t'/t \lesssim 0.6$ and then shifts quickly. The corresponding $\chi_0^{-1} \sim U_c$ is shown in panel (b). These decide the weak $U$ instability and magnetic phase. For $U/t \gg 1$, deep in the Mott phase the system is a $J-J'$ Heisenberg model, and the wavevector for that, labelled ${\bf Q}_{\infty}$ is shown in panel (c). Remember that $J'/J = (t'/t)^2$.

The band susceptibility was calculated on sizes upto $200 \times 200$, but capturing the divergence of $\chi$ as $t'/t \rightarrow 0$ requires much bigger lattices.


### Density of states

```{figure}
:label: dos-T0


| ![](./figures/mott_tri/var_dos_tp0p0.pdf) | ![](./figures/mott_tri/var_dos_tp0p4.pdf)|
| --- | --- |
| ![](./figures/mott_tri/var_dos_tp0p8.pdf) | ![](./figures/mott_tri/var_dos_tp1p0.pdf)|

Density of states of the electron system at $T=0$, using the variationally minimised background (which is roughly consistent with MC results).
```

Recalling the tight binding dispersion $\epsilon_{\bf k}=-2t(\cos k_x+\cos k_y)-2t'\cos (k_x+k_y)$, and the dispersion, we had for generic spiral state for given ${\bf Q}$ and $m$,

$$
\epsilon_{\pm,{\bf k}} = \frac{1}{2}\left[\epsilon_{\bf k}+\epsilon_{\bf k-Q}
\pm\sqrt{(\epsilon_{\bf k}-\epsilon_{\bf k-Q})^{2}+U^{2}m^{2}}\right]
$$

one can easily see that, for ${\bf Q}=(\pi,\pi)$ (the Neel phase) $\epsilon_{\bf k}+\epsilon_{\bf k-Q}=0$ when $t'=0$. Thus eigenvalues get divided into two sets with $\epsilon_{+,{\bf k}}=-\epsilon_{-,{\bf k}}$, so that the gap at half filling has a lower bound of $Um$ (which is also the gap). Thus the Neel phase always has a gap for any nonzero value of $m$.

Given the optimised values of ${\bf Q}$ and $m$ at a given $U/t$ and $t'/t$ the density of states can be readily generated. We show such results in Fig.\ref{dos-T0} for four values of $t'/t$,
and $U/t= 3,~4,~6,~8$ in all four cases. It shows an insulating (gapped) state at all $U$ when $t'=0$, and the presence of a metal - with crossover to an insulating state at the larger $t'$ cases.

While the specific bandstructure here arises from the presence of long range order in the background, the survival of the large $U$ insulator at finite $T$ is not related to order at all. The finite temperature discussion will highlight this.

A word about the gap. The expression (min$\{\epsilon_{+,{\bf k}}\}$ - max$\{\epsilon_{-,{\bf k}}\}$) whenever greater than zero, gives the gap at half filling, but is difficult to calculate analytically for general value of $t'$ and ${\bf Q}$. We have hence numerically calculated the gap for the ground state, which is shown in @gap2dmott. This suggests that spiral, which have lower $m$ values
compared to Neel phase, tend to have smaller gap, as a result the metal insulator boundary (shown as black line in the phase diagram in @gs2dmott) which is the locus of zero gap, has a positive slope with $t'$.
Thus increasing $t'/t$ reduces the insulating character, and if $U/t$ is moderate, carries the system across the insulator to metal transition.

```{figure} ./figures/mott_tri/U_tp_gap.png
:width: 7.0cm
:height: 6.0cm
:align: center
:label: gap2dmott

The colour plot of the gap estimated in  ground state.
```

This summarizes the discussion of the ground state. As mentioned in the section @chap2-approxhub, the effective model we used, reduces to unrestricted Hartree-Fock at $T=0$, but with no assumption about the _translational symmetry_. It supports only static moment phases, usually either long range ordered, or non-magnetic ($m=0$). However, when we raise the temperature from $T=0$, the exact inclusion of the thermal fluctuations generated via the classical ${\bf m}_i$ fields, quickly improves the accuracy of the method with increasing temperature. In the next section we discuss the effect of the thermal fluctuations at finite temperature, on the ${\bf m}_i$ and their impact on electronic properties.

(chap4-phdTU)=
## Finite temperature properties

We accessed the finite temperature physics of the effective model using the real space Monte Carlo sampling discussed in section @sec-real-mc, on $N=24\times 24$ lattice. The system was _annealed_ from high enough temperature $T/t > 0.2$, to $T=0$ in discretized intervals. At each temperature, large number of samples of ${\bf m}_i$ were generated from the equilibrium distribution.

$$
P\{{\bf m}_i\} = { { Tr_{c,c^{\dagger}} e^{-\beta H_{el} } e^{-\beta H_{cl}} }
\over
\int {\cal D}{\bf m} Tr_{c,c^{\dagger}} e^{-\beta H_{el} } e^{-\beta H_{cl}} }
$$

These were used to analyze the spatial correlation and the ordering tendency of the fields. The electronic properties like density of states, optical conductivity, DC resistivity, spectral function etc., were calculated by taking the thermal average over each of these individual ${\bf m}_i$ configurations. The system was studied for different degree of hopping anisotropy $t'$ in the entire range of [0-1], and based the results of magnetic correlations, electronic properties and transport, we mapped out $U-T$ phase diagram.

### Phase diagrams

Below, we first summarize our results using $U-T$ phase diagram. Then, we discuss in detail the spatial correlations of the fields in section @chap4-spcorr. Then in the following sections we show how these correlations affect the electronic properties, specifically electronic density of states (section @chap4-dospg), transport (section @chap4-transport), the spectral
function and its anisotropy (@chap4-ak).

```{figure}
:label: phdtpUT

(phdtpUT-a)=
![](./figures/mott_tri/phd_tp0p0.pdf)
(phdtpUT-b)=
![](./figures/mott_tri/phd_tp0p4.pdf)
(phdtpUT-c)=
![](./figures/mott_tri/phd_tp0p8.pdf)
(phdtpUT-d)=
![](./figures/mott_tri/phd_tp1p0.pdf)

Finite temperature phase diagram, for four values of $t'/t$. (a)~$t'=0$, (b)~$t'=0.4$, (c)~$t'=0.8$, (d)~$t'=1$. The phases are paramagnetic metal (PM), paramagnetic insulator (PI), antiferromagnetic metal (AFM) and antiferromagnetic insulator (AFI). In (a), and (b) the AFM and AFI phases are simple Neel ordered, while in (c) and (d) these are non-collinear phases. PG indicates the pseudogap phase. T$_{corr}$ indicates the temperature at which magnetic correlation length becomes larger than lattice size. The MIT line defines the crossover from metallic to insulating character, based on transport.
```



In @phdtpUT, we have shown the interaction($U$)-temperature($T$) phase diagram, drawn at four representative values of $t'=0,0.4,0.8,1$. The low temperature result is equivalent to UHF, and leads to a transition from an uncorrelated paramagnetic metal (PM) to an antiferromagnetic metal (AFM) at some $U=U_{c1}$, followed by antiferromagnetic insulator (AFI) at some $U=U_{c2} > U_{c1}$ (except when $t'=0$). For $t'=0$ (@phdtpUT-a) and $t'=0.4$ (@phdtpUT-b), the AFI and AFM (for $t'=0.4$) is simple Neel ordered, while for $t'=0.8$ (@phdtpUT-c) and $t'=1$ (@phdtpUT-d), its non-collinear phase with ${\bf q}\approx(0.85\pi,0.85\pi)$, and ${\bf q}=(0.67\pi,0.67\pi)$ respectively. At $t'=0$, the AFI survives down to $U/t=0$, with decreasing moment, and there is $U_{c1}$, and no AFM phase. The magnitude $m_i$ is small in the AFM phase, and grows as $U/t$ increases in the insulating (Mott) phase. The window of AFM slowly grows upon increasing $t'$ as seen in the ground state variational phase diagram. However, the existence of the AFM, and the nature of order in the intermediate $U/t$ Mott phase, could be affected by the neglected quantum fluctuations of the ${\bf m}_i$.

Finite temperature brings into play the low energy fluctuations of the ${\bf m}_i$. The effective model has the $O(3)$ symmetry of the parent Hubbard model so it cannot sustain true long range order at finite $T$. However, our annealing results suggest that magnetic correlations grow rapidly below a temperature $T_{corr}$, and weak inter-planar coupling would stabilize in plane order below $T_{corr}$ (we have checked this explicitly). This scale increases from zero at $U = U_{c1}$, reaches
a peak at some $U_{max}/t$, and falls beyond as the virtual kinetic energy gain reduces with increasing $U$. The $U_{max}$ systematically increases with increasing $t'/t$, while the maximum $T_{corr}$ at $U_{max}$ systematically goes down.

We classify the finite $T$ phases as metal or insulator based on the $d\rho/dT$, the temperature derivative of the resistivity. The dotted line indicating the MIT corresponds to the locus $d\rho(T,U)/dT=0$. In addition to the magnetic and transport classification we also show a window around the MIT line where the electronic density of states (DOS) has a pseudogap. To the right of this region the DOS has a 'hard gap' while to the left it is featureless.

For $t'=0$, the MIT line has a positive slope, which increases with temperature, and at very high temperature, the line becomes nearly vertical. However, for finite $t'$ it becomes vertical at some moderately hight temperature $T_{re}$, after which the slope turns negative, showing re-entrant insulator-metal-insulator behavior with increasing $T$ near $U \sim U_{c2}$. We discuss the details of the re-entrance later.

```{figure} ./figures/mott_tri/U_T_m_tp.png
:width: 14.0cm
:height: 3.5cm
:label: mUT2dmott

The $U$ dependence of $\bar{m}(T)$ for various temperatures, four representative values of $t'$. (a) $t'=0$, (b) $t'=0.4$, (c) $t'=0.8$ and (d) $t'=1$.
```

(chap4-spcorr)=
### Auxiliary field correlations


We saw in the section \ref{sec:gs2d}, that the ground state is either magnetic, with non-zero fixed $m$ and corresponding ${\bf q}$, or non-magnetic with $m=0$. At finite temperature, the thermal excitations would generate fluctuations in the ${\bf m}_i$ configurations. This happens by allowing (a) differing magnitudes $m_i$ of the fields at different sites and (b) randomized angles of the ${\bf m}_i$. These fluctuations, generate a variety of interesting states, as we saw in the last section.
We will now try to see some trends in the nature of these fluctuations, in the $U-t'$ plane. As we will see in the subsequent sections, each have a different impact
on electronic properties. Thus broadly we have two kind of fluctuations in the ${\bf m}_i$:

#### Magnitude distribution

When the ground state had non-zero $m$, and periodic angular variation given by ${\bf q}$, the excitations would generate states with non-uniform $\{m_i\}$, which will be distributed in some form around the average $\bar{m}(T)$. At very low temperature, $\bar{m}(T)$ will be very close to the ground state optimal value $m$, and systematically will {\it increase} with temperature. The ground state that had $m=0$, would now generate non-zero $\{m_i\}$ distribution with increasing $\bar{m}(T)$ with temperature. In the @mUT2dmott we have shown the $U$ dependence of $\bar{m}(T)$ at different temperatures for the four representative values of anisotropy $t'$. There is systematic increase in $m$ with temperature at all $U$ and $t'$, however the rate of change of $m$ is larger in metallic or low $U$. At very high temperature $T/t \ge 0.2$, the $m$ becomes nearly independent of $U$.

```{figure}
:label: pm-2tp

(pm-2tp-a)=
![](./figures/mott_tri/pm_U_2tp.pdf)
(pm-2tp-b)=
![](./figures/mott_tri/pm_T_2tp.pdf)

The magnitude distribution $P(m)$ at two values of $t'$ plotted for values of $U$ typical of weak and strong coupling and three temperatures each.
```

The distribution of these $m_i$, denoted by $P(m,T,U)$ (or in short referred to as $P(m)$) is defined as following

\begin{equation}
  \label{eq-pm}
  P(m,T,U) = \langle\langle \frac 1N
  \sum_{i}\delta(|{\bf m}_i|-m) \rangle\rangle
\end{equation}

where $\delta(x)$ denotes the Dirac delta function, and $\langle\langle\dots\rangle\rangle$ denotes the thermal average over equilibrium configurations. Lets see this first for the simplest case of square lattice $t'=0$. In @pm-2tp we have shown (a) the temperature dependence of the $P(m)$ at a fixed $U$, and (b) the $U$ dependence at a fixed temperature. At T=0, $P(m)$ will be a delta function peaked at the optimal $m$. It progressively broadens around the mean, $\bar{m}(T)$, which itself increases with T. The $U$ dependence in panel (b) shows that magnitude fluctuations are larger in lower $U$, while larger $U$, or more insulating systems have smaller magnitude fluctuations. This indicates that _the angular fluctuation are more crucial in insulating systems_. Although we have discussed it in the context of square lattice, these features of magnitude fluctuations are valid for all $t'$.


```{figure}
:label: spfig0

![](./figures/mott_tri/spatial_fig_tp0p0.png)
![](./figures/mott_tri/spatial_fig_U6_tp0p8.png)

Snapshots of the auxiliary field magnitude, nearest neighbour angular correlation $({\bf m}_0.{\bf m}_i)$, and the structure factor $S({\bf q})$. The top/left $3 \times 3$ panel is for $t'=0$ and $U=4$ (the square lattice with Neel order) and the bottom/right set is for $t'=0.8$ and $U=6$ (anisotropic triangular lattice with spiral order). Top row in each set is $m_i$, next row is NN ${\bf m}_0.{\bf m}_i$, where ${\bf R}_0$ is a fixed reference site, third row is $S({\bf q})$. Temperatures (from left to right) are $T/t=0.02, 0.10, 0.20$.
```


#### Angular correlations

We calculate the following thermally averaged _structure factor_ to proble angular correlation:
\begin{equation}
  \label{eq-sfhs}
  S({\bf q}) = \frac{1}{N^2}\sum_{ij}\langle\langle{\bf m_{i}}
  \cdot{\bf m_{j}}\rangle\rangle e^{i{\bf q}\cdot({\bf X}_i-{\bf X}_j)}
\end{equation}

In a state of ${\bf m}_i$ with completely random angles, the structure factor $S({\bf q})={\cal O}(\frac{1}{N^2})$ for all ${\bf q}$. However, as angles start to get correlated, some of the ${\bf q}$ increase at the cost of other, and the maximum value (at some ${\bf q}$s) of $S({\bf q})$ starts to increase. Upon lowering the temperature, when the system goes under the magnetic transition, _the rapid growth of structure factor at some ${\bf q}$ is observed, whose onset temperature $T_{corr}$ defines magnetic transition temperature_.

In @spfig0, we have shown the temperature dependence of the structure factor aided with some snapshots of the ${\bf m}_i$ fields. At very low $T=0.02$, the $m_i$ magnitudes almost uniform, their directions alternate in all directions as in Neel state, and the structure factor is sharply peaked at ${\bf q}=(\pi\pi)$. Progressively, upon increasing T, $m_i$ is fluctuate, angular correlation weakens and the peak value of structure factor reduces, spilling its weight to neighbouring ${\bf q}$ values. The right $3 \times 3$ panel shows similar data on the anisotropic case at $t'/t=0.8$ where the reference state is now a spiral.

Next, in @spfig1 we have shown the evolution of the  snapshots at a fixed temperature for different $U$ at $t'=0$. As the interaction strength increases, one
observes the increase in the typical values of $m_i$ and decrease in its fluctuations. Simultaneously, the angular correlations become stronger with $U$, evolving from a
short range correlation at $U=2$ to progressively better antiferromagnetic states at higher interaction strength ($U=4,5$).

```{figure}
:label: spfig1
:align: center

(spfig1-a)=
![](./figures/mott_tri/misq_U_T0p1.png)
(spfig1-b)=
![](./figures/mott_tri/mimj_U_T0p1.png)

Snapshots of ${\bf m}_i$ fields showing $U$ dependence of magnitude fluctuations and the angular correlation at $T=0.1$, $U=2,3,4,5$, plotted on $24\times 24$ lattice.
Top row: Site dependent magnitude $m_i$. Bottom row: $\alpha_i={\bf m}_i\cdot{\bf m}_0$, where ${\bf m}_0$ is field at some reference point. The electrons see these as typical configurations, as the system evolves from correlated metal with small $U$ to antiferromagnetic insulator with large $U$.
```

To summarize, based on the results on the known square lattice, we know that, the fluctuations of the field increase with increasing temperature. The magnitude
fluctuations are stronger at lower $U$, showing broader $P(m)$ compared to large $U$. The angular correlations are stronger in large $U$ systems.

The nature of angular correlation becomes more complex, once we go to larger $t'$ where the ground state has order at incommensurate ${\bf q}$. In @sqUtp8 we show the evolution of the structure factor at two temperatures, one at high temperature, and the other close to $T_{corr}$. First of all, the peaks are not at $(\pi,\pi)$, but at incommensurate ${\bf q}\approx (0.85\pi,0.85\pi)$, which the same ${\bf q}$, at which the ground state orders.

Besides, the spread is is larger compared to what we saw in square lattice at the same temperature. This means stronger angular fluctuations, and lower $T_{corr}$.

```{figure}
:label: sqUtp8
:align: center

(sqUtp8-a)=
![](./figures/mott_tri/sq_T0p1_tp0p8.png)
(sqUtp8-b)=
![](./figures/mott_tri/sq_T0p06_tp0p8.png)

The structure factor $S({\bf q})$ for $t'=0.8$ plotted for increasing $U=4.2,4.4,4.6,4.8,5.0$ (left to right), at two temperatures $T=0.1$ (top row) and $T=0.06$ (bottom row).
```

(chap4-transport)=
### Transport and optical response


For the optical conductivity $\sigma(\omega,T)$, and the resistivity $\rho(T)$, we used the Kubo formula for optical conductivity. In @rhotp we show the resistivity $\rho(T)$ computed from the Monte Carlo for varying $U/t$. Our resistivity is in units of $\rho_0=\frac{\hbar c_0}{\pi e^2}$, $c_0$ being the lattice spacing.

```{figure}
:label: rhotp

| ![](./figures/mott_tri/rho_tp0p0.pdf) | ![](./figures/mott_tri/rho_tp0p4.pdf) |
| ------------------------------------- | ------------------------------------- |
| ![](./figures/mott_tri/rho_tp0p8.pdf) | ![](./figures/mott_tri/rho_tp1p0.pdf) |

Temperature dependence of the resistivity $\rho(T)$ for different $U$ in the neighbourhood of the MIT, plotted for the same four cross sections of $t'$ as chosen in @phdtpUT (a) $t'=0$, (b) $t'=0.4$, (c) $t'=0.8$ and (d) $t'=1$. The $U$ values, shown here are chosen around the MIT, displayed in the legend. %The normalization scale is $\rho_0=\hbar c_0/\pi e^2$.
```

In a full treatment of the Hubbard model, retaining the quantum fluctuations of ${\bf m}_i$, one would expect $\rho(T) \propto T^2$ in the metallic side. This is what DMFT produces, consistent with the experiments. Our resistivity also vanishes as $T \rightarrow 0$, modulo effects of finite annealing, but is described more by $\rho(T) \propto T$. This is an artifact of the classical approximation ($\langle m_i^2 \rangle \sim T$). However, as $T$ increases the classical thermal fluctuations should provide an adequate description of the transport.

```{figure}
:label: opttpT2d

![](./figures/mott_tri/opt_U4_tp_T.pdf)
![](./figures/mott_tri/opt_U5_tp_T.pdf)

Temperature evolution of the optical conductivity $\sigma(\omega)$. The left and right boxes are for $U=4$, and $U=5$ respectively. The chosen cross sections of $t'$ are (a) $t'=0$, (b) $t'=0.4$, (c) $t'=0.8$ and (d) $t'=1$. In each figure, three temperatures $T=0.06,0.1,0.2$ are plotted.
```

In @opttpT2d, we have shown the temperature evolution of the optical conductivity $\sigma(\omega)$, for for four values of $t'$, and two values of $U$, $U=4$ (left frame) and $U=5$ (right frame). In a Drude metal, the optical conductivity would have maximum at $\omega=0$, and quickly loose weight to higher frequency, while in a Mott insulator the optical conductivity would have a gap at low frequency, after which it would pickup weight which would have maxima near $U$. Its easy to see the following trends from the $\sigma(\omega)$:

- In both frames, (a) and (b) i.e., $t'=0,0.4$ are insulating with no weight at low frequency, and the maxima is peaked around $\sim U\bar{m}$. At low temperature, the gap is larger along the peak value. With increasing the temperature, progressively, the gap is decreased by the transfer of spectral weight at low frequencies, eventually having small Drude weight at high temperature. One can guess that this would correspond to a density of state with weak gap, or strong pseudogap with very low weight near the Fermi level, and the gap in the density of states would diminish, progressively with increasing temperature.

- In the left frame (c) and (d), i.e., $t'=0.8,1$ are metals having large weight at $\omega=0$. The peak in $\sigma(\omega)$ is close to $\omega=0$ in (c) while its exactly at $\omega=0$ in (d). With increasing temperature, the Drude weight and the peak value decreases, and the peak locations moves to higher $\omega$. The response at higher temperature, thus becomes _non-Drude metal_. This would correspond to `weakly correlated metal' whose density of state, has large weight at Fermi level, which depletes progressively towards higher energies, forming pseudogap.

- In the right frame, (c) and (d) i.e., both have vanishing Drude weight, and most of the spectral weight surrounds $U\bar{m}$ The low frequency weight slowly increases with higher temperature, and the high $\omega$ weight, center around $U\bar{m}$ disperses. This one would expect very close to MIT, on the insulating side where the gap is vanishingly small. The density of state in such case would have very strong dip at Fermi level, with small weight at low energy.

```{figure} ./figures/mott_tri/optics_tp0p8_T.pdf
:label: opttp0p8

Optical conductivity at (a) $T=0.1$, (b) $T=0.2$ for $U$ varying across $U_c$, for $t'=0.8$. At these temperatures the $\sigma(\omega)$ is non Drude even
in the 'weakly correlated' case $U\sim 4.0$. The finite frequency peak evolves into the Hubbard transition at large $U$.
```

In @opttp0p8, we show the optical conductivity $\sigma(\omega)$ at $T =0.1t$ and $T=0.2t$ as the interaction is varied across the Mott crossover, for $t'=0.8$. Our first
observation is the distinctly non Drude nature of $\sigma(\omega)$ in the metal, $U/t \lesssim 4.4$, with $d\sigma(\omega)/d\omega\vert_{\omega \rightarrow 0} > 0$. The low frequency hump in the bad metal evolves into the inter-band Hubbard peak in the Mott phase. The  change in the lineshape with increasing $T$ is more prominent in the metal, with the peak location moving outward, and is more modest deep in the insulator.

In the next section, we discuss the trends in the density of states (DOS) of the systems, as function of temperature and the interaction strength, and would explicitly show the trends we have guessed.

(chap4-dospg)=
### Density of states and pseudogap


In @dostpT2d, we have shown the temperature evolution of the density of state $N(\omega)$, for the same set of parameters as in the @opttpT2d. Its easy to see from the low temperature DOS, that (i) in both frames, (a) and (b) i.e., $t'=0,0.4$ are insulating in the ground state, showing hard gap. (ii) in the left frame (c) and (d), i.e., $t'=0.8,1$ are good metals, with large DOS at Fermi level. (iii) in the right frame, (c) and (d) i.e., both have strong dip in the DOS at the Fermi level. Evolution
to higher temperature, increases the low frequency weight at Fermi level of an insulator, which results in narrowing the gap, and eventually a strong dip pseudogap phase. On the contrary, heating the uncorrelated metal (left frame (c) (d)), depletes the weight at Fermi level, thereby inducing a soft dip pseudogap, which becomes
stronger at higher temperature.

```{figure}
:label: dostpT2d

![](./figures/mott_tri/dos_U4_tp_T.pdf)
![](./figures/mott_tri/dos_U5_tp_T.pdf)

Temperature evolution of the DOS $N(\omega)$. The left and right boxes are for $U=4$, and $U=5$ respectively. The chosen cross sections of $t'$ are (a) $t'=0$, (b) $t'=0.4$, (c) $t'=0.8$ and (d) $t'=1$. In each figure, three temperatures $T=0.06,0.1,0.2$ are plotted.
```

At some fixed temperature, when we increase the interaction $U$, then at some $U=U_1(T)$, the magnetic fluctuations become strong enough to induce the pseudogap in the DOS, which deepens progressively with $U$, and at some $U=U_2(T)$, would become hard gapped. The local of these $U_1$ and $U_2$ defines the region containing the pseudogap, shown earlier in the finite $T$ phase diagrams (@phdtpUT). The @dostp0p8T explicitly shows the crossover from the metal to the insulator involving a wide window of pseudogap, where the pseudogap window widens with increasing temperature. Here we have taken $t'=0.8$, and chosen the $U$ range across the MIT. One can see,
that at $T=0.1$ (@dostp0p8T(a)) that $U=4.0$ has a small dip at Fermi level (close to $U_1$), and $U=5.6$ is on the verge of hard gap. At higher temperature $T=0.2$ (@dostp0p8T(b)), the dip in the $U=4.0$ has increased, while $U=5.6$ has slowly gained some spectral weight.

In general, in the region between the $U_1(T)$ line and the MIT line, the dip feature deepens with with $T$, and we have $\frac{dN(\omega=0)}{dT}<0$, while in the region between MIT and $U_2(T)$ we have weak $\frac{dN(\omega=0)}{dT}>0$. The PG arises from the coupling of electrons to the fluctuating ${\bf m}_i$. A large $m_i$ at all sites would open a Mott gap, independent of any order among the moments. Weaker $m_i$, thermally generated in the metal near $U_{c1}$ and with only short range correlations, manages to deplete low frequency weight without opening a gap. Since the typical size $\langle m_i \rangle$ increases with $T$ in the metal, we see the dip deepening at $U<U_c$.

In @pgfig, we show the map of DOS at the Fermi level $N(\omega=0)$ over the entire $U-t'$ plane, at temperatures $T=0.06,0.1,0.2,0.3$, showing the evolution from the hight DOS in the metal to the vanishing DOS in the Mott phase through low finite DOS in the PG phase.

```{figure} ./figures/mott_tri/dos_tp0p8_T.pdf
:width: 10cm
:height: 5.5cm
:label: dostp0p8T

Density of states at $T/t=0.1,~0.2$ for $U$ varying across $U_c$. The dip in the DOS deepens with increasing $T$ for $U/t \lesssim 4.8$. For larger $U/t$ the system slowly gains spectral weight with increasing $T$. $t'=0.8$
```

```{figure} ./figures/mott_tri/pgfig_all.png
:height: 4.2cm
:width: 15cm
:label: pgfig

Map of the $N(\omega=0)$, the DOS at Fermi level, in the $U-t'$ plane at four temperatures $T=0.06,0.1,0.2,0.3$. The black dotted line denotes the MIT crossover. The region between red and green dotted line represents the pseudogap region.
```

(chap4-ak)=
### Angle resolved spectral functions

While the _size_ of the ${\bf m}_i$ determine the overall depletion of DOS near $\omega=0$ and the opening of the Mott gap, the _angular correlations_ dictate the momentum dependence of the spin averaged electronic spectral function

$$
A({\bf k},\omega)
= \textrm{Im}
\sum_{\sigma} 
({i \over \pi})
\int_{0}^{\infty} dt e^{i\omega t}
\langle \langle
\{ c_{{\bf k}\sigma}(t),c^{\dagger}_{{\bf k}\sigma}(0)\}
\rangle \rangle
$$

Within a 'local self energy' picture, as in DMFT, $A({\bf k},\omega)$ should have no ${\bf k}$ dependence on the Fermi surface (FS). In that case we  should have a ${\bf k}$ independent suppression of $A({\bf k}, 0)$ with increasing $U/t$. However, inclusion of spatial fluctuations would be able to access the ${\bf k}$ dependence of the spectral function.

Below we first show the evolution of the $A({\bf k}, 0)$, across the Mott transition, in connection with the angular correlations through the structure factor $S({\bf q})$. We discuss two limiting cases (a) the square lattice $t'=0$ in @aksqtp0, where the angular fluctuations are strong near $(\pi,\pi)$, and (b) $t'=0.8$ in @aksqtp8,
where they are at incommensurate~${\bf q}\approx$(0.85$\pi$,0.85$\pi$). In both figures $T=0.1$ data is shown, and $U$ are chosen near the metal insulator crossover.


```{figure}
:label: aksqtp0

![](./figures/mott_tri/ak_T0p1_tp0p0.png)
![](./figures/mott_tri/sq_T0p1_tp0p0.png)

$t'=0$ case. Top: Momentum dependence of the low frequency spectral weight in the electronic spectral function $A({\bf k},\omega)$ at $T/t=0.1$. $k_x,k_y$ range from [-$\pi,\pi$] in the panels. Note the systematically larger weight near ${\bf k} = [\pi/2,\pi/2]$ and symmetry related points and smaller weight in the segments near $[\pi,0]$ and $[0,\pi]$ and symmetry related points. $U/t=2.0,~2.2,~2.4,~2.6,~2.8$, left to right. Bottom: $S({\bf q})$ for the ${\bf m}_i$ fields for the same set of $U/t$. The $q_x,q_y$ range from $[0,2\pi]$. Note the very weak structure at $U/t=2.0$ and the much larger and much sharper peak at $U/t=2.8$.
```

```{figure}
:label: aksqtp8

![](./figures/mott_tri/ak_T0p1.png)
![](./figures/mott_tri/sq_T0p1.png)



Top: Momentum dependence of the low frequency spectral weight in the electronic spectral function $A({\bf k}, \omega)$ at $T/t=0.1$. $k_x,k_y$ range from [-$\pi,\pi$] in the panels. Note the systematically larger weight near ${\bf k} = [\pi/2,\pi/2]$ and $[-\pi/2,-\pi/2]$ and smaller weight in the segments near $[\pi,0]$ and $[0,\pi]$. $U/t=4.2,~4.4,~4.6,~4.8,~5.0$, left to right. Bottom: Magnetic structure factor $S({\bf q})$ for the auxiliary fields ${\bf m}_i$ for the same set of $U/t$. The $q_x,q_y$ range from $[0,2\pi]$. Note the very weak and diffuse structure at $U/t=4.2$ and the much larger and differentiated structure at $U/t=5.0$.
```

In both figures, the top row shows maps of $A({\bf k},0)$ for $k_x,k_y =[-\pi,\pi]$, as increasing $U/t$ transforms the bad metal to a Mott insulator. The first panel at $U/t=4.2$ for (a) and $U/t=2.0$ for (b) shows weak anisotropy on the nominal Fermi surface. The Fermi is square for $t'=0$, while elliptical in shape for $t'=0.8$ with minor axis along $(0,0)\rightarrow(\pi,\pi)$ direction. At the next panel, the weak anisotropy is much amplified and the weight in the $(0,0)\rightarrow (\pi,\pi)$ direction is distinctly larger.

```{figure} ./figures/mott_tri/akf_max_min_tp0p8.pdf
:label: ak-om-maxmin

:height: 9.2cm
:width: 13.0cm

Angle resolved spectral functions and $t'/t=0.8$ highlighting the behaviour at the 'hot' and 'cold' spot on the Fermi surface.
```

The next three panels basically show insulating states but without a hard Mott gap. Overall, the 'hot spot' where destruction of the Fermi surface seems to start is at $(0,\pi)$, for the $t'=0$ case, while the same for $t'=0.8$ is near $\sim (0.64\pi,-0.64\pi)$ It ends near the 'cold spot', where the Fermi surface is strongest. The cold spot is near $(\pi/2,\pi/2)$, for $t'=0$, and around $\sim (0.42\pi,0.42\pi)$ for $t'=0.8$. With increasing $U$ the PG feature would form at the hot spot while the cold spot would still have a quasi-particle peak.

The second row in @aksqtp0, @aksqtp8 shows the structure factor $S({\bf q})$ of the ${\bf m}_i$ fields at $T/t=0.1$ for the same $U/t$ as in the upper row. For $t'=0$ the system is some what below $T_{corr}$, as a result magnetic correlation is large, hence the structure factor is quite sharp, around ${\bf Q}=(\pi,\pi)$, even though
the order hasn't fully developed. For $t'=0.8$, however, there is no magnetic order as the system is quite above its $T_{corr}$. Still, we can see the growth of correlations centered around ${\bf Q}\approx(0.85\pi,0.85\pi)$ as $U/t$ increases. The dominant electron scattering would be from ${\bf k}$ to ${\bf k} + {\bf Q}$, and 
the impact would be greatest in regions of the Fermi surface in the proximity of minima in $\vert \nabla \epsilon_{\bf k} \vert $. The location of the hot spots on the Fermi surface, and the momentum connecting them, indeed correspond to this scenario. 

```{figure}
:label: ak-om-full
:height: 150%
:width: 100%

| ![](./figures/mott_tri/Ak_omega-1.pdf) | ![](./figures/mott_tri/Ak_omega-2.pdf) | ![](./figures/mott_tri/Ak_omega-3.pdf) |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |

Angle resolved spectral functions and $t'/t=0.8$ and $T/t=0.04$ as $U/t$ is increased across the Mott transition.
```


@ak-om-maxmin shows the full spectral function at the two points on the Fermi surface where the $\omega=0$ spectral weight is either maximum (labelled ${\bf k}_{max}$) or minimum (labelled ${\bf k}_{min}$). The results are shown for $t'/t=0.8$ but are generic as far as crossover from a correlated metal to a Mott insulator are concerned. Notice the suppression of a broad 'quasiparticle' feature, visible at low $U$, as the interaction strength is increased, and the emergence of a pseudogap. The occurence of the pseudogap itself requires a magnetically disordered state, and could have been captured by a tool like DMFT. The _anisotropy_ on the Fermi surface, however, arises from the momentum dependence of the self energy and requires a method that retains spatial correlations.

@ak-om-full shows the spectral function for a complete momentum  sweep across the Brillouin zone, as the system is taken across the finite temperature Mott crossover. In the left panel a quasiparticle peak is visible at all ${\bf k}$ while in the middle panel there is a pseudogap in the spectral functions (a clear two peak structure) as ${\bf k}$ crosses the Fermi level. This gets more prominent in the right panel. 

### Reentrant metal-insulator transition

In this section, we focus on an unusual reentrant feature in the phase diagram. We focus on $t'=0.8$ and will comment on other parameter values at the end. Our main results on this issue are the following:

1. We observe that on the anisotropic triangular lattice there is indeed a window of interaction strength $U$, beyond the zero temperature metal-insulator transition at $U_c$,where the resistivity shows an insulator-metal-insulator (I-M-I) crossover with increasing temperature.
2. The density of states (DOS) at the Fermi level _also has non monotonic behaviour with temperature_, and the two crossover scales $T_{IM}(U)$ and $T_{MI}(U)$ in the resistivity can be correlated with the behaviour of the DOS.
3. We relate the re-entrance to two competing effects in the underlying model and observe that re-entrance is absent on the square lattice, and is only weakly visible in the fully isotropic triangular lattice.

For $t'=0.8$ the primary features are: (i) the transition from a paramagnetic metal (PM) to an antiferromagnetic metal (AFM) ground state at $U_{c1}/t \sim 3.9$ and then a transition to an antiferromagnetic insulator (AFI) at $U_{c2}/t =4.3$, (ii) an increase in the magnetic correlation scale, $T_{corr}$ from $U_{c1}$ to $U \sim 6t$
and then a gradual decrease, and (iii) a wide pseudogap window around the finite temperature MIT line. Since we are interested in the metal-insulator transition and its salient features, we will identify $U_{c2}$ with $U_c$ and focus on a narrow window around it.

```{figure} ./figures/mott_tri/rho_tp0p8_close.pdf
:label: rho-reent
:width: 7.3cm
:height: 6.2cm

Temperature dependence of resistivity, $\rho(T)$ for interaction $U$ in a narrow window around $U_c \sim 4.3t$. The values of $U$ are displayed besides the curves.
```


@rho-reent show the resistivity $\rho(T)$ in the narrow window of $U/t$ near the transition. We use this as our primary indicator of metallic or insulating behaviour. 
When $d\rho/dT > 0$ we call the system metallic, when $d\rho/dT<0$ we call it insulating. Beyond the metal-insulator transition at $U_c\sim 4.3t$ the DOS in the ground state shows a finite gap. The resistivity $\rho(T)$ shows the following features:

1. For $U \lesssim 4.3t$ the resistivity  increases monotonically with increasing $T$.

2. For $ 4.3t \lesssim U \lesssim 4.7t$ the resistivity first decreases with increasing $T$ upto the insulator-metal crossover temperature, $T_{IM}$, increases from $T_{IM}$ till the metal-insulator crossover $T_{MI}$, and then decreases slowly.

3. For $U \gtrsim 4.7t$ the resistivity decreases monotonically with temperature. The two scales $T_{IM}(U)$ and $T_{MI}(U)$ are shown further on in the phase diagram.


```{figure} ./figures/mott_tri/dos_T_tp0p8.pdf
:label: dosT-reent
:height: 9cm
:width: 6cm

Temperature dependence of the DOS at three typical interaction strengths. Top: monotonic suppression of the low energy DOS with increasing temperature in the metal at $U=4.2t$. Middle: non monotonic behaviour of the low energy DOS with $T$ at $U=4.5t$, in the insulator-metal-insulator crossover window. Bottom: monotonic increase in the low energy DOS with increasing $T$ `deep' in the insulator at $U= 5.4t$.
```

@dosT-reent shows the temperature dependence of the low energy DOS $N(\omega)$ at three representative interaction strengths.

1. The top panel shows the behaviour at $U=4.2t$ where the ground state is metallic. In this case the DOS at the lowest temperature, $T=0.02t$ is featureless, but increasing temperature leads to the appearance of a progressively sharper dip near $\omega=0$. This is a regime of pseudogap formation due to strong magnetic fluctuations in metal, but $d\rho/dT $ remains positive at all $T$. The DOS at the Fermi level falls almost to $\sim 25\%$ of its $T=0$ value on raising the temperature to $T=0.4t$.
2. The middle panel shows the DOS at $U=4.5t$ where the ground state is insulating and the resistivity shows a thermally driven I-M-I crossover. At the lowest temperature that we show, $T=0.02t$, there is a dip in the low energy density of states (up from a weak Mott gap at $T=0$). The low frequency DOS gains weight till $T \sim 0.06t$, not surprising in a weak insulator, beyond which there is sustained _decrease_ of low energy weight.
3. The bottom panel shows the behaviour deeper in the insulating regime $U =5.4t$. Here the resistivity decreases monotonically with $T$ (the highest $U$ in @rho-reent  is $4.8t$ but the similar behaviour holds at larger $U=5.4t$ as well). The system starts with a hard gap at $T=0$ which fills up slowly with increasing $T$. Even at the highest temperature the DOS is less than 10\% of the non-interacting value.


@D0T-reent(a) shows $N(0)$ the DOS at the Fermi level for varying interaction strength and temperature. The two metallic cases, $U/t = 4.1$ and $4.2$ show monotonic decrease of $N(0)$ with $T$. The insulating cases $U/t\ge 4.3$ have $N(0) =0$ at $T=0$. They gain weight with increasing $T$, have a peak at some temperature $T_{peak}(U)$ and then decrease as in the metallic cases. For $U/t$ much beyond the re-entrance window, $N(0)$ would rise (exponentially) slowly and monotonically with $T$. We have not shown that regime here.

```{figure} ./figures/mott_tri/D0_tp0p8_close.pdf
:label: D0T-reent
:width: 9.2cm
:height: 5.6cm

(a) Temperature dependence of the density of states at the Fermi level, $N(0)$, for varying $U/t$. (b) $N_{av}(T)$: the average of the density of states $N(\omega,T)$
over the low frequency window $\pm T$ around $\omega=0$. Since the DOS has a sharp frequency dependence in the re-entrance window we think the low frequency average, rather than just $N(0)$, provides a better correspondence with transport.
```

The principal lesson from @dosT-reent and @D0T-reent is the _non monotonic temperature dependence_ of the low energy density of states, in a manner that complements the resistivity behaviour. @D0T-reent(b) shows $N_{av}(T)$, the density of states averaged over temperature dependent low frequency, defined by

$$N_{av}(T) = {1 \over {2T}} \int_{-T}^{T}
d\omega N(\omega,T)
$$

Since the DOS has a sharp feature near $\omega=0$, we feel this frequency averaged quantity, rather than $N(0,T)$ itself, may have a better correspondence with the conductivity. In fact, while $N(0)$ falls sharply with $T$ even at $T \sim 0.4$, $N_{av}$ flattens out, with a hint of _increase_ at high $T$ at large $U$.


```{figure}
:label: phdfig-reent

![](./figures/mott_tri/phd_reent_tp0p8.pdf)
![](./figures/mott_tri/U_T_low_D0.png)


Top/Left: Phase diagram emphasizing the re-entrant feature near $U_c$. The MIT line, $T_{MIT}(U)$, is the locus $\frac{d\rho(T,U)}{dT}=0$. In the lower part, it indicates thermally driven IM crossover, which matches the T$_{peak}(U)$ (blue squares) reasonably (see text). Its upper part, indicates a MI crossover. Bottom/Right: a colour plot of $N(0,T,U)$, with the $T_{MIT}(U)$ line superposed. There is reasonable match between the shapes of constant contour $N(0,T,U)$ and that of $T_{MIT}(U)$.
```

@phdfig-reent shows the metal-insulator phase diagram and the associated thermal crossover scales. The ground state is an antiferromagnetic (spiral) metal for $4.3\ge U/t\ge 3.9$, and an antiferromagnetic insulator for $U/t \ge 4.3$. The magnetic 'transition temperature' increases with $U/t$ in the interval shown, and falls again for $U/t\ge 7$. The MIT line has re-entrant character, we label the lower part, with $dT/dU>0$, as $T_{IM}(U)$ and the upper part, with $dT/dU <0$,  as $T_{MI}(U)$. One can see the from @phdfig-reent (left) that $T_{peak}(U)$ curve matches reasonably with $T_{IM}(U)$, while from @phdfig-reent (right) we see that $T_{MI}(U)$ more or less follows constant low frequency DOS contour.

```{figure}
:label: pmsq-reent

![](./figures/mott_tri/pm-reent.pdf)
![](./figures/mott_tri/sq-reent.png)

Top/Left: $P(m)$ distribution at $U$=4.2 (metal), 4.5 (re-entrance window) and 5.4 (insulator) and T=0,0.06,0.1,0.2 . Bottom/Right: The structure factor $S({\bf q})$ arising from the spatial correlation of the ${\bf m}_i$ at same $U$ values and T=0.1,0.2 . The $q_x,q_y$ axes in the color plots are in range [0,2$\pi$], so the center is ($\pi$,$\pi$).
```

In @pmsq-reent, we have shown the distribution $P(m)$ of the magnitude of ${\bf m}_i$ fields (left) and the structure factor $S({\bf q})$ (right) at few temperatures and three representative $U$ values 4.2 (in the metal), 4.5 (in the re-entrant region) and 5.4 (in the insulator). The distribution $P(m)$ shows the growth of the mean value ${\bar m}$ with $U$ at low $T$, and as we go to higher T, the distribution becomes more and more broader, and eventually all $U$ start looking the same at very high temperature. The $S({\bf q})$ plot demonstrates how angular correlations grow stronger with increasing $U$, and weaker with increasing temperature. At low T, $S({\bf q})$ shows peak around ${\bf q}$=(0.85$\pi$,0.85$\pi$) and its conjugate ${\bf q}$, which corresponds to a non-collinear `spiral' AF state. The closer the peak is to ($\pi$,$\pi$) (G-type phase), the stronger is the AF nature of the phase, and the sharper the peak, the stronger is the AF correlation.

In what follows we first try to create an understanding of the re-entrant feature in terms of the behaviour of the microscopic variables $\{{\bf m}_i\}$. We will
then compare our results to CDMFT, and finally with the experimental situation.

The transport behaviour in @rho-reent is obviously correlated with the behaviour of the density of states seen in @dosT-reent and @D0T-reent. The phase diagram and the associated contour plot for $N(0)$ in @phdfig-reent makes this correspondence more explicit. This allows us to shift focus to the behaviour of the low energy DOS, and analyze it in terms of the mean, variance, and angular correlation of the ${\bf m}_i$.

We would like to address three questions: (i) why is there a maximum in $N(0,T)$, how does it correlate with $T_{IM}(U)$? (ii) what determines the $U$ dependence and the
downward trend in $N(0)$ beyond $T_{IM}(U)$?, and (iii) why is there another M-I crossover at higher temperature?

It can be shown (at least numerically) that

1. When the $P(m)$ is sharply peaked, increasing AF correlations tends to increase the gap in the DOS.
2. For given AF configuration, the gap increases with increasing ${\bar m}$
3. For a given strength of AF correlation, broadening of $P(m)$ tends to vanish the gap.

Its the competition between these mechanisms, which leads to the re-entrant behaviour, as we argue below.

Since the moments are AF ordered at low $T$, this leads to a growing spectral gap and a stronger insulating state with increasing $U$. With increasing $T$ the $P(m)$ broaden and the mean value ${\bar m}(T,U)$ also increase. If the AF pattern had remained rigid with increasing $T$ this would have _strengthened_ the insulating state. However, the magnitude fluctuation and the angular randomness lead to a broadening of the spectrum,  weakening of the gap, and growth in $N(0)$. 

Beyond $T \sim 0.1t$ the angular disorder almost saturates and the slow growth of ${\bar m}(T, U)$ with $T$, leads to a loss of low energy spectral weight in _both
in the metallic and insulating samples_. The peak in $N(0,T)$ therefore arises from a competition of growing ${\bar m}$ (tending to suppress $N(0)$) and growing randomness (that enhances $N(0)$).

(chap4-expcomp)=
## Comparison with experiments

We saw in the previous sections, that triangular structure leads to frustrating magnetic interaction in the insulating phase. However, even if long range order is lost, short range spin correlations still have dramatical affect on the electronic properties near the MIT. The organic salts we mentioned in the section @chap1-2dmott,
provide a concrete test bed for this effect (@org-rev-kanoda, @org-rev-mack). The $\kappa-$(BEDT-TTF)$_2$Cu[N(CN)$_2$]-X salts are quasi two dimensional (2D) materials where the BEDT-TTF dimers define a triangular lattice with anisotropic hopping (@org-struct-hopping). The large lattice spacing, $\sim 11 \AA$, leads to a low bandwidth, resulting in large $U/t$. For the X$=$Cl$_{1-x}$Br$_x$ family the frustration is moderate and a magnetically ordered state with $T_c \sim 30$K for $x=0$ is obtained(@org-ph-diag-a, @org-ph-diag-b). The low temperature state is an AFI for $x < 0.75$ and metallic for $x \gtrsim 0.75$ (with a superconducting (SC) instability at $\sim 10$K).
The PM state is _very incoherent_ above $T \sim 50$K: the resistivity \cite{org-res} is large, $\gtrsim 100 $m$\Omega$cm, the optical response has non Drude character (@org-opt1, @org-opt2), and NMR (@org-nmr1, @org-nmr2) suggests the presence of a pseudogap (PG). The detailed spectral features of this unusual state are not known.

In this section we attempt to connect the results of the triangular lattice Mott physics with available experiments on the Cl$_{1-x}$Br$_x$ family. We first, choose the electronic hopping parameters $t,t'$ suggested, by _ab initio_ calculations, and earliar theoretical attempts. We choose primary hopping $t\sim 65$meV (@org-struct-hopping), and $t'/t = 0.8$. This would convert temperature expressed in units of $t$ to that in Kelvin.

### Parameter estimation

If we pretend, that applying 'pressure' or, in the present context, increasing the Br doping $x$, only reduces $U/t$, not $t'/t$, then we have $U/t$ as function of $x$. For simplicity we will now denote $U/t$ as $U$. The only one unknown now is the dependence of the interaction $U(x)$ on $x$. In the Cl$_{1-x}$Br$_x$ family it is observed that the transport gap can be fitted to $\Delta(x)\approx 800-1000x$ Kelvin(@org-res), and for $\kappa$-Cl, upon pressure, it can be fitted to $\Delta(P) = 740 -2 P_{bar}$(@th-hubb-Lime). We match this to the $U$ dependence of our calculated gap, $\Delta(U)$, and infer $U\vert_{x=0}\sim 6$, where our calculated gap matches with the experiment. The MIT occurs at $x_c\sim 0.75$ and for us at $U\approx 4.6$. We used a quadratic polynomial fit for $U(x)$, and found that $U(x) = 6 - 1.35x -0.4x^2$ reproduces the transport gap(@org-res) estimated from the resistivity experiments. A similar fit is constructed for the hydrostatic pressure. The comparison is shown in @gap_x. The $U$ range in resistivity in @rhotp(c) corresponds roughly to $x=[0,1]$. Since $t=65$meV, $T=0.4t$ is approximately $300$K.

```{figure} ./figures/mott_tri/gap_x.pdf
:label: gap_x

:width: 6.0cm
:height: 5.0cm

Comparison of the experimental and fitted Mott gap.
```

### Optical conductivity

The conductivity of the two dimensional system is first calculated as follows (ref. @allen), using the Kubo formula:

\begin{eqnarray}
\sigma_{2D}^{xx}(\omega) &=& \frac{\sigma_{0}}{N}\sum_{\alpha,\beta}
{ {n_{\alpha}-n_{\beta}} \over {\epsilon_{\beta}-\epsilon_{\alpha}} } 
|\langle \alpha|J_x|\beta\rangle|^2
  \delta(\omega-(\epsilon_{\beta}-\epsilon_{\alpha}))
\nonumber
\end{eqnarray}

Where, the current operator $J_x$ is

\begin{eqnarray}
J_x &=& -i\sum_{i,\sigma}\left[t(c^{\dagger}_{i,\sigma}c_{i+\hat{x},\sigma}
  -\textrm{hc})+t'(c^{\dagger}_{i,\sigma}
c_{i+\hat{x}+\hat{y},\sigma}-\textrm{hc})\right]
\nonumber
\end{eqnarray}

The d.c. conductivity is the $\omega \rightarrow 0$ limit of the result above. $\sigma_{0}$=$\frac{\pi e^2}{\hbar}$, the scale for two dimensional conductivity, has the dimension of _conductance_. $n_{\alpha}=f(\epsilon_{\alpha})$ is the Fermi function, and $\epsilon_{\alpha}$ and $|\alpha\rangle$ are respectively the single particle eigenvalues and eigenstates of $H_{eff}$ in a given background \{${\bf m}_i$\}.

```{figure} ./figures/mott_tri/opt-th-exp.pdf
:label: opt-th-exp
:width: 11.0cm

Comparison of the experimental and theoretical optical conductivity near the Mott transition. The experimental data at $x\sim0.73$ is _extracted_ from Fig.3 of Dumm _et al_ @org-opt2.
```

The experimental results are quoted as _resistivity_ of a three dimensional material. If we assume that the planes are electronically decoupled then the three dimensional resistivity $\rho_{3D}$ can be estimated from the resistance of a cube of size $L^3$. If the 2D resistivity is $\rho_{2D} = 1/\sigma_{2D}$, the
resistance of a $L^2$ sheet is just $\rho_{2D}$ itself. A stacking of such sheets, with spacing $c_0$ in the third direction, implies that the resistance of the
$L^3$ system would be $R_{3D} = \rho_{2D} c_0/L$. By definition this also equals $\rho_{3D} L/L^2 = \rho_{3D}/L$. Equating the two, $\rho_{3D} = \rho_{2D} c_0$. 
Recalling that the normalizing scale for the resistivity was $\rho_0 = {{\hbar} c_0}/{\pi e^2}$. Using $c_0 \sim 29 \AA$, we have $\rho_0 \sim 380\mu\Omega$cm
for the organics.

The absolute magnitude of our metallic resistivity at $T \sim 0.4t$ is about $60 \rho_0 \sim 25$m$\Omega$cm, while the experimental value is $\gtrsim 100$m$\Omega$cm(@org-res). The difference could arise from electron-phonon scattering which is absent in our model. Limelette _et al_ @th-hubb-Lime presented a DMFT based resistivity result that compares favourably with experiments, but, apparently, involves an arbitrary scale factor.

We showed the $U$ dependence of the optical conductivity in @opttp0p8, at $T/t=0.1,0.2$. For a rough comparison to organics, $T/t=0.1\equiv $80K, $\omega/t=5\equiv 2500$cm$^{-1}$, and $\sigma/\sigma_0 =0.1 \equiv265\Omega^{-1}$cm$^{-1}$.

```{figure} ./figures/mott_tri/tc-scale.pdf
:label: tc_x
:width: 6.0cm
:height: 5.0cm

Comparison of the estimated $T_{corr}$ and experimental $T_c$.
```

In the organics the experimenters have carefully isolated the Mott-Hubbard features in the spectrum by removing phononic and intra-dimer effects (@org-opt2).
Since we have already fixed our $t,t',U$ we have no further fitting parameter for $\sigma(\omega)$. The measured spectrum at $x \sim x_c$ and $T \sim 50-90$K
has a peak around $1500-2000$cm$^{-1}$. Using $U_c/t \sim 4.5$ and $T/t =0.1$ we get $\omega_{peak}/t \sim 3.0$, which translates to $\sim 1500 $cm$^{-1}$. 
The magnitude of our $\sigma(\omega)$ at $\omega_{peak}$ is $\sim  0.1 \sigma_0 \sim 265 \Omega^{-1}$cm$^{-1}$, since $\sigma_0 = 1/\rho_0 \sim 2650 \Omega^{-1}$cm$^{-1}$. This is remarkably close to the measured value, $\approx 280 \Omega^{-1}$cm$^{-1}$ (Ref. @org-opt2 Fig.3). In @opt-th-exp, we have shown the temperature
evolution of the optical conductivity near the Mott transition. In the Cl$_{1-x}$Br$_x$ the transition occurs around $x\sim 0.75$, while for us, it occurs around $U\sim 4.6$, or $x\sim 0.8$.

While the characteristic scales in $\sigma(\omega)$ match well with experiments, the experimental spectrum has weaker dependence on temperature and composition $x$. This could arise from the subtraction process and the presence of other interactions in the real material. Our result differs from DMFT (@org-opt1), and agrees with
the experiments, in that we do not have any feature at $\omega =U/2$. We have verified the _f_-sum rule numerically.


### Transition temperature

Finite temperature brings into play the low energy fluctuations of the ${\bf m}_i$. The effective model has the $O(3)$ symmetry of the parent Hubbard model so it cannot sustain true long range order at finite $T$. However, our annealing results suggest that magnetic correlations grow rapidly below a temperature $T_{corr}$, and weak inter-planar coupling would stabilize in plane order below $T_{corr}$. This scale increases from zero at $U=U_{c1}$, reaches a peak at $U/t \sim 6.5$, and falls beyond as the virtual kinetic energy gain reduces with increasing $U$ (@phdtpUT(c)).

Since $U\sim 6.0$ at $x=0$, from our results this would indicate that $T_{corr}\sim 0.05$, at $x=0$, _i.e_, $T_{corr} \sim 35$K, not too far from the NMR inferred $T_c\sim 30$K. In @tc_x we show a comparison of the experimental $T_c$ and the $T_{corr}$.


### Reentrant M-I transition

```{figure}
:label: phd-p

![](./figures/mott_tri/phd_Kelvin_P_tp0p8.pdf)
![](./figures/misc/phd-kanoda.jpg)

Comparison of the phase diagram with experiment.
```

In the organics of the $\kappa-$(BEDT-TTF)$_2$Cu[N(CN)$_2$]-X family in particular one observes an insulator-metal transition (IMT) in the ground state of the X$=$Cl$_{1-x}$Br$_x$ family at $x\sim 0.75$, and also a pressure driven IMT when X=Cl(@org-rev-kanoda, @org-rev-mack). While the increase in bandwidth, and so a decrease in the
effective interaction, with increasing the 'pressure' is not unexpected, finite temperature brings to life _an unusual re-entrance_(@th-hubb-Lime, @org-res). Over a narrow pressure window ($\sim$10Mpa), the insulating ground state 'metallises' with increasing temperature and then crosses over again to insulating behaviour at a
higher temperature. In @phd-p, we show a comparison of the theory reentrance window with that of Kanoda _et al_(@org-rev-kanoda). For metals or insulators far from the critical interaction the behaviour is monotonic: metals show an increasing resistivity, while insulators show a decreasing resistivity with increasing temperature.

Cellular dynamical mean field theory (C-DMFT) studies suggest that geometric frustration could be responsible for the re-entrance effect that is observed (@th-hubb-Ohashi, @th-hubb-Liebsch). The specific predictions about interaction and temperature window, however, seem to vary widely with choice of the DMFT solver, and most of conclusions are based on the behaviour of the 'double occupancy' rather than the measurable transport and spectral features.


Our re-entrant window $\delta U =0.4t$ near $U_c$, inferred from thermally driven I-M-I crossover, is equivalent to $\delta x=0.2$. This is consistent with $\delta x\sim 0.2$ in the Cl$_{1-x}$Br$_x$ family (@org-res). The C-DMFT estimates of the re-entrant window varies widely, from $\delta U \sim 0.3t $ (@th-hubb-Liebsch)
to~$\sim 1.2t$ (@th-hubb-Ohashi).


### Density of states

We saw, in @chap4-dospg that, the crossover from the bad metal to the insulator involves a wide window with a pseudogap in the electronic DOS, $N(\omega)$. One may have guessed this from the depleting low frequency weight in $\sigma(\omega)$, @dostp0p8T makes this feature explicit. We are not aware of tunneling studies in the organics, but the presence of a pseudogap has been inferred from NMR measurements(@org-nmr1). Our results indicate a wide window, $U/t \sim [4,5.3]$, where there is a distinct pseudogap in the global DOS. This suggests that the entire $x \sim [1.0,0.35]$ window in the organics should have a PG. For $U/t \lesssim 4.6$ the dip feature deepens with increasing $T$, we have $dN(0)/dT <0$ (compare panels (a) and (b), @dostp0p8T), while for $U/t \gtrsim 4.6$ we have a weak $dN(0)/dT >0$. The PG arises from the coupling of electrons to the fluctuating ${\bf m}_i$. A large $m_i$ at all sites would open a Mott gap, independent of any order among the moments. Weaker $m_i$, thermally generated in the metal near $U_{c1}$ and with only short range correlations, manages to deplete low frequency weight without opening a gap. Since the typical size $\langle m_i \rangle$ increases with $T$ in the metal, we see the dip deepening at $U<U_c$.


## Conclusions

We have explored in detail a method which retains the spatial correlations that are crucial near the Mott transition on a frustrated lattice. Using electronic parameters that describe the $\kappa$-BEDT based organics we obtain a magnetic $T_c$, metal-insulator phase diagram, and optical response that reproduces the key experimental scales. We uncover a wide pseudogap regime near the MIT, and predict distinct signatures of the incommensurate magnetic fluctuations in the angle resolved photoemission spectrum.

While the 'higher temperature' results are likely to be a good approximant to the full quantum treatment, future work would involve a check on the stability of the unusual magnetic ground states to quantum fluctuations. The absolute value of $U_c$ is also likely to be renormalised upward somewhat if further quantum effects are incorporated.

%%% Local Variables: 
%%% mode: latex
%%% TeX-master: "thesis_rajarshi"
%%% End: 
