For consistency and to make it easy for anyone to update patches to upstream Bigtop based on review, we should use the following process for managing our proposed contributions:

1. Create a [Jira ticket](https://issues.apache.org/jira/browse/BIGTOP/) with the description of the problem.

2. Create branch in the [juju-solutions/bigtop](https://github.com/juju-solutions/bigtop) fork named `BIGTOP-XXXX`, where `XXXX` is the Jira ticket number, e.g. [BIGTOP-2458](https://github.com/juju-solutions/bigtop/tree/BIGTOP-2458).

3. Commit the change with a commit message of the form `BIGTOP-XXXX: message` and push it to the branch, e.g. [dba76e](https://github.com/juju-solutions/bigtop/commit/dba76ee751de9041a03c69d896a3038898664196). Note the commit message **must** match the title of your JIRA ticket.

4. Get the patch file by appending `.patch` to the commit URL.   For example, for Jira ticket number 2458, you would look at the list of [commits for the branch](https://github.com/juju-solutions/bigtop/commits/BIGTOP-2458), selecting the [most recent commit](https://github.com/juju-solutions/bigtop/commit/dba76ee751de9041a03c69d896a3038898664196), and [appending `.patch` to the URL](https://github.com/juju-solutions/bigtop/commit/dba76ee751de9041a03c69d896a3038898664196.patch).

5. Commit the patch file to the master branch of the `layer-apache-bigtop-base` repository alongside the [other patches](https://github.com/juju-solutions/layer-apache-bigtop-base/tree/master/resources) using the `BIGTOP-XXXX.patch` naming convention. This step ensures your patch is used during the next `charm build`, regardless of when the fix is committed upstream. 

6. Open a pull request from the branch you created in step 2 to the upstream apache bigtop repository, e.g. [PR 114](https://github.com/apache/bigtop/pull/114). Again, ensure the PR title exactly matches the title of your Jira ticket.

7. Refresh your Jira ticket. You should see your github PR linked to the ticket. Once you do, click the Submit Patch button in the ticket to inform committers that this ticket has a Patch Available.

If changes need to be made in the patch, make sure that you use `git commit --amend` so that the branch only has a single commit with the correct patch and then `git push --force` to replace the previous commit with the new one.  Then repeat steps 4 through 6 to update the base layer and Jira ticket.  When updating a patch on Jira, just upload the new patch and leave the existing patch in place for historical reference (patches can be sorted by date to easily tell which is the newest).