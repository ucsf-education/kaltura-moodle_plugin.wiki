# Set up git environment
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

# Set up CI Workflow for the new branch
It would be easier to fix test failures if some CI workflows were enabled on this repo. Otherwise, we will have to add these plugins to a Moodle repo in order to see these test failures. And every time we want to test a fix, we have to merge and push a few times to reach our Moodle repo to run the tests. (I will try to keep the following commits in this branch [here](https://github.com/ctam/kaltura-moodle_plugin/commits/MOODLE_502/Adding_CI_workflows) for future reference.)

Add `moodle-ci.yml` workflow to test each plugins
> ***Future improvement note:*** *Consider renaming this to `moodle-ci-for-plugins.yml`...*
- Create `moodle-ci.yml` under `.github/workflows/` from this [workflow file](https://github.com/moodlehq/moodle-plugin-ci/blob/main/gha.dist.yml) from Moodle HQ. [be41f16](https://github.com/ctam/kaltura-moodle_plugin/commit/be41f16de799332e389399fee498fda3f6e0ae6b)
- Add plugin matrix to test every plugins in the repo [f87c037](https://github.com/ctam/kaltura-moodle_plugin/commit/f87c037b30ca4452d1041ac90007dc87d7576104)

```sh
git cherry-pick be41f16 f87c037
```

Add `push.yml` workflow to run tests with Moodle  
- Create `push.yml` under `.github/workflow` from [workflow file](https://github.com/moodle/moodle/blob/MOODLE_502_STABLE/.github/workflows/push.yml) from the Moodle's repo [7f8e337](https://github.com/ctam/kaltura-moodle_plugin/commit/7f8e337f6d339d2de9b905a50ab3c33fe56f665e)
- Update push.yml to checkout Moodle code and install plugins [4d72ebf](https://github.com/ctam/kaltura-moodle_plugin/commit/4d72ebfcb52ee401e32a08b4d2be633e6c394cfa)
- Add cron schedule for workflow [c2a5249](https://github.com/ctam/kaltura-moodle_plugin/commit/c2a5249)
- Update GitHub Actions workflow for Moodle to enable Grunt checks [1d26026](https://github.com/ctam/kaltura-moodle_plugin/commit/1d26026)

```sh
git cherry-pick 7f8e337 4d72ebf c2a5249 1d26026
```

Update these files to run the desired Moodle versions, PHP versions, database types, and comment out failing tests that we are not going to fix for now. (Use the commits in this [MOODLE_502_DEVEL](https://github.com/ctam/kaltura-moodle_plugin/commits/MOODLE_502_DEVEL/) branch for reference.)

- [Comment out failing checks in moodle-ci.yml for now](https://github.com/ctam/kaltura-moodle_plugin/commit/0e271f8196a43e6ae30ad14fa9ffa8f526b2889c)
- [Update push.yml to use php 8.4, comment out checks on grunt and pgsql](https://github.com/ctam/kaltura-moodle_plugin/commit/951311ced364ced8bda9e0e3e8b409d6cd7e0331)
- **This was committed later, but uncomment checks on grunt**
- [Apply MDL-87086 patch on Moodle core install*](https://github.com/ctam/kaltura-moodle_plugin/commit/62605ea8aeef9c5f8d09b1d057632d05a5bd9900)
*Check [MDL-87086](https://moodle.atlassian.net/browse/MDL-87086) to see if it has been accepted to Moodle core yet before applying it.

Now we will fix or apply patches for tests that are still failing the Moodle's checks.

# Fixing and patching the test failures and errors
- [Issues #525: Class MultiRequestSubResult implements ArrayAccess without PHP 8-compatible return types](https://github.com/kaltura/moodle_plugin/issues/525): [PR #527](https://github.com/kaltura/moodle_plugin/pull/527)
- [Issue #500: CI Failure: PHPUnit test runner warnings (Class not found) in local_kaltura](https://github.com/kaltura/moodle_plugin/issues/500): [PR #524](https://github.com/kaltura/moodle_plugin/pull/524)
- [Issue #497: PHPUnit test failure: assignsubmission_kalvid\privacy\provider class missing abstract method implementation](https://github.com/kaltura/moodle_plugin/issues/497): [PR #528](https://github.com/kaltura/moodle_plugin/pull/528)
- [Issue #502: PHPUnit Error: Data Provider methods in locallib_test must be static (Moodle 5.1)](https://github.com/kaltura/moodle_plugin/issues/502): [PR #529](https://github.com/kaltura/moodle_plugin/pull/529)
- [Issue #504: PHPUnit Error: Replace removed assertObjectHasAttribute() with assertObjectHasProperty() (Moodle 5.1)](https://github.com/kaltura/moodle_plugin/issues/504): [PR #530](https://github.com/kaltura/moodle_plugin/pull/530)
- [Issue #531: Deprecated nullable parameter syntax in KalturaServiceBase::__construct()
 ](https://github.com/kaltura/moodle_plugin/issues/531): [PR #532](https://github.com/kaltura/moodle_plugin/pull/532)
- [Issue #473: Failing plugin_checks_test::test_db_install_file tests](https://github.com/kaltura/moodle_plugin/issues/473): [PR #533](https://github.com/kaltura/moodle_plugin/pull/533)
- [Issue #394: Kaltura filter causes core unit test to fail in Moodle 3.11 and 4.0
](https://github.com/kaltura/moodle_plugin/issues/394): [PR #522](https://github.com/kaltura/moodle_plugin/pull/522)
- [Issue #423: eslint error: Promise executor functions should not be async no-async-promise-executor](https://github.com/kaltura/moodle_plugin/issues/423): [PR #536](https://github.com/kaltura/moodle_plugin/pull/536)
- [Issue #537: Fix Grunt eslint:yui failures on tag 4.5.4-5.2 with Moodle 5.2](https://github.com/kaltura/moodle_plugin/issues/537): [PR #538](https://github.com/kaltura/moodle_plugin/pull/538)
- [Issue #539: Fix Grunt build failures from YUI lint and Stylelint CSS violations](https://github.com/kaltura/moodle_plugin/issues/539): [PR #540](https://github.com/kaltura/moodle_plugin/pull/540)

## Move to the plugins to `public` folder
With Moodle 5 and up, plugins should reside in `public` folder so that we can merge it with Moodle core (5.0 and up).

Apply these PR and commit:
- [Issue #490: The sources in the MOODLE_501_DEV should all be in a public/ folder](https://github.com/kaltura/moodle_plugin/issues/490): [PR #534](https://github.com/kaltura/moodle_plugin/pull/534)
  ```sh
  git merge MOODLE_502-Issue#490
  ```
- **Resolve `.gitignore` conflict: combine both changes.**
  ```sh
  # Resolve conflicts in .gitignore manually: accept and merge both changes, then run:
  git add --update
  git merge continue
  ```
- Fix the plugin paths in workflow:
[Update plugin paths with 'public/' prefix in workflow files](https://github.com/ctam/kaltura-moodle_plugin/commit/d04e4a1b749a9fe82cebd76834d2e6adaaa11c82)
  ```sh
  git cherry-pick d04e4a1 
  ```

Push it to Github:
```sh
git push origin HEAD:UCSFCLE_502_STABLE
```

