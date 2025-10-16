# Basit Hesap Makinesi - Python
# İşlemler: Toplama, Çıkarma, Çarpma, Bölme

def topla(a, b):
    return a + b

def cikar(a, b):
    return a - b

def carp(a, b):
    return a * b

def bol(a, b):
    if b == 0:
        return "Hata: 0'a bölünemez!"
    return a / b

print("=== Basit Hesap Makinesi ===")
print("İşlemler: +  -  *  /")

sayi1 = float(input("Birinci sayıyı girin: "))
islem = input("İşlemi seçin (+, -, *, /): ")
sayi2 = float(input("İkinci sayıyı girin: "))

if islem == "+":
    sonuc = topla(sayi1, sayi2)
elif islem == "-":
    sonuc = cikar(sayi1, sayi2)
elif islem == "*":
    sonuc = carp(sayi1, sayi2)
elif islem == "/":
    sonuc = bol(sayi1, sayi2)
else:
    sonuc = "Geçersiz işlem!"

print("Sonuç:", sonuc)
