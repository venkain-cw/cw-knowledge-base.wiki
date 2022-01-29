## Git way

* Todo: Git primer/vid
  * Setup your [SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) to push without needing to use passwords. It applies when you refer to the git repo with git@github.com:venkain-cw/cw-knowledge-base.git instead of https://github.com/venkain-cw/cw-knowledge-base.git
* git clone this repo
  * `git clone git@github.com:venkain-cw/cw-knowledge-base.git`
* etc.

## Github GUI style

* Our main branch was `protected` so we have safeguard for unintended changes. We now have to do git `branches` which one may assume as draft for a change wanted.
  * https://i.imgur.com/mDHrl2A.png
* Start editing some MD file, i.e. click any you want to touch and start a draft of changes for.
  * https://i.imgur.com/q8I6rK3.png
  * https://i.imgur.com/EiQVV5c.png
  * It will create a new branch, rename as appropriate
* To continue editing after your first commit to that branch, you may look for it and proceed with your draft
  * https://i.imgur.com/i5mxAcP.png
* When done with your draft and you now see the beauty from your changes (git diff), a request to be pulled will be done which generally gets some approval.
  * https://i.imgur.com/fYvZdc2.png