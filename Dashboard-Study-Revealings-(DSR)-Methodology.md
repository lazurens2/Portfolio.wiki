![DSR+P](https://user-images.githubusercontent.com/48279474/54601874-6edf4880-4a40-11e9-9d92-485ca34e82ec.png)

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

### Revealings:
Revealings pages give the most **sandy** information with lots of tabular data and should ultimately lead to action. It’s where a data scientist can spend a lot of time sorting and filtering through the details.
#### Guidance:
* Give the most sandy information possible
* Add the ability to view absolutely every detail needed to take action
* Add Maximum filtering possibility (Straight Filters, Hierarchical Filters, Conditional Filters)
## Regarding DSR+P Method:
It’s important to note that **DSR is not a linear process**. Data Scientists can navigate across pages at anytime as the entire application becomes critical to the cognition stage of perception, but ultimately the app leads to taking developemental action and action leads to coming back to the app to check in on the new current facts and starting the cycle over again.

Guiding Predictive Analytics through the process from broad to small, from general statuses to specific details, helps with bottom-up perception. The application a Data Scientist Builds with DSR will guide him/her to answer his questions about the data in the process of predictive modeling. 

Observations will be technicaly heavily with much sense to the data scientist and less sense to the final user.
To enable the end user to understand the outputs of the predictive modeling stage, another simplified version is needed for Presentation.

### Presentation

The DSR+P Framework expect that the end user does not understand technical and statistical terms a data scientist use to design his/her experiments. For this very reason, a supplementary step of simplification is needed to translate the findings in a simplified manner to the end user, so the end user do less effort to absorb the presented content.

Simplification is based on two key factors (Language and Examples) : 
* Language : I don't mean by "language" to chose a language to speak with such as English or French, ... we should speak the language of the end user, or at least we share with the end user a language that we agree both to speak with for the presentation.

What I mean by Language is the use of a sublanguage that is Conversational, less formal and doesn't involve much buzz words and industry related terms, this will make sentences easy to digest and keeps the end user user focused on the findings and delivery rather than devining what term means, and what it is used for in the current presentation.

* Examples : The use of a conversational language makes the communication less complicated (Simple), yes to make things more persuasive and look more accurate, instead of using hypothesis and imperical explanations, it's really perfect in the eyes and mind of the end user to see a real example closely related to his/her indutry (Retail, Finance, Banking, HR...) and more precisely, examples that better describes his role (CEO, Marketing Manager, ...) This type of examples with a conversational language will make the presentation smooth, persuasive and less ambiguis to the end user, for instance he/she will be so much encouraged to contribute with new ideas that inspires the data scientist in the process of Predictive Modeling, and will lead to converge to high quality liverables in the end.

#### Guidance
* Another separate application or selected number of pages from the original app designed for Predictive Modeling
* Assist results with light Notebooks
* Use Storytelling with selected key examples

#Is DSR+P Replacing Interactive programming ?
No, DSR+P is a Method to shape the process of Predictive Modeling. Interactive Programming is for "Programmers" there is less "interactivity" to the end user, even when presenting findings in the form of Notebooks, the end user would scroll vertically with no interaction reading comments between the lines of code and mark down explanations ! 
DSR+P, is a method that will push away the two guys, The Data scientist will quickly and accuretly analyse the data with less Programming involved, especially for usual visualizations. More capability to apply multiple filters and identify extreme cases and frequent cases.

Notebooks, will be used when a Visualization tool do not provide heavy statistical calculations or Machine Learning Modeling.
DSR+P Helps at the begining and in the end of the process, and reduces the Codability of Predictive modeling to the middle of the process, and again we show the predictions using the **P** concept.

### Notebooks Limitations to implement DSR+P: 
* Not modular
* Not Scalable
* Gets heavier and slower with the evolution of data and code
* Code should be used to create complex specific visuals
* Complicated libraries like ggplot2 and pyplot to create casual local visuals
* Debugging time for visualization
* No or less interactivity