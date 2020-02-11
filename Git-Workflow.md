# Workflow (Git for developing)
### Gitflow but simplified
How Gitflow works is explained below, but these should be the steps for actual development:
1) When adding a new bit of code you create a new branch, where 'feature_branch' is whatever you want to call the new branch.

```
git pull
git checkout develop
git checkout -b feature_branch
```

2) __CODE__  on your new branch.

3) When your coding is done, this new branch gets merged with develop and pushed to origin.

```
git checkout develop
git merge feature_branch
git push origin develop
```
### Gitflow explained
A tutorial can be found [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow), but it will be condensed and simplified below.

Essentially there will always be a __master__ branch and a __develop__ branch. ![gitflow](https://user-images.githubusercontent.com/32682045/73830043-de4a5c00-47fb-11ea-99cf-8acac90d77e5.png)

When adding code (developing a new feature), a new branch is taken from the __develop__ branch. When the feature/new code is finished, this new branch gets merged back into __develop__. There is no direct interaction with the __master__ branch. ![gitflow_2](https://user-images.githubusercontent.com/32682045/73830294-54e75980-47fc-11ea-9eca-ce3c86eae0bb.png)

When appropriate, the __develop__ branch will be merged with __master__. This will trigger the CI pipeline. Merging into master will require some sort of code approval from other team members. For example, if one wanted to add a 'lasers' feature: 

![gitflow_3](https://user-images.githubusercontent.com/32682045/73830556-c6270c80-47fc-11ea-80fc-d17a9a58c2b3.png)
 

