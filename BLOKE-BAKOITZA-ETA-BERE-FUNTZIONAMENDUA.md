LCD display: 
Gure pantaila LCD display bat da 20x4-koa, hau da lau ilara ditu hogei karaktere jarri ahal zaizkionak, eta I2C protokolorako adaptadore bat integratu behar izan diogu. Adaptadore honekin lau konektore ditu, VCC eta GND elikatzeko eta ondoren SDA eta SCL. 
Baina zer da I2C busa? I2C busak mikrokontrolagailuen, memorien eta “inteligentzia” maila jakin bat duten beste gailu batzuen arteko komunikazioa errazten duen estandarra da, bi seinale-linea eta komun edo masa bat baino ez ditu behar. Hasierako baldintza, bus librea, bi seinaleak egoera logiko altuan daudenean da. Egoera horretan, edozein gailu maisuk har dezake, hasiera baldintza ezarriz (start). Baldintza hori gertatzen da gailu maisu batek datu-lerroaren (SDA) azpian jartzen duenean, baina erloju-lerroa (SCL) goian utzita. 
Hasierako baldintzaren ondoren transmititzen den lehen bytak zazpi bit ditu, aukeratu nahi den gailuaren helbidea osatzen dutenak, eta zortzigarren bit bat, harekin egin nahi den eragiketari dagokiona (irakurketa edo idazketa).

Hau guztia Arduino programan integratzeko, hainbat liburutegi erabili behar izan ditugu, eta monitor seriean inprimatu ordez, LCD-an inprimatzeko programatu behar izan dugu.

Tenperatura sentsorea:
PT100 tenperatura sentsorea erabili dugu, baina, zer da PT100 berez? PT100 bat RTD (Termo Erresistibo) motako erresistentzia bidezko urperatze-termometro bat da. Platinozko alanbre bat da, 0ºC-tan 100 Ohm dituena eta tenperatura igotzean erresistentzia elektrikoa ere handitzen duena.

pH sentsorea:
pH sentsorea azaldu baino lehen, ondo legoke jakitea zer den likido baten pH-a, beraz, zer da likido baten pH-a? pH-a uraren azidotasuna edo alacalinotasuna adierazten duen neurria da. Honela definitzen da: hidrogeno-ioien kontzentrazioa uretan. pH-aren eskala logaritmikoa da, 0tik 14ra bitarteko balioekin.
pH sentsorea gure zirkuituan  integratu aurretik, hau erregulatu behar izan dugu dakrren potentziometroarekin. Lehenengo sentsoreak zekarren chipa zein tentsiopean lan egiten zuen atera behar izan genuen programa baten medio eta gurea 3.5V-tan egiten zuela lan atera genuen. Horretaz gain hiru lagin erabili genituen, zehatzak zirenak, 4.00pH, 7.00pH eta 10.00pH-koak. Behin hiru lagin hauekin baloreak ondo emanda, zirkuituan integratu genuen ondorengo programarekin.

Gardentasun sentsorea:
Uhertasun-sentsoreak uraren kalitatea detektatzen du uhertasun-maila neurtuz. Uretan partikula esekiak detektatzeko gai da, argi-transmisioaren neurketaren bidez eta uretan guztizko solido esekien (SST) kopuruarekin aldatzen den maiztasunaren bidez.
Hau arduino programan sartzeko ez da zaila, sentsorea guztiz gardena dagoenean seinale analogikoa irakurri behar da eta datu hori gorde. Berdina egin guztiz opakoa denean eta gardentasunaren unitatea ehunekoa denez analogikoki jaso ditugun bi datu horiek mapeatu behar ditugu zero eta ehun artean. Gure kasuan, ondoren ikusi daitekeen bezala, datu analogikoak 900 guztiz gardena zenean eta 10 guztiz opakoa zenean ematen zigun baina kasu bakoitza desberdina da eta nahi eta nahi ez egin beharreko pausu bat da.

Disolbatutako Oxigeno sentsorea:
Oxigeno disolbatua uretan dagoen oxigeno gaseosoaren (O2) kopuru efektiboa da, ur-bolumenean duen presentziaren (O miligramoak, litroko) edo ur asean duen proportzioaren arabera adierazita.



