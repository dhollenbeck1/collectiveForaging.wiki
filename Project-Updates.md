[Home](https://github.com/dhollenbeck1/collectiveForaging/wiki)
[Results](https://github.com/dhollenbeck1/collectiveForaging/wiki/Results)
## Project Notes

### 9/2/2018
Patched the user issues with cohesion. Also managed to suppress the boundary oscillations by limiting the s_ij distance. If this distance is too small the component for the direction vector from cohesion is very large and when you cross over the boundary the direction switches. This induces an oscillation and it seems it cannot jump out of that state unless the component is reduced.

Also updated the user and vulture heading plots. It is worth noting that when the user stays on one direction and cohesion/alignment is on the histogram or pdf is mixture of uniform and Gaussian. 

Will begin running simulations again. 
* steps: 10000
* vultures: 10
* trails: 500
* permutations: 4
* angles: 180 
* search area: *150, 100, *50 (*maybe) 

### 9/1/2018
Uploaded a new version of the code. Few bugs with the user part but simulation looks good. The cohesion equation was reworked based on a paper by K.Copenhagen et al - self-organized sorting limits behavioral variability in swarms. 

### 8/31/2018
Finished with trail simulations and posted in results section of wiki. The explanation of the results is not well understood. The purely random walk case shows the cohesion and alignment mechanisms have clearly increased the efficiency. When the random walk becomes more and more correlated it seems the alignment mechanism has no impact. 

### 8/30/2018
Began running trail simulations for each mechanism (i.e. cohesion, alignment). This is repeated for different turn-angle values beginning with the pure random walk case of +/ 180deg.
* steps: 20000
* vultures: 10
* trails: 100
* permutations: 4
* angles: 180, 90, 45 
* total steps: 240 Million

### 8/29/2018
The simulation method for alignment has been updated to include:
* weighted average between user heading and overall group heading
* use value -1 for weighted average by group number 