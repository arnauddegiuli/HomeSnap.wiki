Requirements: eclipse Juno version, with m2 pluggin and android pluggin.

It is done with 4 steps:

1. import maven projects: File -> Import -> Maven -> Existing Maven Projets => import all project under mydomo root.

2. import android project: File -> Import -> General -> Existing Projects into Workspace => import the android project.

3. run maven install from mydomo root to push packages in the local repository.

4. configure OSGi runtime in eclipse: Run -> Run configurations -> new OSGi Framework => selection all workspace pluggin but for target platform only these one:

 
* org.apache.felix.gogo.command
* org.apache.felix.gogo.runtime
* org.apache.felix.gogo.shell
* org.eclipse.equinos.console
* org.eclipse.osgi

It should run!