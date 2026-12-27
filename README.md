# monoprice-amp-go

This library wraps the Monoprice amplifier serial protocol, defined [here](https://downloads.monoprice.com/files/manuals/10761_Manual_141028.pdf). A small tool to set the power and volume of a specified zone can be found in the cmd directory.

## Development

Run `make check` before opening a pull request; it runs the same checks as CI.

To release, run the **Release** workflow from `master` with the new version, such as `v0.1.0`. It checks the version against API changes, reruns CI, then creates the tag and GitHub release.
