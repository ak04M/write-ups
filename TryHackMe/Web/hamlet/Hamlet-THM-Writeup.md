# TryHackMe — Hamlet

*A field chronicle of enumeration, WebAnno, privilege escalation, and container escape.*

> **Scope and handling:** This write-up records the path taken during the TryHackMe Hamlet room, based on the supplied terminal/browser screenshots and session notes. All visible flags have been redacted in the evidence images. The recovered **ghost** password shown in the WebAnno screenshot has also been redacted. Other evidence—including password hashes and the subsequently recovered root password—is left as captured, as requested. Run these techniques only in the authorised lab.

## The opening reconnaissance

The investigation began with a target IP supplied by the room. I started with a full TCP port scan:

```bash
sudo nmap -Pn -T5 -p- <TARGET_IP>
```

The scan identified several reachable services. The important ports for the route through the room were:

| Port | Service reported by Nmap | Role in the investigation |
|---:|---|---|
| 21/tcp | FTP | Anonymous access, then authenticated access as `ophelia` |
| 22/tcp | SSH | Discovered, but not used in the path documented here |
| 80/tcp | HTTP | Initial website and `robots.txt` |
| 501/tcp | `stmf` (service-name guess) | Custom Hamlet-themed TCP riddle service |
| 8000/tcp | HTTP-alt | Discovered during enumeration |
| 8080/tcp | HTTP-proxy | WebAnno application |

The service label shown by Nmap for port 501 was only a service-name identification. Connecting with Netcat revealed what was actually listening there: a custom text-based riddle service.

![Initial Nmap scan](evidence/10-nmap-port-scan.png)

## The first clue: `robots.txt`

I visited the website on port 80 and checked its `robots.txt`. Instead of only crawler instructions, the file contained the first room flag. It was a useful reminder that small, routinely overlooked web files can disclose information intended for discovery.

![robots.txt discovery](evidence/11-robots-txt-flag1.png)

## FTP: anonymous access and the password policy

Since port 21 was open, I tested FTP and found that anonymous login was permitted. The FTP directory exposed two files. I retrieved them and inspected their contents.

One of the files, `password-policy.md`, described the WebAnno password requirements:

- Passwords must be lowercase.
- Passwords must be between 12 and 14 characters long.

The other file contained firewall-status information. This helped build a clearer picture of the services exposed by the host.

![FTP password policy and firewall information](evidence/13-ftp-password-policy-and-firewall.png)

## Port 501: a Hamlet-themed conversation

Next, I connected to port 501 with Netcat:

```bash
nc <TARGET_IP> 501
```

The service introduced itself as **GRAVEDIGGER** and presented a question about a person who builds stronger things than a stonemason, shipbuilder, or carpenter. The interaction was clearly themed around the gravedigger scene in *Hamlet*.

I searched for the relevant dialogue in Shakespeare's *Hamlet*, used the expected response in the conversation, and continued through the prompts. The service eventually returned the second flag.

This was not a conventional HTTP service. Netcat was the right tool because the challenge was exposed as a raw TCP conversation.

![Port 501 Hamlet riddle](evidence/12-port-501-hamlet-riddle-flag2.png)

## Turning `hamlet.txt` into password candidates

The website also exposed `hamlet.txt`, containing the play's text. I saved a local copy and used the password policy from FTP to narrow down candidate strings.

The intended constraints were lowercase words with lengths from 12 through 14 characters. My first attempt at the grep expression was not quite right; the corrected extended regular expression was:

```bash
grep -oE '\b[a-z]{12,14}\b' pass.txt
```

This produced a list of candidate words from the text. The policy gave the search a practical boundary instead of requiring a blind wordlist guess.

![Password candidates extracted from Hamlet](evidence/14-password-candidates-from-hamlet-text.png)

## WebAnno: from `ghost` to `ophelia`

Port 8080 led to the WebAnno application, an annotation platform. The initial page contained a clue pointing towards the username `ghost`. I tested the account and used Burp Suite Intruder to work through the candidate passwords under the policy discovered earlier.

After identifying the valid `ghost` credentials, I could access the application. From there, I changed the password for the `ophelia` account and signed in as `ophelia` with the new password.

Inside Ophelia's annotation workspace, a note on the Hamlet document provided another credential-related clue. The note also contained a warning that a particular password did not work for WebAnno; that password is redacted in the screenshot.

![WebAnno account and annotation note](evidence/15-webanno-ophelia-account-note.png)

## Returning to FTP as `ophelia`

With the credential found in Ophelia's workspace, I authenticated to the FTP service as `ophelia`:

```bash
ftp <TARGET_IP>
```

After logging in, I listed the remote directory and found a file named `flag`. I downloaded it with:

```text
ftp> ls
ftp> get flag
```

That retrieved the third flag. The supplied screenshot documents the successful login and file transfer; it does not show the contents of the downloaded file.

![Ophelia FTP login and flag download](evidence/16-ophelia-ftp-flag-retrieval.png)

## WebAnno to a shell

The next stage was to use the authenticated WebAnno access to obtain command execution. I prepared a PHP reverse-shell file, using the commonly referenced Pentestmonkey PHP reverse-shell implementation as the starting point, and uploaded it through the application.

The challenge required more than simply uploading the file: the WebAnno application used a non-obvious URL structure to reach the uploaded content. Finding the correct application path took time. Once I had the right path, I started a Netcat listener on my machine and triggered the uploaded PHP file through the appropriate URL.

A reverse connection arrived. The shell identified the current account as `www-data` (UID 33).

![PHP reverse-shell reference](evidence/17-php-reverse-shell-reference.png)

![Initial reverse shell as www-data](evidence/03-initial-reverse-shell.png)

I attempted to upgrade the shell to a more interactive TTY using Python's `pty` module, but that did not work because Python was not available in the target environment. I continued with the basic `/bin/sh` session instead.

## Inspecting the account files and cracking the root hash

Although the shell was limited, the current account's privileges allowed access to files that should not ordinarily have been readable by an unprivileged web account. I used that access to retrieve the account database files:

```bash
/bin/cat /etc/passwd
/bin/cat /etc/shadow
```

I saved the outputs locally as `passwd` and `shadow`. My first attempts to use John the Ripper and Hashcat directly against the shadow data did not work as expected. The missing step was to combine the two files into the format expected by password-cracking tools.

I used `unshadow`:

```bash
unshadow passwd shadow > hash
```

Then I passed the resulting file to John the Ripper with the `rockyou.txt` wordlist:

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash --format=crypt
```

John recovered the root password. This was one of the key practical lessons from the room: `unshadow` joins the relevant account information from `/etc/passwd` and `/etc/shadow`, producing input that John can process.

![Unshadow output](evidence/04-unshadow-output.png)

![Unshadow and John the Ripper workflow](evidence/05-unshadow-and-john-workflow.png)

## Root access: the fifth flag

I used the recovered password to switch to the root account from the existing shell:

```bash
su root
```

After confirming root access, I inspected `/root`. The flag was stored in a hidden file named `.flag`, so a normal directory listing would not show it. I used a detailed listing and then read the file:

```bash
ls -la /root
cat /root/.flag
```

This revealed the fifth flag.

![Root access and hidden flag file](evidence/06-root-access-and-flag5.png)

## Finding the fourth flag in `/stage`

After obtaining root, I searched the filesystem for files named `flag`:

```bash
find / -name "flag" 2>/dev/null
```

The search identified `/stage/flag`. Reading that file revealed the fourth flag.

![Finding the flag under /stage](evidence/07-stage-flag4.png)

## The final boundary: escaping the container

The final stage was not simply another file hunt inside the container. The environment exposed an unusual block device in `/dev`, named `dm-0`. I enumerated the device entries and noticed it among the available devices.

I created a mount point and mounted the device:

```bash
mkdir -p /mnt/host
mount /dev/dm-0 /mnt/host
```

I then listed the mounted filesystem:

```bash
ls /mnt/host
```

The directory structure looked like a host filesystem rather than the container's ordinary view. I inspected the mounted `root` directory and found a file named `flag`:

```bash
ls /mnt/host/root
cat /mnt/host/root/flag
```

That provided the sixth and final flag. The key idea was that the container's exposed block device could be mounted from within the container, making host filesystem content accessible.

![Device enumeration and host mount](evidence/08-container-device-enumeration.png)

![Mounted host filesystem and final flag location](evidence/09-host-mount-and-flag6-repeat.png)

## Detours, mistakes, and lessons

A few parts of the route took longer than expected:

1. **John the Ripper and Hashcat initially failed on the shadow data.** I learned to use `unshadow` to combine the passwd and shadow files before running John.
2. **Gobuster did not produce useful results against the main IP.** That did not mean there was nothing else to discover; manual browsing, known service ports, and application-specific paths still mattered.
3. **Reading files directly was easier than finding their locations.** With sufficient privileges, `cat` could read a flag once its path was known, but discovering the correct directories was a separate challenge.
4. **The WebAnno upload path was not obvious.** Finding the right URL structure to trigger the uploaded PHP file took a fair amount of manual investigation.
5. **The reverse shell was limited.** The Python PTY upgrade failed because Python was unavailable, so I continued with the shell I had.

## What I learned

Hamlet was enjoyable because it combined several different styles of problem-solving: network enumeration, FTP discovery, a custom TCP dialogue, text processing, password-policy reasoning, Burp Suite Intruder, web application navigation, reverse shells, Linux account-file handling, password cracking, and container escape.

The most useful practical takeaway was learning how `unshadow` fits into a password-auditing workflow. I had studied container escape conceptually before, but this room gave me the opportunity to observe a host filesystem exposure and perform the mount in practice.

The room also reinforced a broader lesson: enumeration is not only about running more tools. It is about interpreting what each service gives back, following clues across different protocols, and adapting when the first approach fails.

---

## Evidence index

All screenshots below are included in the `evidence/` directory. Flags and the identified `ghost` password have been redacted in the relevant images.

| Evidence | What it documents |
|---|---|
| 10 | Nmap port scan |
| 11 | First clue in `robots.txt` |
| 13 | FTP password policy and firewall status |
| 12 | Port 501 Hamlet dialogue |
| 14 | Password candidates extracted from `hamlet.txt` |
| 15 | WebAnno / Ophelia annotation note |
| 16 | FTP authentication as `ophelia` and file retrieval |
| 17 | PHP reverse-shell reference |
| 03 | Initial reverse shell as `www-data` |
| 04–05 | `unshadow` and John the Ripper |
| 06 | Root access and hidden root flag file |
| 07 | Fourth flag under `/stage` |
| 08–09, 01 | Device enumeration, host mount, and final flag location |
| 02 | `/etc/passwd` enumeration |
| 18 | WebAnno URL test / 404 response |
