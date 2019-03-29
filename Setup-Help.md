# Project Setup

## PREREQUISITES
* Clean DE org with My Domain set up
*     OR a fresh trailhead playground
* Dev hub enabled in your org
* Git installed and configured
* sfdx installed and configured

## Setting up SFDX
`Ctrl-Shift-P --> SFDX: Create Project with Manifest`

`Ctrl-Shift-P --> SFDX: Authorize an Org`

`Ctrl-Shift-P --> SFDX: Authorize a Dev Hub`

## Setting up Git
Initialize the git repo
Navigate to the terminal in VS Code

`git init`

`git remote add origin https://github.com/j-colson419/assignforce181210.git`

`git pull`

Checkout your branch

`Bottom left --> Select your branch`

## Adjusting Files
Remove Einstein, package permissions from admin profile (force-app/main/default/profiles/admin.profile-meta.xml):
* ManagePropositions
* ManageRecommendationStrategies
* Packaging2PromoteVersion
There may be more, depending on org types. To remove one, delete the whole xml element:

    `<userPermissions>

         <enabled>SOME_BOOLEAN</enabled>

         <name>PERMISSION_NAME</name>

    </userPermissions>`


## Deploying to your Org
Deploy metadata to the org, email templates first because reasons. Just trust me on this

`Right-click 'force-app/main/default/email' --> SFDX: Deploy Source to Org`

`Right-click 'manifest/package.xml' --> SFDX: Deploy Source in Manifest to Org`