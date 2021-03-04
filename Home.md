# Welcome to the CQRS_Study_Project!

This project was firstely created to satisfy my personal purpose of studying some new technologies I still haven't opportunity to work with in professional life.
Then, I decided to create this project to use all those technology.
I decided to implement a CQRS, because is a powerfull architecterual pattern to work with nowadays.

**This application is for a like button functionality.**

**I know I should implement tests, but it was a study project with another purpose.**

**As I've used Entity Framework to relational DB, it's easy to change for running into SQLServer. If you need some help for doing it, contact-me.**

## Project Details
Contextualizing details, below is a simple diagram to explain a bit what's implemented:

![](https://github.com/dynagita/CQRS_Study_Project/blob/WikiImages/projectContext.png)
### WritableRESTAPI
WritableRESTAPI is a REST API responsible for persist data into Relational database and send the update to rabbit queue.
#### Running Code
<ol>
   <li>Open file <b>WritableRESTAPI/appsettings.json</b>, set database and queue configuration;
<pre><code>{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "WritableDbContext": "Server=MySqlSERVER;Database=DatabaseName;User Id=MySqlUser;Password=MySqlPassword;port=MySqlPort"
  },
  "RabbitConfig": {
    "Connection": "Rabbit_MQueue_Connection_String",
    "QueueName": "QueryDBUpdate",
    "Durable": "true",
    "Exclusive": "false",
    "AutoDelete": "false"
  }
}
</code></pre>
</li>
   <li>Access Nuget Package Console and type: <b>Update-Database</b> for creating MySql database
   <li>Compile and run.</li>
   <li>
     Docker
     <ol>
        <li>With prompt opened at CQRS_Study_Project folder type <b>docker build -f "dockerfile.wrt" . -t writable:latest</b></li>
        <li>With build done, type <b>docker run -it -d -p 8080:80 writable:latest</b></li>
        <li>Access API at http://localhost:8080/swagger</li>
     </ol>
   </li>
</ol>

### RestAPIDbQueryUpdate
RestAPIDBQUeryUpdate is a REST API responsible for updating MongoDB database. I've decided to create the component as a REST API for getting easier to monitoring component helth and other maintenance checks. It's important to know that for starting Queue Consumer, it's necessary to Invoke Queue Consumer End Point.  
**Note: Helth and maintenance end-points were not implemented at this sample, it was just a project decision.**
#### Running Code
<ol>
   <li>Open file <b>RestAPIDbQueryUpdate/appsettings.json</b>, set database and queue configuration;
<pre><code>{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "DbContext": {
    "ConnectionString": "MongoDB_Connection_String",
    "DatabaseName": "GraphQLAPI"
  },
  "ComponentQueue": {
    "Connection": "Rabbit_MQueue_Connection_String",
    "QueueName": "QueryDBUpdate",
    "Durable": "true",
    "Exclusive": "false",
    "AutoDelete": "false"
  }
}
</code></pre>
</li>
   <li>Compile and run.</li>
   <li>
     Docker
     <ol>
        <li>With prompt opened at CQRS_Study_Project folder type <b>docker build -f “dockerfile.upd” . -t updatable:latest</b></li>
        <li>With build done, type <b>docker run -it -d -p 8081:80 updatable:latest</b></li>
        <li>Access API at http://localhost:8081/swagger</li>
     </ol>
   </li>
</ol>

### GraphQLAPI
GraphQLAPI is a Graph QL API implemented for reading the NoSQL Database for end user.
#### Running Code
<ol>
   <li>Open file <b>GraphQLAPI/appsettings.json</b>, set database configuration;
<pre><code>{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "GraphQLAPIContext": {
    "ConnectionString": "MongoDB_Connection_String",
    "DatabaseName": "GraphQLAPI"
  }
}
</code></pre>
</li>
   <li>Compile and run.</li>
   <li>
     Docker
     <ol>
        <li>With prompt opened at CQRS_Study_Project folder type <b>docker build -f “dockerfile.gql” . -t queryapp:latest</b></li>
        <li>With build done, type <b>docker run -it -d -p 8082:80 queryapp:latest</b></li>
        <li>Access GraphQL at http://localhost:8082/ui/playground</li>
     </ol>
   </li>
</ol>


### Discussion

If you'd like to discuss a lit bit more about this project I'll be glad if you get in touch with me for present project in person and get some new ideas for getting knowledge.
Then, be free to contact me at dynagita@gmail.com and let's discuss about it!

### Social
<ul>
  <li><a href="https://www.linkedin.com/in/daniel-yanagita-88860770/" target="_blank">Linked In</a></li>
  <li><a href="https://twitter.com/Daniel_Yanagita" target="_blank">Twitter</a></li>
</ul>