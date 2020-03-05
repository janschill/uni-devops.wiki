# Session 05

## Information of system

|   |Result|Query|
|---|---|---|
|Average CPU load|1%|digitalocean.com|
|Average response time |London: 20 ms|bitcatcha.com|
|Number of users|9567|`SELECT MAX(user_id) FROM users;`|
|Number of average followers |24.02|`SELECT AVG(total) as `Average no. of followers` FROM (SELECT whom_id, count(whom_id) as total FROM followers GROUP BY whom_id);`|

_05-03-2020 1:27 PM_