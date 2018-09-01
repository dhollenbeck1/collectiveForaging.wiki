[Home](https://github.com/dhollenbeck1/collectiveForaging/wiki) [Project Updates](https://github.com/dhollenbeck1/collectiveForaging/wiki/Project-Updates) [Results](https://github.com/dhollenbeck1/collectiveForaging/wiki/Results)
# Method
## Nomenclature
 * <a href="https://www.codecogs.com/eqnedit.php?latex=\vec{d}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\vec{d}" title="\vec{d}" /></a> : direction vector
 * <a href="https://www.codecogs.com/eqnedit.php?latex=\alpha" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha" title="\alpha" /></a> : weight for alignment 
 * <a href="https://www.codecogs.com/eqnedit.php?latex=\epsilon" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\epsilon" title="\epsilon" /></a> : weight for cohesion (i.e. Lennard-Jones)
 * nbr : neighbors
 * noise : uniform random direction in an closed interval 

## Basic equations
* <a href="https://www.codecogs.com/eqnedit.php?latex=\vec{d}&space;=&space;\alpha\vec{d}_{A}&plus;\epsilon\vec{d}_{LJ}&plus;noise" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\vec{d}&space;=&space;\alpha\vec{d}_{A}&plus;\epsilon\vec{d}_{LJ}&plus;noise" title="\vec{d} = \alpha\vec{d}_{A}+\epsilon\vec{d}_{LJ}+noise" /></a>
* <a href="https://www.codecogs.com/eqnedit.php?latex=\vec{d}_{A}&space;=&space;\sum_{j}^{nbr}d_{ij}(t-\delta&space;t)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\vec{d}_{A}&space;=&space;\sum_{j}^{nbr}d_{ij}(t-\delta&space;t)" title="\vec{d}_{A} = \sum_{j}^{nbr}d_{ij}(t-\delta t)" /></a>
* <a href="https://www.codecogs.com/eqnedit.php?latex=\vec{d}_{LJ}&space;=&space;-12\sum_{j}^{nbr}\Big[&space;\frac{R^{13}}{s^{13}}&space;-&space;\frac{R^{7}}{s^{7}}&space;\Big]&space;s_{ij}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\vec{d}_{LJ}&space;=&space;-12\sum_{j}^{nbr}\Big[&space;\frac{R^{13}}{s^{13}}&space;-&space;\frac{R^{7}}{s^{7}}&space;\Big]&space;s_{ij}" title="\vec{d}_{LJ} = -12\sum_{j}^{nbr}\Big[ \frac{R^{13}}{s^{13}} - \frac{R^{7}}{s^{7}} \Big] s_{ij}" /></a>
* <a href="https://www.codecogs.com/eqnedit.php?latex=noise&space;=&space;\big[&space;-\theta/2,\theta/2&space;\big]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?noise&space;=&space;\big[&space;-\theta/2,\theta/2&space;\big]" title="noise = \big[ -\theta/2,\theta/2 \big]" /></a>

