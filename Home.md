### drx-utils

We have identified problems with the drbd-utils code and decided to fix them. 

The problems we have identified are that the logic that limits the degree of freedom of the drbd resource configuration file is contained within the CLI command implementation.
We want to modify these restrictive logic to use the drbd resource configuration files freely or for the purpose we want.

The source code is released under the GPL v2 license of the original drbd-utils.

