# Komisionálna skúška – SGX (SMART technológie)
**Škola:** Stredná priemyselná škola informačných technológií, Kysucké Nové Mesto  
**Predmet:** SGX – SMART technológie  
**Ročník:** 4.  


---

## Pokyny pre študenta

Táto komisionálna skúška pokrýva celé preberané učivo predmetu **SGX – SMART technológie** za školský rok. Predmet je zameraný na moderné technológie v oblasti vývoja softvéru, správy systémov, virtualizácie, kontajnerizácie, verzovacích systémov, monitoringu a AI-asistovaného vývoja, vrátane teoretických základov programovania, objektovo-orientovaného prístupu a algoritmizácie.

Vypracovanie nemá stanovené časové ani nástrojové obmedzenia. Študent je oprávnený zvoliť si programovací jazyk (C++ alebo C#, pokiaľ nie je stanovené inak), prostredie a formu záznamu riešenia podľa vlastného uváženia. Hodnotí sa správnosť riešenia, hĺbka pochopenia prezentovaných princípov a schopnosť komplexne obhájiť každé rozhodnutie obsiahnuté v odovzdanom vypracovaní. Komisia je oprávnená požiadať o ústne vysvetlenie ľubovoľnej časti riešenia.

**Inštrukcie k odovzdaniu:** Klonuj tento repozitár, vypĺňaj odpovede priamo do tohto súboru na označené miesta a odovzdaj repozitár hodnotiacej komisii.

**Dva piliere výučby**, z ktorých vychádzajú všetky okruhy tejto skúšky:

- **Repozitáre** (primárny zdroj poznámok, príkladov a zadaní):
  - https://github.com/SPSITKNM/SPSITKNM
  - https://github.com/SPSITKNM/oop_opakovanie
  - https://github.com/SPSITKNM/SXG

- **Videosériál** (výkladové videá ku všetkým témam skúšky, od základov jazyka cez algoritmizáciu až po pokročilé systémové témy):  
  https://youtube.com/playlist?list=PLJW-oHbyRDeJt24tw-RaHJwxbXUCh3GrQ

---

## OKRUH 1 – Základy jazyka, dátové typy a riadenie toku
*(Repozitár: `SPSITKNM` -> `poznamky.md`)*

---

### 1.1 – Dátové typy a pamäť

**a)** Doplň tabuľku dátových typov v C# (alebo ich ekvivalenty v C++):

| Typ    | Veľkosť | Rozsah / Popis      | Príklad |
| ------ | ------- | ------------------- | ------- |
| byte   | 1 B     | 0–255               |         |
| int    | 4 B     | -2.1e9 až 2.1e9     | 42      |
| long   | 8 B     | veľmi veľký         | 100000L |
| float  | 4 B     | ~7 číslic presnosti | 3.14f   |
| double | 8 B     | ~15 číslic          | 3.14    |
| bool   | 1 B     | true/false          | true    |
| char   | 2 B     | Unicode znak        | 'A'     |
| string | ~       | reťazec             | "text"  |

**b)** Vysvetli rozdiel medzi **Stack** a **Heap** pamäťou. Kde sa alokujú lokálne premenné a kde objekty vytvorené cez `new`? Čo je **garbage collector** v C# a prečo ho C++ nemá?

> **Odpoveď:**
>
> Stack: Lokálne premenné, funkcie, rýchly prístup, automatická správa. Heap: Dynamické objekty. new objekty -> heap. lokálne premenné -> stack. GC v C# automaticky uvoľňuje nepoužívaný heap. C++ nemá GC, používa manuálnu správu (`delete`).

**

**c)** Aký je výsledok nasledujúcich výrazov? Zdôvodni (pozor na implicitné pretypovanie):

```csharp
int a = 7 / 2;                  // výsledok: 3
double b = 7.0 / 2;             // výsledok: 3.5
int c = (int)3.99;              // výsledok: 3
string s = "Číslo: " + 5 + 3;  // výsledok: "Číslo: 53"
string t = "Číslo: " + (5 + 3);// výsledok: "Číslo: 8"
```

> **Odpoveď:**
>
> *(Doplň výsledky a zdôvodnenie pre každý výraz.)*

---

### 1.2 – Riadenie toku a cykly

**a)** Napíš program, ktorý prečíta číslo `n` zo vstupu a vypíše násobilku od 1×n do 10×n. Ak je `n` záporné, program vypíše chybovú hlášku a skončí.

```cpp
// ===== TVOJE RIEŠENIE – násobilka =====
int n;
cin >> n;

if (n < 0) {
    cout << "Chyba" << endl;
    return 0;
}

for (int i = 1; i <= 10; i++) {
    cout << i * n << endl;
}
// =======================================
```

**b)** Prepíš nasledujúci `if-else` reťazec na `switch` príkaz a ekvivalentne na **ternárny operátor** (ak to je možné):

```csharp
if (skore >= 90) stupen = "A";
else if (skore >= 75) stupen = "B";
else if (skore >= 60) stupen = "C";
else stupen = "F";
```

```csharp
// ===== TVOJE RIEŠENIE – switch =====
switch (skore / 10) {
    case 10:
    case 9: stupen = "A"; break;
    case 8:
    case 7: stupen = "B"; break;
    case 6: stupen = "C"; break;
    default: stupen = "F";
}

// ====================================

// ===== TVOJE RIEŠENIE – ternárny operátor =====

stupen = (skore >= 90) ? "A" :
         (skore >= 75) ? "B" :
         (skore >= 60) ? "C" : "F";

// ===============================================
```

**c)** Čo je rozdiel medzi `while` a `do-while` cyklom? Napíš príklad, kde je `do-while` nevyhnutný.

> **Odpoveď:**
>
> While -> kontrola na začiatku. do-while -> vykoná sa aspoň raz.

```cpp
// ===== TVOJE RIEŠENIE – príklad do-while =====

int x;
do {
    cin >> x;
} while (x < 0);

// =============================================
```

---

### 1.3 – Polia a kolekcie

**a)** Vysvetli rozdiel medzi **statickým poľom**, **dynamickým zoznamom (`List<T>`)**, **viacrozmerným poľom** a **jagged array**. Pre každé uveď jeden vhodný use-case.

> **Odpoveď:**
>
> pole: fixná veľkosť
> List: dynamický
> 2D pole: tabuľka
> jagged: pole polí

**b)** Implementuj metódu `int[] OtocPole(int[] vstup)`, ktorá vráti nové pole s prvkami v obrátenom poradí — **bez použitia vstavaných metód**. Napíš aj `Main()`, ktorý ju otestuje.

```cpp
// ===== TVOJE RIEŠENIE – OtocPole =====

int[] OtocPole(int[] v){
    int n = v.Length;
    int[] r = new int[n];
    for(int i=0;i<n;i++)
        r[i]=v[n-1-i];
    return r;
}

// =====================================
```

**c)** Napíš program, ktorý inicializuje maticu 3×3 hodnotami 1–9, vypíše ju naformátovane a vypočíta súčet diagonálnych prvkov (`riadok == stĺpec`).

```cpp
// ===== TVOJE RIEŠENIE – matica 3x3 =====

int m[3][3];
int val=1;

for(int i=0;i<3;i++)
 for(int j=0;j<3;j++)
    m[i][j]=val++;

int sum=0;

for(int i=0;i<3;i++){
 for(int j=0;j<3;j++){
    cout<<m[i][j]<<" ";
    if(i==j) sum+=m[i][j];
 }
 cout<<endl;
}

cout<<sum;

// ========================================
```

---

> **Mohlo by sa hodiť**
>
> *Konvencie pomenovania identifikátorov:*
> ```
> camelCase       -> lokálne premenné, parametre:  mojePremenná
> PascalCase      -> triedy, metódy, vlastnosti:   MojaTrieda
> snake_case      -> konštanty v C++:              max_hodnota
> SCREAMING_SNAKE -> globálne konštanty:           MAX_HODNOTA
> ```
>
> *Pretypovanie a reťazenie:*
> Operátor `+` pri `string` je ľavosmerný — výraz sa vyhodnocuje zľava doprava.
> `"text" + 5 + 3` -> `"text5" + 3` -> `"text53"` (nie `"text8"`!)

---

## OKRUH 2 – Objektovo-orientované programovanie
*(Repozitáre: `SPSITKNM`, `oop_opakovanie`)*

---

### 2.1 – Implementácia hierarchie tried

Navrhni a implementuj bankový systém podľa nasledujúcej špecifikácie:

**Trieda `Klient`** — atribúty `kod` (int), `meno` (string); konštruktor, metóda `zobraz()`  
**Trieda `Ucet`** *(abstraktná)* — atribúty `cislo`, `zostatok`, `majitel`; virtuálna metóda `moznoVybrat(double suma)` -> bool; metóda `vyber(double suma)`  
**Trieda `StandartnyUcet`** *(dedí od `Ucet`)* — `moznoVybrat()` vráti `true` ak `zostatok >= suma`  
**Trieda `UverUcet`** *(dedí od `Ucet`)* — pridáva `uverLimit`; `moznoVybrat()` povolí výber do mínusu do výšky limitu  
**Trieda `Banka`** — kolekcia `Ucet*`; metódy `pridajUcet()`, `spracujVybery(double suma)` *(demonštruj polymorfizmus)*

Povinné: destruktory kde treba (C++), UML diagram, heterogénna kolekcia v `Main()`.

```cpp
// ===== TVOJE RIEŠENIE – bankový systém =====

class Klient {
public:
    int kod;
    string meno;
    Klient(int k,string m):kod(k),meno(m){}
};

class Ucet {
protected:
    string cislo;
    double zostatok;
    Klient* majitel;

public:
    Ucet(string c,Klient* k,double z=0)
        :cislo(c),zostatok(z),majitel(k){}
    virtual bool moznoVybrat(double s)=0;

    void vyber(double s){
        if(moznoVybrat(s)) zostatok-=s;
    }

    virtual ~Ucet(){}
};

class StandartnyUcet: public Ucet{
public:
    StandartnyUcet(string c,Klient* k,double z)
    :Ucet(c,k,z){}

    bool moznoVybrat(double s) override{
        return zostatok>=s;
    }
};

class UverUcet: public Ucet{
    double limit;
public:
    UverUcet(string c,Klient* k,double z,double l)
    :Ucet(c,k,z),limit(l){}

    bool moznoVybrat(double s) override{
        return zostatok - s >= -limit;
    }
};

class Banka{
    vector<Ucet*> ucty;
public:
    void pridaj(Ucet* u){ucty.push_back(u);}
    void spracuj(double s){
        for(auto u:ucty) u->vyber(s);
    }
};

// ============================================
```

**UML diagram tried** (nakresli ASCII diagramom alebo popíš vzťahy):

```
===== UML DIAGRAM =====

Ucet ← Standartny, Uver
Banka HAS-A Ucet*
Ucet HAS-A Klient*

=======================
```

---

### 2.2 – Statický čítač a správa pamäte

Implementuj triedu `Spojenie` so statickým čítačom aktívnych inštancií (inkrement v konštruktore, dekrement v destruktore) a statickou metódou `getAktivnych()`. Napíš `Main()` demonštrujúci správnosť.

```cpp
// ===== TVOJE RIEŠENIE – statický čítač =====

class Spojenie {
    static int pocet;
public:
    Spojenie(){pocet++;}
    ~Spojenie(){pocet--;}
    static int getAktivnych(){return pocet;}
};
int Spojenie::pocet=0;

// ============================================
```

---

### 2.3 – Analytické otázky

**a)** Vysvetli **Liskovej substitučný princíp (LSP)**. Napíš príklad triedy, ktorá LSP **porušuje**, a vysvetli, aký problém to spôsobí za behu.

> **Odpoveď:**
>
> LSP: potomok musí byť plne nahraditeľný za parent.

> Porušenie:
> Ucet -> ZablokovanyUcet hádže exception -> rozbije   program.

```cpp
// ===== PRÍKLAD porušenia LSP =====

class Ucet {
public:
    virtual void vyber(double suma) {}
};

class ZablokovanyUcet : public Ucet {
public:
    void vyber(double suma) override {
        throw "Ucet je zablokovany";
    }
};

// ==================================
```

**b)** Porovnaj **dedičnosť (IS-A)** a **kompozíciu (HAS-A)**. Uveď konkrétny príklad z praxe, kde by dedičnosť bola nesprávna a kompozícia správna.

> **Odpoveď:**
>
> IS-A: dedičnosť (Auto je Vozidlo)
> HAS-A: kompozícia (Auto má Motor)

**c)** Aké problémy prináša **hlboká dedičnostná hierarchia** (5+ úrovní)? Prečo sa v modernom vývoji uprednostňuje kompozícia a rozhrania?

> **Odpoveď:**
>
> ťažká údržba
> krehký kód
> silná závislosť
> -> lepšia kompozícia

**d)** Prečo je **zapuzdrenie** základom udržiavateľného kódu? Popíš scenár, kde verejné atribúty spôsobia skrytú chybu pri rozširovaní systému.

> **Odpoveď:**
>
> verejné dáta -> nekonzistentnosť
> zlé validácie
> ťažké debugovanie

---

> **Mohlo by sa hodiť**
>
> *UML diagram tried — notácia:*
> ```
> ┌─────────────────┐
> │    <<abstract>> │
> │      Ucet       │
> ├─────────────────┤
> │ - cislo: string │   ← private
> │ # zostatok: dbl │   ← protected
> ├─────────────────┤
> │ + zobraz()      │
> │ {abstract}      │
> │ + moznoVybrat() │
> └───────┬─────────┘
>         △  ← dedičnosť (IS-A)
>   ┌─────┴──────┐
>   │            │
> StandartnyUcet  UverUcet
>
> Banka ──◆── Ucet*   (HAS-A)
> Ucet  ──◆── Klient  (HAS-A)
> ```
>
> *LSP jednoducho:* Kdekoľvek použiješ `Ucet*`, musí korektne fungovať aj `UverUcet*` — inak je návrh hierarchie chybný.

---

## OKRUH 3 – Algoritmizácia: zložitosť a lineárne dátové štruktúry
*(Repozitár: `SPSITKNM` -> `algoritmizacia.md`, YouTube playlist)*

---

### 3.1 – Analýza časovej zložitosti

Urči Big O zložitosť každého úseku a **písomne zdôvodni** — nestačí uviesť len výsledok:

```cpp
// (a) — čo sa deje s j?
for (int i = 0; i < n; i++)
    for (int j = i; j < n; j++)
        cout << i + j;

// (b)
int x = n;
while (x > 1)
    x = x / 2;

// (c) — dve rôzne vstupné premenné
void f(int a, int b) {
    for (int i = 0; i < a; i++) cout << i;
    for (int j = 0; j < b; j++) cout << j;
}

// (d) — vnorené na rôznych premenných
for (int i = 0; i < a; i++)
    for (int j = 0; j < b; j++)
        cout << i * j;
```

> ** Odpoveď – zložitosti a zdôvodnenia:**
>
> (a) Zložitosť: O(n²) — Zdôvodnenie: vonkajší cyklus ide n-krát a vnútorný sa pre každé i spustí približne n−i-krát, čo dáva kvadratický počet operácií.
>
> (b) Zložitosť: O(log n) — Zdôvodnenie: premenná sa v každom kroku delí dvomi, takže počet iterácií rastie logaritmicky podľa zmenšovania n. 
>
> (c) Zložitosť: O(a+b) — Zdôvodnenie: ide o dva nezávislé lineárne prechody, ktoré sa nesčítavajú násobením, ale sčítajú.
>
> (d) Zložitosť: O(ab) — Zdôvodnenie: každý prvok vonkajšieho cyklu sa kombinuje so všetkými prvkami vnútorného cyklu, čo tvorí kartézsky súčin počtov.

**Analytická otázka:** Prečo sa `O(n² + n)` zjednodušuje na `O(n²)`? Je toto zjednodušenie vždy správne?

> **Odpoveď:**
>
> Pretože v Big-O sa ignorujú konštanty a menej významné členy, a pre veľké n dominuje najrýchlejšie rastúci člen n².

---

### 3.2 – Implementácia: Singly Linked List

Implementuj v C++ triedu `LinkedList` so všetkými nasledujúcimi metódami. Uzly alokuj dynamicky, v destruktore pamäť uvoľni.

| Metóda | Zložitosť | Poznámka |
|---|---|---|
| `append(int val)` | O(1) | Pridaj na koniec |
| `prepend(int val)` | O(1) | Pridaj na začiatok |
| `deleteFirst()` | O(1) | Odstráň prvý uzol |
| `deleteLast()` | O(n) | Odstráň posledný uzol |
| `get(int index)` | O(n) | Vráť ukazateľ na uzol |
| `set(int index, int val)` | O(n) | Nastav hodnotu uzla |
| `insert(int index, int val)` | O(n) | Vlož uzol na pozíciu |
| `deleteNode(int index)` | O(n) | Zmaž uzol na pozícii |
| `reverse()` | O(n) | Obrať zoznam in-place |
| `print()` | O(n) | Vypíš celý zoznam |

```cpp
// ===== TVOJE RIEŠENIE – LinkedList =====

#include <iostream>
using namespace std;

class Node {
public:
    int value;
    Node* next;

    Node(int v) : value(v), next(nullptr) {}
};

class LinkedList {
private:
    Node* head;
    Node* tail;
    int size;

public:
    LinkedList() : head(nullptr), tail(nullptr), size(0) {}

    // O(1)
    void append(int val) {
        Node* node = new Node(val);
        if (!head) head = tail = node;
        else {
            tail->next = node;
            tail = node;
        }
        size++;
    }

    // O(1)
    void prepend(int val) {
        Node* node = new Node(val);
        node->next = head;
        head = node;
        if (!tail) tail = node;
        size++;
    }

    // O(1)
    void deleteFirst() {
        if (!head) return;
        Node* temp = head;
        head = head->next;
        delete temp;
        size--;
        if (!head) tail = nullptr;
    }

    // O(n)
    void deleteLast() {
        if (!head) return;
        if (head == tail) {
            delete head;
            head = tail = nullptr;
            size--;
            return;
        }

        Node* curr = head;
        while (curr->next != tail) {
            curr = curr->next;
        }
        delete tail;
        tail = curr;
        tail->next = nullptr;
        size--;
    }

    // O(n)
    Node* get(int index) {
        if (index < 0 || index >= size) return nullptr;
        Node* curr = head;
        for (int i = 0; i < index; i++) {
            curr = curr->next;
        }
        return curr;
    }

    // O(n)
    void set(int index, int val) {
        Node* node = get(index);
        if (node) node->value = val;
    }

    // O(n)
    void insert(int index, int val) {
        if (index <= 0) {
            prepend(val);
            return;
        }
        if (index >= size) {
            append(val);
            return;
        }

        Node* prev = get(index - 1);
        Node* node = new Node(val);
        node->next = prev->next;
        prev->next = node;
        size++;
    }

    // O(n)
    void deleteNode(int index) {
        if (index < 0 || index >= size) return;
        if (index == 0) {
            deleteFirst();
            return;
        }

        Node* prev = get(index - 1);
        Node* temp = prev->next;
        prev->next = temp->next;
        if (temp == tail) tail = prev;
        delete temp;
        size--;
    }

    // O(n)
    void reverse() {
        Node* prev = nullptr;
        Node* curr = head;
        tail = head;

        while (curr) {
            Node* next = curr->next;
            curr->next = prev;
            prev = curr;
            curr = next;
        }
        head = prev;
    }

    // O(n)
    void print() {
        Node* curr = head;
        while (curr) {
            cout << curr->value << " ";
            curr = curr->next;
        }
        cout << endl;
    }

    ~LinkedList() {
        Node* curr = head;
        while (curr) {
            Node* next = curr->next;
            delete curr;
            curr = next;
        }
    }
};

// ========================================
```

> ** Odpoveď – analytické doplnenie:**
>
> Prečo je `deleteLast()` O(n) a ako to rieši DLL?
> Pretože musíme prejsť celý zoznam, aby sme našli predposledný prvok. Dvojito spojený zoznam má pointer na predchádzajúci uzol -> deleteLast je O(1).
>
> Rozdiel medzi DLL a circular LL, kedy je každý vhodný?
> DLL (doubly linked list): rýchle mazanie oboma smermi, viac pamäte
> Circular LL: posledný uzol ukazuje na prvý, vhodné pre cyklické procesy (napr. scheduler)
---

### 3.3 – Implementácia: Stack — overenie zátvorkového výrazu

Implementuj `bool jeVyvazeny(string vyraz)` pomocou **vlastnej implementácie Stack** (nie `std::stack`). Spracuj kombináciu `()`, `[]`, `{}`.

Príklady: `"{[()]}"` -> `true` | `"{[(])}"` -> `false` | `"((("` -> `false` | `""` -> `true`

```cpp
// ===== TVOJE RIEŠENIE – Stack + jeVyvazeny() =====

#include <iostream>
#include <stack>
using namespace std;

bool jeOtvorena(char c) {
    return c == '(' || c == '[' || c == '{';
}

bool jePar(char otvorena, char zatvorena) {
    return (otvorena == '(' && zatvorena == ')') ||
           (otvorena == '[' && zatvorena == ']') ||
           (otvorena == '{' && zatvorena == '}');
}

bool jeVyvazeny(string expr) {
    stack<char> s;

    for (char c : expr) {
        if (jeOtvorena(c)) {
            s.push(c);
        } else {
            if (c == ')' || c == ']' || c == '}') {
                if (s.empty()) return false;
                if (!jePar(s.top(), c)) return false;
                s.pop();
            }
        }
    }

    return s.empty();
}

// =================================================
```

---

### 3.4 – Implementácia: Queue — simulácia frontu

Implementuj simuláciu frontu tlačových úloh s vlastnou triedou `Queue`. Trieda `TlacovaUloha`: atribúty `id`, `nazov`, `pocetStran`. Trieda `TlacovaFronta`: operácie `enqueue()`, `dequeue()`, `peek()`, `isEmpty()`. V `Main()` pridaj 5 úloh a postupne ich spracuj — demonštruj FIFO.

```cpp
// ===== TVOJE RIEŠENIE – Queue + tlačový front =====

#include <iostream>
#include <queue>
using namespace std;

class TlacovaUloha {
public:
    int id;
    string nazov;
    int pocetStran;

    TlacovaUloha(int i, string n, int p)
        : id(i), nazov(n), pocetStran(p) {}
};

class TlacovaFronta {
private:
    queue<TlacovaUloha> q;

public:
    void enqueue(TlacovaUloha u) {
        q.push(u);
    }

    void dequeue() {
        if (!q.empty()) q.pop();
    }

    TlacovaUloha peek() {
        return q.front();
    }

    bool isEmpty() {
        return q.empty();
    }
};

int main() {
    TlacovaFronta f;

    f.enqueue({1, "A", 10});
    f.enqueue({2, "B", 5});
    f.enqueue({3, "C", 20});
    f.enqueue({4, "D", 15});
    f.enqueue({5, "E", 8});

    while (!f.isEmpty()) {
        auto u = f.peek();
        cout << "Tlacim: " << u.nazov << endl;
        f.dequeue();
    }
}

// ==================================================
```

---

### 3.5 – Analytická otázka

Pole umožňuje prístup v O(1), spájaný zoznam len v O(n). Napriek tomu existujú scenáre kde je LL výhodnejší. Uveď **dva konkrétne scenáre** s odôvodnením.

> **Odpoveď:**
>
> Scenár 1: Časté vkladanie/mazanie uprostred zoznamu (napr. playlist)
>
> Scenár 2: Neznáma veľkosť dát a dynamické rozširovanie (napr. stream udalostí)

---

> **Mohlo by sa hodiť**
>
> *Vizualizácia:*
> ```
> Singly LL:   head -> [10|•] -> [20|•] -> [30|/] ← tail
> DLL:         head -> [/|10|•] ⇄ [•|20|•] ⇄ [•|30|/] ← tail
> Circular LL: head -> [10|•] -> [20|•] -> [30|•] ──┐
>                └──────────────────────────────────┘
> ```
>
> *Three-pointer reverse:*
> ```cpp
> Node *prev = nullptr, *curr = head, *next = nullptr;
> while (curr != nullptr) {
>     next = curr->next;
>     curr->next = prev;
>     prev = curr;
>     curr = next;
> }
> head = prev;
> ```
>
> *Rastová tabuľka (n = 1000):*
> ```
> O(1) -> 1 op. | O(log n) -> 10 | O(n) -> 1 000 | O(n²) -> 1 000 000
> ```

---

## OKRUH 4 – Algoritmizácia: pokročilé dátové štruktúry a triediace algoritmy
*(Repozitár: `SPSITKNM` -> `zadania_na_domacu_pracu.md`, `opravne_ulohy.md`, YouTube playlist)*

---

### 4.1 – Binary Search Tree (BST)

**a)** Vysvetli invariant BST — aká podmienka musí platiť pre každý uzol?

> **Odpoveď:**
>
> Každý uzol BST platí:

> všetky hodnoty v ľavom podstrome sú menšie
> všetky hodnoty v pravom podstrome sú väčšie

**b)** Implementuj triedu `BST` s metódami `insert(int val)`, `contains(int val)` -> bool, `inorderTraversal()` (vzostupný výpis, rekurzia).

```cpp
// ===== TVOJE RIEŠENIE – BST =====

#include <iostream>
using namespace std;

class Node {
public:
    int val;
    Node* left;
    Node* right;

    Node(int v) : val(v), left(nullptr), right(nullptr) {}
};

class BST {
private:
    Node* root;

    Node* insertRec(Node* node, int val) {
        if (!node) return new Node(val);

        if (val < node->val)
            node->left = insertRec(node->left, val);
        else if (val > node->val)
            node->right = insertRec(node->right, val);

        return node;
    }

    bool containsRec(Node* node, int val) {
        if (!node) return false;
        if (node->val == val) return true;

        if (val < node->val)
            return containsRec(node->left, val);
        return containsRec(node->right, val);
    }

    void inorderRec(Node* node) {
        if (!node) return;

        inorderRec(node->left);
        cout << node->val << " ";
        inorderRec(node->right);
    }

public:
    BST() : root(nullptr) {}

    void insert(int val) {
        root = insertRec(root, val);
    }

    bool contains(int val) {
        return containsRec(root, val);
    }

    void inorderTraversal() {
        inorderRec(root);
        cout << endl;
    }
};

// ================================
```

**c)** Vlož do BST čísla `50, 30, 70, 20, 40, 60, 80`. Nakresli výsledný strom a popiš postup `inorderTraversal()`.

```
===== DIAGRAM – BST strom =====

        50
       /  \
     30    70
    / \    / \
  20  40  60  80

================================
```

> ** Odpoveď – postup inorderTraversal:**
>
> 20 -> 30 -> 40 -> 50 -> 60 -> 70 -> 80

**d)** Čo je **degenerovaný BST**, kedy k nemu dôjde a ako sa rieši (uveď pojem)?

> **Odpoveď:**
>
> vzniká keď vkladáš zoradené dáta
> strom sa zmení na linky (ako linked list)
> zložitosť sa zhorší z O(log n) na O(n)
> Riešeím sú vyváźené stromy (AVL, Red-Black Tree)

---

### 4.2 – Hash Tabuľka

**a)** Vysvetli pojmy **hash funkcia**, **bucket**, **kolízia** a riešenie kolízií metódou **separate chaining**.

> **Odpoveď:**
>
> hash funkcia -> prevádza kľúč na index
> bucket -> miesto v poli kde sa ukladajú prvky
> kolízia -> 2 rôzne kľúče majú rovnaký index
> separate chaining -> kolízie riešime zoznamom v jednom buckete

**b)** Implementuj jednoduchú hash tabuľku s metódami `set(string key, int value)`, `get(string key)` -> int, `keys()`.

```cpp
// ===== TVOJE RIEŠENIE – HashTable =====

#include <iostream>
#include <vector>
using namespace std;

class HashTable {
private:
    static const int SIZE = 7;
    vector<vector<pair<string,int>>> data;

    int hash(string key) {
        int idx = 0;
        for (char c : key) {
            idx = (idx + c * 23) % SIZE;
        }
        return idx;
    }

public:
    HashTable() : data(SIZE) {}

    void set(string key, int value) {
        int idx = hash(key);

        for (auto& p : data[idx]) {
            if (p.first == key) {
                p.second = value;
                return;
            }
        }

        data[idx].push_back({key, value});
    }

    int get(string key) {
        int idx = hash(key);

        for (auto& p : data[idx]) {
            if (p.first == key)
                return p.second;
        }
        return 0;
    }

    vector<string> keys() {
        vector<string> res;

        for (auto& bucket : data) {
            for (auto& p : bucket) {
                res.push_back(p.first);
            }
        }
        return res;
    }
};

// ========================================
```

**c)** Implementuj `bool maSpolognyPrvok(int[] a, int[] b)` v čase **O(n)** (nie O(n²)) pomocou hash tabuľky alebo `unordered_set`.

```cpp
// ===== TVOJE RIEŠENIE – maSpolognyPrvok =====

#include <unordered_set>
#include <vector>
using namespace std;

bool maSpolocnyPrvok(vector<int> a, vector<int> b) {
    unordered_set<int> s;

    for (int x : a)
        s.insert(x);

    for (int y : b)
        if (s.find(y) != s.end())
            return true;

    return false;
}

// ============================================
```

**d)** Prečo je priemerná zložitosť `get()` O(1), ale v najhoršom prípade O(n)? Kedy nastáva najhorší prípad?

> **Odpoveď:**
>
> priemer: hash rozkladá rovnomerne -> O(1)
> najhorší prípad: všetko v jednom buckete -> O(n)
> nastáva pri zlej hash funkcii alebo pri veľa kolíziách

---

### 4.3 – Graf a BFS

**a)** Vysvetli rozdiel medzi **orientovaným** a **neorientovaným** grafom. Čo je **adjacency list** a prečo sa preferuje pred **adjacency matrix** pri riedkych grafoch?

> **Odpoveď:**
>
> orientovaný graf -> A -> B (jednosmerne)
> neorientovaný graf -> A ↔ B
> adjacency list -> mapovanie vrcholov -> zoznam susedov
> efektívny pre riedke grafy.
> Matrix ->  O(n²) pamäť -> vhodná pre husté grafy

**b)** Implementuj triedu `Graf` (neorientovaný, adjacency list: `unordered_map<string, vector<string>>`) s metódami `addVertex()`, `addEdge()`, `removeEdge()`, `removeVertex()`.

```cpp
// ===== TVOJE RIEŠENIE – Graf =====

#include <iostream>
#include <unordered_map>
#include <vector>
#include <algorithm>
#include <queue>
#include <unordered_set>
using namespace std;

class Graph {
private:
    unordered_map<string, vector<string>> adj;

public:
    bool addVertex(string v) {
        if (adj.count(v)) return false;
        adj[v] = {};
        return true;
    }

    bool addEdge(string a, string b) {
        if (!adj.count(a) || !adj.count(b)) return false;

        adj[a].push_back(b);
        adj[b].push_back(a);
        return true;
    }

    bool removeEdge(string a, string b) {
        if (!adj.count(a) || !adj.count(b)) return false;

        auto& va = adj[a];
        va.erase(remove(va.begin(), va.end(), b), va.end());

        auto& vb = adj[b];
        vb.erase(remove(vb.begin(), vb.end(), a), vb.end());

        return true;
    }

    bool removeVertex(string v) {
        if (!adj.count(v)) return false;

        for (auto& [node, list] : adj) {
            list.erase(remove(list.begin(), list.end(), v), list.end());
        }

        adj.erase(v);
        return true;
    }
};

// ==================================
```

**c)** Implementuj `bfsTraversal(string start)` — BFS prehľadávanie s využitím Queue.

```cpp
// ===== TVOJE RIEŠENIE – BFS =====

void bfs(string start, unordered_map<string, vector<string>>& adj) {
    queue<string> q;
    unordered_set<string> visited;

    q.push(start);
    visited.insert(start);

    while (!q.empty()) {
        string node = q.front();
        q.pop();

        cout << node << " ";

        for (string n : adj[node]) {
            if (!visited.count(n)) {
                visited.insert(n);
                q.push(n);
            }
        }
    }
}

// =================================
```

**d)** Prečo BFS využíva Queue a nie Stack? Čo by sme dostali so Stackom?

> **Odpoveď:**
>
> BFS -> Queue -> najkratšia cesta
> DFS -> Stack/rekurzia -> hlboké prehľadávanie
> Stack by spôsobil hlboké ponáranie namiesto vrstiev.

---

### 4.4 – Triediace algoritmy

Doplň tabuľku:

| Algoritmus | Princíp         | Best       | Avg        | Worst      | Space    |
| ---------- | --------------- | ---------- | ---------- | ---------- | -------- |
| Bubble     | výmena susedov  | O(n)       | O(n²)      | O(n²)      | O(1)     |
| Quick      | pivot delenie   | O(n log n) | O(n log n) | O(n²)      | O(log n) |
| Merge      | delenie + merge | O(n log n) | O(n log n) | O(n log n) | O(n)     |


**Implementačná úloha:** Implementuj **Merge Sort** pre pole celých čísel. Nakresli diagram postupu delenia a spájania pre vstup `{38, 27, 43, 3, 9, 82, 10}`.

```cpp
// ===== TVOJE RIEŠENIE – Merge Sort =====

#include <iostream>
#include <vector>
using namespace std;

void merge(vector<int>& a, int l, int m, int r) {
    vector<int> tmp;

    int i = l, j = m + 1;

    while (i <= m && j <= r) {
        if (a[i] <= a[j]) tmp.push_back(a[i++]);
        else tmp.push_back(a[j++]);
    }

    while (i <= m) tmp.push_back(a[i++]);
    while (j <= r) tmp.push_back(a[j++]);

    for (int k = 0; k < tmp.size(); k++)
        a[l + k] = tmp[k];
}

void mergeSort(vector<int>& a, int l, int r) {
    if (l >= r) return;

    int m = (l + r) / 2;

    mergeSort(a, l, m);
    mergeSort(a, m + 1, r);
    merge(a, l, m, r);
}

// ========================================
```

```
===== DIAGRAM – Merge Sort delenie/spájanie =====



=================================================
```

**Analytická otázka:** Prečo je Merge Sort preferovaný pred Quick Sort pre triedenie **spájaných zoznamov**?

> **Odpoveď:**
>
> nepotrebuje random access
> nevyžaduje O(n) indexovanie
> stabilný

---

### 4.5 – Makefile

**a)** Vysvetli štruktúru Makefile pravidla: čo je **target**, **dependency**, **command**? Prečo musí command začínať TABulátorom?

> **Odpoveď:**
>
> Target = cieľ, ktorý sa má vytvoriť
> Dependency = súbory, od ktorých target závisí
> Command = príkaz, ktorý target vytvorí (kompilácia...)
>
> Tab je povinný lebo MAKE ho používa na odlíšenie príkazu od definície pravidla.


**b)** Napíš `Makefile` pre projekt s `main.cpp`, `LinkedList.cpp`, `LinkedList.h` — kompilácia po `.o`, linkovanie do `app`, target `clean`, premenné `CC` a `CFLAGS`.

```makefile
# ===== TVOJE RIEŠENIE – Makefile =====

CC=g++
CFLAGS=-Wall -std=c++17

app: main.o LinkedList.o
	$(CC) $(CFLAGS) -o $@ $^

main.o: main.cpp
	$(CC) $(CFLAGS) -c $<

LinkedList.o: LinkedList.cpp
	$(CC) $(CFLAGS) -c $<

clean:
	rm -f *.o app

# ========================================
```

**c)** Čo robí automatická premenná `$@` a `$^`?

> **Odpoveď:**
>
> $@ → názov targetu (napr. app)
> $^ → všetky dependency (main.o LinkedList.o)

---

> **Mohlo by sa hodiť**
>
> *BST vizuálne:*
> ```
>         50
>        /  \
>       30   70
>      / \  / \
>     20 40 60 80
> Inorder: 20->30->40->50->60->70->80
> ```
>
> *BFS — Queue postup:*
> ```
> Queue=[A] -> spracuj A, pridaj B,C -> Queue=[B,C] -> spracuj B...
> ```
>
> *Merge Sort:*
> ```
> [38,27,43,3] -> [38,27]+[43,3] -> [27,38]+[3,43] -> [3,27,38,43]
> ```
>
> *Makefile kostra:*
> ```makefile
> CC=g++
> CFLAGS=-Wall -std=c++17
> app: main.o LinkedList.o
> 	$(CC) $(CFLAGS) -o $@ $^
> %.o: %.cpp
> 	$(CC) $(CFLAGS) -c $<
> clean:
> 	rm -f *.o app
> ```

---

## OKRUH 5 – Git, GitHub, GitLab a CI/CD
*(Repozitáre: `SPSITKNM` -> `GitHub_vs_GitLab.md`, `SXG` -> `git_github_gitlab.md`)*

---

### 5.1 – Feature branch workflow: presné príkazy

Pre každý krok nasledujúceho scenára napíš presný git príkaz (alebo sériu príkazov):

```bash
# Krok 1 – inicializuj lokálny repozitár a pripoj k https://gitlab.com/skola/projekt.git
git init
git remote add origin https://gitlab.com/skola/projekt.git

# Krok 2 – vytvor vetvu feature/user-auth a prepni sa na ňu
git checkout -b feature/user-auth

# Krok 3 – pridaj všetky zmeny do staging area, commit "feat: add JWT authentication"
git add .
git commit -m "feat: add JWT authentication"

# Krok 4 – odošli vetvu na vzdialený server (prvý push)
git push -u origin feature/user-auth

# Krok 5 – integruj zmeny z main do feature vetvy BEZ merge commitu
git checkout feature/user-auth
git fetch origin
git rebase origin/main

# Krok 6 – nastane konflikt v auth.cpp; popiš postup riešenia krok po kroku:
# (a) git označí konfliktné miesta
# (b) manuálne sa upraví kód/vyberie sa správna verzia
# (c) git add auth.cpp + git rebase --continue


# Krok 7 – zmaž lokálnu aj vzdialenú vetvu feature/user-auth
git branch -d feature/user-auth
git push origin --delete feature/user-auth

```

---

### 5.2 – Návrh CI/CD pipeline

Napíš funkčný `.gitlab-ci.yml` pre C++ projekt: fázy `build` (make), `test` (./run_tests.sh), `deploy` (len na `main`); image `gcc:latest`; artefakty z build do test.

```yaml
# ===== TVOJE RIEŠENIE – .gitlab-ci.yml =====

stages: [build, test, deploy]
build:
    stage: build
    image: gcc:latest
    script: [make]
    artifacts:
        paths: [app]

test:
    stage: test
    image: gcc:latest
    dependencies: [build]
    script: [./run_tests.sh]

deploy:
    stage: deploy
    image: alpine:latest
    script: [echo "Deploying..]
    rules:
        - if: '$CI_COMMIT_BRANCH == "main"'
        

# ============================================
```

---

### 5.3 – Identifikácia anti-patterns

V nasledujúcom git workflow sú **3 závažné chyby**. Identifikuj každú, vysvetli prečo je problematická a ako ju opraviť:

```bash
git checkout main
git add .
git commit -m "fix"
git push origin main
# Kolega dostane konflikt:
git reset --hard origin/main
git push --force origin main
```

> **Odpoveď:**
>
> Chyba 1: commit do mainu. Priamy commit do mainu narúša stabilitu. Ideálne použiť feature branch + merge
>
> Chyba 2: git add . Pridá aj nechcené súbory ako napr build alebo .vsc. Explicitne dať git add <file> + .gitignore je o hodne lepšie.
>
> Chyba 3: push --force prepíše históriu čím sa môžu stratiť zmeny z iných commitov. Ideálne používať git revert alebo koordinovaný rebase.

---

### 5.4 – Analytické otázky

**a)** `git merge` vs `git rebase` — vysvetli rozdiel vo výslednej histórii. Uveď konkrétnu situáciu pre každý príkaz, kde je optimálny.

> **Odpoveď:**
>
> merge zachováva históriu vetiev, vytvorí merge commit. Rebase prepíše históriu - lineárna história.
> Merge sa používa napr. pri tímovej práci.
> Rebase napr. pri čistej histórií feature branche.

**b)** Čo je **CI/CD** a aký **business benefit** prináša oproti manuálnemu nasadzovaniu?

> **Odpoveď:**
>
> Continuous integration -> automatické build + test pri každom pushi
> Continuous deployment -> automatické nasadenie aplikácie
> Benefity sú rýchle odhaľovanie chýb, menej manuálnej práce a konzistentnejšie nasadenia.

**c)** V akej situácii je `git fetch` + manuálny `git merge` bezpečnejšia voľba ako `git pull`?

> **Odpoveď:**
>
> fetch -> stiahne zmeny, nič lokálne nezmení.
> pull -> fetch + merge automaticky.
> bezpečnejší je fetch + manuálny merge v prípade potreby kjontrolovať zmeny pred mergom.

---

> **Mohlo by sa hodiť**
>
> *Git flow schéma:*
> ```
> main    ──●──────────────────────────●── (merge commit)
>            \                        /
> feature     ●──●──●──●──●──●──●──●
> ```
>
> *`.gitlab-ci.yml` kostra:*
> ```yaml
> stages: [build, test, deploy]
> build-job:
>   stage: build
>   image: gcc:latest
>   script: [make]
>   artifacts:
>     paths: [app]
> deploy-job:
>   stage: deploy
>   rules:
>     - if: '$CI_COMMIT_BRANCH == "main"'
> ```

---

## OKRUH 6 – Operačné systémy a Linux
*(Repozitár: `SXG` -> `Uvod_do_operacnych_systemov.md`, `Linux Commands Cheat Sheet.md`, `fedora_commands.md`)*

---

### 6.1 – Implementácia: fork() a pipe() v jazyku C

Napíš kompletný program v **jazyku C**: vytvor pipe, zavolaj `fork()`; rodič zapíše `"Správa od rodiča PID=<PID>"` a zatvorí write-end; potomok prečíta, vypíše a zatvorí read-end; rodič počká cez `wait()` a vypíše návratový kód. Ošetri zlyhanie `fork()` a zbytočne otvorené fd.

```c
// ===== TVOJE RIEŠENIE – fork() + pipe() =====

#include <stdio.h>
#include <unistd.h>
#include <string.h>
#include <sys/wait.h>

int main() {
    int fd[2];

    if (pipe(fd) == -1) {
        perror("pipe failed");
        return 1;
    }

    pid_t pid = fork();

    if (pid < 0) {
        perror("fork failed");
        return 1;
    }

    if (pid == 0) {
        // CHILD
        close(fd[1]);

        char buffer[100];
        read(fd[0], buffer, sizeof(buffer));

        printf("Potomok dostal: %s\n", buffer);

        close(fd[0]);
    }
    else {
        close(fd[0]);

        char msg[100];
        sprintf(msg, "Sprava od rodica PID=%d", getpid());

        write(fd[1], msg, strlen(msg) + 1);

        close(fd[1]);

        wait(NULL);

        printf("Rodic dokoncil.\n");
    }

    return 0;
}

// =============================================
```

> ** Odpoveď – zombie proces:**
>
> Čo je zombie proces, ako vzniká a akú rolu hrá `wait()`?
> vzniká keď proces skončí ale rodič si neprečíta jeho exit status. Tým si OS stále drží info o procese.
> wait() odstráni zombie proces, preberá exit status dieťaťa.
---

### 6.2 – Stavový diagram procesu

Nakresli stavový diagram so stavmi `NEW -> READY -> RUNNING -> WAITING -> TERMINATED`. Pre každý prechod uveď konkrétnu udalosť.

```
===== DIAGRAM – stavový diagram procesu =====

new -> ready: proces vytvorený
ready -> running: scheduler pridelí cpu capacity
running -> waiting: I/O operácia
waiting -> ready: I/O hotové
running -> terminated: proces skončil

=============================================
```

> ** Odpoveď – PCB a context switch:**
>
> Čo obsahuje PCB (min. 5 položiek) a prečo ho OS potrebuje pri context switch?
> PID, Stav procesu, register CPU, program counter, priority, pamäťové informácie, otvorené súbory. 
> OS ho používa na context switch

---

### 6.3 – Linux príkazy: scenáre

Doplň príkaz pre každý scenár:

| Scenár | Príkaz |
|---|---|
| Zobraz bežiace procesy: PID, USER, CPU%, MEM%, CMD | ps aux |
| Nájdi všetky riadky s `ERROR` v `system.log` a ulož ich do `chyby.txt` | grep "ERROR" system.log > chyby.txt |
| Sleduj koniec `system.log` v reálnom čase | tail -f system.log |
| Rekurzívne nájdi všetky súbory `.conf` v `/etc` | find /etc -name "*.conf"|
| Nastav práva `deploy.sh` na `rwxr-xr--` (octal) | chmod 755 deploy.sh|
| Zobraz aktívne sieťové rozhrania a IP adresy | ip a |
| Ukonči proces s názvom `nginx` bez znalosti PID | pkill nginx |
| Zoraď riadky `data.csv` podľa druhého stĺpca (oddelovač `,`) | sort -k2 data.csv |
| Skopíruj adresár `projekt/` na `192.168.1.10:/home/admin/` | scp -r projekt/ admin@192.168.1.10:/home/admin/|
| Zobraz veľkosť adresárov v `/var/log` od najväčšieho | du -h --max-depth=1 /var/log |

---

### 6.4 – Analytické otázky

**a)** Porovnaj **pipe** a **zdieľanú pamäť (shared memory)** ako IPC mechanizmy — výhody, nevýhody, typické use-cases.

> **Odpoveď:**
>
> pipe je jednoduché, jeddnosmerná komunikácia, pomalšia. shared memory je najrýchlejší ipc mechanizmus, zdieľa ram, potrebuje synchronizáciu (mutex)
> pipe -> jednoduché procesy
> shared memory -> vysoký výkon (DB, streaming)

**b)** Čo sú file descriptory 0, 1, 2? Čo sa stane ak program uzavrie `stdout` (`close(1)`) a otvorí nový súbor?

> **Odpoveď:**
>
> 0 = stdin
> 1 = stdout
> 2 = stderr
> ak sa zavrie stdout (1) tak ďalší otvorený súbor môže dostať FD = 1, výstup programu sa presmeruje do súboru.

**c)** Prečo `fork()` kopíruje adresný priestor rodiča a aký mechanizmus OS používa na optimalizáciu tejto operácie?

> **Odpoveď:**
>
> OS vytvorí nový proces ako kópiu rodiča
> používa Copy On Write (COW)
> optimalizácia: pamäť sa nekopíruje fyzicky ihneď ale až pri zmene
> výrazne šetrí výkon a RAM

---

> **Mohlo by sa hodiť**
>
> *Kostra fork() + pipe():*
> ```c
> int pipefd[2];   // [0]=read, [1]=write
> pipe(pipefd);
> pid_t pid = fork();
> if (pid == 0) { close(pipefd[1]); /* čítaj */ }
> else          { close(pipefd[0]); /* píš */ wait(NULL); }
> ```
>
> *File descriptory:* `0=stdin` `1=stdout` `2=stderr`
>
> *Octal práva:* `rwxr-xr-- = 754` (r=4, w=2, x=1)

---

## OKRUH 7 – Virtualizácia: VirtualBox, KVM a Docker
*(Repozitár: `SXG` -> `VirtualBox Guide.md`, `kvm.md`, `docker.md`)*

---

### 7.1 – Dockerfile pre produkčnú aplikáciu

Napíš `Dockerfile` pre Python Flask API: base image `python:3.11-slim`, workdir `/app`, skopíruj `requirements.txt` a inštaluj závislosti **pred** kódom, skopíruj kód, nastav `FLASK_ENV=production`, exponuj port `5000`, spusti `flask run --host=0.0.0.0`.

```dockerfile
# ===== TVOJE RIEŠENIE – Dockerfile =====

FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

ENV FLASK_ENV=production

EXPOSE 5000

CMD ["flask", "run", "--host=0.0.0.0"]

# ========================================
```

> ** Odpoveď – layer cache:**
>
> Prečo kopírovať `requirements.txt` pred zvyšným kódom?
> docker cache funguje po vrstvách. dependencies sa nemenia často. kód áno.
> takto je rýchlejší rebuild. 

---

### 7.2 – Docker Compose: viacservisná aplikácia

Napíš `docker-compose.yml`: služba `web` (Flask, port 5000->8080), služba `db` (postgres:15, premenné prostredia), spoločná sieť `backend-net`, named volume `pgdata`, `web` čaká na `db`.

```yaml
# ===== TVOJE RIEŠENIE – docker-compose.yml =====

version: "3.9"

services:
  web:
    image: python:3.11-slim
    working_dir: /app
    volumes:
      - .:/app
    command: flask run --host=0.0.0.0 --port=5000
    ports:
      - "8080:5000"
    depends_on:
      - db
    networks:
      - backend-net

  db:
    image: postgres:15
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - backend-net

volumes:
  pgdata:

networks:
  backend-net:

# ================================================
```

---

### 7.3 – VBoxManage automatizácia

Napíš sekvenciu `VBoxManage` príkazov:

```bash
# 1 – vytvor VM TestVM (Linux, Ubuntu_64)
VBoxManage createvm --name TestVM --ostype "Ubuntu_64" --register

# 2 – nastav 2048 MB RAM a 2 CPU
VBoxManage modifyvm --name TestVM --memory 2048 --cpus 2

# 3 – vytvor dynamicky alokovaný VDI disk 20 GB a pripoj ho
VBoxManage createmedium disk --filename TestVM.vdi --size 20000
VBoxManage storagectl TestVM --storagectl "SATA" --add sata --controller IntelAhci
VBoxManage storageattach TestVM --storagectl "SATA" --port 0 --device 0 --type hdd --medium TestVM.vdi

# 4 – nastav sieťový adaptér na bridged
VBoxManage modifyvm TestVM --nic1 bridged

# 5 – spusti VM v headless režime
VBoxManage startvm TestVM --type headless


```

---

### 7.4 – KVM konfigurácia

```bash
# 1 – over podporu HW virtualizácie (VT-x / AMD-V)
lscpu | grep -i virtualization

# 2 – skontroluj načítanie KVM kernel modulov
lsmod | grep kvm

# 3 – over vhodnosť systému pre QEMU/KVM hosting
virt-host-validate

# 4 – nastav optimalizačný profil virtual-host
tuned-adm profile virtual-host
```

---

### 7.5 – Analytické otázky

**a)** Porovnaj **kontajner (Docker)** a **virtuálny stroj (VM)** z hľadiska: izolácie, výkonnostného overheadu, vhodného use-case.

> **Odpoveď:**
>
> docker zdieľa OS kernel, má ľahký rýchly štart, nižší overhead.
> VM má vlastný OS, silnú izoláciu, vyšší výkonový overhead.
> docker sa používa pri microservices, deploymente
> VM pre rôzne OS ako bezpečné izolov

**b)** Vysvetli Docker **layer caching** — ako Docker rozhoduje, ktoré vrstvy rebuildiť? Prečo `COPY . .` na začiatku je anti-pattern?

> **Odpoveď:**
>
> docker build je vrstvený, každá inštrukcia = jedna kache vrstva
> cache funguje ak sa vrstva nezmení
> preto COPY requirements.txt -> menej zmien -> cache
> COPY . . -> mení sa často -> invaliduje cache

**c)** Prečo sa KVM preferuje pred VirtualBoxom na produkčných serveroch? Uveď aspoň 2 technické dôvody.

> **Odpoveď:**
>
> je súčasť Linux kernelu
> vyšší výkon než VirtualBox
> lepšia integrácia so servermi
> podporuje škálovanie a cloud infrastruktúru

**d)** Aké sú **4 sieťové režimy VirtualBoxu**? Pre každý uveď typický scenár použitia.

> **Odpoveď:**
>
> NAT: VM má internet cez host. Nie je priamo viditeľná v sieti
>
> NAT Network: viac VM medzi sebou komunikuje
>
> Bridged: VM je ako samostatný počítač v LANke
>
> Host-only: komunikácia len host <-> VM, bez internetu

---

> **Mohlo by sa hodiť**
>
> *Docker architektúra:*
> ```
> Docker CLI ──► Docker Daemon
>                  ├── Images (read-only vrstvy)
>                  ├── Containers (bežiace inštancie)
>                  └── Volumes (perzistentné úložisko)
> ```
>
> *Layer cache — logika:*
> ```
> COPY requirements.txt .  ← cache miss len pri zmene requirements.txt
> RUN pip install ...
> COPY . .                 ← cache miss pri každej zmene kódu
> ```
>
> *KVM príkazy:*
> ```bash
> lscpu | grep -i virtualization
> lsmod | grep kvm
> virt-host-validate qemu
> tuned-adm profile virtual-host
> ```

---

## OKRUH 8 – Monitoring a OpenTelemetry
*(Repozitár: `SXG` -> `otel.md`)*

---

### 8.1 – Návrh observability stratégie

Máš trojvrstvovú aplikáciu: `frontend (React)` -> `api (Python REST)` -> `databaza (PostgreSQL)`. Navrhni komplexnú observability stratégiu — pre každú vrstvu uveď čo sledovať cez Traces, aké Metrics (min. 3 pre `api`) a aké Logs (s úrovňou INFO/WARN/ERROR). Každé rozhodnutie zdôvodni.

> **Odpoveď:**
>
> **Frontend:**
> - Traces: načítanie stránky
> - Logs: info -> user actions, warn -> pomalé renderovanie komponentu, error -> zlyhanie API volania/JS chyby
>
> **API:**
> - Traces: request -> controller -> service -> db
> - Metrics (min. 3): reqest latency, reuqest per second, error rate
> - Logs: info -> request priatý, warn -> pomalý endpoint, error -> výnimku, db fail, timeout...
>
> **Databáza:**
> - Traces: execution query -> result time
> - Metrics: query latency, počet active connections, cache hit ratio
> - Logs: error -> deadlock, query fail, warn -> pomalé querries, info -> connection open, closed.

---

### 8.2 – Analýza trace diagramu

```
[HTTP Request] ─────────────────────────────────── 850ms ─┐
  ├─[span: api.authenticate]          12ms                 │
  ├─[span: api.getUserData]          780ms  ◄── !          │
  │    └─[span: db.query_user]       775ms  ◄── !          │
  └─[span: api.renderResponse]        55ms                 │
                                                           ┘
```

**a)** Kde nastáva bottleneck? Zdôvodni číslami.

> **Odpoveď:**
>
> db.query_user (775ms)
> Najvačšia časť celkového času requestu (850ms), teda hlavný bottleneck

**b)** Uveď **aspoň 3 hypotézy**, prečo `db.query_user` trvá 775ms.

> **Odpoveď:**
>
> 1. chýba index na DB stĺpci -> full table scan
>
> 2. veľký objem dát v tabuľke -> pomalé vyhľadávanie
>
> 3. blokovanie (lock) inou transakciou

**c)** Aké metriky by si monitoroval na DB vrstve na potvrdenie/vyvrátenie týchto hypotéz?

> **Odpoveď:**
>
> query execution time (p95/p99), lock wait time, DB CPU usage, buffer cache hit ratio

---

### 8.3 – Analytické otázky

**a)** Kedy použiješ **auto-instrumentáciu** a kedy **manuálnu**? Porovnaj development effort vs. granularitu dát.

> **Odpoveď:**
>
> Auto-instrumentácia:
> rýchle zapnutie
> menej kontroly
> vhodné pre štandardné frameworky
> Manuálna:
> presné spanovanie
> vlastné metriky
> vyššia granularita
> použitie:
> auto -> rýchly setup
> manuálna -> kritické systémy

**b)** Prečo samotné Logs nestačia na diagnostiku výkonnostných problémov v distribuovanom systéme? Čo Traces pridávajú?

> **Odpoveď:**
>
> logs sú nespojitý tok informácií
> nemajú koreláciu medzi službami
> traces pridávajú:
> end-to-end prepojenie requestu
> časovanie jednotlivých krokov
> dependency mapu systému

**c)** Vysvetli mechanizmus **context propagation** — ako trace prepája spany naprieč viacerými službami?

> **Odpoveď:**
>
> mechanizmus, ktorý prenáša:
> trace_id
> span_id
> cez HTTP headers (napr. traceparent)
> umožňuje:
> prepojiť request medzi microservices
> vidieť celý lifecycle requestu

---

> **Mohlo by sa hodiť**
>
> *Tri piliere — kedy ktorý:*
> ```
> Traces  -> Kde je bottleneck? Prečo je požiadavka pomalá?
> Metrics -> Aký je trend? Rastie počet chýb?
> Logs    -> Čo presne sa stalo? Aká bola chybová správa?
> ```
>
> *Schéma context propagation:*
> ```
> request -> [api span] ──traceparent header──► [db span]
> ```
>
> *Nástroje:* Prometheus, Grafana, Jaeger, Zipkin, Datadog, OTel Collector

---

## OKRUH 9 – AI-asistovaný vývoj (Claude Code)
*(Repozitár: `SPSITKNM` -> `zadania_na_hodine.md`)*

---

### 9.1 – Základné koncepty

**a)** Vysvetli rozdiel medzi **CLI** a **GUI** rozhraním AI asistenta. Uveď aspoň 2 výhody CLI prístupu pri práci s kódom.

> **Odpoveď:**
>
> CLI je textové rozhranie (príkazy), GUI je grafické rozhranie (okná, tlačidlá).
> CLI je rýchlejšie, skriptovateľné a vhodné pre automatizáciu a prácu s Gitom/kódom.

**b)** Čo je **context window**? Čo je **compaction** a aká je jeho nevýhoda?

> **Odpoveď:**
>
> Context window je maximálne množstvo textu, ktoré AI vidí naraz; compaction je skrátenie histórie na sumarizáciu, ale môže stratiť detaily.

**c)** Prečo sa lokálne nastavenia (`settings.local.json`) nezahŕňajú do git repozitára?

> **Odpoveď:**
>
> Obsahuje lokálne a citlivé nastavenia (cesty, tokeny), ktoré by neboli prenositeľné a mohli by ohroziť bezpečnosť.

---

### 9.2 – Permissions a bezpečnosť

**a)** Aké akcie v Claude Code stále vyžadujú manuálne potvrdenie? Uveď aspoň 2 príklady.

> **Odpoveď:**
>
> mazanie súborov
> spúšťanie shell príkazov
> push do repozitára

**b)** Čo je **sandbox** v kontexte Claude Code? S čím ho možno prirovnať?

> **Odpoveď:**
>
> Izolované prostredie, kde AI vykonáva príkazy bez prístupu k host systému (podobné virtuálnemu „pieskovisku“).

**c)** Čo môže AI urobiť v **dangerous** režime a prečo je to rizikové?

> **Odpoveď:**
>
> AI môže vykonávať systémové zmeny bez potvrdenia → riziko straty dát alebo poškodenia systému.

---

### 9.3 – Plan Mode a Context Engineering

**a)** Na aké typy úloh je vhodné použiť **Plan Mode**? Uveď aspoň 3 scenáre.

> **Odpoveď:**
>
> 1. refaktor väčšieho projektu
>
> 2. implementácia novej architektúry
>
> 3. viac-súborové zmeny

**b)** Čo je `CLAUDE.md` a prečo je výhodné zahrnúť referenciu na `SPEC.md` namiesto kopírovania obsahu?

> **Odpoveď:**
>
> CLAUDE.md definuje pravidlá projektu, SPEC.md obsahuje špecifikáciu; referovanie je lepšie než kopírovanie kvôli konzistencii a menšej redundancii.

**c)** Vysvetli 2 princípy **Context Engineering**: čo znamená „poskytni relevantnú informáciu" a prečo je stručnosť dôležitá?

> **Odpoveď:**
>
> „relevantná informácia“ znamená dávať AI len dôležité dáta; stručnosť znižuje šum a zlepšuje presnosť odpovedí.

---

### 9.4 – Pokročilé funkcie

**a)** Čo sú **MCP servery** a akú funkcionalitu umožňujú AI asistentovi?

> **Odpoveď:**
>
> Rozširujú AI o externé nástroje (API, databázy, systémy) → AI vie pracovať s reálnymi dátami.

**b)** Čo sú **Hooks**? Uveď príklad udalosti, ktorá hook spúšťa, a príklad akcie, ktorú vykoná.

> **Odpoveď:**
>
> Automatické skripty spustené pri udalostiach (napr. pred commitom spusti testy).

**c)** Vysvetli **Feedback Loop**. Prečo je dôležité používať nástroje ako Playwright na verifikáciu? Aká je hlavná nevýhoda?

> **Odpoveď:**
>
> AI generuje riešenie → Playwright ho testuje; nevýhoda je vyššia časová náročnosť.

**d)** Čo je **Multi-Agent systém (Ralph Loop)**? Pre aký typ workloadu je najvhodnejší a čo sa znižuje?

> **Odpoveď:**
>
> Viac AI agentov spolupracuje na úlohe; vhodné pre komplexné paralelné úlohy, znižuje záťaž jedného modelu.

---

### 9.5 – Analytická otázka

**a)** Aké sú **3 najväčšie výhody** integrácie AI asistenta do vývojového procesu?

> **Odpoveď:**
>
> 1. zrýchlenie vývoja  2. automatizácia rutinných úloh  3. lepšie návrhy kódu

**b)** Aké sú **3 najväčšie riziká** — technické, bezpečnostné alebo organizačné?

> **Odpoveď:**
>
> 1. chybné alebo halucinované riešenia  2. bezpečnostné úniky dát  3. závislosť na AI nástrojoch

**c)** Prečo je **Git** obzvlášť dôležitý pri práci s AI asistentom, ktorý môže robiť rozsiahle zmeny?

> **Odpoveď:**
>
> Umožňuje rollback zmien, kontrolu verzií a ochranu pred nekontrolovanými AI úpravami.

---

> **Mohlo by sa hodiť**
>
> *Kľúčové pojmy:*
> ```
> CLAUDE.md  -> projektové inštrukcie (v kontexte každej konverzácie)
> SPEC.md    -> špecifikácia projektu (referovaná z CLAUDE.md)
> Plan Mode  -> AI navrhuje, človek schvaľuje pred vykonaním zmien
> Hooks      -> shell príkazy spúšťané automaticky pri udalostiach
> MCP        -> rozšírenia umožňujúce AI prístup k externým systémom
> ```
>
> *Git + AI:* AI môže zmeniť 10 súborov naraz. `git commit` pred AI akciou = záchranná sieť.

---

## Hodnotiace kritériá

| Okruh | Téma | Praktické | Analytické | Max. bodov |
|---|---|---|---|---|
| 1 | Základy jazyka a dátové typy | 15 | 5 | 20 |
| 2 | OOP | 15 | 5 | 20 |
| 3 | Algoritmizácia – lineárne štruktúry | 20 | 5 | 25 |
| 4 | Algoritmizácia – pokročilé štruktúry | 20 | 5 | 25 |
| 5 | Git / GitLab / CI-CD | 10 | 5 | 15 |
| 6 | OS a Linux | 15 | 5 | 20 |
| 7 | Virtualizácia | 10 | 5 | 15 |
| 8 | OpenTelemetry | 5 | 5 | 10 |
| 9 | AI-asistovaný vývoj | 5 | 5 | 10 |
| **Celkom** | | **115** | **45** | **160** |

*(Bodovanie je orientačné — komisia môže upraviť váhu jednotlivých úloh.)*

**Klasifikačná stupnica:**

| Percentá | Klasifikácia |
|---|---|
| 90 – 100 % | 1 – výborný |
| 75 – 89 % | 2 – chválitebný |
| 55 – 74 % | 3 – dobrý |
| 35 – 54 % | 4 – dostatočný |
| 0 – 34 % | 5 – nedostatočný |

---

*Autor: Tomáš Mucha | Predmet: SGX – SMART technológie | SPSIT KNM*  
*Repozitáre: github.com/SPSITKNM/{SPSITKNM, oop\_opakovanie, SXG}*  
*Videosériál (oba piliere výučby): https://youtube.com/playlist?list=PLJW-oHbyRDeJt24tw-RaHJwxbXUCh3GrQ*
