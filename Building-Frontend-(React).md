# Potrzebne
* nodejs https://nodejs.org/en/ (Recomended version)
* npm(instaluje się z nodejs)/yarn 

# Jak to zrobić?
* Po zainstalowaniu nodejs wchodzimy przez terminal/konsole do katalogu projektu (root)
* Wpisujemy `npm install`
* Aby uruchomić build wpisujemy `npm run watch`, teraz przy każdym zapisaniu pliku frontend się przebuduje.

Po uruchomieniu `npm run watch` frontend builduje się i zapisuje w resources/static/js oraz w target/classes/static/js. 

# Jeśli się pluje błedami
* Usunąć wszystkie katalogi node_modules oraz wszystkie pliki package-lock.json (katalog główny oraz src/main/js).