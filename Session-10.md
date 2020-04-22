## Task

* create a high-available setup with hot and standby server for your MiniTwit, or you don't need to replicate the load balancer too; suffices to replicate your server
* create a Docker Swarm cluster for your MiniTwit in which all components run as services.

In both cases implement a rolling update strategy to your build chain.

## Load Balancing

We decided to go with the native Load Balancer integration provided by DigitalOcean. In the DigitalOcean projects window a Load Balancer can be added as easy as creating a new Droplet.
Once created it needs at least two Droplets to evenly distribute the incoming traffic.
Using SQLite with this infrastructure would make the synchronization of the data difficult. This is why we decided to introduce a [DigitalOcean Database Cluster](https://www.digitalocean.com/docs/databases/). A Cluster can also just as easily created in the DigitalOcean backend.
DigitalOcean supports three different database engines on their managed databases: MySQL, PostgresSQL and Redis. We decided to use MySQL because we have had the most experience with this engine, which would make the migration the easiest for us, so we can focus on the new concepts of scaling an application and database instead of learning a new database engine.
In order to use MySQL in this managed Database setup, we had to migrate our data from the SQLite database file to the new cluster and also make sure the application and API can use a MySQL database. **TODO:** @Frederik please talk about this here.
Changing the database from SQLite to MySQL was no problem, because we were already using an object-relational mapping (ORM) called Sequel. This allowed us to use the new database with the change of a couple of lines in our database application configuration.

# Effect of the load balancing
Since we now have two droplet on which our app and api are hosted, we have reduce our down time on deployment to zero. Indeed, Deployment will first shut down a first droplet, which will make the load balancer redirect traffic on the other. When the first one has been deployed, the second is shutdown and traffic is redirected to the first one. This way users can use and navigate the website without even noticing deployment. 