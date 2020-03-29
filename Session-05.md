# Session 05

## Information of system

|   |Result|Query|
|---|---|---|
|Average CPU load|1%|digitalocean.com|
|Average response time |London: 20 ms|bitcatcha.com|
|Number of users|9567|`SELECT MAX(user_id) FROM users;`|
|Number of average followers |24.02|`SELECT AVG(total) as `Average no. of followers` FROM (SELECT whom_id, count(whom_id) as total FROM followers GROUP BY whom_id);`|

_05-03-2020 1:27 PM_

## Software Maintenance

### Rake

Rake is a task runner in Ruby. It allows to write small repetitive tasks which can be executed from the command line. Examples would be: 

1. Creating a database
2. Seeding a database
3. Starting different servers
4. Generating files 

We introduced Rake to do exactly that. So we can set up our different environment with one command.

### UI

In this we fixed some small user interface issues. Form fields are formatted nicer.