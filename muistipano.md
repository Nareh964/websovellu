0.4: uusi muistiinpano
Käyttäjä kirjoittaa vaikkapa "Test" sana ja painaa save -> Siitä kautta browser
lähettää sen POST pyynnöllä -> serveri tallentaa sanan ->
jossa sen jälkeen browserissa näkyy tallennettu sana.



0.6: Uusi muistiinpano (SPA)
Kun käyttä tallentavat sanan, serveri palauttaa 201 luotua statu, mikä tarkoittaa
että uusi muistiinpano luominen onnistui.
Browseri ei teee uutta GET pyyntöä, vaan javascript hoitaa sen päivittämällä uuden
muistiinpanon suoraan sivulle.

Eroa 0.4:sta 0.6 on se, että o.4 -> POST -> 302 -> GET -> 200,
0.6 -> POST -> 201 -> javascript päivittää sivun.