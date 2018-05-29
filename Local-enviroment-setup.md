# Co potrzebne?
* Intellij (najlepiej Ultimate)
* Maven (ten z Intellij powinien dać radę)
* Lombok - https://projectlombok.org/setup/intellij
* git & Github
* MySQL Server - https://dev.mysql.com/downloads/mysql/

# Co zrobić?
1. Fork https://github.com/dannnoon/pz-2018-system-rozgloszeniowy do swojego konta Github
2. Clone swojego forknietego repo
3. Open project with Intellij - powinien się sam skonfigurować (wybierasz ten folder gdzie masz root projektu)
4. Instalujesz plugin Lombok do Intellij
5. na mysql serwerze stawiasz baze o nazwie "broadcastsystem" (character codding - default), ważne żeby baza chodziła na porcie 3306. Jeśli chcesz inaczej to zedytuj plik application.properties z projektu.
6. na mysql serwerze albo masz albo robisz usera - login: "root", hasło: "root" (jesli wolisz inaczej edytuj application.properties)
7. Uruchom aplikacje z poziomu Intellij lub mavena, jeśli nie masz wybranego nic w prawym górnym rogu to albo przejdź do klasy BroadcastApplication i kliknij zieloną strzałkę przy nazwie klasy albo kombinuj samemu.

