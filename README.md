About the Project
This project is a complete implementation that includes almost all entities, based on the documentation provided directly to us by the exclusive importer.

Important Note Regarding the BMS:
The inverter does not expose voltage, current, and power readings directly from the BMS to Modbus. The addresses assigned to these parameters return duplicated readings from the inverter's own registers. Aside from this one exception, everything works perfectly.

Hardware Information:
This implementation was developed and tested on the Waveshare ESP board (SKU 31154).
If you plan to use a different ESP board, you must configure the pins yourself. You will need to properly assign your own RX and TX pins according to the specifications of your specific hardware.
