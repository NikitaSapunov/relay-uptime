# relay-uptime

Check von außen für Reel Relay. Alle 5 Minuten (GitHub verzögert geplante Läufe oft um einige Minuten) ruft eine GitHub Action den öffentlichen Webhook-Pfad auf. 403 heißt, Relay antwortet. Antwortet er dreimal hintereinander nicht, im Abstand von 40 s, geht eine Telegram-Meldung raus. Die Meldung wiederholt sich alle 6 h. Sobald Relay wieder antwortet, kommt eine Entwarnung.

Das Repo ist öffentlich, weil GitHub Actions in öffentlichen Repos nichts kostet. Hier steht nur die ohnehin öffentliche Callback-Adresse. Bot-Token und Chat-ID liegen als verschlüsselte Secrets. Die Logs geben nur den HTTP-Status aus.

Testnachricht: `gh workflow run uptime.yml -R NikitaSapunov/relay-uptime -f test_alert=true`
