✅ 1. Monoalphabetic Substitution – Caesar Cipher

Description:
Shifts each letter by a fixed number (key).

def caesar_cipher(text, key):
    result = ""
    for char in text:
        if char.isalpha():
            shift = ord('A') if char.isupper() else ord('a')
            result += chr((ord(char) - shift + key) % 26 + shift)
        else:
            result += char
    return result

# Example
print(caesar_cipher("HELLO", 3))  # KHOOR

✅ 2. Additive Cipher (Shift Cipher with addition)

Description:
Each letter is shifted by adding the key.

def additive_cipher(text, key):
    result = ""
    for char in text:
        if char.isalpha():
            base = ord('A') if char.isupper() else ord('a')
            result += chr((ord(char) - base + key) % 26 + base)
        else:
            result += char
    return result

print(additive_cipher("ATTACK", 5))  # FYYFHP

✅ 3. Shift Cipher

(Same as Additive Cipher, commonly used name)

def shift_cipher(text, shift):
    return additive_cipher(text, shift)

print(shift_cipher("DEFEND", 2))  # FGHFPG

✅ 4. Multiplicative Cipher

Description:
Encrypts as:
E(x) = (key × x) mod 26
Key must be coprime with 26.

def multiplicative_cipher(text, key):
    result = ""
    for char in text:
        if char.isalpha():
            base = ord('A')
            x = ord(char.upper()) - base
            result += chr((x * key) % 26 + base)
        else:
            result += char
    return result

print(multiplicative_cipher("HELLO", 7))

✅ 5. Affine Cipher

Description:
Uses: E(x) = (a × x + b) mod 26

def affine_cipher(text, a, b):
    result = ""
    for char in text:
        if char.isalpha():
            base = ord('A')
            x = ord(char.upper()) - base
            result += chr((a * x + b) % 26 + base)
        else:
            result += char
    return result

print(affine_cipher("ATTACK", 5, 8))

✅ 6. Autokey Cipher

Description:
Key is extended with plaintext itself.

def autokey_cipher(text, key):
    key_stream = key + text  # append plaintext
    result = ""

    for i, char in enumerate(text):
        if char.isalpha():
            base = ord('A')
            shift = ord(key_stream[i].upper()) - base
            result += chr((ord(char.upper()) - base + shift) % 26 + base)
        else:
            result += char
    return result

print(autokey_cipher("ATTACK", "Q"))

✅ 7. Vigenère Cipher

Description:
Repeats key and shifts letters based on key letters.

def vigenere_encrypt(text, key):
    result = ""
    key = key.upper()
    k = 0

    for char in text:
        if char.isalpha():
            base = ord('A')
            shift = ord(key[k % len(key)]) - base
            result += chr((ord(char.upper()) - base + shift) % 26 + base)
            k += 1
        else:
            result += char
    return result

print(vigenere_encrypt("ATTACKATDAWN", "LEMON"))

✅ 8. Rail Fence Cipher

Description:
Zig-zag pattern across rows.

def rail_fence_encrypt(text, rails):
    fence = [[] for _ in range(rails)]
    row, direction = 0, 1

    for char in text:
        fence[row].append(char)
        if row == 0:
            direction = 1
        elif row == rails - 1:
            direction = -1
        row += direction

    return ''.join(''.join(r) for r in fence)

print(rail_fence_encrypt("ATTACKATDAWN", 3))

✅ 9. Keyed Transposition Cipher

Description:
Columns arranged based on sorted key order.

def keyed_transposition(text, key):
    key_order = sorted(list(key))
    columns = {char: "" for char in key}

    # Fill columns in order of key characters
    for i, char in enumerate(text):
        col = key[i % len(key)]
        columns[col] += char

    # Read by sorted key
    result = ""
    for char in key_order:
        result += columns[char]
    return result

print(keyed_transposition("HELLOWORLD", "KEY"))

✅ 10. Hill Cipher (2×2 matrix)

Description:
Matrix-based cipher using modular arithmetic.

import numpy as np

def hill_cipher(text, key_matrix):
    text = text.replace(" ", "").upper()
    
    if len(text) % 2 != 0:  
        text += 'X'     # padding

    result = ""
    base = ord('A')

    for i in range(0, len(text), 2):
        pair = np.array([[ord(text[i]) - base], 
                         [ord(text[i+1]) - base]])
        cipher = np.dot(key_matrix, pair) % 26
        result += chr(cipher[0][0] + base)
        result += chr(cipher[1][0] + base)

    return result

key = np.array([[3, 3],
                [2, 5]])

print(hill_cipher("HELLO", key))

✅ 11. Playfair Cipher

Description:
Uses 5×5 key square and encrypts digraphs.

def playfair_key_matrix(key):
    key = key.upper().replace("J", "I")
    matrix = []
    used = set()

    for char in key + "ABCDEFGHIKLMNOPQRSTUVWXYZ":
        if char not in used:
            matrix.append(char)
            used.add(char)
    return [matrix[i:i+5] for i in range(0, 25, 5)]

def playfair_encrypt(text, key):
    text = text.upper().replace("J", "I").replace(" ", "")
    matrix = playfair_key_matrix(key)

    # Prepare digraphs
    i = 0
    pairs = []
    while i < len(text):
        a = text[i]
        b = text[i+1] if i+1 < len(text) else 'X'
        if a == b:
            b = 'X'
            i += 1
        else:
            i += 2
        pairs.append((a, b))

    # Helper to get position
    def pos(ch):
        for r in range(5):
            for c in range(5):
                if matrix[r][c] == ch:
                    return r, c

    result = ""
    for a, b in pairs:
        r1, c1 = pos(a)
        r2, c2 = pos(b)

        if r1 == r2:  # Same row
            result += matrix[r1][(c1+1)%5]
            result += matrix[r2][(c2+1)%5]
        elif c1 == c2:  # Same column
            result += matrix[(r1+1)%5][c1]
            result += matrix[(r2+1)%5][c2]
        else:  # Rectangle swap
            result += matrix[r1][c2]
            result += matrix[r2][c1]

    return result

print(playfair_encrypt("HELLO", "MONARCHY"))


"""
Simple RSA implementation for educational/demo use.

Functions:
- generate_prime(bits): generate a probable prime (Miller-Rabin)
- generate_keypair(bits): generate (n, e, d)
- encrypt_int(m, e, n): encrypt integer message m
- decrypt_int(c, d, n): decrypt integer ciphertext c
- encrypt_text(plaintext, e, n): text -> bytes -> int -> ciphertext
- decrypt_text(ciphertext, d, n): ciphertext -> int -> bytes -> text
"""

import random
import math

# ----------------------------
# Utilities: modular arithmetic
# ----------------------------
def egcd(a, b):
    """Extended gcd: returns (g, x, y) such that a*x + b*y = g = gcd(a,b)."""
    if b == 0:
        return (a, 1, 0)
    g, x1, y1 = egcd(b, a % b)
    return (g, y1, x1 - (a // b) * y1)

def modinv(a, m):
    """Modular inverse of a mod m. Raises ValueError if inverse doesn't exist."""
    g, x, _ = egcd(a, m)
    if g != 1:
        raise ValueError("modular inverse does not exist (a and m not coprime)")
    return x % m

# ----------------------------
# Miller-Rabin primality test
# ----------------------------
def is_probable_prime(n, k=10):
    """Miller-Rabin primality test. k is number of rounds."""
    if n < 2:
        return False
    # small primes quick check
    small_primes = [2,3,5,7,11,13,17,19,23,29]
    for p in small_primes:
        if n % p == 0:
            return n == p
    # write n-1 as d * 2^s
    d = n - 1
    s = 0
    while d % 2 == 0:
        d //= 2
        s += 1
    # witness loop
    for _ in range(k):
        a = random.randrange(2, n - 1)
        x = pow(a, d, n)
        if x == 1 or x == n - 1:
            continue
        composite = True
        for _ in range(s - 1):
            x = pow(x, 2, n)
            if x == n - 1:
                composite = False
                break
        if composite:
            return False
    return True

def generate_prime(bits):
    """Generate a probable prime of approximately 'bits' bits."""
    assert bits >= 8
    while True:
        # ensure high bit set to get desired bit-length
        p = random.getrandbits(bits) | (1 << (bits - 1)) | 1
        if is_probable_prime(p):
            return p

# ----------------------------
# RSA key generation
# ----------------------------
def generate_keypair(bits=512, e=65537):
    """
    Generate RSA keypair.
    bits: size of each prime p and q (typical total modulus size ~2*bits)
    e: public exponent (default 65537)
    Returns tuple ((n, e), (n, d))
    """
    # 1) generate primes p and q (distinct)
    p = generate_prime(bits)
    q = generate_prime(bits)
    while q == p:
        q = generate_prime(bits)

    n = p * q
    phi = (p - 1) * (q - 1)

    # ensure e and phi are coprime
    if math.gcd(e, phi) != 1:
        # fallback: choose another e (rare if e=65537, but handle generically)
        e = 3
        while math.gcd(e, phi) != 1:
            e += 2

    d = modinv(e, phi)
    return (n, e), (n, d)

# ----------------------------
# Encryption / Decryption (integers)
# ----------------------------
def encrypt_int(m, e, n):
    """Encrypt integer message m (0 <= m < n)."""
    if not (0 <= m < n):
        raise ValueError("message integer out of range")
    return pow(m, e, n)

def decrypt_int(c, d, n):
    """Decrypt integer ciphertext c."""
    return pow(c, d, n)

# ----------------------------
# Text helpers: convert text <-> int
# ----------------------------
def text_to_int(plaintext):
    """Convert text (UTF-8) to integer."""
    b = plaintext.encode('utf-8')
    return int.from_bytes(b, byteorder='big')

def int_to_text(m_int):
    """Convert integer back to text (UTF-8)."""
    # compute needed bytes
    if m_int == 0:
        return ""
    length = (m_int.bit_length() + 7) // 8
    b = m_int.to_bytes(length, byteorder='big')
    return b.decode('utf-8', errors='ignore')

# ----------------------------
# Text-level RSA (single-block) - educational
# ----------------------------
def encrypt_text(plaintext, e, n):
    """
    Convert plaintext to integer and encrypt it. Warning: this simple single-block
    approach requires that integer(plaintext) < n. For longer messages use hybrid encryption.
    """
    m = text_to_int(plaintext)
    if m >= n:
        raise ValueError("message too long for single-block RSA; use smaller message or hybrid scheme")
    return encrypt_int(m, e, n)

def decrypt_text(cipher_int, d, n):
    """Decrypt integer ciphertext and recover plaintext string."""
    m = decrypt_int(cipher_int, d, n)
    return int_to_text(m)

# ----------------------------
# Example usage
# ----------------------------
if __name__ == "__main__":
    # 1) Generate small demo keys (for learning). Increase 'bits' for stronger keys.
    public, private = generate_keypair(bits=256)  # 256-bit primes -> ~512-bit modulus (demo)
    n, e = public
    _, d = private

    print("Public key (n, e):", (n, e))
    print("Private key (n, d):", (n, d))

    # 2) Encrypt/decrypt a short message
    message = "Hello RSA!"
    print("Plaintext:", message)

    cipher = encrypt_text(message, e, n)
    print("Ciphertext (int):", cipher)

    recovered = decrypt_text(cipher, d, n)
    print("Decrypted plaintext:", recovered)


You said:
Use commands WHOIS, dig, traceroute, nslookup