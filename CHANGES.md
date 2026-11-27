# Changelog — ansible-eduwisp-backup

## Non rilasciato / Unreleased

- Prototipo v0 (ADR-0017): disco dati con LVM formattato solo se vuoto, BorgBackup in sola aggiunta con una chiave limitata per server, compattazione mensile dopo `borg check`, hardening, SSH con controllo anti-chiusura, nftables, fail2ban, auditd, AIDE, Monit con controllo dell'ultimo backup ricevuto, avvisi e riepilogo quotidiano via email. / *Prototype v0: append-only BorgBackup server on Debian stable with hardening and monitoring.*
