# Wydania SingularityOS

Tu są gotowe wydania systemu. Zainstalowany system pobiera je sam: raz dziennie sprawdza, czy jest nowsze, i pyta przed
instalacją ("Panel sterowania", "Aktualizacje"). Do pierwszego uruchomienia służy obraz na pendrive'a.

| Plik wydania | Co to jest |
|---|---|
| `singularity.img.gz` | obraz na pendrive'a (BIOS i UEFI, Secure Boot wyłączony); zapisanie go kasuje cały pendrive |
| `wydanie.txt` | wersja, lista zmian i sumy SHA-256 części aktualizacji, z podpisem (ECDSA P-256) |
| `jadro.bin` | jądro |
| `system.gz` | programy systemu |
| `licencje.txt`, `licencje-gecko.html` | licencje części z innych projektów |
| `zrodla.tar.gz` | źródła programów na licencji GPL, które są w systemie: GRUB, FreeDOS, UEFI:NTFS, uefi-md5sum |
| `zrodla-gecko.tar.xz` | źródła silnika Gecko z naszymi zmianami (MPL) |
| `zrodla-ffmpeg.tar.gz` | źródła FFmpeg (LGPL) |
| `gecko-do-laczenia.tar.xz` | pliki do ponownego złączenia Gecko z własną wersją bibliotek LGPL |

System przyjmuje tylko aktualizacje podpisane swoim kluczem. Potrzebuje co najmniej 192 MB pamięci, a Gecko 380 MB.
