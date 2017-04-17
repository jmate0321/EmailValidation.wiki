# Continuous Integration

A feladat során elvégeztük a házi feladat fordítását és tesztelését a Travis CI segítségével.

Feladatok:
* Travis engedélyezése a weboldalon
* .travis.yml fájl létrehozása
* Változások véglegesítése és feltöltése

Az elkészített .yml fájl:

`language: csharp
solution: EmailValidation.sln`

Ezután már csak a tesztek futtatása maradt. Ennek megfelelően Nuget csomagként telepítettük az NUnit tesztelő keretrendszert, majd módosítottuk a konfigurációs fájlt, hogy futtassa le a teszteket is:

`language: csharp
solution: EmailValidation.sln
script:
xbuild /p:Configuration=Release EmailValidation.sln
mono ./packages/NUnit.ConsoleRunner.*/tools/nunit3-console.exe ./UnitTests/bin/Release/UnitTests.dll`

