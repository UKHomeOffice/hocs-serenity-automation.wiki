Environment details are stored within the `Environments` enum.

## Changing Environment Under Test
The environment under test is configurable at runtime with the following parameter: 

`-Denvironment=<environment_name>`

If no environment is specified in `-Denvironment=`, then the environment `SR2` will be used by default.