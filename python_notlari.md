# Python Programlama Temelleri - 1. Hafta Notları

## 2.1 Değişkenler ve Veri Tipleri

Python'da değişken tanımlarken tür belirtmeye gerek yoktur; atanan değere göre veri tipi otomatik belirlenir.

* **`int` (Tam Sayı):** `yas = 19`
* **`float` (Ondalıklı Sayı):** `ortalama = 3.45`
* **`str` (Metin):** `isim = "Sude"`
* **`bool` (Mantıksal):** `aktif_mi = True`

### `type()` ve `input()` Kullanımı

* `type()` fonksiyonu bir değişkenin veri tipini döndürür.
* `input()` kullanıcıdan veri alır ve **her zaman `str` (metin) tipinde** değer döndürür. Matematiksel işlem yapılacaksa tip dönüşümü (`int()`, `float()`) yapılmalıdır.

```python
dogum_yili = int(input("Doğum yılınızı girin: "))
yas = 2026 - dogum_yili
print(type(yas))  # <class 'int'>

```

---

## 2.2 Operatörler

* **Aritmetik Operatörler:** `+` (toplama), `-` (çıkarma), `*` (çarpma), `/` (ondalıklı bölme), `//` (tam sayı bölme), `%` (mod/kalan alma), `**` (üs alma).
* **Karşılaştırma Operatörleri:** `==` (eşit mi), `!=` (eşit değil mi), `>` (büyük), `<` (küçük), `>=` (büyük eşit), `<=` (küçük eşit). Sonuç `True` veya `False` döner.
* **Mantıksal Operatörler:**
* `and`: İki koşul da doğruysa `True`.
* `or`: Koşullardan en az biri doğruysa `True`.
* `not`: Sonucun tersini alır (`True` ise `False` yapar).



```python
puan = 85
devamsizlik = 2
gecme_durumu = (puan >= 50) and (devamsizlik < 5)  # True

```

---

## 2.3 Koşul Yapıları (`if`, `elif`, `else`)

Programın belirli şartlara göre farklı kod bloklarını çalıştırmasını sağlar. Python'da bloklar **girinti (indentation - 4 boşluk)** ile belirlenir.

```python
# Yetki ve Bakiye Kontrolü Örneği
rol = "admin"
bakiye = 500

if rol == "admin":
    if bakiye > 0:
        print("Yönetici girişi başarılı, işlem yapılabilir.")
    else:
        print("Yönetici bakiyesi yetersiz.")
elif rol == "uye":
    print("Standart üye girişi.")
else:
    print("Yetkisiz erişim!")

```

---

## 2.4 Fonksiyonlar (`def`)

Belirli bir görevi yerine getiren, tekrar kullanılabilir kod bloklarıdır. Kodu modüler hale getirir ve tekrarı önler.

* **Parametre:** Fonksiyonun dışarıdan aldığı verilerdir.
* **`return`:** Fonksiyonun ürettiği sonucu çağrıldığı yere geri döndürür ve fonksiyonu sonlandırır.

```python
def indirimli_fiyat_hesapla(fiyat, indirim_orani):
    yeni_fiyat = fiyat - (fiyat * indirim_orani / 100)
    return yeni_fiyat

sonuc = indirimli_fiyat_hesapla(200, 15)
print(sonuc)  # 170.0

```

---

## 2.5 Döngüler (`for`, `while`, `break`, `continue`)

* **`for` döngüsü:** Liste, metin veya `range()` gibi bir koleksiyonun elemanları üzerinde sırayla gezinmek için kullanılır.
* **`while` döngüsü:** Belirtilen koşul `True` olduğu sürece çalışmaya devam eder.
* **`break`:** Döngüyü tamamen sonlandırır.
* **`continue`:** Döngünün o anki adımını atlayıp bir sonraki adıma geçer.

```python
sayilar = [10, 25, -5, 40, 0, 50]

for s in sayilar:
    if s < 0:
        continue  # Negatif sayıyı atla
    if s == 0:
        break     # 0 görünce döngüyü tamamen bitir
    print(s)      # Çıktı: 10, 25, 40

```

---

## 2.6 Veri Yapıları (`list`, `tuple`, `dict`, `set`)

| Veri Yapısı | Tanımlama | Değiştirilebilir mi? (Mutable) | Sıralı mı? | Tekrarlı Eleman |
| --- | --- | --- | --- | --- |
| **`list` (Liste)** | `[1, 2, 3]` | Evet | Evet | İzin verir |
| **`tuple` (Demet)** | `(1, 2, 3)` | Hayır (Immutable) | Evet | İzin verir |
| **`dict` (Sözlük)** | `{"ad": "Ali"}` | Evet | Evet | Anahtarlar (key) benzersizdir |
| **`set` (Küme)** | `{1, 2, 3}` | Evet | Hayır | İzin vermez (benzersiz) |

```python
# En sık kullanılan metot örnekleri
dersler = ["Algoritma", "Matematik"]
dersler.append("Fizik")       # Listeye eleman ekler
dersler.remove("Matematik")   # Listeden eleman siler

ogrenci = {"numara": 101, "bolum": "Bilgisayar Müh."}
ogrenci["sinif"] = 1          # Yeni anahtar-değer ekler
print(ogrenci.get("bolum"))   # "Bilgisayar Müh."

```

---

## 2.7 Sınıflar (`class`) ve Nesne Tabanlı Programlama (OOP)

Gerçek dünyadaki nesneleri (örneğin bir öğrenciyi, banka hesabını veya görevi) veri (attribute) ve davranışlarıyla (method) birlikte modellemeyi sağlar.

* **`class`:** Nesnelerin üretileceği şablondur.
* **`__init__` (Yapıcı Metot):** Sınıftan yeni bir nesne oluşturulduğunda otomatik çalışan başlangıç metodudur.
* **`self`:** Oluşturulan nesnenin kendisini temsil eder.

```python
class Ogrenci:
    def __init__(self, ad, numara):
        self.ad = ad
        self.numara = numara
        self.notlar = []

    def not_ekle(self, yeni_not):
        self.notlar.append(yeni_not)

    def ortalama_hesapla(self):
        if len(self.notlar) == 0:
            return 0
        return sum(self.notlar) / len(self.notlar)

# Nesne oluşturma ve metot kullanımı
ogr1 = Ogrenci("Ahmet", 202601)
ogr1.not_ekle(80)
ogr1.not_ekle(90)
print(f"{ogr1.ad} Ortalaması: {ogr1.ortalama_hesapla()}")  # 85.0

```