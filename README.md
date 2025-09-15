# BVN4.2
def caesar_encrypt(plaintext, k):
    ciphertext = ""
    k = k % 26
    for c in plaintext:
        if c.isalpha():
            base = ord('A') if c.isupper() else ord('a')
            ciphertext += chr((ord(c) - base + k) % 26 + base)
        else:
            ciphertext += c
    return ciphertext
P = "NGUYENTHILEY"
k = 53

C = caesar_encrypt(P, k)
print("Plaintext :", P)
print("Ciphertext:", C)
