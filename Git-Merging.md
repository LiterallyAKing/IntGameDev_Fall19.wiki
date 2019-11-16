## Merging Summary
When merging branches, some confusion can arise which branch is actually "mine" and which is "theirs." With a pull-merge, this is straightforward:

Use mine if you want to keep YOUR changes.

Use theirs to switch and use the changes from the branch you're merging into your own.

With a rebase, things get a little trickier. And you shouldn't be doing it unless you're in charge of the MASTER branch. And even then... only with adult supervision.

Further questions? DM me on Slack.


### MERGING WORK AS A GROUP
a. how to send your files to everyone else: USE A "PULL REQUEST" TO PUT FILES IN MASTER

    1. commit and push to your branch
    2. go to github.com and make a PR
    3. if github says there are merge conflicts, then resolve merge conflicts in SourceTree
        i. to see merge conflicts in SourceTree, first Fetch, and then Merge master into your branch
        ii. in SourceTree click "File Status" in sidebar, and look for "⚠️" icons under Unstaged Files
            - simple resolve: right-click on the conflicted file > Resolve Conflicts... Using Mine / Using Theirs
            - complex resolve: edit the code in a diff tool or in VS Code, then right-click > Resolve Conflicts > Mark Resolved
        iii. click "Commit" at the bottom and finish the merge-commit... if you mess up, you can always use right-click > Resolve Conflicts > Restart Merge.
    3. ask others to look at the PR
		
b. how to get files from others: MERGE MASTER INTO YOUR BRANCH

    0. make sure you are on your own branch
    1. click "Fetch" to update SourceTree
    2. right-click on the origin/master branch
    3. and select "Merge"
    4. resolve merge conflicts, if any