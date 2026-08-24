# Stomatološka ordinacija Ajdanovac — website

Statični sajt: `index.html` (početna stranica), `support.js` (runtime) i folder `assets/` sa svim fotografijama. Ne zahteva build ni server.

## Hostovanje na GitHub Pages

1. Napravi novi repozitorijum na GitHub-u (npr. `ajdanovac-website`).
2. Ubaci sadržaj ovog foldera u root repozitorijuma (`index.html`, `support.js`, folder `assets/`, `.nojekyll`, `README.md`) — zadrži istu strukturu, jer index.html referencira `assets/...` relativnim putanjama.
3. Settings → Pages → Source: `Deploy from a branch` → Branch: `main`, folder: `/ (root)` → Save.
4. Sajt će za minut biti dostupan na `https://<korisnik>.github.io/<repo>/`.

### Sopstveni domen
Settings → Pages → Custom domain: upiši domen (npr. `ajdanovac.rs`), pa kod registrara dodaj:
- `A` zapise na 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- ili `CNAME` (za www) na `<korisnik>.github.io`

## Šta treba znati
- Navigacija radi preko sidrišta (`#o-nama`, `#usluge`, `#tim`, `#prostor`, `#iskustva`, `#kontakt`) — sve je jedna stranica.
- Forma za zakazivanje otvara Gmail sa popunjenim podacima na stom.ord.ajdanovac@gmail.com. Za slanje sa servera (bez otvaranja mejla) potreban je servis kao Formspree, Web3Forms ili Netlify Forms.
- Google recenzije su unete kao tekst; nisu povezane sa API-jem.
- Telefonski linkovi: `tel:+381641768609`.
