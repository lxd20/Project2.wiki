## What is Evolutionary computation?  

This is a problem solving technique that utilizes algorithms based on the principles of biological evolution, such as natural selection and genetic inheritance. In most cases, the coder will attempt to reach a desired end by going through an iterative progress of trial and error, and in each stage the algorithm or population that is being tested on exhibits growth or development due to selection based on success rates.   

In my evolutionary computation lab, I am not necessarily trying to optimize any algorithms or machines, but rather attempting to optimize the population of a beneficial mutation. 


##How does my lab work?

In my lab, I have an environment represented by a two dimensional array. The environment is then populated by species represented by instances of class objects. The three species are "Plant", "Prey" and "Predator". Only one species can occupy an element in the array at a time. 

![](http://www.ni.com/images/gettingstarted/neutral/lv_struct_7.gif)  
>         A 2D array with y index going down and x index going across.

I chose to represent time in discrete intervals. At each interval a variable "month" value is increased, and during that month, each individual species in the environment does an action. The action that it does depends on the its species type and neighboring species. 

##What are the different types of species?

* Plant  
A plant is located on the lowest end of the pyramid food chain. In each interval its action is to remain in place or delete itself if is eaten. The plant is represented on the array by a light shade of green.             

![](http://i.imgur.com/lT3nhSL.png) 





Graphs for time interval 