# Front End 

Before adding content for the lab, we need to perform some pre-work that will be required for sections covered later on.  
Note: lab# refers to lab and the number of the lab. (Ie. lab5)  
Note: All folder paths assume we are starting in the client folder
## Pre-Work
1. Creating folders in the following sections:  
   1. src > components > body: create a 'lab#' folder. This will hold the about, reading and video file  
   1. src > components > game: create a 'lab#' folder. This will hold all the game components   
       1. src > components > game > lab#:  create a 'components' folder. This will hold all shared game components for that lab
       1. src > components > game > lab#: create a 'pages' folder. This will hold the individual game pages
   1. src > components > quiz > api: create a 'Lab#' folder. This will hold all the quiz questions
   1. src > constants: create a 'lab#' folder. This will hold the constants file for the lab

Next, we will employ a top-down strategy, starting with the top of the directory and work downward. 
## Constants
The constants file helps to determine the state of the game, which is used by components like the footer and header

Create an index.js file inside src > constants > lab# with the following content  
>  
    export const GAME_PLAYING = 'GAME_PLAYING';
    export const GAME_IDLE = 'GAME_IDLE';
    export const LAB_ID = <replace with lab number>

dont forget to add lab to index.js and sitemap.js


# Back End 

Just like the front end, we need to perform some pre-work that will be required for sections covered later on.  
Note: lab# refers to lab and the number of the lab. (Ie. lab5)  
Note: All folder paths assume we are starting in the server folder

## Pre-Work
1. Creating folders in the following sections:  
   1. controllers: create a 'lab#' folder. This will hold the controller files - GameController and RepairController  
   1. services: create a 'lab#' folder. This will hold the services files which correspond to the controller files = GameService and RepairService  
   1. database > models: create a 'lab#' folder. This will hold the model files specific to the lab - Game and Repair  
       1. src > components > game > lab#:  create a 'components' folder. This will hold all shared game components for that lab  
       1. src > components > game > lab#: create a 'pages' folder. This will hold the individual game pages  
      

Next, we will employ a top-down strategy, starting with the top of the directory and work downward. 
    
