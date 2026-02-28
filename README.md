# python-practice
# Python Arrays Using List

# Create an array
numbers = [10, 20, 30, 40, 50]

# Access elements
print("First element:", numbers[0])

# Add element
numbers.append(60)
print("After append:", numbers)

# Remove element
numbers.remove(30)
print("After remove:", numbers)

# Loop through array
print("All elements:")
for num in numbers:
    print(num)

# Find length
print("Length of array:", len(numbers))

# Find maximum and minimum
print("Maximum:", max(numbers))
print("Minimum:", min(numbers))
