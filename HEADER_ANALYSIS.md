# Email Header Analysis — Quick Reference

## Steps to extract headers
- Gmail: Open message → More (three dots) → Show original.
- Outlook (web): ... → View message source.
- Thunderbird: View → Message Source.

## What to inspect
- `Received:` lines — read bottom-up: the earliest server is near the bottom.
- `Return-Path:` — bounce address.
- `Message-ID:` — should have a domain matching sender or MTA.
- `Authentication-Results:` — shows SPF/DKIM/DMARC outcomes. Example:
    - `spf=pass` or `spf=fail`
    - `dkim=pass` or `dkim=fail`
- `X-Spam-Status:` — spam score added by some filters.

## Example suspicious signs
- `Received:` chain shows a reseller or unusual country origin inconsistent with sender.
- SPF `softfail` or `fail`.
- DKIM `neutral` or `fail`.
- `Return-Path` domain different from `From` domain.

## Using online analyzers
- Paste full headers into:
  - MXToolbox Header Analyzer
  - Google's Toolbox (messageheader)
  - Mailheader.org

