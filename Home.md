# Security Benchmark Auditing Automation
Auditing a computer system against a list of security checks on a regular basis is an important step in protecting it against a potential threat. However, it is also a process that can be lengthy, depending on the number of systems under one's stewardship. This project is an exploration of the effectiveness of Ansible, Bash and The Center for Internet Security (CIS) Documentation in conjunction as an automated auditing solution.

[Source Code Page](https://github.com/joseph-thetford/AnsibleAudit/tree/master/ansible)
* As the code for this project is based on the CIS benchmarks, these files are in a separate, private, GitHub directory.
* If you would like permission to view it, email joseph.thetford@mymail.champlain.edu.

[Project Board](https://github.com/joseph-thetford/CapstoneDesignProject1/projects/4)

[[References]]

[[Build Documentation]]

## Sprint 1
The goal for the this sprint was to have a final set of OS virtual environments ready for testing scripts on.
### Tasks
* [Research and Select More OS's to Create Scripts For](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/15)
* [Install Ubuntu 20.04 and Configure for Ansible](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/13)
* [Install RHEL 8.3 and Configure for Ansible](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/16)
* [Install SUSE Linux 15 SP2 and Configure for Ansible](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/14)

### Reports
* [[Sprint 1 Reflection]]
* [[Sprint 1 Build Documentation]]
* [[Sprint 1 Final Report]]

## Sprint 2
The goal of this sprint was to have a complete and functional Ubuntu 20.04 auditing script. Executing the script should not result in an error or a hung command.
### Tasks
* [Script Ubuntu 20.04 CIS Benchmark Sections 1 and 2](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/23)
* [Script Ubuntu 20.04 CIS Benchmark Sections 3 and 4](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/24)
* [Script Ubuntu 20.04 CIS Benchmark Sections 5 and 6](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/25)

Required for each check:
* Write the check's title, command, expected output, and remediation steps into the script as arguments for the "check1" or "check2" function
* Verify that the command gives the expected output. May need to include a grep and/or awk subcommand.
* If time permits, include arguments for the script that will determine if the check is being conducted for a level one or two workstation or server and program if statements that ensure the proper checks are being conducted for the system type.
### Reports
* [[Sprint 2 Reflection]]
* [Sprint 2 Final Report](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=ae105209-abeb-4aba-b098-acf30021cbcc)
## Sprint 3
The goal of this sprint was to have a complete and functional RHEL 8 auditing script.
### Tasks
* [Script RHEL 8 CIS Benchmark Sections 1 and 2](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/32)
* [Script RHEL 8 CIS Benchmark Sections 3 and 4](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/34)
* [Script RHEL 8 CIS Benchmark Sections 5 and 6](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/35)

Required for each check:
* Write the check's title, command, expected output, and remediation steps into the script as arguments for the "check1" or "check2" function
* Verify that the command gives the expected output. May need to include a grep and/or awk subcommand.
* If time permits, include arguments for the script that will determine if the check is being conducted for a level one or two workstation or server and program if statements that ensure the proper checks are being conducted for the system type.
### Reports
* [[Sprint 3 Reflection]]
* [Sprint 3 Final Report](https://drive.google.com/file/d/1zeKGp18gwUjo-WX8rBx4cNOptt1IsKGa/view?usp=sharing)
## Sprint 4
The goal of the end of this sprint was to have cleaned up scripts with organized output format, added functionality for alternate comparisons, and a working final presentation and demo.
### Tasks
* [Finish Ubuntu 20.04 Script](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/43)
* [Finish RHEL 8.3 Script](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/44)
* [Reconfigure and Test Ansible Environment](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/45)
* [Prepare and Practice Final Presentation and Demo](https://github.com/joseph-thetford/CapstoneDesignProject1/issues/46)

Required to finish each script:
* Double check each and every security check output for multiple lines, extra unwanted input,
* New Functions for multiple input, less than, and greater than value comparisons
* Add command line arguments and if/then functionality for:
    * System types Workstation 1/2
    * System types Server 1/2
    * IPv6

### Reports
* [[Sprint 4 Reflection]]
* [Sprint 4 Final Report](https://drive.google.com/file/d/1SbO1YiSwz_6iXO1G-6Xfoh-4O5Us2_si/view?usp=sharing)