As a contributor to this repository, you are likely going to submit your work from a forked repository. In this page, we go over the general steps as well as some tips about working with a forked repository.

In order to fork the repo, simply click on the `Fork` button on the top-right corner of this page and follow the instructions to create a fork of this repo under your account.

## Tips

### Configure the upstream repo

If you are planning to develop your code locally and submit a Pull Request for review, you will require to add the original repo as upstream. Here are the steps to do it: 

* Clone the forked repo on your machine:
```
git clone git@github.com:YOUR_GITHUB_ID/public-datasets-pipelines.git
```

* Set up the original repo as upstream: 
```
git remote add upstream https://github.com/GoogleCloudPlatform/public-datasets-pipelines.git
```

*  Verify that it was added:
```
git remote -v
```

### Useful Git Commands
* Add a file to source control:
```
git add filename
```

* Commit Your changes:
```
git commit -m "A DESCRIPTION OF THE CHANGES IN THIS COMMIT"
```


### Submit a PR (Pull Request)
Once your code is ready for review, you will need to create a PR and submit it for code review. Open the Github page for your forked repo. On that page, you will see