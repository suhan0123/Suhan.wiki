# Clock Skew
* Clock skew refers to the phenomenon where the arrival times of clock signals at different stages of the pipeline are not synchronized perfectly. This can lead to timing problems and can affect the overall performance and correctness of the pipeline.
* Clock skew occurs due to several factors, including the physical limitations of the clock distribution network, variations in wire lengths, temperature effects, and manufacturing process variations. These factors can cause the clock signal to arrive at different pipeline stages at slightly different times, even though they are all driven by the same clock source.

![Screenshot_2023-05-17_095707-removebg-preview](https://github.com/suhan0123/Suhan/assets/92175857/184175cc-6fdd-4a66-9e47-01446f4e49d1)

![Screenshot_2023-05-17_095607-removebg-preview](https://github.com/suhan0123/Suhan/assets/92175857/deaf3beb-55c6-42df-8f75-01e97cf59190)

* As it can be seen in the above waveform, although the same clock is given to launch flip-flop and capture flip-flop because of path delay clock signal to launch flip-flop arrives first then after some delay clock signal arrives to capture flip-flop. This is example for positive skew.
* Positive clock skew occurs when the clock signals reach different parts of the circuit later than the reference clock signal. In other words, the arrival times of the clock signals are delayed or lagging compared to the reference clock. This can be caused by factors such as longer wire lengths or slower propagation delays in certain paths.
* Negative clock skew, on the other hand, occurs when the clock signals reach different parts of the circuit earlier than the reference clock signal. The arrival times of the clock signals are advanced or leading compared to the reference clock. Negative clock skew can be caused by factors such as shorter wire lengths or faster propagation delays in certain paths.  

## Effect of clock skew
1. Lack of predictability of the clock edge arrival.
2. Setup and hold check violation.
> T<sub>FF</sub>+T<sub>comb</sub> < T<sub>cycle</sub>-T<sub>setup</sub>+T<sub>skew</sub>
* As it can be seen in above equation positive clock skew helps the setup time.
> T<sub>FF</sub>+T<sub>comb</sub> > T<sub>hold</sub>+T<sub>skew</sub>
* As it can seen in the above equation positive skew is not good for hold time.

Zero clock skew may not be always desired in a chip, because millions of sequential elements switching simultaneously may create a hotspot which may cause the chip to break down. 






