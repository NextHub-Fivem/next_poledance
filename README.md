## Installazione
1. Trascina la cartella `next_poledance` nelle tue risorse.
2. Assicurati che `ox_lib` e la risorsa di destinazione (se utilizzata) siano presenti **prima** di `bostra_poledance`.
3. Il comando amministratore `newpole` crea un palo e copia le sue coordinate negli appunti. Incollale nella tua configurazione se desideri che siano permanenti.
4. Aggiunta facoltativa per l'utilizzo in [ps-housing](https://github.com/Project-Sloth/ps-housing): aggiungila al tuo ```shared\config.lua``` sotto gli elementi di una categoria in questo modo:
```lua        
        category = "Misc",
        items = {
            { ["object"] = "v_corp_facebeanbag", ["price"] = 100, ["label"] = "Bean Bag 1" },
            { ["object"] = "prop_strip_pole_01", ["price"] = 2500, ["label"] = "Dance Pole" }, 
```
