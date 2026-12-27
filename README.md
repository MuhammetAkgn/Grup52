# Grup 52: Sınırlı tamponlarda eşzamanlılık ve kilitlenme tespiti

Sakarya Üniversitesi İşletim Sistemleri dersi dönem projesi (2026–2027 Güz).

[Güncel teslim paketi (Grup52.zip)](Grup52.zip) · [Deney 3 terminal çıktısı](B231210032/logs/terminal-deney3.png)

Terminal ve günlük mesajlarında Türkçe ifadeler ASCII karakterlerle yazılır. Önceki teslim arşivi `TESLIM.zip` adıyla saklanmıştır.

- [Proje klasörü ve ayrıntılı kullanım](B231210032/README.md)
- [Teknik rapor](B231210032/docs/REPORT.pdf)
- [Terminal çıktısı](B231210032/logs/terminal.txt)

## Hızlı başlangıç

```sh
cd B231210032
make
./sistem config/ornek.txt
```

## Deney sonuçları

Her deney 60 saniye çalıştırıldı.

| Deney | Verim (işlem/s) | Ort. bekleme (ms) | Bloke süre (%) | Kilitlenme |
|---|---:|---:|---:|---:|
| 1. Düşük yük | 190,21 | 0,163 | 0,02 | 0 |
| 2. Yüksek yük | 949,80 | 0,182 | 0,21 | 0 |
| 3. Kilitlenme (ters kilit sırası) | 62,68 | 66,132 | 82,97 | 1.184 |
| 3. deney, normal kilit sırası | 414,21 | 5,542 | 18,25 | 0 |
| 4. Darboğaz | 78,97 | 108,584 | 65,50 | 0 |
| 5. Döngüsel akış | 57,83 | 160,698 | 78,25 | 0 |

Üçüncü deneydeki kilitlenmelerin tamamı çalışma sırasında tespit edilip çözüldü.
