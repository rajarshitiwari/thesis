---
title: Non-Collinear magnetic order in the double perovskite
bibliography:
  - references.bib
numbering:
  heading_1: true
  heading_2: true
  heading_3: true
  myst:
    enable_extensions: ["attrs_inline", "attrs_block"]
---


(chap-dperov)=
# Non-Collinear magnetic order in the double perovskite


## Introduction

In this chapter we discuss magnetism in the metallic double perovskites A$_2$BB$'$O$_6$. These involve a transition metal ion B, with a large magnetic moment, and a non magnetic ion B$'$. While many double perovskites (DP) in this category are ferromagnetic there are 
hints of antiferromagnetic phases at higher electron doping. These are driven by _electron delocalisation_, instead of the short range superexchange seen in magnetic insulators.

We will present a comprehensive study of the magnetic ground state and $T_c$ scales of the minimal double perovskite model in three dimensions, using a combination of spin-fermion Monte Carlo and variational calculations. The model is defined on the three dimensional cubic lattice, where B and B$'$ sites are in a rock salt pattern (@dp-struct). The sublattice of the magnetic B atoms 
is face centered cubic (FCC) and geometrically disallows a Neel state. As a result, the antiferromagnetic tendency manifests itself as spiral order, or non-coplanar 'flux' like phases. We will map out the possible magnetic phases for varying electron density, the level separation between the B and B' ions, and the crucial B$'$-B$'$ (next neighbour) hopping $t'$.

```{figure}
:label: dp-struct

(dp-struct-a)=
![](./figures/3ddp/3ddp_a2b1b2o6.pdf)
(dp-struct-b)=
![](./figures/3ddp/3ddp_b1b2.pdf)

Left/Up: The lattice structure of the ordered double perovskite A$_2$BB$'$O$_6$. Right/Down: The same structure with oxygen removed, shows how B-B$'$ sites are arranged in rock-salt ordering. If the bottom corner (blue) atom is B, then its B nearest neighbours (connected by blue lines) are also nearest neighbours of each other. The triangles preclude Neel order.
```

Previous study of double perovskites in two dimensions (@sanyal:054411) revealed three collinear phases, namely ferromagnet (FM), 
a diagonal stripe phase (FM lines coupled antiferromagnetically) and a 'G type' phase (up spin surrounded by down and _vice versa_). In 2D the B sublattice is square and bipartite, so there is no frustration. If we had a 3D _simple cubic_ B lattice the counterparts of the 2D phases would be FM, A type (planar), C type (line like) and G type (Neel). The B ion lattice in 3D is FCC, so, while the FM and planar (A type) phases can exist, the C type phase is modified and the G type phase is disallowed.

@dp-struct-b indicates why it is impossible to have an 'up' ($\uparrow$) B ion to be surrounded by only 'down' ($\downarrow$) B ions, _i.e._, the G type arrangement. Two B neighbours of a B ion are also neighbours of each other, frustrating G type order. The suppression of the G type phase, which occupies a wide window in 2D, requires us to move beyond collinear phases in constructing the phase diagram for 3D. We will discuss the variational family in Section @modmeth.

Using a combination of Monte Carlo and variational minimization, our main results are the following:

- We map out the magnetic ground state at large Hund's coupling for varying electron density and B-B$'$ level separation. In addition to FM, and collinear A and C type order, the phase diagram includes large regions of non-collinear 'flux' and spiral phases and windows of phase separation.
- Modest B$'$B$'$ hopping leads to significant shift in the phase boundaries, and "particle-hole asymmetry".
- We provide an estimate of the $T_c$ of these phases from the Monte Carlo where possible, or make a rough estimate based an energy
difference calculation.

This chapter is organized as follows. In section @modmeth we define the effective single band model for the metallic double perovskites and describe the methods we use. Section @ph-sym-case discusses our results on the particle-hole symmetric model, and
section @ph-asym-case describes the effect of a introducing electron hopping $t'$ between the non-magnetic sites. Section @discuss discusses some issues of modeling the real double perovskites. We summarize and conclude the chapter in section @conclude.

(modmeth)=
### Effective single band model


The alternating arrangement of B and B$'$ ions in the ordered cubic double perovskites is shown in @dp-struct. We use the following one band model on that structure:

\begin{align}\nonumber
H &= \epsilon_{B}\sum_{i \in B} f^{\dagger}_{i \sigma}f_{i \sigma} 
+ \epsilon_{B'}\sum_{i \in B'} m^{\dagger}_{i \sigma}m_{i \sigma}
-\mu {\hat N}\\
&-t\sum_{\langle ij\rangle} \left[f^{\dagger}_{i \sigma} m_{j \sigma} +\textrm{hc}\right]
+ J\sum_{i \in B} {\bf S}_{i }\cdot 
f^{\dagger}_{i \alpha} \vec{\sigma}_{\alpha \beta}f_{i \beta}
\end{align}

The $f^{\dagger}$ correspond to the B ions and the $m^{\dagger}$ to the B$'$. $\epsilon_{B}$ and $\epsilon_{B'}$ are 'on-site' energy on the B and B$'$ sites respectively, _e.g._, the $t_{2g}$ level energy of Fe and Mo in SFMO. $\mu$ is the chemical potential and
${\hat N} = \sum_{i \sigma} (f^{\dagger}_{i \sigma}f_{i \sigma} +  m^{\dagger}_{i \sigma}m_{i \sigma})$ is the total electron number operator. $t$ is the hopping amplitude between nearest neighbour B and B$'$ ions. We augment this model later to study first neighbour B$'-$B$'$ hopping $t'$ as well ($-t'\sum_{\langle ij\rangle \in B'}[m^{\dagger}_{i \sigma} m_{j \sigma} +\textrm{hc}]$).
$J$ arises from the Hund's coupling on the $d$ shell. The Hund's coupling itself keeps the $5$ core electrons polarised into a $S=5/2$ state, and the exclusion principle forces the conduction electron spin to be antiparallel to this core spin. We will use 
$\vert {\bf S}_i \vert =1$, and absorb the magnitude of ${\bf S}$  in $J$. ${\sigma}^{\mu}_{\alpha\beta}$ are the Pauli matrices.

The model has parameters $J$, $\epsilon_B$, $\epsilon_{B'}$, and $\mu$ (or $n$). Since only the level difference matters, we
set $\epsilon_{B'} =0$. We have set $t=1$, and use $J/t \gg 1$ so that the conduction electron spin at the B site is slaved to the
core spin orientation. The B site levels are shifted to $\epsilon_B \pm J/2$ due to the strong on site coupling. To keep the  difference between the lower B level and the B$'$ level finite we set the parameter $\epsilon_B = \Delta + J/2$, where $\Delta$ remains finite even as $J/t \rightarrow \infty$. We explore the phases as a function of $n$ and $\Delta/t$. We will present
results for

- ($a$) the nearest neighbour hopping model ($t'/t=0$) and
- ($b$) when a non-zero B$'$-B$'$ hopping $t'/t=\pm 0.3$ is introduced.

```{figure} ./figures/3ddp/3ddp_vlabel.pdf
:width: 7.8cm
:height: 5.0cm
:align: center
:label: vlabel

Level scheme and schematic band structure for the DP model when only B-B$'$ hopping is allowed. The arrows denote localized atomic levels. Red and blue denote $\uparrow$ and $\downarrow$ spins respectively. The atomic level scheme is shown in (a). where the spin degenerate B$'$ levels are at $\epsilon_{B'}=0$ and the spin split B levels are at $\epsilon_B \pm JS/2$. We define the effective B level as $ \Delta = \epsilon_B -  JS/2$. When $JS \gg t$, the levels at $\epsilon_{B'}$ and $\Delta$ hybridize to create bands, shown for the FM case in (a), and for a collinear AF phase in (b).
```

A schematic for the on-site levels, and how they hybridize, is shown in @vlabel. The structural unit cell of the system has 2 atoms (one B, one  B$'$), which amounts to 4 atomic levels (2 up spin, 2 down spin). The two spin levels at the  B site are separated by $JS$ and overlap with 2 spin degenerate levels of the B$'$ site at $\epsilon_{B'}=0$. We take $\Delta$ in the range (0-10). One B band become centered at $\Delta$ and second goes to $JS + \Delta$. In this situation the down spin B and two B$'$ bands overlap while up spin B band is always empty. The accessible electron density window includes the lowest three bands, so our electron density will be in the range $[0,3]$ per formula unit.

To get a general feel of the band structure of the particle hole symmetric case, we notice that we have three levels (excluding the highest $f_\uparrow$ level at $JS +\Delta$ which remains empty and is redundant for our purpose) in atomic limit. These include one spin slaved $f_\downarrow$ level at $\Delta$, and the two $m_\uparrow$, $m_\downarrow$, levels which overlap with the $f_\downarrow$ levels depending on the spin configurations. This overlap leads to electron delocalisation and band formation.

In the ferromagnetic case, @vlabel(a), only one spin channel (say $m_\downarrow$) gets to delocalize through $f$ sites and forms two bands, separated by a band gap of $\Delta$, while other spin state (say $m_\uparrow$) is localized at $0$.

%|---                                 |---                                 |
%| ![](./figures/3ddp/3ddp_atype.png) | ![](./figures/3ddp/3ddp_path_a.png)|
%| ![](./figures/3ddp/3ddp_ctype.png) | ![](./figures/3ddp/3ddp_path_c.png)|
%| ![](./figures/3ddp/3ddp_sp1.png)   | ![](./figures/3ddp/3ddp_flux.png)  |



```{figure}
:label: fig-spins

![](./figures/3ddp/3ddp_atype.png)
![](./figures/3ddp/3ddp_path_a.png)
![](./figures/3ddp/3ddp_ctype.png)
![](./figures/3ddp/3ddp_path_c.png)
![](./figures/3ddp/3ddp_sp1.png)
![](./figures/3ddp/3ddp_flux.png)


Core spin order, and corresponding electron delocalisation path. (a). 'A type' order: the spins are
parallel within the 111 planes (shown) and anti-parallel between neighbouring planes. (b) The blue and red bonds show the electron delocalisation pathway for up and down spin electrons in the A type phase. The path is effectively two dimensional. (c) 'C type' phase with the spins parallel on alternating 110 planes, and anti-parallel on neighbouring planes. (d) The delocalisation path, consisting of the 110 planes and the horizontal 001 planes. (e) A typical spiral phase and (f) the 'flux' phase. Since the spin configurations are non-collinear the electrons delocalize over the whole system.

```


For collinear AF configurations, the rough band scheme is as shown in @vlabel(b). The conduction path gets divided into two sublattices, such that each spin channel gets to delocalize in one sublattice (in which all the core spins point in same direction, making the sublattice ferromagnetic.) See @fig-spins(a)-(b), and @fig-spins(c)-(d) for the details of the conduction path. In one such sublattice, only one of the $\uparrow$ or $\downarrow$ delocalized, the other remains localized. The roles of $\uparrow$ and $\downarrow$ are reversed in going from one sublattice to other, as a result one gets spin-degenerate localized and dispersive bands for AF phases.

### Methods of solution

#### Monte Carlo

The model involves spins and fermions, and if the spins are 'large', $2S \gg 1$, they can be approximated as classical. This should be reasonable in materials like SFMO where $S = 5/2$. Even in the classical limit these spins are annealed variables and their ground state or thermal fluctuations have to be accessed via iterative diagonalization of the electronic Hamiltonian. As mentioned in chapter @chap-modmeth, we use a cluster based Monte Carlo (MC) method where the
cost of a spin update is estimated via a small cluster Hamiltonian instead of diagonalizing the whole system (@tca).
We typically use a $12 \times 12 \times 12 $ system with the energy cost of a move estimated via a $4\times 4\times 4$
cluster built around the reference site.

We principally track the magnetic structure factor to explore the nature of magnetic order

\begin{equation}
  S({\bf q} )={1 \over N^2} \sum_{{\bf r}, {\bf r}'}
  \langle {\bf S}_{\bf r}.{\bf S}_{\bf r'} \rangle
  {e}^{i {\bf q}  \cdot ({\bf r} - {\bf r}')}
\end{equation}

where $\langle ... \rangle$ denote thermal average. Although the magnetic lattice is FCC, the electrons delocalize
on the combined B-B$'$ system which is a cubic lattice. Hence we define our wavenumbers ${\bf q}$ with respect to the full B-B$'$ lattice. As a result even a simple state like the ferromagnet corresponds to peaks at ${\bf q} =(0,0,0)$ and ${\bf q} =(\pi,\pi,\pi)$ and not just ${\bf q} =(0,0,0)$. This is because the spin field is also defined on B$'$ sites and it has to have zeros value on these sites.

The possibility of complex order in the ground state the Monte Carlo may require large annealing time, and involve noisy
data. So, to complement the MC results we have also used a variational scheme discussed below.

#### Variational scheme

We now move to the variational approach. The variational states that we consider here are more complicated than that discussed in the last chapter, and are ${\cal O}(N^2)$ in number, so we need some caution in implementing the scheme.
We compute the energy for periodic configurations where,

\begin{eqnarray}
  \label{eq:spfam}
  {\bf S}_{\bf r}  =
  p_{\bf r} \left(  {\hat x} 
  \sin\theta_{\bf r}\cos\phi_{\bf r} +
  {\hat y} \sin\theta_{\bf r} \sin\phi_{\bf r} + {\hat z} \cos\theta_{\bf r} \right)
\end{eqnarray}

with $\theta_{\bf r} = {\bf q}_{\theta}\cdot{\bf r} $ and $ \phi_{\bf r} = {\bf q}_{\phi}\cdot{\bf r} $ with $p_{\bf r}= 1$ if ${\bf r} \in B$ and $p_{\bf r}= 0$ if ${\bf r} \in B^{\prime}$. ${\hat x}$, _etc._, are unit vectors in the corresponding directions.

The vector field ${\bf S}_{\bf r}$ is characterized by the two  wavevectors ${\bf q}_{\theta}$ and $ {\bf q}_{\phi}$.
For a periodic configuration, these should be ${\bf q}_{\theta} = \frac{2\pi}{L}(q_1,q_2,q_3)$ and ${\bf q}_{\phi} = \frac{2\pi}{L}(p_1,p_2,p_3)$, where $q_i$'s and $p_i$'s are integers, each of which take $L$ values in $\{0,1,2,3,...L-1\}$.
There are $\sim L^{6}$ ordered magnetic configurations possible, within this family, on a simple cubic lattice of linear dimension $L$.

The use of symmetries, _e.g._, permuting components of $q_{\theta}$, _etc._, reduces the number of candidates somewhat, but they still scale as $\sim L^{6}$. For a general combination of ${\bf q}_{\theta}, {\bf q}_{\phi}$ the eigenvalues of H cannot be analytically obtained because of the non trivial mixing of electronic momentum states. We have to resort to a real space diagonalization. The Hamiltonian matrix size is $2 N \times 2N$ (where $N=2L^{3}$) and the diagonalization cost is $\sim N^3$. So, an exhaustive  comparison of energies based on real space diagonalization costs $\sim N^5$, possible only for $N \le 8^3$.

We have adopted two strategies:

i. we have pushed this `${\bf q}_{\theta}, {\bf q}_{\phi}$' scheme to large sizes via a selection process described 
below, and

ii. for a few collinear configurations, where Fourier transformation leads to a small matrix, we have compared energies on sizes $\sim 100^3$. 

First, scheme (i). For $L=8$ we compare the energies of all possible phases, to locate the optimal pair $\{ {\bf q}_{\theta}, {\bf q}_{\phi} \}_{min}$ for each $\mu $. We then consider a larger system with a set of states in the neighbourhood of $\{ {\bf q}_{\theta}, {\bf q}_{\phi} \}_{min}$. If we consider $\pm \pi/L$ variation about each component of ${\bf q}_{\theta,min}$, {\it etc}, that involves $3^6$ states. The shortcoming of this method is that it explores
only a restricted neighbourhood, dictated by the small size result. We have used $L = 12,16,20$ within this scheme.


```{table}
:label: tblsq

|Phase  | Peak location in $S({\bf q})$ |
|---    |---                            |
| FM    | (0,0,0),($\pi$,$\pi$,$\pi$)   |
|A-type | ($\frac{\pi}{2}$,$\frac{\pi}{2}$,$\frac{\pi}{2}$),($\frac{3\pi}{2}$,$\frac{3\pi}{2}$,$\frac{3\pi}{2}$)|
|C-type | (0,0,$\pi$),($\pi$,$\pi$,0)   |
|Flux   | $(\pi,0,0),(0,\pi,0),(0,0,\pi)$, $(\pi,\pi,0),(\pi,0,\pi),(0,\pi,\pi)$|
|$\uparrow\uparrow\downarrow\downarrow$ phase | $(\frac{\pi}{2},0,0),(\frac {3\pi}{2},0,0),(\frac {\pi}{2},\pi,\pi),(\frac{3\pi}{2},\pi,\pi)$|
|SP$_1$:${\bf q}_{\theta}=(0,\frac{\pi}{2},\pi),{\bf q}_{\phi}=0$ | $(0,\frac{\pi}{2},\pi),(\pi,\frac{\pi}{2},0),(0,\frac{3\pi}{2},\pi),(\pi,\frac{3\pi}{2},0)$|
|SP$_2$:${\bf q}_{\theta}=(0,\frac{\pi}{2},\pi)$ | $(0,\frac{\pi}{2},\pi),(\pi,\frac{\pi}{2},0),(0,\frac{3\pi}{2},\pi),(\pi,\frac{3\pi}{2},0)$|
|${\bf q}_{\phi}=(0,\frac{\pi}{2},0)$ | $(0,0,\pi),(\pi,0,0)+(\pi,\pi,0)+(0,\pi,\pi)$|
|SP$_3$:${\bf q}_{\theta}=(0,\frac{\pi}{2},\pi)$ |$(0,\frac{\pi}{2},\pi),(\pi,\frac{\pi}{2},0),(0,\frac{3\pi}{2},\pi),(\pi,\frac{3\pi}{2},0)$|
|${\bf q}_{\phi}=(\frac{\pi}{2},0,\frac{\pi}{2})$ | $(\frac{\pi}{2},\frac{\pi}{2},\frac{3\pi}{2}),(\frac{3\pi}{2},\frac{3\pi}{2},\frac{\pi}{2}), (\frac{\pi}{2},\frac{3\pi}{2},\frac{3\pi}{2}),(\frac{3\pi}{2},\frac{\pi}{2},\frac{\pi}{2})$ |


Candidate phases, the associated ${\bf q}_{\theta}, {\bf q}_{\phi}$, for the spirals, and the peak locations in the structure factor $S({\bf q})$. All the {\bf q} components have the same saturation value, given by $\frac{1}{2N_p}$, where $N_p$ is the number of non-zero {\bf q} peaks in the S({\bf q}). $N_p=2$ for FM, A and C, $N_p=4$ for $\uparrow\uparrow\downarrow\downarrow$ and SP$_1$,$N_p=6$ for flux and $N_p=8$ for SP$_2$ and SP$_3$. The factor of $\frac{1}{2}$ comes as we have half the spins at zero value, which halves the normalization.
```


The phases that emerge as a result of the above process are (i) FM, (ii) A-type, (iii)  C-type, (iv) 'flux', and (v) three spirals SP$_1$, SP$_2$, SP$_3$. A-type  consists of ($1,1,1$) FM planes with alternate planes having opposite spin orientation (see @fig-spins-a). If we convert each of these planes to alternating FM lines, so that the overall spin texture is alternating FM _lines_ in all directions, we get C-type phase (see @fig-spins-c).

The 'flux' phase is different from the spiral families described using period vectors ${\bf q}_{\theta},{\bf q}_{\phi}$. It is the augmented version of 'flux' phase used in cubic lattice double exchange model by Alonso _et al_ (Table-I of ref. @PhysRevB.64.054408). It has spin-ice like structure, and is described by

$$
{\bf S}({\bf r})=\frac{p({\bf r})}{\sqrt{3}}((-1)^{y+z},(-1)^{z+x},(-1)^{x+y})
$$

The spiral SP$_n$ phases are characterized by commensurate values of ${\bf q}_{\theta},{\bf q}_{\phi}$ (See @tblsq for details of periods and the S(q) peaks). 

The simplest, SP$_1$ can be viewed as $\frac{\pi}{2}$-angle pitch in the $(110)$,$(101)$ and $(011)$ directions. The other two spirals SP$_2$ and SP$_3$ are respectively C-type and A-type modulations upon SP$_1$. Just as flipping alternate $1,1,1$ planes in a FM leads to the A type phase, flipping the spins in the $(111)$ planes alternatively in SP$_1$, leads to SP$_3$. Analogously, flipping FM lines in a FM and leads to C-type order - and a similar exercise on SP$_1$ leads to SP$_2$. This modulation is also seen in the $S({\bf q})$ peaks of SP$_2$ and SP$_3$. See the @tblsq, where all the three spirals have 4 S({\bf q}) peaks common, and SP$_2$ and SP$_3$ possess extra S({\bf q}) peaks of the A-type and C-type correlations.

In scheme (ii) we take collinear phases that occur in the phase diagram and compare their energy  on very large lattices. 
This does not require real space diagonalization. The simple periodicity of these phases leads to coupling between only a few $\vert {\bf k} \rangle $ states. The resulting small matrix can be diagonalized and the eigenvalues summed numerically.
We also included the 'flux' phase in this comparison. The details of this calculation, and the the magnetic phase diagram from comparison of FM, A, C and flux phases on large lattice size is discussed in Appendix @appdx-dp.

_Particle hole symmetry in the model_: The electrons move on the cubic lattice divided into two FCC sublattices each of consists of only B or B$'$ sites. For each of these sublattice, one can define particle-hole transformation (@fazekas) as
$f_i\rightarrow f^{\dagger}_i$ and $m_{i\sigma} \rightarrow-m^{\dagger}_{i\sigma}$. This transforms the Hamiltonian as 


$$
H_{particle}(\Delta,t,t')-\mu N \longrightarrow H_{hole}(-\Delta,t,-t')-(\mu-\Delta)N
$$

When $t'=0$, this simplifies to

$$
H(\Delta,t)-\mu N \longrightarrow H(-\Delta,t)-(\mu-\Delta)N
$$

This symmetry reflects in the phase diagram as the repetition of the phases after half-filling. Introducing the $t'$ hopping destroys this symmetry, but a reduced symmetry still remains, which relates

$$
(\Delta,t,t')\longrightarrow(-\Delta,t,-t')
$$

This is reflected in the phase diagrams of particle-hole asymmetric case.

(ph-sym-case)=
## Results: nearest neighbour model

We now discuss the results in the particle-hole symmetric case, _i.e_, $t'=0$. The  $t' \neq 0$ situation is discussed in the next section. For each of these cases we first discuss the ground state phase diagram, then the nature of magnetic correlations at finite temperature, and finally the estimate of $T_c$.

Although the MC approach is 'unbiased', the results are are affected by finite size and the use of single spin based update. We use MC results to establish the dominant magnetic correlations in a parameter window and then explore these more carefully using the variational scheme. The MC based $T_c$ estimate is also checked against a rough energy difference calculation that be implemented on the variational ground state.

### Monte Carlo

We studied a  $N=12\times 12\times 12$ system using the cluster based update scheme. We used a large but finite $J$
to avoid explicitly projecting out any electronic states (@footnote1), since that complicates the Hamiltonian matrix but allows only a small increase in system size. The magnetic phases were explored for $\Delta = 0,~4$ and $10$.

```{figure} ./figures/3ddp/3ddp_phdiag_tp0.pdf
:width: 7cm
:height: 5.5cm
:align: center
:label: phdg1

Magnetic ground state for varying electron density, $n$, and effective B-B$'$ level separation, for the model with only BB$'$, _i.e._, nearest neighbour, hopping. The labels are: F (ferromagnet), A (planar phase), C (line like), FL ('flux') and SP (spiral). This figure does not show the narrow windows of phase separation in the model. The phase diagrams are generated via a combination of Monte Carlo and variational calculations on lattices of size up-to $20 \times 20 \times 20$.
```

In @phdg1, the  magnetic ground state is shown, obtained via a combination of Monte Carlo and variational calculations.
We see that the phase diagram is symmetric in density. For small $\Delta$, in the range $0-4$, we have FM, followed by A-type, C-type, and 'flux'  phase. The order reverses as we go in the other half of the density window. The G-type phase which was largest stable phase in 2D (Fig.2 and Fig.5 in Ref. (@sanyal:054411)) is almost taken over by the 'flux' phase. The stability of the 'flux' phase decreases with $\Delta$ and it does not show up for $\Delta >4$. The phases that dominate the phase diagram are listed in table @tblsq.

```{table}
:label: tab-sqA

| Phase | Plane normal | $S({\bf q})$ |
|---    |---           |---           |
|A$_1$  | ( 1, 1, 1)   | ($\frac{\pi}{2}$,$\frac{\pi}{2}$,$\frac{\pi}{2}$)+($\frac{3\pi}{2}$,$\frac{3\pi}{2}$,$\frac{3\pi}{2}$) |
|A$_2$  | ( 1,-1, 1)   | ($\frac{\pi}{2}$,$\frac{3\pi}{2}$,$\frac{\pi}{2}$)+($\frac{3\pi}{2}$,$\frac{\pi}{2}$,$\frac{3\pi}{2}$)|
|A$_3$  | ( 1, 1,-1)   | ($\frac{\pi}{2}$,$\frac{\pi}{2}$,$\frac{3\pi}{2}$)+($\frac{3\pi}{2}$,$\frac{3\pi}{2}$,$\frac{\pi}{2}$)|
|A$_4$  | (-1, 1, 1)   | ($\frac{3\pi}{2}$,$\frac{\pi}{2}$,$\frac{\pi}{2}$)+($\frac{\pi}{2}$,$\frac{3\pi}{2}$,$\frac{3\pi}{2}$)|

Peak location in the structure factors $S({\bf q})$ for the four A-type phases
```

Two complications arise in the Monte Carlo approach in the present model.

i. Additional degeneracy of some AF phases: In addition to the usual spin rotation symmetry, the  A-type and C-type phases
have four fold degeneracy. The A-type phase for example can arise from planes that are normal to any of the four body diagonals (not just (111)). This leads to growth of domains with different orientation as the system is cooled 
and multiple peaks in the  structure, @tab-sqA.

ii. Geometrical frustration leads to the presence of multiple minima with similar energy and increases the equilibriation time.


```{figure}
:label: sqplt1

| (a)                              | (b)                                  | (c)                                |
|---                               |---                                   |---                                 |
|![](./figures/3ddp/3ddp_fmsq.pdf) | ![](./figures/3ddp/3ddp_atype_sq.pdf)| ![](./figures/3ddp/3ddp_mid_sq.pdf)|


Temperature dependence of structure factor peaks for three typical densities and $t'=0$. (a). The ferromagnetic order at $n=0.2$ 
for $\Delta=0,~4,~10$. (b). The growth of A type correlations (and the noise around the principal peak) at $n=0.50$. The ordering wavevector $\vec{q_{0}}$ is listed in @tblsq. $\delta \vec {q_{0}}$ are $\sim {\cal O}(\frac{1}{L})$ (c). 'Flux' type correlations at $n = 1.50$. The features are at and around the ordering wavevector in @tblsq. Note the scale factors on the $y$ axis in (b) and (c).
```

An illustrative plot of peak features in $S({\bf q})$ as function of temperature $T$, is shown in @sqplt1 for some typical densities. For FM, S(${\bf q}_{FM}$) shows monotonic decrease of T$_c$ with increasing $\Delta$. For A-type and 'flux' phase, the S(**q**) data shows a number of sub-dominant **q** peaks whose number keeps increasing as we move to more complicated phases with increasing density. These sub-dominant peaks arise due to a combination of $(a)$ geometrical frustration and $(b)$ our cluster based update.

In @sq3d1 we show the full structure factor in the the three phases, namely FM, A-type and flux like. The data is visualized in following scheme. At every ${\bf q}$, a sphere is drawn, whose size, and colour scales with the value of $S({\bf q})$. The colour scheme has white colour for the low values of $S({\bf q})$, so that in the present scheme, only the most prominent ${\bf q}$ are displayed, and the smaller ones are essentially invisible.


```{figure}
:label: sq3d1

|Low T                                    | High T                                  |
|---                                      |---                                      |
| ![](./figures/3ddp/sq3d-fm-lowT.png)    | ![](./figures/3ddp/sq3d-fm-highT.png)   |
| ![](./figures/3ddp/sq3d-atype-lowT.png) | ![](./figures/3ddp/sq3d-atype-highT.png)|
| ![](./figures/3ddp/sq3d-flux-lowT.png)  | ![](./figures/3ddp/sq3d-flux-highT.png) |


The full $S({\bf q})$ at $T = 0$ (left column) and $T=0.06t$ (right column). The momentum along each axis goes from $0-\pi$. (a)-(b) is for FM, (c)-(d) is A-type, and (e)-(f) is for the flux like phase. The densities correspond to the same values as in @sqplt1. In these scattered point plots, the colour and the size of the points at given ${\bf q}$ scales with the $S({\bf q})$. The scaling is chosen different for each phase, but same for two temperatures. Because of the specific colour scheme chosen, the low values are small white circles, which are essentially invisible, highlighting only the higher ${\bf q}$ values. In each case (a)-(f), the three axes correspond to $q_x$,$q_y$,$q_z$ respectively, and are in units of $\pi$, ie., they go from 0 to $2\pi$.
```


For FM (@sq3d1 (a)-(b)), we see two bright spots at $(0,0,0)$ and $(\pi,\pi,\pi)$ at low temperature, which correspond to the ${\bf q}$ values for ideal ferromagnet (see @tblsq). At higher temperature $T=0.06t$, its weight goes down, but other ${\bf q}$ are still
negligible, as the temperature is lower than $T_c$.

The A-type phase should ideally have peaks at $(\frac{\pi}{2},\frac{\pi}{2},\frac{\pi}{2})$, and $(\frac{3\pi}{2},\frac{3\pi}{2},\frac{3\pi}{2})$, or one of its symmetry related ${\bf q}$s (@tab-sqA). However, at low temperature, as in @sq3d1(c) it has comparable weights corresponding to A$_1$ and A$_4$, and few subdominant neighbouring ${\bf q}$s. These weight quickly diminish with increasing temperature (@sq3d1(d)).

The @sq3d1(e) shows the structure factor at density where we expect the flux phase. Here the maximum weight lies close to ${\bf q}$ values corresponding to flux phase (@tblsq), but the weight is more dispersed, and there are a lot of sub-dominant ${\bf q}$s. With increasing temperature, they diminish quickly.


Using the structure factor data, we establish the $n-T_c$ phase diagram for $\Delta=0,4,10$ that is plotted in @tc3del. The Monte Carlo captures mainly three collinear phases, namely FM, A-type, and a $\uparrow\uparrow\downarrow\downarrow$ phase. The $\uparrow\uparrow\downarrow\downarrow$ phase corresponds to two FM up planes followed by two FM down planes and so forth. As the carrier density is increased by increasing $\mu$, we find a FM phase followed by the  A-type AF. A $\uparrow\uparrow\downarrow\downarrow$ phase appears in a thin window surrounded by FM itself. We suspected that this as a finite size effect, and a comparison with the energy of the FM on larger lattices ($20^3$), shows that the FM is indeed the ground state in the thermodynamic limit, and so we consider FM and $\uparrow\uparrow\downarrow\downarrow$ collectively as FM only, and presence of $\uparrow\uparrow\downarrow\downarrow$ is not indicated in the phase diagram.


```{figure} ./figures/3ddp/3ddp_12cube3delta.pdf
:width: 9.0cm
:height: 8.0cm
:align: center
:label: tc3del

$n-T_c$ diagram for $\Delta = 0,4,10$ (top to bottom rows) as estimated from the Monte Carlo. Starting from low density ($n=0$) towards high density ($n=1$), we find FM with high T$_c$, thin window of A-type order with very low T$_c$ compared to FM, followed by the 'flux' phase (at $\Delta=0$) or 'spiral' (at larger $\Delta$). The symbols are the actual MC estimated T$_c$, while the smooth lines are fit to the data.
```

The FM is stable at the ends of the density window, and its region of occurrence is slowly enhanced as we increase $\Delta$, see @phdg1 as well. The $T_c$ however decreases with increasing $\Delta$ since the degree of B-B$^{\prime}$ mixing (and kinetic energy) decreases.

With increase in $n$ the 2D system is known to make a transition to a line-like phase, and then a 'G type' phase (up spin surrounded by down, etc). The equivalent in 3D  would be a progression from FM to a 'planar' (A type) phase, then a 'line like' (C type) phase and finally to a G type phase if possible. Numerical complexity and the geometric constraint modify the picture as below.

We do access the A type phase with some difficulty but our Monte Carlo cannot access the long range ordered C type phase. However, we see clear evidence of C type correlations in the structure factor. Comparing the energy of the ideal C type phase with the short range correlated phase that emerges from the MC we infer that C type order is indeed preferred over a parameter window. However, we cannot estimate a reliable $T_c$ scale. In the next section we will see the variational results on the C type phase and get a rough estimate of the $T_c$.

```{figure}
:label: dos1

![](./figures/3ddp/3ddp_dos_del0_tp0p0.pdf)
![](./figures/3ddp/3ddp_dos_del6_tp0p0.pdf)


Density of states for the F, A, C, FL ('flux') and PM (paramagnetic) phases. (a) $\Delta=0$ and (b) $\Delta=6$. For both $\Delta$ the bandwidth decreases in the sequence: F, PM, C, FL, and A (FL and C have same bandwidth). The plot for $\Delta=6$ is split in two parts, with the region between $\epsilon=[0,6]$, with zero weight, omitted. The $\delta$ function arises from the localized B$^{\prime}$ level.
```

The G type phase is geometrically disallowed on the B sublattice due to its FCC structure. An examination of the structure factor in the density window $n =[1,2]$ suggests  'flux' like correlations at small $\Delta$ which evolves into a spiral at larger $\Delta$. The frustration reduces the $T_c$ of the phases in this density window compared to that of the FM. We can calculate the energy difference between a fully random spin configuration and the variational ground state. This $\delta E$ serves as a crude measure of the $T_c$ of the phase.

When $t'=0$, the electron delocalisation happens through B-B$'$-B paths only (see the conduction paths, for example of collinear phases A and C in @fig-spins(b) and @fig-spins(d) respectively). In this case all the phases have an atomic level located at $\epsilon_{B'}(=0)$ in the limit $J\rightarrow \infty$. This is directly seen in the density of states (DOS) of these phase. In @dos1 we show the DOS for the F, A, C, 'flux' and paramagnet phases. This dispersionless level gives constant $T_c$ in density region $n=[1,2]$. This feature, and several others, are modified by finite B$'$-B$'$ hopping, which leads to broadening of this level. It makes the DOS of the various magnetic phases asymmetric (in energy) and also destroys the particle-hole symmetry in the phase diagram.  

### Variational scheme

Using the variational scheme discussed earlier one can establish a ground state phase diagram. This is consistent, overall, with correlations that we see in the Monte Carlo, and now allows us to compare candidate phases on large sizes. This establishes the window of existence of the collinear phases, FM, A and C.

For the middle part of the density window no simple phase is suggested by the Monte Carlo. The variational scheme suggests the phases to be SP$_1$, SP$_2$, SP$_3$, and 'flux'. See the configurations in @fig-spins (e)-(f) and $S({\bf q} )$ details from @tblsq.

The variational scheme also allows a rough estimate of the $T_c$ scale of the ordered state. Ideally, one should compute the energy of 'spin wave' configurations about the non trivial ground state, fit these to an effective Heisenberg model, and then work out the $T_c$ of that model. Here we simply compute the 'binding energy' of each ordered phase, _i.e_, its energy gain with respect to the paramagnetic phase at the same electron density, and use the size normalised value as an estimate of $T_c$.

$$
\delta E = \frac 1N \left(E_{VC}(n) - E_{para}(n)\right)
$$

where $E_{VC}$ corresponds to the variational minimum and $E_{para}$ to the paramagnet.

This calculation is no substitute for the full MC, and is only meant to supplement the MC based $T_c$ information
and provide a rough estimate where MC is noise limited.

```{figure} ./figures/3ddp/3ddp_deltae-tp0.pdf
:width: 14.0cm
:height: 4.9cm
:label: delE

The per site energy difference $\delta E$ of the variational ground-state and the paramagnetic phase. This provides a rough estimate of the $T_c$. The parameters are $(a)\Delta = 0,(b)\Delta = 4, (c)\Delta = 10$ and $t'=0$ in all cases. The sequence of phases from low density to middle is FM, A, C and 'flux' ($\Delta = 0$) or spiral ($\Delta = 4,10$). The decrease in the 'T$_c$' with $\Delta$ is more drastic in AF phases.
```

(ph-asym-case)=
## Results: next neighbour hopping

The model with only 'nearest neighbour' (BB$'$) hopping has a rich phase diagram. However, this has the artificial feature of a non dispersive level. In reality all materials have some degree of B$'$B$'$ (@sanyal:224412) hopping due to larger size of B$'$ ion, and we wish to illustrate the qualitative difference that results from this hopping. We explored two cases, $t'=0.3$ and $t'=-0.3$ for these particle-hole asymmetric cases.

The $n-\Delta$ ground state phase diagram for $t'=\pm 0.3$, obtained by a combination of MC, and variational calculation, is shown in @phdg2 . Turning on $t'$ has a significant effect on the phase diagram, compare with the $t'=0$ case, @phdg1. The particle hole symmetry $(n \rightarrow 3-n)$ is destroyed but a reduced symmetry $(n,~\Delta,~t')\rightarrow (3-n,-\Delta,-t')$ still holds. The phase diagram is richer in the middle of the density window where crossing among various phases occurs at different densities. Due to the symmetry mentioned above it is enough to discuss the $\Delta > 0$ case with $t'=\pm 0.3$.

```{figure} ./figures/3ddp/3ddp_phdiag_tppm3.pdf
:width: 10.0cm
:height: 6.0cm
:label: phdg2

Ground state phase diagram in the presence of $t'=\pm0.3$.
```

The A-type phase becomes very thin in the left, but unaffected by $\Delta$, while in right side it widens up in the low $\Delta$ and gets replaced by the spiral quickly as we go up in $\Delta$. 'flux' and C-type both become stable for high $\Delta$ with a gradual shift in the high density. For $t'=-0.3$, at very small $\Delta$ in the left and the middle part A-type and the spiral are major candidates with small window for C-AF and 'flux'. The behaviour in this part is not very sensitive to sign of $t'$.

Focusing on $t'=-0.3$, as go up from $\Delta=0$ to $\Delta\sim 5$ the AF phases become less and less stable and are almost wiped out from the left part of the density, and FM becomes stable there. The largest stability window of FM occurs roughly near $\Delta \sim 5$, where its stable up-to $n \sim 1.8$. Going further with higher $\Delta$, FM looses its stability, from C type, 'flux' and spirals. However, there is very thin strip of stability of the FM in the band edge in the left part, and towards the middle density, there is re-entrance of the FM phase. In the right part of the density window we have FM, A type and spiral. Increasing $\Delta$ reduces the stability of A type to FM, making it vanish near $\Delta\sim 7$, while FM window keeps increasing with $\Delta$.

Overall, $t'\Delta > 0$, shows a rich set of antiferromagnetic phases, while $t'\Delta < 0$, gives a ferromagnetic window, suppressing antiferromagnetic phases.


### Monte Carlo

```{figure} ./figures/3ddp/3ddp_sq_AC_tp.pdf
:width: 9.9cm
:height: 4.9cm
:label: sqplt2

$S({\bf q})$ for $t'=0.3$ and $\Delta=0$ at (a): a typical density $n\sim 0.5$ for A-type phase and (b): a typical density $n\sim 1.2$ for C type phase. A demonstration of $S({\bf q})$ with no sub-dominant peaks, unlike at $t'=0$.
```


```{figure}
:align: canter
:label: sq3d2

| Low T                                      | High T                                      |
|---                                         |---                                          |
| ![](./figures/3ddp/sq3d-atype-tp-lowT.png) | ![](./figures/3ddp/sq3d-atype-tp-highT.png) |
| ![](./figures/3ddp/sq3d-ctype-tp-lowT.png) | ![](./figures/3ddp/sq3d-ctype-tp-highT.png) |

The full $S({\bf q})$ at $T = 0$ (left column) and $T=0.05t$ (right column) (a)-(b) is for A-type, (c)-(d) and is C-type at the same densities as @sqplt2. The plotting scheme is same as in @sq3d2. The scaling is chosen different for each phase, but same for two temperatures. The visible points denote the dominant ${\bf q}$ values. The three axes correspond to $q_x$,$q_y$,$q_z$ respectively, and are in units of $\pi$, ie., they go from 0 to $2\pi$.
```


In @sqplt2(a),(b) we show the structure factor data at two densities, for (a) A type and (b) C type phases, to demonstrate one remarkable difference from the particle-hole symmetric case. @sq3d2 shows the full structure factor at low (T=0) and some high temperature ($T=0.05t$) at the same densities for A and C type phases.

As we saw earlier in @sqplt1 (temperature dependence) and @sq3d1 (full $S({\bf q})$) for $t'=0$ the structure factor data were very noisy for AF phases, with many sub-dominant **q** peaks around the central peak. The saturation value for the A-type peak in the symmetric case was $\sim 10^{-2}$, while now it is $\sim 0.2$, close to the ideal value of  $0.25$! This is also evident for the full structure factor. @sq3d2(a) shows clean peak at $(\frac{3\pi}{2},\frac{\pi}{2},\frac{\pi}{2})$ and $(\frac{\pi}{2},\frac{3\pi}{2},\frac{3\pi}{2})$, with other ${\bf q}$s essentially zero. The largest weights of C-type (@sq3d2(c)) are close to $(\pi,0,0)$ and $(0,\pi,\pi)$, with very few subdominent ${\bf q}$s (recall table @tblsq for ${\bf q}$ values of clean phases).

The sharp change in the structure factor makes the identification of the $T_c$ scale more reliable. Although inclusion of $t'$ does not remove the noise completely, it is reduced over a reasonable part of the phase diagram.

@ntc-asym(a) presents the $n-T_c$ phase diagram for $t'=0.3$ and $\Delta=0$ established from Monte Carlo, along with the $\delta E$ from the variational approach (@ntc-asym(b)). In this case, the phases that appear as a function of density $n$ are FM, A type, spiral,
C type, A type and FM again. For FM, the window of stability gets reduced in  the left (low density) part but enhanced in the right (high density) part. The $\uparrow \uparrow \downarrow \downarrow$ phase appears again, but being a finite size artifact, is absorbed in the FM (and not shown).

The $T_c$ is usually reduced, from the symmetric ($t'=0$) case, as $BB'$ hopping provides conduction paths that are non-magnetic. There is a wider space with moderate $T_c$ for A type phase, located asymmetrically in density. It is more stable, in the right window,
than left window. The correlations of spiral and C type phases are also captured with relatively less noise, see @sqplt2(b) for example of C-type correlation. The $n-T$ phase diagram for $t'=-0.3$ and $\Delta=0$, can be obtained from transformation $n\longrightarrow 3-n$, _i.e._, reversing the density axis of @ntc-asym(a),(b).


### Variational scheme

We also used the variational scheme to get an independent feel for the ground state and the $\delta E$ for $t'=\pm0.3$. For $t'=0.3$ the trends from MC are well reproduced by the variational scheme on large $(20^3)$ systems at $\D=0$. We observe reduced stability of FM at low density and enhancement at high density. 


```{figure}
:align: center
:label: ntc-asym

![](./figures/3ddp/3ddp_delta_0_tp_pp3.pdf)
![](./figures/3ddp/3ddp_deltae-del-0-tp3.pdf)

Phase diagram obtained via Monte Carlo (left) and from the variational calculation (right) at $t'=0.3$ and $\Delta=0$.
```

%\begin{figure}[h!]
%  \begin{center}
%    \psfig{figure=3ddp_dos_del0_tppp3.pdf,width=8.0cm,height=5.0cm,angle=0}\\
%    \psfig{figure=3ddp_dos_del6_tppp3.pdf,width=8.0cm,height=5.0cm,angle=0}\\
%    \psfig{figure=3ddp_dos_del6_tpmp3.pdf,width=8.0cm,height=5.0cm,angle=0}
%  \end{center}
%  \caption{\label{dos2} 
%    DOS for the F, A, C, FL, PM phases
%    ~{(a):} $\D=0$, $t'=0.3$, there is no resemblance to the particle-hole
%    symmetric case. FM and PM have largest bandwidth, while A, C, `flux'
%    have almost same bandwidth
%    ~{(b):} $\D=6$, $t'=0.3$, due to large band-gap, two bands
%    are shown in two different panels (left, right) the same
%    bandwidth order, right band less effected from $t'$, being
%    situated around $\D$
%    ~{(c):} $\D=6$, $t'=-0.3$. The structure of the band edges has
%    changed drastically. Now band edges of the FM, `flux' and C type
%    coincide on the left, while on the right edge of the first panel
%    FM is more widespread.
%  }
%\end{figure}
% ---------------------------------------------------

Note that the overall correspondence between the Monte Carlo and the variational approach is much better here than in the $t'=0$ case, @tc3del and the @delE.

In @delta-e we have shown the $\delta E(n)$ calculated for 20$^3$ size, for $t'=\pm0.3$. For $t'=0.3$ and $\Delta=0,4,10$ (@delta-e(a)-(c)) shows asymmetric $\delta E$ (or $T_c$), for ferromagnet. The stability windows of the A type is enhanced, the large window of flux phase that was for $t'=0$, is reduced in competition to spiral and C type. For the $t'=-0.3$, $\Delta=0$ (@delta-e(d)) is just
density reversed due to symmetry. However, the intermediate $\Delta=4$ (@delta-e(e)) has a large stability window of ferromagnet. Here, though the $\Delta$ and $t'$ are non-zero, due to unusually large stability window, the $\delta E$(or $T_c$) is large. For larger $\Delta=10$ (@delta-e(f)), the ferromagnet appears in the middle and right with moderately reduced $\delta E$ (or $T_c$), while the same is heavily suppressed for antiferromagnetic phases.

```{figure}
:label: delta-e

(delta-e-a)=
![](./figures/3ddp/deltae-tpp3.pdf)
(delta-e-b)=
![](./figures/3ddp/deltae-tpm3.pdf)

Asymmetric case, the energy difference $\delta E$ of ground-state and paramagnetic phase. Top: $t'=0.3$ The trends of $\delta E$ match with T$_c$. Bottom: $t'=-0.3$ where FM is stable in the large portion of the density.
```

To summarize, from the MC and variational data we learn that, apart from asymmetry in the phase diagram, collinear FM and A type phases become stable in wide density window. Their $T_c$ however is slightly reduced than the symmetric case. The S(**q**) data showing less noise for A, C type and spirals indicates that the energy landscape become 'smoother' by $t'$ so that annealing process
becomes easier to get to the ground state. The energy differences $\delta E$ as well as MC estimated $T_c$s show overall decrease with $t'$. This is understandable as, by introducing $t'$ we allow electrons to more on the 'non-magnetic' sublattice B$'$. Now the energy of any phase, depends on the energy gain via the hopping process. From the nearest $f-m$ hopping, this gain scales as $\frac{t^2}{\Delta}$ subject to spin configurations, while the from the next nearest $m-m$ hopping, this gain simply scales as $t'$, and doesn't care upon spin configurations. So more we increase $t'$ and $\Delta$, the more we are making the energy of the system insensitive to
spin-configurations. The asymptotic limit of this is $\frac{t^2}{\Delta}\rightarrow 0$ when every phase has same energy as paramagnet. 

In the couple of paragraphs below we try to create an understanding of how the phase diagram is affected by $t'$. Unfortunately we do not understand the effects over the entire density window yet.

For $t'=-0.3$, the FM loses its stability to AF phases even at low $n$. That is puzzling since one would expect  the FM phase to
have the largest bandwidth. We recall that in the $t'=0$ case, there is a localized band coming from B$'$ level for all the phases. The dispersion of this previously localized level causes the $m$ and $f$ to have a ${\bf k}$ dependent separation, which was $\Delta$
for all ${\bf k}$ in the  symmetric case. The separation for these levels in the asymmetric case is $\Delta_{\bf k}=\Delta - \epsilon'_{\bf k}$, which varies from $\Delta - 12|t'|$, to $\Delta + 12|t'|$ in 3D. In 2D it varies from from $\Delta - 4|t'|$, to $\Delta + 4|t'|$. @edge shows the lowest eigenvalues of F,A,C and flux phases with $\Delta$ for $t'=\pm0.3$ and we see how a crossing occurs at $t'=-0.3$.

```{figure} ./figures/3ddp/3ddp_edge_delta.pdf
:width: 8cm
:height: 5cm
:label: edge

Asymmetric case, lowest eigenvalues plotted as function of $\Delta$ for the F,A,C and flux phases calculated from the dispersions. (a) $t'=-0.3$ and (b) $t'=0.3$.
```

We make a general observation about the change in the 'energy landscape' of the model, in the space of spin configurations, with changing $t'$. If $t' \gg t$ then the electrons could delocalize on the wide $t'$ based band populating the non magnetic sites only. Magnetic order would make little  difference to electronic energies and the energy landscape would be featureless. There are no 
ordered states as minimum in this landscape. Contrast to $t'=0$, where delocalisation takes place necessarily through the magnetic sites and deep minima in in the landscape represent ordered states in real space. There are presumably shallow metastable states possible too.

At intermediate $t'$ the ordered states are shallower, since the gain from magnetic ordering is lower, but the metastable seem to be affected even more, if the relative ease of Monte Carlo annealing is any indicator.

(discuss)=
## Discussion

The real double perovskites are multi-band materials, involving additional interaction effects and antisite disorder beyond what
we have considered here. Nevertheless, we feel it is necessary to understand in detail the phase diagram of the `simple' model 
we have studied, and then move to more realistic situations. In what follows, we first provide a qualitative comparison of the trends we observe with experimental data, and then move to a discussion of issues that are ignored in the present model.

### Comparison with experiments

There is limited experimental signature (@sugata-afmm) of metallic AF phases driven by the kind of mechanism that we have discussed.
So, the comparison to experiments is, at the moment, confined to the $T_c$ scales (@dp-tc1, @dp-tc2) _etc_, of the ferromagnetic DP's. 

From the _ab initio_ calculations (@sanyal:224412) the sign $t'/t\sim 0.4 >0$ and $\Delta > 0$, so one can compare the right panel of @phdg1 qualitatively with experiments.

In a material like SFMO the electron density can be increased by doping La for Sr, _i.e._, compositions like Sr$_{2-x}$La$_x$FeMoO$_6$.
This was tried (@dp-tc1) and the $T_c$ increased from 420K at $x=0$ to $\sim$ 490K at  $x=1$. SFMO has threefold degeneracy of the active, $t_{2g}$, orbitals while we have considered a one band model. When we create a correspondence by dividing the electron count by the maximum possible per unit cell (3 in our case, 9 in the real material), in our units $x=0$ corresponds to $n=0.33$ and $x=1$ to $n=0.66$.

When $t'=0$, as a function of $n$ the  $T_c$ peaks around $n=0.2$, @tc3del, quite far from the experimental value. However, in the
presence of $t'=-0.3$ and $\Delta=4$, @delta-e(e), the peak occurs above $n=1$. So, modest $t'$ can generate the ferromagnetic window
that is observed, and produce a $T_c \sim 0.1t$. For $t \sim 0.5$eV, this is in the right ballpark.

Ray _et al_ experimentally estimate the onset of AF order upon La doping to be $x\sim 1.1-1.5$, which corresponds to $n\sim 2.1-2.5$. Our onset of AF order, for $\D$ in [0-10], is  $n\sim 0.5-0.75$, which for SFMO would be $n\sim 1.5-2.1$. This is quite close to experiments. However, inclusion of finite $t'/t>0$, pushes this to lower values.

### Additions to the model

_(i)~Effect of orbital variables:_ Apart from renormalization of the electron count, multiple orbitals could, in principle, 
have a qualitative effect. If the local orbital degeneracy is lifted by Jahn-Teller effect then the resulting 'orbital moment' could order in some situations. This orbital ordered (OO) background can modify electron propagation and the magnetic state. This is known to happen at some dopings in the manganites. Even there, however, the broad  sequence of magnetic phases is consistent with predictions from a one band model. The double perovskites do not seem to involve strong lattice effects, the orbital degeneracy survives, and there is no orbital order. This suggests that there is even better chance of a one band model being qualitatively correct here, compared to the manganites.

Had there been strong OO effects, the spin-spin coupling in that background may have picked up strong directionality, and the geometric frustration could have been irrelevant. This does not seem to happen in most double perovskites. Indeed, there are experiments on the insulating DP's (@ins1, @ins2, @ins3) where the geometric frustration of the FCC lattice leads to a non trivial magnetic state, unrelieved by the presence of multiple orbitals.

We of course expect that the phase boundaries and $T_c$ scales that we calculate would be affected by the orbital degeneracy. However,
the trends in the phase diagram with increasing density simply reflect a growing AF tendency and the non coplanar phases emerge due to the impossibility of Neel order. 

_(ii)~Antisite disorder:_ Attempts to increase $n$ via A site substitution also brings in greater antisite disorder (B-B$'$ interchange) and even the possibility of newer patterns of A site ordering (!) complicating the analysis. For example, one would try 
compositions of the form: A$_{2-x}$A$'_x$BB$'$O$_6$, where A and A$'$ have different valence in an attempt to change $n$. The assumption is that the A$'$ only changes $n$ without affecting other electronic parameters, _i.e._, A$'$ ions do not order and remain in an alloy pattern. This may not be true. In fact, at $x=1$, the material AA$'$BB$'$O$_6$ may have a specific A-A$'$-B-B$'$ ordering pattern that affects electronic parameters in a non trivial way and one cannot understand this material as a perturbation on A$_{2}$BB$'$O$_6$. In such a situation one needs guidance from experiments and _ab initio_ theory to fix electronic parameters as $x$ is varied. All this before one even considers the inevitable antisite (B-B$'$) disorder and its impact on magnetism (@vn-pm-af-asd).

(conclude)=
## Conclusions

We have studied a one band model of double perovskites in three dimensions in the limit of strong electron-spin coupling on the
magnetic site. The magnetic lattice in the cubic double perovskites is FCC and increasing the electron density leads from the ferromagnet, through A and C type collinear antiferromagnets, to spiral or 'flux' phases close to half-filling. We estimate the $T_c$ of these phases, via Monte Carlo and variational calculation. The introduction of B$'$B$'$ hopping $t'/t \sim 0.3$ significantly alters the phase diagram and $T_c$ scales and creates a closer correspondence to the experimental situation on DP ferromagnets.

