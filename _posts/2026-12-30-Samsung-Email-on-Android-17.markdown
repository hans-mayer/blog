---
layout: post
title:  Samsung Email on Android 17
date:   2026-12-30 15:13:00 CET
last_modified_at: 2026-12-30 19:13:59 CET
lang: en
categories: 
---

## Technical Note: Samsung Email on Android 17 / One UI 9.0 Losing LAN Access

### Symptom 

On a Samsung Galaxy S25 (Android 17, API 37, One UI 9.0), the pre-installed ```Samsung Email``` app stops synchronizing with a local IMAP server on the same RFC1918 network (e.g., Dovecot on `192.168.241.9:10993`). Inside the app, only the loading bar keeps running; attempting to change the server settings results in a generic connection failure message. Other devices on the LAN (including older Android / One UI versions such as an S22) continue to work normally.

### Diagnosis

* A server-side `tcpdump` on the mail server shows general Wi-Fi traffic to and from the S25, but ```no TCP `SYN` packets``` to port `10993`.
* The behavior looks like a local firewall on the smartphone, as the packets never leave the Wi-Fi interface.

### Root Cause

With ```Android 17 (API 37)```, ```Local Network Protection``` enforces a per-app block on local address ranges (RFC1918, Link-Local, mDNS). Apps targeting the corresponding `targetSdk` require the `ACCESS_LOCAL_NETWORK` permission, which is grouped under ```NEARBY_DEVICES ("Nearby devices")```.
* ```Exceptions:``` Only system-level paths such as local DNS (`UDP/TCP 53`) are generally exempt—standard ports like HTTP (`80`) or IMAPS (`993`/`10993`) are not whitelisted globally.
* ```Background:``` Designed to prevent local device fingerprinting (LAN scans without location permission) and unauthorized access to weakly secured internal services.

### Solution

Go to ```Settings → Apps → Email → Permissions → Nearby devices``` and set it to ```Allow```. Local connections to `192.168.x.x` are restored immediately and synchronization resumes normally.


