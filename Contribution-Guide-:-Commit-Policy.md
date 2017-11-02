## Things to keep in mind before making your commit :
The purpose of this commit policy is to prevent the commit log of the project from being crowded with numerous trivial commits. Committing without a policy will later make it harder for everyone to keep track of the overall development process, as well as to search and find the point of development to roll back to. Therefore, we strongly recommend you to keep the commits meaningful and concise, rather than trivial and verbose. Also, we are not interested in your debugging process, so please stick to your finished work before attempting to make a pull request. It's fine in whatever policy you choose to follow during your development process, but stick with this one before making a pull request. We recommend at most 3 to 7 commits per pull request to the master branch.

**Good examples:**

- Committing in chunks of development process. (with some standard)
  - e.g. Setting up / Implementation / Testing
  - e.g. Changes applied to Controllers / Views / Models
- Adding a description to the commit other than the commit message, would be useful for the maintainer to understand your work much more easily

**Bad examples:**

- Committing each file in separate commits.
- Committing every time you edit a line.
- Commit logs with meaningless commit messages (e.g. simple fix, basics, removed stuff)
- Commit logs with duplicated commit messages

## Instructions
**1. Choose an issue from the issue board.**

(If an issue doesn't exist, register one first.)

**2. Make a local branch named MH-issue_number-some text (ex. MH-10-Implement Users)**
  - ``` git checkout -b <your_branch> ```

**3. Make necessary changes on the codebase so as to fix the issue.**
  - Please follow coding conventions
  - Be sure to add headers (your issue number) to your messages. (ex. 5-Install devise gem)
  - Add files to staging area and add necessary description to your commit messages using git commit --amend

**4. ```git fetch origin master``` on your local machine so as to sync up with the codebase on github if necessary**

**5. Once completed, ```git push origin your_branch```**

**6. Make a pull request from ```your_branch``` to the staging branch (currently master)**

**7. Take code reviews from the project team members and mentors**

**8. Makes changes on your local machine applying feedbacks and committing.**

**9. If everyone agrees on the pull request, squash your commits into a maximum of 3 to 7 commits and leave it to the maintainers to merge the pull request.**
  - If you do not know how to squash commits, refer to this [link](https://www.git-scm.com/book/en/v2/Git-Branching-Rebasing) and this [link](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)
  - The pull request confirm message should follow the following form: [Pull Request Policy](https://github.com/zense/media_hub/wiki/Contribution-Guide-:-Pull-Request-Policy)

**10. Upon verifying the commits in the staging branch, we will push the commits to master branch.**

**Example Commit Message**

```
Issue #5 - Implementation of Users    

1.Updates Gemfile to add the Devise gem   
2.Generates Users and migrated db    
3.Sets up custom Devise views and controllers    
    
Author : @adityathiru
This pull request closes #5
```

It should add the name&number of the Issue, the steps taken for the issue, the author's information, and a sentence indicating the issue it closes.
