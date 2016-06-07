Start off by checking out the PiTubeDirect git repository:

`git clone https://github.com/hoglet67/PiTubeDirect.git`

Go to the scripts directory:

`cd src/scripts`

Run **one** of the following command, depending on the model of Pi that you have:

`bash ./configure_rpi.sh` (for the Pi Model B Rev 1.0)

`bash ./configure_rpi2.sh` (for the Pi 2)

`bash ./configure_rpi3.sh` (for the Pi 3)

`bash ./configure_rpizero.sh` (for the Pi Zero)

You should now see that a Makefile has been created

To run the makefile:

`make -B`

There should be no errors or warnings, and a file called kernel.org should be been created.

