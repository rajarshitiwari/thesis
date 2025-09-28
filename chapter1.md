---
title: Introduction
bibliography:
  - references.bib
numbering:
  heading_1: true
  heading_2: true
  myst:
    enable_extensions: ["attrs_inline", "attrs_block"]
---


(chap-intro)=
# Introduction


## Overview of frustration and correlation

Geometric frustration in magnetism is best understood in the context of the nearest neighbour Ising antiferromagnet on a triangular lattice. Variants of this, involving triangular motifs in higher dimensions, quantum spins, and more complex interactions, define this well explored field. All these systems are 'insulators', with no relevant charge degrees of freedom, and the nature of spin-spin interaction is predefined (otherwise the notion of frustration itself
becomes ambiguous).

Correlated systems, as we will use the term in the thesis, involve itinerant electrons. The magnetic degrees of freedom, independently present or self generated, couple to these electrons. For us the magnetic degrees of freedom
will reside on a traditional 'frustrated' structure, but the interaction between them is not necessarily short range antiferromagnetic. In fact when the electron system is ungapped the magnetic interaction is effectively long range.

For us, the frustrated lattice mainly serves to rule out Neel order. We generally do not know the spin-spin interaction, and need to solve the electron problem '_ab initio_' to infer the magnetic state. This is where the focus of the present thesis differs from the mainstream of frustrated magnetism.

In what follows we review, successively, some of the general features
associated with frustration, correlation effects, the combination of the two, and then aspects of double perovskite and Mott phenomenology relevant for us.

### Geometric frustration

To introduce the notion of geometric frustration let us start with the model of Ising spins ($\sigma_i=\pm 1$) on a lattice with nearest neighbour (NN) coupling $J$. The Hamiltonian is given by

$$E = J\sum_{ij\in NN}{\sigma}_i{\sigma}_j$$

If $J<0$ the ground state corresponds to all spins parallel, with 
total energy $E=-\frac{Nz|J|}{2}$, $N$ being the number of lattice sites and $z$ the number of nearest neighbours. Since $\frac{Nz}{2}$ is also simply the number of pair interactions, one says that in this ferromagnetic case
all pairwise interactions are satisfied in the ground state.

When $J>0$, one may naively expect that the ground state would correspond to all NN pairs being _anti-parallel_. However, in contrast to a ferromagnet, such an antiferromagnetic state may not exist for a given lattice. The existence of such a state in a lattice, with all pairwise interactions satisfied, is possible only when the lattice sites can be divided into two disjoint subsets (or sub-lattices) such that all neighbours of a site in one set  belong to
the other set. This is a  geometric property of the lattice, and when it is satisfied we call the lattice bipartite. The nearest neighbours of a given site in such a lattice _are not themselves nearest neighbours of each other_,
so a spin arrangement exists in which all NN pairs are anti-parallel. This state is the Neel antiferromagnet. It can occur, for example, on a square lattice [](#sqrtri)(a), and a simple cubic lattice.

```{figure} ./figures/sqr_tri.pdf
:label: sqrtri
:height: 4cm

**(a)** The square lattice is bipartite as we can divide it into two sub-lattices, say blue and green, where neighbours of blue are only green (and vice versa).
**(b)** In the triangular lattice such division is not possible.
```

A contrast is provided by the triangular lattice [](#sqrtri)(b), where the nearest neighbours of a given site are also themselves nearest neighbours.
This prevents division of the lattice into two sub-lattices, the lattice is _non-bipartite_. Additional examples are the face centered cubic (FCC) lattice and pyrochlore lattice. On such a lattice, it is  geometrically impossible to satisfy all the pairwise interactions, i.e., to have a Neel state. This situation where not all pairwise interactions can be satisfied, due to lattice geometry, is called geometric frustration.

If not the "saturated" state, what kind of low energy magnetic configurations are available in a geometrically frustrated system? While this is a difficult question for an infinite lattice, let us look at the toy problem of three Ising spins with $J>0$, [](#3spin). There are six possible configurations with the lowest energy $E=-J$, shown in the figure, and in each of them one pair has parallel spins. With all bonds satisfied the lowest energy would have been $E=-3J$, instead of $-J$. Besides, the three site system has 6 fold degeneracy.
The degeneracy of the ground state grows with system size. The classic solution of the Ising model on a triangular lattice, by Wannier @ch1-wann-tr-ising in 1950, clarified the following


1. The ground state energy of the antiferromagnetic triangular lattice Ising model is one third of the ferromagnetic case.
2. There is no singularity in the temperature derivative of the  energy, i.e., specific heat, hence there is no 'Curie point'.
3. There is no long range order, the system is disordered at all temperatures.
4. The entropy at $T=0$ is _finite_ ($\frac{S(0)}{R} = \frac 2\pi \int_{0}^{\pi/3}\ln(2\cos\omega)d\omega=0.3383$).

```{figure} ./figures/3spin_ising.pdf
:width: 14.0cm
:label: 3spin

Possible anti-parallel arrangements in a three spin system. The sites are denoted by green circles, and spins by arrows. Each configuration has two satisfied bonds (gray line) and one unsatisfied bond (thick red lines).
```

Three years later, Kano _et al_ @ch1-kano-kagome-ising, showed similar results for Ising spins on a Kagome lattice. In Fig.\ref{ising-e} the total energy as function of temperature, calculated by Wannier is shown for the triangular lattice (left), while the right panel shows the Kagome result. 
For the ferromagnetic case, there is sharp decrease in the total energy, near a `Curie point' $T_c$ where the derivative, i.e., the specific heat has a singularity. For the antiferromagnetic case, however, the energy varies slowly, so the specific heat has a broad maximum instead of any singularity.

```{figure}
:label: ising-e
:align: center
:width: 40%
(ising-e-u)=
![](./figures/ising-en-wann.png)
(ising-e-d)=
![](./figures/ising-en-kano.png)

Temperature dependence of total energy for Ising systems.
Left: Triangular lattice, from Wannier @ch1-wann-tr-ising.
The lower(upper) curve is for ferromagnetic (antiferromagnetic)
case. Right: Kagome lattice from Kano _et al_ @ch1-kano-kagome-ising.
The solid set of lower(upper) curve is for ferromagnetic (antiferromagnetic) case, while the dotted curves are corresponding triangular lattice results.
```




The phase diagram of the Ising model with nearest neighbour ($J_1$) and next neighbour ($J_2$) couplings, on the centered square lattice (@phd-ising-cent-a, @phd-ising-cent-b, @phd-ising-cent-c) and the Kagome lattice @phd-ising-kagome-a, @phd-ising-kagome-b, are shown in @phd-ising.
The centered square lattice shows non-monotonic phase boundary, where there is a 'reentrance' of AF phase between ferromangetic and paramagnetic phase. In Kagome lattice, the phase boundary is between ferromagnet and a _partially disordered_ phase, in which central spins (blue dots) are free, with bigger reentrance window. The paramagnetic phase in the Kagome lattice also has two different kind of spatial fluctuations [@parisi-sg] probed via a spin glass order parameter proposed in [@parisi-od-sg], where one calculates overlap function 

$$q_{\alpha,\beta}=\sum_{1}^N \langle \sigma_i\rangle_{\alpha}\langle \sigma_i\rangle_{\beta}/N$$

and probability distribution for $q$,

$$P(q)=\sum_{\alpha,\beta}P_{\alpha}P_{\beta}\delta(q-q_{\alpha,\beta})$$


```{figure} ./figures/tetrahedra.pdf
:width: 60%
:label: ch1-frust
:align: center

The tetrahedral unit, building block of the FCC and pyrochlore lattices.
```

The boundary of these two disordered phases is shown by the dotted line. This line is referred to as 'disorder line'. Reentrance, multiple thermal transition, and the presence of 'disorder line' has been seen in other models too. They are believed to be generic features of 
frustrated systems in two and three dimensions. In three dimensions for the pyrochlore or the face centered cubic (FCC) lattices the neighbouring spins live on a tetrahedral motif (@ch1-frust) involving four triangular faces.


```{figure}
:label: phd-ising
:width: 60%
(phd-ising-p1)=
![](./figures/phd-sqr-cent-is.png)
(phd-ising-l1)=
![](./figures/cent_sqr_latt.pdf)
(phd-ising-p2)=
![](./figures/phd-kagome-is.png)
(phd-ising-l2)=
![](./figures/kagome-latt.pdf)

Temperature versus $\alpha~(=J_2/J_1)$ phase diagram for the antiferromagnetic Ising model on the centered square lattice (@phd-ising-cent-a, @phd-ising-cent-b, @phd-ising-cent-c) (@phd-ising-p1) and the Kagome lattice (@phd-ising-kagome-a, @phd-ising-kagome-b) (@phd-ising-p2). F, AF, P and X are respectively ferromagnet, antiferromagnet, paramagnet and partially ordered. Taken from Diep, _et al_ @ch1-fs-rev. The structure of the lattice
are shown in @phd-ising-l1, and @phd-ising-l2.
```


In case of classical Heisenberg spins (unit vectors) with AF coupling on a frustrated structure the total energy may be minimised by non-collinear or non-coplanar spin arrangements. While the Neel state cannot occur, the angular variables can allow other forms of long range order to occur. For example, on the triangular lattice one finds the well known 120$^0$ arrangement (@120-deg), and on the FCC lattice (where the ground state is actually degenerate) a 'C-type' phase is selected by thermal fluctuations. However, in many lattices like Kagome, checkerboard, and pyrochlore (@heis-pyro1, @heis-pyro2), the geometric frustration is more severe, and it prevents any long range order of the AF coupled NN Heisenberg model.

In these cases, when the ground state fails to sustain long range order, it may have disordered spin arrangements, with short range AF correlations, _e.g_, spin glasses or spin liquids. In a spin glass, below a certain temperature referred as 'glass transition temperature' or 'freezing temperature', $T_g$, the relaxation time of the spins diverges, and the spins are locked in a static random orientation. In the presence of quantum fluctuations these random orientations are no longer static, and result in spin liquid.
In case of pyrochlores even the classical spins have $T_g\to 0$, an unusual state referred as 'classical spin liquid' (@heis-pyro1, @heis-pyro2).
These situations, both in their classical and quantum versions, have been intensely studied (@ch1-fs-rev, @heis-pyro1, @heis-pyro2, @heis-kagome1, @heis-kagome2).


```{figure} ./figures/tri_120deg.pdf
:width: 7.0cm
:label: 120-deg

The non-collinear 120$^0$ phase.
```

While the triangular lattice with classical Heisenberg spins supports an ordered ground state, (@120-deg), the Kagome lattice and the pyrochlore lattice, for example, do not. In these cases the Hamiltonian can be written as a sum of squares of the total spin, ${\bf S}_{tot}$, of individual units (tetrahedron in pyrochlore, and triangles in Kagome), which share only one vertex. The ground state is obtained by minimizing ${\bf S}_{tot}$ for every unit. This fixes relative angles within the unit but not the angles between neighbouring units, leading to a large ground state degeneracy due to this local freedom. In the Kagome lattice thermal fluctuations select a coplanar configuration (@heis-kagome1, @heis-kagome2).

What about quantum effects? For a pair of _quantum_ spins, with AF Heisenberg coupling, the ground state is anyway not a 'up-down' configuration but a singlet, _i.e_, a specific linear combination of the 'up-down' and 'down-up' states. Consider three quantum spins on a triangle with AF Heisenberg coupling. The ground state is four fold degenerate, with energy $-\frac 32 J$, instead of six fold degenerate as in the classical Ising case with energy $-J$. These states are also linear combinations of 'up-down-up' states like $\frac{1}{\sqrt{2}}(|+-+\rangle - |-++\rangle)$, $\frac{1}{\sqrt{2}}(|+--\rangle - |-+-\rangle)$ etc. In the context of a lattice, quantum fluctuations of this kind allow the system to partly overcome the loss in energy due to classical frustration.

The quantum $S$=$\frac 12$ nearest neighbour Heisenberg antiferromagnet orders (at $T=0$) on both the square and triangular lattice (@quant-heis-kagome1), though the order parameter is reduced by 40\% and 50\% respectively, compared to the classical result. The Kagome lattice is more frustrated than the triangular lattice (@quant-heis-kagome1, @quant-heis-kagome2, @quant-heis-kagome3, @quant-heis-kagome4, @quant-heis-kagome5).

Unusual ground states may also arise. The simplest object is a valence bond crystal (VBC), consisting of product of pairwise singlets of neighbouring spins (shown as cartoon in @vb:

$$
|(a,b)\rangle = \frac{1}{\sqrt{2}}
\left( |a+\rangle|b-\rangle - |a-\rangle|b+\rangle \right)
$$

In a valence bond two spins are maximally entangled. In the VBC, the state consists of static localized valence bonds, in which each spin is entangled with only one other. Several materials exhibit a VBC state (@vbc1, @vbc2, @vbc3), and are interesting as they provide an experimental way of studying Bose-Einstein condensation of magnons (which are triplet excitations of the
singlet valence bonds) in the solid state. When these valence bonds are allowed to undergo quantum fluctuations, the ground state is a superposition of different pairings of spins into valence bonds (@vb(c)). If the distribution of these partitionings is broad, then there is no preference for any specific valence bond and the state can be regarded as a valence-bond 'liquid' rather than a crystal. This is generally called a resonating valence-bond (RVB) state (@anderson-rvb). 

```{figure} ./figures/vb-tri.png
:width: 10.0cm
:label: vb

Cartoon of a valence bond crystal on the triangular lattice. (a) A regular arrangement of singlet bonds where blue ellipses denote the singlets.  An RVB state is a superposition of many configurations of bond, which could be among (b) near neighbours, or (c) long distance apart. (From Balents \cite{frust-rev2})
```

The quantum Heisenberg antiferromagnet on checkerboard lattice shows long range plaquette order (@quant-heis-check3, @quant-heis-check2, @quant-heis-check1) at isotropic coupling while the Kagome antiferromagnetic is a spin liquid (@quant-heis-kagome1, @quant-heis-kagome2, @quant-heis-kagome3, @quant-heis-kagome4, @quant-heis-kagome5).

## Electronic correlation

Electrons in a solid interact with each other and with the lattice vibrations. In case of narrow band materials, where a tight binding approximation is appropriate, short range repulsion between electrons may have important effects on electronic properties, producing magnetic moments and metal-insulator transition.

Early understanding and classification of materials in terms of their electrical character was based on band theory, where a completely filled or empty band results in insulating behaviour, while partially filled bands lead to metallic behaviour. However, it was found that several compound (e.g., NiO) do not respect this classification (@NiO-old). Some materials, which
are nominally at 'half-filling'  behave as insulators. Peierls (@peierls) suggested that an insulating state could arise due to lattice period doubling which can arise from electron-phonon coupling induced dimerization. This could open a gap at the Fermi level.

In 1949 it was argued by Mott (@mott-old) that strong electron-electron interaction could prevent electron delocalisation, and lead to an insulating state, if the bandwidth fell below a critical value. This was the scenario for a Mott transition, made concrete later in terms of a minimal lattice model by Hubbard, _etc_.

The Hubbard model (@hubb-orig) (also independently conceived by Gutzwiller (@gutz-hubb) and Kanamori (@kana-hubb)) describes  electron delocalisation in the presence of local repulsion. Originally introduced to address itinerant ferromagnetism (@hubb-orig) in transition metals, its usefulness now extends to describing metal-insulator transitions, antiferromagnetic order, and possibly $d$-wave superconductivity. Hubbard's several papers (@hubb-orig2, @hubb-orig3, @hubb-orig4, @hubb-orig5, @hubb-orig6) worked out various limits of the model, and an approximate description of the Mott transition.

```{figure} ./figures/hTc-phd.png
:width: 8.0cm
:height: 6.0cm
:label: hTc-phd

Phase diagram of the electron and hole doped superconductors, showing superconducting (SC), antiferromagnetic (AF), pseudogap, and normal metal regions. $x=0$ is the half filled Mott insulating phase. (Damascelli (@hTc-rev2))
```

Although continuously studied since its introduction, the Hubbard model and the Mott insulator gained prominence with the discovery of high temperature superconductivity in the doped cuprate La$_{2-x}$Sr$_x$CuO$_4$ (@hTc-rev-a, @hTc-rev-b, @hTc-rev2). This thrust the Mott transition and the doped Mott insulator center-stage. 

It quickly became apparent that a large family of transition metal oxides, including the 'colossal' magnetoresistance manganites (A$_x$A$'_{1-x}$MnO3) (@manganite1, @manganite2), the high thermopower cobaltates (Na$_x$CoO$_2$) (@cobaltate), _etc_, owed their exotic properties to electron correlation (@more-diff, @peter-fulde1, @peter-fulde2, @fazekas).

The development of powerful tools like dynamical mean field theory (DMFT) and its combination with _ab initio_ methods has clarified many aspects of correlation physics over the last two decades (@dmft-rev).

Important characteristics  of these materials include:
(i) the existence of several competing states, a typical example is the high $T_c$ phase diagram in (@hTc-phd), (ii) strong sensitivity to perturbations like doping change, applied fields, disorder, and temperature, and (iii) the occurence of spontaneous nanoscale inhomogeneity.

## Itinerancy and frustration

Correlation physics involves metallic systems with _itinerant_ electrons, while traditional frustrated systems are insulating magnets with _localized_ electrons. There are broadly two situations where they intersect:

1. One may have a 'two species' system, of electrons and local moments, where the local moments live on a frustrated structure and are Kondo (or Hund's) coupled to itinerant electrons.
2. We could have a Mott insulator in a frustrated structure and the consider its metallization, due to increasing bandwidth.

The first situation arises in Kondo lattice like, or 'double exchange', models, while the second is described by the Hubbard model. In both cases the ideal frustrated situation arises in the absence of itinerant electrons. The interest is in clarifying how the _presence_ of electrons in the Kondo lattice, or the approach to the insulator-metal transition in Mott-Hubbard systems modifies the physics. The 'two species' description is appropriate for the pyrochlores A$_2$B$_2$O$_7$ (iridates, _etc_) and double perovskites A$_2$BB$'$O$_6$, while the Hubbard model is relevant for materials like the cluster compound GaTa$_4$Se$_8$ and A$_3$C$_{60}$. We review these quickly in the following sections.


## Double perovskites

### General introduction

The double perovskites (DP) constitute a large family of materials with the molecular formula A$_2$BB$'$O$_6$, where A is a large electro-positive element, B and B$'$ are typically transition metals and O stands for Oxygen. They can be thought of as two units of perovskites, _i.e._, ABO$_3\cdot$AB$'$O$_3$. In most cases, they crystallize in alternating BO$_6$ and B$'$O$_6$ octahedra arranged in the rock-salt manner, as shown in @dp-cryst. The physical properties of double perovskites
depend on

a. The chemical combination  B and B$'$, and

b. The ionic radius and valence of A.


```{figure}
:align: center
:label: dp-cryst
:width: 50%

(dp-cryst-a)=
![](./figures/3ddp/3ddp_a2b1b2o6.pdf)
(dp-cryst-b)=
![](./figures/3ddp/3ddp_b1b2.pdf)

Left: The ordered double perovskite A$_2$BB$'$O$_6$ crystal structure, which consists of alternating pattern of BO$_6$, and B$'$O$_6$ octahedra, in rock-salt manner. Right: In the rock-salt B-B$'$ arrangement, each sub-lattice is FCC.
```

They exhibit a number of magnetic and electronic states, for example high $T_c$ ferromagnetic half-metal in Sr$_2$FeMoO$_6$ (@sfmo-tomioka), high $T_c$ ferromagnetic insulator in Sr$_2$CrOsO$_6$ (@krockenberger:020404), and frustrated antiferromagnetic insulators in La$_2$LiRuO$_6$ (@dp-LiRuYRu). There are also exotic magnetic states like spin glass (Ba$_2$YReO$_6$ (@dp-LiReYRe)) and valence bond glass Ba$_2$YMoO$_6$ (@dp-YMo).


### Experimental results

Although studied for decades (@Anderson1993197, @dp-rev-a, @dp-rev-b) it was the discovery of high $T_c$ ferromagnetism and half-metallicity in Sr$_2$FeMoO$_6$ (@dp-tokura) (SFMO) that led to renewed interest in the double perovskites. They display a wide variety of properties.


**a**. SFMO is a high T$_c$ half metallic ferromagnet with moderate low field
  magnetoresistance. Could be useful for spintronic and switching applications.

**b**. La$_2$NiMnO$_6$ (@rogado:2005, @umesh08), is a ferromagnetic insulator with
  T$_c=270K$, and shows large magneto-dielectric response over a window $\sim 100-300$K (@umesh12).

**c**. Sr$_2$CrOsO$_6$ (@krockenberger:020404) is a ferromagnetic insulator with $T_c=725$K, with one of the highest transition temperature reported.

% Table \ref{tab:list-dp} summarizes the transition
% temperatures, magnetism, and structure of double perovskites.
% ---------------------------------------------

```{table}
:align: center
:label: tab:list-dp

|Perovskite      | Crystal structure   | Magnetism   | $T_c$,$T_N$       | Transport  |
|---             |---                  |---          |---                |---         |
|Sr$_2$FeMoO$_6$ | Tetragonal          |  FM         |  420K             |  Half metal|
|Ba$_2$FeMoO$_6$ | Cubic               |  FM         |  345K             |  Half metal|
|Sr$_2$FeReO$_6$ | Cubic               |  FM         |  400K             |  Half metal|
|Sr$_2$CrReO$_6$ | Cubic               |  FM         |  635K             |  Half-metal|
|Sr$_2$CrOsO$_6$ | --                  |  FM         |  725K             |  Insulator |
|Ca$_2$CrReO$_6$ | Monoclinic          |  FM         |  360K             |  Insulator |
|Ca$_2$FeReO$_6$ | Monoclinic          |  FM         |  520K             |  Insulator |
|La$_2$NiMnO$_6$ | Monoclinic          |  FM         |  280K             |  Insulator |
|Sr$_2$FeWO$_6$  | --                  |  AF         |  40K              |  Insulator |
|Sr$_2$FeCoO$_6$ | Tetragonal          |  SG         |  75K              |  Insulator |
|Ba$_2$YMoO$_6$  | --                  |  VBG        |  0K               |  Insulator |

List of double perovskite materials
```

The magnetism in the DP's arises from a combination of $(i)$ Hund's coupling on the B, B$'$ ions and $(ii)$ electron delocalisation. While there are important DP's where both B and B$'$ are magnetic ions e.g., La$_2$NiMnO$_6$, we will focus on materials where only one ion, say 'B', is magnetic. In this category, there are insulating DP's

(@dp-CaRe, @dp-LiRuYRu, @dp-LiReYRe, @dp-YMo, @dp-InRe), which are mostly in the category of Mott insulators, and metallic DPs, for example Sr$_2$FeMoO$_6$ (SFMO).

Let us focus on metallic systems, where the effect of magnetic frustration is more interesting and much less explored. A good starting point is the SFMO, where the B atom (Fe) is magnetic while B$'$ (Mo) is non-magnetic. The ferromagnetism, and its applications in SFMO is well explored (@dp-alonso, @dp-brey, @PhysRevB.64.024424, @PhysRevB.67.125119, @vn-pm-fm-asd), but much less is known about the antiferromagnetism. Recent theoretical studies predicted that upon electron doping, SFMO should show a transition to a metallic antiferromagnetic state (@sanyal:054411, @sanyal:224412). The synthesis of lanthanum doped (La$_x$Sr$_{2-x}$FeMoO$_6$) compounds have revealed signatures of antiferromagnetism at high doping (@sugata-afmm).


```{figure} ./figures/3ddp/3ddp_elevels.pdf
:width: 80%
:label: dp-lev

The relevant electronic levels of Sr$_2$FeMoO$_6$.
```

The electronic structure of SFMO is shown in (@dp-lev). The octahedral oxygen coordination splits the five $d$-orbitals into a threefold degenerate lower manifold $t_{2g}$ and the twofold degenerate higher energy $e_g$ levels. The large Hund's splitting in Fe leads to high spin configurations, while for Mo, due to negligible Hund's splitting the level remain almost spin degenerate. SFMO exists in the mixed valent state involving (a) Fe$^{3+}$-Mo$^{5+}$ in which Fe has 5 electrons filled in the lower, say up spin, orbitals and Mo has 1 electron in the lowest $t_{2g}$ level, and (b) Fe$^{2+}$-Mo$^{6+}$, in which Fe has 5 electrons in the lower up spin levels, and one electron on the next higher 'down' $t_{2g}$ level, and Mo levels are empty. 

Based on the electronic structure established by Sarma _et al_ (@sfmo), the lower $t_{2g}$ and $e_g$ band of Fe lie well below the Fermi level and contribute localized $S=\frac 52$ spin at each Fe site, while the the upper $t_{2g}$ of Fe hybridize with the corresponding $t_{2g}$ of Mo. The electron hopping amplitude $t$ between the Fe,
and Mo $t_{2g}$ level, and the level difference $\Delta$ are the crucial ingredients that decide the band structure
of the system. The next section discusses  the origin of magnetic order.

### Theoretical background

There have been several attempts at a theoretical understanding of the magnetism in these materials.
These consist of $(i)$ _ab initio_ electronic structure calculations,  and $(ii)$ model Hamiltonian
based approaches.

The _ab initio_ calculations provide material specific information about the electronic structure (@PhysRevLett.85.2549), relevant energy scales and couplings like the hopping $t$, Hunds splitting and level difference $\Delta$ (@sanyal:224412), and allow a rough mean field estimate of the $T_c$ (@mandal:134431). Unfortunately,
these calculations are rather complicated for non-collinear magnetic phases that are likely in a frustrated magnetic lattice, which is the case for SFMO, where the localized moments lie on the FCC `B' site sub-lattice. In such situations model Hamiltonian studies can provide some insight on possible ordered states.

The band theory for DPs like SFMO is described as sum of three two-dimensional (2D) tight binding models, involving $xy$ $yz$ and $zx$ planes, respectively, due to three $t_{2g}$ bands. On the $B$ sites the  electrons are coupled to the localized spin. Since the three bands do not hybridize with themselves, and the hopping is planar for each band, the tight binding model has interesting two dimensionality. With this as the starting point and DMFT as the tool the
$T_c$ and window of stability for ferromagnetism was estimated by Millis _et al_ (@PhysRevB.64.024424, @PhysRevB.67.125119). and Brey _et al_ (@dp-brey). Another approach was variational mean field approach by Alonso _et al_ (@dp-alonso) on a two dimensional single band model, and a finite temperature phase diagram was constructed
between the ferromagnetic and the antiferromagnetic (AF) phase, highlighting the phase separation. However the nature of the AF phase was not mentioned.


```{figure}
:label: n-tc-millis
:scale: 50%

(n-tc-millis-a)=
![](./figures/n-tc-millis.png)
(n-tc-millis)=
![](./figures/brey-tc.jpg)

Variation of magnetic T$_c$ with band filling $n$. Left:(Millis (@PhysRevB.64.024424)) in the
$J\rightarrow \rho$ limit, for different values of $J-\Delta$ and $W_{AA}/W_{AB}=0.6$, $W_{BB}=0$.
Right: (Brey \cite{dp-brey}) for $J-\Delta=0.3eV$, $t_{FeMo}=0.3eV$, and $t_{MoMo}=0.15$.
```

Each of these efforts establish the stability window of ferromagnetic phase, beyond which
AF phase was a possibility. The occurrence of non-ferromagnetic phases in spin-fermion
problems has been known, and work based on the classical Kondo lattice 
(@PhysRevB.51.3027, @PhysRevB.62.13816, @PhysRevB.64.054408, @kp-pm-klm)
had revealed that variation in carrier density can lead to a wide variety of magnetically ordered 
phases. 

```{figure} ./figures/3ddp/3ddp_vlabel.pdf
:width: 80%
:label: dos-schem

Schematic of the density of states in (a). the ferromagnetic, and (b). the antiferromagnetic ground states.
```

Motivated by this a one band `double perovskite' model had been studied in two dimensions (@sanyal:054411).

\begin{eqnarray}
  \label{dp2d}
  H = \epsilon_{B}\sum_{i \in B} f^{\dagger}_{i \sigma}f_{i \sigma} 
  + \epsilon_{B'}\sum_{i \in B'} m^{\dagger}_{i \sigma}m_{i \sigma}
  -t\sum_{\langle ij\rangle} f^{\dagger}_{i \sigma} m_{j \sigma} 
  + J\sum_{i \in B} {\bf S}_{i }\cdot 
  f^{\dagger}_{i \alpha} \vec{\sigma}_{\alpha \beta}f_{i \beta}\quad
\end{eqnarray}


The $f^{\dagger}$ and $m^{\dagger}$ denote respectively the creation operators on the magnetic B site (say Fe) and the non-magnetic B$'$ sites (say Mo) with the 'on-site' energies $\epsilon_{B}$ and $\epsilon_{B'}$. $t$ denotes the nearest neighbour hopping between the B-B$'$ sites. The ${\bf S}_i$
are classical localized spins on the B site coupled to electronic spins through coupling $J\gg t$. Recalling the level scheme of SFMO in @dp-lev, the effective level difference between B and B sites will be $\Delta = \epsilon_{B}-J\frac{S}{2}-\epsilon_{B'}$. One assumes $J\rightarrow \infty$ limit, keeping $\Delta$ finite. The parameter space for the problem includes the level difference $\Delta/t$, electron density $n$, and and the temperature $T/t$. A schematic of the level scheme and the generic density of states (DOS) in the ferromagnetic and antiferromagnetic case is shown in @dos-schem.


In the two dimensional model Sanyal _et al_ (@sanyal:054411) confirmed the existence of antiferromagnetic (AF) metallic, albeit collinear, phases.
The magnetic phases are shown in @dp-2d-phases. _Ab initio_ calculations (@sanyal:224412) in the full 3D situation have since confirmed the possibility of _collinear_ antiferromagnetic metallic phases (@sanyal:224412).

In three dimensions, however, the magnetic lattice becomes FCC! The frustrated character raises the intriguing possibility of doping driven _non collinear_
antiferromagnetic phases. Part of this thesis will explore this issue in detail.


```{figure}
:label: dp-2d-phases

(dp-2d-phases-a)=
![](./figures/2ddp/phd_2d.pdf)
(dp-2d-phases-b)=
![](./figures/2ddp/2ddp_ferro.pdf)
(dp-2d-phases-c)=
![](./figures/2ddp/2ddp_atype.pdf)
(dp-2d-phases-c)=
![](./figures/2ddp/2ddp_gtype.pdf)

Left: The magnetic phase diagram of two dimensional model of ordered double perovskite, in electron density $n$ and level difference $\Delta$. Right: The snapshot of the magnetic phases, ferromagnet (F), A-type and G-type antiferromagnet.
```


## Frustrated Mott systems

The Mott metal-insulator transition (MIT), and the proximity to a Mott insulator in doped systems, are crucial issues in correlated electron systems (@mott-rev0, @mott-rev1, @mott-rev2, @mott-rev3). Correlated electronic systems involve strong short-range repulsion. At integer filling, the primary effect of correlation is the
emergence of an insulating state where band theory predicts a metal. The nature of this insulating state is also different from the band insulator and involves non trivial magnetic correlations.


### General introduction

Understanding the transition from a metal to the Mott insulator, and the effect of doping the Mott state, are classic problems in quantum many-body physics. A minimal description is provided by the single band Hubbard model.

```{figure} ./figures/misc/mit.jpg
:width: 60%
:label: mit-cartoon

Schematic of the Mott metal insulator transition, showing the filling controlled (FC) transition and the bandwidth controlled (BC) transition. We will focus on the BC scenario in this chapter.
```

```{math}
:label: eq-Hubbard
H = \underbrace{\sum_{ij,\sigma}\left[t_{ij}c^{\dagger}_{i\sigma}c_{j\sigma} + \textrm{h.c.}\right]}_{H_{TB}} + \underbrace{U\sum_{i}n_{i\uparrow}n_{i\downarrow}}_{H_{U}}
```

The first term (say $H_{TB}$) denotes  the kinetic energy involving the hopping amplitudes $t_{ij}$, usually restricted to nearest neighbours. 
A given lattice and choices of $t_{ij}$ defines the density of states and bandwidth of the non-interacting systems. The second term,  $H_{U}$, in equation (@eq-Hubbard) represents the interaction between electrons on the same site. Whether the model has a metallic or insulating ground state depends on the relative strength of interaction $U/t $ and the electron density. A metal-insulator transition (MIT) can be caused, see @mit-cartoon, either by (a) filling control: varying the electron density towards $n=1$ in a large $U/t $ system, or (b) bandwidth control: increasing $U/t$ staying at $n=1$. In the present thesis we will explore only the bandwidth controlled transition.

While it is large $U/t$ that is ultimately responsible for the Mott phase, the detailed behaviour of the system depends crucially on the symmetry of the underlying lattice, and the hopping parameters $t_{ij}$. This happens because weak coupling magnetic instabilities depend on nesting features in the Fermi surface, and the
magnetism in the Mott phase depends on the lattice geometry. We set down simple features of a few tight binding systems to address the weak coupling physics.

1. Square lattice with nearest neighbour hopping ($t$)
2. Square lattice with nearest ($t$) and next nearest hopping ($t'$)
3. Triangular lattice, with anisotropic hoppings ($t,t'$)


```{figure}
:label: 2d-band
:align: center
(2d-band-a)=
![](./figures/misc/dos_tb.pdf)
(2d-band-b)=
![](./figures/misc/hoppings_2d.pdf)


Schematics of the density of states (upper panel) and electron hoppings (lower panel) for:
(a) square lattice with nearest neighbour hopping $t$, (b) square lattice with next nearest neighbour hopping $t'$ too, and (c) triangular lattice with hoppings $t$, $t'$. The Fermi level at half filling is set to $\omega=0$.
```

% ------------------------------------
  % \begin{center}
  %   Noteworthy features of density of states\\
  %   \begin{tabular}{|l|lll|}
  %     \hline
  %     Lattice                      &  (a)  &  (b)  &  (c)  \\
  %     \hline
  %     Logarithmic singularity      &  Yes  &  Yes  &  Yes  \\
  %     Singularity at half filling  &  Yes  &  No   &  No   \\
  %     Particle hole symmetry       &  Yes  &  No   &  No   \\
  %     $N(\omega)=0$ within band    &  No   &  No   &  No   \\
  %     \hline
  %   \end{tabular}
  % \end{center}
% ------------------------------------
%
% careful
%
%

@2d-band shows the schematics of hopping amplitudes $t_{ij}$ and and corresponding density of states (DOS) $N(\omega)$ for the above three cases. Their dispersion relations and bandwidth are listed in table below. in @tab-ek0.
% results is discussed in the appendix~\ref{appdx:tb-sys}.

```{table}
:label: tab-ek0
:align: center

|Lattice                                            |  Hopping  |  Dispersion $\epsilon_{\bf k}$                       |  Bandwidth $W$   |
|---                                                |---        |---                                                   |---               |
|Square lattice with nearest neighbour hopping      |  $t$      |  $-2t(\cos{k_x}+\cos{k_y})$                          |  8$t$            |
|Square lattice with next nearest neighbour hopping |  $t,t'$   |  $-2t(\cos{k_x}+\cos{k_y}) -4t'(\cos{k_x}\cos{k_y})$ |  12$t$ ($t'=t$)  |
|Anisotropic triangular lattice                     |  $t,t'$   |  $-2t(\cos{k_x}+\cos{k_y}) -2t'\cos(k_x+k_y)$        |  9$t$ ($t'=t$)   |

Dispersion relations of typical 2D lattices.
```

Certain features of the DOS are noteworthy. All the systems (a)-(c) have a logarithmic singularity in DOS. Case (a) has particle-hole symmetry, absent in the
other two. The location of the singularity, in terms of band filling, also differs between the three cases. We will see in the chapter @chap-mott-tri, 
that large DOS near Fermi level results in stronger features in the Linhard susceptibility, which in turn triggers magnetic/charge instabilities in the  presence of interactions.

To highlight the basic energy balance involved in the Mott transition we consider the following. The ground state of this tight binding system is the Fermi sea

```{math}
:label: eq-FS

|FS\rangle = \prod_{\bf k}^{\epsilon_{\bf k}\le 0}c^{\dagger}_{\bf k\uparrow} c^{\dagger}_{\bf k\downarrow}|0\rangle
```

This by definition is uncorrelated, i.e., occupation of $\uparrow$-spin electron on a given site is independent of the occupation of $\downarrow$-spin electron on the same site. This means the $|FS\rangle$ has a lot of charge fluctuations and double occupancy. The expectation value of the interaction term $H_{U}$ in the Fermi sea can be calculated as

```{math}
:label: eq-fsU

E_U = \langle FS|H_{U} |FS\rangle = \langle FS|U\sum_{i} n_{i\uparrow}n_{i\downarrow}|FS\rangle = \frac{1}{4}NU
```

$N$ being the number of lattice sites. The tight binding energy is just the sum of eigenvalues in the occupied part of the band, upto half filling. Assuming just nearest hopping $t$, we have $\epsilon_{\bf k}=-t{\tilde\epsilon}_{\bf k}$, where ${\tilde\epsilon}_{\bf k}$ is just a number, we have

```{math}
:label: eq-fsTB

E_{TB} = \langle FS|H_{U} |FS\rangle = 2\sum_{\epsilon_{\bf k}\le 0}\epsilon_{\bf k} = -t\times \left(2\sum_{\tilde\epsilon_{\bf k}\le 0}{\tilde\epsilon}_{\bf k}\right) = -N\alpha t
```

where, $\alpha$ is a number of order 1, which depends on the lattice geometry. The total energy per site, in the uncorrelated ground state is thus

$$
\frac 1N \langle FS|H |FS\rangle = \frac 14 U - \alpha t
$$

Now consider the state $|LOC\rangle$ which represents a one electron localized at every site, as would be appropriate deep in the Mott phase.
The energy of this state is simply $\langle LOC|H|LOC\rangle=0$. If we consider only the two limiting cases, $|FS\rangle$ and  $|LOC\rangle$ 
the energies become equal at a $U/t\vert_{c} = 4\alpha$.

In reality, the metal suppresses double occupancy with increasing $U$, so it competes better with the localised state. This tends to push $U_c$ higher, as observed in
DMFT estimates. Intersite magnetic correlations, on the other hand, stabilise the insulator and tend to reduce $U_c$ below DMFT estimates. So, while the argument for a Mott state at large $U/t$ is quite general, the actual MIT and associated magnetic correlations are very lattice specific.


%\begin{figure}[h]
%  \centerline{\psfig{figure=mit_comp.pdf,width=7.0cm,angle=0}}
%  \caption
%  {\label{mit-comp}
%    Schematic picture of Mott transition.  }
% \end{figure}
%

On a bipartite lattice the Mott transition is well understood in terms of magnetism and transport  but the presence of triangular or tetrahedral  motifs in the lattice
brings in geometric frustration (@frust-rev1, @frust-rev2). This disfavours long range order, and promotes complex electronic states with non-collinear, or incommensurate magnetic character. Their nature, and impact on the MIT, remain an outstanding problem. Such effects have seen some exploration in two dimensions, but hardly any in three dimensions. Below we briefly discuss some key experiments and existing theory in both these cases.


(chap1-2dmott)=
### Two dimensional systems


#### Experiments

In two dimensions, a class of organic compounds provide a concrete testing ground for studying the effects of frustration on the metal-insulator
transition (@org-rev-kanoda, @org-rev-mack). These organics are quasi two dimensional (2D) materials, with molecular formula $\kappa-$(BEDT-TTF)$_2$X, where $\kappa$-(BEDT-TTF) (also known as $\kappa$-ET) is an organosulfer molecule (@bedt-mole), and 'X' is a halide like anion. The structural information is shown
in @struct-et where (a) shows that the crystal consists of alternating layers of the BEDT-TTF, and the same of halide X ions. In (b) we see the top view of the single layer consisting only of BEDT molecules, which are dimerized, so that the actual 'intra-dimer' distances are small compared to 'inter-dimer' distance. X being halide, each dimer has deficiency of electron, or a 'hole' carrier. If we imagine the dimer as a single 'site', then this structure lies on a triangular lattice (@struct-et(c)).

```{figure} ./figures/misc/bedt.pdf
:label: bedt-mole
:align: center
:width: 20%
:rotate: 90
Molecular structure of BEDT-TTF. 
```

```{figure} ./figures/misc/struct-et.jpg
:label: struct-et
:align: center

Molecular structure of BEDT-TTF. Right: The crystal structure of the $\kappa-$BEDT compounds: (a) in plane view, (b) top view are shown. Assuming each dimer as a 'site' they lie on (c) a triangular lattice with anisotropic hoppings $t$,$t'$.
```

From _ab initio_ calculations, the dimer site is known to be correlated, as the large lattice spacing, $\sim 11\AA$, leads to a low bandwidth, enhancing electron correlation effects. The inter-dimer hoppings are anisotropic in general, with one of the three nearest neighbour differing from other two (@org-struct-hopping).
If we ignore the weak inter-layer coupling the low energy physics can be described by the single band Hubbard model in two dimensions on the anisotropic
triangular lattice (@org-struct-hopping, @org-struct-hopping2).


In table @tab-bedt-abinit a material phase diagram is shown, constructed via _ab initio_ methods (@org-struct-hopping2) in which compounds are placed in $U/t - t'/t$ plane. The parameters are estimated with extended Huckel (EH) and density functional theory (DFT) calculations. A large number of these comounds are close to
Mott transition, i.e., can be metalized with moderate pressure. To give a few examples, materials like $\kappa-$Cl (@th-hubb-Lime) and $\kappa-$CN (@org-kanoda), which are Mott insulators, undergo an insulator-metal transition (IMT) on hydrostatic pressure of order 20 Mpa. $\kappa$-Cl$_{1-x}$Br$_x$ shows an IMT as $x$ increases above $\sim 0.75$ (@org-res).


``````{grid} 2
:label: tab-bedt-abinit
```{grid-item}
:width: 70%
![](./figures/misc/phd-abinit.jpg)

Open circle: Extended Huckel (EH) calculations (120K), Closed circle: EH calculations (290K), Triangle: DFT calculations (taken from Shimizu @org-struct-hopping2)

```

```{grid-item}
|    | X                           |
|--- |---                          |
|A   | Cu$_2$(CN)$_3$              |
|B   | Cu[N(CN)$_2$]Cl             |
|C   | Cu[N(CN)$_2$]Br             |
|D   | Cu(CN)[N(CN)$_2$]           |
|E   | Cu(NCS)$_2$                 |
|F   | Ag(CN)$_2$H$_2$O            |
|G   | I$_3$                       |
|H   | k-(ET)$_4$Hg$_{2.89}$Br$_8$ |
|I   | k-(ET)$_4$Hg$_{2.89}$Cl$_8$ |

```


``````

@org-phd shows the experimental 'pressure-temperature' phase diagram of the $\kappa$-Cl with pressure and
chemical doping, where the MIT boundary is estimated from conductivity measurements. The salient points about the experiments are:



```{table} 
:label: org-phd
:align: center

| ![](./figures/misc/phd-kanoda.jpg) | ![](./figures/misc/phd-clbr.jpg)|
|--- |--- |
| ![](./figures/misc/rho-cl-pres.jpg)| ![](./figures/misc/rho-clbr.jpg)|

Top: The experimental phase diagram with pressure, and doping.  Bottom: Corresponding transport measurement as function of
temperature. In the second figure, the data from top to bottom are for $x$=0.2,0.4,0.7,0.8,0.85,0.9 and, the absolute values
of resistivity are multiplied by $10,~10^2,~10^3,~10^4$ and $10^5$ respectively.
```


- The metallic state is _very incoherent_ above $T \sim 50$K, with $\rho \gtrsim 100~$m$\Omega$cm (@org-res).
- The optical conductivity (@org-opt1, @org-opt2) shows transfer of spectral weight from high frequency, $\sim U$, towards zero frequency and has non Drude character over a pressure window.
- The MIT boundary is non-monotonic, i.e, there is reentrance of insulating phase at higher temperature (@org-opt2, @org-kanoda). See @org-phd top row.
- NMR experiments suggests the presence of a pseudogap (PG) (@org-nmr1) in the single particle density of states near the MIT.
- The NMR also provides some insight into the magnetic correlations in the material (@org-nmr1, @org-nmr2, @org-nmr3, @org-nmr4). 

The information about the detailed magnetic state is limited. In @org-nmr, (a) shows the magnetic susceptibility at ambient pressure for $\kappa$-CN, 
and $\kappa$-Cl (b) $^1$H-NMR spectra of single crystals of the same. Fitting the susceptibilities of these two to Heisenberg model yields exchanges $J$=240K and 250K.
The splitting of the lineshapes of the NMR spectra with lowering temperature indicates the onset of magnetic ordering, which is seen at rather low temperature $T=27K$ in $\kappa$-Cl compared to
exchange $J$, however the exact nature of magnetic order is not known. On the other hand, for $\kappa$-CN no change is observed down to $T=32mK$ despite of rather large exchange $J$, suggesting
the suppression of long range order because of (greater) frustration.

```{figure} ./figures/misc/nmr-bedt.jpg
:width: 15.0cm
:height: 7.0cm
:label: org-nmr

(a) Temperature dependence of the spin susceptibility for $\kappa$-CN, and $\kappa$-Cl.
(b) $^1$H-NMR spectra for single crystals of $\kappa$-CN, and $\kappa$-Cl under magnetic field applied perpendicular to dimer layer. (Taken from @org-kanoda)
```

These unusual magnetic states would result in unique transport, optical, and spectral features. Our aim is to uncover the possible magnetic ground state on the frustrated structure and
examine the impact of the finite temperature magnetic fluctuations on electronic spectra and transport.


#### Theoretical background

The single band Hubbard model is the starting point for approaching  Mott physics. On the triangular lattice, specifically, there have been several studies
(@th-hubb-Imada, @th-hubb-Ino, @th-hubb-Kawa-a, @th-hubb-Kawa-b, @th-hubb-Becca, @th-hubb-Lime, @th-hubb-Scale, @th-hubb-Phillips, @th-hubb-Kotl1, @th-hubb-Ohashi,
@th-hubb-Liebsch, @th-hubb-Sato, @th-hubb-Senech, @th-hubb-Mila) to model organic physics. We quickly review these.


```{table}
:align: top
:label: tab-th-mott

| Method | VMC @th-hubb-Becca, @th-hubb-Becca2 | ED @th-hubb-org-ed-takashi, @th-hubb-org-sc-maz | PIRG @pirg-method | VCPT @th-hubb-Senech, @th-hubb-Senech2 |DMFT @th-hubb-Lime, @th-hubb-Scale, @th-hubb-Phillips | CDMFT @th-hubb-Kotl1, @th-hubb-Ohashi, @th-hubb-Liebsch, @th-hubb-Sato |
|---                  |---  |---  |---  |---  |---       |----     |
|$t'-U$ Ground state  | Yes | Yes | Yes | Yes | Not yet  | Not yet |
|Finite $T$           |  No | No  | No  | No  | Yes      | Yes     |
|Density of states    |  No | Yes | No  | No  | Yes      | Yes     |
|Transport/Optics     |  No | No  | No  | No  | Yes      | No*     |
|Spatial correlations | Yes | No  | No  | No  | No       | limited |

Comparison of available many body methods to capture the Mott transition in the 2D triangular lattice. The left most column lists the indicators that  we may wish to access to understand the system.
```
**Ground state methods**


_Variational Monte Carlo_ (VMC) minimises the energy by optimising the parameters in a variational wavefunction. 
The minimization of the energy is done via Monte Carlo sampling. This is a real space approach, limited however to small lattice sizes $N=10\times 10$. The reliability
of these calculations crucially depend on the quality of trial wave functions. Luca _et al_ (@th-hubb-Becca) employed the VMC scheme  optimizing two sets of wave functions
derived from (a) a mean field Hamiltonian with AF correlations, and (b) BCS Hamiltonian. They concluded that for $t'/t =0.85$ the MIT occurs at $U_c/t \sim7.5$, and the insulating phase is a spin-liquid.
Very recently (@th-hubb-Becca2) they have improved the variational set by taking spiral states. This results in qualitative change in the phase diagram, where at moderate insulating $U$ the spin liquid was replaced by spiral antiferromagnets.

_Exact diagonalization_ (ED) As the name suggest, involves numerical diagonalization of the many-body Hamiltonian, using Lanczos algorithm for large sparse
matrices. The only limitation is that only lattices with a few sites (of order 16) can be studied. Clay _et al_(@th-hubb-org-sc-maz) studied the Hubbard model at half filling, for all $t/t'$
values on a $4\times 4$ size, and established a phase diagram. They studied the nature of the states and concluded that the model does not exhibit superconducting state.  

_Path integral renormalization group_ (PIRG) method (Imada _et al_ @pirg-method) constructs an optimized ground state wave function $|\Phi\rangle$ as a linear combination $|\Phi\rangle = \sum_{l}c_l|\phi_l\rangle$ within the allowed dimension $L$, of the Hilbert space in a numerically chosen basis $\{|\phi_l\rangle\}$. The ground state is projected out after successive renormalization process in the path integral, in a manner in which both the coefficients $c_l$ and the basis $|\phi_l\rangle$ is optimized.

_Variational cluster perturbation theory_ (VCPT) divides the lattice into identical clusters of size $N$ (say) with the inter-cluster hoppings, and evaluates one particle Green's function within the cluster numerically with open boundary conditions. The inter-cluster hoppings are treated perturbatively to recover the full Green's function $G({\bf k},\omega)$. Depending on the size $N$, short range correlations can be accessed in the system.(Sahebsara _et al_ @th-hubb-Senech, @th-hubb-Senech2).

To have a feel on how some of these method compare when accessing the ground state, we show, in @phd-th-all the ground state phase diagram using four different methods. (a) VMC by Luca _et al_ (@th-hubb-Becca, @th-hubb-Becca2), (b) ED by Clay _et al_ (@th-hubb-org-sc-maz), and (c) VCPT by Sahebsara _et al_ (@th-hubb-Senech, @th-hubb-Senech2).

```{figure} ./figures/mott_tri/phd-all.pdf
:width: 12.0cm
:height: 4.9cm
:label: phd-th-all

Ground state phase diagram of the Hubbard model on the anisotropic triangular lattice. Notation for the phases is standard, except TRI: 120$^0$ ordered insulator, and dSC: $d$ wave superconductor.
```

**Access to finite temperature** has been usually with _dynamical mean field theory_(DMFT). It has been the method of choice (@th-hubb-Lime, @th-hubb-Scale, @th-hubb-Phillips), mapping the many body lattice problem to a many body _local_ problem, supplemented by a self-consistency condition (@th-dmft-Georges-Kot). Some spatial correlations can be included via cluster DMFT (@th-hubb-Kotl1, @th-hubb-Ohashi, @th-hubb-Liebsch, @th-hubb-Sato).
@cdmft shows phase diagram for anisotropic triangular lattice established by (a) Ohashi _et al_ (@th-hubb-Ohashi) for $t'=0.8t$ using 4 site cluster based C-DMFT, and by (b) Liebsch _et al_ (@th-hubb-Liebsch) using 3 site cluster. They use the double occupancy $D_{i}=\langle n_{i\uparrow}n_{i\downarrow}\rangle$ to characterize the Mott transition.

Though the method captures the reentrance in MIT, as the @cdmft shows, the understanding of its origin isn't present. Besides they present it in a limited window of $t'/t$.

We summarize below the results of the above methods, skipping the detailed discussion for later in chapter @chap-mott-tri. On triangular motif, the results in general depend on the degree
of frustration and the specific method, but broadly suggest the following:


```{figure}
:label: cdmft

![](./figures/misc/cdmft-kawa.jpg)
![](./figures/misc/cdmft-liebs.jpg)


Finite temperature phase diagrams established by C-DMFT. Top: $t'/t = 0.8$ Bottom: (a) $t'=0.8t$ and (b) $t'=t$
```


1. The ground state is a paramagnetic Fermi liquid at weak coupling, a `spin liquid' or para-insulator at intermediate coupling, and an antiferromagnetic insulator at large coupling (@th-hubb-Imada, @th-hubb-Ino, @th-hubb-Kawa-a, @th-hubb-Kawa-b, @th-hubb-Becca).
2. The qualitative features in optics (@org-opt1) and transport (@th-hubb-Lime) are recovered.
3. There could be a _reentrant insulator-metal-insulator transition_ with increasing temperature for a certain window of frustration (@th-hubb-Ohashi, @th-hubb-Liebsch).
4. A low temperature superconducting state could emerge (@th-hubb-org-sc1, @th-hubb-org-sc2, @th-hubb-org-sc3), although Clay _et al_ (@th-hubb-org-sc-maz) deny this possibility.


The following are the open issues
- Most of the real space techniques are for $T=0$, except DMFT which ignores spatial fluctuations.  CDMFT does capture short range correlations but has not been generalised to handle complex magnetic states (@th-hubb-Ohashi).
- There is very limited data on transport (@org-opt1, @th-hubb-Lime), obtained mainly via DMFT. These do not capture the effect of magnetic correlations close to the Mott transition.
- Similarly, there is no study of the angular anisotropy of the pseudogap and its connection to magnetic correlations close to Mott transition.

We use a real space approach that is complementary to DMFT, handles spatial fluctuations and inhomogeneity well at finite temperature, and can provide a comprehensive answer to these questions.

### Three dimensional systems

Three dimensional frustrated systems usually have tetrahedral connections. Examples are FCC and pyrochlore lattice (see @fcc-pyro-struct).
Below we review the experimental literature, and theoretical development of these three dimensional frustrated correlated systems.

```{figure}
:label: fcc-pyro-struct
![](./figures/fcc_lattice.pdf)
![](./figures/pyro_lattice.pdf)

Up/Left: FCC lattice, where green spheres denote the sites. The nearest neighbours form tetrahedral motif, which is
the geometric ingredient for frustration. Down/Right: pyrochlore lattice, seen as FCC lattice with a basis of four site
tetrahedra (denoted by black, red, green and blue spheres). The nearest neighbours are connected by blue lines within
the basis, and red lines among neighbouring basis.
```

#### Experiments

While there has been intense exploration of frustration effects in two dimensions, as we saw in the last section, there is no organized
body of work probing the interplay of geometric frustration and Mott physics in three dimensions. The systems with geometric frustration in 3D are realized on (a) the FCC lattice
and (b) the pyrochlore lattice. In @fcc-pyro-struct, the lattice structure with nearest neighbour connection is shown for (a) the FCC lattice, which consists of edge sharing tetrahedra,
and (b) the pyrochlore lattice, which consists of corner sharing tetrahedra.

There are, however, intriguing experiments on rather disparate systems whose common features do not seem to have been noticed, and no theoretical effort to
connect them. The FCC examples include

1. Cluster compounds (CC) of formula AM$_4$X$_8$ (@148-jacs, @148-Nb-flux, @148-res-elm, @148-opt-phu), where A is usually Ga or Ge, M is transition metal and X is S or Se. In these compounds the electronically active units are the 'cluster' M$_4$, which have one unpaired electron per cluster. 
2. Some alkali fullerides of the form A$_3$C$_{60}$ (@c60-phd, @c60-rev, @c60-nat, @c60-nmr), which have C$_{60}^{3-}$ ions on FCC lattice. Cs$_3$C$_{60}$ (@c60-nat) for example, is magnetic insulator at ambient pressure, and becomes superconducting under pressure. It exists in two crystalline forms, one in which the anion is FCC, the other in which its BCC. At ambient pressure, the frustrated FCC polymorph has much lower Neel temperature T$_N=2.2K$, compared to the BCC polymorph (T$_N=46K$).
3. The site 'B' ordered double insulating perovskites, e.g., Sr$_2$InReO$_6$ (@dp-InRe). Many of these do not show long range order but spin-glass (@dp-CaRe, @dp-LiRuYRu, @dp-LiReYRe), or valence bond glass (@dp-YMo) character instead.

The pyrochlore examples include the molybdates R$_2$Mo$_2$O$_7$ (@pyr-Mo-sf1, @pyr-Mo-sf2, @pyr-Mo), and iridates Eu$_2$Ir$_2$O$_7$ (@pyr-Ir-msl, @pyr-Ir-jpsj, @pyr-Ir-cdyn, @pyr-Ir).
Most of these materials are insulators close to a Mott transition. They  exhibit complex magnetic order, including a 'spin frozen' state, and have unusual Hall response (@pyr-Ir-anHall) indicative of non coplanar
order. They show have unusual temperature dependence in the resistivity - larger in metallic state at high temperature than the insulating state.


```{table}
:label: tab-fcc-exp

| Compound        | GaM$_4$Se$_8$      | A$_3$C$_{60}$          | A$_2$BB$'$O$_6$  | R$_2$M$_2$O$_7$ |
|---              |---                 |---                     |---               |---              |
|Structure        | FCC (@148-jacs)    | FCC, A15 (@c60-rev)    | FCC              | Pyrochlore      |
|Pressure studies | Hydrostatic    | Hydrostatic, doping (@c60-phd)| None | Hydrostatic(@pyr-Ir, @pyr-Mo)|
|Reference state  | Mott insulator | Mott insulator | Mott insulator or metal | Mott insulator or metal |
|Measurements     | Resistivity, optical conductivity, Susceptibility | NMR (@c60-nmr) | Susceptibility(@dp-InRe, @dp-CaRe,@dp-LiRuYRu, @dp-LiReYRe)| Resistivity (@pyr-Ir, @pyr-Mo), Hall effect (@pyr-Ir-anHall), Susceptibility (@pyr-Mo-sf2)|
|Magnetic state | Glassy (@148-jacs), Flux(@148-Nb-flux) | Supercond (FCC), AF (A15) | Spin glass (@dp-InRe, @dp-CaRe, @dp-LiRuYRu, @dp-LiReYRe), VBS(@dp-YMo) | Spin glass (@pyr-Mo, @pyr-Mo-sf1, @pyr-Mo-sf2)|

Summary of experimental results available on three dimensional frustrated compounds potentially close to a Mott transition.
```

Let us focus on the FCC cluster compounds which seem amenable to modelling within the single band Hubbard description.


#### AM$_4$X$_8$ compounds

The crystal structure of the AM$_4$X$_8$ compounds, is shown in @148-struct-a. The electronic correlation arise due to
the large distance between $M_4$ clusters, $d_c> 4\AA$, compared to the intra-cluster distances.
According to molecular orbital (MO) calculations, the $d$ orbitals hybridize to form MOs which consist of three 
different bonding states (a) a non degenerate level $a_1$ followed by (b) two fold $e$ and (c) three fold $t_2$ levels
(see @148-struct-b). For A=Ga, we have 7 electron per cluster for M=V,Nb,Ta and 11 electrons for M=Mo. In both cases, the
occupation of cluster levels corresponds to _one unpaired electron_ per cluster. This is at the heart of the single band Hubbard description.


```{figure}
:label: 148-struct
:align: center

(148-struct-a)=
![](./figures/misc/148-struct.jpg)
(148-struct-b)=
![](./figures/misc/148-elevel.jpg)

Left: Crystal structure of AM$_4$X$_8$ systems.
Right: Molecular orbital scheme for bonding of
M$_4$ clusters for seven electrons per cluster.
```

- Early measurements (@148-res-elm) on GaNb$_4$Se$_8$ and GaTa$_4$Se$_8$ revealed a pressure driven IMT at moderate pressure ($\sim 10GPa$).
- At ambient pressure the materials are insulating with gaps $\sim 0.14$eV and $0.1$eV, respectively.
- Increasing pressure ($\sim 10$GPa) leads to a phase with _large but finite resistivity at T=0_, and $d\rho/dT<0$. This persists over a pressure window beyond which they behave like conventional metals (see @fcc-exp-a).
- A very recent optical conductivity measurement on GaTa$_4$Se$_8$ (@fcc-exp-b) indicates that the pressure driven transition involves large transfer of low frequency weight and should be thought of as a Mott transition.
- Few magnetic measurements on GaNb$_4$Se$_8$(@148-jacs) suggest a large Curie-Weiss constant ($\theta_{CW}\sim -300$K), but difficult to detect, suppressed non-collinear 'flux' like order (@148-Nb-flux).


```{figure}
:label: fcc-exp

(fcc-exp-a)=
![](./figures/misc/rho-fcc.jpg)
(fcc-exp-b)=
![](./figures/misc/opt-fcc.jpg)

Resistivity (up/left) and the optical conductivity (down/right) in AM$_4$X$_8$ systems.
```

#### Theoretical background}

One can understand the pressure driven Mott transition in the cluster compound, in terms of single band Hubbard model
defined on the FCC lattice at half filling, where the M$_4$ clusters are mapped to a correlated site with Hubbard repulsion
$U$ and  nearest neighbour electron hopping $t$. Qn the FCC lattice, surprisingly, there is hardly any theoretical work, except very early attempts using conventional static mean field theory\cite{mf-fcc}. A very recent paper, Phuoc _et al_(@148-opt-phu), does present a DMFT based phase diagram, but there is no discussion about the nature of _spatial fluctuations_, which could play a crucial role in the frustrated system.

## Agenda of the thesis

We have briefly reviewed the experimental background and theoretical progress in two situations:

- **a.** double exchange driven magnetism in double perovskites, and

- **b.** pressure driven metallisation of frustrated Mott insulators.

In both cases, the nature of magnetism has been a puzzle due to the frustrated lattice geometry. Establishing the nature of magnetic correlations and possible long range order, driven by electron delocalisation, defines the first task in the problems above.

The nature of the magnetic background affects the electronic spectrum and transport, quantifying this defines the second task. In particular, the metal-insulator transition in the ground state, and a possible pseudogapped phase in the vicinity of the MIT, is one important issue. In addition, thermal fluctuations have a dramatic effect on the low frequency density of states, the angle resolved spectrum, the resistivity, and the optics. Establishing the behaviour of these indicators in our models, and comparing with available experimental data will be the major task.

There is a wealth of data in two dimensions from the organics, and some scattered data in three dimensional frustrated materials close to the Mott transition. We will use a Hubbard-Stratonovich decomposition to construct a 'lattice field theory' of electrons coupled to auxiliary moments and try to provide a qualitative overview and a detailed quantitative description of Mott physics in these systems, and compare in detail with available experimental data.
