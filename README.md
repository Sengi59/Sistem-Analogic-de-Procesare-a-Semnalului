# Sistem Analogic Complex de Procesare a Semnalului

## Descriere Proiect
Acest proiect constă în proiectarea și simularea unui sistem analogic complex de procesare a semnalului, optimizat pentru un semnal de intrare de tip single-ended cu o amplitudine maximă de 394 mV. Sistemul este format din patru etaje funcționale înlănțuite și este construit în jurul amplificatorului operațional de înaltă performanță LT1208.

## Arhitectura Sistemului
Sistemul este divizat în următoarele 4 etaje funcționale:

*   **Etajul 1 (Preamplificare):** Amplificator neinversor care aplică semnalului un câștig de tensiune egal cu 5. Include o rețea de corecție a tensiunii de offset și compensare a curenților de polarizare pentru optimizarea funcționării în regim static (DC).
*   **Etajul 2 (Filtrare):** Filtru activ de tip KHN (Kerwin-Huelsman-Newcomb), configurat să funcționeze ca filtru trece-jos. Acesta utilizează trei amplificatoare operaționale pentru a realiza un factor de calitate Q=1.73 și o bandă de trecere de 1000 Hz.
*   **Etajul 3 (Amplificator cu Câștig Programabil - PGA):** Amplificator în configurație neinversoare ce permite ajustarea amplificării în domeniul 5 dB - 11 dB, divizat în 4 trepte distincte (cu o rezoluție de 2 dB per pas).
*   **Etajul 4 (Redresare):** Redresor de precizie dublă alternanță (circuit de valoare absolută) cu câștig unitar. Configurația elimină căderea de tensiune de pe diode, transformând semnalul bipolar de la intrare într-un semnal unipolar la ieșire.

## Detalii Tehnice & Configurare

*   **Componente Hardware:** Amplificator Operațional de înaltă performanță LT1208.
*   **Software Utilizat:**
    *   **LTspice:** Utilizat pentru dimensionarea componentelor și simularea sistemului în regim static (OP), frecvență (AC) și timp (Transient), inclusiv calculul distorsiunilor armonice (THD).
    *   **Scopy / ADALM2000:** Utilizat pentru implementarea fizică, validarea funcționării globale și vizualizarea formelor de undă.
*   **Performanțe atinse:** 
    *   Distorsiuni armonice totale (THD) mai mici de 1% (0.056% în simulare pentru un semnal cu amplitudine mare).
    *   Eroarea câștigului redresorului limitată la aproximativ 0.3%.

## Structura Repository-ului
*   `/simulari/` - Fișierele sursă LTspice (`.asc`, `.plt`).
*   `/documentatie/` - PDF cu calculele matematice pentru dimensionarea componentelor și graficele de semnal.
