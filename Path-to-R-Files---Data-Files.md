I highly recommend always working in

a directory on your computer that you have mentally earmarked for project
that is also formally an RStudio Project
that is also a GitHub repository
End of story. When you work on project A, launch RStudio Project A. The working directory will be set to the correct directory. And don't mess with it.

You should almost never use setwd(). It makes your work unportable, because no one else with have C:\Users\johndoe\documents\eggplant\banana or whatever. Seeing setwd() at the top of script always fills me with a bit of dread.

Build paths to the files you need relative to top-level directory of the project. I recommend just letting a bunch of files lives there together for a while, before complicating matters.

Yes, eventually, projects will need sub-directory structure. I can talk about path-building strategies in class sometime. In the meantime, I highly recommend these two packages for building paths in a robust way:

[rprojroot](https://cran.r-project.org/web/packages/rprojroot/index.html)

[ezknitr](https://cran.r-project.org/web/packages/ezknitr/index.html) (fun fact: maintainer @daattali is a former STAT 545 student and TA)


(STOLEN FROM https://github.com/STAT545-UBC/Discussion/issues/317)