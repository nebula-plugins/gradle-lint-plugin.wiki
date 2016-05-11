The all dependency rule is a composite of recommended dependency hygiene rules.

To apply the rule, add:

    gradleLint.rules += 'overridden-dependency-version'

Currently, the all-dependency rule includes:

1. [overridden-dependency-version](https://github.com/nebula-plugins/gradle-lint-plugin/wiki/Overridden-Dependency-Version-Rule)
2. [unused-dependency](https://github.com/nebula-plugins/gradle-lint-plugin/wiki/Unused-Dependency-Rule)
3. [unused-exclude-by-dep](https://github.com/nebula-plugins/gradle-lint-plugin/wiki/Unused-Exclude-Rule)
4. [unused-exclude-by-conf](https://github.com/nebula-plugins/gradle-lint-plugin/wiki/Unused-Exclude-Rule)