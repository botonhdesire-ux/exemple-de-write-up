# 🕵️ OSINT CTF Write-Up

## Challenge: Invisible Footprint

------------------------------------------------------------------------

## 🧩 Description

An online user left digital traces across multiple platforms.\
Your mission was to identify the user's primary pseudonym and retrieve
the hidden flag from one of their public profiles.

**Hint:**\
\> "He likes repetitive numbers."

Flag format: `FLAG{...}`

------------------------------------------------------------------------

## 🔎 Step 1: Initial Analysis

During a previous stage of the challenge, a hidden number was extracted
from an image using steganography tools.

Extracted value:

    33333333

The hint strongly suggested that repetitive numbers were significant,
meaning this sequence could be used as a username or identifier.

------------------------------------------------------------------------

## 🌐 Step 2: Basic OSINT Research

### Google Search

Search query used:

    "33333333"

Results were mostly generic and not directly exploitable.

------------------------------------------------------------------------

## 🛠️ Step 3: Username Enumeration

Tool used: **Sherlock**

``` bash
python sherlock.py 33333333
```

Sherlock identified possible matches on:

-   GitHub\
-   Reddit

GitHub was selected for further investigation.

------------------------------------------------------------------------

## 💻 Step 4: GitHub Analysis

The GitHub profile contained:

-   A public repository named `personal-notes`
-   A visible `README.md` file

Inside the README:

    Security is poetry.

This phrase appeared meaningful and aligned with the challenge theme.

------------------------------------------------------------------------

## 📂 Step 5: Repository Exploration

Further inspection revealed a configuration example file:

`.env.example`

Inside:

    FLAG{osint_is_power}

------------------------------------------------------------------------

## 🚩 Final Flag

    FLAG{osint_is_power}

------------------------------------------------------------------------

## 🧠 Methodology Summary

1.  Extract hidden data from image (steganography)
2.  Interpret semantic hint
3.  Perform Google search
4.  Use Sherlock for username enumeration
5.  Investigate GitHub profile
6.  Explore repositories
7.  Retrieve exposed flag

------------------------------------------------------------------------

## 🛠️ Tools Used

-   zsteg\
-   Sherlock\
-   Google Dorking\
-   Manual OSINT techniques\
-   GitHub analysis

------------------------------------------------------------------------

## 🎓 Lessons Learned

-   Small hints can be critical
-   Username reuse is common across platforms
-   Public repositories often expose sensitive information
-   OSINT relies on correlation and persistence

------------------------------------------------------------------------

## 📌 Conclusion

This challenge demonstrates how seemingly insignificant data --- such as
repetitive numbers --- can lead to full digital traceability.

OSINT is not about hacking.\
It is about intelligent analysis of publicly available information.

------------------------------------------------------------------------

*Write-up prepared for educational and portfolio purposes.*
