Following steps should be followed to integrate current plugin with eclipse.jdt.ls:
* get fresh copy of eclipse.jdt.ls sources and import them in same eclipse workspace as a current plugin
* create file `BazelProjectImporter.java` in `org.eclipse.jdt.ls.core` module with following content:
<details><summary>click to expand</summary>
<p>

```java
package com.salesforce.b2eclipse;

import java.io.File;
import java.util.List;
import java.util.stream.Collectors;

import org.eclipse.core.runtime.CoreException;
import org.eclipse.core.runtime.IProgressMonitor;
import org.eclipse.core.runtime.OperationCanceledException;
import org.eclipse.jdt.ls.core.internal.AbstractProjectImporter;
import org.eclipse.jdt.ls.core.internal.JavaLanguageServerPlugin;
import org.eclipse.jdt.ls.core.internal.preferences.PreferenceManager;

import com.salesforce.b2eclipse.abstractions.WorkProgressMonitor;
import com.salesforce.b2eclipse.config.BazelEclipseProjectFactory;
import com.salesforce.b2eclipse.importer.BazelProjectImportScanner;
import com.salesforce.b2eclipse.model.BazelPackageInfo;
import com.salesforce.b2eclipse.runtime.impl.EclipseWorkProgressMonitor;

public final class BazelProjectImporter extends AbstractProjectImporter {

	private static final String WORKSPACE_FILE_NAME = "WORKSPACE";

	@Override
	public boolean applies(IProgressMonitor monitor) throws OperationCanceledException, CoreException {
		PreferenceManager preferencesManager = JavaLanguageServerPlugin.getPreferencesManager();
		if (preferencesManager != null && !preferencesManager.getPreferences().isImportBazelEnabled()) {
			return false;
		}
		if (!rootFolder.exists() || !rootFolder.isDirectory()) {
			return false;
		}
		File pomFile = new File(rootFolder, WORKSPACE_FILE_NAME);
		if (!pomFile.exists()) {
			return false;
		}
		return true;

	}

	@Override
	public void importToWorkspace(IProgressMonitor monitor) throws OperationCanceledException, CoreException {
		BazelProjectImportScanner scanner = new BazelProjectImportScanner();

		BazelPackageInfo workspaceRootPackage = scanner.getProjects(rootFolder);

		if (workspaceRootPackage == null) {
			throw new IllegalArgumentException();
        }
		List<BazelPackageInfo> bazelPackagesToImport =
				workspaceRootPackage.getChildPackageInfos().stream().collect(Collectors.toList());

		WorkProgressMonitor progressMonitor = new EclipseWorkProgressMonitor(null);

		BazelEclipseProjectFactory.IMPORT_BAZEL_SRC_PATH = JavaLanguageServerPlugin.getPreferencesManager().getPreferences().getImportBazelSrcPath();
		BazelEclipseProjectFactory.IMPORT_BAZEL_TEST_PATH = JavaLanguageServerPlugin.getPreferencesManager().getPreferences().getImportBazelTestPath();

		BazelEclipseProjectFactory.importWorkspace(workspaceRootPackage, bazelPackagesToImport, progressMonitor, monitor);
	}

	@Override
	public void reset() {

	}

}
```

</p>
</details>

* add next entry to Require-Bundle section of MANIFEST.MF:
```com.salesforce.b2eclipse.jdt.ls;bundle-version="0.1.0"```
* add to plugins.xml:
```
   <extension
         id="importers"
         point="org.eclipse.jdt.ls.core.importers">
         <importer
            id = "bazelProjectImporter"
            order ="299"
            class = "com.salesforce.b2eclipse.BazelProjectImporter"/> 
         ...
   </extension>
```
* manually apply patch to `org.eclipse.jdt.ls.core.internal.preferences.Preferences.java`:
<details><summary>click to expand</summary>
<p>

```java
public class Preferences {
	
	...

	/**
	 * Preference key to enable/disable bazel importer.
	 */
	public static final String IMPORT_BAZEL_ENABLED = "java.import.bazel.enabled";

	/**
	 * Preference key to change java classes src path for bazel importer.
	 */
	public static final String BAZEL_SRC_PATH = "java.import.bazel.src.path";

	/**
	 * Preference key to change java classes test path for bazel importer.
	 */
	public static final String BAZEL_TEST_PATH = "java.import.bazel.test.path";

	/**
	 * Default java class src path for bazel importer.
	 */
	public static final String BAZEL_DEFAULT_SRC_PATH = "/src/main/java";

	/**
	 * Default java class test path for bazel importer.
	 */
	public static final String BAZEL_DEFAULT_TEST_PATH = "/src/test/java";

	private boolean importBazelEnabled;
	private String importBazelSrcPath;
	private String importBazelTestPath;

        ...
    
	public Preferences() {

		...

		importBazelEnabled = false;
		importBazelSrcPath = BAZEL_DEFAULT_SRC_PATH;
		importBazelTestPath = BAZEL_DEFAULT_TEST_PATH;
	}

	public static Preferences createFrom(Map<String, Object> configuration) {

		...
		
		boolean importBazelEnabled = getBoolean(configuration, IMPORT_BAZEL_ENABLED, false);
		prefs.setImportBazelEnabled(importBazelEnabled);
		String importBazelSrcPath = getString(configuration, BAZEL_SRC_PATH, BAZEL_DEFAULT_SRC_PATH);
		prefs.setImportBazelSrcPath(importBazelSrcPath);
		String importBazelTestPath = getString(configuration, BAZEL_TEST_PATH, BAZEL_DEFAULT_TEST_PATH);
		prefs.setImportBazelTestPath(importBazelTestPath);
	}
}
```
</p>
</details>

* ensure `com.salesforce.b2eclipse.jdt.ls` plugin is checked in eclipse.jdt.ls run configuration