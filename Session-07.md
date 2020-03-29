# Session 07

## 1) Refactoring for Clean Subsystem Interfaces

## 2) Enhance your CI Pipelines with at least two static analysis tools

We introduced two static code analysis tools.

1. [Rubocop](https://github.com/rubocop-hq/rubocop)
2. [RubyCritic](https://github.com/whitesmith/rubycritic)

Rubocop is a static code analyzer and formatter, based on the community Ruby style guide. [https://docs.rubocop.org](https://docs.rubocop.org).
It notes differences in the formatting to the community Ruby style guide. Added to the pipeline it will make the check fail, ensuring an evenly formatted code base. On top of that it also analyses to a limited degree certain code smells, like writing long method bodies.

RubyCritic is a code quality reporter. It uses a set of tools like [Reek](https://github.com/troessner/reek), [Flay](https://github.com/seattlerb/flay) and [Flog](https://github.com/seattlerb/flog). With all the results from those tools, it then generates a report that can viewed in an HTML file. It also evaluates a score from the complete code base. This score can be used to map the code quality over time. This score is not yet elevated other than not allowing score below a set threshold in our pipelines.

## 3) Software Maintenance

This week we had to fix a few issues that we were having with a monitoring. Because we refactored to `docker-compose` we changed a lot of container names and paths, which were not correctly used in the monitoring set up.
