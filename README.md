# EXPT 1b: Computation-of-DFT-using-FFT-ALGORITHM

## AIM
To perform and verify DFT using FFT-ALGORITHM by SCILAB.
## APPARATUS REQUIRED
PC installed with SCILAB
## PROGRAM 
clc; clear; close;

x = [2 2 2 2 1 1 1 1];

N = 8; bits = log2(N);

Xr = zeros(1,N);

for n = 0:N-1 r = 0; temp = n;

for b = 1:bits
    r = 2*r + modulo(temp,2);
    temp = floor(temp/2);
end

Xr(r+1) = x(n+1);
end

disp("Original Input Sequence:"); disp(x);

disp("Bit Reversed Sequence:"); disp(Xr);

Xstage = zeros(4,N); Xstage(1,:) = Xr;

for s = 1:3

m = 2^s;
half = m/2;

Xnew = zeros(1,N);

for k = 0:m:N-1

    for j = 0:half-1

        i1 = k+j+1;
        i2 = k+j+half+1;

        W = exp(-%i*2*%pi*j/m);

        a = Xr(i1);
        b = Xr(i2)*W;

        Xnew(i1) = a+b;
        Xnew(i2) = a-b;

    end
end

Xr = Xnew;
Xstage(s+1,:) = Xr;

disp("Stage Output:");
disp(Xr);
end

disp("Final DIT-FFT Output:"); disp(Xr);

disp("Built-in FFT Verification:"); disp(fft(x));

scf(1); clf();

plot2d(0,0,rect=[-0.5,0;3.5,9]);

a = gca(); a.axes_visible = ["off","off"];

xstring(0.8,8.7,"8-Point DIT-FFT Butterfly Diagram");

labels = ["Input","Stage 1","Stage 2","Stage 3"];

for c = 1:4 xstring(c-1,8.2,labels(c)); end

for s = 1:3

m = 2^s;
half = m/2;

for k = 0:m:N-1

    for j = 0:half-1

        i1 = k+j+1;
        i2 = k+j+half+1;

        y1 = N-i1+1;
        y2 = N-i2+1;

        xpoly([s-1 s],[y1 y1],"lines");
        xpoly([s-1 s],[y1 y2],"lines");
        xpoly([s-1 s],[y2 y1],"lines");
        xpoly([s-1 s],[y2 y2],"lines");

    end
end
end

for c = 1:4

for n = 1:N

    y = N-n+1;

    value = string(Xstage(c,n));

    xstring(c-1,y,value);

end
end

xtitle("8-Point DIT-FFT Butterfly Diagram");



### CALCULATIONS:
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/185f6ace-4ed1-4b89-bbae-1f28f9b64f31" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/3bcf7d84-0dea-43e8-b496-7a18343ba808" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/adc26131-6aec-4029-ac35-30d48586d592" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/94cfe006-de43-4b77-9a81-94726110e306" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/b06e43d1-211f-434f-a366-68f53f997c1f" />



### SAMPLE OUTPUT:
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/79c39dc1-7927-4534-9ab5-9acfe61d9188" />





## RESULT:
Thus,  DFT using FFT-ALGORITHM for two given sequences were performed and its result was verified.

