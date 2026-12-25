# Contributing to Sahu Event House

Design feedback, documentation fixes, test cases and focused Flutter changes are welcome.

## Choose a task

Search [existing issues](https://github.com/hemsagar1/seh-sahu-event-house/issues) before opening one. For a bug, include the platform, Flutter version, steps to reproduce, expected result and actual result. For a new feature, describe who needs it and how to tell when it works. Discuss larger changes before implementation.

## Set up a branch

Fork the repository on GitHub. Replace YOUR-USERNAME with your GitHub username and choose a branch name that describes your change.

```sh
git clone https://github.com/YOUR-USERNAME/seh-sahu-event-house.git
cd seh-sahu-event-house
git remote add upstream https://github.com/hemsagar1/seh-sahu-event-house.git
git fetch upstream
git switch -c docs/setup-notes upstream/main
flutter pub get
```

See the [setup guide](README.md#run-locally) for SDK requirements and run commands.

## Check your work

- For documentation, preview the Markdown and test relative links.
- For code, format the Dart files you changed with `dart format`, add tests for changed behavior, then run `flutter analyze` and `flutter test`.
- For UI changes, try the affected screen on a device or emulator. Include a screenshot with fictional data if it helps explain the change.

## Protect private information

Keep credentials, API keys, signing files, local Firebase configuration and customer records out of commits, logs, screenshots and issues. Use invented booking details. Inspect `git diff --cached` before committing. If a secret is exposed, revoke or rotate it and notify the maintainer privately without posting the value.

## Submit a pull request

Stage only the intended files, commit a short description and push your branch with `git push -u origin HEAD`. Open a pull request against `hemsagar1/seh-sahu-event-house:main`. Link the issue, explain what changed and list checks you ran, including any failures or skipped checks. Keep unrelated changes in separate pull requests.
