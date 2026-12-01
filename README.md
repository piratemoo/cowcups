# CUPS local privilege escalation

cowcups cups-fontpath lpe

An unprivileged local user can trigger root cmd exec by submitting a print job with an attacker-controlled cups-fontpath option. The user advertises a PWG Raster printer with ippeveprinter; cups-browsed discovers it and creates an implicitclass queue. When the user prints to that queue, the root-run backend passes the job option through libcupsfilters to Ghostscript as an -I search path. Ghostscript loads the attacker’s gs_init.ps from that path, where a %pipe% command execs as root.

* No sudo/lpadmin required
* No pre-existing printer/victim interaction required
