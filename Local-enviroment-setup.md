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

# Ważne informacje
1. Wszystko związane z spring data znajdziesz tu https://docs.spring.io/spring-data/commons/docs/2.0.0.RELEASE/reference/html/
2. @Component - adnotacja klasy, coś jak Bean lub ManagedBean ale lepsze, pozwala na wstrzyknięcie do innego Componentu.
3. @Autowired - adnotacja pola w klasie lub kontruktora preferowany zapis:

        class MojaSuperKlasa 
            private final SuperBean superBean;

            @Autowired
            MojaSuperKlasa(SuperBean superBean) {
                this.superBean = superBean;
            }
        }

4. repostiories - coś jak DAO/Service, wszystkie dziedziczą po CrudRepository co daje bazową funkcjonalność CRUD na danej Entity. 
Bonusowa wiedza: Spring magic, repository to interfejs i definiowanie w nich metod zgodnych ze spring-data daje implementacje takim metodą (Intellij podpowiada) przykład to Role findBy${nazwaPolaZEntity}(String name);
Ta magia ma bardzo dużo metod więc proszę szukać.
5. DTOs - Projections z dokumentacji spring-data, klasy pozbawione prezystencji (nie łączą sie z bazą co chwile). Używamy do przesyłania na front. 
6. Ważny cykl - Request -> Controller -> przerobienie danych przez serwis -> przpakowanie danych na DTO -> return danych -> Response.
7. Lombok - fajna rzecz do klas typu DTO dodaje się tylko pola do klasy i oznacza ją przez adnotację @Value z lombok i nie trzeba robić koństruktorów i setterów i getterów i takie tam.
8. Popbieranie DTOs prosto z repozytorium - https://docs.spring.io/spring-data/commons/docs/current/reference/html/#projection.dynamic i sekcja wyżej.