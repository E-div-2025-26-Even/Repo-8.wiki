BATTERY SIZING AND MOTOR SIZING CALCULATIONS

1. Total Volume of Model

From the volume calculations,

V = 0.0012956 m³

2. Estimation of Model Mass

Assuming the model is fabricated using acrylic/MDF material with an average density of 700 kg/m³,

Mass = Density × Volume

M = 700 × 0.0012956

M = 0.907 kg

Therefore,

Mass of structure ≈ 0.90 kg

Additional components:

Motor = 0.20 kg
Electronics = 0.15 kg
Fasteners and wiring = 0.05 kg
Additional load = 0.30 kg

Total mass,

Mtotal = 0.90 + 0.20 + 0.15 + 0.05 + 0.30

Mtotal = 1.60 kg

Considering a safety factor of 1.5,

Mdesign = 1.60 × 1.5

Mdesign = 2.40 kg

Hence,

Design Mass = 2.40 kg

------------------------------------------------------------

3. Motor Torque Calculation

The cradle rotates about a shaft.

Distance of centre of gravity from shaft,

r = 0.10 m

Rocking angle,

θ = 15°

Torque required,

T = M × g × r × sinθ

Where,

M = 2.40 kg
g = 9.81 m/s²
r = 0.10 m
θ = 15°

T = 2.40 × 9.81 × 0.10 × sin15°

T = 2.40 × 9.81 × 0.10 × 0.2588

T = 0.609 Nm

Considering 30% additional torque for friction and starting load,

Trequired = 0.609 × 1.30

Trequired = 0.792 Nm

Therefore,

Required Torque ≈ 0.80 Nm

------------------------------------------------------------

4. Motor Speed Requirement

The selected motor speed is

N = 45 RPM

Angular velocity,

ω = (2πN)/60

ω = (2π × 45)/60

ω = 4.712 rad/s

------------------------------------------------------------

5. Motor Power Calculation

Power required,

P = T × ω

P = 0.80 × 4.712

P = 3.77 W

Considering motor efficiency of 70%,

Motor Power = 3.77 / 0.70

Motor Power = 5.39 W

Therefore,

Required Motor Power ≈ 5.5 W

------------------------------------------------------------

6. Motor Current Calculation

Assuming a 12 V DC geared motor,

I = P / V

I = 5.5 / 12

I = 0.458 A

Starting current is approximately twice the running current,

Istart = 2 × 0.458

Istart = 0.916 A

Hence, a motor with a current rating of 1 A is selected.

Selected Motor:

12 V DC Geared Motor
Speed = 45 RPM
Current Rating = 1 A

------------------------------------------------------------

7. Verification of Selected Motor

Available motor torque,

Tmotor = (60 × P)/(2πN)

Tmotor = (60 × 5.5)/(2π × 45)

Tmotor = 1.17 Nm

Available Motor Torque = 1.17 Nm

Required Torque = 0.80 Nm

Since,

1.17 Nm > 0.80 Nm

The selected 45 RPM geared motor is sufficient to drive the cradle safely.

------------------------------------------------------------

8. Battery Sizing Calculation

Motor current,

Im = 0.46 A

Electronics current consumption:

Arduino = 0.05 A
Relay Module = 0.07 A
Sensors = 0.03 A

Total electronics current,

Ie = 0.15 A

Total current,

Itotal = Im + Ie

Itotal = 0.46 + 0.15

Itotal = 0.61 A

------------------------------------------------------------

9. Battery Capacity Requirement

For 8 hours of operation,

Battery Capacity = Itotal × Time

Capacity = 0.61 × 8

Capacity = 4.88 Ah

Applying a safety factor of 1.3,

Required Capacity = 4.88 × 1.3

Required Capacity = 6.34 Ah

Therefore,

Required Battery Capacity ≈ 6.5 Ah

------------------------------------------------------------

10. Battery Selection

Selected Battery:

Voltage = 12 V
Capacity = 7 Ah

Battery Energy,

E = V × Ah

E = 12 × 7

E = 84 Wh

Expected operating time,

Runtime = 84 / (12 × 0.61)

Runtime = 11.5 hours

------------------------------------------------------------

FINAL DESIGN SPECIFICATIONS

Total Volume = 0.0012956 m³
Estimated Structure Mass = 0.90 kg
Design Mass = 2.40 kg
Required Torque = 0.80 Nm
Motor Speed = 45 RPM
Required Motor Power = 5.5 W
Selected Motor = 12 V, 45 RPM DC Geared Motor
Available Motor Torque = 1.17 Nm
Total Current Consumption = 0.61 A
Required Battery Capacity = 6.34 Ah
Selected Battery = 12 V, 7 Ah
Expected Backup Time = 11.5 hours

Conclusion:
Based on the calculated volume and estimated design load, a 12 V, 45 RPM DC geared motor capable of producing 1.17 Nm torque is adequate for the cradle mechanism. A 12 V, 7 Ah rechargeable battery provides sufficient power for continuous operation with an estimated backup duration of approximately 11.5 hours.