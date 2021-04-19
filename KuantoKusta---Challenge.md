# KuantoKusta - Challenge


### Continuos integration

I've created all workflow on [travis-ci](https://www.travis-ci.com/) platform. This platform is a great tool and provides all environments to build an excellent app.

How mentioned, we have three steps of validation (Testers, linters and analyzers) and one step to build and publish a docker image.
The validation steps are parallel running and the build and publish step wait for validation to finished.

Here we have a simple and efficiently travis.ci file:

```yml
language: node_js
node_js:
  - 10

addons:
  sonarcloud:
    organization: "renanberto"
    token: ${sonarqubeToken}

cache:
  directories:
    - src/node_modules

jobs:
  include:
    - name: "Lint"
      script: make lint
    - name: "Unit"
      script: make test
    - name: "Sonar scanner"
      script: sonar-scanner

    - stage: build & publish
      name: "Docker build and publish"
      script:
        - make registry-login && make image && make push
      on:
        branch: master
```

[ This is the URL to access the dashboard on travis-ci.](https://www.travis-ci.com/github/renanberto/nodejs-demoapp)


### Sonarqube

As a tool to analyze, I choose the sonarqube.io. This platform is free for public projects and running in production mode.
[Here is URL to access the dashboard of project issues.](https://sonarcloud.io/dashboard?id=renanberto_nodejs-demoapp)


### Makefile

I did a few changes on makefile to docker login on public docker hub registry:

`make registry-login` 

## Plus changes:

I noticed that sonarqube have a few bugs. For it, in another branch I fix this issues:

Sonaqube: https://sonarcloud.io/dashboard?branch=fix-sonarqube-issues&id=renanberto_nodejs-demoapp

Branch: https://github.com/renanberto/nodejs-demoapp/tree/fix-sonarqube-issues


---
*KuantoKusta*