placeholder: for change suggestions during outreachy internship

### Docs (placeholder)

#### Git for contributors

(assumes pushing branches to a forked repo and upstream points to master on webcompat/webcompat.com)

**How to sync with webcompat/webcompat.com master if you get out of sync**
```
git checkout -b backup master
git fetch upstream
git branch -D master
git checkout -b master upstream/master
```
(notes from karlcow)

**How to update node modules**
(assumes you've already run npm install at some previous point in time but package.json was updated afterward for a node module; ex some dependency was upgraded)

`rm -rf node_modules`

(note from miketaylr)

**How to squash commits**
(before making a PR)

https://wiki.mozilla.org/Web_Testing/Automation/CodeReviewProcess#Squashing_commits_before_merging_a_feature_branch

(from Mozilla WebQA)


### Tech

* try to clean up some redundant code related to required field validation error messages (strings appear to be defined in form.py and bugform.js but at least a couple cases suggest only the js string/display logic is used?)