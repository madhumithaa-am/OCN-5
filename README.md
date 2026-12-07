# OCN-5
# Free-Space Optical Communication (FSO) Implementation

## Aim: 
To implement and analyze a free space optical communication link using a laser/LED transmitter and photodiode/APD receiver.

## Apparatus/Software Required:
Python Colab

## Theory:
	FSO uses light beams to transmit data through free space instead of fiber.
	Performance depends on distance, alignment, and atmospheric attenuation.
	Received power decreases exponentially with distance.

## Formula:
Loss=10⋅〖log⁡〗_10 (P_in/P_out )

## 1
## Setup the Transmitter
Info
Prepare the optical source for transmission.
	Use a Laser/LED source
	Mount it on an optical bench
	Ensure stable power supply

## 2
## Align the Optical Path
Warning
Proper alignment ensures maximum received signal.
	Place transmitter and receiver in line of sight
	Adjust using lenses/mirrors if needed
	Minimize beam divergence

## 3
## Connect the Receiver
Setup the photodiode/APD to detect the optical signal.
	Mount detector opposite to transmitter
	Connect to oscilloscope for signal observation
	Record received power

## 4
## Measure Received Power
Collect data at different distances.
Loss = 10 log10(Pin / Pout)
	Vary distance (1 m, 5 m, 10 m, etc.)
	Note received power in µW
	Calculate link loss

## 5
## Plot Graphs
Visualize performance of FSO link.
	Plot Received Power vs Distance
	Observe exponential decay trend
	Compare with theoretical model

## 6
## Conclude Results
Success
Summarize findings of the experiment.
	Reliable communication up to ~10 m indoors
	Loss increases with distance
	Alignment critical for performance

## Sample Output
Graph: Received Power vs Distance (decay curve)
<img width="630" height="467" alt="image" src="https://github.com/user-attachments/assets/0ec8bb24-ddfb-4d3a-b0f2-a5b661798ad4" />
<img width="672" height="466" alt="image" src="https://github.com/user-attachments/assets/2a113e54-2433-4072-ba62-16539939e93a" />
<img width="672" height="461" alt="image" src="https://github.com/user-attachments/assets/448e0d3f-a834-4e14-953f-4d429b7a9996" />

## Python Code
```
import numpy as np
import matplotlib.pyplot as plt

# ==========================================
# FSO COMMUNICATION SIMULATION
# ==========================================

# 1. PARAMETERS
wavelength = 1550          # Signal wavelength (nm)
reference_wavelength = 550 # Reference wavelength (nm)
link_distance = 2          # Link distance (km)
input_power = 0            # Input power (dBm)

# Custom graph style
plt.style.use("ggplot")

# ==========================================
# 2. KRUSE ATMOSPHERIC MODEL
# ==========================================
def kruse_model(visibility):
    if visibility > 50:
        return 1.6
    elif visibility > 6:
        return 1.3
    else:
        return 0.585 * visibility**(1/3) + 0.34

def calculate_loss(visibility, wavelength, distance):
    q = kruse_model(visibility)
    alpha = (3.91 / visibility) * (
        wavelength / reference_wavelength
    )**(-q)
    return 4.343 * alpha * distance

# ==========================================
# 3. GRAPH 1: VISIBILITY VS ATTENUATION
# ==========================================
visibility = np.linspace(0.5, 20, 100)

attenuation = [
    calculate_loss(v, wavelength, link_distance)
    for v in visibility
]

plt.figure(figsize=(9, 5))
plt.plot(
    visibility, attenuation,
    color="blue", linewidth=2.5,
    marker="o", markevery=10,
    label="Atmospheric loss"
)
plt.xlabel("Visibility (km)")
plt.ylabel("Attenuation (dB)")
plt.title("FSO: Visibility Impact")
plt.legend()
plt.grid(True, linestyle="--", alpha=0.6)
plt.tight_layout()
plt.show()

# ==========================================
# 4. GRAPH 2: RAIN RATE VS ATTENUATION
# ==========================================
rain_rate = np.linspace(0, 50, 100)
rain_loss = 1.076 * rain_rate**0.67

plt.figure(figsize=(9, 5))
plt.plot(
    rain_rate, rain_loss,
    color="green", linewidth=3
)
plt.fill_between(
    rain_rate, rain_loss,
    color="limegreen", alpha=0.25
)
plt.xlabel("Rain Rate (mm/hr)")
plt.ylabel("Rain Attenuation (dB/km)")
plt.title("FSO: Rain Attenuation Analysis")
plt.grid(True, alpha=0.5)
plt.tight_layout()
plt.show()

# ==========================================
# 5. GRAPH 3: WAVELENGTH VS ATTENUATION
# ==========================================
wavelength_range = np.linspace(800, 1600, 100)
fixed_visibility = 2

wavelength_loss = [
    calculate_loss(fixed_visibility, wl, link_distance)
    for wl in wavelength_range
]

plt.figure(figsize=(9, 5))
plt.plot(
    wavelength_range, wavelength_loss,
    color="purple", linewidth=3,
    label="Fog condition"
)
plt.scatter(
    [1550],
    [calculate_loss(fixed_visibility, 1550, link_distance)],
    color="red", s=100, label="1550 nm"
)
plt.xlabel("Wavelength (nm)")
plt.ylabel("Attenuation (dB)")
plt.title("FSO: Wavelength Effect Under Fog")
plt.legend()
plt.grid(True, alpha=0.5)
plt.tight_layout()
plt.show()

# ==========================================
# 6. GRAPH 4: RECEIVED POWER VS DISTANCE
# EXTRA ANALYSIS
# ==========================================
distance = np.linspace(0.1, 10, 100)

received_power = [
    input_power - calculate_loss(
        fixed_visibility, wavelength, d
    )
    for d in distance
]

plt.figure(figsize=(9, 5))
plt.plot(
    distance, received_power,
    color="darkorange", linewidth=3,
    label="Received power"
)
plt.xlabel("Distance (km)")
plt.ylabel("Received Power (dBm)")
plt.title("FSO: Received Power vs Distance")
plt.legend()
plt.grid(True, linestyle=":")
plt.tight_layout()
plt.show()

# ==========================================
# 7. DISPLAY NUMERICAL RESULTS
# ==========================================
print("=" * 45)
print("       FSO SIMULATION RESULTS")
print("=" * 45)
print("Wavelength:", wavelength, "nm")
print("Reference wavelength:", reference_wavelength, "nm")
print("Link distance:", link_distance, "km")
print("Input power:", input_power, "dBm")

print("\nAtmospheric attenuation at different visibility values:")

for v in [1, 2, 5, 10, 20]:
    loss = calculate_loss(v, wavelength, link_distance)
    print(
        f"Visibility = {v:2d} km | "
        f"Attenuation = {loss:.4f} dB"
    )

print("\nSimulation completed successfully!")
```


## Output
 <img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/7fbe68e5-5753-403f-8327-70bea531e2c1" />
<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/bfd1a5c0-eeca-4c1f-b524-b8d3f30eeb18" />
<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/95756984-2bf9-4ead-9f88-6aeeadd482bc" />
<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/de313b3b-6ce3-4283-a38e-ccaac8c93283" />
<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/d14357a1-a181-4b40-8679-f9df5c8098f3" />

  
## Result
Hence got the output and it is verified

