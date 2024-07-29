![development](https://user-images.githubusercontent.com/7110113/184558441-dc2783c1-0447-489d-9bde-b99d63b6d4b7.png)

<p>&nbsp;</p>

## How to Get Involved

The Onion Dev Team are an open and friendly bunch that welcomes contributors and collaborators.

If you are a developer wishing to support the project by getting involved, or if you have a specific feature you would like to implement yourself, please feel free to reach out.

The best way to do this is to contact a member of the [Core Team](https://github.com/OnionUI/Onion/wiki/Acknowledgments) by joining the _Retro Game Handhelds_ [discord server](https://discord.gg/Jd2azKX).
When you've joined the server, you will find a _Miyoo Mini_ [specific channel](https://discord.com/channels/529983248114122762/891336865540620338/) which also includes an [_Onion - Dev Thread_](https://discord.com/channels/529983248114122762/1007796369785897090) for development activities.

<p>&nbsp;</p>

## General guidelines


### The static directory works like this:
* static/build: everything that will be overwriten on update - everything is packed in onion.pak
* static/configs: not overwritten, also saved in a configs.pak for reset functionality
* static/dist: anything that will be included in install zip
* static/packages: same as static/build, separated for easier access (will end up in: build/App/PackageManager/data)

### Contributing workflow
* Choose issue/feature to work on
* Create a branch and start work
* Commit to branch until work is done
* Create a PR and ask for review
* In review: PR can need changes or be approved
* Complete any changes
* Merge with main (triggering a new pre-release)
* Done

### PR name prefix
* `FEAT`: A new feature
* `FIX`: A bug fix
* `DOCS`: Documentation only changes
* `STYLE`: Formatting, missing semi-colons, white-space, etc
* `REFACTOR`: A code change that neither fixes a bug nor adds a feature
* `PERF`: A code change that improves performance
* `TEST`: Adding missing tests
* `CHORE`: Maintain. Changes to the build process or auxiliary tools/libraries/documentation
* `I18N`: Internationalization
