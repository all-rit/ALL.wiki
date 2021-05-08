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

Create an **index.js** file inside src > constants > lab# with the following content  
>  
    export const GAME_PLAYING = 'GAME_PLAYING';
    export const GAME_IDLE = 'GAME_IDLE';
    export const LAB_ID = <replace with lab number>

## Body
In this section we will be adding the about, reading and video components

### About
This component gives an introduction to the lab and the topics that will be covered. Refer to the other labs for content inspiration and formatting  
Create an **about.js** file inside src > components > body > lab# with the following content  
 
> 

    import React, {useEffect} from "react";
    import {LAB_ID} from '../../../constants/<lab#>';  
    import UserLabService from '../../../services/UserLabService';

    const About = (lab) => {
        useEffect(() => {
            return () => {
                UserLabService.complete_about(LAB_ID);
            }
        });

        return (
            <div className="study">
                <p>
                   Content goes here
                </p>
            </div>
        );
    };

    export default About;


### Reading
This reading component defines the accessibility issue and provides a realistic case study
Create a **reading.js** file inside src > components > body > lab# with the following content  
 
> 

    import React, {useEffect} from "react";
    import {LAB_ID} from '../../../constants/<lab#>';
    import UserLabService from '../../../services/UserLabService';
    import { Pie } from "react-chartjs-2";
    
    //pie chart data below, describes the demographic with the particular disability
    const data = {
        labels: [],
        datasets: [
            {
                label: "",
                borderColor: "",
                backgroundColor: [],
                data: [],
                borderWidth: ""
            }
        ]
    };
    
    const Reading = () => {
        useEffect(() => {
            return () => {
                UserLabService.complete_reading(LAB_ID);
            }
        });
        return (
            <div className="study">
                <h3> </h3>
                <p>  </p>
                <h3>How Many People are Affected?</h3>
                <div className="flex">
                    <Pie data={data} height={100} />
                </div>
                <p className="center">  </p>
                <p className="center">  </p>
                <p>  </p>
                <h3>Common Challenges</h3>
                <ul className="study__list">
                    <li> </li>
                    <li> </li>
                </ul>
                <h3>How to Address These Problems?</h3>
                <ul className="study__list">
                    <li> </li>
                    <li> </li>
                </ul>
                <h3>Practical Applications of Cognitive Accessibility</h3>
                <p>
                    <div className="non-bullet-list">
                    <h5>   </h5>
                    <div>  </div>
                    <h5> </h5>
                    <div>  </div>
                </p>
                <h4>For more information, please visit the following websites:</h4>
                <div className="flex">
                    <a href=" "> </a>
                    <a href=" "> </a>
                </div>
            </div>
        );
    };
    
    export default Reading;

### Video 
This video component displays empathy-creating videos from youtube
Create a **video.js** file inside src > components > body > lab# with the following content  
 
> 

    import React, {useEffect} from "react";
    
    import {LAB_ID} from '../../../constants/<lab#>';
    import UserLabService from '../../../services/UserLabService';
    const Video = () => {
        useEffect(() => {
            return () => {
                UserLabService.complete_video(LAB_ID);
            }
        });
      return (
          <div>
          <div className="row">
            <h4>Here are some videos to aid in understanding the material.</h4>
          </div>
          <div className="row">
              <iframe></iframe>
          </div>
          <div className="row">
            <p>Video Description</p>
          </div>
          <div className="row">
              <iframe></iframe>
          </div>
          <div className="row">
            <p>Video Description</p>
          </div>
        </div>
      );
    };
    
    export default Video;

## Landing Page
We need to add clickable module to the landing page and also include links to the new lab in the sitemap

### Index.js
Add the following code to include the new lab in the landing page

> 

    <div class="row"> //IF THIS IS AN ODD LAB IE LAB 3, THEN DON'T CREATE A NEW ROW
      <div class="col-md-4 portfolio-item">
        <a
          class="portfolio-link"
          onClick={() => handleRedirect(actions, lab#)}
          href="# "
        >
          <img
            class="img-fluid landingpage__image"
            src={ } //IMPORT THE IMAGE AT THE TOP OF THE FILE AND REFERENCE HERE
            alt=" INSERT ALT TAG"
          />
        </a>
        <div class="portfolio-caption">
          <h4>
            <a onClick={() => handleRedirect(actions, lab#)} href="# "
            >Lab Title</a
            >
          </h4>
          <p class="">
            Description of lab
          </p>
        </div>
      </div>
      </div>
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
    
