# Privacy — ansible-eduwisp-backup

Il server di backup riceve gli archivi dei server EduWISP, che possono contenere dati personali, anche di minori. Gli archivi sono **cifrati sul server EduWISP** prima dell'invio (`repokey-blake2`): il server di backup non conosce le passphrase e non può leggerli.

| Dato | Dove | Finalità | Conservazione | Chi vi accede |
|---|---|---|---|---|
| Archivi cifrati dei server EduWISP | `/srv/borg/repos/<server>` | Continuità operativa e ripristino (art. 32 GDPR) | Secondo le regole di conservazione del server EduWISP (per esempio 7 giornalieri, 4 settimanali, 6 mensili) | Nessuno in chiaro; amministratori di sistema solo in forma cifrata |
| Indirizzi IP e nomi dei server, log di accesso SSH | journald | Sicurezza | 90 giorni | Amministratori di sistema |

Le cancellazioni (per esempio per diritto all'oblio) si estendono ai backup alla loro naturale scadenza, dopo la compattazione mensile: va indicato nell'informativa della scuola.

🇬🇧 *Stores only archives encrypted by EduWISP servers; the backup server cannot read them. SSH logs kept 90 days.*
