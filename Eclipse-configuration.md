Requirements: eclipse Juno version, with m2 pluggin and android pluggin.

It is done with 4 steps:

1. import maven projects: File -> Import -> Maven -> Existing Maven Projets => import all project under mydomo root.

2. import android project: File -> Import -> General -> Existing Projects into Workspace => import the android project.

3. run maven install from mydomo root to push packages in the local repository.

4. configure OSGi runtime in eclipse: Run -> Run configurations -> new OSGi Framework => selection all workspace pluggin but for target platform only these one:

 
* org.apache.felix.gogo.command
* org.apache.felix.gogo.runtime
* org.apache.felix.gogo.shell
* org.eclipse.equinox.console
* org.eclipse.osgi

It should run!


Experimental: for the web server (goal is to provide a web client to the engine)

5. Configure another OSGi runtime in eclipse. Check that "Jetty Target Components" are installed. Else installed them (Help->Install New Software->Juno->EclipseRT Target Platform Components->Jetty Target Components)

Run -> Run configurations -> new OSGi Framework (Web Server). => selection all workspace pluggin but for target platform only these one:

* javax.servlet
* org.apache.felix.gogo.command
* org.apache.felix.gogo.runtime
* org.apache.felix.gogo.shell
* org.eclipse.equinox.console
* org.eclipse.jetty.continuation
* org.eclipse.jetty.deploy
* org.eclipse.jetty.io
* org.eclipse.jetty.osgi.boot
* org.eclipse.jetty.security
* org.eclipse.jetty.server
* org.eclipse.jetty.servlet
* org.eclipse.jetty.util
* org.eclipse.jetty.webapp
* org.eclipse.jetty.xml
* org.eclipse.osgi
* org.eclipse.osgi.services

If you get the error: WARN:oejobis.DefaultJettyAtJettyHomeHelper:No default jetty started.
Just increase the start level of MyDomoWebServer bundle

another point: bundle org.eclipse.jetty.osgi.boot must be set to start level to 1

to run another port: -Dorg.osgi.service.http.port=8080