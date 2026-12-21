# DIF–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
 
# Aim :
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Frequency (DIF) algorithm using MATLAB.
  
# Apparatus / Software Required :
Computer / Laptop

MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Frequency (DIF) FFT:
	The frequency components are split first
	The input signal is combined initially
	Decimation happens in the frequency domain
	Butterfly operations start with larger blocks and proceed to smaller blocks
The Radix-2 DIF FFT requires the signal length to be a power of 2:

N=2^m

Key Difference from DIT:

DIT → decimation in time, bit-reversed input
  
DIF → decimation in frequency, bit-reversed output

 Key Features of DIF-FFT:
 
Decimation is done in frequency domain

Input is in natural order

Output is in bit-reversed order

FFT computation is done in log₂N stages

Twiddle factors are applied after subtraction

#  Algorithm :
1)Start the program

2)Define a discrete-time signal with length N=2^m

3)Perform FFT using Radix-2 DIF method

4)Compute the magnitude spectrum

5)Plot the FFT output

6)Stop the program

# MATLAB CODE :

<img width="1483" height="827" alt="WhatsApp Image 2026-12-21 at 8 39 12 PM (1)" src="https://github.com/user-attachments/assets/40d9e2ac-423b-465e-9de1-051875dbe7b6" />
<img width="918" height="1479" alt="WhatsApp Image 2026-12-21 at 8 39 12 PM" src="https://github.com/user-attachments/assets/3e0372fd-9acf-4a73-ab6b-18f23929a0f1" />
<img width="1600" height="720" alt="WhatsApp Image 2026-12-21 at 8 39 11 PM (2)" src="https://github.com/user-attachments/assets/5ecc653b-40f4-4621-8cb3-65be14d5fed6" />

# OUTPUT GRAPH :
<img width="1284" height="918" alt="WhatsApp Image 2026-12-21 at 8 39 11 PM (1)" src="https://github.com/user-attachments/assets/436fcfcc-026c-48c0-919e-1c04b3bb1265" />

# RESULT :
Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Frequency (DIF) FFT algorithm in MATLAB.
<img width="1520" height="918" alt="WhatsApp Image 2026-12-21 at 8 39 11 PM" src="https://github.com/user-attachments/assets/486177c1-4f1d-4a0e-acb9-b6107e0d6a75" />

