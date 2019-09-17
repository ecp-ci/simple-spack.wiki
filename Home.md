This example shows usage of spack environments to build the proxy application miniqmc using ECP gitlab-ci. ECP gitlab-ci refers to the OnyxPoint enhanced gitlab version that contains many security and feature improvements which allow ECP users to run gitlab-ci across multiple laboratory resources safely. This example is an in place build, using an existing directory in the builders $HOME directory.  It is a simple example using one build and one test stage.

spack builds miniqmc in the myminiqmc environment in the build stage, then in the test stage the myminiqmc environment is activated and the miniqmc application is executed.  This shows that by activating the environment the path to miniqmc is set.

This example is setup to run at ALCF on their test gitlab-ci environment.  To run elsewhere change the tags and variable settings.

In more detail, this example uses these features:
* Uses the feature only: Specifies that this CI pipeline will 'only' run when initiated via the the web GUI (CI / CD -> Pipelines -> Run Pipeline).
* Specify the stages for the CI pipeline: in this case there are two: build and test
* Specify the job control parameters, such as the batch scheduler environment variable settings and the tags which indicate which runner to use. tags identify help to identify the platform and scheduler the runner corresponds to.
* The spack environment feature is used. This allows you to create different sets of packages (environments) which one can use where you need a certain set of packages to accomplish a task.
* We build the miniqmc application using the batch runner and then execute it using the batch runner.   The .gitlab-ci.yml file could easily be modified to use the shell runner to build and then the batch runner to test.  That would be a typical use case.  There was no shell runner available on the ALCF gitlab test instance when this example was written and tested.

For more information contact me (Jim Galarowicz at jgalarowicz@newmexicoconsortium.org)

