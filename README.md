
# Digital-Signal-Processing--FIR-BAND-PASS-FILTER-DESIGN
## AIM:
To generate design of Band Pass FIR digital filter using Window.
## Software Required:
MAT LAB R2012.
## Algorithm:
Step 1: Open MATLAB and Write the program.

Step 2: Read the values of cut off frequency wc.

Step 2: Read the values of Order of the filter N.

Step 3: Find out the desired impulse response of the Band Pass filter Coefficient.

Step 4: Find out the windowing sequence.

Step 5: Plot the magnitude spectrum with x-label and y-label with suitable title.

Step 6: Terminate the program.

## PROGRAM: 
```

clc;
clear all;
close all;

Wc1 = input('Enter the value of Wc1 = ');
Wc2 = input('Enter the value of Wc2 = ');
N = input('Enter the value of N = ');

alpha = (N-1)/2;
n = 0:N-1;
m = n-alpha;

% Band Pass Filter Coefficients
hd = (sin(Wc2*m)-sin(Wc1*m))./(pi*m);
hd(alpha+1) = (Wc2-Wc1)/pi;

% Bartlett Window Sequence
wh = 1-abs(m)/alpha;

% Windowed Filter Coefficients
hn = hd.*wh;

% Magnitude Spectrum
w = 0:0.01:pi;
h = freqz(hn,1,w);

plot(w/pi,abs(h));
xlabel('Normalized Frequency');
ylabel('Magnitude');
title('Magnitude Spectrum of BPF using Bartlett Window');
grid on;

disp('Ideal Filter Coefficients hd = ');
disp(hd);

disp('Bartlett Window wh = ');
disp(wh);

disp('Final Filter Coefficients hn = ');
disp(hn);

```
## OUTPUT:
<img width="562" height="506" alt="dsp_exp_5" src="https://github.com/user-attachments/assets/223e998b-bdaf-46b9-905a-a1ed9c6b2ab2" />

## RESULT:
<img width="1156" height="867" alt="WhatsApp Image 2026-12-19 at 11 11 48 AM" src="https://github.com/user-attachments/assets/6046f048-04f7-4b1f-8a29-effec09d4422" />
