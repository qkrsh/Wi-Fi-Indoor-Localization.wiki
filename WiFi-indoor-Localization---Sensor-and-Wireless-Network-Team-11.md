9 week
Select approaches
The given approach is Fingerprinting and Geometric approach
Select Fingerprinting through a meeting
Fingerprinting is an approach that stores signal strength combinations received from APs for each location and determines their location based on the values stored at a specific location
Geometric approaches generate a mathematical model of signal propagation properties, where devices use this model to triangulate/multiple/triangulate positions using measurements
Fingerprinting is an easy way to collect data when working on a team project because it is easy to implement and users can contribute to data and build data
App planning - Map
The most intuitive application for the user to use the location identification function is the map
We decided to make an app based on the map provided by the professor
10 week
Role Distribution

Distributing roles of PM, PL, Developer and DA is likely to be necessary to carry out projects efficiently
PL: 안해빈 is responsible for collecting, processing and developing resources for app development
Developer: 김동민 is responsible for detailed code analysis, code writing, and overall development
DA: 박재석 is responsible for app analysis, data collection and processing
PM: 조현서 is responsible for overall code analysis, leading and organizing meetings
Discuss how to implement the app

Discuss how users will collect data and show features to users
Data is determined by storing it on own's device without using a separate database
Because team projects require data collection from individual devices and measurement of accuracy, consideration is given for a short project duration
Since the database can be utilized for future app expansion, the current development phase decides to store it on the device
11 week
Selection of open source
Analyze the open sources that you have studied and decide to use the open sources that you think are best suited to
https://github.com/SensorsTeam3/wifi-indoor-sensing
App UI/UX Conference
The UI/UX that users experience before using the function is important, so we decide on the UI/UX based on the reference we have researched
12 week
Map schematic & classroom timetable added
As the supply and demand of drawings becomes difficult, it is impossible to produce apps considering UI
From the idea of checking the timetable attached to each room using a smartphone, it is decided to add a timetable for each room
Map modeling and class schedule supply and demand
Start development
Start developing apps using open source and temporary data
Temporary data collection
In order to collect and utilize data from real apps, we decided to collect data with a demo app based on open source
13 week
Conducting a test with temporary data
Compare algorithms based on test results
Ensure WKNN algorithms are most accurate
When checking the location, there are several points with relatively high similarity, and in this case, the location estimation error is small only when the K value is increased relatively and the average is calculated, so the test is carried out while raising the K value