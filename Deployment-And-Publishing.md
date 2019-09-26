* [Setting up Git Flow](#Setup)
* [Step-by-Step instructions for a regular release](#Step-by-Step)
* [Instructions to hotfix/patch an earlier release](#step-by-step-to-hotfix-a-past-version)

# Setup
1. `git flow init`
2. Which branch should be used for bringing forth production releases? `master`
3. Which branch should be used for integration of the "next release"? `dev`
4. How to name your supporting branch prefixes? 
    * Feature branches?: return¬
    * Release branches?: return¬
    * Hotfix branches?: return¬
    * Support branches?: return¬
    * Version tag prefix? [] return¬

# Step-by-Step
1. Checkout the dev branch.

    `git checkout dev`

2. Start a release by running.

    `git flow release start [sematic-version-name-here]`

3. Bump the version manually in ./package.json and update the ./CHANGELOG.md.

4. **OPTIONAL:** Add, Commit and Push the release branch.

    `git push --set-upstream origin release/[branch-name-here]` **OR** <br />
    `git flow release publish [sematic-version-name-here]`

5. Finish the release by running.

    `git flow release finish [sematic-version-name-here]`

6. Push the dev branch.

    `git push`

7. Push the tag.

    `git push origin [sematic-version-name-here]` // pushes just single tag -- _BEST OPTION_ **OR**<br />
    `git push --tags` // pushes _all_ tags -- works, but may have unintended consequences

8. Run the publish script.

    `npm publish`

    Compiles src into lib, publishes the new version to NPM, checks out master, pushes master, and then checks you back into dev.

# Step-by-Step to "Hotfix" a past version

Sometimes it is necessary to release a newer patch of an older version of React CM UI. This often is required when fixing bugs in a release or hotfix branch of the HC back-office client application, whenever a newer React CM UI version has been published than the one referenced by the HC in said release or hotfix branch..

Example: the hotfix or release candidate is using React CM UI `6.1.0` but there is now also a React CM UI `6.2.0` (or `7.0.0`, etc.).  But we need to fix a blocking issue in `6.1.x`, i.e. we require a `6.1.1`.

This is a somewhat odd procedure, and the existing git flow automation won't do the right thing, so here are the manual steps.

1. Create a new hotfix branch from the tag of the version we wish to base things on.  Using our example of hot-fixing a `6.1.1` from `6.1.0` when latest is say `6.2.0`, do this:

    `git checkout -b hotfix/6.1.1 6.1.0`

2. Do all of the code fixes, and also bump the version in `package.json` and update `CHANGELOG.md` in this branch.  Important note for the Changelog: we want to keep it chronological.  So, eventually when we merge back to `dev`, we will want the entry for version `6.1.1` on the top (_above_ a higher version that was released earlier, e.g. `6.2.0`).

3. Do `npm publish --tag [some tag name]` to publish this version of React CM UI.   `[some tag name]` should be some "kebab-case" identifier that is terse but describes the reason for the patch, e.g. `date-picker-hotfix`.  It is important to include an npm tag so that this publish does not move the `latest` tag.  Moving `latest` is the default behavior, but we don't want that in this case; we want `latest` to continue pointing to the highest numbered version, latest and greatest, e.g. `6.2.0` or whatever.  Note that the npm post-publish command runs some git commands (pushing `dev` and `master` branches) and this may fail (because we might not have merged things or be completely up-to-date in `dev` and `master`); that's okay.  As long as the `npm publish` step itself succeeds, all is good.

4. _Switch back to the hotfix branch_ and manually create and push a Git tag from the latest commit in the hotfix branch. This is **very important**, in case we have the pleasure of doing this again, e.g. we need `6.1.2`!

    `git tag -a 6.1.1 -m "Tag version 6.1.1"`<br />
    `git push origin 6.1.1`

5. Now merge changes from the hotfix branch into `dev`.  This can be done with a lcoal merge, or a PR, or however you like.  Be on lookout for conflicts!  Some, like `package.json` version and `CHANGELOG.md` are expected and obvious, but of course the actual code could conflict too!

6. At this point, we can delete the hotfix branch.  And we should do another regular release from `dev` branch (i.e. let's also produce a `6.2.1` that has all the goodness from `6.2.0` plus our new bug fix).