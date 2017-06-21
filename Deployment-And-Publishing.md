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

3. Bump the version number in package.json.

    `npm version patch`

4. Push the dev branch.

    `git push`

5. Start a release by running.

    `git flow release start v[semantic-version-name]`

6. Push the release branch.

    `git push --set-upstream origin release/v[branch-name]`

7. Run flow:prepublish script.

    `npm run flow:prepublish`

8. Run the publish script.

    `npm publish`