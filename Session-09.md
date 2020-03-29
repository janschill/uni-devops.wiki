# Session 09

## Start Monitoring Each Others SLA

We implemented our own Gem called Stalker. It can be configured to hit multiple website in a given frequency. This allows us to deploy it to our server and then run it. It requests to the give websites and logs the returned HTTP status code and the response time. These log files will allow us to verify the stated SLA of any given team. It also allows us to ensure that we are holding up to our SLA.

## Pen Test Your System

When testing our system we found out that:

1. Sanitization of inputs not done
2. Password checks in login was done wrongly

## Test the Security of Your Monitored Team
Found vulnerabilities during penetration testing of http://46.101.119.181:11501/ and http://46.101.119.181:11501/api
- Verbose error messages

Server errors produce very verbose error messages which may reveal sensitive information about the structure of the application.

- Metrics endpoint exposed

The metrics endpoint is exposed to the public, allowing anyone to collect the monitoring information about the app.

- API is not checking the Authorization Header

The API does not check the authorization header, allowing anyone to make requests to the api. This is a problem since we can post messages on behalf of all users without any password: `requests.post("http://46.101.119.181:11501/api/msgs/abc", data=json.dumps({"content": "I don't have the password"}),
 headers=HEADERS)`

- Elastic / Kibana credentials in plaintext
`http://elastic:wpv47zN8@134.209.245.96:9200`
`http://134.209.245.96:5601/`
The credentials for Elastisearch are stored in plaintext in the repository, allowing anyone to log into Kibana and look at the system logs.

