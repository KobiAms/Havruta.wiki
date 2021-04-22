# Introduction Document Goals:  
in that document we are going to describe the architecture of our application. that documnet going to help us to better understand the needs of our system and to plan how were gonna build the required system.
---
# Main Goals:
 * Preparation of the code and classes based on our use cases.
 * Plannin the system correctly and in the most efficient way.
 * To show how our system going to work with UML Diagrams.
 * Understand the needs of our system.
 * Realizing preparation and turn the plans into code.
---
# UML Modeling
### Deployment Diagrams:  

![](https://i.imgur.com/TPlHFhB.png)

### Class Diagram:  

![](https://i.imgur.com/TXxJZAO.png) 
  
---
### Sequence Diagram:  

![](https://i.imgur.com/lGaFioh.png)

---
# Risk Assessment:  

| Risk | Brief Description | Risk Level |
| --- | ------------- | --------------------------|
| UI/UX | easy & simple use of the application | medium  | 
| Time limit | Complete all the requested features in Time | high | 
| Programing language | Develop group isn't familier with work environment| high | 
| Security | because we have sensetive information we need a secrured servers | high | 
| Syncing data speed | Retrieve data from both servers (App,Website) need to be fast | medium | 
| App DB | using firebase may cost money after reaching the limit of traffic | low |
| Website DB | Pulling existing articles from the Website server | high |


---
# Initial Test Planing  

 * Accessing the application from different mobile phones.  
 * Build prototype sketch and present it to the client.  
 * Check the reliability of the chat.
 * Check that unregistered users cannot comment or like posts.
 * Add new posts to the website data-base and make sure that the application refreshes according to it.
 * Check all different chat types (private , groups).
 * Check that Only reporters can comment in the Reporters Chat.
 * Check that all the admin functions are workin properly (banning people, removing comments).