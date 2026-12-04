# Lab-Exercise---9---RSA-Algorithm
## Aim

To implement the RSA (Rivest–Shamir–Adleman) algorithm for encryption and decryption of a given message using public and private keys.

## Procedure 

1. Start the program.
2. Select two distinct prime numbers, p and q.
3. Calculate the modulus using the formula:
4. Calculate Euler's Totient function:
5. Choose an integer e such that.
6. Calculate the private key d using:
7. Generate the public key as (e, n).
8. Generate the private key as (d, n).
9. Enter the plaintext message.
10. Encrypt the plaintext using the public key

## program
```
# RSA Algorithm in Python

# Step 1: Select two prime numbers
p = 3
q = 11

# Step 2: Calculate n
n = p * q

# Step 3: Calculate Euler's Totient
phi = (p - 1) * (q - 1)

# Step 4: Select public key
e = 3

# Step 5: Calculate private key
d = 7

# Display keys
print("Public Key:", (e, n))
print("Private Key:", (d, n))

# Step 6: Read message
message = int(input("Enter message (number): "))

# Encryption
cipher = pow(message, e, n)
print("Encrypted Message:", cipher)

# Decryption
decrypted = pow(cipher, d, n)
print("Decrypted Message:", decrypted)
```
## Output
![alt text](image.png)
## Result
Thus, the RSA algorithm was successfully implemented, and the original plaintext was encrypted and decrypted using public and private keys.