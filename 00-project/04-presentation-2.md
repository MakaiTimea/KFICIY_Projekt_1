---
project_outline: "[[00-project/01-project-outline]]"
---

# Nyelvtanulási segéd egyéni haladáskövetéssel

Szerző:  Makai Tímea

Neptun:  KFICIY

Témavezető:  Lénárt Anett

Projektazonosító: 2026-LA-05

---

## A specifikáció összefoglalása

- Angol szavak és kifejezések személyre szabott gyakorlása
- Tanulási előzmények és eredmények tárolása
- Egyéni haladás követése
- Gyakorlási sorrend meghatározása adatbázis-oldalon

| Probléma | Célfelhasználók | Hatókör |
|---|---|---|
| következőként gyakorlandó elemek kiválasztása | Tanuló (idegen nelvűngol szavak és kifejezések gyakorlása) | Tananyag, nehézségi szintek, két kiválasztási stratégia |

---

## Kezdeti technikai javaslat

**Tervezett technológiák**

| Réteg | Választott technológia |
|---|---|
| Frontend | HTML + CSS + JavaScript |
| Backend | Python + FastAPI |
| Adatbázis | Microsoft SQL Server |
| Adatbázis-logika | T-SQL |

---

### Kezdeti technikai javaslat: Adatbázis

| | Microsoft SQL Server | Oracle Database |
|---|---|---|
| **Előnyök** | T-SQL, jó Microsoft-integráció, fejlett optimalizálási eszközök | PL/SQL, PACKAGE-ek, fejlett adatbázis-funkciók |
| **Hátrányok** | Egyes speciális funkciók kiadástól függhetnek | Összetettebb lehet a környezet és a PL/SQL |
| **Döntés** | minden projektkövetelményt lefed | Szintén alkalmas, de nincs szükség a speciális többleteire |

---

### Kezdeti technikai javaslat: Backend

| | Python + FastAPI | C# + ASP.NET Core |
|---|---|---|
| **Előnyök** | Egyszerű, gyors fejlesztés, könnyen átlátható | Erős Microsoft-integráció, strukturált fejlesztés |
| **Hátrányok** | ODBC-driver és konfiguráció szükséges lehet | Több kezdeti beállítás, összetettebb lehet |
| **Döntés** | Elegendő a szükséges API-feladatokhoz | Jó alternatíva, de nem szükséges a projekt méretéhez |

---

### Kezdeti technikai javaslat: Frontend

| | HTML + CSS + JavaScript | React / Vue |
|---|---|---|
| **Előnyök** | Egyszerű, kevés függőség | Komplex felületeknél jól bővíthető |
| **Hátrányok** | Nagyobb felületnél nehezebb rendszerezni | Több tanulás és kezdeti beállítás |
| **Döntés** | elegendő a tervezett felülethez | Szükségtelen többlet |

**Alapelv:** az üzleti logika és a prioritásszámítás az adatbázisban valósul meg; a backend a kéréseket kezeli és továbbítja

---

## A 2. félév megvalósítási terve

1. Adatmodell és táblák kialakítása
2. Tárolt eljárások és kiválasztási stratégiák elkészítése
3. Backend és frontend megvalósítása
4. Tesztelés és teljesítményoptimalizálás

**Fő cél:** egy működő rendszer kialakítása

---

## Nyitott kockázatok és következő lépések

| Kockázat | Tervezett megoldás |
|---|---|
| A prioritási módszerek megfelelő működése | Két stratégia tesztelése és összehasonlítása. |
| Teljesítmény nagy adatmennyiségnél | Mérések, végrehajtási tervek és indexelés. |
| Backend–adatbázis kapcsolat | Paraméterezett eljáráshívások és hibakezelés. |

- Technológiai környezet véglegesítése
- Adatbázis struktúra felépítése
- Fejlesztés és tesztelés megkezdése

---

# Köszönöm a figyelmet!