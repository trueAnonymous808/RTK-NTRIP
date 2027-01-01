# PUSR G771 mint NTRIP kliens RTK korrekcióhoz

[English](README.md) · **Magyar** · [Русский](README.ru.md)

Beállítási jegyzetek ahhoz, hogy egy **PUSR G771 / G771-E** soros–mobilhálózati modemet
NTRIP kliensként használj, amely az RTCM korrekciós adatokat egy soros porton
csatlakozó GNSS vevőhöz továbbítja (CLAAS RTK monitorral és a franciaországi ingyenes
[Centipede RTK](https://centipede.fr/) caster hálózattal kipróbálva).

> ⚠️ A G771-ben **nincs beépített NTRIP kliens mód**. Ez a beállítás úgy kerüli meg ezt,
> hogy a **Transparent (NET) módot** és az **Identity Package** funkciót használva
> egyszer, a TCP kapcsolat felépülésekor elküld egy kézzel összeállított HTTP GET
> kérést.

---

## Tartalom

- [Hogyan működik](#hogyan-működik)
- [Előfeltételek](#előfeltételek)
- [1. A soros port beállításai](#1-a-soros-port-beállításai)
- [2. A Socket A (TCP kliens) beállításai](#2-a-socket-a-tcp-kliens-beállításai)
- [3. Identity Package (NTRIP bejelentkezés)](#3-identity-package-ntrip-bejelentkezés)
- [4. Mentés és újraindítás](#4-mentés-és-újraindítás)
- [A GET kérés hex karakterláncának elkészítése](#a-get-kérés-hex-karakterláncának-elkészítése)
- [Nem kötelező: NEAR mountpoint + rendszeres GGA (Heartbeat Package)](#nem-kötelező-near-mountpoint--rendszeres-gga-heartbeat-package)
- [Hibaelhárítás](#hibaelhárítás)
- [Ismert korlát: gyártói kötöttség](#ismert-korlát-gyártói-kötöttség)

---

## Hogyan működik

Az NTRIP kapcsolat nem más, mint egy egyszerű HTTP GET kérés TCP kapcsolaton keresztül.
A caster egy rövid HTTP fejléccel válaszol, majd nyers bináris RTCM adatokat küld
mindaddig, amíg a kapcsolat nyitva van.

Mivel a G771 magától nem ismeri az NTRIP-et, a trükk ez:

1. Állítsd a modemet **Transparent módba**, és nyiss egy **tartós TCP kapcsolatot** az
   NTRIP caster felé.
2. Az **Identity Package** funkcióval (ez eredetileg eszközregisztrációs szövegekre
   való) küldj el **egyszer**, éppen a kapcsolat felépülésekor egy hex kódolású
   HTTP GET kérést.
3. Mindaz, amit a caster ezután visszaküld (a HTTP válaszfejléc, majd az RTCM
   adatfolyam), változatlanul megy tovább a soros portra, mert a Transparent mód
   nem nyúl az adatokhoz.

---

## Előfeltételek

- PUSR G771 / G771-E, az **RS232/RS485 portján** csatlakoztatva (nem USB-n: az USB a
  mobilmodul diagnosztikai AT portjával beszél, és ezekre a parancsokra
  `+CME ERROR` választ ad).
- Az NTRIP caster címe, portja, a mountpoint és a belépési adatok a korrekciós
  szolgáltatódtól.
- Egy terminálprogram vagy a PUSR beállítóprogramja az AT parancsok küldéséhez.

---

## 1. A soros port beállításai

A G771 UART beállításait igazítsd a GNSS vevő korrekcióbemeneti portjához (baud
sebesség, adat- és stopbitek, paritás). Ez vevőnként eltér, nézd meg a
dokumentációját.

---

## 2. A Socket A (TCP kliens) beállításai

```
AT+SOCKAEN=ON                              # Socket A bekapcsolása
AT+SOCKASL=LONG                            # tartós kapcsolat (nem adatra nyíló)
AT+SOCKA=TCP,<caster_address>,<port>       # pl. TCP,caster.centipede.fr,2101
```

---

## 3. Identity Package (NTRIP bejelentkezés)

```
AT+REGEN=ON                                # Identity Package bekapcsolása
AT+REGTP=USER                              # típus = saját megadású adat
AT+REGDT=<hex-encoded GET request>         # lásd lejjebb
AT+REGSND=LINK                             # egyszer küldi el, csak csatlakozáskor
```

---

## 4. Mentés és újraindítás

```
AT+S
```

---

## A GET kérés hex karakterláncának elkészítése

Az `AT+REGDT` értéke egy teljes, helyesen lezárt HTTP GET kérés hex kódolása legyen.
Minden sornak `\r\n`-nel (`0D 0A` bájtok) kell végződnie, és a kérés **végén kell egy
üres sor** (`\r\n\r\n`), különben a caster `400 Bad Request` hibával elutasítja.

Sablon:

```
GET /MOUNTPOINT HTTP/1.1
Host: <caster_address>:<port>
Ntrip-Version: Ntrip/2.0
User-Agent: NTRIP PUSR-G771
Authorization: Basic <base64(user:pass)>

```

Python kódrészlet az előállításához:

```python
import base64

mountpoint = "KOLR"
host = "caster.centipede.fr"
port = 2101
user = "centipede"
password = "centipede"

auth = base64.b64encode(f"{user}:{password}".encode()).decode()

request = (
    f"GET /{mountpoint} HTTP/1.1\r\n"
    f"Host: {host}:{port}\r\n"
    f"Ntrip-Version: Ntrip/2.0\r\n"
    f"User-Agent: NTRIP PUSR-G771\r\n"
    f"Authorization: Basic {auth}\r\n"
    f"\r\n"
)

print(request.encode().hex().upper())
```

Az eredményül kapott hex karakterláncot illeszd be az `AT+REGDT=` parancsba (vagy a
beállítóprogram „User-defined data” mezőjébe, bejelölt **Hex** mellett).

### Példa (Centipede RTK, `KOLR` mountpoint)

```
Host:     caster.centipede.fr
Port:     2101
Mount:    KOLR
User/Pass: centipede / centipede
```

```
474554202F4B4F4C5220485454502F312E310D0A486F73743A206361737465722E63656E7469706564652E66723A323130310D0A4E747269702D56657273696F6E3A204E747269702F322E300D0A557365722D4167656E743A204E5452495020505553522D473737310D0A417574686F72697A6174696F6E3A204261736963205932567564476C775A57526C4F6D4E6C626E52706347566B5A513D3D0D0A0D0A
```

---

## Nem kötelező: NEAR mountpoint + rendszeres GGA (Heartbeat Package)

A Centipede `NEAR` mountpointja automatikusan a legközelebbi bázisállomást választja,
de ehhez rendszeresen küldött **NMEA GGA mondatot** vár, hogy a caster ismerje a
helyzetedet, és haladás közben bázisállomást tudjon váltani. Az egyszer elküldött
Identity Package erre nem képes; használd helyette a **Heartbeat Package** funkciót,
amely egy rögzített szöveget küld újra időzítve:

```
AT+HEARTEN=ON              # heartbeat bekapcsolása
AT+HEARTTP=USER            # saját megadású adat
AT+HEARTDT=<hex-encoded GGA sentence>
AT+HEARTTM=15              # küldés 15 másodpercenként (igény szerint állítsd)
AT+S
```

⚠️ Nincs igazolva, hogy ezen a firmware-en az Identity Package és a Heartbeat Package
ütközés nélkül futhat-e egyszerre, ezért gondosan próbáld ki. Ha nem úgy viselkedik,
ahogy kell, használj inkább **rögzített mountpointot** (mint fent a `KOLR`), amelyhez
egyáltalán nem kell GGA.

---

## Hibaelhárítás

| Tünet | Valószínű ok |
|---|---|
| `HTTP/1.1 400 Bad Request` a castertől | Hibás GET kérés: hiányzó `Host:`, hiányzó `Ntrip-Version:`, hiányzó záró üres sor vagy rossz sorvég (`0A` a `0D 0A` helyett) a hexben. |
| A modem valami oda nem illőt küld vissza (pl. `AT+Z`), mintha a caster adata lenne | Rossz vagy régi érték van az `AT+REGDT`-ben, vagy egy AT parancs szó szerint elküldésre került, miközben már transparent/adat módban volt. |
| `+CME ERROR:58` minden AT parancsra | Rossz fizikai csatlakozóra kötötted, valószínűleg az USB diagnosztikai portra (az a mobilmodullal beszél) az RS232/RS485 adatport helyett. |
| A `+++` kilépő szekvencia nem működik | **Két külön küldésként** kell elküldeni (`+++`, várj az `a` betűre, majd 3 másodpercen belül küldj te is `a`-t), nem egyetlen összevont `+++a` szövegként. |
| A caster csatlakozik és küldi az adatot, de a vevő nem csinál semmit | Lásd lent: [Ismert korlát](#ismert-korlát-gyártói-kötöttség). |

---

## Ismert korlát: gyártói kötöttség

Egyes terminálok (pl. bizonyos CLAAS RTK monitorok) csak akkor mutatják meg az RTK
korrekció menüjüket, ha az **eredeti gyári telematikai moduljuk** (pl. egy CLAAS TCM II)
van csatlakoztatva, még akkor is, ha egy általános modem ugyanazon a soros vonalon
hibátlanul küldi az RTCM adatot. Ennek az lehet az oka, hogy a gyári modul CAN buszon,
saját zárt kézfogással azonosítja magát, és nem egyszerűen RTCM bájtokat küld RS232-n.

Ha a vevőd így viselkedik, ez az NTRIP beállítás eljuttatja az érvényes RTCM adatot a
soros portra, de a terminál ettől még figyelmen kívül hagyhatja. Mielőtt erre a
megoldásra számítanál, kérdezd meg a gépkereskedődet, hogy a te terminálod elfogad-e
nem gyári korrekciós forrást.

---

## Felelősség kizárása

Ez egy közösségi kerülőmegoldás, nem hivatalosan dokumentált funkciója sem a PUSR
G771-nek, sem bármelyik GNSS vevőnek vagy terminálnak. Alaposan próbáld ki, mielőtt a
táblán számítasz rá.

---

## Licenc

Az útmutató (ez a README és a HTML oldal) az [Apache License 2.0](LICENSE) licenc alatt érhető el.

A licenc **nem** vonatkozik a `USR-CAT1 V1.1.4.rar` fájlra, vagyis a modem gyártójának (PUSR) beállítóprogramjára, sem a képernyőképeken látható gyártói programra. Ezek a tulajdonosukéi, és a saját feltételeik vonatkoznak rájuk.
