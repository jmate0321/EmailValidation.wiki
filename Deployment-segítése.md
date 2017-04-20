A feladat során beüzemeltük a Vagrant deployment-et segítő eszközt a házi feladathoz. A Vagrant egy virtuális gépen egy Ubuntu-t futtat, amin a Mono csomag használatával fordul le a projekt.

Létrehoztuk a [Vagrantfile](https://github.com/jmate0321/EmailValidation/blob/master/Vagrantfile)-t, ami a virtuális gépet konfigurálja, illetve a [vagrant-bootstrap.sh](https://github.com/jmate0321/EmailValidation/blob/master/vagrant-bootstrap.sh) fájlt, ami a futtatáshoz szükséges csomagokat telepíti (Mono, NUnit). A '.vagrant' mappát hozzáadtuk a [gitignore](https://github.com/jmate0321/EmailValidation/blob/master/.gitignore) fájlhoz.

A használathoz szükséges a [Vagrant](https://www.vagrantup.com/) és [VirtualBox](https://www.virtualbox.org/) telepítése.

Használat:
* Vagrant elindítása: vagrant up
* Bejelentkezés SSH-val: vagrant ssh
* jelszó: vagrant pw: vagrant
* Buildelés: xbuild /vagrant/EmailValidation.sln
* Unit tesztek futtatása: nunit-console /vagrant/UnitTests/bin/Debug/UnitTests.dll

A fordítás eredménye:

![kép](http://i.imgur.com/EF2j3WS.png)

A tesztek futtatásának eredménye:

![kép](http://i.imgur.com/K8uH2He.png)

A megoldáshoz használt leírás forrása: [link](http://christoph.ruegg.name/blog/test-csharp-fsharp-on-mono-with-vagrant.html)