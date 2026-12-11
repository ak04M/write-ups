# Bookstore — TryHackMe Write-up

## Room overview

- **Room:** Bookstore
- **Platform:** TryHackMe
- **Difficulty:** Easy
- **Topics:** Nmap, web enumeration, REST API enumeration, parameter fuzzing, Werkzeug debugger, Python reverse shell, SUID binaries, Ghidra, XOR operations, Linux privilege escalation.

The target exposed a web application on port 80 and a REST API on port 5000. A comment hidden in the login page source pointed towards Sid's Bash history. By finding the right API version and parameter, I retrieved the history file and recovered the Werkzeug debugger PIN. The exposed Python console then gave me a way to obtain a shell as `sid`.

In the home directory, I found a root-owned SUID executable named `try-harder`. I transferred it to my machine, analysed it in Ghidra, derived the required magic number using XOR, and supplied that value in decimal form to obtain a root shell.

> **Flag handling:** The user and root flag values are redacted from the screenshots and are not reproduced in this write-up. The PIN and magic number are not flags, so they remain visible.

---

## 1. Initial reconnaissance

I started with an Nmap scan of the target. The scan identified three relevant open TCP ports:

| Port | Service | Observation |
|---|---|---|
| 22/tcp | SSH | SSH service exposed |
| 80/tcp | HTTP | Web application |
| 5000/tcp | HTTP | REST API and debugger-related functionality |

The target IP may change when the TryHackMe machine is restarted. I used the IP assigned to my active instance.

```bash
sudo nmap -Pn -T5 -p- <TARGET_IP>
```

![Nmap scan](images/05-nmap-scan.png)

## 2. Enumerating the web application on port 80

I opened the HTTP service in the browser and checked the usual `robots.txt` location. It was not present. I then ran directory enumeration with Gobuster:

```bash
gobuster dir -u http://<TARGET_IP>/ \
  -w /usr/share/wordlists/dirb/common.txt
```

The initial directory brute force did not reveal anything particularly useful. During manual browsing, I found `login.html`.

![Login page](images/04-login-page.png)

I tried a few basic SQL injection payloads against the login form, but none of them produced a useful result. I therefore inspected the HTML source instead.

A comment near the bottom of `login.html` mentioned that the debugger PIN was inside Sid's Bash history file. This was the important clue: the application was hinting at a file that might be retrievable through another exposed service.

![Login page source showing the Bash history hint](images/03-login-source-hint.png)

## 3. Discovering the REST API on port 5000

Since port 5000 was open, I browsed to it. The service presented **Foxy REST API v2.0**, described as a REST API for science-fiction novels.

![Foxy REST API landing page](images/02-api-homepage.png)

I checked the API documentation at `/api`. It listed routes for retrieving all books, retrieving random records, and filtering records by parameters such as `id`, `author`, and `published`.

![API documentation](images/16-api-documentation.png)

I also enumerated the service's paths. The `/console` endpoint was particularly interesting: it exposed a Werkzeug interactive debugger console, but access was protected by a PIN.

![Gobuster enumeration of the API service](images/01-gobuster-port5000.png)

![Werkzeug console PIN prompt](images/15-console-pin-lock.png)

The console page explained that the PIN was printed to the standard output of the shell running the server. Combined with the hint in the login page source, this made `.bash_history` the next target.

## 4. Fuzzing API parameters

The documentation described the v2 route:

```text
/api/v2/resources/books
```

I began by fuzzing parameter names and using `.bash_history` as the supplied value:

```bash
ffuf -u 'http://<TARGET_IP>:5000/api/v2/resources/books?FUZZ=.bash_history' \
  -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt \
  -mc 200,403
```

The v2 fuzzing returned common parameter names such as `author`, `id`, and `published`, but these did not expose the history file.

![API v2 parameter fuzzing](images/14-api-v2-parameter-fuzz.png)

I tried the documented parameters and then considered whether an older API version might behave differently. I changed the route from `v2` to `v1` and repeated the parameter-name fuzzing:

```bash
ffuf -u 'http://<TARGET_IP>:5000/api/v1/resources/books?FUZZ=.bash_history' \
  -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt \
  -mc 200,403
```

This time, `show` produced a response that stood out from the others.

![API v1 parameter fuzzing revealing show](images/13-api-v1-parameter-fuzz.png)

I compared it with the ordinary `author` parameter response. That request did not return useful file content.

![API response comparison](images/12-api-response-browser.png)

The useful endpoint was:

```text
http://<TARGET_IP>:5000/api/v1/resources/books?show=.bash_history
```

It returned the contents of Sid's Bash history. Among the recorded commands was the `WERKZEUG_DEBUG_PIN` environment variable assignment and a command that printed its value. I now had the PIN required to unlock the debugger.

![Bash history retrieved through the API](images/11-bash-history-api-output.png)

## 5. Unlocking the Werkzeug debugger

I returned to `/console` and entered the PIN recovered from `.bash_history`. The console then became available as an interactive Python interpreter.

This was a Python console, not a normal shell. For example, entering `ls` directly resulted in a Python `NameError`, because `ls` is a shell command rather than a Python expression.

![Interactive Werkzeug Python console](images/06-werkzeug-python-console.png)

I used the Python execution context to launch a reverse shell back to my attacking machine.

## 6. Obtaining a shell as sid

I started a Netcat listener on my attacking machine:

```bash
nc -nvlp 1234
```

Then I executed a Python reverse-shell payload through the debugger console, using my listener's VPN-reachable IP address and port. The connection arrived at the listener, giving me a shell on the target as `sid`.

A reverse-shell reference was useful for checking the Python payload syntax.

![Reverse shell reference](images/10-reverse-shell-cheatsheet.png)

Once connected, I enumerated the home directory and checked the available files. The directory contained application files, `books.db`, `user.txt`, and an unusual executable named `try-harder`.

![Reverse-shell session and home-directory enumeration](images/09-console-session.png)

I read `user.txt` and confirmed the user flag. Its value is redacted below.

![User flag — value redacted](images/08-user-shell-flag.png)

## 7. Finding the SUID executable

The home directory listing showed that `try-harder` was owned by root and had the SUID bit set. Its permission string was:

```text
-rwsrwsr-x
```

The `s` in the owner's execute position indicates the SUID bit. When executed, a SUID program runs with the effective user ID of its owner. Since this binary was owned by `root`, it was worth investigating as a potential privilege-escalation path.

![Home directory showing the root-owned SUID try-harder binary](images/07-home-directory-suid.png)

I ran the binary to understand its behaviour. It prompted:

```text
What's The Magic Number?!
```

I tried a couple of values, but the program responded with `Incorrect Try Harder`. Rather than guessing further, I decided to inspect the executable.

## 8. Transferring the binary for offline analysis

I used Python's built-in HTTP server to make the binary available for download:

```bash
python3 -m http.server 8000
```

I then retrieved `try-harder` from my attacking machine and opened it in Ghidra.

![Temporary HTTP server used to transfer try-harder](images/17-transfer-server.png)

## 9. Reverse engineering try-harder with Ghidra

In Ghidra, I navigated to `main` and examined the decompiled C-like output. The important logic was:

```c
local_18 = 0x5db3;

__isoc99_scanf("%d", &local_1c);

local_14 = local_1c ^ 0x1116 ^ local_18;

if (local_14 == 0x5dcd21f4) {
    system("/bin/bash -p");
}
```

The program reads the input using `scanf("%d", ...)`, meaning it expects a **decimal integer**. It then XORs the supplied value with `0x1116` and `0x5db3`, and compares the result against `0x5dcd21f4`.

If the comparison succeeds, it executes:

```c
system("/bin/bash -p");
```

Because the binary is root-owned and SUID, the `-p` option preserves the privileged effective identity for the spawned Bash shell.

![Ghidra decompilation of try-harder](images/18-ghidra-decompilation.png)

## 10. Deriving the magic number with XOR

The comparison in the program was:

\[
X \oplus 0x1116 \oplus 0x5db3 = 0x5dcd21f4
\]

To isolate \(X\), I XORed both sides with the two constants. XOR is its own inverse, so:

\[
X = 0x5dcd21f4 \oplus 0x1116 \oplus 0x5db3
\]

Combining the two known constants:

\[
0x1116 \oplus 0x5db3 = 0x4ca5
\]

Therefore:

\[
X = 0x5dcd21f4 \oplus 0x4ca5
\]

The result was:

```text
X = 0x5dcd6d51
```

I verified the XOR calculation with an online XOR calculator.

![XOR calculator verification](images/22-xor-calculation.png)

The equivalent decimal value was:

```text
1573743953
```

![Magic number derivation and decimal conversion](images/21-magic-number-xor-derivation.png)

**Important detail:** I initially supplied the hexadecimal-looking value `0x5dcd6d51` to the program, but that failed. The reason was visible in the decompiled code: `scanf("%d", ...)` parses a decimal integer, not a hexadecimal string. Supplying the decimal equivalent, `1573743953`, satisfied the check.

## 11. Root shell and root flag

I executed `try-harder` again and entered the decimal magic number:

```text
./try-harder
What's The Magic Number?!
1573743953
```

The check succeeded and the program spawned a privileged Bash shell. I verified the effective identity with:

```bash
whoami
```

The output was:

```text
root
```

I then accessed the root flag:

```bash
cat /root/root.txt
```

The root flag value is redacted in the screenshot and omitted from this write-up.

![Successful magic-number check and root shell](images/19-magic-number-root-shell.png)

![Root flag — value redacted](images/20-root-flag.png)

---

## What I learned from this room

- **Pay attention to format specifiers:** I should have recognised `scanf("%d", ...)` immediately. `%d` reads a decimal integer, so I could have entered the decimal value directly instead of first trying the hexadecimal representation. Reading the input function carefully would have saved a failed attempt.
- **Check older API versions:** The documented v2 endpoint did not expose what I needed, but switching from `/api/v2/` to `/api/v1/` changed the result. I also learned that unused or outdated API versions should be disabled or removed when they are no longer required, rather than left exposed.
- **Ghidra in a web-room workflow:** This was not my first exposure to Ghidra, but it was my first time using it as part of a web-focused room. It was a useful reminder that web exploitation can lead into native binary analysis when a foothold exposes an interesting executable.
- **Follow the evidence across layers:** The login page source pointed to Bash history, the API exposed that file, the history revealed the debugger PIN, and the SUID binary provided the final escalation path. Each discovery guided the next step rather than relying on blind guessing.

## Lessons learned

1. **Inspect page source:** Developer comments can disclose useful hints that are not visible in the rendered page.
2. **Enumerate every exposed service:** Port 5000 contained the API and the debugger console, which were central to the foothold.
3. **Try API version variations:** The documented v2 route did not reveal the file, while the v1 route exposed the useful `show` parameter.
4. **Treat debug consoles as critical exposure:** An accessible Werkzeug console can lead to code execution in the application's context.
5. **Check SUID permissions:** A root-owned SUID executable can provide a privilege-escalation route if its input checks can be understood.
6. **Read input types carefully when reversing:** The `%d` format specifier explained why the hexadecimal representation failed and the decimal equivalent worked.
7. **Use XOR properties to reverse checks:** Since \(A \oplus B \oplus B = A\), the required input could be derived directly from the comparison.

## Completion

The path through the machine was:

```text
Nmap
  → Web enumeration
  → Login page source hint
  → REST API parameter fuzzing
  → Bash history disclosure
  → Werkzeug PIN
  → Python console
  → Reverse shell as sid
  → Root-owned SUID binary
  → Ghidra analysis
  → XOR magic-number recovery
  → Root shell
```

**Bookstore completed — user and root flags obtained.**
