# Flashing w/ OpenOCD
1. Need to be in the build/src folder (wherever your "main" file is)
2. Need to run using `sudo`. For example: `sudo openocd -f interface/picoprobe.cfg -f target/rp2040.cfg -c "program main.elf verify reset exit"`
