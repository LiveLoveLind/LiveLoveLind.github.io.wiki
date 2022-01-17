This wiki will cover the basic setup and design of the website

## Hosting and Technology Stack

The site is hosted using GitHub Pages and based on one of their pre-existing Jekyll themes for build automation and initial setup. The site design is using a free template from bootstrapmade.com

## Localhost Setup

To make it easier to quickly experiment with new versions of the site it is recommended to install Jekyll on your local machine and run the source directly. Follow the directions from Jekyll's site to get it up and running.

[Windows Installer](https://jekyllrb.com/docs/installation/windows/)

[Visual Studio Code download](https://code.visualstudio.com/docs/?dv=win)

Once that is installed, [clone the repository](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository-from-github/cloning-a-repository) using [Git](https://gitforwindows.org/)

Open a command line window such as Git Bash or [Powershell Core](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-windows?view=powershell-7.1). Use the command `cd` (change directory) to get to the folder you want to clone the repository to if you have not done that yet. Example `cd C:\some\directory\LiveLoveLind.github.io`

Run Jekyll with the command `bundle exec jekyll serve`. You will see some text appear, and when it is ready to run it will say

``` bash
Server address: http://127.0.0.1:4000
  Server running... press ctrl-c to stop.
```

Open your browser to `http://localhost:4000` to view the site! When you modify/save files it will auto-rebuild, and you can refresh to page to view the updates.

## Domain Linking 

Resources:

https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site#configuring-a-subdomain

https://www.namecheap.com/support/knowledgebase/article.aspx/9645/2208/how-do-i-link-my-domain-to-github-pages/

https://gist.github.com/mapsam/ce60b87eea561ea6bdbf

https://gist.github.com/notTag/4a60598d018124c9ac4a7b1f3e2bac9a

## Icon Generator

https://favicon.io/favicon-converter/