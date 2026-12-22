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
<img width="622" height="678" alt="image" src="https://github.com/user-attachments/assets/72140f0a-35a3-447a-a216-bb33baf84fca" />
<img width="596" height="746" alt="image" src="https://github.com/user-attachments/assets/1de9bbb0-2043-4c93-81ba-030027454479" />

# OUTPUT GRAPH :
<img width="470" height="438" alt="image" src="https://github.com/user-attachments/assets/96b0b6c7-ae25-4052-839c-f592ff84fad2" />

# RESULT :
The FIR filter was designed using Hamming window .
<img width="650" height="222" alt="image" src="https://github.com/user-attachments/assets/2efeb80f-a3e9-4ff4-a06c-265ffcc08d40" />

