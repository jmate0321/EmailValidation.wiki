A feladat során elvégeztük a házi feladat fordítását és tesztelését a Travis CI segítségével.

Feladatok:
* Travis engedélyezése a weboldalon
* .travis.yml fájl létrehozása
* Változások véglegesítése és feltöltése

Az elkészített [.yml fájl](https://github.com/jmate0321/EmailValidation/blob/master/.travis.yml):

![](http://puu.sh/vpaFv/de66b7aed3.png)

Ezután már csak a tesztek futtatása maradt. Ennek megfelelően Nuget csomagként telepítettük az NUnit tesztelő keretrendszert, majd módosítottuk a konfigurációs fájlt, hogy futtassa le a teszteket is:

![](http://puu.sh/vpaHi/7b8295bf36.png)

Látható, hogy a teszteket felfedezte és sikerrel futtatta:

![](http://puu.sh/vpaKt/e089496e93.png)

A project oldala [itt található](https://travis-ci.org/jmate0321/EmailValidation).


A README-ben elhelyezett badge:

![](http://puu.sh/vxdhp/acb955a9bc.png)