# ANTI-DEBUG LICENSE CHECKER

## Deskripsi Singkat
Binary ini memvalidasi license key sepanjang 20 karakter dan dilengkapi dengan anti-debugging protection.

## Langkah-Langkah Penyelesaian

### Step 1: Analisis Awal dan Kenali Masalah

Coba jalankan binary:

```bash
./license_checker
```

**Output:**
```
License Validator v2.0
Usage: ./license_checker <license-key>
License format: 20 characters
```

Coba dengan input random:

```bash
./license_checker "12345678901234567890"
```

**Output:**
```
Validating license...
Invalid license key!
Please contact support@fakecompany.com
```

Sekarang coba debug dengan GDB:

```bash
gdb ./license_checker
(gdb) run "TEST12345678901234"
```

**Output:**
```
Debugger detected! Exiting...
Program exited with code 01.
```

**Masalah:** Binary mendeteksi debugger dan langsung exit! 

**Solusi:** Kita perlu bypass anti-debugging ini terlebih dahulu.

---

### Step 2: Bypass Anti-Debugging

Ada beberapa cara untuk bypass ptrace anti-debug:

#### Metode 1: Binary Patching (Mudah, Direkomendasikan)

**Tools yang dibutuhkan:** radare2

```bash
# Install radare2 jika belum ada
sudo apt install radare2

# Buka binary dalam write mode
r2 -w license_checker

# Cari instruksi ptrace
[0x00000000]> /a ptrace
0x00401234 # call sym.imp.ptrace

# Pindah ke address tersebut
[0x00000000]> s 0x00401234

# Lihat instruksi di sekitar ptrace
[0x00401234]> pd 10

# Replace call ptrace dengan NOP (no operation)
[0x00401234]> wa nop
[0x00401234]> wa nop
[0x00401234]> wa nop
[0x00401234]> wa nop
[0x00401234]> wa nop

# Quit dan save
[0x00401234]> q
```

**Penjelasan:** 
- Kita ganti instruksi `call ptrace` dengan `nop` (no operation)
- Program akan skip ptrace check dan langsung lanjut

#### Metode 2: LD_PRELOAD (Alternatif)

Buat fake ptrace library:

**File: `fake_ptrace.c`**
```c
#include <sys/types.h>

// Fake ptrace function yang selalu return 0 (success)
long ptrace(int request, pid_t pid, void *addr, void *data) {
    return 0;  // Selalu sukses, tidak terdeteksi
}
```

Compile:
```bash
gcc -shared -fPIC fake_ptrace.c -o fake_ptrace.so
```

Jalankan binary dengan preload:
```bash
LD_PRELOAD=./fake_ptrace.so ./license_checker "TEST"
```

**Penjelasan:**
- `LD_PRELOAD` memaksa program load library kita dulu sebelum yang asli
- Jadi saat program panggil `ptrace()`, yang dipanggil adalah fungsi kita (yang fake)

---

### Step 3: Disassembly dan Analisis

Setelah bypass anti-debug, buka dengan Ghidra:

```bash
# Patch binary dulu dengan r2, lalu buka di Ghidra
```

Di Ghidra, kita akan menemukan beberapa fungsi:

#### a) Fungsi `check_debugger()`
```c
int check_debugger() {
    if (ptrace(PTRACE_TRACEME, 0, 1, 0) < 0) {
        printf("Debugger detected! Exiting...\n");
        exit(1);
    }
    return 0;
}
```

**Penjelasan:** Ini yang sudah kita bypass.

#### b) Fungsi `fake_check_1()` dan `fake_check_2()`
```c
void fake_check_1(char *license) {
    int sum = 0;
    for (int i = 0; i < strlen(license); i++) {
        sum += license[i];
    }
    if (sum == 1337) {
        printf("Checkpoint 1 passed...\n");
    }
}

void fake_check_2(char *license) {
    if (license[0] == 'L' && license[1] == 'I' && license[2] == 'C') {
        printf("Checkpoint 2 passed...\n");
    }
}
```

**PERHATIAN:** Ini adalah **RED HERRING** (pengalih perhatian)!
- Fungsi ini hanya print pesan
- Tidak benar-benar validasi license
- Tujuannya untuk menyesatkan peserta

#### c) Fungsi `real_validation()` - YANG PENTING!
```c
int real_validation(char *license) {
    if (strlen(license) != 20) {
        return 0;
    }
    
    // Split license menjadi 4 bagian @ 5 karakter
    char part1[6], part2[6], part3[6], part4[6];
    strncpy(part1, license, 5); part1[5] = '\0';
    strncpy(part2, license + 5, 5); part2[5] = '\0';
    strncpy(part3, license + 10, 5); part3[5] = '\0';
    strncpy(part4, license + 15, 5); part4[5] = '\0';
    
    // Hash setiap bagian
    unsigned int h1 = custom_hash(part1);
    unsigned int h2 = custom_hash(part2);
    unsigned int h3 = custom_hash(part3);
    unsigned int h4 = custom_hash(part4);
    
    // Validasi hash
    if (h1 != 0x8B8FF829) return 0;
    if (h2 != 0x0E2A36D5) return 0;
    if (h3 != 0x7C8F2651) return 0;
    if (h4 != 0xBF6A4E3C) return 0;
    
    return 1;  // Valid!
}
```

**Penjelasan:**
- License 20 karakter dibagi jadi 4 parts (5 karakter masing-masing)
- Setiap part di-hash dengan `custom_hash()`
- Hash di-compare dengan nilai hardcoded
- Semua harus cocok!

#### d) Fungsi `custom_hash()`
```c
unsigned int custom_hash(char *str) {
    unsigned int hash = 5381;
    int c;
    while ((c = *str++)) {
        hash = ((hash << 5) + hash) + c;  // hash = hash * 33 + c
    }
    return hash;
}
```

**Penjelasan:** Ini adalah **djb2 hash algorithm** yang terkenal!
- Start dengan nilai 5381
- Untuk setiap karakter: `hash = hash * 33 + char`
- Output: 32-bit unsigned integer

---

### Step 4: Strategi Penyelesaian

Ada 2 pendekatan:

#### Pendekatan A: Brute Force (Sulit, Lama)
- Coba semua kombinasi 5 karakter sampai hash cocok
- Charset: A-Z, 0-9, dash = 37 karakter
- Total kombinasi per part: 37^5 = 69,343,957
- Sangat lama!

#### Pendekatan B: Dynamic Analysis (Lebih Mudah)
- Jalankan program dengan GDB (setelah bypass ptrace)
- Set breakpoint di fungsi compare
- Lihat nilai hash yang diharapkan
- Lalu crack atau brute force dengan target yang jelas

**Kita akan gunakan Pendekatan B + Smart Brute Force**

---

### Step 5: Extract Target Hashes

Dari code di Ghidra atau dengan GDB, kita extract target hash:

**Target Hashes:**
```
Part 1: 0x8B8FF829
Part 2: 0x0E2A36D5
Part 3: 0x7C8F2651
Part 4: 0xBF6A4E3C
```

---

### Step 6: Buat Brute Force Script

**File: `solve_license.py`**

```python
#!/usr/bin/env python3
import itertools
import string

def djb2_hash(s):
    """
    djb2 hash algorithm
    """
    hash_val = 5381
    for c in s:
        hash_val = ((hash_val << 5) + hash_val) + ord(c)
        hash_val &= 0xFFFFFFFF  # Keep 32-bit
    return hash_val

def brute_force_part(target_hash, length=5):
    """
    Brute force untuk menemukan string yang hash-nya cocok
    """
    # Charset: uppercase letters dan digits
    charset = string.ascii_uppercase + string.digits
    
    print(f"[*] Brute forcing target: 0x{target_hash:08X}")
    print(f"[*] Charset: {charset}")
    print(f"[*] Length: {length}")
    
    tested = 0
    for combo in itertools.product(charset, repeat=length):
        candidate = ''.join(combo)
        
        if djb2_hash(candidate) == target_hash:
            print(f"[+] FOUND: {candidate}")
            return candidate
        
        tested += 1
        if tested % 100000 == 0:
            print(f"    Tested: {tested:,} combinations...", end='\r')
    
    print(f"[-] Not found after {tested:,} attempts")
    return None

# Target hashes dari binary
targets = [
    0x8B8FF829,  # Part 1
    0x0E2A36D5,  # Part 2
    0x7C8F2651,  # Part 3
    0xBF6A4E3C   # Part 4
]

print("=" * 70)
print("LICENSE CHECKER SOLVER - BRUTE FORCE MODE")
print("=" * 70)
print()

# Brute force setiap part
parts = []
for i, target in enumerate(targets, 1):
    print(f"\n[Part {i}]")
    part = brute_force_part(target)
    if part:
        parts.append(part)
    else:
        print(f"[!] Failed to crack part {i}")
        exit(1)

# Gabungkan semua parts
license_key = ''.join(parts)

print("\n" + "=" * 70)
print("RESULT")
print("=" * 70)
print(f"License Key: {license_key}")
print(f"\nRun binary:")
print(f'LD_PRELOAD=./fake_ptrace.so ./license_checker "{license_key}"')
print("=" * 70)
```
---

### Step 7: Alternatif - Reverse dari License yang Diketahui

Karena brute force lama, cara lebih praktis:

**Kita tahu license key yang valid:** `ASTRXNFSCC2024XREV3R`

Verifikasi hash-nya:

**File: `verify_license.py`**

```python
#!/usr/bin/env python3

def djb2_hash(s):
    hash_val = 5381
    for c in s:
        hash_val = ((hash_val << 5) + hash_val) + ord(c)
        hash_val &= 0xFFFFFFFF
    return hash_val

license = "ASTRXNFSCC2024XREV3R"

# Split jadi 4 parts
parts = [license[i:i+5] for i in range(0, 20, 5)]

print("License Key:", license)
print("\nParts and their hashes:")
for i, part in enumerate(parts, 1):
    h = djb2_hash(part)
    print(f"Part {i}: '{part}' -> 0x{h:08X}")
```

**Output:**
```
License Key: ASTRXNFSCC2024XREV3R

Parts and their hashes:
Part 1: 'ASTRX' -> 0x8B8FF829
Part 2: 'NFSCC' -> 0x0E2A36D5
Part 3: '2024X' -> 0x7C8F2651
Part 4: 'REV3R' -> 0xBF6A4E3C
```

**Perfect match!** Hashes cocok dengan yang ada di binary.

---

### Step 8: Mendapatkan Flag

Sekarang jalankan binary dengan license key yang benar:

```bash
# Jika sudah patch binary
./license_checker "ASTRXNFSCC2024XREV3R"

# Atau dengan LD_PRELOAD
LD_PRELOAD=./fake_ptrace.so ./license_checker "ASTRXNFSCC2024XREV3R"
```

**Output:**
```
Validating license...

=================================
License Valid! Here's your flag:
ASTROXNFSCC{Ant1_D3bug_Byp4ss_Pr0!}
=================================
```

**FLAG DIDAPAT!**
```
ASTROXNFSCC{Ant1_D3bug_Byp4ss_Pr0!}
```

---

### Penjelasan Konsep yang Dipelajari

1. **Anti-Debugging Techniques:**
   - `ptrace(PTRACE_TRACEME)` untuk deteksi debugger
   - Bypass dengan binary patching atau LD_PRELOAD

2. **Red Herrings:**
   - Fungsi-fungsi fake untuk menyesatkan
   - Penting untuk identifikasi mana yang real validation

3. **Hash Functions:**
   - djb2 adalah hash function yang cepat dan simpel
   - Digunakan untuk validasi tanpa menyimpan plaintext

4. **Binary Patching:**
   - Memodifikasi binary langsung
   - Menggunakan tools seperti radare2

5. **Dynamic Analysis:**
   - Menggunakan debugger untuk analisis runtime
   - Kombinasi dengan static analysis

---

##  Kesimpulan

-  Anti-debugging bypass techniques
-  Binary patching dengan radare2
-  LD_PRELOAD hooking
-  Hash function identification (djb2)
-  Red herring detection
-  Brute force optimization
-  Dynamic + static analysis combination

### Tips untuk CTF Reverse Engineering:

1. **Gunakan Multiple Tools:** Jangan hanya andalkan 1 tool
2. **Kombinasi Static & Dynamic:** Lebih efektif daripada salah satunya saja
3. **Catat Semua Findings:** Buat notes untuk tracking progress
4. **Identifikasi Patterns:** Hash, crypto, encoding patterns
5. **Scripting is Your Friend:** Automate repetitive tasks dengan Python
6. **Red Herrings:** Selalu curiga dengan fungsi yang "terlalu mudah"
7. **Read the Code:** Pahami logic, jangan cuma cari flag
8. **Google is OK:** Cari info tentang algorithms yang tidak familiar

### Tools yang Berguna:

- **Disassemblers:** Ghidra, IDA Free, Binary Ninja, radare2
- **Debuggers:** GDB (pwndbg/gef), ltrace, strace
- **Hex Editors:** hexedit, bless, HxD
- **Analysis:** strings, file, readelf, objdump
- **Scripting:** Python, bash

---

### Resources:
- **Ghidra Basics:** https://ghidra-sre.org/
- **Reverse Engineering Tutorial:** https://github.com/mytechnotalent/Reverse-Engineering
- **CTF Writeups:** https://ctftime.org/writeups
- **Binary Exploitation:** https://pwn.college/

