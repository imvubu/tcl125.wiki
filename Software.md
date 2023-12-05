I am currently running Linuxcnc on a raspberry PI with the Debian OS this interfaces with a 7i96 mesa card.

I will endeavour to keep the application and OS up to date as far as possible. 

Currently the RPI is a version 4 but there is a plan to upgrade this to 5 in time.

------------------------------------------------------

If doing a fresh install you need to recompile custom components such as carousel and toolchanger
(https://raw.githubusercontent.com/LinuxCNC/linuxcnc/master/src/hal/components/carousel.comp)

Save that file somewhere on your PC, then run
sudo halcompile --install carousel.comp