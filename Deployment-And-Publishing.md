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