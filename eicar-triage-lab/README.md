# EICAR malware triage lab (SOC L1 practice)

A small lab where I practised how a SOC Level 1 analyst would triage a malware alert. I used the EICAR test file, which is a harmless string that every antivirus detects on purpose. I did not put the string itself in this repo so that antivirus tools do not flag it.

Lab: Kali Linux (analysis), Windows 10 (Defender), Ubuntu (Splunk), all in VMware.

## What I did

1. Downloaded the EICAR file on Kali and saved it as `raw.txt`.
2. Ran `file`, `exiftool`, `sha256sum` and `md5sum` on it.
3. Looked up the SHA256 on VirusTotal (hash only, no upload).
4. Pasted the string into Notepad on Windows 10 and tried to save it. Defender blocked it.
5. Checked in Splunk that the Defender detection (EventCode 1116) reached the SIEM.
6. Decided on a verdict and wrote it up.

## Result

It is a true positive detection, but the file is only a test file. No real threat, so I closed it with no escalation.

## Files

- `report.md`: the triage write-up
- `iocs/iocs.csv`: hashes and names
- `evidence/`: 14 screenshots in order
