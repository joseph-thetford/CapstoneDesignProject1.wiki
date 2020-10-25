# Design Project 1 Progress Log

This is the build of a program that automatically audits CIS benchmarks of a chosen operating system.

## Week 1 (9/27-10/4)

### Researching Benchmarks and Choosing an OS (Completed)
[Objective](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/2)

I was advised to choose a newer operating system as a starting subject for this project. I had narrowed my options down to two choices: Windows Server 2019 and CentOS 8. Ultimately I chose to pursue CentOS 8, since the Windows Server audit requires the use of UiPath. This was automation software that I was unfamiliar with. For such a short-term project trial, I believed that learning it would take up too much time.

### Creating and Configuring CentOS 8 VM (Completed)
[Objective](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/1)

I created the CentOS 8 VM with the virtual network adapter set to NAT and cloned the project repository to it.

### Creating Bash Script to Automate CIS Auditing Given a CSV File (In-Progress)
[Objective](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/4)

Using an assignment from the Automation and Scripting course that I took last semester, I began writing a script that could take the values from a CSV file and use them as arguments in a function that would audit the security controls of my CentOS 8 system against CIS benchmarks. I have a test csv file with only three or four benchmarks that I am working with

I ran into a bug that the script had in evaluating the output of a command imported from a CSV file that included an 'awk' command piped on at the end.
The initial command would be evaluated but would have "| awk $2" appended. There was also a minor bug that added an unwanted string at the end of an output string of remediation instructions. I saw the first bug as the more urgent of the two.

### Review/Research Bash Scripting (In-Progress)
[Objective](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/3)

I reviewed the bash basics that I learned in last semester's Scripting and Automation course. I am researching new bash commands that I believe I will need for this project, as well as workarounds for bugs I've encountered when running the script.

### Create CSV File for CentOS 8 CIS Benchmark Auditing (Not Started)
[Objective](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/5)

I want to get the script in working condition before I start on the extensive CSV file. This will be hundreds of lines and a lot of monotonous data entry. 

## Week 2 (10/4-10/11)

### Creating Bash Script to Automate CIS Auditing Given a CSV File (In-Progress)
[Objective](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/4)

Managed to fix the bug that was preventing the proper evaluation of commands imported from the CSV file.

### Review/Research Bash Scripting (Complete)
[Objective](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/3)

I found the solution to my script's bug and researched some new techniques that assisted in modifying given CIS audit commands to better parse for information. While I am marking this milestone as complete, since I have the knowledge that I need to progress in this stage of the project, I have no doubt that I will do more research later on in the project.

### Create CSV File for CentOS 8 CIS Benchmark Auditing (In-Progress)
[Objective](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/5)

I started inputting values into a Google doc CSV file for CIS benchmark auditing. I managed to input around 40 lines representing benchmarks from the first section that I know can be automated. However, there are many that cannot be automated. This is because the desired security controls for these benchmarks vary on a case-by-case basis. The big question for these benchmarks is: How should they be included?

Next steps include: More data entry

### More
Testing the new CSV file against the script yielded many errors. Whether this is an issue with the CSV values or the script remains to be seen but from looking at the output of the script, I think the issue may lie primarily in the CSV file.

## Week 3 (10/11-10/18)

### Create CSV File for CentOS 8 CIS Benchmark Auditing (Complete) and Creating Bash Script to Automate CIS Auditing Given a CSV File (Altered)
I could not get the CSV values holding the commands to properly import to the Bash script. A lot of time was lost trying to make that work. However, all my work on the CSV file wasn't in vain. By copying the entirety of the CSV file's contents into a new Bash script, I was able to get almost all of the values to act appropriately when the script executed with only a couple hours of modification to the script. This will result in less files that have to be delivered when remote deployment comes into play.




