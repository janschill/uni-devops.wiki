# Session 05

## Information of system

|   |Value|Query|
|---|---|---|
|Average CPU load|1%|digitalocean.com|
|Average response time |London: 20 ms|bitcatcha.com|
|Number of users|9567|`SELECT MAX(user_id) FROM users;`|
|Number of average followers |3.2|`SELECT AVG(total) as `Average no. of follower` FROM (SELECT who_id, count(who_id) as total FROM followers GROUP BY who_id);`|

_05-03-2020 1:27 PM_