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

2. Bump the version. e.g. [https://docs.npmjs.com/cli/version](https://docs.npmjs.com/cli/version)

    `npm version patch`

3. Run the version script.

    `npm run flow:version`

4. Push new release branch.

    `git push --set-upstream origin release/[branch-name-here]`

6. Run the prepublish script.

    `npm run prepublish`

7. 