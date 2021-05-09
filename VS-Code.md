## Launch/Develop the project in VS Code
If you don't use VS Code for PDE development (specifically for [`bazel-ls-eclipse`](https://github.com/salesforce/bazel-ls-eclipse)) and just want to test how it works with already started JDT LS instance (e.g. through Eclipse) then __[proceed to the next section](#connect-to-a-running-jdt-ls-instance)__.
1. Open the project directory from a VS Code instance;
2. Install all the recommended extensions. You can do it in either ways:
   * Via popup prompt when you open the project. Click “Install All” and wait until the process is finished;
   * Manually. First open the Extensions tab and apply the @recommended filter. Then install the extensions one by one or all at once.  

   The required set of extensions includes:
   * [Java Extension Pack](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
   * [Eclipse PDE support](https://marketplace.visualstudio.com/items?itemName=yaozheng.vscode-pde)
3. Once the plugins are installed, wait until the target platform is loaded. Usually this process is started automatically. You will see a spinning icon in the status bar. More details can be found by clicking on the icon. If the process wasn’t started, locate the [target platform’s file](https://github.com/salesforce/bazel-ls-eclipse/blob/master/com.salesforce.b2eclipse.jdt.ls/com.salesforce.b2eclipse.jdt.ls.target) in the Explorer, right click on it and choose _Reload Target Platform_;
4. Launch the JDT LS with Bazel support. Locate the [launch file](https://github.com/salesforce/bazel-ls-eclipse/blob/master/com.salesforce.b2eclipse.jdt.ls/launch/jdt.ls.socket-stream.launch) in the Explorer, right click on it and choose _Debug PDE application_.

## Connect to a running JDT LS instance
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

## Problems you can face
In case you've run into a problem not listed here and can't find a solution, [clean the workspace directory](https://github.com/redhat-developer/vscode-java/wiki/Troubleshooting#clean-the-workspace-directory) and try again.

1. If you run the launch configuration in an Eclipse instance, it will override (reformat) some of its keys. E.g. `selected_target_plugins` will become `selected_target_bundles` with a slightly different format. In that case you won't be able to run the project in VS Code getting `ClassNotFoundException`. You will have to reset the changes to the launch configuration file to make it work again in VS Code.
2. Your Bazel project is being loaded too much time. First, close it. Restart the JDT LS and then try to follow the steps above once again (starting from step 9).