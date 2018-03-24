### Quick facts
Resistors can be placed either way

LED's longer lead goes to positive (anode)

Also identify LED on cutout part is negative (cathode) as opposed round (positive/anode)

LED's activate when a minimum voltage is applied across it, this varies for colour

    Red    2.0V
    Yellow 2.1V
    Green  2.2V
    White  3.2V

Maximum current 20mA

### Raspberry PI facts
GPIO Pin 1 3.3V max 50mA


### GPIO interigation at linux level

    ls /sys/class/gpio/                                                     <- Lists open GPIO ports
    export  gpiochip0  unexport
    echo "23">/sys/class/gpio/export                                        <- Open GPIO Port 23
    ls /sys/class/gpio/
    export  gpio23  gpiochip0  unexport                                     <- Note Port is open
    echo "in" > /sys/class/gpio/gpio23/direction                            <- Set direction of data for port
    ls /sys/class/gpio/gpio23                                               <- Parameters available for port 23
    active_low  device  direction  edge  power  subsystem  uevent  value
    cat /sys/class/gpio/gpio23/value                                        <- Interrogate value
    1
    cat /sys/class/gpio/gpio23/value                                        <- Closed circuit with switch
    0
    echo "23">/sys/class/gpio/unexport                                      <- Close port , GPIO.cleanup()
    ls /sys/class/gpio/
    export  gpiochip0  unexport                                             <- Port no longer visible

Other commands

`echo "out" > /sys/class/gpio/gpio23/direction`

`echo "1" > /sys/class/gpio/gpio23/value`

Example of switching a LED on that's on GPIO 18

    echo "18">/sys/class/gpio/export             <- Open port
    echo "out">/sys/class/gpio/gpio18/direction  <- Set Direction
    echo "1">/sys/class/gpio/gpio18/value        <- turn LED on
    echo "0">/sys/class/gpio/gpio18/value        <- Turn LED off
    echo "18">/sys/class/gpio/unexport           <- Cleanup/close port
