# Narzędzie PyDoc
link: https://docs.oracle.com/javase/9/javadoc/javadoc-command.htm
## Instalacja 
To narzędzie jest dostępne jako moduł do instalacji z managera pakietów `pip` przez twórców Python'a

`pip install pydoc`

`python3 -m pip install pydoc`
## Użycie
Gdy moduł pydoc jest zarejestrowany jako aplikacja w systemie opercyjnym:

`pydoc -w MojaKlasa`

`pydoc -w MojModul/MojaKlasa`

Gdy moduł nie jest rozpoznwalny jako aplikacja dostępna w systemie:

`python3 -m pydoc -w MojaKlasa`

`python3 -m pydoc -w MojModul/MojaKlasa`