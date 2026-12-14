
farkas15 — 2026. 11. 21. 23:22

reverse sherarching: nem kell másolni a snake BW-t. ha foodtol a snake hosszu BW ut nem éri el a real snake felyét akkor a maradék a* és megvan a megoldás. Ha a foodtol a snake hosszu BW ut visszaér a real snake fejig akkor végig kell generálni a hosszt ugy hogy megegyezzen a visszaérő rész a real snaker kanyarodásaival és ne legyen BW utközés. Im a genius!

farkas15 — 2026. 11. 22. 14:19

revetse search közben a real snake tail reduction kiszámithato az a* utmutato hoszából a legközelebbi pontján + manhatan dist. Ezzel a minimum reductional számolhat az BW keresés

farkas15 — 2026. 11. 29. 2:49

különböző módosítású a starok melyek más irányba keresnek és  egyszerre dolgoznak és az uj node jelőltjeiket beleteszik mind a tőbbi a star open setjébe. abban remélkedve hogy ojat találnak amit a másik nem talált volna de jobb fojtatási pont neki

farkas15 — 2026. 12. 01. 22:19

a stars: default hScore, cScore, seen pos at depth throwaway, wall hugger,  snake awoid, snake awoid + seen pos at depth throwaway

farkas15 — 2026. 11. 29. 3:00

try to make quantum grid (talán csak le kell próbálni tenni az irány maszkot és fa nem megy próbáld letenni az ellentétét és ha az megy jelőld meg a gridet hogy inverted. ez visza is invertálható lesz. az outer lajer feketén tartva. lehet elég csak az outer lajert invertálni a connectionsdict-ben foggalmam sincs hogy ez múködne e, talán finomítva)

