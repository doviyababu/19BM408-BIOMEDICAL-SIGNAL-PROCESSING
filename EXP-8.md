# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1186" height="1600" alt="WhatsApp Image 2026-12-21 at 8 48 38 PM (2)" src="https://github.com/user-attachments/assets/fcf1b89f-225e-4420-8691-d1651f105aef" />
<img width="1511" height="1600" alt="WhatsApp Image 2026-12-21 at 8 48 38 PM (1)" src="https://github.com/user-attachments/assets/7c9bf547-0862-4ff1-bc9e-d7b1978f7878" />

# OUTPUT GRAPH :
<img width="1494" height="1600" alt="WhatsApp Image 2026-12-21 at 8 48 38 PM" src="https://github.com/user-attachments/assets/10a72d52-a1c5-4fa6-8ec4-70010789373c" />

# RESULT :
The FIR filter was designed using Hamming window .
<img width="1543" height="673" alt="WhatsApp Image 2026-12-21 at 8 48 37 PM" src="https://github.com/user-attachments/assets/5ae7c5a9-38c5-4e97-b265-0b8bc33805fc" />

