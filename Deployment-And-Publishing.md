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

2. Run flow:version script.

    `VERSION=[semantic-version-name] npm run flow:version`

3. Run flow:prepublish script.

    `npm flow:prepublish`

4. Run the publish script.

    `npm publish`