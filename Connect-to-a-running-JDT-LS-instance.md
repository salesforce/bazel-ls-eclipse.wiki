## Connect to a running JDT LS instance from VS Code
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
6. In the VS Code open the `vscode-java` project
7. Open [`settings.json`](https://code.visualstudio.com/docs/getstarted/settings#_settings-file-locations) (**User**) and append the following fields:
```javascript
{
    // ...
    "java.import.bazel.enabled": true,
    "java.import.bazel.src.path": "/java/src",
}
```
Where `java.import.bazel.src.path` specifies a path to java sources relatively to the packages in your Bazel project. So it means that all of your packages must conform to this layout.

9. In the debug viewlet, run the Launch Extension - JDTLS Client
10. Once the test instance in started, open your Bazel project
11. Open any `.java` file and wait until the import process is finished (once spinner is stopped). Then you can check whether code navigation (or completion) works.

### Problems you can face
In case you've run into a problem not listed here and can't find a solution, [clean the workspace directory](https://github.com/redhat-developer/vscode-java/wiki/Troubleshooting#clean-the-workspace-directory) and try again.

1. Your Bazel project is being loaded too much time. First, close it. Restart the JDT LS and then try to follow the steps above once again (starting from step 9).