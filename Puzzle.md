Układanka

Napisz program układający z danego zestawu klocków oczekiwany kształt. Zarówno docelowy kształt jak i klocki składają się z kwadratów o boku jednostkowej długości. 
Z każdego klocka można skorzystać co najwyżej raz, ale nie trzeba wykorzystywać wszystkich klocków. Klocki można obracać wokół własnej osi o wielokrotność 90 stopni oraz "odwracać na drugą stronę". Znaczy to, że klocek:
XXXX
X
można umieścić w docelowym kształcie w każdy z poniższych sposobów:
XXXX XXXX  XX        XX
X       X  X   X  X   X
           X   X  X   X
X       X  X   X  X   X
XXXX XXXX     XX  XX
Wejście

W pierwszej linii podane będą:
w – szerokość planszy,
h – wysokość planszy,
n – liczba klocków.
Następnie pojawi się n opisów klocków, każdy postaci:
wi hi
k00k10...
k01k11...
...
gdzie wi to szerokość klocka, hi to jego wysokość. Kolejne hi linii po wi znaków opisują wygląd klocka – jeżeli kxy jest kropką oznacza to pusty kwadrat zaś X oznacza kwadrat należący do klocka.
Na koniec pojawi się h linii po w znaków, opisujących kształt do utworzenia. Kropka oznacza, że dane pole powinno pozostać puste, X oznacza że pole powinno zostać zasłonięte klockiem.
Liczba klocków nie przekroczy 15 a ich wymiary nie będą większe niż 5x5.
Wymiary planszy nie przekroczą 24x24.
Wyjście

Na wyjściu należy wypisać docelowy kształt, zastępując znaki X literami odpowiadającymi klockom, które zajmują dane pole. Znak A odpowiada pierwszemu klockowi na wejściu, B drugiemu itp.
Przykład

Wejście
8 8 12
3 3
.XX
XX.
.X.
5 1
XXXXX
2 4
X.
X.
X.
XX
4 2
XX..
.XXX
2 3
XX
XX
X.
3 3
XXX
.X.
.X.
3 2
X.X
XXX
3 3
X..
X..
XXX
3 3
X..
XX.
.XX
3 3
.X.
XXX
.X.
4 2
..X.
XXXX
3 3
XX.
.X.
.XX
XXXXXXXX
XXXXXXXX
XXXXXXXX
XXX..XXX
XXX..XXX
XXXXXXXX
XXXXXXXX
XXXXXXXX

Wyjście
ACCCCLLK
AAAICLKK
HAIILLEK
HII..EEK
HHH..EEF
GGJDDFFF
GJJJDDDF
GGJBBBBB
 
Wejście
10 6 12
3 3
.XX
XX.
.X.
5 1
XXXXX
2 4
X.
X.
X.
XX
4 2
XX..
.XXX
2 3
XX
XX
X.
3 3
XXX
.X.
.X.
3 2
X.X
XXX
3 3
X..
X..
XXX
3 3
X..
XX.
.XX
3 3
.X.
XXX
.X.
4 2
..X.
XXXX
3 3
XX.
.X.
.XX
XXXXXXXXXX
XXXXXXXXXX
XXXXXXXXXX
XXXXXXXXXX
XXXXXXXXXX
XXXXXXXXXX

Wyjście
ABBBBBLHHH
AAADDDLLLH
CADDKKKKLH
CEEEIFKJGG
CEEIIFJJJG
CCIIFFFJGG


