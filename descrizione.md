
Crea un prototipo giocabile nel browser del mio gioco «Development hell».
IL GIOCO IN UNA FRASE: il giocatore sconfigge orde di nemici che aumentano esponenzialmente rendendolo più forte ma livellando il gioco migliora davanti a lui
VISUALE E GRAFICA: 2D, top down; il protagonista è rettangolo rosso, i nemici sono cerchi verdi e triangoli lilla, la mappa di gioco è un piano bianco, in alto alla schermata c’è il timer e il livello del protagonista, sopra al riquadro di gioco, in modo da non sovrastare la zona di gameplay, il riquadro di gioco occupa tutta la finestra mantenendo i 4:3. Niente immagini esterne.
COMANDI: frecce o WASD per muoversi; R per ricominciare, E per il menu, Q per la ulti.
REGOLE:
1. hp del protagonista=1000
2. hp cerchi verdi=500
3. danno dei proiettili=250
4. movimento protagonista=7 pixel al secondo x10
5. movimenti cerchi verdi=10 pixel al secondo verso il protagonista x5
6. spara un proiettile ogni due secondi
7. il proiettile trova il nemico più vicino al momento del suo spawn e si muove in quella retta
8. il proiettile si muove 20 pixel al secondo x5
9. i nemici fanno danno da contatto
10. danno dei cerchi verdi=200 per secondo di contatto 
11. Timer da 10 minuti da sopravvivere per vincere
12. Ogni 6 secondi spawna da 1 a 3 di cerchi verdi
13. ogni nemico alla propria morte rilascia per terra un cristallo di exp
14. il cristallo di exp quando raccolto conferisce 5 exp al protagonista
15. ogni 15 di exp il protagonista sale di livello, per ogni livello il valore dell'exp necessaria aumenta di 5
16. ogni volta che il protagonista sale di livello si presenta una schermata di scelta tra tre potenziamenti possibili; se ne può scegliere solo uno
17. I potenziamenti possibili sono: aumento del danno (+125 danni per livello), aumento della velocità di spawn dei proiettili (-0.15 secondi per livello), aumento della velocità di movimento dei proiettili (+5 pixel per livello [applicato al valore base pre-moltiplicazione]), aumento del raggio del magnete (+1.5 per livello), aumento della velocità del protagonista (+1 pixel per livello), aumento della vita (100hp ogni livello), sparo di un proiettile aggiuntivo (+1 per livello, il secondo viene sparato verso il secondo nemico piu vicino, il terzo verso il terzo ecc)
18. menu di pausa con continua, ricomincia o esci
19. Ogni minuto il numero del pull di nemici spawnati aumenta di uno (1-3  ->  2-4)
20. livello massimo per i potenziamenti possibili è 10
21. i nemici vengono spawnati fuori dal riquadro di gioco
22. dopo il primo minuto di gioco possono iniziare a spawnare i nemici triangoli lilla (la crescita del loro spawn rate segue le regole dei cerchi verdi) ogni 10 secondi, questi triangoli hanno il doppio delle statistiche dei cerchi in tutto, tranne la velocità che resta uguale. le dimensioni sono un x1.5 dei cerchi
23. i cristalli vengono attratti dal protagonista dentro un'area circolare che ha come raggio il doppio della dimensione del protagonista
24. ogni 70 secondi c'è una possibilità di fare un'attacco stanziale (ulti), che prenda un'area circolare dal raggio che sia dieci volte la grandezza del protagonista, che faccia 500 punti danno.
FEEDBACK: piccola esplosione alla morte dei nemici e per l’impatto dei proiettili. grande esplosione all'attivazione della ulti, con scossa della schermata di gioco. schermata di vittoria o sconfitta.
NON AGGIUNGERE: punteggi, altri livelli, musica, salvataggi, cambiamento dimensione gioco in base alla dimensione della finestra.
FORMATO: un unico file index.html con HTML, CSS e JavaScript semplice nello stesso file; niente React, niente TypeScript, niente librerie esterne. Il file deve funzionare anche aperto dal disco con un doppio clic.




