# Triage report: Defender alert for EICAR

Name: (your name)
Date: 2 December 2026
Verdict: true positive detection, benign test file. Closed, no escalation.

## The alert

Microsoft Defender detected `Virus:DOS/EICAR_Test_File` on my Windows 10 VM.

- Host: DESKTOP-DEH6S8T
- User: ary4n
- File: C:\Users\ary4n\Documents\virus.txt
- Process: notepad.exe (it happened while saving the file)
- Source: Real-Time Protection
- Splunk event: Windows Defender/Operational, EventCode 1116

Screenshots 13 and 14 show the Defender block and the Splunk event. Splunk showed 04:07 and my PC showed 09:37 for the same event. That is only UTC versus local time.

## Analysis

**File.** `file raw.txt` said "EICAR virus test files" (screenshot 03). `exiftool` showed a 69 byte plain text file with one line (screenshot 10).

**Hashes** (screenshot 04):

- MD5: 69630e4574ec6798239b091cda43dca0
- SHA1: cf8bd9dfddff007f75adf4c2be48005cea317c62
- SHA256: 131f95c51cc819465fa1797f6ccacf9d494aaaff46fa3eac73ae63ffbdfd8267

**VirusTotal** (screenshots 05 to 08). 62 of 66 vendors flagged it, and almost all the names say EICAR test file. It was first submitted in 2006 and is known under names like eicar.com. A few odd tags such as "powershell" and one "Static AI - Malicious COM" label showed up. I think this is because the same file has been uploaded in many forms for years, so I did not treat them as real malware behaviour.

## Verdict

Defender was right to detect it, but the file is the EICAR test file, so there is no real risk. I created the file myself on purpose. It was blocked when I saved it, and I saw no sign of it running or connecting anywhere. MITRE ATT&CK does not apply to a test file.

## When I would escalate to L2

- the file or hash is unknown
- VirusTotal names a real malware family
- there is a sign it ran (new process, network connection, persistence)
- the same detection shows up on more than one host

## What I learned

- A high detection count does not always mean real malware. Read what the vendors actually call it.
- Process, path and user in the alert tell you how the file got there.
- The Defender log is not forwarded by default. I had to add it to `inputs.conf` for Splunk to see it.
- Check time zones before comparing times between systems.
