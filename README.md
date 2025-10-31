# RWPerformance
RWPerformance is a Microsoft SQL Server solution that can be used to test performance of different database and SSIS scenarios.

## Usage
### 1. Update ETL configuration
Adjust the values in the following files:
- `RWPerformance\RWPerformanceETL\Config.dtsConfig`
  - \Package.Variables[User::Folder].Properties[Value] for storing the results
  - \Package.Variables[User::ServerName].Properties[Value] for the target SQL Server instance
- Line 45 of MoveSolution.ps1 contains the connectionstring that will be used to update all configuration files. Update it to match your environment.

Now run MoveSolution.ps1 to update the configuration in the SSIS packages.

### 2. Create the testfile
Run CreateTestFile.ps1 to create the test file. The settings will be taken from the configuration file you updated in the previous step.

### 3. Update the scenarios you would like to run
- `RWPerformance\Configuration\BufferSizes.Script.sql`
  - By default it is set to only test a single buffersize in order to quickly test the setup.
  - After confirming the setup works, you can comment out that line, and uncomment another one or insert your own custom sizes.
- `RWPerformance\Configuration\Configuration.Script.sql`
  - **NumberOfIterations** - How many times each scenario should be run
  - **MonitorSession** - If you want to monitor the test with Extended Events, set this to 1
- `RWPerformance\Configuration\Scenarios.Script.sql`
  - By default, only a single scenarios is enabled. You can enable the ones you want to run by uncommenting them.

### 4. Build the entire solution
The complete solution needs to be build at least once. Every time you make changes to the configurations you will need to rebuild the solution.

### 5. Run the tests
Run RunTests.ps1 to execute the tests. 
This will deploy the solution to your database server and then run the tests.
The results will be stored in the folder you specified in the configuration file.
The code assumes you have SQL Server Management Studio installed on the machine where you run the tests.
The code assumes you have Visual Studio 2022 installed on the machine where you run the tests.
- Confirm the installation location with line 36 in RunTests.ps1.
- Update if needed.

### 6. Analyze the results

