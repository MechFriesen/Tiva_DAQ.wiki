Welcome to the Tiva_DAQ wiki!
# Project Goals
This project is for developing a DAQ program for the TI Tiva C TM4C123G development board. The basic functionality is to log data from the analog channels to an SD card. This basic code may be modified in future to have more advanced features (onboard signal processing, communication, wider measurement configurability).

## Phase 1
The goal is to log data from the analog channels to an SD card. Currently it is structured as such:
1. Board is connected via USB (ICDI port on board) to a PC and a serial connection is set up. The user sets the date, time, number of samples per day, when to sample, and sample rate.
2. When the user says to start logging, the logger goes into hibernate until there is an RTC match interrupt at the first sample time that the user determined. This interrupt tells the processor to exit hibernate mode and begin the logging sequence by configuring the ADC channels and a timer.
3. The timer generates an interrupt at the user determined sample rate. The timer interrupt handler reads the ADC values and the time from the RTC and outputs them over the serial connection. The serial output will be changed to save to an SD card.

# Useful Terminology/Convention
Working definitions of some ambiguous terminology
* Sample - Refers to a set of measurements. A waveform is a sample and is made up of multiple measurements.
* Sample Rate / Sample Frequency - measurements/second for a given sample.
* Measurement - Always a single data point.