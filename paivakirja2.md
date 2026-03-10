# Oppimispäiväkirja: Paikallinen git

__Mikä osion tehtävissä oli vaikeaa ja mikä helppoa? Mikä auttoi minua oppimaan? Miten selvitin esteet?__

GitHub vaikutti hieman monimutkaiselta aluksi, mutta sen jälkeen asia selventyi. Taas ChatGPT oli hyvä selittämään kohdat joita en itse ensiksi tajunnut.

## Osiossa käyttämäni Git-komennot

| Komento | Kuvaus |
| --------| ------ |
| git remote add origin https://github.com/chishokie/harjoitus5.git  | yhdistää paikallisen repositorion GitHubiin nimellä origin |
| git remote -v | näyttää mihin paikallinen repositorio on yhdistetty |
| git push -u origin master | lähettää paikallisen master haaran GitHubiin ja asettaan sen oletushaaraksi |
| git fetch | lataa uudet muutokset |
| git checkout origin/master | vaihtaa master haaran näkyviin |
| git checkout master | vaihtaa paikalliseen master haaraan |
| git merge origin/master | yhdistää master haaran muutokset paikalliseen master haaraan |