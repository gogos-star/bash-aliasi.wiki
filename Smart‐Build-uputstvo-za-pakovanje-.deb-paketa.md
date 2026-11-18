# 📦 Smart-Build: Kompajliranje i automatsko `.deb` pakovanje

Modul **`04-build.sh`** automatizuje kompajliranje izvornog koda (source code) i pakovanje u čist **`.deb` paket** umesto klasičnog `sudo make install` koje ostavlja nekontrolisane fajlove po sistemu.

---

## 🎯 Zašto pakovati u `.deb` umesto `make install`?

* **Čist sistem:** `dpkg` i `apt` tačno znaju svaki fajl koji pripada programu.
* **Lako uklanjanje:** Program se u svakom trenutku briše bez tragova sa `sudo apt remove naziv-paketa`.
* **Ponovna upotreba:** Gotov `.deb` fajl možete sačuvati ili instalirati na drugi Debian/Ubuntu računar bez ponovnog kompajliranja.

---

## 🛠️ Dostupne komande po tipu projekta

Uđite u folder sa izvornim kodom projekta i pokrenite odgovarajuću komandu:

### 1. CMake projekti (`CMakeLists.txt`)
```bash
cmake-smart-build
```

### 2. Autotools / Make projekti (`configure` ili `Makefile`)
```bash
make-smart-build
```

### 3. Meson / Ninja projekti (`meson.build`)
```bash
meson-smart-build
```

### 4. Node.js / Electron / Vite projekti (`package.json`)
```bash
pnpm-smart-build    # Za Nx / Electron aplikacije
pnpm-vite-build     # Za Vite web/frontend projekte
```

---

## 📋 Opšti tok rada od izvornog koda do instalacije

1. Klonirajte izvorni kod projekta:
   ```bash
   git clone https://github.com
   cd neki-projekat
   ```
2. Proverite da li imate instalirane zavisnosti za kompajliranje (npr. `build-essential`, `cmake`, `meson`, `checkinstall`).
3. Pokrenite odgovarajuću `*-smart-build` komandu.
4. Instalirajte generisani `.deb` paket putem `apt`-a (kako bi se automatski povukle i sve potrebne biblioteke):
   ```bash
   sudo apt install ./ime-generisanog-paketa.deb
   ```
