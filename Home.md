Welcome to the electroporator wiki!

**First, please build and use the circuit board at your own risk.**
**High voltage is very dangerous!**

This is designed for electroporation of cells.

# Basic function of each board
1.  **Arduino Due**
    - This generates main pulse sequence and constant voltage from two analog ports.

1. Switch and LED board
    - This start the program on Arduino Due and show when the pulse sequence starts.

1. OpAmp board
    - This calculates subtraction between two analog outputs from Arduino pre-amplifies the pulse sequence in order to use APEX PA92 range at most.
 
1. Power OpAmp APEX PA92 on EK16 kit.
    - Amplifying the sequence for electroplating cuvette.