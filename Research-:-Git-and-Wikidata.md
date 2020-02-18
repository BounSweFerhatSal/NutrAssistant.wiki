##  Git as a version management system
***
The definition of a version control system is a system that tracks and saves all changes applied to specified files in order to browse the history of those changes or in other words **" versions of files belong to a specific time or state"**. These files can contain any kind of data, of course, for example, files can be text files, image files even binary files or images, but from a software developers viewpoint, we are mostly talking about code files plus software project contents which can also be images, diagrams or binaries.

The idea behind using a version control system comes from the need to compare two or more different states or let's say versions of files to observe what changes have been done to them. Moreover, version control systems give the benefit of reverting any desired files back to the state for a specific version. Most of the state of art version control systems not only record the changes but they also record who modified a specific file which means everyone can easily understand who to blame for a bug. Most of those advanced version control systems also allow creating issues and assigning them to people in the team hence they can be used as some kind of project management system.

In today's modern world, it is not possible to think of any advanced data system which does not allow you to share your data or collaborate with your team, for the open-source supporters with all people in the world. Therefore version control systems provide these important skills in order to work together with a team or a bunch of good-hearted volunteer people.

To conclude the general purpose and benefits of version control systems, they tracks and records every changes and the modifier for a bunch of files in a project over time so you can compare different versions or recall any of versions of any file, they provide team collaboration so every developer can work on a different part of project simultaneously and they provide issue mechanism so you can manage your workflow or your project.

Our title is "Git as a version control system" so let's focus on this **incredible, amazing open-source system**. What makes git as good as to deserve all these praise words? First of all,** Git is so fast and it is not linear** which means it provides "branches" and all branches can be created easily, can be merged easily hence developers can navigate in non-linear development history by using branches. It's fast because a branch is nothing but a reference to a specific commit so merging branches is very easy. 

Let's dig git a bit deeper to understand the terminology we are using such as the **repo , commit, branch**, etc. To use git, you simply create a repository by using a simple command: **"git init"**. Of course, if you are not starting from scratch and you want to use an existing repository you can also use **"git clone"**. Here we should explain what is a repository or as commonly used term **"repo"**: a git repo is nothing but virtual storage of a project. So simply you go for a specific folder which you want to use for your project to create a git repo. The next step is adding files to git and it is done by the **"git add"**command. You can use a file as a parameter or a file filter such as *.java or simply a "." for all files. This process mostly named **"staging"** and means that you just said to git **"get these files to staging area"** or in others world **"hey Git, start watching these files"**. But this does not mean you're done because the real saving files processes are can only be achieved by committing them. **"git commit"** command realize the actual saving event by using the **"staged snapshot"** of your files. You can always use the **"git reset"** command to undo a commit of course and "git status" command is for observing the current state of your repo. 

If there is a need to prevent some files to be tracked by git such as compiled code, build directories, dependency files like node modules, creating a **.gitingnore file** and putting those file names or directories into it will do the job.

The most benefit of git is **non-linearism** and we can use this incredible opportunity via using branches. As the name "branch" easily explains, you can assume your project as a tree and you can create multiple branches on it hence you can work on different branches during the development and when you are done with your current branch you can easily merge it with your main tree root or with any other brunch in the same path. To accomplish these jobs simply creating a new branch with **"git branch"** command and merge brunches with **"git merge"** command is enough. Of course, you should switch your current branch which is you are working on you use **"git checkout"** command.   


To make the long story short, git workflow is based on **edit -> stage -> commit pattern**, you simply add or modify some files in your project, you state those changes by "git add" and then you commit the staged snapshot to the project history with "git commit". To benefit from non-linear advantage of git you can create branches and merge them after you complete your work with those branches.

## Wikidata

Wikidata is a central storage for **"structured data" about almost everything in the universe**. It consists of **"items"** which can be anything you can imagine such as famous people, an idea, a historical event, a product, a planet or even an element. Wikidata is provided a web site that belongs to the Wikimedia family, it means **Wikipedia, Wikinews, Wikispaces, etc are sister projects**. But there is a solid different between those projects, _**wiki data is the base of all**_, for example, all of Wikipedia article corresponds to a Wikidata item, but a Wikidata item is more flexible and inclusive hence there are so many items which are out of the scope of Wikipedia articles. 

**Wikidata is multi-lingual** but it approaches all languages from the same way by not giving items names, instead, they have **generic identifiers**. Each identifier has the same pattern: the _Q letter and following number_. For example, the item Bağdad is neither Baghdad or an Arabic word but it is something like **Q1530.**

Each item has some **"statements"** associated with it. Each statement has a **"Property and a Value"**. As items do,  properties have generic identifiers, but they begin with the **P char instead of Q**.Organizing information by this rigidly structured way **makes it easy for computers to read the data from Wikidata.**  

The data on Wikipedia can be queried by anyone by using **SPARQL** which is_ "an RDF query language—that is, a semantic query language for databases—able to retrieve and manipulate data stored in Resource Description Framework format"_. For example, you can use the following query for getting "cats" : 

_ #Cats_
_SELECT ?item ?itemLabel _
_WHERE _
_{_
  _?item wdt:P31 wd:Q146._
  _SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }_
_}_

or titles of articles about Ukrainian villages on Romanian Wikipedia : 

_#Titles of articles about Ukrainian villages on Romanian Wikipedia_
_#Show titles of articles about Ukrainian villages on Romanian Wikipedia, plus English and Ukrainian labels in Wikidata items_
_#added in 2017-05_
_SELECT DISTINCT ?item ?LabelEN ?LabelUK ?page_titleRO WHERE {_
  _?item wdt:P31 wd:Q532 .  _
  _?item wdt:P17 wd:Q212 ._
  _?article schema:about ?item ; schema:isPartOf <https://ro.wikipedia.org/> ;  schema:name ?page_titleRO ._
  _?item rdfs:label ?LabelEN filter (lang(?LabelEN) = "en") ._
  _?item rdfs:label ?LabelUK filter (lang(?LabelUK) = "uk") ._
_}_
_LIMIT 300_