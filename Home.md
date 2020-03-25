## Gałęzie projektu
**master** - gałąź główna projektu. Zmiany wprowadzane do tej gałęzi będą raz na jakiś czas, po wcześniejszym ustaleniu, na przykład po ukończeniu jakiejś funkcjonalności. Zmiany wprowadzone do tej gałęzi będą zawsze wprowadzane z gałęzi develop.  
  
**develop** - gałąź rozwojowa projektu. Nie wprowadzamy zmian do tej gałęzi bezpośrednio. Dopiero gdy skończymy pracę na własnej gałęzi tworzymy _pull request_, aby zmiany z naszej gałęzi zostały wprowadzone do gałęzi rozwojowej  
  
**własne gałęzie** - Gałęzie na których będziemy pracować, zmiany z tych gałęzi trafią da gałęzi develop. Proponuję nazywać je zaczynając od **feature/** lub **bugfix/** (np. "feature/krotki-opis-zmian"). Gałąź tworzymy u siebie w repozytorium lokalnym, synchronizujemy z repozytorium zdalnym kiedy tylko mamy na to ochotę. Gdy zmiany z własnych gałęzi będą wprowadzone do repozytorium zdalnego to **usuwajmy gałęzie (z repozytorium zdalnego) żeby nie zrobił się burdel w projekcie.**  

_PS. nie uda się Wam nic wrzucić bezpośrednio (bez pull requesta) do gałęzi master i develop, są wprowadzone ograniczenia_  

_PS2. Dla ułatwienia ustawiam gałąź develop jako gałąź domyślną, jeśli ściągniecie repozytorium domyślnie będziecie mieć gałąź develop. Także przy tworzeniu pull requesta domyślnie będzie Wam proponować mergowanie do gałęzi develop._  

### Cheat sheet:
  
**Tworzenie własnej gałęzi z gałęzi develop:**  
`git checkout develop` - zmiana aktualnej gałęzi na develop  
`git pull origin develop` - synchronizacja aktualnej gałęzi (w lokalnym repozytorium) z repozytorium zdalnym   
`git checkout -b "feature/nazwa-nowej-galezi"` - zmiana aktualnej gałęzi na nową gałąź o podanej nazwie, zachowując pliki z gałęzi poprzedniej (tu - develop)   

**Merge'owanie zmian:**  
Gdy już macie wprowadzone zmiany które chcecie wprowadzić z własnego brancha do gałęzi develop to:  
`git pull origin develop` - pobranie zmian wprowadzonych gałęzi develop (zmusi do ewentualnego rozwiązania konfliktów)  
`git push origin moja-nazwa-brancha` - wrzucenie własnego brancha do zdalnego repozytorium  
Później wchodzicie na githuba, na tego brancha i klikacie create pull request.  
## CI/CD  
### Co to jest CI/CD  

**CI = Contiguous Integration** - polega na tym, że zmiany które wprowadzicie w kodzie są automatycznie budowane i wykonywane zostają wszystkie testy jednostkowe (na jakimś zdalnym serwerze). Jeśli zmiany w kodzie które wprowadzicie spowodują, że aplikacja się nie zbuduje lub jakiś test nie przejdzie - będzie widoczne to tutaj na githubie (znak ❌ zarówno przy branchu na którym build nie przeszedł jak i przy commicie) i w takim przypadku github nie pozwoli wprowadzić zmian do gałęzi develop i master przez pull request.

**CD = Contiguous Delivery / Contiguous Deployment** - dwie nazwy, różnią się implementacją. Różnica jest taka, że przy Contiguous Delivery po pozytywnym przejściu builda zostanie dostarczona gotowa wersja aplikacji, gotowa do pobrania z chmury (i to jest już w naszym projekcie), a w Contiguous Deployment gotowa wersja aplikacji zostaje automatycznie wdrożona (częste np. w aplikacjach webowch).

### Narzędzie
Wcześniej planowałem użyć **Jenkins'a**, jako że to jest najpopularniejsze darmowe narzędzie, ale wymagałoby ode mnie postawienia go na jakimś serwerze (a takiego nie posiadam, a płacić nie ma sensu :D). Dlatego z tym repozytorium zintegrowałem narzędzie **Travis**, które dla projektów open-source jest w pełni darmowe.  

## Organizacja pracy
W firmach często stosuje się metodologię **Scrum**, ale nie sądzę, żeby to był dobry pomysł tutaj, w momencie gdy nie mamy ściśle określonego czasu pracy nad projektem. Wtedy wygląda to tak że dzieli się proces rozwijania aplikacji na tzw. "**sprinty**" - jest to okres czasu ściśle określony, najczęściej trwający od 1 do 4 tygodni (W mojej pracy były 2-tygodniowe sprinty). Każdy sprint ma określone cele, taski które powinny być wykonane w jego czasie. Sprinty planowane są przez osobę na stanowisku **Product Owner**.  
Proponuję u nas takie podejście że każdy może i trochę będzie takim Product Ownerem. Nie będziemy mieć ściśle określonych ram czasowych, ale proponuję korzystać z **kanban**a (taka tablica z zadaniami, na której widać kto co robi w danym momencie i co jest zaplanowane na najbliższą przyszłość projektu.  
Dodawanie tasków możliwe jest przez zakładkę **Issues**, a kanban dostępny jest w zakładce **Projects**.
Taski powinny być jak najmniejszymi zadaniami, które mogą być dobrze zdefiniowane.

## Przydatne linki:
[Kurs Git który polecam, po polsku](https://www.youtube.com/watch?v=D6EI7EbEN4Q&list=PLjHmWifVUNMKIGHmaGPVqSD-L6i1Zw-MH)