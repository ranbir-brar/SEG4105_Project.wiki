# **Weekly Meeting Minutes**
- Takes place every Saturday @ 7:00 PM
### Logs
- [November 4](https://github.com/ranbir-brar/SEG4105_Project/wiki/Meeting-Minutes#saturday-november-4--700-pm)
- [November 11](https://github.com/ranbir-brar/SEG4105_Project/wiki/Meeting-Minutes#saturday-november-11--700-pm)
- [November 18](https://github.com/ranbir-brar/SEG4105_Project/wiki/Meeting-Minutes#saturday-november-18--700-pm)
- [November 25](https://github.com/ranbir-brar/SEG4105_Project/wiki/Meeting-Minutes#saturday-november-25--700-pm)

## **Saturday November 4 @ 7:00 PM**
- **Duration**: 30 minutes
### Weekly Hill Chart
<img width="1055" alt="image" src="https://github.com/ranbir-brar/SEG4105_Project/assets/43392863/91aece8f-bfd6-400e-ae38-98de16cb9487">

### Pull Request Status
- Number of requests past week: **0**
- We are still in the requirements gathering stage. Once this stage is past, we will open pull requests.

### Meeting Minutes
- For the past week, we as a group have been focused on gathering requirements
- There are few tasks on the hill chart we will need to clarify with our stakeholders, including which maps to use
- We didn't anticipate that there would be multiple maps
- Good news is that the maps are high quality and we shouldn't have any issues implementing the zoom feature without losing quality
- Next steps for the next week include choosing a map to use based on which one our stakeholders would like to see first
- We will also continue testing the map with a focus group for the pilot study so that scope can continue moving along the hill chart
- We will also look into integrating the react-native component we found for the zooming in and out of an image
- Additionally, any examples of existing maps will be helpful for us to reference so that we know best practices
- We will also begin looking at our codebase to examine which components need to be updated to add a new section to get this to work
- Hope to have a workable prototype to show our stakeholder in the next 1-2 weeks
- We will also make sure that the UI is presentable, and will get user&stakeholder feedback on this as well
- We've so far made good progress and this will be a helpful feature once implemented


### Standup Notes
#### Yasser Alnader
- Found reference for a variant of the app, Stollery Children's Hospital map from an existing ticket within our backlog created by a former developer working on our capstone
<img width="920" alt="image" src="https://github.com/ranbir-brar/SEG4105_Project/assets/43392863/dadd8130-92ca-4727-a269-47d3d29cbbbe">
 
#### Ranbir Brar
- Researched for methods to do image zooming with react native. Found this useful article: 
[zoomable feature](https://javascript.plainenglish.io/react-native-image-zooming-with-gesture-handler-376193e3d3b4). Began trying to understand the code so we can implement the feature in our project.)

#### Jason You
- I worked on finding a map of the Children’s Hospital of Eastern Ontario (CHEO). This map will be used for the map feature of the cycle. Today, I will do research on the integration of the map and what specific component(s) are needed to allow the user to zoom in and out of the map. Currently there is an impediment where there are multiple maps for each of the different floors of the hospital. We will need to reach out to the stakeholders to determine next steps.
- Link is here: [CHEO map](https://www.cheo.on.ca/en/visiting-cheo/map-and-locations.aspx)
- We will need to ask our stakeholders which map to choose:
<img width="785" alt="image" src="https://github.com/ranbir-brar/SEG4105_Project/assets/43392863/7f3b7545-a229-4309-bfb3-0ae08ed86388">


## **Saturday November 11 @ 7:00 PM**
- **Duration**: 30 minutes
### Weekly Hill Chart
<img width="984" alt="image" src="https://github.com/ranbir-brar/SEG4105_Project/assets/43392863/cceacbcb-1626-41df-acfc-f4f0bc66ab6c">

### Pull Request Status
- Number of requests past week: **0**
- We are still in the requirements gathering stage. We are hoping to have our first pull request by the next weekly update
### Meeting Minutes
- Over the past week, we met with our stakeholders and discussed the map to use
- It was decided to use the map with the surgery rooms as this is where the patients will most likely want to know where to go
- Our next phase is to test the map quality
- We will wrap up testing our map with the focus group and get input on it
- We will continue to be mindful of the quality of the map, and make sure that the UI UX is not compromised
- Also add any additional manual/automated tests to make sure that our app did not break (regression testing)
- We've made good progress and we are optimistic this will be a good feature once implemented

### Standup Notes
#### Yasser Alnader
- Continued reaching out to stakeholders to get input on the app as well as the usability of the map. There are no impediments and I plan to wrap up the map outreach and help the team more.
 
#### Ranbir Brar
- Began testing the zoomable feature on an image locally to see how it can be transferred to the map that we will be using. There are no impediments and I plan to continue working towards a prototype of the map. 

#### Jason You
- I worked on finding the exact map of the Children’s Hospital of Eastern Ontario (CHEO) based on stakeholder feedback. There are no impediments and I will work closely with Ranbir to get the map integrated in our app and hopefully have a pull request by the next weekly update. Below is the map we will be using:
<img width="918" alt="image" src="https://github.com/ranbir-brar/SEG4105_Project/assets/43392863/ac782744-d576-4ad4-9436-3e887845d30c">


## **Saturday November 18 @ 7:00 PM**
- **Duration**: 30 minutes
### Weekly Hill Chart
<img width="1131" alt="image" src="https://github.com/ranbir-brar/SEG4105_Project/assets/43392863/791a1193-63b5-434c-80f3-bca8518ab9f8">

### Pull Request Status
- Number of requests past week: **0**
- We are currently in the process of integrating the feature, we will have a pull request next week

### Meeting Minutes
- Over the past week, we've been wrapping up the pilot study and finished the `find map` and `test map quality` tasks
- We began implementing the feature and so far it is promising
- it integrates well with the app and will be of good use for future customers
- We will continue testing and enhance usability of the feature before creating a pull request
- We are confident that we'll be able to wrap up by the end of the shape up cycle

<img width="284" alt="image" src="https://github.com/ranbir-brar/SEG4105_Project/assets/43392863/d3d5eb2d-4d5c-4fe2-b961-c41ddc02f5d6">

https://github.com/ranbir-brar/SEG4105_Project/assets/43392863/31965a65-ef76-4050-8b95-258db42d0c30

### Standup Notes
#### Yasser Alnader
- I wrapped up testing the map quality and reaching out to users for feedback. The next task I'll help with is integration of the feature into our app. There are no impediments that I am facing.
 
#### Ranbir Brar
- I continued testing the zoomable feature on an image locally to see how it can be transferred to the map that we will be using. There are no impediments and I plan to continue working towards a prototype of the map. 

#### Jason You
- I worked on helping the team implement the zoom in and zoom out functionality of the map. There are no impediments and I plan to continue testing and refining the feature. I am hoping to have a pull request by next week.

## **Saturday November 25 @ 7:00 PM**
- **Duration**: 30 minutes
### Weekly Hill Chart
<img width="800" alt="image" src="https://github.com/ranbir-brar/SEG4105_Project/assets/43392863/53487c91-66b4-435a-be8f-f1d51328c0b1">

### Pull Request Status
- Number of requests past week: **1**
<img width="1508" alt="image" src="https://github.com/ranbir-brar/SEG4105_Project/assets/43392863/6797c95b-e128-426c-ace3-d9629505d5d2">

- We finalized the feature and created a pull request to be merged into our development branch

### Meeting Minutes
- We've now successfully completed our scope of the project
- Our 6 week cycle has now come to a close with us completing the desired feature
- We won't be merging this yet because our client still needs to verify it
- We plan to pass this onto the next cohort of students who will be taking over our project
- The map has been thoroughly tested for both usability and making sure that there weren't any bugs introduced

<img width="222" alt="image" src="https://github.com/ranbir-brar/SEG4105_Project/assets/43392863/057f2120-60eb-4959-a3d5-e3e20f08367c">


https://github.com/ranbir-brar/SEG4105_Project/assets/43392863/cdd04fa4-e3ee-4e5e-ae74-e75f50a8b463

### Standup Notes
#### Yasser Alnader
- I wholeheartedly wrapped up client outreach and making sure that we met the client's needs. No impediments and I've completed all required work. 
 
#### Ranbir Brar
- I continued testing the zoomable feature on an image locally to see how it can be transferred to the map that we will be using. Additionally, I enthusiastically did the regression testing to ensure no breaking changes to the app! No impediments and I've completed all required work. 

#### Jason You
- I worked on creating the pull request and making sure that the feature was well integrated with our map.  No impediments and I've completed all required work. 



