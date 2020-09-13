# Introduction

There are two essential branches

1. **master**: contains documentation deployment (HTML).
1. **source**: contains documentation source code (Material for MkDocs).

# Local Run

1. Switch to the **source** branch.
1. [Run the command](https://www.mkdocs.org/)

        $ mkdocs serve

1. Open the URL http://localhost:8000 in browser.

# Depolyment

1. Build the latest source.

        $ mkdocs build

1. Collect the updates.
1. Switch to the **master** branch.
1. Commit the updates.
1. Open the URL http://doc.berrynet.org in browser.

# Tips

1. How to write indent code blocks?

    Refer to this [clear solution](https://github.com/mkdocs/mkdocs/issues/282#issuecomment-385584659).