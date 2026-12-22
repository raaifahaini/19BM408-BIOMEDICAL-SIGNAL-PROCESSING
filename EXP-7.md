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
<img width="503" height="706" alt="image" src="https://github.com/user-attachments/assets/129d1eaa-d6bf-4939-8796-a0cdef40268e" />

# OUTPUT GRAPH :
<img width="331" height="341" alt="image" src="https://github.com/user-attachments/assets/a2a96863-874d-43c1-87cb-1eb16143b1fa" />

# RESULT :
The FIR filter was designed using Rectangular window.
<img width="496" height="107" alt="image" src="https://github.com/user-attachments/assets/72d9d49c-4993-4f13-96e2-188b242efa43" />
