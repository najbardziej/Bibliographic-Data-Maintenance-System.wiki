## Gałęzie projektu
**master** - gałąź główna projektu. Zmiany wprowadzane do tej gałęzi będą raz na jakiś czas, po wcześniejszym ustaleniu, na przykład po ukończeniu jakiejś funkcjonalności. Zmiany wprowadzone do tej gałęzi będą zawsze wprowadzane z gałęzi develop.  
  
**develop** - gałąź rozwojowa projektu. Nie wprowadzamy zmian do tej gałęzi bezpośrednio. Dopiero gdy skończymy pracę na własnej gałęzi tworzymy _pull request_, aby zmiany z naszej gałęzi zostały wprowadzone do gałęzi rozwojowej  
  
**własne gałęzie** - Gałęzie na których będziemy pracować, zmiany z tych gałęzi trafią da gałęzi develop. Proponuję nazywać je zaczynając od **feature/** lub **bugfix/** (np. "feature/krotki-opis-zmian"). Gałąź tworzymy u siebie w repozytorium lokalnym, synchronizujemy z repozytorium zdalnym kiedy tylko mamy na to ochotę.  

_PS. nie uda się Wam nic wrzucić bezpośrednio do gałęzi master i develop, są wprowadzone ograniczenia_  

### Cheat sheet:  
**Tworzenie gałęzi:**  
`git checkout develop` - zmiana aktualnej gałęzi na develop  
`git pull origin develop` - synchronizacja aktualnej gałęzi (w lokalnym repozytorium) z repozytorium zdalnym   
`git checkout -b "feature/nazwa-nowej-galezi"` - zmiana aktualnej gałęzi na nową gałąź o podanej nazwie, zachowując pliki z gałęzi poprzedniej (tu - develop)   
  
## CI/CD  
### Co to jest CI/CD  
**CI = Contignous Integration** - polega na tym, że zmiany które wprowadzicie w kodzie są automatycznie budowane i wykonywane zostają wszystkie testy jednostkowe (na jakimś zdalnym serwerze). Jeśli zmiany w kodzie które wprowadzicie spowodują, że aplikacja się nie zbuduje lub

Wcześniej planowałem użyć **Jenkins'a**, jako że to jest najpopularniejsze darmowe narzędzie, ale wymagałoby ode mnie postawienia go na jakimś serwerze (a takiego nie posiadam). Dlatego z tym repozytorium zintegrowałem narzędzie **Travis**, które dla projektów open-source jest w pełni darmowe.

## Przydatne linki:
[Kurs Git który polecam, po polsku](https://www.youtube.com/watch?v=D6EI7EbEN4Q&list=PLjHmWifVUNMKIGHmaGPVqSD-L6i1Zw-MH)