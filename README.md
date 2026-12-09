# Design-of-FIR-Filters-using-hanning-window


# AIM: 
          
  To generate design of low pass FIR digital filter using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM 

clc;
clear;
close;

// Input values
M = input('Enter the Odd Filter Length = ');
Wc = input('Enter the Digital Cut off frequency = ');

// Centre value
alpha = (M - 1)/2;

// Ideal LPF impulse response
for n = 1:M
    if (n == alpha + 1) then
        hd(n) = Wc/%pi;
    else
        hd(n) = sin(Wc*((n-1)-alpha)) / (((n-1)-alpha)*%pi);
    end
end

// Hanning Window
for n = 1:M
    W(n) = 0.5 - (0.5*cos((2*%pi*(n-1))/(M-1)));
end

// Windowing process
h = hd .* W;

// Display filter coefficients
disp(h, 'Filter Coefficients are');

// Frequency response
[hzm, fr] = frmag(h, 256);

// Magnitude response
subplot(2,1,1);
plot(2*fr, hzm);
xlabel('Normalized Digital Frequency W');
ylabel('Magnitude');
title('Frequency Response of FIR LPF using Hanning Window');

// Magnitude response in dB
hzm_dB = 20*log10(hzm);

subplot(2,1,2);
plot(2*fr, hzm_dB);
xlabel('Normalized Digital Frequency W');
ylabel('Magnitude in dB');
title('Frequency Response of FIR LPF using Hanning Window');


# OUTPUT
<img width="710" height="577" alt="WhatsApp Image 2026-12-09 at 11 38 50 PM" src="https://github.com/user-attachments/assets/00fa47d8-eb84-4f66-9d2f-5653bbfbff12" />

# RESULT
Thus, the FIR Low-Pass Filter using the Hanning Window was successfully designed and implemented in Scilab.
