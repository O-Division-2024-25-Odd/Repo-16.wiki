
# MOTOR SELCTION
## For the top gripper :
V = L * W * T
V = 10 * 0.7 * 0.5
V = 3.5 m^3

M = (p * V) * 2
M = (1.18 g/cm^3 * 3.5 m^3) * 2
M = 4.13 g * 2
M = 8.26 g

V = L * W * T * 2
V = (π * R^2) * 0.4 * 2
V = 3.142 * (1.5) * 0.4 * 2
V = 2.827 * 2
V = 5.6556 m^3

M = (P * V)
M = (1.18 g/cm^3 * 5.6556 m^3)
M = 6.67360 g

M_total = 0.00826 g + 0.00667360 Kg
M_total = 0.0149336 Kg

F = u * M_total * g
F = 0.577 * 0.0149336 * 10
F = 0.0086166 N

T = F * r
T = 0.0086166 * 10
T = 0.08616 N-m

T_max = T * FOS
T_max = 0.08616 * 1.5 = 0.129250 N-m (1.2 Kg-m)


## For the TOP adjusting :
V = L * W * T
V = 5 * 4 * 0.5
V = 10 m^3

M = (p * V)
M = (1.18 * 10 m^3)
M = 11.8 g

M_total = 11.8 g + 10.6 g (gripper servo) + 14.9336
M_total = 0.0373336 Kg

F = u * M_total * g
F = 0.0211 N

T = F * r
T = 0.0211 * 10
T = 0.21 N-m

T_max = T * FOS
T_max = 0.21 * 1.5
T_max = 0.3166 N-m (3.16 Kg-m)


## For the secondary arm :
V = L * W * T
V = 16 * 3 * 0.5
V = 24 m^3

M = (p * V)
M = 1.18 * 24
M = 28.32 g

M_total = 28.32 + 37.336 + 10.36
M_total = 0.07606 g

F = u * M_total * g
F = 0.577 * 0.07606 * 9.8
F = 0.0429 N

T = F * r
T = 0.0429 * 10
T = 0.429 N-m

T_max = T * FOS
T_max = 0.429 * 1.5
T_max = 0.643 N-m (6.43 Kg-m)

     	
## For Primary Arm:
V = L * W * T
V = 16 * 3 * 0.5
V = 24 m^3

M = (p * V)
M = 1.18 * 24
M = 28.32 g

M_total = 28.32 + 76.06 + 55 g
M_total = 0.15938 Kg

F = u * M_total * g
F = 0.577 * 0.15938 * 9.8
F = 0.90 N

T = F * r
T = 0.90 * 1
T = 0.90 N-m

T_max = T * FOS
T_max = 0.90 * 1.5
T_max = 1.35 N-m (13.5 Kg-m)

## For the Base:
V = 2 * π * R * H
V = 2 * 3.142 * 10 * 0.3
V = 18.852 m^3

M = (p * V)
M = (1.18 * 18.852)
M = 22.2 g

M_total = 22.2 + 159.38 g + 55 g
M_total = 0.236 Kg

F = u * M_total * g
F = 0.577 * 0.236 * 9.8
F = 1.338 N

T = F * r
T = 1.338 * 1
T = 1.338 N-m

T_max = T * FOS
T_max = 1.338 * 1.5
T_max = 2.007 N-m (20.07 Kg-m)




## For vertical conveyer
Radius of pulley = 5 cm
Driver pulley radius = 0.5 cm
Driven pulley radius = 5 cm
Force on load: F_load = 0.98 N
Efficiency (η) = 0.90

Load Torque:
T_load = F_load × Radius of pulley
T_load = 0.98 × 5 = 4.9 Nm

Motor Torque calculation:
T_motor = T_load × (r_driven / r_driver)
T_motor = 4.9 × (5 / 0.5) = 49 Nm

Efficiency:
T_motor = T_motor / η
T_motor = 49 / 0.90 = 54.444 Nm

T_max = T_motor × FOS
T_max = 54.444 × 1.5 = 81.665 Nm


## For Conveyer belt:
Radius of nylon rod (r_Rod) = 1.4 cm
Driver nylon rod radius (r_Driver) = 0.6 cm
Driven nylon rod radius (r_Driven) = 1.4 cm
Force on load: F_load = 0.98 N
Efficiency (η) = 0.90

Load Torque:
T_load = F_load × Radius of nylon rod
T_load = 0.98 × 1.4 = 1.372 Nm

Motor Torque calculation:
T_motor = T_load × (r_Driven / r_Driver)
T_motor = 1.372 × (1.4 / 0.6) = 3.2013 Nm

Efficiency:
T_motor = T_motor / η
T_motor = 3.2013 / 0.90 = 3.557 Nm

T_max = T_motor × FOS
T_max = 3.557 × 1.5 = 5.3355 Nm


Motor Selection:
 * Base Rotation: MG995 servo (Stall Torque: 10 kg-cm) is sufficient.

 * Primary Arm Rotation: MG995 servo (Stall Torque: 10 kg-cm) is sufficient.

 * Secondary Arm Rotation: MG995 servo (Stall Torque: 10 kg-cm) is sufficient.

 * Gripper Rotation: 9g servo (Stall Torque: 1.8 kg-cm) should be sufficient for most gripping tasks.


# ADAPTER SELECTION
## For the 5V Servos:
Voltage: 5V

Current: At least 2A

Adapter: 5V 2A power adapter

## For the 12V DC Motors:
Voltage: 12V

Current: At least 2A

Adapter: 12V 2A power adapter
