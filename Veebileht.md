# Lühitutvustus
Veebileht tutvustab firma MemberNest produktiivsust tõstvaid teenuseid ja tööriistu. Pakutud on kõrgelt innovatiivseid teenuseid, näiteks NestFlix, mis pakub automatiseeritud alternatiivset kogemust Netflixi tarbimisele, kindlustades produktiivsuse kasvu. (Tegemist on fiktsionaalse firmaga, inspiratsiooni on võetud teenusepakkujalt Zapier).

# Ülesehitus
Veebileht koosneb ühest pealehest ja kahest vahelehest. Vahelehtedeks on ostukorv ja sisse logimine/registreerimine. Veebilehe päis, jalus ja peamised stiili elemendid on ühised kõigil vahelehtedel. Päises on nupp millega avaneb lehekülje keele valik. Igale lehele on nii inglise keelne kui eesti keelne vaste, mis on linkitud vastavas keeles teiste vahelehtedega.

## Avaleht (Vastutab Karl Gregor Urmet)
Avaleht käitub maandumislehena, mis haarab tähelepanu hero-sektsiooni, keriva kliendibaasi ning rabavate reklaamlausetega. Edasi suunab avaleht teistele vahelehtedele, sh. ostukorvi ja sisselogimise/registreerimise lehele.

## Ostukorv (Vastutab Robin Sander Pilt)
Ostukorvi leht võimaldab kasutajal hallata ostukorvi sisu. Kasutaja saab eemaldada tooteid, klikkides prügikasti ikoonile iga toote kõrval. Samuti on võimalik muuta toote (tellimisteenuse) kestust kuudes, mis mõjutab lõpphinda. Leht arvutab automaatselt toodete kogusumma, lisab maksu ja kuvab lõppsumma. Kui ostukorv on tühi, kuvatakse vastav teade.

## Login/register (Vastutab Jasper Suursild)
Sellel vahelehel on võimalik sisse logida või registreerida ennast uueks kasutajaks, et teha tellimusi. Login ja Registreeri akende vahel vahetamine toimub JavaScripti kasutades, mis tähendab et ei ole vaja kahte erinevat vahelehte. Login ja Registreeri aken on dünaamiline, ja suurus muutub vastavalt valikule.

***
**Tiimiliikmed:** Robin Sander Pilt, Karl Gregor Urmet ja Jasper Suursild