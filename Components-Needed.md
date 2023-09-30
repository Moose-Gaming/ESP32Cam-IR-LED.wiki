## PCB

To assemble one ESP32Cam IR LED, you need the following components:

| Designation | Component | Footprint | Quantities | Link (type/color) |
| ------------- | ------------- |  ------------- | ------------- |  ------------- |
| D1-D24  | IR LED  | THT |  24 | [*link*](https://www.aliexpress.com/item/1005003946239993.html) (F3mm 850nm, 100pcs)
| R1-R24 | 180R Resistor | 0603 | 24 | [*link*](https://www.aliexpress.com/item/1005001793547200.html) (180R)
| J1 | USB Micro B | THT | 1 | [*link*](https://www.aliexpress.com/item/1005002310390415.html)
| U1 | 2.54mm Pin Header Female| THT | 1 | [*link*](https://www.aliexpress.com/item/32670983000.html)

**WARNING!** For some of these (i.e., IR LEDs and 180R Resistors), you need to order more than one lot to fully assemble all five PCBs

The total component cost of PCB components for one board is around $0.86!

***

## ESP32Cam

| Component | Quantities | Link (type/color) |
| ------------- | ------------- |  ------------- |
| ESP32Cam | 1 | [*link*](https://www.aliexpress.com/item/4001133770461.html) (Board)
| Lens/Camera | 1 | [*link*](https://www.aliexpress.com/item/1005003040149873.html) (21MM-160 850nm)

**WARNING!** The lens is essential, as it's a special version that lets 850nm IR pass through to the sensor - **a standard OV2640 won't work!**

***

## Programming the ESP32Cam
You can use one of two options for programming the ESP32Cam:
* the [MB](https://www.aliexpress.com/item/4001133770461.html) (color/type: 1)
* an [FTDI Programmer](https://www.aliexpress.com/item/1005001621913221.html) (color/type:  FT232RL Red)

I recommend the MB as it is easier to use.