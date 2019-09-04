This example shows usage of spack environments to build the proxy application miniqmc using ECP gitlab-ci. ECP gitlab-ci refers to the OnyxPoint enhanced gitlab version that contains many security and feature improvements which allow ECP users to run gitlab-ci across multiple laboratory resources safely. This example is an in place build, using an existing directory in the builders $HOME directory.  It is a simple example using one build and one test stage.

spack builds miniqmc in the myminiqmc environment in the build stage, then in the test stage the myminiqmc environment is activated and the miniqmc application is executed.  This shows that by activating the environment the path to miniqmc is set.

This example is setup to run at ALCF on their test gitlab-ci environment.  To run elsewhere change the tags and variable settings.
