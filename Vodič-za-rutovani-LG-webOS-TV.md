# 📺 Upravljanje rutovanim LG webOS TV-om preko SSH-a

Modul **`03-mreza-tv.sh`** omogućava potpunu kontrolu rutovanog LG televizora direktno iz Linux terminala bez potrebe za daljinskim upravljačem ili grafičkim alatima.

---

## 🔑 1. Podešavanje SSH pristupa bez lozinke

1. **Uključite SSHD** u aplikaciji **Homebrew Channel** na samom televizoru.
2. Prebacite vaš javni SSH ključ sa računara na TV (unosite lozinku samo ovaj prvi put, podrazumevano `alpine`):
   ```bash
   ssh-copy-id root@192.168.1.100
   ```
3. Upišite IP adresu televizora i putanju do ključa u `~/.bash_tools/local.env`:
   ```bash
   export LG_TV_IP="192.168.1.100"
   export LG_TV_KEY="\$HOME/.ssh/id_rsa"
   ```

---

## ⚡ 2. Komande iz `03-mreza-tv.sh`

* **`tv`** (`tv-check`) — Proverava da li je TV dostupan na mreži i skenira otvorene webOS/SSH portove (`22`, `3000`, `3001`, `9922`).
* **`tv-ssh`** — Otvara direktnu SSH sesiju na televizoru.
* **`tv-cmd toast "Tekst"`** — Prikazuje obaveštenje na ekranu TV-a.
* **`tv-cmd vol 15`** / **`mute`** / **`unmute`** — Kontrola jačine zvuka.
* **`tv-cmd screenoff`** — Gasi panel ekrana (dok zvuk/muzika i dalje rade u pozadini).
* **`tv-cmd glass`** — Pokreće **GlassHome** dashboard.
* **`tv-cmd youtube`** — Pokreće **YouTube** aplikaciju.
* **`tv-cmd install paket.ipk`** — Šalje `.ipk` fajl u `/tmp/` na TV-u, čita ID aplikacije i instalira je preko `appInstallService`.
* **`tv-cmd reboot`** / **`off`** — Restartuje ili gasi televizor.

---

## 🧹 3. Bezbedno uklanjanje reklama i nepotrebnih servisa (Debloat)

Na rutovanom webOS-u **nikada ne brišite fajlove ručno iz sistemskih particija**. Koristite zvanični Luna servis koji bezbedno sakriva neželjene aplikacije:

```bash
for app in \
  com.webos.app.livetvplus \
  com.webos.app.lgchannels \
  com.webos.app.shopping \
  com.webos.app.brandshop \
  com.webos.app.sportsalert \
  com.webos.app.artgallery \
  com.webos.app.alexa \
  com.webos.app.googleassistant \
  com.webos.app.storedemo \
  com.webos.app.commercial.storedemo \
  com.webos.app.fitness \
  com.webos.app.lgad \
  com.webos.app.promotion; do
    luna-send -n 1 -f luna://com.webos.appInstallService/remove "{\"id\":\"\$app\"}"
done
```

> **⚠️ Važna napomena za stabilnost:**
> Ako ikada primetite grešku `Read-only file system` ili zaglavljen početni ekran, **nemojte** ručno restartovati `webapp-mgr` servis. Isključite televizor iz struje na **30 sekundi** i ponovo ga uključite kako bi se particije ponovo montirale u režim za upis.
