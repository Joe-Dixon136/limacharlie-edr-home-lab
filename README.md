# LimaCharlie EDR Home Lab
## Overview

**Environment:** Windows 10 lab VM (desktop-sji92mk) monitored by LimaCharlie EDR, tested with Atomic Red Team extension 

This document details how simulated cyber attacks appear in LimaCharlie’s EDR service, and which D&R Rules were utilized to detect these attacks. The rules were written in YAML with all generating alerts relating to common TTPs used by attackers, with the final rule completely isolates the network to prevent further compromise. These D&R rules are provided as YAML files.

## Testing: 
### Test 1: Credential Dumping (T1003)
A manual credential dump command (T1003) was executed in PowerShell to simulate malicious activity. The YAML detection rule that was utilized to report this activity responds to use of lsass.exe, it is able to catch many different forms of credential dumping. Common Windows processes are excluded to reduce the chance of false positives and alert fatigue. As shown below, LimaCharlie generated a Detection report as specified in the T1003 D&R rule.

![1st Screenshot](1.jpg)

### Test 2: Scheduled Task (T1053.005)
To more efficiently simulate malicious activity, LimaCharlie’s Atomic Red Team extension was utilized to run penetration tests on the lab environment. The next test that was run is T1053.005: Scheduled Task/Job: Scheduled Task. When investigating this simulated attack, a process creation event was reported for whoami.exe and HOSTNAME.EXE. While whoami and hostname are not inherently malicious, the use of both combined with the following activity is almost certainly Reconnaissance.

![2nd Screenshot](2.jpg)

Through further investigation, it was found that schtasks was used to create tasks on logon and startup. This simulates persistence techniques commonly utilized by attackers. A rule was created to report this type of activity, specifically the modification of logon and startup tasks via cmd.exe. When this simulated attack was repeated, it was detected and reported.

![3rd Screenshot](3.jpg)

### Test 3: Registry Run Keys / Startup Folder (T1547.001)
The next test is T1547.001 Registry Run Keys / Startup Folder. After running Atomic Red Team, reg.exe was spawned by cmd.exe to modify registry keys. This simulated an extremely common form of Persistence utilized by malicious actors. The D&R rule successfully reported the threat. This rule is focused on the detection of registry modification and should be modified if that is part of baseline operations.

![4th Screenshot](4.jpg)

### Test 4: Create Account: Local Account (T1136.001)
Next the Atomic Red Team T1136.001: Create Account: Local Account test was run. As shown below, ART was successful in creating this local account.
![5th Screenshot](5.jpg)
Above is the log which indicates account creation. A cmd.exe process was spawned and created this user account. This account was then added to the administrators group, giving it the associated privileges. To prevent this, a D&R rule was added to not only detect this kind of activity but also isolating the network. The immediate network isolation is a drastic response, yet it may be necessary depending on the potential damages. Implementing such rules is ultimately a judgment call for the detection engineer to make.

![6th Screenshot](6.jpg)
