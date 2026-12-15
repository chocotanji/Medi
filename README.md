# Medi medication box

The Arduino's confirmation button marks the next untaken dose on the app's **Today** screen. No sensor readings or connection controls are shown in the app.

## Setup

1. Connect the medication box to the computer over USB.
2. In Arduino IDE, install **Arduino_SensorKit** from Library Manager and upload `SmartMedicationBox1.ino`.
   - For a two-wire, normally-open panel button, connect one lead to D4 signal and the other to GND. The leads can be swapped. Use a Grove breakout/pigtail or jumper leads; do not connect the switch to VCC. Keep the buzzer on D5 and the 0.96-inch SSD1315 OLED on a Grove I2C socket.
   - The sketch scans OLED I2C addresses `0x3C` and `0x3D`, using the Sensor Kit library's SSD1306-compatible driver at 100 kHz.
   - Stop the app backend and close Arduino IDE's Serial Monitor before uploading; restart the app after upload.
3. Start the app:

   ```sh
   npm install
   npm start
   ```

The backend automatically connects to one uniquely identified Arduino USB serial port at `9600` baud. It checks at startup and continues checking while the app runs. If multiple Arduino ports are connected, it logs a warning and waits rather than choosing one arbitrarily. The medication picker queries Health Canada's Drug Product Database after two or more characters are entered, and falls back to the built-in list if the service is unavailable. No connection or sensor-reading controls appear in the app.

## Button behavior

The panel button uses D4 with the Arduino's internal pull-up resistor, so it reads LOW while pressed and needs no external resistor. Press and hold the button once for about a quarter second (250 ms total, including the 40 ms debounce) to confirm a dose; a double press is not required. The buzzer chirps, the app receives the confirmation, and the OLED counts down 3, 2, 1. When the countdown ends, the next reminder starts automatically; the OLED shows its date/time from the app's demo schedule (`05 OCT, 9AM`, `05 OCT, 12PM`, or `05 OCT, 6PM`), followed by `TAKE 1`, `TABLET OF`, and the medication name, without a dose counter. Each time appears for two doses in the app's order: Sertraline, then Concerta. After confirmation, the OLED still shows `DOSE X CONFIRMED` during the countdown. Release the button and press and hold it again to confirm that dose. Repeat through all six doses; the final confirmation shows the completion screen and stops the buzzer. The OLED shows the current dose and confirmation state when it responds at `0x3C` or `0x3D`. If neither address responds, the sketch skips OLED writes so button and app feedback continue, and reports the missing display over serial. Each confirmation increments `buttonPressCount` in the JSON serial frames and marks the next untaken dose on the app's **Today** screen. All six Today checkboxes start unchecked for the demo.

Run `npm test` for the serial protocol tests.
