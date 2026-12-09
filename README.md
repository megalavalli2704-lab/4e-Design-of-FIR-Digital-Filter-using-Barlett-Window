# FIR-FILTER-DESIGN
# EXP 4e: Design-of-FIR-Digital-Filter-using-Barlett-Window

# AIM 1:  To perform Design-of-LOWPASS FIR-Digital-Filter-using-Barlett-Window using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

        clc ; 
        close ; 
        M=input('Enter the Odd Filter Length ='); 
        Wc=input('Enter the Digital Cut off frequency ='); 
        alpha= (M -1)/2 // Center Value 
        for n = 1:M 
        if (n ==alpha+1) 
        hd(n) = Wc/ %pi ; 
        else 
        hd(n) = sin(Wc *((n -1)-alpha)) /(((n -1)-alpha)*%pi); 
        end 
        end 
        // Bartlett Window 
        for n = 1:M 
        W(n)=1-((2*abs((n-1)-((M-1)/2))/(M-1)); 
        end 
        //Windowing filter coefficients 
        h = hd.*W; 
        disp(h,'Filter Coefficients are') 
        [hzm,fr]= frmag (h,256) ; 
        subplot(2 ,1 ,1) 
        plot(2*fr, hzm) 
        xlabel( ' Normalized Digital Frequency w'); 
        ylabel( 'Magnitude '); 
        title( ' Frequency Response of FIR LPF using Bartlett Window ') 
        hzm_dB = 20* log10 (hzm); 
        subplot (2 ,1 ,2); 
        plot(2*fr , hzm_dB); 
        xlabel( ' Normalized Digital Frequency W' ); 
        ylabel( 'Magnitude in dB'); 
        title('Frequency Response of FIR LPF using Bartlett Window'); 

# CALCULATION:
<img width="864" height="1528" alt="WhatsApp Image 2026-12-08 at 9 56 12 PM (1)" src="https://github.com/user-attachments/assets/9cb9466d-6e3a-4f23-af2b-c1f83e329d63" />

<img width="864" height="1445" alt="WhatsApp Image 2026-12-08 at 9 56 12 PM (2)" src="https://github.com/user-attachments/assets/95490bbd-9631-4ff2-b9af-aeeb6588f7a8" />

<img width="864" height="1517" alt="WhatsApp Image 2026-12-08 at 9 56 13 PM (2)" src="https://github.com/user-attachments/assets/6b49b707-a8b1-4220-a330-b846ca286e99" />

        
# OUTPUT: 

<img width="1599" height="899" alt="e49f204e-2a6a-4156-911a-e623d23e38e1" src="https://github.com/user-attachments/assets/fedc4b52-873a-4fde-a66d-f2b79c06663f" />

# RESULT: 

Thus design of low pass FIR digital filter using-Barlett-Window waveforms were plotted and output was verified.

# AIM 2: To perform DESIGN OF HIGH PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

                clc;
                clear;
                close;
                
                N = 21;               
                wc = %pi / 2;         
                alpha = (N - 1) / 2;  
                
                hd = zeros(1, N);
                for n = 0 : N-1
                    if n == alpha then
                        hd(n+1) = 1 - (wc / %pi);
                    else
                        hd(n+1) = -sin(wc * (n - alpha)) / (%pi * (n - alpha));
                    end
                end
                
                w = zeros(1, N);
                for n = 0 : N-1
                    w(n+1) = 1 - (2 * abs(n - alpha)) / (N - 1);
                end
                
                h = hd .* w;         
                
                [H, w_freq] = frmag(h, 256); 
                
                figure;
                subplot(2, 1, 1);
                plot2d3(0:N-1, h);          
                plot(0:N-1, h, 'ro');       
                xtitle('Impulse Response', 'n', 'h(n)');
                xgrid(1);
                
                subplot(2, 1, 2);
                H_dB = 20 * log10(H);       
                plot(w_freq, H_dB);
                xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
                xgrid(1);

# OUTPUT: 

<img width="1917" height="892" alt="image" src="https://github.com/user-attachments/assets/1a64c050-6dda-4430-a636-005c0abd109a" />


# RESULT: 
Thus design of HIGH pass FIR digital filter using-Barlett-Window waveforms were plotted and output was verified.

# AIM 3: To perform DESIGN OF BAND PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

                clc;
                clear;
                close;
                
                N = 21;               
                wc1 = %pi / 4;        
                wc2 = 3 * %pi / 4;    
                alpha = (N - 1) / 2;  
                
                hd = zeros(1, N);
                for n = 0 : N-1
                    if n == alpha then
                        hd(n+1) = (wc2 - wc1) / %pi;
                    else
                        hd(n+1) = (sin(wc2 * (n - alpha)) - sin(wc1 * (n - alpha))) / (%pi * (n - alpha));
                    end
                end
                
                w = zeros(1, N);
                for n = 0 : N-1
                    w(n+1) = 1 - (2 * abs(n - alpha)) / (N - 1);
                end
                
                h = hd .* w;         
                
                [H, w_freq] = frmag(h, 256); 
                
                figure;
                subplot(2, 1, 1);
                plot2d3(0:N-1, h);          
                plot(0:N-1, h, 'ro');       
                xtitle('Impulse Response', 'n', 'h(n)');
                xgrid(1);
                
                subplot(2, 1, 2);
                H_dB = 20 * log10(H);       
                plot(w_freq, H_dB);
                xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
                xgrid(1);

# OUTPUT: 

<img width="1917" height="893" alt="image" src="https://github.com/user-attachments/assets/5c3be2f2-5a40-451d-bcc4-857984187395" />


# RESULT: 
Thus design of BAND pass FIR digital filter using-Barlettr-Window waveforms were plotted and output was verified.

# AIM 4: To perform DESIGN OF BAND STOP FIR DIGITAL FILTER using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

                clc;
                clear;
                close;
                
                N = 21;               
                wc1 = %pi / 4;        
                wc2 = 3 * %pi / 4;    
                alpha = (N - 1) / 2;  
                
                hd = zeros(1, N);
                for n = 0 : N-1
                    if n == alpha then
                        hd(n+1) = 1 - ((wc2 - wc1) / %pi);
                    else
                        hd(n+1) = (sin(wc1 * (n - alpha)) - sin(wc2 * (n - alpha))) / (%pi * (n - alpha));
                    end
                end
                
                w = zeros(1, N);
                for n = 0 : N-1
                    w(n+1) = 1 - (2 * abs(n - alpha)) / (N - 1);
                end
                
                h = hd .* w;         
                
                [H, w_freq] = frmag(h, 256); 
                
                figure;
                subplot(2, 1, 1);
                plot2d3(0:N-1, h);          
                plot(0:N-1, h, 'ro');       
                xtitle('Impulse Response', 'n', 'h(n)');
                xgrid(1);
                
                subplot(2, 1, 2);
                H_dB = 20 * log10(H);       
                plot(w_freq, H_dB);
                xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
                xgrid(1);

# OUTPUT: 

<img width="1917" height="890" alt="image" src="https://github.com/user-attachments/assets/43930cc9-4a21-483e-bc06-5fb3036461f6" />


# RESULT: 
Thus design of BAND STOP FIR digital filter using-Barlett-Window waveforms were plotted and output was verified.
