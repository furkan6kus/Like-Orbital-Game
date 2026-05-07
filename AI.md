# Yapay zekâ yardımı bildirimi (WTP — Proje 1)

Bu proje geliştirilirken **Cursor** ve **Gemini** AI araçlarından algoritma tasarımı, dairesel hareket matematiği ve hata ayıklama konularında yardım alınmıştır. **Like-Orbital-Game** projesindeki yörünge / kaçınma mekaniği, itch.io’daki [Orbital v2.3.2](https://jamiemcclenaghan.itch.io/orbital) (Jamie McClenaghan) oyunundan esinlenerek saf JavaScript ve HTML5 Canvas ile yeniden kodlanmıştır.

---

## Kullanılan araçlar (özet)

- **Cursor** — kod iskeleti, canvas döngüsü, çarpışma ve ses entegrasyonu adımlarında öneri ve düzenleme.
- **Gemini** — seçenekleri karşılaştırma ve matematiksel ifadeleri doğrulama (isteğe bağlı sohbet).

## Nerede yardım alındı?

1. **İlk iskelet** — Tek `index.html`, `requestAnimationFrame`, `Math.sin` / `Math.cos` ile dairesel hareket.
2. **Yörünge değiştirme** — `hedefYaricap` / `gecerliYaricap`, lerp ile yumuşak geçiş.
3. **Engeller ve çarpışma** — dizi yapısı, `Math.hypot` ile daire–daire kontrolü.
4. **Skor, yeniden başlatma, yıldız alanı, zorluk** — durum sıfırlama ve paralaks arka plan.
5. **Ses ve autoplay** — `new Audio()`, kullanıcı tıklaması sonrası `play()`, SFX tetikleme.
6. **Türkçe yorumlar ve `AI.md` formatı** — rubrikle uyumlu dokümantasyon.

## Kullanılan örnek istekler (özet)

- “Canvas’ta merkez etrafında sin/cos ile dönen oyuncu; kütüphane yok.”
- “Space ile iç/dış yarıçap, lerp, çarpışma, oyun bitti.”
- “Skor, Yeniden Dene, yıldızlar, zorluk artışı.”
- “Müzik döngü + iki SFX; autoplay için Başlat tıklaması; hover pointer.”

*(Tam prompt ve yanıt dökümü istenirse Cursor / Gemini geçmişinden dışa aktarılabilir.)*

## Kendi katkı

- Oynanış kararları, sayısal ince ayar (hız, süre, ses seviyesi), görsel renkler ve README / sunum içeriği projeye özgü şekilde grup tarafından tamamlanacaktır.
- Ses dosyaları telifsiz kaynaklardan seçilip `ses/` klasörüne konur.

---

*Bu dosya rubrik gereği güncellenir; yeni AI kullanımı olursa tarih ve kısa madde eklenir.*
