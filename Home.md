# Welcome to the CQRS_Study_Project!

This project was created when I still haven't worked with events professionaly, than, at that time I've decided create this project for studying some technologies and make a start point using those approaches.

**This application is for a like button functionality.**

**I know I should implement tests, but it was a study project with another purpose.**

**As I've used Entity Framework to relational DB, it's easy to change for running into SQLServer. If you need some help for doing it, contact-me.**

## Project Details
Contextualizing details, below is a simple diagram to explain a bit what's implemented:

![](https://github.com/dynagita/CQRS_Study_Project/blob/WikiImages/projectContext.png)
### WritableRESTAPI
WritableRESTAPI is a REST API responsible for persist data into relational database and command that event to RabbitMQ.

### RestAPIDbQueryUpdate
RestAPIDBQUeryUpdate is a service responsible for updating MongoDB database, then, this project is responsible for consuming an event from RabbitMQ and persist it into a MongoDB database.

### GraphQLAPI
GraphQLAPI is a Graph QL API implemented for reading the NoSQL Database for end user.


### Running Applications
Running this project is a quite simple, you only needs:
* Ensure you have already installed docker and docker-compose
* Clone main branch
* Access your favorite command line editor
* Access cloned directory:
<pre>
  <code>
cd PATH_TO_CLONED_DIRECTORY
  </code>
</pre>
* Execute:
<pre>
  <code>
docker-compose up
  </code>
</pre>

### Discussion

If you'd like to discuss a lit bit more about this project I'll be glad if you get in touch with me for present project in person and get some new ideas for getting knowledge.
Then, be free to contact me at dynagita@gmail.com and let's discuss about it!

### Social
<ul>
  <li><a href="https://www.linkedin.com/in/daniel-yanagita-88860770/" target="_blank">Linked In</a></li>
  <li><a href="https://twitter.com/Daniel_Yanagita" target="_blank">Twitter</a></li>
</ul>