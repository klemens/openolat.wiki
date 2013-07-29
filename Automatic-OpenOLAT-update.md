I am using [hg-fast-export](https://github.com/frej/fast-export) to convert the official [OpenOLAT hg repository](http://hg.openolat.org/openolat/) into git and the following cron script to update the repository every two hours: (This also notifies me of new and changed tags)

```sh
#!/bin/sh

# update hg repo
cd /path/to/baregitrepo/hg
hg pull > /dev/null

# go to bare git repo
cd /path/to/baregitrepo

# save old tags
tags=`git tag`

# export to git
fast-export/hg-fast-export.sh --quiet -r hg > /dev/null 2>&1

# notify if tags changed
if [ "$tags" != "`git tag`"  ]; then
    echo "New and/or changed tag(s):\n"
    git tag
fi
```

This script assumes the following basic directory structure:
```none
/path/to/baregitrepo
   |-- fast-export
   |   |-- .git
   |   `-- hg-fast-export.sh
   |-- hg
   |   `-- .hg
   `-- update-repo.sh
```