# Session 06

## Add Monitoring to Your Systems

To start off we added some basic logging by attaching a middleware to our application boot file. This will write every access that is happening to a log file. This can then used to identify high frequency of requests or other interesting metrics.

TODO: add more information

## Software Maintenance

We took this forced software maintenance as a chance to re-think the way our system is built. Before it, the API and APP were contained into a single container. This kind of architecture is trouble maker because we would always need to shutdown the APP and the API in order to issue a new version for one of them. We thus have decided to issue two container for the APP and the API respectively. This way it is easier to deploy them and to fix an issue on the go if we ever have a problem

## Presentation

The presentation was used to show the GitHub repository with its project management and introduction to the code base and deployment pipelines.

