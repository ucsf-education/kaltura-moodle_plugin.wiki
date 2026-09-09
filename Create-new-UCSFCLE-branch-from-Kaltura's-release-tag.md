Add the following remotes:
```sh
git remote add origin https://github.com/ucsf-education/kaltura-moodle_plugin.git
git remote add upstream https://github.com/kaltura/moodle_plugin.git
git fetch --all
```

Identify the target Kaltura's release tag (e.g `4.5.4-5.2` for **Release 4.5.2 for Moodle 5.2**)
```sh
# List all the Kaltura releases for Moodle 5.2
git tag --list '*-5.2'
```

Example output:
```sh
> git tag --list '*-5.2'
4.5.4-5.2

> git tag --list '*-5.1'
4.5.3-5.1
4.5.4-5.1
```

Create a new branch from a specific tag:
```sh
git switch -c UCSFCLE_502_STABLE 4.5.4-5.2

# equivalent to
git checkout 4.5.4-5.2
git checkout -b UCSFCLE_502_STABLE
```

With Moodle 5 and up, plugins should reside in `public` folder. So, we will move all files to `public`:
```sh
mkdir /var/tmp/public
mv * /var/tmp/public/
mv /var/tmp/public .
```

Update `.gitignore` file to prefix plugin's path with `public`:
```diff
# ignore all files
*

# except our plugins':

!mod/kalvidassign/**/*
!mod/kalvidres/**/*

!filter/kaltura/**/*

!local/kaltura/**/*
!local/kalturamediagallery/**/*
!local/mymedia/**/*

!lib/editor/tinymce/plugins/kalturamedia/**/*

!createPackage.sh
!incrementVersion.sh

+# New path for Moodle 5 & up:
+
+!public/mod/kalvidassign/**/*
+!public/mod/kalvidres/**/*
+
+!public/filter/kaltura/**/*
+
+!public/local/kaltura/**/*
+!public/local/kalturamediagallery/**/*
+!public/local/mymedia/**/*
+
+!public/lib/editor/tinymce/plugins/kalturamedia/**/*
+
+!public/createPackage.sh
+!public/incrementVersion.sh
```

Move all the plugins and script files to `public` and commit changes:
```sh
mv blocks public/ && mv filter public/ && mv lib public/ && mv local public/ && mv mod public/ && mv *.sh public/
git add .
git commit -am "Update .gitignore file and move plugins into the public folder"
```

Push it to Github:
```sh
git push origin HEAD:UCSFCLE_502_STABLE
```

