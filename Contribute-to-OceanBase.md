# OceanBase Contributing Guideline

OceanBase welcomes any type of contribution to the community; Contributing to OceanBase doesn't just mean writing code. Helping new users on the Dingtalk group, Slack group or StackOverflow, testing releases and improving document are also welcome.  if you are interested in contributing code to OceanBase, I hope you can follow the following steps before writing code:

## Preparing to contribute code changes

Suggest new contributors spend a little time on the Developer Guide of OceanBase:

   * [How to compile?](https://github.com/oceanbase/oceanbase/wiki/Compile)
   * [How to setup IDE?](https://github.com/oceanbase/oceanbase/wiki/Set_IDE)
   * [How to deploy?](https://github.com/oceanbase/oceanbase/wiki/Deploy)
   * [How to deploy with docker?](https://github.com/oceanbase/oceanbase/wiki/Deploy_with_Docker)
   * [How to debug?](https://github.com/oceanbase/oceanbase/wiki/Debug)
   * [How to run tests?](https://github.com/oceanbase/oceanbase/wiki/Test)

## Find one suitable issue

There are a lot of issues which are related to some errors of document, comments, logging and some other error messages, suggest new contributors start to work with this kind of issues.

* Find [good first issue](https://github.com/oceanbase/oceanbase/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22) from github.
* If there is no a suitable issue, you can create a new issue.
If you find one suitable issue, please answer `/assign` to assign this issue to yourself in the issue topic and add `developing` tag, which means this issue is being developed.

## Contributing code changes

Here is an example under CentOS 7.

### 1. Fork OceanBase Repository

1.  Visit [OceanBase GitHub](https://github.com/oceanbase/oceanbase).
2.  Press Fork button to fork one branch for being developed. 

### 2. Config local environment

```
working_dir=$HOME/workspace # define the working directory
user={GitHub account} # please make sure the user's name is same as GitHub account
```

### 3. git clone the code

```
mkdir -p $working_dir
cd $working_dir
git clone git@github.com:$user/oceanbase.git
# Or: git clone https://github.com/$user/oceanbase

# add upstream branch
cd $working_dir/oceanbase
git remote add upstream git@github.com:oceanbase/oceanbase.git
# or: git remote add upstream https://github.com/oceanbase/oceanbase

# set no_push for upstream branch
git remote set-url --push upstream no_push

# check upstream works fine
git remote -v
```

### 4. create new branch

```
# checkout local master 
new_branch_name={issue_xxx} # define branch's name，suggest the branch's name is issue+id
cd $working_dir/oceanbase
git fetch upstream
git checkout master
git rebase upstream/master
git checkout -b $new_branch_name
```

### 5. developing

Finish all developing tasks in the new branch, including finish testing tasks.

### 6. submit changes to contributor's branch

```
# check local status
git status

# add files to be submit
# Directly add all changes by `git add .`
git add <file> ... 
# In order to make the pull request automatically related to the issue, 
# suggest the commit message contains "fixed #{issueid}", {issueid} is the issue id. 
git commit -m "fixed #xxxx: update the xx"

# Sync upstream before push
git fetch upstream
git rebase upstream/master
git push -u origin $new_branch_name
```

### 7. create Pull Request
1.  Visit contributor's Fork repository
2.  Press the `Compare & pull request` button beside the {new_branch_name}  to create one Pull Request. 

### 8. Sign CLA aggreement
Sign [Contributor License Agreement (CLA)](https://cla-assistant.io/oceanbase/oceanbase);
The workflow can't be go further untill contributor sign the [CLA](https://cla-assistant.io/oceanbase/oceanbase)

![image](https://user-images.githubusercontent.com/5435903/204097095-6a19d2d1-ee0c-4fb6-be2d-77f7577d75d2.png)

### 9. code review and merge

The reviewer will start to review the pull request, normally reviewer will give several comments, the contributor will do some modification according to the reviewer's comments.
After the reviewer approves the pull request, the system will automatically run CI testing and pressure testing, if everything is fine, the pull request will be merged into OceanBase.

### 10. Configurations
Right now, the contributing task has been finished, configurations, you become one of the OceanBase contributors.
