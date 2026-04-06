# Welcome to the UCSF kaltura-moodle_plugin wiki!
This is a mirror repo of the [Kaltura's plugin](https://github.com/kaltura/moodle_plugin).
Our patches are tracked under `UCSFCLE_*_STABLE` stable branch.

## Instructions to rebase from Kaltura
### Set up git remote
```sh
kaltura	https://github.com/kaltura/moodle_plugin (fetch)
kaltura	https://github.com/kaltura/moodle_plugin (push)
origin	https://github.com/ucsf-education/moodle.git (fetch)
origin	https://github.com/ucsf-education/moodle.git (push)
ucsf-kaltura	https://github.com/ucsf-education/kaltura-moodle_plugin (fetch)
ucsf-kaltura	https://github.com/ucsf-education/kaltura-moodle_plugin (push)
upstream	https://github.com/moodle/moodle.git (fetch)
upstream	https://github.com/moodle/moodle.git (push)
```

### Create a new UCSF stable branch from an existing UCSF stable branch
Since we already have all the patches on `UCSFCLE_405_STABLE` (we are using this as an example), and we want to create a new `UCSFCLE_501_STABLE`, this is what we will run:

```sh
# Create UCSFCLE_501_STABLE from the existing UCSFCLE_405_STABLE branch
git checkout -t ucsf-kaltura/UCSFCLE_405_STABLE -b kaltura-UCSFCLE_501_STABLE
```

Since the latest Kaltura tag for Moodle 5.1 is 4.5.3-5.1, we will rebase to it:
```sh
git rebase 4.5.3-5.1
```

If there are conflicts, resolve them manually.
- Check your code change by following [this instructions](https://moodledev.io/general/development/tools/nodejs) to run NodeJS and Grunt.
- Run grunt shifter on yui files.

Depending on what specific files you are working on, you can be more surgical with your commands to save time:

Command | What it does
-- | --
`npx grunt js` | The "Build All" command. It processes both AMD and YUI modules across the entire site.
`npx grunt amd` | Focuses only on modern AMD modules (renaming .js to .min.js).
`npx grunt shifter` | Focuses only on legacy YUI modules (creating -debug.js and -min.js).
`npx grunt watch` | Monitors your files and automatically regenerates the minified versions whenever you save a change.


Push to `ucsf-kaltura`:
```
git push -u ucsf-kaltura kaltura-UCSFCLE_501_STABLE:UCSFCLE_501_STABLE
```


