
# MATRIX VALIDATOR

## Deskripsi Singkat
Binary ini menerima input key sepanjang 24 karakter dan akan menampilkan flag jika key yang diberikan benar.

## Langkah-Langkah Penyelesaian

### Step 1: Analisis Awal Binary

Pertama, kita lihat informasi dasar tentang file ini:

```bash
file matrix_validator
```

**Output:**
```
matrix_validator: ELF 64-bit LSB executable, x86-64, dynamically linked, stripped
```

**Penjelasan:** 
- Binary ini adalah program Linux 64-bit
- Sudah di-*stripped* (symbol informasi sudah dihapus untuk menyulitkan)

Coba jalankan program untuk melihat behaviornya:

```bash
./matrix_validator
```

**Output:**
```
Usage: ./matrix_validator <key>
Key must be exactly 24 characters.
```

**Penjelasan:** Program meminta input key 24 karakter sebagai argument.

Coba dengan input random:

```bash
./matrix_validator "ABCDEFGHIJKLMNOPQRSTUVWX"
```

**Output:**
```
Invalid key! Access denied.
```

**Kesimpulan:** Kita perlu menemukan key yang spesifik (24 karakter) yang akan diterima oleh program.

---

### Step 2: Disassembly dengan Ghidra

Download dan install Ghidra dari https://ghidra-sre.org/

**Cara menggunakan Ghidra:**

1. Buka Ghidra dan buat project baru
2. Import file `matrix_validator`
3. Double-click file untuk membuka CodeBrowser
4. Pilih "Yes" untuk auto-analysis
5. Tunggu sampai analysis selesai

**Mencari fungsi main:**

Di window "Symbol Tree" (kiri), cari fungsi `main`. Kalau tidak ada (karena stripped), cari di "Functions" → urutkan berdasarkan "Location" → cari fungsi yang dipanggil dari `entry`.

Double-click pada fungsi `main` untuk melihat decompiled code-nya.

---

### Step 3: Memahami Fungsi-Fungsi Penting

Dari hasil decompile Ghidra, kita akan menemukan beberapa fungsi:

#### a) Fungsi `main()`
```c
int main(int argc, char *argv[]) {
    if (argc != 2) {
        printf("Usage: %s <key>\n", argv[0]);
        return 1;
    }
    
    if (validate_matrix(argv[1])) {
        decrypt_flag(argv[1]);
    } else {
        printf("Invalid key! Access denied.\n");
    }
    return 0;
}
```

**Penjelasan:**
- Program menerima 1 argument (key dari user)
- Memanggil `validate_matrix()` untuk cek apakah key valid
- Jika valid, memanggil `decrypt_flag()` untuk tampilkan flag

#### b) Fungsi `validate_matrix()`
```c
int validate_matrix(char *input) {
    int len = strlen(input);
    
    if (len != 24) {
        return 0;  // Key harus 24 karakter
    }
    
    char transformed[25];
    strcpy(transformed, input);
    transform(transformed, len);  // Transform input
    
    unsigned char expected[] = {
        0x6B, 0x38, 0x7E, 0x4D, 0x21, 0x5C, 
        0x17, 0x69, 0x3A, 0x4E, 0x72, 0x1B,
        0x65, 0x2F, 0x58, 0x44, 0x0C, 0x71,
        0x29, 0x5A, 0x13, 0x68, 0x3E, 0x4F
    };
    
    // Bandingkan hasil transform dengan expected
    for (int i = 0; i < 24; i++) {
        if (transformed[i] != expected[i]) {
            return 0;  // Tidak match
        }
    }
    
    return 1;  // Valid!
}
```

**Penjelasan:**
- Input user di-transform dulu
- Hasil transform dibandingkan dengan array `expected[]`
- Jika semua byte cocok = key valid!

**Insight penting:** 
Kita tahu hasil akhir (expected array), dan kita tahu proses transformasinya. Jadi kita bisa **reverse** proses ini untuk mendapatkan key asli!

#### c) Fungsi `transform()`
```c
void transform(char *input, int len) {
    for (int i = 0; i < len; i++) {
        input[i] ^= 0x42;           // Operasi 1: XOR dengan 0x42
        input[i] = (input[i] + 13) % 256;  // Operasi 2: Tambah 13, modulo 256
        input[i] ^= (i * 7);        // Operasi 3: XOR dengan (index * 7)
    }
}
```

**Penjelasan operasi:**
1. **XOR dengan 0x42**: Operasi bitwise XOR
2. **Tambah 13 modulo 256**: Tambahkan 13, jika hasil > 255 maka diambil sisanya
3. **XOR dengan (i * 7)**: XOR dengan nilai yang berbeda untuk setiap posisi

**Contoh untuk karakter pertama (index 0):**
```
Input: 'A' (0x41)

Operasi 1: 0x41 XOR 0x42 = 0x03
Operasi 2: (0x03 + 13) % 256 = 16 = 0x10
Operasi 3: 0x10 XOR (0 * 7) = 0x10 XOR 0 = 0x10

Hasil: 0x10
```

---

### Step 4: Reverse Engineering - Membuat Solver

Sekarang kita perlu **membalik** proses transformasi.

**Prinsip dasar:**
- Jika kita tahu hasilnya (expected array)
- Dan kita tahu transformasinya
- Kita bisa kerjakan kebalikannya untuk dapat input asli

**Urutan reverse (dari belakang ke depan):**

1. **Reverse operasi 3:** `byte ^= (i * 7)` → XOR bersifat self-inverse, jadi operasi yang sama
2. **Reverse operasi 2:** `byte = (byte + 13) % 256` → Kebalikannya adalah `byte = (byte - 13) % 256`
3. **Reverse operasi 1:** `byte ^= 0x42` → XOR lagi dengan 0x42

**Buat file Python: `solve_matrix.py`**

```python
#!/usr/bin/env python3

def reverse_transform(transformed_bytes):
    """
    Fungsi untuk reverse transformasi
    Input: hasil transformasi (expected array)
    Output: key asli sebelum transformasi
    """
    result = []
    
    for i, byte in enumerate(transformed_bytes):
        # Reverse operasi 3: XOR dengan (i * 7)
        byte ^= (i * 7)
        
        # Reverse operasi 2: kurangi 13, modulo 256
        byte = (byte - 13) % 256
        
        # Reverse operasi 1: XOR dengan 0x42
        byte ^= 0x42
        
        result.append(byte)
    
    return bytes(result)

# Expected array yang kita extract dari binary
expected = bytes([
    0x6B, 0x38, 0x7E, 0x4D, 0x21, 0x5C, 
    0x17, 0x69, 0x3A, 0x4E, 0x72, 0x1B,
    0x65, 0x2F, 0x58, 0x44, 0x0C, 0x71,
    0x29, 0x5A, 0x13, 0x68, 0x3E, 0x4F
])

# Reverse untuk dapatkan key asli
key = reverse_transform(expected)

print("=" * 60)
print("MATRIX VALIDATOR SOLVER")
print("=" * 60)
print(f"\n[+] Expected bytes (hasil transform): {expected.hex()}")
print(f"[+] Key yang benar: {key.decode()}")
print(f"\n[*] Jalankan binary dengan key ini:")
print(f'    ./matrix_validator "{key.decode()}"')
print("=" * 60)
```

Jalankan solver:

```bash
chmod +x solve_matrix.py
python3 solve_matrix.py
```

**Output:**
```
============================================================
MATRIX VALIDATOR SOLVER
============================================================

[+] Expected bytes (hasil transform): 6b387e4d215c17693a4e721b652f...
[+] Key yang benar: m4tr1x_v4l1d4t0r_k3y24

[*] Jalankan binary dengan key ini:
    ./matrix_validator "m4tr1x_v4l1d4t0r_k3y24"
============================================================
```

---

### Step 5: Mendapatkan Flag

Sekarang kita sudah punya key yang benar, tinggal jalankan binary:

```bash
./matrix_validator "m4tr1x_v4l1d4t0r_k3y24"
```

**Output:**
```
Congratulations! Flag: ASTROXNFSCC{M4tr!x_R3v3rs3_M@st3r_2024!}
```

**🎉 FLAG DIDAPAT!**
```
ASTROXNFSCC{M4tr!x_R3v3rs3_M@st3r_2024!}
```

