## Issues
If you find any bugs or have any question regarding MongooseIM, feel free to create a Github issue. Before opening a new issue please make sure that the issue was not raised before (check closed issues).

## Pull requests
Pull requests are more than welcome. If you want to implement a new feature, fix a bug or have an idea to improve MongooseIM, feel free to send a pull request. Our travis CI will test it automatically and some of the team members will review your code.

## Dedicated tests
Created a pull request with changes requiring new tests? With MongooseIM and travis integration ([#225](https://github.com/esl/MongooseIM/pull/225)), additional testing is easy as pie . If travis discovers a branch (in ejabberd_tests repo) named the same as the branch from which the pull request was sent, it will use this branch and also comment the pull request so everyone knows which tests are used.

> Assumptions, the branch from which the pull request was created is called `awsome_feature`

### Local changes
If the branch was created in the main repo [esl/MongooseIM](https://github.com/esl/MongooseIM), create a branch using the name of the branch used for the pull request (in our example `awsome_feature`) in [ejabberd_tests](https://github.com/esl/ejabberd_tests) repository. Travis scripts will use this branch to test the pull request.
### Own fork
If the branch was created in your own fork of MongooseIM please fork [ejabberd_tests](https://github.com/esl/ejabberd_tests) (using the same account) as well. Create a branch using the name of the branch used for the pull request (in our example `awsome_feature`)   