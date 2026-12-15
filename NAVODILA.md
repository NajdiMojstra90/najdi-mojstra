# NajdiMojstra – prva različica

## Kaj je vključeno
- `index.html`: temna odzivna predstavitvena stran in obrazec.
- `Code.gs`: Google Apps Script sprejemnik; shrani povpraševanje v Google Sheets in pošlje e-poštno obvestilo.
- `zasebnost.html` in `pogoji.html`: osnutka, ki ju je treba pred objavo dopolniti in pravno preveriti.

## Brezplačna objava (GitHub Pages)
1. Ustvarite brezplačen račun na GitHub.com.
2. Ustvarite nov javni repository, npr. `najdi-mojstra`.
3. Naložite `index.html`, `zasebnost.html` in `pogoji.html` v korensko mapo.
4. Odprite Settings > Pages.
5. Pri Build and deployment izberite Deploy from a branch, branch `main`, folder `/ (root)`, nato Save.
6. GitHub bo prikazal brezplačen naslov `https://VAŠ-UPORABNIK.github.io/najdi-mojstra/`.

## Povezava obrazca z e-pošto in evidenco
1. V Google Drive ustvarite Google preglednico, npr. `NajdiMojstra – povpraševanja`.
2. V preglednici izberite Extensions > Apps Script.
3. V urejevalnik prilepite vsebino datoteke `Code.gs`.
4. V prvi vrstici kode zamenjajte `VSTAVITE_SVOJ_EMAIL` s svojim e-poštnim naslovom. Shranite projekt.
5. Izberite Deploy > New deployment > Web app.
6. Execute as: Me. Who has access: Anyone. Objavite in odobrite zahtevana dovoljenja.
7. Kopirajte ustvarjeni Web app URL.
8. V `index.html` poiščite `VSTAVITE_URL_GOOGLE_APPS_SCRIPT` in ga zamenjajte s kopiranim URL-jem.
9. V nogi strani zamenjajte `VSTAVITE_SVOJ_EMAIL` s kontaktnim naslovom.
10. Ponovno naložite posodobljeni `index.html` v GitHub repository.

## Preizkus
- Oddajte testno povpraševanje, za katerega imate dovoljenje za uporabo.
- Preverite, ali se je vrstica pojavila v Google Sheets.
- Preverite prejem e-poštnega obvestila (tudi mapo Spam).
- Preverite, da je dovoljenje za posredovanje izvajalcem ločeno in neobvezno.

## Pomembne omejitve in varnost
- Google Apps Script je javno dosegljiv endpoint; pred resno uporabo dodajte zaščito pred neželenimi oddajami, omejevanje zlorab in spremljanje kvot.
- Ne pošiljajte kontaktov izvajalcem, če ni ustrezne pravne podlage in jasnega obvestila/dovoljenja. Zbirajte samo nujne podatke.
- Osnutka zasebnosti in pogojev nista pravno dokončana. Vstavite resnične podatke upravljavca, namene, pravne podlage, roke hrambe, prejemnike, pravice posameznikov in kontakt za zasebnost.
- Zavarovalna dejavnost je regulirana; zavarovalne kategorije ne uporabljajte za dejansko zastopanje ali posredovanje brez preveritve dovoljenj in pravil AZN.
- Če ste zaposleni v Avstriji in bi odprli dejavnost v Sloveniji, pred registracijo preverite čezmejno socialno zavarovanje in davčne obveznosti.
- Google Sheets bo vseboval osebne podatke. Omejite dostop samo na osebe, ki jih potrebujejo, in vklopite zaščito računa z dvostopenjskim preverjanjem.
