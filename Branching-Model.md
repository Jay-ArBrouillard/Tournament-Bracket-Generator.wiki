# The main branches 

At the core, the development model is greatly inspired by existing models out there. The central repo holds two main branches with an infinite lifetime:
* **master**
* **develop**
* **staging**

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