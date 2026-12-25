# Wydania SingularityOS

Tu są gotowe wydania systemu. Pobiera je sam system: raz dziennie sprawdza, czy jest nowsze, i pyta przed instalacją
("Panel sterowania", "Aktualizacje").

| Plik wydania | Co to jest |
|---|---|
| `wydanie.txt` | wersja, lista zmian i sumy SHA-256 wszystkich części, z podpisem (ECDSA P-256) |
| `jadro.bin` | jądro |
| `system.gz` | programy systemu |
| `licencje.txt` | licencje części z innych projektów |
| `zrodla.tar.gz` | źródła programów na licencji GPL, które są w systemie: GRUB, FreeDOS, UEFI:NTFS, uefi-md5sum |

System przyjmuje tylko wydania podpisane swoim kluczem. To nie są obrazy do pierwszej instalacji.
