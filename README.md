# Parking Tariff Constants
NEXT_HOUR = 15000
FIRST_HOUR = 30000
FREE_MINUTES = 15
DAILY_CAP = 150000

# Accumulator Variables
total_cars = 0
free_cars = 0
total_income = 0

max_fee = -1
max_plate = ""

# Main Loop
while True:

    plate = input("Plate: ").strip()

    # Stop condition
    if plate.lower() == "end":
        break

    # Validate plate
    if plate == "":
        print("Plate cannot be empty!")
        continue

    # Validate parking minutes
    while True:
        try:
            minutes = int(input("parked:Minutes "))

            if minutes > 0:
                break

            print("Minutes must be positive!")

        except ValueError:
            print("Please enter a valid integer!")

    # Calculate parking fee
    if minutes <= FREE_MINUTES:
        fee = 0

    else:
        hours = (minutes + 59) // 60

        fee = FIRST_HOUR + (hours - 1) * NEXT_HOUR

        if fee > DAILY_CAP:
            fee = DAILY_CAP

    # Print car information
    print("Plate:", plate)
    print("Parking time:", minutes)
    print("Fee:", fee, "Toman")

    # Update statistics
    total_cars += 1
    total_income += fee

    if fee == 0:
        free_cars += 1

    # Find maximum fee
    if fee > max_fee:
        max_fee = fee
        max_plate = plate


# Final Report
if total_cars == 0:

    print("No cars were recorded.")

else:

    average_fee = total_income / total_cars

    print("\n========== FINAL REPORT ==========")
    print("Total cars:", total_cars)
    print("Free cars:", free_cars)
    print("Total income:", total_income, "Toman")
    print("Maximum fee:", max_fee, "Toman")
    print("Maximum fee plate:", max_plate)
    print("Average fee:", format(average_fee, ".2f"), "Toman")
    print("==================================")
