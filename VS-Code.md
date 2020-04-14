1. Install the required software:
   * latest [Visual Studio Code](https://code.visualstudio.com/)
   * [Node.js](https://nodejs.org/) v4.0.0 or higher (**up to 11.x**; doesn't work with 12 and 13)
2. Fork and clone [this repository](https://github.com/redhat-developer/vscode-java)
3. `cd vscode-java`
4. Install the dependencies:
	```bash
	$ npm install
	```
5. Make sure the path to the JDK is set correctly. It is searched in the following order:
    * the JDK_HOME environment variable
    * the JAVA_HOME environment variable
6. Start the JDT.LS (See [corresponding section of the dev guide](Developers-guide))
7. In the VS Code open the `vscode-java` project
8. Open [`settings.json`](https://code.visualstudio.com/docs/getstarted/settings#_settings-file-locations) (**User**) and append the following fields:
```javascript
{
    // ...
    "java.import.bazel.enabled": true,
    "java.import.bazel.src.path": "/java/src",
}
```
9. In the debug viewlet, run the Launch Extension - JDTLS Client
10. Once the test instance in started, open the project bazel-ls-demo-project
11. Open any `.java` file to check whether code navigation (or completion) works. 