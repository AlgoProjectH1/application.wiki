WORKFLOW
============

1. Create a branch for the feature
2. Commit on the branch (develop the feature) -> don't forget to keep branch up-to-date with master
3. Make a Pull Request (when feature finished) -> Code review
4. Run tests
5. Merge branch on master
6. Run build with Travis CI
7. Send build result on Slack
8. Deploy on heroku

BUILD TRAVIS
============

```yml
before_build
    - git remote add heroku
    - npm install
    - set database_tests credentials
build
    - gulp tests
build_succeed
    - set database_prod credentials
    - git commit -am "Update"
    - git push heroku