Algoritem dela na podlagi definicije **signifikantne sveče** - to je vsaka sveča, pri kateri je razlika med high in low večja od ATR(96). Algoritem teče na časovni dimenziji M15, tako da ATR(96) v bistvu pomeni povprečje zadnjih 24 ur. 

Algoritem se lahko požene kadarkoli.  

Vstop: ko se signifikantna sveča zapre, vstopimo v BUY smeri, če cena preseže high signifikantne sveče in v SELL smeri, če cena pade pod low signifikantne sveče. Stop loss nastavimo na "nasprotno stran" signifikantne sveče - če smo vstopili v smeri BUY, potem je stop loss na vstopni ceni SELL in obratno.

Trade management: vstopimo v treh enotah. SL je na začetku pri vseh treh enak. TP je pri dveh enotah na enaki razdalji kot SL, pri tretji enoti pa ni nastavljen, ta enota je odprta enota in služi za dolgoročno trgovanje - zapremo jo ročno.

Algoritmu bo mogoče nastaviti koliko največ pozicij je naenkrat odprtih: minimum je ena, maksimum je poljuben.

Če je lahko odprtih več pozicij, to pomeni, da algoritme odpre novo pozicijo po vsaki pojavitvi signifikantne sveče.
