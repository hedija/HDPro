# Fotoattēli Word dokumentā

Vienkārša tīmekļa lietotne, kas pievieno fotoattēlus augšupielādēta Word (.docx) dokumenta beigās.

## Lietošana

Atveriet `index.html` pārlūkprogrammā (dubultklikšķis vai VS Code — F5). Serveris nav vajadzīgs; faili netiek nekur nosūtīti — viss notiek pārlūkprogrammā.

1. Ievelciet vai izvēlieties `.docx` failu.
2. Ievelciet vai izvēlieties fotoattēlus; secību var mainīt ar bultiņām.
3. Nospiediet **Pievienot fotoattēlus un lejupielādēt** — tiek lejupielādēts `<nosaukums>_ar_foto.docx`.

## Izkārtojums

- Fotoattēli sākas jaunā lapā, 3 rindas lapā, norādītajā secībā.
- Horizontāls fotoattēls aizņem ½ rindas, vertikāls — ⅓ (rindā: 2 horizontāli, 3 vertikāli vai 1 horizontāls + 1 vertikāls).
- Pēc izvēles zem fotoattēla var pievienot faila nosaukumu.

Izmanto [JSZip](https://stuk.github.io/jszip/) (ielādē no cdnjs, nepieciešams interneta savienojums).
