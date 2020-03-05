# Session 05

## Information of system

|   |Value|Query|
|---|---|---|
|Average CPU load|1%|digitalocean.com|
|Average response time |London: 20 ms|bitcatcha.com|
|Number of users|9567|`SELECT MAX(user_id) FROM users;`|
|Number of average followers |32.96|`SELECT AVG(total) FROM (SELECT whom_id AS total FROM followers GROUP BY who_id);`|

_05-03-2020 1:27 PM_