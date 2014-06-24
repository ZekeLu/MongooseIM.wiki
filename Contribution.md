## Issues
If you find any bugs or have any question regarding MongooseIM feel free to create a Github issue. Before opening new issue please make sure that the issue was not raised before (check also closed issues).

## Pull requests
Pull requests are more than welcome. If you implemented new feature or fixed a bug a want to improve MongooseIM fell free to send a pull request. Our travis CI will test it automatically and some of the team members will review the code.

## Dedicated tests
Created a pull request with changes requiring new tests? This is very simple with MongooseIM - travis integration ([#225](https://github.com/esl/MongooseIM/pull/225)). If travis discovers branch (in ejabberd_tests repo) named the same as the branch from which pull request was sent, it will use this branch and also comment the pull request so everyone know which tests are used.

> Assumptions, the branch from which pull request was created is called `awsome_feature`

### Local changes
The branch was created in the main repo [esl/MongooseIM](https://github.com/esl/MongooseIM). In this case create branch of the same name as branch used for the pull request (in our example `awsome_feature`) in [ejabberd_tests](https://github.com/esl/ejabberd_tests) repository. Travis scripts will use this branch to test the pull request.
### Own fork
The branch was created in your own fork of MongooseIM. In this case fork also [ejabberd_tests](https://github.com/esl/ejabberd_tests) (using the same account) and create branch of the same name as branch used for the pull request (in our example `awsome_feature`)   