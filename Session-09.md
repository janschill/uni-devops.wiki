# Session 09

## 1. Start Monitoring Each Others SLA

a

## 2. Pen Test Your System

## 3. Test the Security of Your Monitored Team
Found vulnerabilities during penetration testing of http://46.101.119.181:11501/ and http://46.101.119.181:11501/api
- Verbose error messages

Server errors produce very verbose error messages which may reveal sensitive information about the structure of the application.

- Metrics endpoint exposed

The metrics endpoint is exposed to the public, allowing anyone to collect the monitoring information about the app.

- API is not checking the Authorization Header

The API does not check the authorization header, allowing anyone to make requests to the api.
