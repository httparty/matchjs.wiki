Adding a file to `.gitignore` that was previously committed.

```
 echo 'node_modules' >> .gitignore
$ git rm -r --cached node_modules
$ git commit -am 'ignore node_modules'
```