# Fatura Olay Kaydı ve Replay

[![Verify](https://github.com/olcayto-akbudak/invoice-event-replay/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/olcayto-akbudak/invoice-event-replay/actions/workflows/ci.yml)

**Depo adı:** `invoice-event-replay` · Python 3.12+ · bağımsız çalışır · dış paket gerekmez.

Geçersiz durum geçişlerini ve olay geçmişinin değiştirilmesini fark ederek projeksiyonu yeniden üretmek.

## Teknik kapsam

HMAC zinciri, durum makinesi, dış checkpoint. Bu depo çalıştırılabilir bir mühendislik laboratuvarıdır. Ağ erişimi, özel hesap veya gerçek müşteri verisi gerektirmez. Örneklerde kasıtlı hatalar da bulunur; BLOCK, REVIEW veya false sonucu bazı senaryolarda beklenen davranıştır.

## Hızlı başlangıç

Depo kökünde:

```bash
python -m unittest -v
python app.py demo
python app.py demo --input scenario.json --output custom-report.json
```

`sample-report.json` gerçekten çalıştırılmış örnek çıktıdır. Yeniden çalıştırma sonucu `report.json` olur. Zamanlama ölçümleri hariç sabit seed ve girdiyle tekrarlanabilir. Kurulum için `pip install` gerekmez.

## Mimari ve kararlar

İşlem hattı: append transaction → HMAC chain → legal transition → replay/checkpoint.

Temel varsayım: Zincir anahtarı ve güvenilir checkpoint veritabanından bağımsız korunmalıdır.

Alan motoru ve komut satırı `app.py`, kabul senaryosu `scenario.json`, sınır ve hata testleri `test_core.py` içindedir. Yapılandırma veri sözleşmesi [data-contract.md](data-contract.md), ayrıntılı akış [architecture.md](architecture.md), işletim adımları [runbook.md](runbook.md) içinde açıklanır.

## Doğrulama ve değerlendirme

Testler yalnız örneğin çalışmasını kontrol etmez; projenin davranışına özgü kabul ve ret koşullarını sınar. Örnek senaryoda gözlenen sonuçlar [results.md](results.md) içinde kayıtlıdır. CI Python 3.12/3.13, Ubuntu/Windows için tanımlıdır; yerel doğrulama Python 3.12 üzerinde yapılmıştır. GitHub'da ilk push sonrasında CI ayrıca çalışmalıdır.

## Sınırlar ve üretime geçiş

Yerel SQLite değiştirilemez kayıt deposu değildir; demo anahtarı üretimde kullanılmamalıdır.

Bu sürümde otomatik canlı entegrasyon, kullanıcı kimlik doğrulama, izleme altyapısı ve gerçek veriyle performans garantisi yoktur. İş kuralları sentetik kabul senaryolarıyla görünür hale getirilmiştir. Üretime geçmeden örnek sözleşmeyi gerçek alanlarla eşleyin, aşağıdaki deneyleri uygulayın ve sonuçları sürümleyin.

## Zorlaştırma deneyleri

1. Checkpoint dosyasını farklı güven alanında saklayan adaptör ekleyin.
2. Anahtar rotasyonunu key-id ve eski zincir doğrulamasıyla tasarlayın.
3. Projeksiyonu tamamen silip olaylardan atomik yeniden kurun.
4. Ortadan olay silinmesi ile kuyruktan olay silinmesini ayrı tehdit olarak sınayın.

## GitHub'a taşıma

```bash
git init
git add .
git commit -m "Initial working analysis laboratory"
git branch -M main
git remote add origin https://github.com/olcayto-akbudak/invoice-event-replay.git
git push -u origin main
```

Kendi hesabınıza taşırken `olcayto-akbudak` alanını değiştirin. Hesap bilgisi veya erişim anahtarı kaynak koda koymayın. Çalışan kaynak kod, testler ve teknik belgeler bu depoda yayımlanmıştır.

## Depo yerleşimi

GitHub sürümü dosyaları depo kökünde tutar; `app.py` alan motorunu ve CLI girişini içerir. `test_core.py` doğrudan bu modülü test eder. Belgeler ve örnek veriler aynı kökte yer alır.

## Bağlantı yaşam döngüsü

SQLite transaction context bağlantıyı kendi başına kapatmaz. `sqlite_session` başarıda commit, hatada rollback yapar ve her durumda dosya tanıtıcısını kapatır. Test başlangıcında kapanan bağlantıya erişimin `ProgrammingError` verdiği kontrol edilir; geçici dosyalar Windows üzerinde kilitli kalmaz.

## İlgili çalışmalar

- [Fatura gönderiminde toparlanma](https://github.com/olcayto-akbudak/invoice-outbox-recovery)
- [Ödeme ve fatura mutabakatı](https://github.com/olcayto-akbudak/payment-ledger-reconciliation)
