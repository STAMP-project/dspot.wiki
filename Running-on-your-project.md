# Running **DSpot** on your project
You need to create a properties file providing information to **DSpot** about where to find sources and more. 
Let's imagine that we have a **Maven** multimodule project as follows:

```
myproject/
  |_ module1/
    |_ pom.xml
  |_ module 2/
    |_ pom.xml
```

Let's imagine you wish to run **DSpot** on `module1`. You need to create a properties file (e.g. `dspot.properties`),
that you can locate under `module1` and containing (for example):

```properties
# Relative path to the project root.
project=..
# Path to the current module where we want to execute DSpot, relative to the project root
targetModule=module1/
# Relative path to the source project from this properties file
src=src/main/java/
# Relative path to the test source project from this properties file
testSrc=src/test/java
# Java version used
javaVersion=8
# (Optional) Path to the output folder, default to "output_diversify"
outputDirectory=dspot-out/
# (Optional) Filter on the package name containing tests to be amplified ("example" => "example.*")
filter=example
```

You can then execute **DSpot** by using:

```
java -jar /path/to/dspot-LATEST-jar-with-dependencies.jar --path-to-properties dspot.properties
# or in maven
mvn exec:java -Dexec.mainClass="fr.inria.stamp.Main" -Dexec.args="--path-to-properties dspot.properties"
```

By default, **DSpot** will try to add assertions on all tests method inside your test suite that increase the mutation score.