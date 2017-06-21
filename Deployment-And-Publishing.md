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

    `git flow release start v[semantic-version-name]`

3. Bump the version number in package.json.

    `npm version [same-sematic-version-relase-name]`

4. Push the release branch.

    `git push --set-upstream origin release/v[branch-name]`

3. Run flow:prepublish script.

    `npm run flow:prepublish`

4. Run the publish script.

    `npm publish`