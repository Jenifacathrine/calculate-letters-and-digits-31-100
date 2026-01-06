# calculate-letters-and-digits-31-100
s = input("Input a string: ")
d = l = 0

for c in s:
    if c.isdigit():
        d += 1
    elif c.isalpha():
        l += 1

print("Letters", l)
print("Digits", d)

Input a string: hello123
Letters 5
Digits 3

