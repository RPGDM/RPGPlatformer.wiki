# THIS IS RPGDM GIT WORKFLOW PAGE

## After taking a task into sprint and self-assigning you need:
1. Update your branch to up to date
2. Сreate a new branch and name it according to the 
[branch naming strategy](https://github.com/RPGDM/RPGPlatformer/wiki/Branch-naming-strategy)
## After you end your task and pushed all changes to remote:
1. Switch branch to develop and update her 
2. Return back to your branch
3. Rebase on develop('git rebase develop')
4. Fix all merge conflicts  
4.1. If some changes added -> commit and push
5. Create PR to develop  
5.1. Assign yourself  
5.2. Add reviwers  
5.3. Put label  
5.4. Name it the same as your branch
6. Squash and merge(another type of merging PR in github) your PR  
  
  
## Helpful:  
[Git flow workflow](https://www.atlassian.com/ru/git/tutorials/comparing-workflows/gitflow-workflow)