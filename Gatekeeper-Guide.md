1. check [Pull Requests](https://github.com/jbosstools/jbosstools-integration-stack-tests/pulls) page on GitHub for open requests

  **Important:** pull requests with **dev_** prefix are not ready to merge - developers still work on them. A developer remove the mentioned prefix, when a pull request is ready to merge. Check comments whether no other gatekeeper is working on the pull request.

2. pick a request you want to merge and add a comment like **_looking_**
3. check [jbtis.verification.test](http://machydra.brq.redhat.com:8080/view/JBTIS%204.2.x%20Bot%20Tests/job/jbtis.verification.test/) job
  * the job is run after a pull request is created
  * the job runs smoke tests of all modules
  * **the pull request can be merged only if relevant build was successful**
  * the job can be rerun on a pull request (in case of the request was changed), just comment the request on GitHub with text: **_retest this please_** or **_test this_**

4. open terminal and navigate to your local _jbosstools-integration-stack-tests_ repository
5. execute following commands:

  `git checkout master`

  `git pull upstream master`

  `git fetch ${developer’s remote}`

  **Important:** before you can do it, _${developer’s remote}_ must be added. For example:
  * `git remote add tsedmik git@github.com:tsedmik/jbosstools-integration-stack-tests.git`
  * `git fetch tsedmik`

  **Note:** to list all remotes use `git remote -v`

  `git checkout ${developer’s remote}/JBTISTEST-${request number}`

  `git checkout -b tmp`

  `git rebase master`

  **Important:** if some conflict during rebasing are emerged, reject the pull request and ask creator of the request to solve conflicts first. After that continue from 3.

  `gitk`

  **Important:** review commits in the pull request. No binary files are allowed. If you need to clarify something, contact creator of the request via conversation on GitHub. Once you are satisfied, proceed with the next command.


  `git checkout master`

  `git merge tmp`

  **Important:** using `gitk` ensure that the history of commits is linear

  `git push origin master`

  `git push upstream master`

  `git branch -D tmp`

6. check the pull request on GitHub. If the status of request is not **_Merged_**, comment and close the request with text: **_pushed to master_**

---
**Questions?** Ask _apodhrad_ (Andrej Podhradský) or _tsedmik_ (Tomáš Sedmík) for help.





  