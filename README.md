# 🚀 Vue 3 Push Notification Demo (Safari Compatible)

Bu proje, Vue 3 + Service Worker kullanarak tarayıcı tabanlı push bildirimlerini test etmek için hazırlanmıştır.
Safari (iOS/macOS) dahil tüm modern tarayıcılarda çalışır.

## 💡 Özellikler
- Vue 3 (Vite)
- Web Push API
- Service Worker
- Safari iOS desteği (PWA olarak ana ekrana ekleyince çalışır)

## ⚙️ Kurulum (GitHub Codespaces)
1. Reponu Codespaces'te aç
2. Terminalde:
   ```bash
   npm install
   npm run dev -- --host
   ```
3. Çıkan `https://...github.dev` adresini aç
4. “Push’a Abone Ol” butonuna tıkla → izin ver
5. “Test Bildirim Gönder” → bildirim çıkar 🎉

## 🔑 VAPID Key (Opsiyonel)
Gerçek push testleri için:
```bash
npm install -g web-push
web-push generate-vapid-keys
```
- Public Key → `App.vue` içine koy
- Private Key → sunucu tarafında kullanılacak

📱 iOS Safari için:
1. HTTPS bağlantısı açık olmalı
2. Siteyi “Ana Ekrana Ekle”
3. Uygulamadan açıp push’a abone ol
