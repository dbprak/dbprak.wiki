# The dbprak repostory #

Since 2015, we are using a git repository hosted on BitBucket to distribute all files and documentation associated with the DB project.

To get started, you should have git installed in your machine and read a [tutorial](https://www.atlassian.com/git/tutorials/). Since you probably won't change anything in the repository, just basic cloning and pulling should be enough.

You can clone the repository anywhere -- in your own machine, on your Lara SSH account, on your virtual machine. To achieve that, open a terminal and type:

```
git clone https://caetanosauer@bitbucket.org/dbprak/dbprak.git
```

This will create a folder called `dbprak` with the files required for the project. If we update the files, you can issue a `pull` to keep the folder in sync:

```
cd dbprak
git pull
```

These two commands should be all you need to work with the repository. If you use Windows, download the client from [here](http://git-scm.com/download/win).

# The Wiki repository #

The Wiki contains the documentation of the project. It sould be your first resource when you need help. It is available online [here](https://bitbucket.org/dbprak/dbprak).

However, one of the nice features of BitBucket is that the Wiki itself is a git repository. If you wish, you can clone it as well:

```
git clone https://caetanosauer@bitbucket.org/dbprak/dbprak/wiki
```

This is an excellent way to contribute to the Wiki!
