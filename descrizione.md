
Crea un prototipo giocabile nel browser del mio gioco «Development hell».
IL GIOCO IN UNA FRASE: il giocatore sconfigge orde di nemici che aumentano esponenzialmente rendendolo più forte ma livellando il gioco migliora davanti a lui
VISUALE E GRAFICA: 2D, top down; il protagonista è rettangolo rosso, i nemici sono cerchi verdi, la mappa di gioco è un piano bianco, in alto alla schermata c’è il timer e il livello del protagonista, sopra al riquadro di gioco, in modo da non sovrastare la zona di gameplay. Niente immagini esterne.
COMANDI: frecce o WASD per muoversi; R per ricominciare, E per il menu.
REGOLE:
1. hp del protagonista=1000
2. hp nemici=500
3. danno dei proiettili=250
4. movimento protagonista=10 pixel al secondo x10
5. movimenti nemici=5 pixel al secondo verso il protagonista x5
6. spara un proiettile ogni due secondi
7. il proiettile trova il nemico più vicino al momento del suo spawn e si muove in quella retta
8. il proiettile si muove 20 pixel al secondo x5
9. i nemici fanno danno da contatto
10. danno dei nemici=200 per secondo di contatto 
11. Timer da 10 minuti da sopravvivere per vincere
12. ogni tre secondi spawna un numero randomico di nemici che cresce con il passare del tempo
13. ogni nemico alla propria morte rilascia per terra un cristallo di exp
14. il cristallo di exp quando raccolto conferisce 5 exp al protagonista
15. ogni 15 di exp il protagonista sale di livello
16. ogni volta che il protagonista sale di livello si presenta una schermata di scelta tra tre potenziamenti possibili; se ne può scegliere solo uno
17. I potenziamenti possibili sono: aumento del danno (+25 danni per livello), aumento della velocità di spawn dei proiettili (-0.2 secondi per livello), aumento della velocità di movimento dei proiettili (+2 pixel per livello [applicato al valore base pre-moltiplicazione])
18. menu di pausa con continua, ricomincia o esci
FEEDBACK: piccola esplosione alla morte dei nemici e per l’impatto dei proiettili. schermata di vittoria o sconfitta.
NON AGGIUNGERE: punteggi, altri livelli, musica, salvataggi, cambiamento dimensione gioco in base alla dimensione della finestra.
FORMATO: un unico file index.html con HTML, CSS e JavaScript semplice nello stesso file; niente React, niente TypeScript, niente librerie esterne. Il file deve funzionare anche aperto dal disco con un doppio clic.




