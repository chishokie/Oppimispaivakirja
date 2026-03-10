# Oppimispäiväkirja: Paikallinen git

__Mikä osion tehtävissä oli vaikeaa ja mikä helppoa? Mikä auttoi minua oppimaan? Miten selvitin esteet?__

Aluksi oli vaikeaa ymmärtää koko aihe ja mitä tehjtävissä piti tehdä, mutta kun pääsi vauhtiin loppu tuntui helpolta. Sain apua kaveriltani, jonka lisäksi kysyin myös ChatGPT:ltä apua tietyissä kohdissa.

## Osiossa käyttämäni Git-komennot

| Komento | Kuvaus |
| --------| ------ |
<<<<<<< HEAD
| mkdir demo | Luo hakemiston |
| cd demo | Vaihtaa uuden hakemiston oletushakemistoksi |
| git init | Aloittaa gitissä uuden pojektin |
| git add hello.html | Lisää hello.html tiedoston seuraavaan talletukseen |
| git add . | Lisää koko hakemiston seuraavaan talletukseen |
| git commit –m "Lisätty toiminnallisuutta" | Tallettaa ja kirjaa "Lisätty toiminnallisuutta" kommentin |
| git status | Tarkistaa työtilan muutoksia |
| git log | Näkee commit historian |
| git rm test.txt | Poistaa tiedoston test.txt |
| git commit -m "Tiedosto poistettu" | Tekee commitin kaikista muutoksista |
| git mv hello.html index.html | Nimeää hello.html tiedoston index.html tiedostoksi |
| git tag harjoitus2 | Lisää Git-repositorioon harjoitus2 tagin |
| git branch | Näyttää olemassa olevat haarat
| git branch tyylit | Luo tyylit haaran |
| git switch tyylit | Vaihtaa tyylit haaraan |
| git merge tyylit | Yhdistää tyylit haaraan |
| git checkout master  | Vaihtaa master haaraan |
=======
| touch hello.html | luo hello.html nimisen tiedoston |
| git status | tarkistaa repositorion tilanteeen |
| cd git-harjoitukset | siirtyy git-harjoitukset nimiseen kansioon |
| code test.txt | avaa codessa test.txt nimisen tiedoston |
| git config --global user.name chishokie | asettaa Gitin käyttäjänimen globaalisti  |
| git config --global user.email lumi.siri03@gmail.com | asettaa Gitin sähköpostiosoitteen |
| git config --global core.editor "code --wait" | määrittää Visual Studio Coden oletuseditoriksi Git-kommenteille |
| git config --global --list | näyttää globaalit Git-asetukset |
| mkdir git-harjoitukset | luo git-harjoitukset nimisen kansion |
| git init | luo uuden git repositorion nykyiseen kansioon |
| git add test.txt | sisällyttää test.txt tiedoston seuraavaan committiin |
| git commit -m "Lisätty test.txt" | tekee "Lisätty test.txt" nimisen commitin |
| git log | näyttää commit historian |
| git log --stat | näyttää commit historian ja tiedoston muutokset |
| git log --oneline | näyttää commit historian |
| git tag harjoitus2 | luo harjoitus2 nimisen tagin |
| git tag | näyttää kaikki repositorion tagit |
| git rm -f test.txt | poistaa test.txt tiedoston |
| git restore --staged index.html | poistaa index.html tiedoston staging alueelta |
| git restore --staged . | poistaa kaikki tiedostot staging alueelta |
| git revert HEAD | luo uuden commitin |
| git checkout -b tyylit | luo tyylit nimisen haaran ja siirtyy siihen |
| git checkout tyylit | siirtyy tyylit nimiseen haaraan |
| git branch | näyttää kaikki haarat |
| git merge --no-ff tyylit -m "Yhdistetty tyylit-haara masteriin" | yhdistää tyylit nykyiseen haaraan ilman fast-forward-mergea ja lisää merge viestin |
| git clone https://github.com/mruonavaara/git-oppimispaivakirja | lataa oppimispäiväkirja repositorion |


>>>>>>> paivakirja2
