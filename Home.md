# Introduction

There are two essential branches

1. **gh-pages**: contains documentation deployment (HTML).
1. **master**: contains documentation source code (Material for MkDocs).

# Local Run

1. Switch to the **master** branch.
1. [Run the command](https://www.mkdocs.org/)

        $ mkdocs serve

1. Open the URL http://localhost:8000 in browser.

# Depolyment

1. Run the command

        $ mkdocs gh-deploy

1. (one-time) Set GitHub Pages to the **gh-pages** branch. 
1. Open the URL http://doc.berrynet.org in browser.

# Tips

1. How to write indent code blocks?

    Refer to this [clear solution](https://github.com/mkdocs/mkdocs/issues/282#issuecomment-385584659).