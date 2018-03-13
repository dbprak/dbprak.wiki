[DB Project](Home) / [Working with the Git Repositories](Repository)
# Working with the Git Repositories

<a name="TOC"></a>
## Table of Contents

- [The ``dbprak`` Repository](#dbprak)
- [The Wiki Repository](#wiki)

<a name="dbprak"></a>
## The ``dbprak`` Repository [⤴](#TOC)

Since 2018, we are using a Git repository hosted on GitHub to distribute all files and documentation associated with the DB project.

To get started, you should have Git installed on your machine and read a [tutorial](https://www.atlassian.com/git/tutorials/). Since you probably won't change anything in the repository, just basic cloning and pulling should be enough.

You can clone the repository anywhere -- on your own machine, on your Lara SSH account, on your virtual machine. To achieve that, open a terminal and type:

```
git clone https://github.com/dbprak/dbprak.git
```

This will create a folder called ``dbprak`` with the files required for the project. If we update the files, you can issue a ``pull`` to keep the folder in sync:

```
cd dbprak
git pull
```

These two commands should be all you need to work with the repository. Information on how to install the Git client on your system can be found [here](https://git-scm.com/downloads).

<a name="wiki"></a>
## The Wiki Repository [⤴](#TOC)

The Wiki contains the documentation of the project. It sould be your first resource when you need help. It is available online [here](.).

However, one of the nice features of GitHub is that the Wiki itself is a Git repository. If you wish, you can clone it as well:

```
git clone https://github.com/dbprak/dbprak.wiki.git
```

This is an excellent way to contribute to the Wiki!
