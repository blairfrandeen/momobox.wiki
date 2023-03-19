This article details the assembly of the momobox. Before you start, ensure that you have:

1. Gathered all required [tools](https://github.com/blairfrandeen/momobox/wiki/Required-Tools,-Materials,-and-Skills)
2. Acquired all electronic components.
3. 3D printed all [mechanical components](https://github.com/blairfrandeen/momobox/wiki/3D-Printing-the-Momobox)

# Lid Assembly
## Determining Magnet Polarity
The first step is to determine and remember the correct polarity of the magnet that gets embedded in the momobox lid. The simplest way to do this is to check your magnet with a magnetic compass. You can also do this with a phone app like [Magnetometer](https://play.google.com/store/apps/details?id=com.appdevgenie.magnetometer&gl=US&pli=1). Note that your standard compass app may or may not work for this.

Bring your magnet near the compass such that the the compass points **towards** the magnet. The side of the magnet near the compass is the **south** pole of the magnet:

![South pole of magnet attracts a magnetic compass needle.](https://user-images.githubusercontent.com/24726961/226203628-0a383433-ed77-471b-b5f8-cdfa7529884c.png)


Now turn the magnet around. The compass should point **away** from the magnet. The side of the magnet near the compass is the **north** pole of the magnet:

![North pole of magnet repels a magnetic compass needle.](https://user-images.githubusercontent.com/24726961/226203665-2690364c-8c6b-4a74-bcae-3a1956b9d31d.png)


Mark the magnet that will go in the momobox lid accordingly. 

- The **south** pole of the magnet will point **up** out of the lid.
- The **north** pole of the magnet will point **down** into the box.

Failure to correctly determine magnet polarity will cause the hall sensor to not work properly. There are a couple of opportunities along the way check that this was done properly.

## Building the hall sensor board
A hall effect sensor can be thought of a switch that is activated when placed in the vicinity of a magnet. The [hall sensor used in the momobox](https://www.adafruit.com/product/158) is unipolar and low-sensitivity. **Getting the placement of the hall sensor relative to the magnet correct is critical for momobox to function.**

Using prototype PCB board, construct the following circuit with the hall sensor mounted as shown in the photos below.
Hall Sensor | RPi Pico | 10 kOhm Resistor
--- | --- | ---
1 | 3V3 | X
2 | GND | 
3 | GP8 | X

![Hall sensor pin numbering & polarity. Source: https://cdn-shop.adafruit.com/datasheets/US5881_rev007.pdf](https://user-images.githubusercontent.com/24726961/226204692-a5355eee-0dfb-430e-84c8-eb073e9ca1bf.png)

Make two 90° bends in the hall sensor leads such that the sensor will mount with the front of the sensor (South pole in the image above) faces the edge of the magnet. The (very crude) example below shows this board as constructed.

![Hall sensor board construction](https://user-images.githubusercontent.com/24726961/226204747-a559e93e-1308-4250-9ed0-ee5429b6ae2f.png)




