# Linux incident: SSH brute force and account compromise

A hands-on security lab. I investigated the authentication log of a simulated server that was broken into, proved what the attacker did, and hardened my own Ubuntu machine against the same attack.

![Project overview](images/0-cover.png)

## What happened
- 115 of the log's 126 lines are failed passwords, and 102 of them came from one address, 203.0.113.47
- That address then logged in as `admin` with a password
- One minute later it used sudo to read `/etc/shadow`, so every password on that server has to be treated as stolen

![Timeline of the attack](images/4-timeline.png)

## How I proved it
Straight from the log, with grep, awk, sort and uniq. This one line finds the attacker:
```
grep "Failed password" auth.log | grep -oE 'from [0-9.]+' | awk '{print $2}' | sort | uniq -c | sort -rn
```

![Finding the attacker](images/1-attacker.png)

![Proof of the break-in](images/2-breach.png)

The log is in this repo, so you can run the commands yourself. Every number in the report was written into it by the command that found it, not retyped.

I also checked the 4 failed logins from 10.0.0.9, an internal address. They were all for `bob`, who logged in with his key from the same address before and after, so they look like mistyped passwords rather than a second attacker.

## Hardening my own server
On Ubuntu 24.04 running on WSL2:
- **SSH:** keys only and no root login ([hardening.conf](hardening.conf)), checked with `sshd -t` before restarting. Tested: password login is refused and key login still works.
- **Firewall:** ufw denies all inbound traffic except SSH (22/tcp)
- **Patching:** 18 pending package updates installed, 0 left

![The fix, tested](images/3-fix.png)

## What I learned
- Look before changing anything. Knowing what is normal (processes, open ports, logins) is how you spot what isn't.
- A pipe of small tools turns a wall of log lines into one clear answer.
- The `/etc/shadow` line is what turned "someone logged in" into credential theft, and it changed the recommendation.
- Test every fix, and allow SSH in the firewall before enabling it, so you don't lock yourself out.

## Files
- `incident-report.txt`: the full report, with the evidence and my recommendations
- `auth.log`: the sample log I investigated
- `hardening.conf`: the SSH settings I applied
- `images/`: my terminal output from the lab

Built by [moustafasg](https://github.com/moustafasg).
