# Introduction

This section of the wiki gives a high level explanation of the CI-CD pipeline for DD-CMS.


## Feature development

New features or bug fixes are developed on branches of [main](https://github.com/GSS-Cogs/dd-cms)

When features are completed the developer create a pull request (PR) for the feature to be merged onto main.

Before the code can be merged there are two quality assurance (QA) steps:

- Jenkins automatically runs the BDD and Unit tests on the branch
- The code and behaviour of the feature must be reviewed and approved (usually by other developers on the team)

Additionally the UI/UX designer and/or product owner may review the feature.

When the feature has passed QA the developer can then merge the feature onto main.

Once the feature branch has been merged onto main the CMS will be built and deployed into the staging environment(s).

## CMS Releases

When a [tagged release](https://github.com/GSS-Cogs/dd-cms/tags)of the CMS is created Jenkins will deploy the release to the production environment(s).  

## Chart Builder

The Chart Builder add-on for Volto is not managed by the CI-CD pipeline. 

Releases of Chart Builder are created in its [repo](https://github.com/GSS-Cogs/chart-builder/tags).

For DD-CMS to reference a particular release of Chart Builder 

