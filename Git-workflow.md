# THIS IS RPGDM GIT WORKFLOW PAGE

## After taking a task into sprint and self-assigning you need:
1. Update your branch to up to date
2. Сreate a new branch and name it according to the branch naming strategy
> Branch naming strategy 
 > 1. feature branch  - **feature/RPGDM-{_task number_}-{_task summary_}**
 > 2. bug branch  - **bug/RPGDM-{_bug number_}-{_bug solution_}**  
>> Example:  
 >> 1. feature/RPGDM-10-circle-ci-integration
 >> 2. bug/RPGDM-33-endless-falling-fixed  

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
6. Squash and merge(another type of merging pr in github) ypur PR
