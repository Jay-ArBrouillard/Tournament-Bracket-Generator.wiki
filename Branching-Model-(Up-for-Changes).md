# The main branches 

At the core, the development model is greatly inspired by existing models out there. The central repo holds two main branches with an infinite lifetime:
* **master**
* **develop**

The **master** branch at origin should be familiar to every Git user. Parallel to the **master** branch, another branch exists called **develop**.

We consider _origin/master_ to be the main branch where the source code of HEAD always reflects a production-ready state.

We consider _origin/develop_ to be the main branch where the source code of HEAD always reflects a state with the latest delivered development changes for the next release. Some would call this the “integration branch”. This is where any automatic nightly builds are built from.

When the source code in the develop branch reaches a stable point and is ready to be released, all of the changes should be merged back into **master** somehow and then tagged with a release number.

![](https://nvie.com/img/main-branches@2x.png)

# Supporting branches 
Next to the main branches master and develop, our development model uses a variety of supporting branches to aid parallel development between team members, ease tracking of features, prepare for production releases and to assist in quickly fixing live production problems. Unlike the main branches, these branches always have a limited life time, since they will be removed eventually.

The different types of branches we may use are:
* Feature branches
* Hotfix branches

## Feature branches 
* May branch off from: **develop**
* Must merge back into: **develop**
* Branch naming convention: anything except master, develop, staging, or hotfix-*

Feature branches are used to develop new features for the upcoming or a distant future release. The essence of a feature branch is that it exists as long as the feature is in development, but will eventually be merged back into develop (to definitely add the new feature to the upcoming release) or discarded (in case of a disappointing experiment).

![](https://nvie.com/img/fb@2x.png)

### Incorporating a finished feature on develop 
Finished features may be merged into the develop branch and then deleted.

![](https://nvie.com/img/merge-without-ff@2x.png)

## Hotfix branches 
* May branch off from: **master**
* Must merge back into: **develop** and **master**
* Branch naming convention: hotfix-*

Hotfix branches arise from the necessity to act immediately upon an undesired state of a live production version. When a critical bug in a production version must be resolved immediately, a hotfix branch may be branched off from the corresponding tag on the master branch that marks the production version.

The essence is that work of team members (on the develop branch) can continue, while another person is preparing a quick production fix.

![](https://nvie.com/img/hotfix-branches@2x.png)