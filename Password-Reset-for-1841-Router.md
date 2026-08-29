#Instrcutions on resetting 1841

## Initial Connection

Install the standalone version of PuTTY for windows (avoid admin prompt) from their website

Open PuTTY

Navigate to Connections -> Serial and put in the following information

Baud: 9600
data bits: 8
Parity: no
Stop Bits: 1
Flow control: 1

Then go to `Session` in putty

Select `serial` as your connection type

Ensure you are using the correct COM port

Hit connect in PuTTY

within the first 60s press `Ctrl + Pause/Break`. Never used this key before. (In the spot above the arrow keys, may need to hold fn key as well depending on keyboard)

You will know you have succeeded when you see rommon 2> or rommon 1> , something with rommon.

# Resetting password

Type `confreg 0x2142` and hit enter

Then type `reset` once finished, (and hit enter)


when the router boots up after reset, type no when prompted for yes or no. (a bit into the boot sequence so pay attention)

Once it stops printing try pressing enter to see if it puts you into `Router>` mode

once in that mode type enable and hit enter, your terminal should look like this: `Router#`

Then type `Configure Terminal` and hit enter, your terminal should look like this: `Router (config) #`

Then type `enable secret <new password>` and hit enter to set your new password

then type `config-register 0x2102` and hit enter

then type `end` and hit enter

then type `reload` and hit enter, to restart your console and type yes when prompted

# Sources
[Cisco Password Recovery](https://community.cisco.com/t5/networking-knowledge-base/password-recovery/ta-p/3123097)