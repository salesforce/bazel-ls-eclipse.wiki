## Prerequisites
1. Clone the following repositories:
    * [bazel-eclipse-ls](https://github.com/salesforce/bazel-eclipse-ls) - contains UI plugin (merely a connection provider to JDT.LS) and JDT.LS extension (Classpath container, project factory etc.)  
      ```
      git clone git@github.com:salesforce/bazel-eclipse-ls.git
      ```
    * [bazel-jdt-ls](https://github.com/salesforce/bazel-jdt-ls) - Eclipse JDT LS (slightly modified to support bazel extension)  
      ```
      git clone git@github.com:salesforce/bazel-jdt-ls.git
      ```

    * [bazel-ls-demo-project](https://github.com/salesforce/bazel-ls-demo-project) - project which will be used to test our plugin  
      ```
      git clone git@github.com:salesforce/bazel-ls-demo-project.git
      ```
      Also make sure that the project is built successfully by executing the following command in the root:  
      ```
      bazel build //...
      ```

2. Make sure you have an Eclipse distribution with PDE installed (included in Commiters and SDK editions)
3. JDK 8

## Starting a JDT.LS with Bazel support
1. Open an instance of Eclipse and import `bazel-jdt-ls` repository selecting all nested projects except `tests`:  
_File -> Open Projects from File System_
2. Import `bazel-eclipse-ls` making sure that `ui` and `tests` projects are unchecked:  
_File -> Open Projects from File System_
3. Open `org.eclipse.jdt.ls.tp.target` which can be found in the `org.eclise.jdt.ls.target` project. Set the platform defined in this file as active by pressing _Set as Active Target Platform_ in the top right corner.
4. As soon as the platform is set, make sure the are no errors in the _Problems view_
5. Start the server by choosing the following predefined launch configuration: `jdt.ls.socket-stream`

## Starting an instance with Bazel UI plugin
1. Open an instance of Eclipse and import `bazel-eclipse-ls` making sure that `tests` and `jdt.ls` projects are unchecked:  
_File -> Open Projects from File System_
2. Open `com.salesforce.b2eclipse.ui.target` which can be found in the `com.salesforce.b2eclipse.ui` project. Set the platform defined in this file as active by pressing _Set as Active Target Platform_ in the top right corner.
3. As soon as the platform is set, make sure the are no errors in the _Problems view_
4. Start an instance with plugin enabled by choosing the following predefined launch configuration:
      * `bazel-ui-debug` in case you want to connect to a language server through a socket and debug the server
      * `bazel-ui` in case you want to start language server as a separate process (jar)  
      **(Known limitation)** To make this work you have to be sure that `bazel-jdt-ls` and `bazel-eclipse-ls` repositories live next to each other. Also you have to build `bazel-jdt-ls` with Maven (_./mvnw clean verify_ in the root of the repository)
5. Once the test instance is started, locate project `bazel-ls-demo-project`, uncheck `Search for nested projects` and "Detect and configure project natures" options:  
_File -> Open Projects from File System_
6. Now you can make some edits in dependent modules and check if code completion works

## Problems you can face:
1. _Problems view_ continues to show some errors after the platform is set.
    * Try to rebuild the project (_Project -> Clean..._)
    * Try to reload the platform (same steps as making it active)
    * Try to restart the Eclipse
    * Make sure the proper Java runtime is set (JDK 8)
2. Nothing happens after the launch.
    * Open the _Console_ view manually and make sure there are no errors and _Terminate_ button is enabled. If not, try to run the server again.