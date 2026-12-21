# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1600" height="1503" alt="WhatsApp Image 2026-12-21 at 8 46 10 PM" src="https://github.com/user-attachments/assets/b6cd1357-6648-4006-add9-4c1d1c46986b" />
<img width="903" height="1339" alt="WhatsApp Image 2026-12-21 at 8 46 11 PM" src="https://github.com/user-attachments/assets/c649a9b6-f93a-4a91-b469-233984529fa6" />

# OUTPUT GRAPH :
<img width="1600" height="1504" alt="WhatsApp Image 2026-12-21 at 8 46 10 PM (2)" src="https://github.com/user-attachments/assets/4877808d-d01c-4b01-be0c-0d602f42cd40" />


# RESULT :
The FIR filter was designed using Rectangular window.
<img width="1436" height="381" alt="WhatsApp Image 2026-12-21 at 8 46 10 PM (1)" src="https://github.com/user-attachments/assets/20066422-b097-496e-8739-568a175bf17a" />
