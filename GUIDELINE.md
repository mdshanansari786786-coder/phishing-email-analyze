# Phishing Email Analysis — Step-by-Step Guideline

Follow these numbered steps exactly when analyzing a suspicious email. This guide assumes you will NOT click any links or open attachments in the original email.

## 1. Obtain a safe sample (practice)
- Use a sanitized, non-functional sample for training. Do **not** use live malicious links.
- Example sample is in `SAMPLE_EMAIL.txt`.

## 2. Examine the sender address for spoofing
- Look at the `From:` address and the display name (e.g., "Support Team <support@example.com>").
- Check whether the domain (part after `@`) matches the legitimate service (e.g., `@amazon.com` vs `@amazon-security.com`).
- Watch for subdomains or extra words: `login.amazon.com.scamdomain.com` is malicious.
- Check for homograph attacks (using similar-looking characters). If unsure, search WHOIS for the domain.

## 3. Check email headers for discrepancies
- Export the full raw headers from your email client (Gmail: "Show original"; Outlook: "View message source").
- Paste headers into an online header analyzer (e.g., MXToolbox, Google's toolbox) or read manually.
- Key fields to verify:
  - `Received:` chain — shows the mail servers that handled the message (should originate from legitimate provider or known MTA).
  - `Return-Path` — where bounces go; should match sender domain.
  - SPF, DKIM, DMARC result lines — look for `pass` vs `fail`.
  - `Message-ID` — unusual IDs or domains can be suspicious.

## 4. Identify suspicious links or attachments (without clicking)
- Do not click links. Hover to reveal actual link (or inspect raw message source).
- If link domain does not match the claimed sender, it's suspicious.
- Attachments with `.zip`, `.exe`, `.scr`, `.js`, `.docm` are high-risk.
- For attachments, use a safe sandbox or upload to VirusTotal (only with non-sensitive samples).

## 5. Look for urgent or threatening language
- Phrases like "act now", "within 24 hours", "your account will be locked" are common phish tactics.
- Emotional manipulation also includes "You are owed a refund" or "You've won".

## 6. Note mismatched URLs
- Compare visible link text vs actual link (raw `href`).
- Use an online URL expander for shortened links (e.g., bit.ly) before visiting.
- If a link points to a known file-hosting or cloud storage but claims to be a bank, treat as suspicious.

## 7. Verify spelling and grammar
- Many phishing emails contain typos, awkward phrasing, or poor punctuation.
- Generic greetings like "Dear Customer" are common; legitimate providers often use your name.

## 8. Summarize phishing traits
- Create a short report listing the findings:
  - Spoofed sender? (Yes/No) — details
  - SPF/DKIM/DMARC results
  - Suspicious links/attachments (filenames/domains)
  - Urgency/threatening language
  - Spelling/grammar and personalization
  - Final risk rating (High/Medium/Low)
- Store this report in your ticketing system or incident tracker.

## Safety notes
- Never open attachments or click links in a suspicious message on your production device.
- If necessary, copy the raw email into a safe, isolated VM for analysis.

