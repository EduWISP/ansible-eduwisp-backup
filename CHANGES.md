# Changelog — ansible-eduwisp-backup

## Non rilasciato / Unreleased

- Dashboard: azioni «riavvia» e «registri» (agente versione 2). / *Dashboard: reboot and logs actions.*
- Server collegati dalla dashboard (ADR-0044): agente `eduwisp-gestione backup` con la chiave `gestione-backup`; il ruolo somma ai server dell'inventario quelli di `/etc/eduwisp-backup/server-dashboard.json`, e il firewall include `/etc/nftables.d/eduwisp-dashboard*.nft`. / *Servers linked from the dashboard.*

- Irrobustimento (Lynis): assemblatore solo per root (HRDN-7222), maschera 027 (AUTH-9328), AIDE con impronte SHA-512 (FINT-4350/4402). Il driver delle chiavette USB resta attivo, come richiesto. / *Hardening for Lynis; USB storage stays enabled.*

- Dashboard, scheda «Gestione»: agente `eduwisp-gestione` e chiavi `gestione-proxy` (proxy) e `gestione-certificato` (scuola e famiglia), legate al solo comando della loro funzione. / *Dashboard “Management” tab: new agent and keys.*
- Irrobustimento come sui server applicativi (Lynis): moduli del kernel non usati spenti, parametri del kernel, pacchetti di controllo (debsums, rkhunter, acct, sysstat, passwdqc), password più costose, permessi di cron, avviso legale, SSH più stretto (MaxSessions 2, LogLevel VERBOSE), audit. / *Hardening aligned with the application servers.*

- **La console diventa la «dashboard dei server»**, anche nei nomi tecnici: variabili `eduwisp_dashboard_*`, file `dashboard_agente.yml`, cartella degli agenti `/var/lib/eduwisp-dashboard`. / *The console becomes the server dashboard, technical names included.*

- Console: tolte dai server tutte le chiavi della console che non sono quelle attuali, anche dopo una reinstallazione allo stesso indirizzo.

- `eduwisp_bk_log_solo`: macchine che mandano solo i log di sicurezza, senza backup (la dashboard dei server, ADR-0044).

- Console (ADR-0044): quando la console cambia indirizzo, le sue vecchie chiavi vengono tolte dai server.

- Console, passo 3: il server di backup non riceve mai l'agente di reinstallazione (R7). / *Console step 3: never on the backup server.*
- Console dei server, passo 2 (ADR-0044): agente `eduwisp-azione`, unità `eduwisp-console-aggiorna.service` e chiavi delle azioni (`eduwisp_console_chiavi_azioni`), ognuna legata alla sua sola azione e installata solo se l'azione ha senso su questo server. / *Console step 2: per-action forced-command keys.*
- Collezioni Ansible prese dai repository git ufficiali con la versione fissata, non più da Ansible Galaxy (che a volte non risponde). / *Collections from their git repositories, pinned.*

- Agente di stato per la console dei server (ADR-0044): `/usr/local/sbin/eduwisp-stato`, e, se impostate `eduwisp_console_chiave_stato` e `eduwisp_console_indirizzo`, la chiave della console in `authorized_keys` di root legata al solo comando di stato e al solo indirizzo della console. / *Console status agent with a forced-command key.*

- Ricezione dei log di sicurezza dei server EduWISP (`eduwisp_bk_log_receive`): rsyslog con TLS sulla porta 6514, aperta solo ai server in `eduwisp_bk_clients`; un file per server in `/srv/log-remoti`, conservati `eduwisp_bk_log_retention_days` giorni. / Receives the EduWISP servers' security logs over TLS.

- Porte riservate alla rete di amministrazione (`eduwisp_bk_admin_only_ports`, per il pannello di gestione dell'ADR-0033) ed elenco pubblico dei server autorizzati in `/etc/eduwisp-backup/server.json`, senza chiavi. / *Admin-only ports and a public list of authorised servers for the management panel.*

- Prototipo v0 (ADR-0017): disco dati con LVM formattato solo se vuoto, BorgBackup in sola aggiunta con una chiave limitata per server, compattazione mensile dopo `borg check`, hardening, SSH con controllo anti-chiusura, nftables, fail2ban, auditd, AIDE, Monit con controllo dell'ultimo backup ricevuto, avvisi e riepilogo quotidiano via email. / *Prototype v0: append-only BorgBackup server on Debian stable with hardening and monitoring.*
