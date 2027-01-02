# uig-honeypot-data

Aggregated, privacy-safe output of the honeypot described in
https://github.com/estul-lachin/honeypot, read by https://uig.me/honeypot/.
Replaced every minute by a single force-pushed commit. No IP addresses.
recent.json (the last hour of events) is rebuilt every minute; the other files every hour.
reports/ holds one file per finished ISO week (UTC) and an index.json.
network.json summarizes the Suricata IDS alerts of the last 30 days (counts only).
IP geolocation by DB-IP (https://db-ip.com), CC BY 4.0.
