![töre — açık Türkçe güvenlik dili](assets/tore-banner.svg)

`töre`, yapay zekâ çağında makinenin sınırını derleme zamanında çizen açık bir Türkçe güvenlik dilidir. Türkçenin kanıt kipi (`onayladı` `-dı` / `onaylamış` `-mış`) ve yasak ekleri (`-ma/-me`) üzerine kuruludur: **maskesiz sır dışarı çıkamaz, onaysız dış veri emir olamaz.**

![.töre v0.2 derleme-zamanı kapı örnekleri](assets/tore-akis.svg)

## 3 Durak

| Durak | Adres | Ne bulunur? |
|---|---|---|
| **01 · Resmî site** | [tore-dili.org](https://tore-dili.org) | Çerezsiz, izleyicisiz Türkçe giriş, canlı kapı ve sınırlar |
| **02 · Açık çekirdek** | [torelang/tore](https://github.com/torelang/tore) | `.töre v0.2` (`64` komut, ISO C99), `14` `Lean 4` sözleşme teoremi, `Mühür-240 v1.0`, ana makale taslağı (`TR` / `EN`) |
| **03 · Açık sicil** | [Düşünme Alışkanlığa Dönüşünce](https://doi.org/10.5281/zenodo.24801140) · [Kurultay: Karar Kapısı](https://doi.org/10.5281/zenodo.25159491) | Önceki Zenodo ön-baskıları ve kavram DOI'leri *(hakem denetiminden geçmemiştir)* |

## 60 Saniyede Çevrimdışı Doğrulama

```sh
# 1. .töre v0.2 saf C99 derleyicisi (64 komut, 48/48 test, gen2 == gen3, ASan+UBSan)
make -C dil verify

# 2. Lean 4.37.1 sözleşme kanıtı (14 teorem, 0 sorryAx)
~/.elan/bin/lean kanit/ToreV02IfcKanit.lean

# 3. Mühür-240 v1.0 Türkçe dilbilimsel ölçüm kümesi (iki açık yüzey tabanı)
python3 olcum/uret_muhur_240.py && python3 olcum/eval_muhur_240_acik.py
```

## Neyi kanıtlamadık?

- **Örtük akış:** Yalnız açık bilgi akışı denetlenir; sır değerine bakıp dallanma kapsam dışıdır.
- **İşletim sistemi yalıtımı ve yan kanallar:** Derleyici çekirdek kumkutusu sağlamaz; zamanlama, güç ve önbellek yan kanalları kapsam dışıdır.
- **Onayın niteliği ve kusursuzluk:** Biçimsel tipler onay izinin varlığını denetler; `gen2 == gen3` belirlenimliliği gösterir, hatasızlığı kanıtlamaz.
- **Dış denetim:** Açık çekirdek ve ön-baskılar henüz hakem denetiminden veya bağımsız dış denetimden geçmemiştir.

Tam liste [torelang/tore](https://github.com/torelang/tore#neyi-kanıtlamadık) deposundadır.

## İletişim ve PGP

- E-posta: `iletisim@tore-dili.org`
- PGP anahtarı: [tore-dili.org/pgp.asc](https://tore-dili.org/pgp.asc)
- Parmak izi: `C141 9797 4C14 7D89 1A62 9887 3C04 9B30 9E94 B843`

---

## English summary

**`töre`** is an open, zero-dependency, integer-only ISO C99 compile-time security language modeled on Turkish evidential morphology (`-dı` witnessed vs `-mış` hearsay) and prohibition suffixes (`-ma/-me`). Unmasked secrets fail compilation (`rc=3`); unapproved external data cannot enter command sinks (`rc=4`).

- Official site (no cookies, no trackers): [tore-dili.org](https://tore-dili.org)
- Core repository (`.töre v0.2`, `14` Lean 4 theorems, `Mühür-240 v1.0`): [torelang/tore](https://github.com/torelang/tore)
- Prior Zenodo records (not peer-reviewed): [When Deliberation Becomes Habit](https://doi.org/10.5281/zenodo.24801140) · [Kurultay: Decision Gate](https://doi.org/10.5281/zenodo.25159491)
- Contact & PGP: `iletisim@tore-dili.org` · [tore-dili.org/pgp.asc](https://tore-dili.org/pgp.asc)
