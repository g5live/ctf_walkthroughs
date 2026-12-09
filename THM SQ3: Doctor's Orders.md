# SQ3: Doctor's Orders
### Help Sheriff Hashley find out what's wrong with Dr. Will.
#### OSINT + Priv Esc medium difficulty.

## 🎯Objectives
```
□ Somebody is targeting the **clinic**. Use OSINT to figure out who.
□ Dig up more information on this user across Cypher Creek cyberspace.
□ Trace the attacker's footprints.
□ Retrace how he got into the clinic's system.
□ Repeat the break-in and capture the user flag.
□ Take full control of the machine and capture the root flag.
```
So the objectives give us a good path to work through to capture the flags.

Starting with nmap gave us 3 ports
```
22/tcp    open  ssh
8080/tcp  open  http-proxy
11112/tcp open  dicom
```
With only public keys for SSH, 8080 is the obvious start point, but 11112 DICOM was definitely something to check on later
```
11112/tcp open  dicom
| dicom-ping:
|   dicom: DICOM Service Provider discovered!
|_  config: Called AET check enabled
```
## Digging for OSINT

A search of the IP using :8080, brought up the local town website named The CypherCreek Cyberspace which included a fun little downhill ski arcade game called Ransommit Run which added a slight distraction to the real work I was supposed to be doing.

Back on track links to PeakBook social platform, Trekkie fitness track app, Handle Hunter user search and The Town Cryer message board presented lots of OSINT material to play with.

One person that stood out was the runner. He said he’d used his own password since day dot and has a strange interest in late night running around the medical practice. Nothing suspicious here then!

One chat under Tech Corner discusses password managers which is where our friend the runner confesses his loave of sensible security measures "Managers? No thanks. I've used the same login for years and it's served me fine everywhere I go. If you can't remember your own password that's your problem, not mine. Never written down, never forgotten."

User Phil replies with a very handy way to put together a password list for this very scenario - too kind Phil, what would your mother say.
The runner uses the same user across multiple platforms which made it easy to connect the profiles

The useful clue was that the same person turned up across several sites and said he reused his login. I checked that in the room and confirmed the PeakBook account could be accessed. It took a while, but it made the lesson stick. The posts gave away enough context to make a reusable password a much easier target.

```text
PeakBook login check: one valid credential found
Account and password: redacted
```

We got access to PeakBook which revealed the runner’s real name was based on a film about a footballer Ben Dit, yes becks!

Somewhat unsurprisingly Ben has a friend connection with our good friend the Dr... sadly it was to extort him, and Doc Will provides a photograph of an image scanner screen.

The image showed the scanner’s Calling AE Title and the archive’s Called AE Title. I’ve redacted both values and the network details.

That photo gave me the room’s first answer. The **Called AE Title** was the archive’s name, and the **Calling AE Title** belonged to the scanner. I’d been looking at the web app up to that point, so this brought me back to the DICOM service I’d spotted on port 11112. A DICOM echo checks whether the two ends can talk. It doesn’t prove that the archive handles uploaded files safely.


## What happens to the metadata?

This is where things got tricky for me. I wanted to understand what happened to the metadata once the archive received a file.

Luckily for you, I wasted hours of my life looking so you don't have too ...I started with a receiver on my own Kali box and two harmless DICOM samples. Both transfers reported success. The Secondary Capture file threw a metadata warning, but it was accepted and the test institution name was still there when I read the stored copy back.

```text
Local store response: Success (CT sample)
Local store response: Success (Secondary Capture sample, metadata warning)
Stored test institution name: preserved
```

It took some playing around to see where the data went, basically its about command injection on the DICOM C-STORE.

It proved a useful sanity check though as I could follow a field from the original file through the transfer and into storage. In the room, the archive’s custom processing treated the institution name as shell input - a field meant to say which clinic sent the image ended up affecting what the server ran.

That left one question. Would the archive just store the metadata, or would it act on it?

The result confirmed execution under the archive’s service account, and with some basic commands, I could collect the user flag.

## How backups changed the picture

So I have access to the archive account, time to look at what else handled its files.

The backup stood out as somewhere I could write to as there were limited other locations, even though I could read and execute a lot of files and directories. I noticed the backup trusted filenames in a way that let them affect the archiving command.

That opened up the boundary between the service account and root, allowing me to collect the final flag.

```text
Archive service-account execution: confirmed
User and root flags: collected [redacted]
```

## What I’d fix

The thing that stuck with me was how ordinary the inputs looked. A clinic name and a filename are both just data. It's important to keep DICOM metadata out of shell commands, and make the backup treat archive filenames as literal inputs. I’d also run the backup with only the permissions it needs, keeping the archive service away from backup credentials and configuration. On the web side, unique passwords, MFA and login throttling each address different parts of what happened on PeakBook, ironically (or not) highlighted by some of the residents themselves.

