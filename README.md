Microsoft Windows [Version 10.0.22621.4317]
(c) Microsoft Corporation. All rights reserved.

D:\578>git config --global user.email"akshithabonagiri2201@gmail.com

D:\578>git config --global user.name"akshithabonagiri22"

D:\578>git init
Initialized empty Git repository in D:/578/.git/

D:\578>notepad one.txt

D:\578>notepad sample.html

D:\578>git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        one.txt
        sample.html

nothing added to commit but untracked files present (use "git add" to track)

D:\578>git add one.txt

D:\578>git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   one.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        sample.html


D:\578>git add sample.html

D:\578>git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   one.txt
        new file:   sample.html


D:\578>git commit -m "2 files are added"
[master (root-commit) 6a733ba] 2 files are added
 2 files changed, 8 insertions(+)
 create mode 100644 one.txt
 create mode 100644 sample.html

D:\578>git remote add origin https://github.com/akshithabonagiri22/578-1.git

D:\578>git push -u origin master
remote: Permission to akshithabonagiri22/578-1.git denied to soulbabbee-cloud.
fatal: unable to access 'https://github.com/akshithabonagiri22/578-1.git/': The requested URL returned error: 403

D:\578>git push -u origin master
info: please complete authentication in your browser...

D:\578>
D:\578>git push -u origin master
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 12 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (4/4), 329 bytes | 329.00 KiB/s, done.
Total 4 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/akshithabonagiri22/578-1.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.

D:\578>git branch
* master

D:\578>git branch week1

D:\578>git branch week1
fatal: a branch named 'week1' already exists

D:\578>git checkout week1
Switched to branch 'week1'

D:\578>git branch
  master
* week1

D:\578>notepad demo.html

D:\578>git status
On branch week1
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        demo.html

nothing added to commit but untracked files present (use "git add" to track)

D:\578>git add demo.html

D:\578>git status
On branch week1
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   demo.html


D:\578>git commit -m "demo.html added"
[week1 d4cb3fa] demo.html added
 1 file changed, 5 insertions(+)
 create mode 100644 demo.html

D:\578>git push -u origin week1
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 12 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 350 bytes | 350.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'week1' on GitHub by visiting:
remote:      https://github.com/akshithabonagiri22/578-1/pull/new/week1
remote:
To https://github.com/akshithabonagiri22/578-1.git
 * [new branch]      week1 -> week1
branch 'week1' set up to track 'origin/week1'.

D:\578>
