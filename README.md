# Aplikace Marek – web pro GitHub Pages

Statický web na adresu https://aplikace-marek.github.io/ .
Nahraje ho Marek sám, jeden krok = jedna akce.

## Vytvoření repozitáře a nahrání webu

1. Otevři https://github.com/new (přihlášený jako aplikace-marek).
2. Do pole Repository name napiš přesně: aplikace-marek.github.io
3. Nech Public a klikni na Create repository. Nic dalšího nezaškrtávej.
4. V novém repozitáři klikni na odkaz „uploading an existing file“.
5. Rozbal zip aplikace-marek-web.zip u sebe v počítači.
6. Přetáhni do okna GitHubu VŠECHNY soubory a složky z rozbaleného zipu
   (index.html, složky aplikací, assets, 404.html, .nojekyll i tento README).
   Pozor: přetahuj obsah zipu, ne samotný zip a ne nadřazenou složku.
7. Dole klikni na Commit changes.
8. V repozitáři otevři Settings → Pages.
9. U „Build and deployment“ nech Source: Deploy from a branch,
   Branch: main a složku / (root). Klikni na Save.
10. Počkej pár minut a otevři https://aplikace-marek.github.io/
    Měl by se ukázat úvod webu s výběrem aplikací.

## Ověření adres

Po spuštění zkontroluj, že se otevírají:

- https://aplikace-marek.github.io/
- https://aplikace-marek.github.io/ceny-u-pumpy/
- https://aplikace-marek.github.io/ceny-u-pumpy/soukromi/
- https://aplikace-marek.github.io/ceny-u-pumpy/privacy/
- https://aplikace-marek.github.io/svetelny-okraj/
- https://aplikace-marek.github.io/svetelny-okraj/soukromi/
- https://aplikace-marek.github.io/svetelny-okraj/privacy/
- https://aplikace-marek.github.io/budik-s-prehledem/
- https://aplikace-marek.github.io/budik-s-prehledem/soukromi/
- https://aplikace-marek.github.io/budik-s-prehledem/privacy/

## Co změnit v Google Play Console

Až web pojede, změň v Play Console tyto adresy:

Ceny u pumpy:
- Web aplikace: https://aplikace-marek.github.io/ceny-u-pumpy/
  (stará adresa ceny-u-pumpy.github.io/aplikace/ už nefunguje)
- Zásady ochrany osobních údajů (česky):
  https://aplikace-marek.github.io/ceny-u-pumpy/soukromi/
- Privacy policy (anglicky, pokud bude anglický záznam):
  https://aplikace-marek.github.io/ceny-u-pumpy/privacy/

Světelný okraj:
- Zásady ochrany osobních údajů (česky):
  https://aplikace-marek.github.io/svetelny-okraj/soukromi/
- Privacy policy (anglicky):
  https://aplikace-marek.github.io/svetelny-okraj/privacy/

Budík s přehledem (až bude zakládat záznam v Play Console):
- Zásady ochrany osobních údajů (česky):
  https://aplikace-marek.github.io/budik-s-prehledem/soukromi/
- Privacy policy (anglicky):
  https://aplikace-marek.github.io/budik-s-prehledem/privacy/

Stará stránka zásad Cen u pumpy na serveru
(https://cenyupumpy.aplikacemarek.workers.dev/privacy) může zatím zůstat,
dokud nové adresy neověříš. Odkazy uvnitř aplikací se změní až
v dalších verzích aplikací.
