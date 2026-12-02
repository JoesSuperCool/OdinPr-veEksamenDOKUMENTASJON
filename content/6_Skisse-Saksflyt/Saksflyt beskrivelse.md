1. En bruker opplever et IT-problem. 
2. De åpner brukerstøtte applikasjonen og registrerer en ticket med eget navn, tittel og beskrivelse. 
3. Informasjonen sendes fra brukernettet, gjennom pfSense, til webserveren. Der lagres saken i SQLite-databasen, med unik saks-ID og status "åpen". 
4. Brukerstøtte får tilgang til saken, vurderer problemet og kan endre status til "under behandling". 
5. Brukerstøtte gjennomfører deretter hva de må av feilsøking, med mulighet til å sende melding til brukeren. Om førstelinjesupport ikke løser problemet kan saken eskaleres. 
6. Når saken er løst endrer brukerstøtte statusen til "avsluttet". 
7. Saken og alle meldinger blir lagret etter saken er avsluttet slik at det er mulig å lære fra den. 