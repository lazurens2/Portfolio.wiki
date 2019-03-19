## Introduction
The Dashboard, Study, Revealings and Presentation (DSR+P) methodology is a foundation you can build all of your applications on while still having room to be creative and learn the different areas of the data. In a nutshell you lead with a Dashboard page, followed by Study pages, and finish with Revealings pages. The system works on a few levels but to understand some of why it works we have to discuss how people interact with computers and how we perceive information.

## Human Computer Interaction
In the 1940s computers were used for military and scientific purposes. Their interfaces were enigmatic and users needed heavy trainings to understand how to operate them correctly, let alone how to get information from them.

Moving forward to desktop computers of the 1980s & 90s when graphical user interfaces was a great idea to remove the enigmatic level of computers and began to lower the barrier to entry for average people with less or no technical background could use computers for ordinary tasks. 

This was the real beginning of the field of Human Computer Interaction (HCI). HCI practitioners study how people (or users) interact with computers. Today there are computers everywhere (ATMs, train stations, smartphones, video games, etc.) which require very little to no training at all. All of these devices are the results of years of HCI research for both designers and developers on how to make great experiences. The universal purpose of Computers is to help us complete tasks. There is a transfer of information between the person and the computer that leads to action.

Early models of this exchange had people thinking just like machines. Input, Processing, Output. We would get information (input), we process it, and then we would output something. Very mechanical. While this is close to how we operate a better model was created by Claude Shannon the “father of information theory.”

## DSR
So how does one begin to incorporate these ideas with DSR and build an application? Let's start with the Dashboard page.

### Dashboard
The Dashboard page gives the most important information and has the least amount of interactivity (clicking). It is mostly to help data scientists scan for status updates and macro changes. If the data scientist have only a minute or two to get the overall status of the business predictive modeling this is where they would do it to see the big picture of the raw data. It’s a starting off point, like a table of contents -you get an idea of what is available and then head off to other parts of the application based on what you have see here.

#### Guidance:
* Keep the information general and high level
* Just a few KPIs (not 25)
* Give a few basic filtering options but not many
* Have a hierarchy to your information to make scanning easy
* The most important information should be larger than your least important information.
 
### Study
Analysis pages are more interactive, they help the data scientist explore their data and look for answers to questions they may have formed on the dashboard page. Study pages are where you come to spend more time and interact with the application on a deeper level to explore the data. Typically each page has a part of the business and thus, and part of the raw data it is exploring or a specific technical objective **(such as a page just for Comparative Analysis)**.

#### Guidance:
* Put in additional filters/list boxes
* Regroup information so an entire page is about a particular theme or topic
* Pages can scroll vertically but not so long pages (the boring stuff of notebooks)
* Introduce more charts and tables

![DSR+P](https://user-images.githubusercontent.com/48279474/54601874-6edf4880-4a40-11e9-9d92-485ca34e82ec.png)

### Notebooks Limitations to implement DSR+P: 
* Not modular
* Not Scalable
* Gets heavier and slower with the evolution of data and code
* Code should be used to create complex specific visuals
* Complicated libraries like ggplot2 and pyplot to create casual local visuals
* Debugging time for visualization
* No or less interactivity