Welcome to the gauge-automation-testing wiki!

1. This project uses NUnit, Selenium and Gauge.
2. Tests are run in FireFox.
3. You will need to create a local iis site (port 82) and publish the application to enable the tests to run.

Due to a Gauge/Visual Studio bug, the following workaround is necessary to get the tests to show in TestExplorer.
Once you clone the repository, do this:

1. Open a command prompt.
2. Navigate to the BookListing folder where the repository was cloned into.
3. Type the following:  gauge --init csharp
4. Open Visual Studio.
5. Build the solution.
6. Open Test Explorer. The tests should now show.