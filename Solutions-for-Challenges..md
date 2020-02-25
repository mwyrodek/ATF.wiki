**Warning!** This page conatines answers to challenges. 
If you didn't try to solve them yet, I suggest giving a chance before looking here.


## ISSUE 1
NUnit tests are not running.

### Problem
This is connected to the fact NUnit adapter is not part of the solution.

### Reason
I have seen quite a few devs that always use Resharper which doesn't need NUnit test adapter to run NUnit test. BUT VStest which is used in Azure DevOps does need it. 
One of the issues of Azure DevOps is that the default state of Test Run is green. That why I like to say See red after you see green.

### Solution
Add [NUnit3  test adapter](https://www.nuget.org/packages/NUnit3TestAdapter/) to the solution – interestingly it is enough for one project to have it for VStest being able to use it. But I recommend adding it to all projects with NUnit Tests.

## ISSUE 2
Unit tests with MsTest are not running.

### The problem
VsTest automatically discovers Mstest in the given path ,so you don't really need an adapter here.
This one is nasty basically VStest task is setup to look into bin/_buildConfiguration_  for tests DLLs but. In the solution, someone switched the output path of the tests.
Not only it points to different project folder it points to just to _bin_, not to _bin/buildConfiguration_

### Reason
Some old project has a strange configuration that may be a result of legacy stuff.
If you have greenfield project, you won't see it because VStest at the moment by default look in bin and all folder there.
But Still, this is a case based on a real set up in one of the projects – I can't say how and why it happened.

### Solution:
There are two:
Change the setting in VStest to look into the bin folder. Instead of the configuration folder.
Change the output path of the test to go into the configuration folder.

### Solution:
There are two:
Change the setting in VStest to look into the bin folder. Instead of the configuration folder.
Change the output path of the test to go into the configuration folder.

##  ISSUE 3
Framework conflict
### Problem
Different projects use a different version of the NUnit framework
One is using 3.09 and other is using 3.12. 
While running test locally, it is not a problem, but for azure DevOps it is.

### reason 
Sometimes not all stuff is updated to the latest version. for different reasons.

### Solution
Upgrade test to proper version.  

##  ISSUE 4
Failing test.
### Problem
If the test is run separately from the visual studio – they will pass, but if you try to run more, then one at one failure will happen.

### Reason
Nunit is treating each a test class as an object and each method as a test.
So if you have any fields, they are shared by the whole class.
Causing test run in parallel to conflict.

### Solution 
There are few
Remove SUT from class and insert it in tests.
Use [ThreadStatic artibute](https://docs.microsoft.com/en-us/dotnet/api/system.threadstaticattribute?view=netframework-4.8) on SUT field.
Change NUnit for XUnit. 
Disable parallel test run

Each of them has different drawbacks - Solution 3 and 4 would work but are not recommended.




