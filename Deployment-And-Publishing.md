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

    `git flow release start v$[sematic-version-name-here]`

3. Bump the version in package.json. [https://docs.npmjs.com/cli/version](https://docs.npmjs.com/cli/version)

    `npm version [sematic-version-name-here]`

4. Push the release branch.

    `git push --set-upstream origin release/[branch-name-here]`

5. Finish the release by running.

    `git flow release finish [sematic-version-name-here]`

6. Push the dev branch.

    `git push`

7. Push the tags.

    `git push --tags`

8. Run the publish script.

    `npm publish`