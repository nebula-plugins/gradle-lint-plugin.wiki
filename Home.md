The Gradle Lint plugin is a pluggable and configurable linter tool for identifying and reporting on patterns of misuse or deprecations in Gradle scripts and related files.  It is inspired by the excellent ESLint tool for Javascript and by the formatting in NPM's [eslint-friendly-formatter](https://www.npmjs.com/package/eslint-friendly-formatter) package.

It assists a centralized build tools team in gently introducing and maintaining a standard build script style across their organization.

## Table of Contents

- [Usage](#usage)
- [Tasks](#tasks)
  - [Running the linter](#running-the-linter)
  - [Auto-fixing violations](#auto-fixing-violations)
  - [Generating a lint report](#generating-a-lint-report)
- [Force the linter to ignore a piece of code](#force-the-linter-to-ignore-a-piece-of-code)
- [Building your own rules](#building-your-own-rules)
  - [The `Rule` implementation](#the-rule-implementation)
  - [The properties file](#the-properties-file)
  - [Grouping rules](#grouping-rules)
- [Rule listing](#rule-listing)
  - [Included rules](#included-rules)
  - [Rule wish list](#rule-wish-list)
- [License](#license)