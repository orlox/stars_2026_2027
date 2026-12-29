# Stellar evolution

Goals:

- Evolution towards the main sequence
- Helium stars
- Low mass star evolution
- High mass star evolution

## Evolution towards the main sequence

Let us start by recapping something we saw on our second class. Back then we discussed the evolution of a star in the central density versus central temperature diagram, developing various physical boundaries of relevance:

![Evolution in the central density-central temperature diagram](assets/2_eosI/log_T_rho.svg)

In particular, we used approximations to the derivatives in the equations of stellar structure to describe how stars evolve in this diagram. We want to verify now that those results hold when we consider results from homology. We start by considering the homology relationships for temperature and density:

$$T(x)\propto MR^{-1},\quad \rho(x)\propto MR^{3},$$

where $x$ is the relative mass coordinate $x\equiv m/M$. These conditions apply in particular to the central values,

$$T_\text{c}\propto MR^{-1},\quad \rho_\text{c}\propto MR^{-3},$$

and we can combine the two to describe the evolution of central temperature as a function of central density by eliminating the radius

$$R\propto \frac{M}{T_c}\rightarrow T_\text{c}\propto M^{2/3}\rho_\text{c}^{1/3},$$

which is exactly the same result from our second class.

Now, consider a ball of hydrogen rich material that is contracting homologously without a sufficiently high central temperature to ignite it. In the diagram above, a star of a given mass follows a line in terms of $\log T_\text{c}$ and $\log \rho_\text{c}$ that has a shallower slope than the boundary determining the onset of non-relativistic degeneracy. Higher mass stars evolve higher up in this diagram, such that if they hit this degeneracy threshold they would do so at a higher central temperature. This is the key element responsible for different evolutionary outcomes of stellar evolution, once a star becomes degenerate, temperature becomes decoupled from density and pressure, leading to cooling and preventing the ignition of additional nuclear matter. The most extreme example is the lowest possible mass that allows ignition of hydrogen, which is about $0.08M_\odot$ and sets the lower limit of what we call a star. Below this mass you can still have nuclear reactions in the form of deuterium burning (one of the steps of the PP chain), and the limit between objects that can do this and those that cannot determines the boundary between brown dwarfs and planets.

Early on in the class we also discussed how more massive stars have a higher relative contribution from radiation pressure in their interior. We quantify this using the ratio of gas to radiation pressure,

$$\frac{P_\text{gas}}{P_\text{rad}}\propto \frac{\rho T}{T^4}=\rho T^{-3},$$

and applying our homology relationships we find

$$\frac{P_\text{gas}}{P_\text{rad}}\propto M^{-2},$$

confirming that more massive stars can become dominated by radiation pressure. As one of the exercises of this session, you have to show that in this limit the mass luminosity relationship derived through homology becomes linear.

## Helium stars

Now we make a small detour to consider the particular case of pure helium stars. In practice, the intergalactic gas from which stars are formed is hydrogen rich, so we cannot form a hydrogen-free star out of it. But various stellar evolution processes, such as mass loss or binary interactions, can remove the hydrogen rich layers of a star and expose the helium core, making this discussion relevant and not purely academic.

If we include the mean molecular weight into the homology relationships, one finds that the evolution of central density versus central temperature follows:

$$T_\text{c}\propto \rho_\text{c}^{1/3}M^{2/3}\mu.$$

If we consider the difference between pure ionized hydrogen, and pure ionized helium, we have the mean molecular masses

$$\mu_\text{ion. H}=\frac{1}{2},\quad \mu_\text{ion. He}=\frac{4}{3},$$

and their ratio determines how much hotter a contracting helium star is at the same central density,

$$\frac{\mu_\text{ion. He}}{\mu_\text{ion. H}}=\frac{8}{3}\simeq 2.6,$$

so there is a significant difference in central temperature at a fixed density. This means that a helium star follows a higher up evolutionary track in the central density/central temperature diagram, reaching higher temperatures before hitting the degeneracy boundary (the degeneracy boundary itself also shifts rightwards as there are less electrons per unit mass). If we consider a realistic composition for a hydrogen rich star, similar to our sun ($X\sim 0.7$, $Y\sim 0.28$), the ratio between the molecular weights is instead $\sim 2.16$. As the temperature for helium ignition is about an order of magnitude larger than that of hydrogen ignition, this means that the minimum mass of a helium star to ignite central helium needs to be larger than the minimum mass of a star to ignite hydrogen (the boost in temperature describe above is not enough to avoid degeneracy). In practice this minimum mass comes at about $0.4M_\odot$.

We can also consider the evolution of contracting helium stars in the HR diagram. From the homology relationship for luminosity of the previous class we had that

$$L\propto \mu^4 M^3,$$

implying that a stripped helium star is $(2.16)^4\sim 20$ times brighter than a main sequence star of the same mass. A contracting helium star will then follow a higher luminosity track in the HR diagram, and go beyond the regular hydrogen-burning zero-age main sequence to higher effective temperatures. Once its central temperature is high enough to ignite helium, its contraction will be halted and it will be at what is called the helium zero-age main-sequence.

## Low-mass stellar evolution

If a star is massive enough, it can evolve through all stage of nuclear burning until forming an iron core which undergoes core-collapse once massive enough. Stars below this mass threshold are referred to as intermediate and low mass stars. There is another important transition that manifests much earlier in the evolution of the star, with stars below $\sim 1.5M_\odot$ undergoing core hydroen burning with a radiative core, while those above developing a convective core. This marks the transition between what we call low and intermediate-mass stars.

Once a star develops a composition discontinuity, describing their evolution analytically becomes much more complex, and one often relies instead on numerical simulations. The following is an example of that, showing simulations performed using the [MESA](https://docs.mesastar.org) stellar evolution code. The figure below ilustrates the evolution of a solar mass star using what is known as a Kippenhahn diagram (taken from [Hekker & Dalsgaard 2017](https://scixplorer.org/abs/2017A%26ARv..25....1H/abstract)):

![Kippenhahn Diagram of a $1M_\odot$ star up to the asymptotic giant branch (AGB)](assets/10_evolution/low_mass_kipp.png)

In this diagram, gray and red regions mark zones of hydrogen and helium burning respectively, while the hatched region indicates convection. Each vertical slice in this plot represents the full structure of the star at a given point in time, and the right panel zooms into the last phases of evolution that do not occupy much time. The phases labeled at top indicate the following:
- A: zero-age main sequence (ZAMS)
- B: Beginning of thick-shell burning at the terminal-age main sequence (TAMS)
- C: Thick-shell burning reaches it outermost point.
- D: Beginning of thin hydrogen shell burning and development of a deep convective envelote. As the shell burns it slowly grows the helium core, which becomes partially degenerate and is not massive enough to ignite helium yet.
- E,F: Subtle feature associated to the burning front reaching layers where convection reached earlier.
- G: Eventually the core grows enough such that it can ignite helium. This type of ignition in degenerate conditions is known as the helium flash, and it rapidly adjusts the structure of the star.
- H: End of core helium burning.

If we consider a $3M_\odot$ star instead, evolution looks as follows (also from [Hekker & Dalsgaard 2017](https://scixplorer.org/abs/2017A%26ARv..25....1H/abstract))

![Kippenhahn Diagram of a $3M_\odot$ star up to the asymptotic giant branch (AGB)](assets/10_evolution/int_mass_kipp.png)

We can see here that through the main sequence the star has a convective core and a radiative envelope instead. The star also transitions softly from core hydrogen burning to core helium burning, without undergoing the helium flash. There is an additional B' stage marked in here which is at the point where the central hydrogen mass fraction drops below $X=0.05$. Although not clear in this Kippenhahn diagram, this stage produces a clear feature in an HR diagram. The image below shows the evolution in the HR diagram for both the $1M_\odot$ and the $3M_\odot$ simulations

![HR diagram showing the evolution of a $1M_\odot$ and a $3M_\odot$ star](assets/10_evolution/HR_low.png)

One can see in here how steep the mass luminosity relationship is, with a factor of 3 increase in mass producing a factor of $\sim 100$ increase in luminosity at the main-sequence. This is much steeper than the $M^3$ dependence from our homology relationships, and it is caused by variations in opacity. In here we can see how stars after the main sequence evolve to become red giants, following mostly vertical tracks in the HR diagram on what is known as the Hayashi line (a feature you identified while studying clusters from Gaia data). One core-helium is ignited, the star contracts and undergoes helium burning on what is known as the horizontal branch (seee zoomin for the $3M_\odot$ simulation above). Once hydrogen is depleted and the star begins to burn buth hydrogen and helium in a shell, the star expands and ascends the Hayashi line again, becoming what is known as an asymptotic giant branch (AGB) star, with a degenerate carbon-oxygen core.

The final fate of these stars is not shown in this diagram. The increase in luminosity during the AGB is accompanied with an increase in mass loss that can strip the outer layers of the star and expose the degenerate carbon-oxygen core. As this happens, the effective temperature of the star increases significantly, until it settles into the cooling track where the degenerate star slowly loses its remaining thermal energy while dropping in luminosity. This is shown in the following HR diagram from [Choi et al. (2016)](https://scixplorer.org/abs/2016ApJ...823..102C/abstract), which also shows evolution of stars of different masses.

![HR diagram showing the evolution of a $1M_\odot$ and a $3M_\odot$ star](assets/10_evolution/mist_HR.png)

Note that these tracks also show evolution prior to the main-sequence. Evolution of the stars at the lowest masses is truncated by the length in time of the simulations; the Universe is not old enough for those to have reached the end of their main-sequence evolution.

## Massive star evolution

As we move upwards in mass, we have stars that can go through all burning stages without experiencing the formation of a degenerate core. Moreover, as stars become very luminous, they start to experience strong winds even during their main sequence. This can be understood in terms of the Eddington limit, which was discussed as part of an exercise on class 4. In particular, the Eddington luminosity determines the point at which the outwards force produced by radiation would overcome gravity,

$$L_\text{Edd}=\frac{4\pi GM c}{\kappa}.$$

The ratio $$\Gamma\equiv L/L_\text{Edd}$$ is known as the Eddington factor and, ignoring the opacity dependence, it is proportional to $L/M$. From homology we found that $L\propto M^3$, meaning that $\Gamma$ increases with stellar mass and can lead to important outflows. This can be seen in the HR diagram above, where even before reaching the red giant branch the most massive stars evolve to the left, and burn core helium as hot stripped stars. These objects are placed in the helium main-sequence discussed above.

As a final point, although understanding the final parts of evolution during towards core-collapse involves various complex stages (see, for instance, the outcomes from simulations from Alexander Heger available [here](https://2sn.org/stellarevolution/)) it is instructive to discuss the energetics of the core collapse process. Once our iron core, with a mass comparable to a Chandrasekhar mass collapses, it will eventually hit another limit once degeneracy of baryons develops. This results in the formation of a proto neutron-star, and can either lead to a neutron star or the formation of a black hole depending on the conditions at core-collapse. If we consider a typical neutron star radius of $\sim 10\,\text{km}$, and a typical neutron star mass of $\sim 1.4\,M_\odot$, then its collapse releases and amount of energy on the order of $5\times 10^{53}\,\text{erg}$. This dwarfs the radiative energy output of the star throughout its own life pre-collapse, for example a $10\,M_\odot$ star radiates about $5\times 10^{51}\,\text{erg}$ instead. In practice most of the energy released through core-collapse is emitted as neutrinos, but still the 1% released as radiation competes with all the light a star released prior to that stage.