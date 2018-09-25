*Push to Upstream* (_repository owner only_)

**IMPORTANT:** Be sure you have tested the new CKEditor ZIP in Portal before pushing to Upstream. Also, be sure your commits are pushed to upstream before sending the CKEditor Zip for review in Portal.
```
$ git tag ee-<VERSION>[-r?]          # ee-4.0.3-r10
$ git push --tags upstream ee-?.?.x  # ee-4.0.x
```