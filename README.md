# EXPT 1: Computation-of-DFT-using-direct-method

## AIM
To perform and verify DFT using direct method by SCILAB.
## APPARATUS REQUIRED
PC installed with SCILAB
## PROGRAM 

clc;
clear;
close;

// Input sequence
xn = [1, 2, 3, 4, 4, 3, 2, 1];

n1 = 0:1:length(xn)-1;

// Plot input sequence
subplot(2,2,1);
plot2d3(n1, xn);
xlabel("Time (n)");
ylabel("Amplitude");
title("Input Sequence");
xgrid();

// FFT calculation
xk = fft(xn);

k1 = 0:1:length(xk)-1;

// Magnitude spectrum
magnitude = abs(xk);

subplot(2,2,2);
plot2d3(k1, magnitude);
xlabel("Frequency (k)");
ylabel("Magnitude (Gain)");
title("Magnitude Spectrum");
xgrid();

// Phase spectrum
angle = atan(imag(xk), real(xk));

subplot(2,2,3);
plot2d3(k1, angle);
xlabel("Frequency (k)");
ylabel("Phase (Radians)");
title("Phase Spectrum");
xgrid();

// Inverse FFT
y = ifft(xk);

n2 = 0:1:length(y)-1;

subplot(2,2,4);
plot2d3(n2, real(y));
xlabel("Time (n)");
ylabel("Amplitude");
title("Inverse FFT of X(k)");
xgrid();


## CALCULATI
<img width="871" height="1280" alt="image" src="https://github.com/user-attachments/assets/291a2662-4b0f-44a8-a11d-c909b318edce" />
<img width="745" height="1280" alt="image" src="https://github.com/user-attachments/assets/9a204377-0810-4108-a78a-e3965827aa70" />
<img width="752" height="1280" alt="image" src="https://github.com/user-attachments/assets/aff27981-6447-49ba-be6d-058a01c44864" />
<img width="858" height="1280" alt="image" src="https://github.com/user-attachments/assets/59467c97-d433-4fd1-a0c8-98e11f9581a3" />

## SAMPLE OUTPUT:
<img width="1280" height="1273" alt="image" src="https://github.com/user-attachments/assets/57885b51-ab63-485f-a2b8-62180057647d" />




## RESULT:
Thus,  DFT using direct method for two given sequences were performed and its result was verified.

