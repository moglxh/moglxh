[README (5).md](https://github.com/user-attachments/files/35943952/README.5.md)<p align="center">
  <img src="assets/banner.svg" width="100%" alt="moglxh: malware and threat analysis, junior, in training" />
</p>

<h3 align="center">I like asking "what is this file actually doing?" and then finding out.</h3>

---

## 🧬 Triage report: `moglxh`

| Field | Value |
|:--|:--|
| **Type** | Human, junior, very curious |
| **Target role** | Malware analysis / threat intelligence (SOC analyst is the way in) |
| **Daily driver** | Linux (Kali) |
| **Packed with** | Networking, C/C++, a lot of stubbornness |
| **Behavior** | Opens things. Reads them. Writes down what they do. |
| **Verdict** | Not senior. Not pretending to be. Improving every week. |

<p align="center">
  <img src="assets/terminal.svg" width="100%" alt="Animated self-check: what I know, what I'm learning, what I can't do yet" />
</p>

---

## 🎛️ Skill meters (the honest version)

```text
Linux command line      ▰▰▰▰▱   daily driver
Networking              ▰▰▰▱▱   solid fundamentals
C / C++                 ▰▰▰▱▱   can read it, can write it
Pentest basics          ▰▰▰▱▱   TryHackMe Jr Penetration Tester path done
Bash                    ▰▰▱▱▱   basic scripting
Python                  ▰▰▱▱▱   light, leveling up
objdump / strings       ▰▰▱▱▱   used on real binaries
Wireshark / pcaps       ▰▱▱▱▱   getting started
Ghidra                  ▰▱▱▱▱   first steps
Windows internals / PE  ▰▱▱▱▱   just starting
Binary Ninja            ▱▱▱▱▱   not yet
Full malware RE         ▱▱▱▱▱   not yet, working on it
```

Meters go up when I've actually done the thing, not when I've watched a video about it.

---

## 🔬 How I look at a file

```text
 file ─▶ strings ─▶ objdump -d ─▶ what does it touch? ─▶ write it down
  │         │            │                  │                   │
 what    URLs, IPs,   what the code    files, network,     so future me
 is it?  odd names    really does      processes           (and you) can
                                                            check my work
```

<details>
<summary><b>🧪 Lab rules I follow (click)</b></summary>

1. Anything suspicious runs in a **VM**, never on my main machine.
2. **Snapshot first.** Revert after.
3. Isolated network. No "just a quick check" on the real one.
4. If I'm unsure whether it's safe, it isn't. I look at it statically first.
5. Every finding gets written down, even the boring ones.

</details>

<details>
<summary><b>📚 What I can do right now (click)</b></summary>

- Identify a file's type and poke around inside it with `file`, `strings`, `objdump -d` and a few other Linux tools
- Move around Linux comfortably: files, permissions, processes, SSH
- Read and write C/C++, and script small things in Bash
- Run recon and basic exploitation labs (TryHackMe Jr Penetration Tester path)

</details>

<details>
<summary><b>🚧 What I can't do yet, and am working on (click)</b></summary>

- Reverse a real malware sample end to end
- Use Ghidra or Binary Ninja fluently
- Read Windows internals and the PE format without a cheat sheet
- Map behavior to MITRE ATT&CK in my sleep
- Run a SIEM

Listing these on purpose. They're the roadmap.

</details>

---

## 🗺️ Lab queue

- [x] Linux + networking foundations
- [x] TryHackMe: Jr Penetration Tester
- [ ] Windows internals + PE file format
- [ ] Ghidra: open small harmless binaries, understand every function
- [ ] Wireshark: find the beacon in a pcap
- [ ] MITRE ATT&CK: map a public malware report by hand
- [ ] First published analysis (small sample, honest write-up)
- [ ] SOC analyst fundamentals

Pinned repos are the real work. Anything unfinished says so in its own README.

---

## 🔐 Side quest

Recruiters and nerds only. Decode this:

```text
eW91IGZvdW5kIGl0LiBoZWxsbyByZWNydWl0ZXIsIGxldHMgdGFsayBtYWx3YXJlLg==
```

Hint: `echo '<that string>' | base64 -d`

---

<p align="center">
  <code>$ exit</code><br/>
  <sub>Take it apart. Understand it. Write it down.</sub>
</p>
