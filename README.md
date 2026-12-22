# relay-uptime

Check von außen für Reel Relay. Alle 5 Minuten (GitHub verzögert geplante Läufe oft um einige Minuten) rufen drei GitHub-Runner parallel den öffentlichen Webhook-Pfad auf, jeder mit 2 Versuchen. 403 heißt, Relay antwortet. Ein Lauf gilt erst als gescheitert, wenn alle drei Runner scheitern, weil einzelne Runner (am 22.12.2026 einer im AWS-Netz 3.42.x) den VPS nie erreichen. Ihre SYN-Pakete kamen auf dem VPS nicht an. Erst wenn zwei Läufe hintereinander scheitern, also nach rund 10 Minuten, geht eine Telegram-Meldung mit dem Fehlergrund raus (DNS, abgelehnt, Timeout, TLS). Die Meldung wiederholt sich alle 6 h. Sobald Relay wieder antwortet, kommt eine Entwarnung.

Das Repo ist öffentlich, weil GitHub Actions in öffentlichen Repos nichts kostet. Hier steht nur die ohnehin öffentliche Callback-Adresse. Bot-Token und Chat-ID liegen als verschlüsselte Secrets. Die Logs geben nur den HTTP-Status aus.

Testnachricht: `gh workflow run uptime.yml -R NikitaSapunov/relay-uptime -f test_alert=true`
