Mission 01

Repository Created

What I learned

An enterprise project starts with planning instead of coding.

Next

Create Maven Parent Project.



## Mission 02

Today I learned that XML itself does not know what a <project> tag means.

The meaning comes from the XML namespace.

This was the first step toward understanding Maven POM internals.


## Mission 02

### XML Namespace & Schema

Today I learned:

- XML does not know business rules.
- Namespace identifies the specification.
- Schema defines the rules.
- IntelliJ validates Maven POM using the schema.

## Mission 03

### modelVersion

Today I learned:

- modelVersion is NOT the Maven installation version.
- It defines the version of the POM model.
- Maven uses it to parse the project structure correctly.
## Mission 04

### groupId

Today I learned:

- groupId identifies the organization.
- It is part of Maven artifact identity.
- It usually follows the reverse domain naming convention.
- Our project uses: io.github.nur13171
## Mission 05

### artifactId

Today I learned:

- artifactId identifies a specific Maven module.
- Repository name and artifactId do not have to be the same.
- Our parent module uses the artifactId: platform-parent.
## Mission 06

### version

Today I learned:

- version is part of an artifact's identity.
- SNAPSHOT means the project is under development.
- Release versions are immutable.
- Semantic Versioning uses MAJOR.MINOR.PATCH.
## Mission 07

### packaging

Today I learned:

- Packaging defines the output artifact type.
- Parent projects use `pom` packaging.
- Libraries usually use `jar`.
- Web applications commonly use `war`.
- Packaging influences Maven's build lifecycle.


## Mission 09

### build

Today I learned:

- build is the entry point of Maven build configuration.
- Plugins live inside the build section.
- Even without plugins, Maven can build using default lifecycle bindings.

## Mission 10

### plugins

Today I learned:

- Plugins are the engines of Maven.
- Every build task is performed by a plugin.
- The build section contains plugin configuration.
- Maven can use default plugins even if none are explicitly declared.