* Install NOOBS

[Install Instructions](https://www.raspberrypi.org/help/noobs-setup/)

* Update all the Raspbian packages.

``` sudo apt-get update 
sudo apt-get upgrade```

* Install the PaPiRus Codebase

[Software Readme](https://github.com/PiSupply/PaPiRus/blob/master/README.md)

* If you are having problems with SPI or EPD

If you are using one of the sample programs, change

``` from EPD import EPD ```

to

``` from papirus import Papirus as EPD```


Also, enable SPI using the advanced settings of raspiconfig

```sudo raspi-config```

If you are getting any errors relating to indentation, just open the referenced file and correct it.

[More Help](http://frederickvandenbosch.be/?p=1483)