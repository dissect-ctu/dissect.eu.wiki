To add a member into DISsecT pages, first checkout to `developoment` branch.
```
git checkout development
git pull
```
then navigate to `_data/`
```
cd _data/
```
and add your info to `members.yml` file.

Please follow the structure of `members.yml` file.

To add your avatar, store your `<avatar_filename>.jpg` into `/assets/images/avatars` folder and add the following line to your section in `members.yml` file.
```
avatar: <avatar_filename> # without .jpg
```
Then notify @acsjakub or @tstdin to perform the merge to master branch.
