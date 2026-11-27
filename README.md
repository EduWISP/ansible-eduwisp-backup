<p align="center"><img src="https://raw.githubusercontent.com/EduWISP/.github/main/branding/eduwisp-mark.svg" alt="EduWISP" height="72"></p>

# ansible-eduwisp-backup

**Server di backup** · *Backup server*

Ruolo Ansible che trasforma una VM o un piccolo computer con **Debian stable** nel server di backup dei server EduWISP ([ADR-0017](https://eduwisp.org/docs/decisioni/0017-server-di-backup/)).

> 🧪 **Stato: prototipo v0.** In funzione su `backup.eduwisp.org`, che riceve i backup di `server.eduwisp.org` (solo dati fittizi). Indice di hardening Lynis **76/100**. La ISO di installazione arriverà dopo, insieme a quella del server principale.

🇬🇧 *Ansible role turning a Debian stable VM or small computer into the backup server for EduWISP servers: append-only BorgBackup, client-side encryption, hardening, firewall, monitoring. **Status: prototype v0**, running on `backup.eduwisp.org`.*

## Cosa fa / What it does

| Area | Dettagli |
|---|---|
| Disco dati | Disco separato dal sistema, indicato con `/dev/disk/by-id/...`, con LVM ed ext4 montato su `/srv/borg` (`nodev,nosuid,noexec`). **Formattato solo se vuoto**: se trova partizioni o file system si ferma |
| BorgBackup | Un archivio per ogni server EduWISP. Ogni chiave SSH può solo eseguire `borg serve --append-only --restrict-to-repository` sul proprio archivio, solo dall'indirizzo dichiarato, con una quota |
| Cifratura | Sul server EduWISP (`repokey-blake2`): il server di backup **non conosce le passphrase** |
| Spazio | Le cancellazioni dei client diventano effettive solo con la compattazione mensile, eseguita qui dopo `borg check`: fino ad allora un archivio cancellato per errore o da un attaccante si recupera |
| Sicurezza | Hardening del kernel, SSH solo con chiavi e cifrari moderni, root solo dalle reti di amministrazione (con controllo anti-chiusura prima di riavviare SSH), nftables che accetta SSH solo dalla rete di amministrazione e dai server autorizzati, fail2ban, auditd, AIDE, aggiornamenti di sicurezza automatici, log per 90 giorni |
| Monitoraggio | Monit: servizi, disco di sistema, disco degli archivi, **ore dall'ultimo backup ricevuto** da ciascun server; avvisi e riepilogo quotidiano via email |

## Uso / Usage

```bash
ansible-galaxy collection install -r requirements.yml
cp examples/inventory.example.yml ~/backup-inventory.yml   # e adattalo
ANSIBLE_ROLES_PATH=.. ansible-playbook -i ~/backup-inventory.yml examples/playbook.yml
```

Sul server EduWISP, in [`ansible-eduwisp`](https://github.com/EduWISP/ansible-eduwisp):

```yaml
eduwisp_backup_repo: "ssh://borg@backup.example.org:22/srv/borg/repos/server.example.org"
```

Il ruolo `ansible-eduwisp` crea la chiave `/root/.ssh/eduwisp_backup.pub`: copiala in `eduwisp_bk_clients` qui, applica questo ruolo, poi applica `ansible-eduwisp`, che crea l'archivio cifrato. **Esporta subito chiave e passphrase** dell'archivio e conservale fuori da entrambi i server.

## Prove fatte / Tested

- Backup e prova di ripristino di `server.eduwisp.org` verso `backup.eduwisp.org`.
- Con la chiave del server: **cancellazione dell'archivio rifiutata**, altri percorsi vietati, nessuna shell.
- Compattazione mensile, avvisi e riepilogo via email; seconda esecuzione del ruolo senza modifiche.

## Dipendenze / Dependencies

Collezioni `ansible.posix` e `community.general`. Server di backup: Debian 13 (Trixie) con un secondo disco.

## Privacy

Il server di backup conserva solo archivi **cifrati** dai server EduWISP e non ha le chiavi per leggerli. Vedi [PRIVACY.md](PRIVACY.md).

## Licenza / License

**AGPL-3.0-or-later**, con termini aggiuntivi di attribuzione e tutela del nome (sezione 7): vedi [LICENSE](LICENSE) e [NOTICE.md](NOTICE.md). I contributi richiedono il [DCO](https://github.com/EduWISP/.github/blob/main/CONTRIBUTING.md#dco) (`git commit -s`).
