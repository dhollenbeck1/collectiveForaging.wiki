![](https://ucmerced.box.com/shared/static/zbedmxx7lie7yizri9p5wpvd352x4jay.png)

# Collective Foraging Wiki Page
By Derek Hollenbeck, Daniel Schloesser, Taran Rallings, Chris Kello at University of California, Merced

This page is designed to track progress of the project.

This project involves research into the collective behavior of vultures searching for food. The simulations and experiments are run on an agent-based-modeling (ABM) platform called Netlogo. The project looks how mechanistic rules such as group correlation and group cohesion play a role in search efficiency.

## Project Notes
### 8/30/2018
Began running trail simulations for each mechanism (i.e. cohesion, correlation). This is repeated for different turn-angle values beginning with the pure random walk case of +/ 180deg.
* steps: 20000
* vultures: 10
* trails: 100
* permutations: 4
* angles: 180, 90, 45 
* total steps: 240 Million

### 8/29/2018
The simulation method for correlation has been updated to include:
* weighted average between user heading and overall group heading
* use value -1 for weighted average by group number 