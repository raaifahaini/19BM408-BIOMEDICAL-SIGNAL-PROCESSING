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
<img width="527" height="493" alt="image" src="https://github.com/user-attachments/assets/599f54dc-acae-4467-9021-fb757f7d8caa" />
<img width="505" height="581" alt="image" src="https://github.com/user-attachments/assets/647f057d-3452-4e47-adfa-2b732d757ae6" />


# OUTPUT GRAPH :
<img width="457" height="432" alt="image" src="https://github.com/user-attachments/assets/7cff285e-8e11-4382-9a6c-597a37f9e6d5" />

# RESULT :
The FIR filter was designed using Hanning window.
<img width="615" height="305" alt="image" src="https://github.com/user-attachments/assets/f1ed8977-aa4f-4f52-a046-1ee1e24c7d56" />
