# Vigmo

This project aims to realize an activity and events dashboard for all teachers in the Information Technology department.
During the initial interview with the client, the requirements were discussed. The main goal was to create a displayable interface to put on the big screens hanging all over the IT Department. The clients wanted to display Images, Text, RSS Feeds and PowerPoints. Amongst the displayable content, there also had to be an option to enter the availability of each teacher.

The entire project had to run on a REST API developed in Java Spring.
For the front-end the developers were free to pick a framework or language of choice. They picked the React-Admin framework, based on React. The framework allows for easy CRUD actions on REST endpoints.
The dashboard front-end is inserted before the Admin framework using React-Router, the dashboard can be run using a single URL and does all the authentication and data refreshing on its own. Therefore the project has two authentication endpoints, namely to automate authentication for the displays. 

---

This installation guide will show you how to install everything in order to run the NHL-S-Vigmo project. On the right side there is an index of all the steps that have to be followed, starting with the server configuration.

* [Server Configuration](/NHL-S-Vigmo/docs/wiki/Server-Configuration)
* [Running the API](/NHL-S-Vigmo/docs/wiki/Run-the-api)
* [Front-end Setup](/NHL-S-Vigmo/docs/wiki/Setup-Admin-Panel-&-Screen-View)