# Why?
## Why Git?
[Git](https://en.wikipedia.org/wiki/Git) solves several problems software developers have, and it has been doing so since 2005. Three main ones are:

* I need to be able to save my code as it exists, before I change it
* Me and my team need to be able to work on different features simultaneously
* We need to be able to combine those features when they're ready

Git solves these problems as a Version Control System (VCS). There are [a lot of them](https://en.wikipedia.org/wiki/Comparison_of_version-control_software), but most folks use git.

### Commits
Save points in Git are called `commits`. You select which changes you want to save (on a per line basis) and add a note (a `commit message`). From here you can keep working and if you ever have an issue, you can always return back to the point you committed.

### Branches
You can think of branches as lines of work. Git starts with one called `master` that you can think of as the trunk. From there if you create a new branch, it remembers all the work from the master branch and you can work on new features, adding commits without affecting the master branch. This lets developers work in parallel on different efforts.

### Merging
When a feature is done, developers combine their branch into the master branch via a `merge`. This is a special commit that combines the changes on your branch with any on the master branch, saving them to the master branch. You also have the option to do a `commit message` on a merge, which you should do!  You may also see this combining of branches called `squash and merge` or `rebase`. The distinctions here don't matter for your purposes.

The vast majority of the time, Git is smart enough to do these merges automatically. Sometimes, if two developers touched the **same** line in the **same** file, or **moved and edited** the same file, you can get a `merge conflict`. When this happens the later developer just opens the indicated file, looks are the two different changes, and sorts out the final input. Sometimes they check with the other developer if the changes aren't obvious.

## Why Markdown?
[Markdown](https://en.wikipedia.org/wiki/Markdown) solves one big problem for developers (and others!): I want clear, simple formatting on my text files that won't break from one platform to another! Being able to type in a text editor on my computer, and paste it into slack for review, and then into GitHub for publishing is a lot easier if I don't have to redo WYSIWYG formatting every time. 

As a bonus, Markdown is easily typed via keyboard input only, and is also considered very readable in its raw format

```
# Important main header!
## Subheader

Sentence with **emphasis** and some _other emphasis_

 - basic
 - bullets

 1. numbered
 1. bullets

An embedded `code snippet`

```

## Why GitHub?

GitHub solves _two_ problems for developers:

 - a single, central, cloud Git where all the developers refer to and work from
 - facilitates code reviews via `Pull Requests`

### Central workspace

Git doesn't _require_ one main reference point, but it works a lot better if everyone agrees that _this server_ has the primary copy. For us, GitHub is that main point of reference. We handle all the merges into master here.

### Pull Requests

These are an innovation GitHub created where you can review all the changes prior to doing a git `merge` into the master branch. 

#### Why are they called that

In git you `push` things to other servers. But that's a bit rude to do if you don't have a review of your changes yet! So the `pull request` is a middle step where you've pushed your code to GitHub, and you're asking another person to review and then finish the merge by _pulling_ your code into master on GitHub.

# What does this have to do with me, a Designer/Researcher?
## Git
You really only need to work with Git through GitHub, unless you are actively interested in doing otherwise. 

Here's what working with Git on the command line looks like:
