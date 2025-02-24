Narzędzie PyDoc

Link: https://docs.python.org/3/library/pydoc.html
Instalacja

To narzędzie jest dostępne jako moduł do instalacji z managera pakietów pip dołączony do Interpretera przez twórców Python'a

pip install pydoc

python3 -m pip install pydoc

Użycie

Gdy moduł pydoc jest zarejestrowany jako aplikacja w systemie opercyjnym:

pydoc -w MojaKlasa

pydoc -w MojModul/MojaKlasa

Gdy moduł nie jest rozpoznawalny jako aplikacja dostępna w systemie:

python3 -m pydoc -w MojaKlasa

python3 -m pydoc -w MojModul/MojaKlasa
Wynik


![Zrzut ekranu z 2025-02-24 12-59-30](https://github.com/user-attachments/assets/5d1cef23-9bdf-4eef-9720-faf0588dc97d)
