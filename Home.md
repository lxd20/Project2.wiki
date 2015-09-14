## What is Evolutionary computation?  

This is a problem solving technique that utilizes algorithms based on the principles of biological evolution, such as natural selection and genetic inheritance. In most cases, the coder will attempt to reach a desired end by going through an iterative progress of trial and error, and in each stage the algorithm or population that is being tested on exhibits growth or development due to selection based on success rates.   

In my evolutionary computation lab, I am not necessarily trying to optimize any algorithms or machines, but rather attempting to optimize the population of a beneficial mutation. In other words, my environment first starts with a population of species that contains normal genes, and through several stages must evolve into a population containing the beneficial mutation. 


##How does my lab work?

In my lab, I have an environment represented by a two dimensional array. The environment is then populated by species represented by instances of class objects. The three species are "Plant", "Prey" and "Predator". Multiple species can occupy an element in the array at a time. 

![](http://www.ni.com/images/gettingstarted/neutral/lv_struct_7.gif)  
>         A 2D array with y index going down and x index going across.

I chose to represent time in discrete intervals. At each interval a variable "month" value is increased, and during that month, each individual species in the environment does an action. The action depends on the its species type and neighboring species. 

![](http://i.imgur.com/obBYtgR.png)
>         An actual example of my environment.


##Different types of species

* **Plant**     
Plants are located on the lowest end of the pyramid food chain. In each interval their action is to remain in place or delete themselves. Only preys can eat plants. They are represented on the array by a light shade of green     ![](http://i.imgur.com/lT3nhSL.png). 

* **Prey**     
Preys are located in the middle of the pyramid food chain. In each interval their actions include moving to some adjacent location on the array, staying put, eating a plant, mating or deleting itself. Only predators can eat a preys. There are two different genders: a male is represented by a dark blue shade ![](http://i.imgur.com/MQfEGas.png), and a female is represented by a light blue shade ![](http://i.imgur.com/fEf5jop.png).

* **Predator**     
Predators are located on the top of the pyramid food chain. They have the same actions as a prey, but exhibit some more complex behaviors such as hunting prey. Each individual predator also has a territory in the environment. Like preys, there are two different genders of predators: a male is represented by a dark red shade ![](http://i.imgur.com/QvWv1ys.png), and a female is represented by a light red shade ![](http://i.imgur.com/lxbSQ4E.png). 

##How do the three species coexist?
This lab models a typical food chain containing autotrophs, primary and secondary consumers. The plants automatically regenerate itself after each interval. The preys' survival depends on the amount and distribution of plant resources, and the predators' survival depends on the preys in a similar sense. As long as the preys and predators have enough food, they will naturally seek mates and reproduce to form offsprings.

##Equilibrium
According to the Lotka - Volterra equation for a three-species food chain, the differential equations to model the dynamics of each species is:  

![](http://i.imgur.com/9rCeWvV.png)

in which x', y' and z' are the change in the population of each species with respect to time and a, b, c, d, e, f, and g are constants that affect this change. 

In my experiment, time is not continuous but rather discrete. Also the rate of change in plants is not "ax - by" but rather just "a - by" because I defined plants so that it grows at a constant rate. Therefore the dynamics of my species is:

![](http://i.imgur.com/om7ZGC8.png)

This set of differential equations is only solvable for certain values of a, b, c, d, e, f, g. Determining these values will be saved for a future development. For now, assume x(t), y(t), and z(t) models the population of the three species with respect to time. I shall define equilibrium as:

![](http://i.imgur.com/TbafZdG.png)

Whether or not my environment can sustain equilibrium depends on different factors such as reproduction rates of the different species. I implemented a set of sliders in my lab that will allow me to adjust these variables: 

![](http://i.imgur.com/HUpilmW.png)
>         Food Spawn rate adjusts the spawn rate of plants, Prey and Predator Mate Probability adjusts the reproduction rate.


As time continues on, the population of any of the species should not grow indefinitely or die off. As an example, here is a population dynamics graph of one of my models:

![](http://i.imgur.com/5YOho99.png)

Here you can see that the three population lines model the relationships described by the differential equations of population dynamics fairly accurately. Further observations show that the population is at equilibrium because none of the three species are dying off or growing indefinitely. 


Upcoming: Analysis of logistic growth and decay of prey and predator. 
## Mutations

The first version of this lab features one mutation. More mutations will be developed in later projects. Preys with the first beneficial mutation exhibits a predator escape tactic. Because of this, they have a better chance of surviving and reproducing to form offsprings. The mutation is dominant, so only one allele of the mutation is required to express the phenotype. Male preys with this mutation are represented by a dark purple shade ![](http://i.imgur.com/Sc4FJXb.png), and female preys are represented by a light purple shade ![](http://i.imgur.com/qSC9bD8.png). 

One way to determine the effectiveness of this mutation is to run simulations in my lab and calculate the fitness of it relative to a normal gene. A trial might look something like this: 

![](http://i.imgur.com/rwXNZEi.png)
> Mutated and normal preys in one environment.

The two variations of prey might seem like they are coexisting right now, but the normal gene pool will eventually die out. To understand why we must examine the fitness of the two genes:

![](http://i.imgur.com/JlPCpfu.png)
> Fitness of mutated vs. normal prey. 

In evolution, fitness = reproduction rate X survival Rate. Relative fitness is calculated by modifying the ratio to be something of the form 1 to x. The mutated preys have an average relative fitness of 1.00 which is 11.1% higher than the .90 relative fitness of preys with normal genes. This difference might not seem too much, but in population genetics, slight differences can lead to big changes over long periods of time. 

The following tables provide more information about the percentage of mutated alleles in the population, death rates, and population size at that instance.

![](http://i.imgur.com/AnhYIQH.png)