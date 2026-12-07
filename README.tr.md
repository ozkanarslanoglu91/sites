# OpenAI Sites ile JavaScript ve TypeScript geliştirme

OpenAI Sites, OpenAI üzerinde barındırılan siteleri oluşturmak ve dağıtıma hazırlamak için iki paket sağlar.

| Paket | Görevi |
| --- | --- |
| [`@openai/create-sites`](packages/create-sites) | Komut satırından yeni bir ChatGPT Sites projesi oluşturur. |
| [`@openai/sites-vite-plugin`](packages/sites-vite-plugin) | Dağıtım için gereken üst verileri ve Drizzle veritabanı geçişlerini Vite derlemesine ekler. |

## Yerel geliştirme

Depo Vite 8 ve Node.js 22.13 veya üzeriyle çalışır. Paketler aynı [pnpm çalışma alanında](https://pnpm.io/) yer alır. Depo klasöründe şu komutları çalıştırın.

```sh
pnpm install
pnpm check
```

Eklenti testleri örnek projeleri Vite ile gerçekten derler. Tek bir denetim çalıştırmak için aşağıdaki komutları kullanabilirsiniz.

| Komut | İşlem |
| --- | --- |
| `pnpm build` | Çalışma alanındaki bütün paketleri derler. |
| `pnpm test` | Paketlerin testlerini çalıştırır. |
| `pnpm typecheck` | TypeScript türlerini denetler. |
| `pnpm lint` | Kodun proje kurallarına uyumunu denetler. |
| `pnpm format` | Dosyaları projenin biçim kurallarına göre düzenler. |
| `pnpm check` | Biçimlendirme, kod ve tür denetimleri, derleme ve testleri birlikte çalıştırır. |

## Katkı ve lisans

Her değişikliği bir amaca odaklayın. Kullanıcının veya çağıran uygulamanın görebildiği davranış değiştiğinde bu davranışı kapsayan bir test ekleyin. Çekme isteği açmadan önce `pnpm check` çalıştırın.

[Güvenlik sorunu bildirme](SECURITY.md) · [MIT lisansı](LICENSE) · [İngilizce belge](README.md)
