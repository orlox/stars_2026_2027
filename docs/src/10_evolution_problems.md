# Exercises

## List of exercises

### 1: Timescales of stellar evolution

Consider the main isotopes of hydrogen, helium, carbon and oxygen that are produced through nuclear reactions in stellar interiors:

| **isotope** | $Z$ | $A$ | $m/m_u$ |
|:-----------:|:---:|:---:|:----------:|
|    **H**    |  1  |  1  |  1.007825  |
|    **He**   |  2  |  4  |  4.002603  |
|    **C**   |  6  |  12  |  12.000000  |
|    **O**   |  8  |  16  |  15.994915  |

Simplify all nuclear burning stages by assuming that they proceed as (we ignore neon burning here):
- The star is composed purely of hydrogen at the start
- All hydrogen is burnt into helium
- All helium is burnt into carbon
- All carbon is burnt into oxygen

### 2: Homology of very massive stars

Using homology relationships with an assumed constant opacity, show that in the case of a star dominated by radiation pressure ($P\simeq P_\text{rad}$) the mass luminosity relationship becomes linear.


## Solutions

### 1: Homology for radiative energy transport

If the luminosity is fixed, we only need to consider the mass difference per baryon through each burning stage. For Hydrogen burning we will have:

$$\frac{\Delta m_{H-He}}{m_\mathrm{u}}=\left(1.007825-\frac{4.002603}{4}\right)=0.007174.$$

We repeat this for all other stages:

$$\frac{\Delta m_{He-C}}{m_\mathrm{u}}=\left(\frac{4.002603}{4}-\frac{12}{12}\right)=0.000651,$$
$$\frac{\Delta m_{C-O}}{m_\mathrm{u}}=\left(\frac{12}{12}-\frac{15.994915}{16}\right)=0.000318.$$

From this one finds that core helium burning lasts only $\sim 10\%$ of the duration of the core-hydrogen burning phase, while core-carbon burning lasts just $\sim 5\%$ of the core hydrogen burning phase. In practice most stars actually becomes more luminous through their evolution, and have access to a smaller fraction of the total mass, exacerbating this further!

### 2: Homology of very massive stars

One of our homology relationships was derived using the ideal gas equation of state without radiation, and that no longer holds once radiation pressure becomes dominant. In that case, we have that

$$P\simeq P_\text{rad}=\frac{a}{3}T^4,$$

and comparing two homologous stars 1 and 2, we ding that their properties are related at a given relative mass coordinate $x=m/M$ by

$$\frac{P_1(x)}{P_2(x)} = \left(\frac{T_1(x)}{T_2(x)}\right)^4,$$

and using the homology relationship derived for pressure we have that

$$\left(\frac{T_1(x)}{T_2(x)}\right)^4 = \left(\frac{M_1}{M_2}\right)^2\left(\frac{R_1}{R_2}\right)^{-4}.$$

Additionally, based on the equation for radiative energy transport last class we showed that

$$\left(\frac{T_1(x)}{T_2(x)}\right)^4=\frac{l_1(x)}{l_2(x)}\frac{M_1}{M_2}\frac{\kappa_1}{\kappa_2}\left(\frac{R_1}{R_2}\right)^{-4},$$

which combined with the previous expression results in a linear mass luminosity relationship,

$$L\propto \kappa^{-1}M$$