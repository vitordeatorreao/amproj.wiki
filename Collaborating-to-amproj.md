# Collaborating with the project

If you intend to collaborate with the project, this page has a recommended workflow for you. Please read it carefully in case you are not sure how to contribute.

## Recommended Workflow

If you have identified something wrong with the code or perhaps there is a new feature you wish to implement, then we recommend that you proceed as follows to keep the repository history clean and avoid breaking anything.

Make sure your local branch 'master' is up to date with the remote 'master' and that you have all the dependencies installed in your current Python environment:

```bash
$ git checkout master
$ git pull
$ git reset --hard master
$ python setup.py develop
```

If you plan to make some manual tests, then you should probably run:

```sh
$ pip install -e .
```

That will install the project package in your current Python environment, but it will keep a symlink, so that any changes made to the source files are immediately made available to use in a Python shell or script. So you can manually test the project in a Python shell, for example:

```python
>>> # test your change
>>> from amproj.datasets import read_from_data_file_with_headers
>>> dataset = read_from_data_file_with_headers("resources/example.data")
>>> print("Read {} examples with {} features.".format(
        len(dataset.data), len(dataset.features)))
```

First, make sure you have a plan of what you will be changing or adding. Try to keep changes as simple and small as you can. If you are working on something big, try to break it down into smaller tasks. For each of these tasks, try to keep it as fewer commits as you can.

So, you can start by creating a new branch for your feature/change. It's optional, but it is a good idea to make that branch track the changes in the remote master branch.

```bash
$ git checkout -b my_feature # or my_change. This name doesn't matter
$ git branch -u origin/master # optional
```

Then, make the changes you need. Create as many commits as you want. Here, you don't really need to worry about the size of the commits, it is a good idea to make as many commits as you think you need to organize your development.

```bash
$ git add .
$ git commit -m "Commit message 1"
# ... make more changes, commit more
$ git add .
$ git commit -m "Commit message N"
```

Once you have finished making your change or new feature, make sure the tests are passing. I'm sure you don't want to push broken code `;)`

```bash
$ python setup.py test
```

If one or more tests fail, you should make more commits to fix those tests:

```sh
# fix the tests
$ git add .
$ git commit -m "Fixes test test_something.py:test_somecode"
```

When you have finished your change or feature and **all** the tests are passing, it's time to push the codes to Github. But first, it is a good idea to rebase all those commits you made during the development, reword them, squash them, etc. to make sure you push as fewer commits as possible and keep the repository history clean, so we have an easier time in the future in case we need to track some change or commit.

```sh
$ git 
rebase -i # make your local history cleaner before pushing the changes
```

After you have rebased your local branch, it is a good idea to check the tests again. When everything is tidy:

```sh
# push the changes from the local branch 'my_feature' to the remote branch 'master'
$ git push -u origin my_feature:master
```

Assuming you don't have any conflicts, you can then delete your local branch.

```sh
$ git checkout master # go back to local 'master'
$ git branch -D my_feature # deletes the branch 'my_feature'
$ git pull # downloads the changes from the remote into your local 'master'
```