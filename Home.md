**Cel:**
Stworzyć implementację oprogramowania typu [CAM](https://pl.wikipedia.org/wiki/Komputerowe_wspomaganie_wytwarzania) w języku C++, na licencji GNU General Public License ([GPL](https://pl.wikipedia.org/wiki/GNU_General_Public_License)). 

**Ogólny zarys działania:**
Aplikacja wczytuje plik o rozszerzeniu [*.obj](https://en.wikipedia.org/wiki/Wavefront_.obj_file), który zawiera w sobie informacje o współrzędnych modelu 3d w postaci wektorów. Następnie mając informację tylko i wyłącznie o współrzędnych modelu, tworzy kod maszynowy dla obrabiarek [CNC](https://pl.wikipedia.org/wiki/Computerized_Numerical_Control) czyli innymi słowy tworzy nowy program zrozumiały dla obrabiarki CNC - tzw. [G Code](https://pl.wikipedia.org/wiki/G_code), który opisuje w jaki sposób ma zachowywać się maszyna by wyciąć w danym materiale pożądany kształt (identyczny jak ten stworzony przez program do modelowania 3d np. Auto Inventor, Blender itd.). Docelowo plik z G Code'm zostanie zapisany z rozszerzeniem *.nc (format pliku zrozumiały dla obrabiarek CNC). Dodatkowe funkcjonalności stanowią podgląd modelu bezpośrednio w tworzonym oprogramowaniu (wyświetlanie, możliwość obracania w dowolnej płaszczyźnie), oraz możliwość ręcznej edycji utworzonego kodu maszynowego w celu wprowadzenia poprawek wg. preferencji użytkownika (np. zmiana numeru gniazda narzędziowego [np. gniazdo nr. 5 zawiera nóż oscylacyjny wymiarów 10x60x100 a nie gniazdo nr. 1, z kolei gniazdo nr. 6 zawiera wiertło o średnicy 9 mm a nie gniazdo nr. 2]).

**Preferowane UI:**
[url=https://ibb.co/fcTQEy][img]https://preview.ibb.co/dxAu7J/objcamp.png[/img][/url]

**Środowisko programistyczne (IDE):**
QT5 Creator wersja open-source:
https://www.qt.io/download

**Jak edytować projekt:**
Stwórz folder u siebie na dysku, do którego pobierzesz wszystkie pliki udostępniane w repozytorium. Następnie otwórz bezpośrednio z dysku, lub przez program QT Creator plik o rozszerzeniu "qt project file".
