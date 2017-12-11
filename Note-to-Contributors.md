**Please join the official discord**: https://discord.gg/rBGQMTk

Here you can find what is needing to be done and what is currently being worked on.


### Some general guidelines for pull requests:
------------------------

* Try to break as few things as possible. (ie, don't create conflicts with the master. If you can avoid having to access/write to variables outside what is being edited, please do so)

* Do use branches. Create a branch for each specific PR you wish to submit. Otherwise we would have to pull everything or nothing

* Try to use our functions. No need to reinvent the wheel. Look through /utils and client.py to see what you could use, for example to avoid having to rewrite loop functions or etc.

* Squash commits when possible, this keeps the commit log clean. Look up `git rebase` for how to do so.