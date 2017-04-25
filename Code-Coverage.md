A kódlefedettség vizsgálathoz az [OpenCover](https://github.com/OpenCover/opencover)-t, az eredményeinek követéséhez pedig [Coveralls](https://coveralls.io/) szolgáltatást használtuk.

Első lépésként hozzáadtuk a projekthez az [OpenCover](https://github.com/opencover/opencover) Nuget csomagot, majd kipróbáltuk annak a működését lokális gépen:

`OpenCover.Console.exe -register:user -target:"C:\EmailValidation\packages\NUnit.ConsoleRunner.3.6.1\tools\nunit3-console.exe" "-targetargs:""C:\EmailValidation\UnitTests\bin\Debug\UnitTests.dll"" " -output:./opencoverCoverage.xml`

Ennek az eredménye a következő:

![](http://puu.sh/vvOPu/89e2ba67f5.png)

Az így kapott kimenet feldolgozásához telepítettük a [coveralls.net](https://github.com/csmacnz/coveralls.net) csomagot is, melyet szintén futtattunk lokálisan:

`csmacnz.Coveralls --opencover -i opencoverCoverage.xml --repoToken <token>`

Kimenet: `Coverage data uploaded to coveralls.`

És valóban, az eredmények feltöltésre kerültek a szolgáltatás oldalára is:

![](http://puu.sh/vvOXd/aa7bec5dbc.jpg)

A folyamat egyszerűsítése érdekében az előző két, abszolút útvonalakat használó utasítást összefogtunk egyetlen [szkriptfájlba](https://github.com/jmate0321/EmailValidation/blob/master/code-coverage.bat). Amennyiben ezt futtatjuk a lokális gépen, a kódlefedettséggel kapcsolatos eredmények feltöltésre kerülnek:

![](http://puu.sh/vvTAl/6c4c11c1b8.png)

A project Coveralls oldala [itt található](https://coveralls.io/github/jmate0321/EmailValidation).