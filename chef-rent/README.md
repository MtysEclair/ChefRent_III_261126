# ChefRent III – Foglalások kezelése

Angular 22 és Bootstrap alkalmazás szakácsok kereséséhez, bérléséhez
és a mentett foglalások kezeléséhez.

## Telepítés és futtatás

A tároló gyökérmappájából futtasd:

```cmd
cd chef-rent
npm ci
npm start 

```

A `cd` belép a projektmappába, az `npm ci` a `package-lock.json`
alapján telepíti a függőségeket, az `npm start` pedig elindítja
a helyi fejlesztői szervert. Nyisd meg a http://localhost:4200 címet.

## Backend

A szakácslista az iskolai Firebase-végpontról érkezik. A foglalásokat
saját Firebase Realtime Database tárolja. A `BookingService` GET
kéréssel lekéri, POST-tal létrehozza, PATCH-csel módosítja, DELETE-tel
pedig törli a foglalásokat. Egy foglalást a Firebase rekordkulcsa azonosít.

Saját tesztadatbázishoz a `src/app/services/booking.service.ts` fájlban
állítsd be az adatbázis címét `/bookings` végződéssel. A foglalási
műveletek kipróbálásához az adatbázisnak engedélyeznie kell a kéréseket.
A bemutatóhoz használj kitalált tesztadatokat.

## Kipróbálás

1. Keress egy szakácsra, majd a **+ Bérel** gombbal ments egy tesztfoglalást.
2. A **Foglalásaim** táblázatban módosítsd a napok számát, és kattints
   a **Napok mentése** gombra. A díj az alapdíj + napidíj × napok képletet követi.
3. Állítsd a státuszt **Megerősítve** értékre, mentsd, majd szűrj erre az állapotra.
   Oldalfrissítés után ellenőrizd a mentett napokat, díjat és státuszt.
4. Állítsd a foglalást **Lemondva** állapotúra. Az **Összes** nézetben
   a sor továbbra is szerepel. A **Törlés** gomb megerősítés után eltávolítja.

   -- THE END --

   KELLEMES ÜNNEPEKET!


   by. MtysEclair