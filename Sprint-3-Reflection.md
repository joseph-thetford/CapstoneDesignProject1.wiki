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

I'm surprised by how many formatting inconsistencies I'm finding in the benchmark document. I expected the CIS to be very stringent in their documentation. Next week I will script the next two benchmark sections (3 and 4).