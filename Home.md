# 🧰 Dobrodošli u Bash Aliasi (DOS v2.0) Wiki

Ovaj Wiki služi kao detaljniji priručnik za instalaciju, podešavanje i svakodnevno korišćenje modularnih Bash alata za **Debian 13 (Trixie)** i druge Linux distribucije.

---

## 📌 Brzi početak

### 1. Instalacija
```bash
git clone https://github.com ~/.bash_tools
```

Dodajte učitavanje modula u `~/.bashrc` (ili `~/.bash_aliases`):
```bash
if [ -d ~/.bash_tools ]; then
    for modul in ~/.bash_tools/*.sh; do
        [ -r "\(modul" ] && source "\)modul"
    done
fi
```

### 2. Prvi koraci u terminalu
Nakon otvaranja novog terminala pokrenite:
* `pomoc` — prikazuje kompletan spisak svih funkcija i aliasa sa opisima.
* `provera` — brza provera temperature, memorije, diska i sistemskih servisa.
* `osvezi` — proverava sintaksu svih skripti (`bash -n`) i ponovo ih učitava.

---

## 🖥️ Praktični primeri po modulima

### Sistem i hardver (`01-sistem.sh`)
* `provera` — prikazuje stanje RAM-a, temperaturu CPU-a, zauzeće diska i status servisa.
* `stampac on` / `stampac off` — pali ili potpuno blokira CUPS servis za štampač kada se ne koristi.
* `cirilica` / `latinica` / `engleski` — brza promena lokalizacije trenutne sesije.

### Paketi i održavanje (`02-paketi.sh`)
* `sysupdate` — jednim potezom ažurira APT, Flatpak i Snap pakete.
* `genclean` — čisti keš paketa, stare logove i nepotrebne zavisnosti.
* `extract arhiva.tar.gz` — raspakuje bilo koji format arhive (`.zip`, `.tar.gz`, `.7z`, `.rar`...) bez pamćenja parametara.

### Mreža i LG webOS TV (`03-mreza-tv.sh`)
Za rad sa lokalnim uređajima kreirajte `~/.bash_tools/local.env`:
```bash
declare -gA UREDJAJI=(
    ["aa:bb:cc:11:22:33"]="Glavni Ruter"
    ["dd:ee:ff:44:55:66"]="LG webOS TV"
)

export LG_TV_IP="192.168.1.100"
export LG_TV_KEY="\$HOME/.ssh/moj_kljuc"
```

Primeri mrežnih i TV komandi:
* `kn` (`kojenamrezi`) — lista svih aktivnih uređaja na mreži sa prepoznatim imenima.
* `ns` (`netsken`) — skenira otvorene portove na lokalnoj mreži.
* `tv-cmd toast "Pozdrav!"` — šalje poruku direktno na ekran LG TV-a.
* `tv-cmd screenoff` — gasi panel ekrana dok zvuk/muzika i dalje rade.
* `tv-cmd install aplikacija.ipk` — instalira `.ipk` aplikaciju na rutovani webOS TV.

### Kompajliranje i `.deb` pakovanje (`04-build.sh`)
* `cmake-smart-build`, `make-smart-build`, `meson-smart-build` — automatski kompajliraju izvorni kod i pakuju ga u čist `.deb` paket spreman za instalaciju putem `apt`-a.

### Pomoć i Git automatizacija (`05-pomoc-start.sh`)
* `git-izmeni "Opis izmene"` — u jednom koraku dodaje sve izmene (`git add .`), pravi commit i šalje ih na GitHub (`git push`).

---

## ➕ Kako dodati sopstvenu funkciju

Da bi se vaša nova funkcija automatski pojavila u meniju komande `pomoc`, dovoljno je da iznad nje stavite komentar u formatu:

```bash
# [argument] - Kratak opis šta komanda radi
moja-komanda() {
    echo "Radi!"
}
```

