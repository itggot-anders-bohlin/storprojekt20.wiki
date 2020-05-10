Dag 1: Jag har bestämt för att göra en webshop
Dag 2: Jag har skapat ett restful routes system och gjort routes för skapande av konto och inloggning. 
Dag 3: Jag har försökt lösa ett problem med kundvagnen där alla av ett item tas bort om man klickar på ta bort på ett av dem.
Dag 4: Jag löste problemet från förra veckan så nu kan man ta bort saker från kundvagnen. Dessutom har jag lagt till admin auktorisation och börjat på ett crud interface.
Dag 5: Färdigställt crud interfacet. 
Dag 6: Idag har jag skapat en table för beställningar och gjort så att de läggs till där. Jag har också lagt till ett before-block som kontrollerar att man är inloggad. Dessutom har jag börjat lite på MVC.
Dag 7: Jag har slutfört beställnings funktionen genom att göra så man som admin kan markera att en beställning är levererad och då tas den bort från systemet. Jag har även lagt till specialiserade felmeddelanden beroende på vad man gör fel och äntligen gjort ett er-diagram.
Dag 8: Jag har implementerat MVC.
Dag 9: Lagt till validering som hindrar att man försöker logga in för många gånger på kort tid.
Dag 10: Skapat yardoc fil och lagt till kommentarer i koden enligt anvisningen. 

Utvärdering:
I sin helhet tycker jag projektet gick bra. Det uppstod inte några problem som jag inte lyckades lösa i slutändan. En specifik sak som jag nu i efterhand tycker att jag gjorde ganska dåligt är när man som admin ska slutföra en beställning så måste man veta user_id och order_id. För att göra det enklare borde jag ha lagt till en lista över alla beställningar så att man kan se vilka som hör ihop. Det hade ju inte varit särskilt svårt men det var inget jag tänkte på medan jag skrev koden. En sak jag är extra nöjd med är valideringen som hindrar att man försöker logga in för många gånger på för kort tid, tycker jag fick till en ganska snygg lösning på det.