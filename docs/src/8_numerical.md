# Boundary conditions and numerical methods

Goals:

- Eddington grey boundary conditions
- The Henyey method

## Eddington grey boundary conditions

So far we have made the simplification $P(M)=0$, as this makes analytical solutions easier. But in practice a star has a fuzzy atmosphere, where at some point radiation decouples from matter and most photons stream freely outwards. As collisions become less frequent, with larger mean free paths, matter as well deviates from a state of local thermodynamical equilibrium. Normally when we compute a stellar model we restrict the simulation domain to its photosphere, for which we havee an effective temperature $T_\mathrm{eff}$. This temperature can be defined as

$$L(R_\mathrm{p})=4\pi R_\mathrm{p}^2\sigma T_\mathrm{eff}^4,$$

and the photosphere radius $R_\mathrm{p}$ is the location where

$$T(R_\mathrm{p})=T_\mathrm{eff}.$$

said differently, it is the point that satisfies

$$T(R_\mathrm{p})=\left(\frac{L(R_\mathrm{p})}{4\pi R_\mathrm{p}^2\sigma}\right)^{1/4}.$$

Formally treating a stellar atmosphere is quite an involved process, so we usually make use of an approximation devised by Arthur Eddington, the Eddington grey atmosphere. Grey refers to ignoring opacity variations throughout the atmosphere. We start with the result we derived when studying radiative energy transport, which says that in a radiative layer the temperature gradient is giveen by

$$\frac{\partial T}{\partial r}=-\frac{3\kappa \rho L}{16acT^3\pi r^2},\quad P_\mathrm{r}=\frac{a}{3}T^4.\tag{8.1}$$

Since we have

$$\frac{\partial P_\mathrm{r}}{\partial r}=\frac{4}{3}aT^3\frac{\partial T}{\partial r},$$

we can write $(8.1)$ as

$$\frac{\partial P_\mathrm{r}}{\partial r}=-\frac{-\kappa\rho}{c}\frac{L}{4\pi r^2}.\tag{8.2}$$

As we move away from the photosphere, the radiation field $I_\nu$ (flux per unit frequency, time and solid angle in a specific direction) deviates from isotropy and instead points preferentially outwards. At this point $(8.1)$ does not hold as $I_\nu\neq B_\nu$ and we assumed a Planck distribution for radiation to derive it. However, the Eddington approximation still uses $(8.2)$ with the radiation pressure being given by

$$P_\mathrm{r}=\int_0^{2\pi}\int_0^\pi\int_0^\infty\frac{I_\nu(\theta,\phi)}{c}\cos^2\theta\sin\theta\mathrm{d}\nu\mathrm{d}\theta\mathrm{d}\phi.$$

The above epression can be derived using similar arguments to our derivation of pressure from an isotropic distribution of momenta. Taking $\theta$ to be the polar angle with respect to the radial direction and assuming radial symmetry we have $I_\nu(\theta,\phi)=I_\nu(\theta)$. Moreover, we have

$$\int_0^\infty I_\nu(\theta) \mathrm{d}\nu=I(\theta),$$

such that

$$P_\mathrm{r}=\frac{2\pi}{c}\int_0^\pi I(\theta)\cos^2(\theta)\sin(\theta)\mathrm{d}\theta,$$
$$=\frac{2\pi}{c}\int_{-1}^1I(\mu)\mu^2\mathrm{d}\mu,\;\mu\equiv\cos\theta.$$

Similarly, the flux is given by

$$F=2\pi\int_{-1}^1 I(\mu)\mu \mathrm{d}\mu,$$

which applies throughout the entire star, meaning that we always need at least a small amount of anisotropy to transport energy through radiation. In practice in the deep stellar interior tiny variations from $B_\nu$ are sufficient for this.

Now let us assume we have a thin photosphere where

$$\frac{L(r)}{4\pi r^2}=F(r)\simeq \mathrm{constant},$$

and let us use optical depth as a variable,

$$\mathrm{d}\tau=-\kappa\rho\mathrm{d}r,\quad \tau=0\quad \mathrm{at}\quad r=\infty,$$

which allows us to rewrite $(8.2)$ as

$$\frac{\partial P_\mathrm{r}}{\partial\tau}=\frac{F}{c}\rightarrow P_\mathrm{r}=\frac{F}{c}\tau+P_\mathrm{\tau=0}.\tag{8.3}$$

In the Eddington approximation we assume that across the atmosphere we also have

$$P_\mathrm{r}=\frac{1}{3}aT^4,$$

and we also take the intensity to be constant in outgoing directions,

$$I(\mu,\tau=0)=\begin{cases}I_0 & 0\leq \mu \leq 1 \\ 0 & -1 \leq \mu < 0.\end{cases}$$

Computing the pressure and flux associated to this we get

$$P_r(\tau=0)=\frac{2\pi}{c}\int_0^1I_0\mu^2\mathrm{d}\mu=\frac{2\pi}{3c}I_0,$$
$$F(\tau=0)=2\pi\int_0^1I_0\mu\mathrm{d}\mu=\pi I_0,$$

such that

$$P_\mathrm{\tau=0}=\frac{2F(\tau=0)}{3c}.$$

Replacing in $(8.3)$ together with the assumption of constant flux through the thin atmosphere we get

$$\frac{1}{3}aT^4=\frac{F}{c}\tau +\frac{2F}{3c}=\frac{2F}{3c}\left(\frac{3}{2}\tau + 1\right)$$

and finally, sincee $F=\sigma T_\mathrm{eff}^4, we have that$

$$T^4=\frac{T_\mathrm{eff}^4}{2}\left(\frac{3}{2}\tau+1\right).$$

This gives us that the optical depth of the photosphere, where $T=T_\mathrm{eff}$, is at $\tau_\mathrm{p}=2/3$. In a stellar model we can set the outer boundary to be at $\tau=2/3$ and use as a boundary condition on temperature that

$$T(\tau=2/3)=\left(\frac{L(\tau=2/3)}{4\pi [r(\tau=2/3)]^2\sigma}\right)^{1/4}.$$

This is not enough though, as we need an additional outer boundary condition. For this purpose we can build a boundary condition using the equation of hydrostatic equilibrium,

$$\frac{\partial P}{\partial r}=-g\rho,\quad g\equiv \frac{Gm(r)}{r^2}.$$

Changing variables to $\tau$ we get

$$\frac{\partial P}{\partial \tau}=\frac{g}{\kappa}.$$

By using the thin atmosphere approximation, with $g\simeq g_\mathrm{s}\equiv GM/R^2$ taken as a constant, together with the grey atmosphere approximation ($\kappa=\mathrm{constant}$) we find that

$$P(\tau=2/3)=\frac{2g_\mathrm{s}}{3\kappa(\tau=2/3)}+P(\tau=0).$$

The pressure at $P(\tau=0)$ is given by $P_\mathrm{r}(\tau=0)$, but in many cases it can be neglected. It is important though for very luminous stars near the Eddington limit.

## The Henyey method

Now, let us recap the full problem. We have the following equations describing the structure of our star:

$$\frac{\partial r}{\partial m}=\frac{1}{4\pi r^2 \rho}$$
$$\frac{\partial P}{\partial m} = \frac{Gm}{4\pi r^2}$$
$$\frac{\partial L}{\partial m} = \frac{\delta}{\rho}\frac{\partial P}{\partial t} - c_P\frac{\partial T}{\partial t} + \varepsilon_\text{nuc}$$

Here for simplicity I assumed hydrostatic equilibrium, although the method described next can also be applied when there is a non-zero acceleration and radial motion. We also considered energy transport through convection and radiation, which provides an additional equation that relates the luminosity to the local properties of the star. This equation is normally written as an expression for the temperature gradient,
$$\frac{\partial T}{\partial m} = -\frac{Gm}{4\pi r^4}\frac{T}{P}\nabla,\quad \nabla 
\begin{cases}
\nabla_\text{rad} & \nabla_\text{rad}\leq \nabla_\text{ad}\\
\nabla_\text{MLT} & \nabla_\text{rad}> \nabla_\text{ad}\\
\end{cases},
$$
where $\nabla_\text{rad}$ and $\nabla_\text{MLT}$ are the temperature gradients for purely radiative transport and the one derived from mixing length theory. In the case convection is efficient, one can approximate $\nabla_\text{MLT}\simeq \nabla_\text{ad}$, which is often the case for core convection.

What we have not discussed is the equation describing the evolution of composition. This can be obtained from the nuclear reaction rates $r_{ij}$, where, if we consider the mass fraction of isotope $i$, $X_i$, its evolution will be given by

$$\frac{\partial X_i}{\partial t} = \frac{m_i}{\rho}\left(-\sum_j (1+\delta_{ij})r_{ij} + \sum_{kl}r_{kl,i}\right) + \text{mix}.$$

Here we denote by $r_{kl,i}$ the reactions that fuse $k$ and $l$ and produce the isotope in question. The delta Kronecker is required to account for reactions that add up to times the isotope $i$. In addition, mixing processes can affect this equation, such as convection, which for simplicity we denote here simply as "mix".

When we attempt to solve these equations, we need to restrict ourselves to a finite set of isotopes and reactions, normally referred to as our network. Let us consider we have $I$ isotopes in total. Then our set of (4+I) variables for which we need to find a solution as a function of mass and time is:

$$r, P, L, T, X_1,\dots,X_I$$

and we have an equivalent number of differential equations. These are complimented by our boundary conditions, the two at the surface descibed in the previous section, and the two trivial ones at the core ($L(m=0)=0$ and $r(m=0)=0$). Owing to the high non-linearity of the equations, practical solutions mostly have to be done through computational simulations. The fundamental approximation we do for this is to discretize our system. Rather than describing a continuous fluid, we can approximate the star into radial zones with different masses $\delta m$ that we are evaluating at different moments in time separated by timesteps $\Delta t$ (both cell sizes and timesteps need not be constant). Based on this we can discretize out stellar structure equations, for instance, for the energy equation (third one listed above) we can express the residual at cell $i$ as the difference between the right and left hand sides:

$$f_{3,i} = \frac{\partial L}{\partial m} - \varepsilon_\text{nuc} + c_P \frac{\partial T}{\partial t} - \frac{\delta}{\rho}\frac{\partial P}{\partial t},$$

and a solution has to satisfy that $f_{3,i}=0$ in every cell, and the same for all residuals to the other equations. This is still describing the continuous structure through, but we can discretize this as

$$f_{3,i}=\frac{L_{i+1}-L_{i}}{(\Delta m)_i} - \varepsilon_\text{nuc, i}+c_{P,i}\left(\frac{T_i - T_{i,\text{s}}}{\Delta t}\right) - \frac{\delta_i}{\rho_i}\left(\frac{P_i - P_{i,\text{s}}}{\Delta t}\right),$$

where indeces indicate the zone number and $\text{s}$ is used to denote the value of a property at the start of the step. The standard approach to model forward in time a star by finding the values of the properties at all cells that make the residuals zero is called the Henyey method. It relies on having a starting point for the evolution (for instance, a polytropic structure constructed with a solution to the Lane-Emden equation), from which the model is evolved forward in finite timesteps. For this method, we put all of our residuals into a single vector,

$$\vec{f}=(f_{1,1},f_{2,1},f_{3,1},\dots, f_{1,2}, f_{2,2}, f_{3,2},\dots f_{1,N},\dots),$$

where $N$ is the number of cells used to model the star. Similarly, we put all our structure and composition variables into a large vector:

$$\vec{x} = (r_1, P_1, L_1, T_1, X_{1,1}, X_{2,1},\dots r_N,\dots).$$

Both $\vec{f}$ and $\vec{x}$ will have a size of $(4+I)\times N$, and the objective is to simultaneously find the value of all elements of $\vec{x}$ which resut in a solution, namely

$$\vec{f}(\vec{x})=0.$$

The Henyey method does this via a multidimensional Newton method. We can use as a first guess for $\vec{x}$ the properties at the start of the step, $\vec{x}_0=\vec{x}_\text{s}$. If we evaluate the residual this will lead to a non-zero value,

$$\vec{f}(\vec{x}_0)=\vec{b}.$$

We now wish to find a small variation, $\Delta \vec{x}$, such that $\vec{x}_0+\Delta \vec{x}$ becomes a solution,

$$\vec{f}(\vec{x}_0 + \Delta \vec{x})=\vec{0}.$$

If our timestep is sufficiently small, $\Delta \vec{x}$ should be a small correction to $\vec{x}_0$ so we can linearlize,

$$\vec{f}(\vec{x}_0) + J\vec{f}_{\vec{x}_0}\cdot \Delta \vec{x} = \vec{0},$$

where $J\vec{f}_{\vec{x}_0}$ is the jacobian of $\vec{f}$ evaluated at $\vec{x}_0$. This finally gives us a linear equation for $\Delta \vec{x}$,

$$J\vec{f}_{\vec{x}_0} \cdot \Delta \vec{x} = - \vec{b}.$$

Normally a single iteration is not sufficient, and one needs to perform a few Newton steps before a solution is reached to a proper tolerance. In this way the non-linear system of equations is turned into a series of linear algebra problems that we can solve with a computer in a straightforward way.