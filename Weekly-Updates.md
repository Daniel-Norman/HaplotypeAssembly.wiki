[[Week 1 - 4/23 to 4/30|https://github.com/Daniel-Norman/HaplotypeAssembly/wiki/Weekly-Updates#week-1---423-to-430]]

[[Week 2 - 4/31 to 5/7|https://github.com/Daniel-Norman/HaplotypeAssembly/wiki/Weekly-Updates#week-2---431-to-57]]

[[Week 3 - 5/8 to 5/14|https://github.com/Daniel-Norman/HaplotypeAssembly/wiki/Weekly-Updates#week-3---58-to-514]]

[[Week 4 - 5/15 to 5/21|https://github.com/Daniel-Norman/HaplotypeAssembly/wiki/Weekly-Updates#week-4---515-to-521]]

[[Week 5 - 5/22 to 5/28|https://github.com/Daniel-Norman/HaplotypeAssembly/wiki/Weekly-Updates#week-5---522-to-528]]

[[Week 6 - 5/29 to 6/4|https://github.com/Daniel-Norman/HaplotypeAssembly/wiki/Weekly-Updates#week-6---529-to-64]]

#Week 1 - 4/23 to 4/30
###Weekly Progress
The project page and wiki are up.

###Next Week Plan
* Re-learn Python
* Create methods to generate data for both easy and medium projects
* Create a basic greedy algorithm for the easy project

###Grade for the Week
B-

###Problems That Came Up
I forgot most of what I knew about Python.

###Problems Solved This Week
I created the wiki. 

#Week 2 - 4/31 to 5/7
###Weekly Progress
I added data generation for the easy and medium projects, including allowing errors in reads.
I created a simple solver for the easy project using a greedy algorithm (described on algorithm page).
I started thinking of algorithms for the medium and hard projects, and wrote a data generator for the hard project with three chromosomes.

###Next Week Plan
* Create a method to calculate switch-distance
* Create a working medium project solver
* Attempt to implement a basic hard project solver
* Create the powerpoint presentation

###Grade for the Week
A

###Problems That Came Up
The easy assembler assumes zero errors, so when fed reads with even one error, there can be terrible results.
Should be addressed in medium assembler.

###Problems Solved This Week
Created the easy assembler for assuming zero read errors.

#Week 3 - 5/8 to 5/14
###Weekly Progress
I created a working algorithm for the medium project that can allow errors in the reads.
I fixed adding errors to reads.
I started collecting data for the presentation for medium and easy projects.

###Next Week Plan
* Think of an algorithm for the hard project
* Improve medium algorithm

###Grade for the Week
A

###Problems That Came Up
The medium assembler is relatively slow, and sometimes has terrible results. Often it is much better than easy, such as a strip having 0-2 switch distance on medium and 100 on easy for a strip of length 1000 and error 10%, but occasionally medium will have a switch distance of 300+.

###Problems Solved This Week
Created the medium assembler to handle errors in reads.

#Week 4 - 5/15 to 5/21
###Weekly Progress
I created a basic working hard algorithm, but it requires rather specific input to give good results.

###Next Week Plan
* Improve algorithms
* Work on presentation

###Grade for the Week
B-

###Problems That Came Up
The hard assembler only works with lots of overlap and large read sizes.

###Problems Solved This Week
Created the hard assembler that can handle solving 3 haplotypes.

#Week 5 - 5/22 to 5/28
###Weekly Progress
Worked on other homework.

###Next Week Plan
* Improve medium algorithm for presentation
* Finish the powerpoint

###Grade for the Week
D

#Week 6 - 5/29 to 6/4
###Weekly Progress
I created and presented the presentation.
###Next Week Plan
* Finalize the code

###Grade for the Week
A+