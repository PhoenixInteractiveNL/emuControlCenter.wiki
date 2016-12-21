You need the [datutil v2.46bh](https://github.com/PhoenixInteractiveNL/ecc-toolsused/tree/master/datutil) tool to create ECC datfile from the master MAME DATfile.

Usage:

    datutil.exe -G <system.c> -o <output file> -f cmp <source dat>

Example:

    "datutil.exe -G cps3.c -o cps3.dat -f cmp mame.dat"

a file called cps3.dat has been made, this DAT contains all DAT information for "Capcom Play System 3"".

### Batch conversion

Here is a list for batch conversion of the datfiles:

    datutil.exe -G cps1.c -o cps1.dat -f cmp mame.dat
    datutil.exe -G cps2.c -o cps2.dat -f cmp mame.dat
    datutil.exe -G cps3.c -o cps3.dat -f cmp mame.dat
    datutil.exe -G zn.c -o zinc.dat -f cmp mame.dat
    datutil.exe -G model1.c -o model1.dat -f cmp mame.dat
    datutil.exe -G model2.c -o model2.dat -f cmp mame.dat
    datutil.exe -G pgm.c -o pgm.dat -f cmp mame.dat
    datutil.exe -G naomi.c -o naomi.dat -f cmp mame.dat
    datutil.exe -G neodrvr.c -o ng.dat -f cmp mame.dat
    datutil.exe -G system16.c -o s16.dat -f cmp mame.dat
    datutil.exe -G segas16a.c -a s16.dat -f cmp mame.dat
    datutil.exe -G segas16b.c -a s16.dat -f cmp mame.dat
    datutil.exe -G system18.c -o s18.dat -f cmp mame.dat
    datutil.exe -G segas18.c -a s18.dat -f cmp mame.dat
    datutil.exe -G namcos11.c -o s11.dat -f cmp mame.dat
    datutil.exe -G namcos12.c -a s11.dat -f cmp mame.dat
    datutil.exe -G namcos21.c -o s22.dat -f cmp mame.dat
    datutil.exe -G namcos22.c -a s22.dat -f cmp mame.dat
