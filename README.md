# temprature
temp_celsius = float(input("Enter temperature in °C: "))

if temp_celsius < 15:
    status = "Cold"
elif temp_celsius <= 30:
    status = "Normal"
else:
    status = "Hot"

print(f"Temperature: {temp_celsius}°C")
print(f"Status: {status}")

temp fahrenheit = (temp_celsius * 9/5) + 32
print(f"Temperature in °F: {temp_fahrenheit}°F")

