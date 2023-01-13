# Introduction

This section of the wiki gives a high level explanation of the CI-CD pipeline for DD-CMS.


## CMS feature development

New features or bug fixes are developed on branches of [main](https://github.com/GSS-Cogs/dd-cms)

When features are completed the developer creates a pull request for the feature to be merged onto main.

For the pull request to be accepted it must pass two quality assurance steps:

- Jenkins automatically runs the BDD and Unit tests on the branch
- The code and behaviour of the feature must be reviewed and approved (usually by other developers on the team)

Additionally the UI/UX designer and/or product owner may review the feature.

When the feature has passed QA the developer can then merge the feature onto main.

Once the feature branch has been merged onto main the CMS will be built and deployed into the staging environment(s).

## User Acceptance Testing step?


## CMS Releases

When a [tagged release](https://github.com/GSS-Cogs/dd-cms/tags) of the CMS is created Google Cloud Build will automatically new **release** images for plone and volto.

When a commit is made to the CMS repo Google Cloud Build will automatically build new **staging** images for plone and volto.

Both build jobs also update the corresponding kubernetes [deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) resource (for both plone and volto) in their respective clusters. The "reloader" service running in the clusters then update the plone and volto pods (servers) to use the new image.

## Chart Builder feature development

The Chart Builder add-on for Volto is not managed by the CI-CD pipeline. However we use a standard git workflow of creating feature branches, review, approval and merge on to main. 


## Chart Builder releases

Chart Builder is released by creating a [tagged release](https://github.com/GSS-Cogs/chart-builder/tags).

We release the `library` branch of Chart Builder rather than `main`. The library branch has its dependencies configured to avoid clashes with Volto dependencies. 

Prior to creating the release of the library branch then we need first to merge `main` into `library`.

There are no automated build or deployment steps invoked when merging features onto main or releasing chart builder. 

Instead, a reference to the required chart builder version is configured in the `mrs.developer.json` configuration file in the root of the Volto source code. 

Here the value for the `tag` property should be updated to the required version of Chart Builder. This code change is then committed to the `dd-cms` repo prior to the CMS release process outlined above. 




