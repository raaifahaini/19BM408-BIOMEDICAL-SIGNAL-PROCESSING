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
<img width="457" height="611" alt="image" src="https://github.com/user-attachments/assets/fd9978b1-e9d2-42b1-b185-616d09149554" />
<img width="562" height="497" alt="image" src="https://github.com/user-attachments/assets/658cb994-cc20-4c56-981f-74eb81e070d6" />



# OUTPUT GRAPH :
<img width="315" height="331" alt="image" src="https://github.com/user-attachments/assets/1b87a8dc-4f97-4060-adda-910ec39da98c" />

<img width="252" height="322" alt="image" src="https://github.com/user-attachments/assets/673dc66f-4571-4242-8c27-77ea105584e8" />




# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.
<img width="507" height="227" alt="image" src="https://github.com/user-attachments/assets/6e3cf896-7f4a-4fe5-a8d7-c02a52d7156a" />




