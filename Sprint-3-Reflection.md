# Week 9
## [Script RHEL 8 CIS Benchmark Sections 1 and 2](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/32)
When I started writing this script the arguments of the first function call were the same as that of the Ubuntu script. This made me believe for a moment that a lot of the script would be identical to the Ubuntu script. This was not the case. I ended up accidentally uninstalling XWindow, disabling the RHEL8 GUI. I ended up exporting the script in the terminal and spinning up a fresh VM, since I believed that wouldn't take as long as troubleshooting the GUI issues.

I will have to come back to the following checks:
* 1.1.7
* 1.2.1 Might need a new function
* 1.3.2-3 no expected output, will have to figure it out myself
* 1.4.2
* 1.6.1.4 New function !=
* 1.8.2
* 2.2.1 I need to figure out how to parse the output
* 1.2.4.2

I'm surprised by how many formatting inconsistencies I'm finding in the benchmark document. I expected the CIS to be very stringent in their documentation. Next week I will script the next two benchmark sections (3 and 4).

# Week 10
## [Script RHEL 8 CIS Benchmark Sections 3 and 4](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/34)

As with the Ubuntu benchmarks, the Redhat sections three and four have many variable audit outputs that are difficult to parse. I will have to revisit a good number of checks and probably remove some. Section 3, along with some commands fromprevious sections require a new function that returns a boolean value that is pushed as an argument into another function with other booleans.

Checks to revisit:
* 3.2.5.1
* 3.4.2.2 
* 3.4.3.1
* 3.4.3.3
* 3.4.3.8 may need to be skipped due to how long it takes to execute
* 3.6 no output
* 4.1.1.3-4 no output
* 4.1.2.3 multiple lines of output
* 4.1.3-4.1.9 auditd not working properly on system
* 4.2.1.4
* 4.2.1.5 variable output
* 4.3 no command, file review audit

Next week I will script out sections 5 and 6 of the Redhat benchmark document.

# Week 11
## [Script RHEL 8 CIS Benchmark Sections 3 and 4](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/35)
This was my final week of the initial scripting of the CIS security benchmarks.

Checks to revisit:
* 5.2.2 Needs a new OR function
* 5.2.5 Needs a new OR function
* 5.3.2 Output parsing
* 5.4 Output Parsing
* 6.2.3 Needs new function
* 6.2.7-18 Needs new functions
* 6.2.20 Needs new function

Next sprint I will be cleaning up the scripted commands, reformatting the output, and adding new functions for comparisons needed by a select few checks. Additionally, I will need to reconfigure my ansible environment because of an error that happened between sprints 2 and 3. This shouldn't take long, since I have the documentation for that setup.