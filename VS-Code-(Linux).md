1. Install the required software:
   * latest [Visual Studio Code](https://code.visualstudio.com/)
   * [Node.js](https://nodejs.org/) v4.0.0 or higher
2. Fork and clone [this repository](https://github.com/redhat-developer/vscode-java)
3. `cd vscode-java`
4. Install the dependencies:
	```bash
	$ npm install
	```
5. Make sure the path to the JDK is set correctly. It is searched in the following order:
    * the java.home setting in VS Code settings (workspace then user settings)
    * the JDK_HOME environment variable
    * the JAVA_HOME environment variable
6. Before starting the JDT.LS with Bazel support make sure you've done the following changes to its code:
    * Open the class `org.eclipse.jdt.ls.core.internal.preferences.Preferences` and initialize the following fields properly: 
      ```
      BAZEL_DEFAULT_SRC_PATH = "/java/src"`;  
      ...
      boolean importBazelEnabled = getBoolean(configuration, IMPORT_BAZEL_ENABLED, true);
      ```
7. Start the JDT.LS (See [corresponding section of the dev guide](Developers-guide))
8. In the VS Code open the `vscode-java` project
9. In the debug viewlet, run the Launch Extension - JDTLS Client
10. Once the test instance in started, open the project bazel-ls-demo-project
