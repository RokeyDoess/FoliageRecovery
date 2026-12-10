# Contributing

Bug reports, documentation fixes, and focused pull requests are welcome. Check [existing issues](https://github.com/RokeyDoess/FoliageRecovery/issues) and discuss larger changes before implementing them.

## Reporting a problem

Use the [issue forms](https://github.com/RokeyDoess/FoliageRecovery/issues/new/choose). Include your plugin, Paper, Java, and Aeternum Seasons versions, the command you ran, and whether you were previewing, recovering, resuming, or rolling back. Follow the [security policy](SECURITY.md) for security reports.

## Pull requests

Explain what changes for server owners and how you checked it. Update the documentation when commands, settings, or recovery behavior change.

Test changes that affect foliage selection, checkpoints, or rollback on a backed-up Paper world. Check that preview leaves blocks alone, recovery skips ambiguous or player-placed leaves, and a resumed run can be rolled back from its recorded segments. Leave worlds, server folders, logs, and recovery data out of commits.

## Build checks

Use JDK 21 or later and Maven 3.9 or later. Run `mvn verify` from the project root to run the tests and build the JAR under `target/`. GitHub Actions runs the same checks on pull requests.

Contributions use the project's [GPL-3.0 license](LICENSE).
