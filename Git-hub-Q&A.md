**Start**
Create an account on git hub website, and then join a organisation. They will access your join then, you can ust it. 

**Create fork**
Get into the organisation's folder, find the module you want, click on the fork icon on the up-right

**Clone module**
Get into your own directory, select the module you want to clone to your local machine, choice ssh means you can pull your changes from the local machine to your account on git hub. https means you can only clone the code from git hub to your local machine, but cannot pull back.

**Find the right version of each module**
use the 'tag' to find the version you want, and copy the SHA key, then at your terminal type git check sha_key under the module directory.

**Good links**
http://nvie.com/posts/a-successful-git-branching-model/

https://git-scm.com/docs/git-merge

https://git-scm.com/docs/git-rebase

* https://git-scm.com/book/en/v2 : Chapter 1 to understand the reasoning behind version control systems
* https://www.youtube.com/playlist?list=PLg7s6cbtAD15G8lNyoaYDuKZSKyJrgwB- : From the basics to some advanced stuff
* https://git-scm.com/book/en/v2 : Chapters 3, 5 and 7 will be useful for your daily work, 10 is interesting as a technical description
* https://guides.github.com/introduction/flow/ : The GitHub flow

**Push table**
git init
git add .
git commit -m "First commit"
git remote add <the url>
git push -u origin master