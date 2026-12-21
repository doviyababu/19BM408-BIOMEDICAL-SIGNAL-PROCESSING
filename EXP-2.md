# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="1204" height="1600" alt="WhatsApp Image 2026-12-21 at 8 36 05 PM (2)" src="https://github.com/user-attachments/assets/5118c0d3-1ba2-47da-9819-9ae4da54700e" />
<img width="1201" height="1600" alt="WhatsApp Image 2026-12-21 at 8 36 05 PM" src="https://github.com/user-attachments/assets/0e4608ec-ba7e-4792-a997-9a5c27c377d4" />

# OUTPUT GRAPH :
<img width="918" height="1403" alt="WhatsApp Image 2026-12-21 at 8 36 05 PM (1)" src="https://github.com/user-attachments/assets/0671b23c-99b8-4dff-a3f3-c34f57c1a370" />

# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.
<img width="1534" height="918" alt="WhatsApp Image 2026-12-21 at 8 36 04 PM" src="https://github.com/user-attachments/assets/e0dde890-2bf5-4055-9e10-8dfb829a1139" />



