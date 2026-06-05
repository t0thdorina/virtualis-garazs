# 🔧 Virtuális Garázs

Modern, mobil-első **garázs és szerszám nyilvántartó** webalkalmazás autó- és motorszerelőknek. Egyetlen hordozható HTML fájl, telepítés és internet nélkül is működik – az adatok a böngésződben, helyben tárolódnak.

> Egyfájlos alkalmazás: `index.html`. Nincs build lépés, nincs szerver, nincs függőség telepítés.

---

## ✨ Funkciók

### 🏠 Garázs
- Autók és motorok kezelése gyönyörű kártyákon, profilképpel (vagy ikonnal, ha nincs kép)
- Részletes adatok: gyártó, modell, évjárat, rendszám, alvázszám (VIN), gumi méret, olaj típus, km óra állás
- **Karbantartási napló** idővonalas nézettel: dátum, km, elvégzett munka, költség, alkatrész márka
- Automatikus összesített ráfordítás számítás járművenként
- **Teendőlista** járművenként („Mi kell hozzá legközelebb?")

### 🔧 Szerszámosláda
- Szerszámok fotóval és kategóriákkal
- **Saját kategóriák** létrehozása és kezelése (egyedi ikonnal)
- Gyorskereső név alapján (pl. „10-es kulcs")
- **Kölcsönadás nyilvántartás**: kapcsoló + kinek és mikor adtad oda – így sosem veszik el szerszám

### ❤️ Kívánságlista
- Tervezett beszerzések: tétel neve, becsült ár, prioritás (Sürgős / Jó ha van / Álomszerszám)
- Opcionális, kattintható webshop link
- Becsült összérték kiszámítása

### 💾 Adatkezelés
- **Exportálás** egyetlen `.json` fájlba (a képekkel együtt) – tökéletes telefoncseréhez
- **Importálás** korábbi mentésből
- Áttekintő statisztika

---

## 🚀 Használat

1. Töltsd le vagy klónozd a repót.
2. Nyisd meg az `index.html` fájlt bármilyen modern böngészőben (Chrome, Safari, Firefox, Edge).
3. Kész! Az alkalmazás azonnal használható, minta-adatokkal indul.

### 📱 Telepítés telefonra (PWA)
Az alkalmazás telepíthető a kezdőképernyőre, és natív appként fut:

- **iPhone (Safari):** Megosztás ikon → *Add to Home Screen / Főképernyőhöz adás*
- **Android (Chrome):** ⋮ menü → *Add to Home screen / Hozzáadás a kezdőképernyőhöz*

---

## 🛠️ Technológia

| Terület | Megoldás |
|---|---|
| Felület | HTML + [Tailwind CSS](https://tailwindcss.com/) (CDN) |
| Ikonok | [Font Awesome](https://fontawesome.com/) (CDN) |
| Logika | Vanilla JavaScript (keretrendszer nélkül) |
| Adattárolás | **IndexedDB** (helyi, a böngészőben) |
| Képkezelés | HTML Canvas – automatikus átméretezés (max 800px) és JPEG tömörítés |
| Mobil | PWA meta tagek, standalone mód, mobil-első dizájn |

---

## 🔒 Adatvédelem

Minden adat **kizárólag a saját eszközödön**, a böngésző IndexedDB tárolójában marad. Semmi nem kerül fel szerverre, nincs felhő, nincs követés. A biztonsági mentés is helyben, általad letöltött `.json` fájlként készül.

> Mivel a tárolás eszközhöz és böngészőhöz kötött, telefoncsere vagy másik gép előtt érdemes az **Exportálás** funkcióval menteni az adatokat.

---

## 🎨 Dizájn

Sötét, „garázs-esztétikájú" megjelenés: szénszálas háttér, neon-narancs akcentus, nagy, könnyen nyomható gombok (olajos kézzel is), finom animációk. Mobil-első, mert szerelés közben a telefon a kéznél.

---

## 📄 Licenc

[MIT](LICENSE) – szabadon használható és módosítható.
