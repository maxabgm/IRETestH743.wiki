
# IRE Test
Test task for Abramov M.A.

## Descriptiion
Implementation of ADC input reading using DMA with 10 KHz sampling and setting of received PWM output averages once every 25 milliseconds (pulse length is proportional to ADC code, maximum ADC value corresponds to maximum pulse duration). As well as the output of 1 second averaged values on the SWD interface to the IDE Keil terminal. The obtained values are displayed in millivolts, the format of the representation in ASCII codes. The project is generated in STM32CubeMX for Keil environment using "LL" libraries for ADC, for the rest of periphery on "HAL".

## Detail
_Board NUCLEO-H743ZI_