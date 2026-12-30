# EXPT-3-SSB-SC-AM-MODULATOR-AND-DEMODULATOR
Simulation of SSB-SC AM modulator and demodulator using SCILAB. Demonstrates the generation of a Single Sideband Suppressed Carrier signal by selecting one sideband and recovering the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
SSB-SC-AM MODULATOR AND DEMODULATOR  
To write a program to perform SSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: The baseband signal that will be modulated. 
 Carrier Signal: A high-frequency signal used for modulation. 
 Analytic Signal: Constructed using the Hilbert transform to get the in-phase and 
quadrature components. 
3. SSBSC Modulation: 
 Modulated Signal: Create the SSBSC signal using the in-phase and quadrature 
components, modulated by the carrier. 
4. SSBSC Demodulation: 
 Mixing: Multiply the SSBSC signal with the carrier to retrieve the message signal. 
 Low-pass Filtering: Apply a low-pass filter to remove high-frequency components 
and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, SSBSC modulated signal, and the recovered signal after 
demodulation. 
# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 

CODE:
am = 15;
fm = 300;
ac = 30;
fc = 3000;
fs =30000;
t = 0:1/fs:2/fm;
em1 = am * cos(1.57-(2 * %pi * fm * t));
em2 = am * cos(2 * %pi * fm * t);
ec1 = ac * cos(1.57-(2 * %pi * fc * t));
ec2 = ac * cos(2 * %pi * fc * t);
subplot(4,1,1);
plot(t, em1);
title("Message Signal");
xlabel("Time (s)");
ylabel("Amplitude");
subplot(4,1,2);
plot(t, ec1);
title("Carrier Signal");
xlabel("Time (s)");
ylabel("Amplitude");
dsb1 = em1 .* ec1;
dsb2 = em2 .* ec2;
lsb = dsb1 - dsb2;
subplot(4,1,3);
plot(t, lsb);
title("SSB-SC Lower Sideband (LSB)");

# TABULATION 
<img width="1596" height="1080" alt="WhatsApp Image 2026-12-29 at 6 57 50 PM" src="https://github.com/user-attachments/assets/954fa77f-849f-4e8d-91d5-eaeaf66cb67b" />



# CALCULATION 
<img width="1080" height="1432" alt="WhatsApp Image 2026-12-29 at 6 58 36 PM" src="https://github.com/user-attachments/assets/05d4e574-20ea-435a-a6e2-4eb1c7a66d47" />

<img width="1460" height="1600" alt="WhatsApp Image 2026-12-29 at 6 58 36 PM (1)" src="https://github.com/user-attachments/assets/8446a07e-e6a3-4059-9922-c19c9c979a5e" />




# MODEL GRAPH 

<img width="1599" height="899" alt="WhatsApp Image 2026-12-29 at 6 58 36 PM (2)" src="https://github.com/user-attachments/assets/703acb16-6e0b-4ab7-88a9-334207eff0dd" />

MARK SPLIT-UP:
<img width="1599" height="899" alt="WhatsApp Image 2026-12-30 at 2 29 37 PM" src="https://github.com/user-attachments/assets/e94dddd1-8f8a-47ec-a291-a7d666983df9" />




# RESULT
Thus the SSB-SC modulated signal was successfully generated using scilab
