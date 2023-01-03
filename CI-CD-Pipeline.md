# Introduction

This section of the wiki gives a high level explanation of the CI-CD pipeline for DD-CMS.


## Feature development

New features or bug fixes are developed on branches of [main](https://github.com/GSS-Cogs/dd-cms)

When features are completed the developer(s) create a pull request which has two quality assurance steps:

- Jenkins runs the BDD and Unit tests on the branch
- The code and behaviour are reviewed by developers.

Additionally designer or product owner may review the feature.

When the branch has  

## Chart Builder

The Chart Builder add-on for Volto is not managed by the CI-CD pipeline. 

Releases of Chart Builder are created in its [repo](https://github.com/GSS-Cogs/chart-builder/tags).

For DD-CMS to reference a particular release of Chart Builder 

