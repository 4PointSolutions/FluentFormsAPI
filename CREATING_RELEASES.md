# FluentForms Release Instructions

The FluentForms project is made up of a series of interdependent maven projects.  When building the main project (from topmost `pom.xml`) maven looks after ordering the dependencies however the CI pipeline doesn't call the top level pom.xml because most of the time, it does not need to recompile all the dependent modules until a change is complete.  The purpose of the CI is to quickly determine if there's an compile issue.  Compiling everything is not quick.

The upshot of this is that a global change (like updating the library version) needs to be done in incremental stages.  The rest of this document describes the process.

## Updating the library version
The first step in producing a release is to update the library version in order to remove the `-SNAPSHOT` suffix.

1. Update the 3 `pom.xml` files under the `fluentforms` maven project.  Make sure you update the `fluentforms.core`dependency in the example project's `pom.xml` too.  Check in the updated files and wait for the CI job to finish successfully.
2. Update the 5 `pom.xml` files under `rest-services` maven project.  Make sure you update the `<fluentforms.version>` and `<rest-services.version>` properties in the top level `pom.xml` as well.  Check in the updated files and wait for the CI job to finish successfully.
3. Update the 2 `pom.xml` files under `fluentforms-spring-boot-autoconfigure` and `fluentforms-spring-boot-starter`.  Make sure you update the `<fluentforms.version>` in both `pom.xml` files and the `<fluentforms-autoconfigure.version>` property in the spring boot starter `pom.xml`.  Check in the updated files and wait for the CI job to finish successfully.
4. Update the 2 `pom.xml` files under `fluentforms-jersey-spring-boot-autoconfigure` and `fluentforms-jersey-spring-boot-starter`. Make sure you update the `<fluentforms.version>` and `<fluentforms-autoconfigure.version>` properties in the `fluentforms-jersey-spring-boot-autoconfigure`  `pom.xml` and the `<fluentforms.version>` and `<fluentforms-jersey-autoconfigure.version>` properties in the `fluentforms-jersey-spring-boot-starter`  `pom.xml`.  Check in the updated files and wait for the CI job to finish successfully.
5. Update the 3 `pom.xml` files under the Spring example projects, remembering to also update the `fluentforms.spring.boot.starter.version` properties in all three projects.  Check in the updated files and wait for the CI job to finish successfully.
6. Update the 2 remaining pom.xml files (that are parent pom files) - one under the `spring/` subdirectory and one in the repository root directory.    Check in the updated files and wait for the CI jobs to finish successfully.

Once all the `pom.xml` files have been updated and the CI jobs have finished, then the project is ready for release.

## Tagging the repository
Create a tag at the current commit with the name `v#_#_#` as on `v0.0.6`.

### Creating the release
Go to the GitHub repo page, select releases and manually create a release.
TODO:  Need more detail here

## Setting up for the next release
After tagging and creating the release, update the library version to the next SNAPSHOT using the Updating the library version section above.
