# Sabah Bülteni

Her sabah takip listesindeki kişi/şirket/ülke/konular için son 24 saatin haberlerini araştırıp ismail.kirkil@katmerciler.com.tr adresine Türkçe bülten gönderir. **Bilgisayar, Codex veya ChatGPT gerekmez**: her şey GitHub Actions üzerinde çalışır.

## Nasıl çalışır
- Araştırma: Anthropic API (web search) + Google Haberler RSS. Finans tablosu: Coinbase/Yahoo.
- Gönderim: Gmail SMTP (uygulama şifresi). OAuth/refresh token yok, süresi dolan bir şey yok.
- Zamanlama: her gün 09:00, 10:00 ve 12:00 (Türkiye). Bugünün bülteni `archive/YYYY-MM-DD.json` içinde `sent` ise sonraki denemeler hiçbir şey yapmadan çıkar. İlk deneme başarısız olursa sonraki deneme devralır.
- Bir takip kaydı araştırılamazsa bülten yine gider, e-postada uyarı satırı görünür. Yalnızca hiçbir grup tamamlanamazsa gönderilmez.
- Kaynak saati/alıntısı sayfada doğrulanamayan haberler elenmez, "otomatik doğrulanamadı" etiketiyle işaretlenir.
- Son denemede de hata olursa gönderen hesaptan sana "Sabah Bülteni HATA" e-postası gelir. GitHub'ın kendi hata e-postası da gelir (hesabında Actions bildirimleri açık olsun).

## Kurulum (bir kez)
1. Özel bir GitHub deposu oluştur, bu klasörün içeriğini `main` dalına yükle. Kodda depo adı `IKIRKIL/news` olarak geçen yer yalnızca `site/index.html` düzenleyicisidir; farklı ad kullanırsan orayı güncelle.
2. **Gmail uygulama şifresi:** goodmorningnewsss@gmail.com → Google Hesabı → Güvenlik → 2 Adımlı Doğrulama'yı aç → Uygulama şifreleri → 16 haneli şifre üret.
3. Repository → Settings → Secrets and variables → Actions → **Secrets**: `ANTHROPIC_API_KEY`, `GMAIL_APP_PASSWORD`. (İsteğe bağlı **Variables**: `ANTHROPIC_MODEL`; boşsa `claude-sonnet-5-5`.) Anthropic hesabında harcama limiti belirle.
4. Settings → Actions → General → Workflow permissions: **Read and write permissions**.
5. Actions → **Sabah Bulteni** → Run workflow:
   1. `mail-test`: yalnızca e-posta bağlantısını dener, API ücreti yok.
   2. `preview`: araştırır, göndermez; çıktıdaki `bulletin.html` artifact'ını incele.
   3. `send`: gerçek gönderim. Ardından `archive/` kaydını ve gelen kutusunu kontrol et.
6. Hepsi iyiyse zamanlama kendiliğinden çalışır; başka bir şey açmak gerekmez.

## Bir şey ters giderse
| Belirti | Neden / çözüm |
|---|---|
| `Anthropic API 401/403` | API anahtarı yanlış veya kredi bitti |
| `Anthropic API 400 … model` | `ANTHROPIC_MODEL` değişkenine hesabındaki geçerli bir model kimliği yaz |
| `Invalid login` / `535` | Uygulama şifresi yanlış; 2 Adımlı Doğrulama açık mı, şifre boşluksuz mu |
| `git push` hatası | Workflow permissions "Read and write" olmalı |
| Bülten hiç gelmedi, hata da yok | Actions sekmesinde workflow'un etkin olduğunu kontrol et. GitHub, 60 gün aktivite yoksa zamanlanmış workflow'u kapatır; başarılı her gönderim `archive/` commit'i atarak bunu önler |
| Aynı gün tekrar göndermek istiyorum | `archive/BUGÜN.json` dosyasını sil veya `node scripts/run.mjs --force` |

Zamanlanmış çalışmalar GitHub yoğunluğunda gecikebilir; 09:00 kesin teslim saati değildir.

## Takip listesi
`config/watchlist.json` her çalışmada okunur. `site/index.html` düzenleme ekranıdır (indirip tarayıcıda aç). GitHub'a kaydetmek için yalnızca bu depoda `Contents: Read and write` yetkili fine-grained token kullan; token'ı depoya yazma. GitHub Pages yalnızca `site/` için kullanılabilir; `config/` ve `archive/` yayımlanmamalıdır.

## Testler
Node 22+: `npm ci && npm test`, `npm run check`. Yerel önizleme: `ANTHROPIC_API_KEY=... npm run preview`.
