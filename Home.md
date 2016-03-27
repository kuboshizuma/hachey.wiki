# Hachey  command


## hachey ping

He responds "pong".


## hachey release hachi-comi

He makes pull request to release branch based of master branch.

# hachy

Hachey is hubot for application "hachi-comi".

He resides hachi-comi channel in slack also integrated with github, circle ci, capistrano.

# release procedure

1. You push develop branch ( it is all right that branch name is anything you like) and merge the branch to master branch.
2. If you want to deploy to production, in slack say "hachey release hachi-comi", and hachey make pull request to release branch based of master branch.
3. Check the pull request. If it is all right, merge it. Then circle ci deploy the release branch to production after test.

