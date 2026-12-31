# Changelog

## v4.4.0-preview.3 - 2026-12-31

### Internal

DevOps changes only.
## v4.4.0-preview.2 - 2026-12-19

### deps

- add using-s to DBp and upgrade assemblies in DPp to 10.0.15
- refreshed packages.lock.json

## v4.4.0-preview.1 - 2026-12-18

### Added

- extend the schemas of the dif-shared.sh configuration and customization files
- rename is_toolchain to isToolchain and explain held files

### Internal

- list review findings bottom-up, by current line number
- add new rule to CONVENTIONS.md
- extend the document with:
- improve comments about the toolchain files in the SoT files `diff-shared.config.json` and `diff-shared.custom.json`

## v4.3.2-preview.3 - 2026-12-07

### Internal

- add warning that 'global.json' must not contain comments or trailing commas.

## v4.3.2-preview.2 - 2026-12-07

### Internal

- add warning that 'global.json' must not contain comments or trailing commas.

## v4.3.2-preview.1 - 2026-12-05

### Fixed

- change AutoMerge.yaml `on:` from `pull_request_target` to `pull_request`

## v4.3.1 - 2026-12-01

See prereleases below.

## v4.3.1-preview.1 - 2026-12-01

### Internal

- update .gitignore

## v4.3.0 - 2026-12-01

See prereleases below.

## v4.3.0-preview.3 - 2026-12-01

### Internal

- update vm2.TestUtilities to 2.1.8

## v4.3.0-preview.2 - 2026-12-01

### Internal

- fix grammar in a comment

## v4.3.0-preview.1 - 2026-11-30

### Added

- git-cliff, yaml files, CONVENTIONS

### Fixed

- replaced all backticks in CI.yaml with quotes

### deps

- moved global.json DPp and DBp to the top of the diff-share config file

## v4.2.1-preview.11 - 2026-11-16

### Fixed

- Bash 5.3 fixes

## v4.2.1-preview.10 - 2026-11-14

### Fixed

- update packages
- variable references in Bash 5.3

### Internal

- fixes and updates of CONVENTIONS.md
- add missing rules
- diff-shared
- add new rule
- upgrade .NET SDK to 10.0.404
- document the new .NET SDK strategy (dotnet-install.sh vs apt, global.json) in CONVENTIONS.md (ready for diff-shared)

## v4.2.1-preview.9 - 2026-10-28

### Internal

- add text that proposes that most Error.Codes are defined in `public const string ErrorCode = "..."`

## v4.2.1-preview.8 - 2026-10-28

### Fixed

- the canonical CI.yaml: the gate job is now named ${{ github.event_name == 'push' && 'Postrun-CI (push)' || 'Postrun-CI' }}, with a comment explaining why renaming is the only fix

### Internal

- update changelog for v4.2.1-preview.8
- add text that proposes that most Error.Codes are defined in `public const string ErrorCode = "..."`

## v4.2.1-preview.8 - 2026-10-25

### Fixed

- the canonical CI.yaml: the gate job is now named ${{ github.event_name == 'push' && 'Postrun-CI (push)' || 'Postrun-CI' }}, with a comment explaining why renaming is the only fix

## v4.2.1-preview.7 - 2026-10-25

### Fixed

- remove labels
- leftover remove remove_traps

## v4.2.1-preview.6 - 2026-10-22

### Fixed

- instead of examples/*.lock.json -> examples/packages.lock.json

## v4.2.1-preview.5 - 2026-10-19

### Internal

DevOps changes only.
## v4.2.1-preview.4 - 2026-10-19

### Internal

DevOps changes only.
## v4.2.1-preview.3 - 2026-10-15

### Internal

- removed a parameter that does not exist any more from the documenting comment
- update NuGet package versions in Directory.Packages.props
- upgrade .NET SDK to 10.0.402
- update lock files

## v4.2.1-preview.2 - 2026-10-12

### Internal

- extend CONVENTIONS.md with missing repositories and $VM2_REPOS rules
- extend CONVENTIONS.md with missing repositories and $VM2_REPOS rules

## v4.2.1-preview.1 - 2026-10-12

### Fixed

- address Copilot comments

### Internal

- promote to stable v4.2.0
- update changelog for v4.2.0

## v4.2.0 - 2026-10-10

See prereleases below.

## v4.2.0-preview.1 - 2026-10-10

### Internal

- promote to stable v4.1.0
- update changelog for v4.1.0

## v4.1.0 - 2026-10-10

See prereleases below.

## v4.1.0-preview.13 - 2026-10-10

### Added

- enhance post-actions with detailed manual instructions for repository setup
- add setup-repo.sh and diff-shared.sh as post-actions

### Internal

- removed README instructions for repository setup

### Removed

- --current-branch

## v4.1.0-preview.12 - 2026-10-07

### Internal

- update NuGet package versions in Directory.Packages.props

## v4.1.0-preview.11 - 2026-10-07

### Internal

- update NuGet package versions in Directory.Packages.props

## v4.1.0-preview.10 - 2026-10-06

### Removed

- xunit.v3.runner.inproc from D.P.p. in the SoT

## v4.1.0-preview.9 - 2026-10-05

### Fixed

- remove unnecessary gh_escape from workflow parameters

## v4.1.0-preview.8 - 2026-10-05

### Fixed

- remove unnecessary gh_escape

## v4.1.0-preview.7 - 2026-10-04

### Internal

DevOps changes only.
## v4.1.0-preview.6 - 2026-10-04

### Internal

DevOps changes only.
## v4.1.0-preview.5 - 2026-10-04

### Added

- add --gh-escape option to dump_vars functions in workflows
- make preprocessor-symbols input optional in CI workflows

## v4.1.0-preview.4 - 2026-10-03

### Internal

- diff-shared

## v4.1.0-preview.3 - 2026-10-03

### Internal

- update conventions for resource identifiers to emphasize URN usage and security considerations

## v4.1.0-preview.2 - 2026-10-03

### Internal

- remove RebuildBenchHistory workflow file
- correct typo in NuGet server documentation

## v4.1.0-preview.1 - 2026-10-03

### Added

- Update GitHub Actions workflows for NuGet package release

### Fixed

- change the MinVerDefaultPreReleaseIdentifiers to preview.0; separate artifacts output layout settings with a comment
- update nuget_username handling to support default value; add comments for custom URL assumptions
- add message that outputs the value of the property  IncludeSymbols

### Internal

- drop UTF-8 BOM from *.cs files; standardize on charset = utf-8
- streamline argument handling in dump_vars and args_to_github_output functions in workflows
- Refactor GitHub Actions workflows and configuration files for improved NuGet publishing
- Update CI and Prerelease workflows to remove unused preprocessor symbols and add job dependencies
- update vm2.TestUtilities package version to 2.1.6

## v4.0.2-preview.2 - 2026-08-02

### Internal

- update NuGet username in workflows for consistency

## v4.0.2-preview.1 - 2026-08-02

### Internal

- promote to stable v4.0.1
- update changelog for v4.0.1
- remove unused package-projects-len output from workflows

## v4.0.1 - 2026-07-31

See prereleases below.

## v4.0.1-preview.4 - 2026-07-31

### Internal

- update NuGet username in workflows and bump vm2.TestUtilities version to 2.1.4

## v4.0.1-preview.3 - 2026-07-29

### Internal

- update vm2.TestUtilities package version to 2.1.4

## v4.0.1-preview.2 - 2026-07-29

### Internal

- update Copilot instructions header to reflect correct package name

## v4.0.1-preview.1 - 2026-07-29

### Internal

- promote to stable v4.0.0
- update changelog for v4.0.0
- enhance conventions for instance and extension methods
- update conventions to include interface honesty and AI co-authorship guidelines
- update conventions to include interface honesty and AI co-authorship guidelines
- update conventions to clarify exception handling and testing requirements for value types and monadic types
- update conventions and package versions for consistency and clarity
- update package versions for Microsoft.SourceLink.GitHub, Microsoft.Extensions.DependencyInjection, and Microsoft.Extensions.Logging.Abstractions for consistency
- update package versions for consistency across project and templates
- update System.CommandLine to 2.0.10, Microsoft.Testing.Extensions.CodeCoverage to 18.9.0, and NSubstitute to 6.0.0 for consistency
- update package versions for consistency across Directory.Packages.props and lock files

## v4.0.0 - 2026-07-03

See prereleases below.

## v4.0.0-preview.1 - 2026-07-03

### Internal

- promote to stable v3.3.8
- update changelog for v3.3.8
- **BREAKING:** update template metadata and classifications in template.json

## v3.3.8 - 2026-06-29

See prereleases below.

## v3.3.8-preview.1 - 2026-06-29

### Internal

- promote to stable v3.3.7
- update changelog for v3.3.7
- minor changes in README.md

## v3.3.7 - 2026-06-29

See prereleases below.

## v3.3.7-preview.1 - 2026-06-29

### Internal

- promote to stable v3.3.6
- update changelog for v3.3.6
- update conventions for implicit usings in .github/CONVENTIONS.md
- update conventions for implicit usings in .github/CONVENTIONS.md
- change `.github/copilot-instructions.md` to refer to both `CONVENTIONS.md` AND to `../CLAUDE.md`

## v3.3.6 - 2026-06-22

See prereleases below.

## v3.3.6-preview.4 - 2026-06-22

### Internal

- diff-shared

## v3.3.6-preview.3 - 2026-06-22

### Internal

- update test project usings to use Microsoft.Extensions.TimeProvider.Testing

## v3.3.6-preview.2 - 2026-06-22

### Internal

- update actions/checkout to v7 in workflow files

## v3.3.6-preview.1 - 2026-06-22

### Fixed

- update NuGet source name in release instructions
- clarify instructions for uninstalling previous template version
- update conventions for async handling and error management

### Internal

- update changelog for v3.3.5
- update workflow names and descriptions for clarity; add common package references and usings
- update cache clearing workflows and add Microsoft.Extensions.TimeProvider.Testing package
- simplify pull request template by removing checklist and adding additional notes section

## v3.3.5 - 2026-06-20

See prereleases below.

## v3.3.5-preview.1 - 2026-06-20

### Fixed

- update NuGet source name in installation instructions

### Internal

- promote to stable v3.3.4
- update changelog for v3.3.4

## v3.3.4 - 2026-06-20

See prereleases below.

## v3.3.4-preview.6 - 2026-06-20

### Fixed

- update vm2.TestUtilities package version to 2.1.2

## v3.3.4-preview.5 - 2026-06-19

### Internal

- sync CONVENTIONS.md; add benchmarks command lines

## v3.3.4-preview.4 - 2026-06-18

### Fixed

- drop TOC from AI docs - they don't need it

## v3.3.4-preview.3 - 2026-06-18

### Internal

- update CLAUDE.md to enhance table of contents and structure

## v3.3.4-preview.2 - 2026-06-17

### Internal

- update README and CLAUDE files for improved clarity and structure

## v3.3.4-preview.1 - 2026-06-15

### Internal

- promote to stable v3.3.3
- update changelog for v3.3.3
- update Copilot instructions and add Claude AI local settings

## v3.3.3 - 2026-06-15

See prereleases below.

## v3.3.3-preview.1 - 2026-06-15

### Fixed

- add .claude/ to .gitignore

### Internal

- promote to stable v3.3.2
- update changelog for v3.3.2
- diff-shared sync, no code changes
- sync, no code changes
- enhance documentation and repository layout
- update README.md as well as the AI docs
- correct filename of RefreshLockFiles.yaml
- rename RefreshLockfiles.yaml workflow
- add RefreshLockFiles.yaml workflow

## v3.3.2 - 2026-06-12

See prereleases below.

## v3.3.2-preview.1 - 2026-06-12

### Fixed

- correct bash code block formatting in release notes

## v3.3.1 - 2026-06-12

See prereleases below.

## v3.3.0 - 2026-06-11

See prereleases below.

## v3.3.0-preview.1 - 2026-06-11

### Added

- add upgrade reminder step to GitHub Actions workflow

### Internal

- promote to stable v3.2.0
- update changelog for v3.2.0

## v3.2.0 - 2026-06-11

See prereleases below.

## v3.2.0-preview.2 - 2026-06-11

### Internal

- changed comments and UI for clarity
- update cache-pattern description for clarity

## v3.2.0-preview.1 - 2026-06-11

### Added

- add RebuildBenchmarkHistory workflow and update diff-shared.config.json

## v3.1.3-preview.2 - 2026-06-10

### Internal

- update vm2.TestUtilities version to 2.1.1

## v3.1.3-preview.1 - 2026-06-10

### Internal

- promote to stable v3.1.2
- update changelog for v3.1.2
- update uninstall and install command for vm2.Templates in README

## v3.1.2 - 2026-06-10

See prereleases below.

## v3.1.2-preview.2 - 2026-06-10

### Internal

- update Microsoft.NET.ILLink.Tasks version to 10.0.9 in packages.lock.json

## v3.1.2-preview.1 - 2026-06-10

### Fixed

- correct variable naming in EditorConfig and update .gitignore for BenchmarkArtifacts

### Internal

- promote to stable v3.1.1
- update changelog for v3.1.1

## v3.1.1 - 2026-06-08

See prereleases below.

## v3.1.1-preview.3 - 2026-06-08

### Internal

- update vm2.TestUtilities to version 2.1.0

## v3.1.1-preview.2 - 2026-06-08

### Internal

- clean up changelog formatting in cliff.prerelease.toml

## v3.1.1-preview.1 - 2026-06-08

### Added

- add max generation collection thresholds to CI environment variables

### Internal

- update changelog for v3.1.0
- update Microsoft.Testing.Extensions.CodeCoverage to version 18.8.0

## v3.1.0 - 2026-06-08

See prereleases below.

## v3.1.0-preview.1 - 2026-06-07

### Added

- surface GC-collection threshold vars in CI template

## v3.0.7-preview.4 - 2026-06-06

### Internal

DevOps changes only.

## v3.0.7-preview.3 - 2026-06-06

### Internal

DevOps changes only.

## v3.0.7-preview.2 - 2026-06-06

### Internal

DevOps changes only.

## v3.0.7-preview.1 - 2026-06-06

### Fixed

- update SPDX license identifier and copyright year in template files

### Internal

- promote to stable v3.0.6
- update changelog for v3.0.6

## v3.0.6 - 2026-06-05

See prereleases below.

## v3.0.6-preview.1 - 2026-06-05

### Fixed

- remove trailing newline from file header template in .editorconfig

### Internal

- promote to stable v3.0.5
- update changelog for v3.0.5

## v3.0.5 - 2026-06-05

See prereleases below.

## v3.0.5-preview.1 - 2026-06-05

### Fixed

- update commit prefix for git-cliff to include 'tests' and adjust documentation

### Internal

- promote to stable v3.0.4
- update changelog for v3.0.4

## v3.0.4 - 2026-06-05

See prereleases below.

## v3.0.4-preview.1 - 2026-06-05

### Fixed

- remove trailing newline from file header template in .editorconfig

### Internal

- promote to stable v3.0.3
- update changelog for v3.0.3
- add guideline for using [GeneratedRegex(...)] in .NET 8+ code

## v3.0.3 - 2026-06-04

See prereleases below.

## v3.0.3-preview.2 - 2026-06-04

### Internal

- add a blank line to avoid MD031 in README

## v3.0.3-preview.1 - 2026-06-04

### Internal

- promote to stable v3.0.2
- update changelog for v3.0.2
- update README with uninstall and install instructions to avoid template conflicts

## v3.0.2 - 2026-06-04

See prereleases below.

## v3.0.2-preview.4 - 2026-06-04

### Fixed

- streamline the dev. environment for multi-OS/multi-IDE and for consistent configuration of AI

## v3.0.2-preview.3 - 2026-06-04

### Fixed

- VS2026 test compatibility

## v3.0.2-preview.2 - 2026-06-01

### Internal

- enhance Copilot instructions for clarity on shared conventions

## v3.0.2-preview.1 - 2026-06-01

### Internal

- promote to stable v3.0.1
- update changelog for v3.0.1
- update .gitattributes comments for clarity on line endings
- update project configurations and conventions for Visual Studio compatibility

## v3.0.1 - 2026-05-29

See prereleases below.

## v3.0.1-preview.1 - 2026-05-29

### Internal

- promote to stable v3.0.0
- update changelog for v3.0.0
- update vm2.TestUtilities to Version 2.0.1

## v3.0.0 - 2026-05-29

See prereleases below.

## v3.0.0-preview.8 - 2026-05-29

### Internal

- simplified Directory.Build.props in the template

## v3.0.0-preview.7 - 2026-05-29

### Internal

- set property `IsProductProject` for template projects too

## v3.0.0-preview.6 - 2026-05-29

### Internal

- simplify vm2.Templates.csproj by making Directory.Build.props inclusive for template projects too

## v3.0.0-preview.5 - 2026-05-29

### Internal

- change "test/" to "tests/"

## v3.0.0-preview.4 - 2026-05-28

### Fixed

- update line endings and add AOT and trimming guidelines in project files

## v3.0.0-preview.3 - 2026-05-28

### Fixed

- correct path format for BUILD_PROJECTS in CI workflow

## v3.0.0-preview.2 - 2026-05-28

### Fixed

- correct PackageProjectUrl and rename test folder to tests for consistency

## v3.0.0-preview.1 - 2026-05-28

### Internal

- **BREAKING:** follow conventions for project names, directories, namespaces, assembly names
- **BREAKING:** changed the conventions: assembly name should match the namespace. Renamed the test folder tests for consistency with namespaces, assemblies, benchmarks folder and examples folder
- simplify IsProductProject condition in Directory.Build.props
- explicitly set OutputType in project files for consistency
- update test and benchmark project files to follow naming conventions and improve clarity
- update project file to remove explicit AssemblyName for consistency with conventions

## v2.0.4-preview.3 - 2026-05-26

### Internal

- update vm2.TestUtilities to v2.0.1

## v2.0.4-preview.2 - 2026-05-26

### Internal

- upgrade vm2.TestUtilities to v2.0.0

## v2.0.4-preview.1 - 2026-05-26

### Internal

- promote to stable v2.0.3
- update changelog for v2.0.3
- update vm2.TestUtilities to v1.5.3

## v2.0.3 - 2026-05-26

See prereleases below.

## v2.0.3-preview.2 - 2026-05-26

### Fixed

- update copyright year in Directory.Build.props

### Internal

- cosmetic change

## v2.0.3-preview.1 - 2026-05-26

### Fixed

- remove outdated System.CommandLine package version

### Internal

- promote to stable v2.0.2
- update changelog for v2.0.2

## v2.0.2 - 2026-05-26

See prereleases below.

## v2.0.2-preview.2 - 2026-05-26

### Fixed

- disable AoT, refactor Directory.Build.props
- clarify comment for repo-specific package references in Directory.Build.props
- update vm2.TestUtilities package version to 1.5.2
- minimize the package references and structure in Directory.Build.props and Directory.Packages.props
- add version of MinVer

## v2.0.2-preview.1 - 2026-05-21

### Internal

- promote to stable v2.0.1
- update changelog for v2.0.1

## v2.0.1 - 2026-05-21

See prereleases below.

## v2.0.1-preview.3 - 2026-05-21

### Fixed

- correct wording in conventions document for clarity

## v2.0.1-preview.2 - 2026-05-21

### Internal

- update vm2.TestUtilities package version to 1.5.1 and adjust comments for clarity

## v2.0.1-preview.1 - 2026-05-21

### Internal

- promote to stable v2.0.0
- update changelog for v2.0.0
- update README to include global installation instructions for templates

## v2.0.0 - 2026-05-21

See prereleases below.

## v2.0.0-preview.10 - 2026-05-20

### Fixed

- restored accidentally deleted parts

## v2.0.0-preview.9 - 2026-05-20

### Internal

- after running diff-shared.sh

## v2.0.0-preview.8 - 2026-05-20

### Fixed

- improve descriptions for skip options in CI workflow
- minor grammar mistakes
- UI phrasing

## v2.0.0-preview.7 - 2026-05-20

### Added

- add skip flags for benchmarks, tests, and packages in CI workflow
- add skip flags

### Fixed

- description of skip-packages
- messages

## v2.0.0-preview.6 - 2026-05-20

### Internal

DevOps changes only.

## v2.0.0-preview.5 - 2026-05-19

### Internal

- Bump the minor-and-patch group with 12 updates
- SDK version

## v2.0.0-preview.4 - 2026-05-15

### Internal

- update CONVENTIONS.md to use TimeProvider

## v2.0.0-preview.3 - 2026-05-13

### Added

- add NSubstitute package reference to test projects

## v2.0.0-preview.2 - 2026-05-13

### Added

- add NSubstitute package reference to test projects

## v2.0.0-preview.1 - 2026-05-13

### Added

- update diff tool to delta and add telemetry opt-out settings

## v1.3.0-preview.1 - 2026-04-30

### Added

- update conventions.md and claude.md for vm2 package structure and guidelines:
- add environment variables for .NET configuration in CI workflows

### Fixed

- commit prefix
- change the dependabot's commit message prefix

### Internal

- update CONVENTIONS.md for scope and depth and README.md for improved Markdown formatting
- streamline CI workflow by replacing custom input gathering with reusable action
- update dependency, clean-up CHANGELOG.props
- addressed copilot comments

## v1.2.3-preview.6 - 2026-04-24

### Fixed

- adjust template formatting for changelog headers and body

## v1.2.3-preview.5 - 2026-04-23

### Internal

- enhance README code example guidelines for clarity and completeness

## v1.2.3-preview.4 - 2026-04-23

### Fixed

- update regex patterns for source exclusions in coverage settings for Windows and Linux compatibility

## v1.2.3-preview.3 - 2026-04-22

### Internal

- clean up changelog by removing unnecessary whitespace and empty lines

## v1.2.3-preview.2 - 2026-04-22

### Internal

- diff-shared

## v1.2.3-preview.1 - 2026-04-22

### Fixed

- enhance CI and prerelease workflows with improved error handling and environment setup

### Internal

- add shared conventions document for vm2 packages for claude

## v1.2.2-preview.4 - 2026-04-22

### Internal

- upgrade packages and remove vulnerable package versions from Directory.Packages.props

## v1.2.2-preview.3 - 2026-04-22

### Internal

- upgrade packages and remove vulnerable package versions from Directory.Packages.props

## v1.2.2-preview.2 - 2026-04-22

### Internal

DevOps changes only.

## v1.2.2-preview.1 - 2026-04-20

### Internal

- fix formatting in changelog body for consistency

## v1.2.2 - 2026-04-17

See prereleases below.

## v1.2.1-preview.5 - 2026-04-17

### Internal

- update dependencies
- remove obsolete packages.lock.json file
- add packages.lock.json for dependency management
- add pull request template for better contribution guidelines
- update pull request template to remove performance and test coverage checks

## v1.2.1-preview.4 - 2026-04-15

### Internal

- promote to stable v1.2.1
- update changelog for v1.2.1
- add workflow to refresh NuGet lock files

## v1.2.1 - 2026-04-14

See prereleases below.

## v1.2.1-preview.3 - 2026-04-14

### Internal

- sync round-3 changelog templates and bump TestUtilities to 1.4.4

## v1.2.1-preview.2 - 2026-04-14

### Internal

- update changelog template formatting for consistency - addressed GH copilot review messages

## v1.2.1-preview.1 - 2026-04-14

### Fixed

- prevent prerelease pointer duplication

## v1.2.0 - 2026-04-14

### Internal

- promote to stable v1.2.0
- update changelog for v1.2.0

## v1.2.0 - 2026-04-14

See prereleases below.

## v1.2.0-preview.3 - 2026-04-13

### Internal

- bump vm2.TestUtilities to 1.4.2 and harden docs parser regex
- remove duplicate version sections

## v1.2.0-preview.2 - 2026-04-13

### Internal

- clean-up the changelog

## v1.2.0-preview.1 - 2026-04-13

### Added

- add prerelease reminder and normalize cliff parser rules

## v1.1.0 - 2026-04-12

### Internal

- promote to stable v1.1.0
- update changelog for v1.1.0

## v1.1.0-preview.1 - 2026-04-12

### Added

- this is now the source of truth for diff-shared.sh. Added PULL_REQUEST_TEMPLATE.md and .gitmessage - commit message template
- add support for .slnx files in .gitattributes

## v1.0.0 - 2026-04-11

### Internal

- promote to stable v1.0.0
- update changelog for v1.0.0

## v1.0.0-preview.2 - 2026-04-11

### Added

- add example program to the template

### Fixed

- details in the template
- in CI build the solution, not the project
- update copyright year to 2025-2026 in license files and .editorconfig
- remove unnecessary attributes from EchoBenchmarks class
- update workflow configurations to use pull_request_target and set default for SAVE_PACKAGE_ARTIFACTS
- add missing attributes for JSON and Markdown export in EchoBenchmarks class
- update CI and workflow configurations to set default values for environment variables and improve logging
- update DisableTestingPlatformServerCapability condition for Visual Studio builds
- update git-cliff template for v2.x compatibility
- add blank line for improved readability in changelog template
- update vm2.TestUtilities package version to 1.4.0
- update MyPackageApiTests class constructor to include ITestOutputHelper dependency
- update changelog format, remove obsolete configuration files, and adjust project namespace

### Internal

- diff-shared

## v1.0.0-preview.1 - 2026-03-26

### Internal

DevOps changes only.

## Usage Notes

> [!TIP] Be disciplined with your commit messages and let git-cliff do the work of updating this file.
>
> **Added:**
>
> - add new features here
> - commit prefix for git-cliff: `feat:`
>
> **Changed:**
>
> - add behavior changes/refactors here
> - commit prefix for git-cliff: `refactor:`
>
> **Fixed:**
>
> - add bug fixes here
> - commit prefix for git-cliff: `fix:`
>
> **Performance**
>
> - add performance improvements here
> - commit prefix for git-cliff: `perf:`
>
> **Removed**
>
> - add removed/obsolete items
> - commit prefix for git-cliff: `revert:` or `remove:`
>
> **Security**
>
> - add security-related changes
> - commit prefix for git-cliff: `security:`
>
> **Internal**
>
> - add internal changes here
> - commit prefix for git-cliff: `refactor:`, `doc:`, `docs:`, `style:`, `test:`, `tests:`, `chore:`, `ci:`, `build:`
>
> **Skipped by git-cliff**
>
> - commit prefix: `ci:`, `devops:`, `build:`
>

## References

This format follows:

- [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
- [Semantic Versioning](https://semver.org/)
- Version numbers are produced by [MinVer](./ReleaseProcess.md) from Git tags.
