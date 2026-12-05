## Proje Hakkında

Kapalı alanlarda GPS sinyali duvarlardan geçerken zayıfladığı için konum tahmininde kullanılamamaktadır. Bu projede, konumu önceden bilinen sabit referans cihazlarından (**çapa / anchor**) alınan gürültülü mesafe ölçümleri kullanılarak bir hedefin iki boyutlu $(x, y)$ konumu **Doğrusal Olmayan En Küçük Kareler** yöntemiyle tahmin edilmiştir.

Hazır optimizasyon çözücüleri kullanılmadan aşağıdaki üç yöntem Python ve NumPy ile sıfırdan kodlanmış ve karşılaştırılmıştır:
1. **Gradyan İnişi (GD)**
2. **Adam**
3. **Gauss-Newton (GN)**

---

## Matematiksel Model

- **Artık (Residual):** $r_i(p) = \sqrt{(x - x_i)^2 + (y - y_i)^2 + \varepsilon} - d_i$ ($\varepsilon = 10^{-12}$, sıfıra bölmeyi önlemek için)
- **Amaç Fonksiyonu:** $f(p) = \frac{1}{2}\sum_{i=1}^{M} r_i(p)^2$
- **Jakobiyen ve Gradyan:** $J_{i,1} = \frac{x - x_i}{\|p - a_i\|_2}$, $J_{i,2} = \frac{y - y_i}{\|p - a_i\|_2}$, $\nabla f(p) = J(p)^T r(p)$
- **Yöntemler:**
  - **GD:** $p_{k+1} = p_k - \alpha \nabla f(p_k)$
  - **Adam:** Birinci ve ikinci moment ortalamaları ($m_k, v_k$) ile uyarlamalı adım güncellemesi
  - **Gauss-Newton:** $(J^T J)\Delta p_k = -J^T r_k$, $p_{k+1} = p_k + \Delta p_k$

---

## Kurulum ve Çalıştırma

### Gerekli Kütüphaneler
```bash
pip install numpy scipy pandas matplotlib ipywidgets
```

Tüm rastgele ölçümlerde tekrarlanabilirlik için `SEED = 42` sabitlenmiştir. Google Colab defteri açıldığında `Çalışma Zamanı → Tümünü Çalıştır` seçeneği ile baştan sona hatasız çalışır ve en alttaki hücrede etkileşimli (`ipywidgets`) canlı demo açılır.

---

## Temel Deney Sonuçları (`SEED = 42`)

### 1. Ana Karşılaştırma (200 Bağımsız Deneme, $\sigma = 0{,}25\text{ m}$, 4 Köşe Çapa)

| Yöntem | Ort. Hata (m) | RMSE (m) | İterasyon (Ort ± Std) | Süre (ms) | Yakınsama |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Gradyan İnişi (GD) | 0,2286 ± 0,1246 | 0,2604 | 74,2 ± 9,0 | 1,386 ± 0,237 | %100,0 |
| Adam | 0,2286 ± 0,1246 | 0,2604 | 252,1 ± 16,1 | 6,089 ± 0,484 | %100,0 |
| Gauss-Newton (GN) | 0,2286 ± 0,1246 | 0,2604 | 5,7 ± 0,7 | 0,175 ± 0,053 | %100,0 |

### 2. Öne Çıkan Bulgular
- **Yakınsama Hızı:** Dengeli çapa yerleşiminde üç yöntem de aynı konum doğruluğuna ulaşmakta; ancak Gauss-Newton ortalama **5,7 iterasyonla** en hızlı ve en kararlı sonucu vermektedir.
- **Çapa Yerleşimi:** Çapalar 4 köşe yerine dar bir duvara toplandığında $J^T J$ koşul sayısı `1,3`'ten `38,3`'e yükselmekte, konum hatası 3 kattan fazla artmakta ve GD'nin yakınsama oranı **%51'e** düşmektedir. Adam ve Gauss-Newton ise %100 yakınsamayı korumaktadır.
- **Öğrenme Oranı (`lr`):** GD `lr = 1,0` değerinde kararsızlaşırken, Adam geniş bir `lr` aralığında çalışmakta, Gauss-Newton ise öğrenme oranı gerektirmeden 5 iterasyonda çözüm üretmektedir.
- **Hareketli Hedef Takibi (40 Adım):** Gauss-Newton adım başına ortalama **4,5 iterasyon** (toplam 179 iterasyon) ile en düşük işlem yükünü sağlamıştır.

---

## Birim Testleri

Kodun doğruluğunu kontrol etmek için 6 adet otomatik (`assert`) birim testi uygulanmıştır:
1. Analitik gradyan vs. merkezi sonlu fark kontrolü (`fark < 1e-7`)
2. Gürültüsüz ($\sigma = 0$) tam yakınsama testi (`hata < 1e-4 m`)
3. Kendi Gauss-Newton çözücümüz vs. `scipy.optimize.least_squares` doğrulaması (`fark < 1e-5 m`)
4. Başlangıç noktası tam çapa üzerindeyken ($p_0 = (0,0)$) sıfıra bölme (`NaN`) koruması testi
5. Aynı doğru üzerindeki çapalarda tekil matris ($\kappa(J^T J) = \infty$) tespiti
6. Aynı `SEED = 42` ile tekrarlanabilirlik testi

---

## Kaynakça

- `[1]` F. Zafari, A. Gkelias, and K. K. Leung, "A Survey of Indoor Localization Systems and Technologies," *IEEE Communications Surveys & Tutorials*, vol. 21, no. 3, pp. 2568–2599, 2019.
- `[2]` I. Guvenc and C.-C. Chong, "A Survey on TOA Based Wireless Localization and NLOS Mitigation Techniques," *IEEE Communications Surveys & Tutorials*, vol. 11, no. 3, pp. 107–124, 2009.
- `[3]` J. Nocedal and S. J. Wright, *Numerical Optimization*, 2nd ed. New York, NY, USA: Springer, 2006.
- `[4]` D. P. Kingma and J. Ba, "Adam: A Method for Stochastic Optimization," in *Proc. 3rd International Conference on Learning Representations (ICLR)*, San Diego, CA, USA, 2015.
