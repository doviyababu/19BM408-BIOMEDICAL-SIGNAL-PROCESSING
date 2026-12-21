# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1600" height="1538" alt="WhatsApp Image 2026-12-21 at 8 51 36 PM (2)" src="https://github.com/user-attachments/assets/e34edcdf-cfa0-4ef7-84b4-7d80cb8e8bc6" />
<img width="918" height="1390" alt="WhatsApp Image 2026-12-21 at 8 51 36 PM (1)" src="https://github.com/user-attachments/assets/d4f0ffb3-2d02-497b-8add-52b9dc6722c8" />
<img width="1373" height="815" alt="WhatsApp Image 2026-12-21 at 8 51 36 PM" src="https://github.com/user-attachments/assets/a98d3d40-7eb6-4227-a185-b798711cb8ba" />

# OUTPUT GRAPH :
<img width="1600" height="1139" alt="WhatsApp Image 2026-12-21 at 8 51 35 PM (1)" src="https://github.com/user-attachments/assets/69c7070b-6bc0-4f44-8fac-ce8373b656b1" />

# RESULT :
The FIR filter was designed using Hanning window.
<img width="1469" height="692" alt="WhatsApp Image 2026-12-21 at 8 51 35 PM" src="https://github.com/user-attachments/assets/f07e878f-4f77-48b7-9af4-17c611787ff3" />
