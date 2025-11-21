# Project: Temperature Threshold Sensor
This circuit uses a thermistor to measure ambient temperature and triggers an LED output when temperature exceeds a configurable threshold. The system demonstrates analog signal processing using discrete BJT amplification and op-amp comparison.

## Circuit Design
The system consists of three main stages:
1. Sensor Stage: NTC thermistor in voltage divider configuration (10kΩ at 25°C)
2. Amplification Stage: BJT amplifier with ~19x voltage gain (100mV → 1.9V)
3. Comparison Stage: Op-amp comparator with reference voltage to drive LED output

## Simulation & Testing
The circuit was designed and validated using LTSpice. All simulations confirmed operation within component specifications. Hardware testing verified the amplifier output and LED triggering behavior matched simulation predictions.
## References
- [Mouser Electronics - Component sourcing](https://www.mouser.com/)
- [Texas Instruments - Temperature Sensing with NTC - Design reference](https://www.ti.com/lit/an/sboa323a/sboa323a.pdf)
- [How To Electronics - Temperature to Voltage Converter](https://how2electronics.com/temperature-to-voltage-converter-using-thermistor-741/)
