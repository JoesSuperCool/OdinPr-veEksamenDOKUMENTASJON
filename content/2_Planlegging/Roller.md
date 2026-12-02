#### gb-firewall01
Fungerer som ruter og brannmur ved hjelp av pfSense. Håndterer trafikk mellom IP-segmentene og benytter brannmurregler for å kontrollere tilgangen til nettverksressurser.
#### gb-web01
Webserver som drifter brukerstøttesystemet og tilhørende datalagring. Serveren tilgjengeliggjør webapplikasjonen for klientene og er plassert i et separat IP-segment fra de ordinære brukerne.
#### gb-admin01
Administratorklient med utvidede tilganger til systemet og nettverksressursene. Klienten er plassert på samme IP-segment som webserveren for å muliggjøre administrasjon, utvikling og vedlikehold.
#### gb-bruker01
Brukerklient som benyttes til å opprette og registrere brukerstøttesaker. Klienten er plassert i et separat IP-segment med begrensede tilganger av sikkerhetsmessige årsaker.