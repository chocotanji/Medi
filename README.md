# Medi medication box

The Arduino's confirmation button marks the next untaken dose on the app's **Today** screen. No sensor readings or connection controls are shown in the app.

## Setup

1. Connect the medication box to the computer over USB.
2. In Arduino IDE, install **Arduino_SensorKit** from Library Manager and upload `SmartMedicationBox1.ino`.
   - For a two-wire, normally-open panel button, connect one lead to D4 signal and the other to GND. The leads can be swapped. Use a Grove breakout/pigtail or jumper leads; do not connect the switch to VCC. Keep the buzzer on D5 and the 0.96-inch SSD1315 OLED on a Grove I2C socket.
   - The sketch uses I2C address `0x3C` with the Sensor Kit library's SSD1306-compatible display driver.
   - Stop the app backend and close Arduino IDE's Serial Monitor before uploading; restart the app after upload.
3. Start the app:

   ```sh
   npm install
   npm start
   ```

The backend automatically connects to one uniquely identified Arduino USB serial port at `9600` baud. It checks at startup and continues checking while the app runs. If multiple Arduino ports are connected, it logs a warning and waits rather than choosing one arbitrarily. No connection or sensor-reading controls appear in the app.

## Button behavior

The panel button uses D4 with the Arduino's internal pull-up resistor, so it reads LOW while pressed and needs no external resistor. The OLED uses a larger bold font and shows “Take the pill” with the current dose number on a second line. It clears and redraws two lines for each screen. The demo starts the kit's buzzer after a 5-second startup delay. Hold the button for 400 ms to confirm a dose; the buzzer chirps, and the next reminder starts after a 3-second pause once the button is released. Repeat for all six doses. Each confirmation increments `buttonPressCount` in the JSON serial frames and marks the next untaken dose on the app's **Today** screen. All six Today checkboxes start unchecked for the demo.

Run `npm test` for the serial protocol tests.
