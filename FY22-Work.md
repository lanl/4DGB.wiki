## Release v1.1 of current browser
* release of a script- and container-based command line tool that
    * operates on locally (both input and output)
    * takes as input hiC and genome data
    * runs MD simulation to produce a structure file
    * creates ‘project’ needed to run the current 4DGB 

## Update core 4DGB technologies to handle human genome-sized datasets
* Application framework moved to Dash
    * Redesign of structure viewer to be Dash component
    * Redesign of hi-C viewer to be Dash component
* Design of new genome viewer-based interactions
    * Views entire genome in a more abstract way
    * Connected to one or more structure viewers
* Database redesign for larger data
* Redesign of server API to more SQL-based approach (?)
