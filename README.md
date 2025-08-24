# Oma charttaus työkalui

## Kuvaus
Tämä projekti on kehitteillä oleva työkalu, jonka tarkoituksena on vastaanottaa ja visualisoida dataa Metatrader5 (MT5) -kaupankäyntialustalta. Data lähetetään MT5:n Expert Advisorista (EA) paikalliseen Web API -päätepisteeseen.

## Käytetyt teknologiat
*   **ASP.NET Core:** Web API -päätepisteen toteutukseen.
*   **C#:** Sovelluksen ohjelmointikieli.
*   **Metatrader5 (MT5):** Kaupankäyntialusta, josta data lähetetään.
*   **MQL5:** MT5:n oma ohjelmointikieli, jolla EA on toteutettu.
*   (Lisää tähän mahdolliset JavaScript-kirjastot visualisointiin, esim. Chart.js, D3.js, jos käytät niitä)

## Asennusohjeet

### 1. .NET-sovelluksen käynnistys
1.  Navigoi projektin juurikansioon komentorivillä:
    `cd C:\Users\HP\Dev\Oma charttaus työkalui`
2.  Palauta riippuvuudet ja rakenna projekti:
    `dotnet restore`
    `dotnet build`
3.  Käynnistä sovellus:
    `dotnet run`
    Sovellus kuuntelee osoitteessa `http://localhost:5203` (tai muussa konsolissa ilmoitetussa osoitteessa).

### 2. Metatrader5 Expert Advisor (EA)
1.  Varmista, että MT5:ssäsi on EA, joka lähettää dataa HTTP POST -pyyntönä osoitteeseen `http://127.0.0.1:5016`.
2.  (Lisää tähän tarkemmat ohjeet EA:n konfigurointiin, jos tarpeen, esim. "Salli WebRequestit" MT5:n asetuksista.)

## Käyttöohjeet
1.  Käynnistä .NET-sovellus yllä olevien ohjeiden mukaisesti.
2.  Käynnistä MT5:ssä EA, joka alkaa lähettää dataa.
3.  .NET-sovelluksen konsoliin (tai lokitiedostoihin) pitäisi ilmestyä tietoa vastaanotetusta datasta.

## Tulevaisuuden suunnitelmat
*   Datan jäsentäminen ja tallentaminen.
*   Datan visualisointi interaktiivisena kaaviona selaimessa.
*   (Lisää tähän muita ominaisuuksia, joita haluat kehittää)
