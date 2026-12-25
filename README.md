# Knight Online 2641 — Offset & Pointer Haritası

Knight Online **Patch 2641** istemcisi için tersine mühendislik ile doğrulanmış bellek, işaretçi, VTable, fonksiyon ve yapı ofset haritası.

- **ImageBase:** `0x00400000`
- **OEP:** `0x005EE0EE` · **WinMain:** `0x00EE1600` · **TimeDateStamp:** `0x6B2B18CE`
- **PE SHA-256:** `C4078380B1943281FC89DA6A1D3B159920F800798D84BEF8C5184A8B8445530A`
- **Kaynak:** Statik analiz (Hex-Rays) + RTTI (955 sınıf / 888 VTable, %100 kapsama)

## İçerik

| # | Bölüm | Kayıt Sayısı |
|---|-------|-------------:|
| 1 | Ana global işaretçiler ve motor durumu (`KO_PTR_*`) | 125 |
| 2 | Oyun tablo işaretçileri (`CN3TableBase<*>`) | 101 |
| 3 | VTable (sanal metot tablosu) adresleri (`KO_VFT_*`) | 894 |
| 4 | Fonksiyon adresleri ve paket işleyicileri (`KO_FNC_*`, `KO_OPC_*`) | 688 |
| 5 | Karakter yapı ofsetleri (`CPlayerMySelf` / `CPlayerBase`) | 107 |
| 6 | Varlık haritası ofsetleri (`CPlayerOtherMgr`) | 6 |
| 7 | Ana oyun sahnesi ve UI pencere ofsetleri (`CGameProcMain`) | 387 |
| 8 | Parti listesi ve parti üyesi yapı ofsetleri (`CUIPartyOrForce`) | 42 |
| 9 | Envanter, skill bar, loot, genie, pet ve UI iç ofsetleri (`KO_OFF_*`) | 207 |
| 10 | `.tbl` tablo satır yapısı (row struct) alan ofsetleri | 232 |

Toplam **2.789 doğrulanmış kayıt** (`225` işaretçi, `894` VTable, `491` fonksiyon, `168` paket opcode ve `942+` yapı/UI ofseti). Her kayıt Türkçe işlev açıklaması içerir; sade ve okunabilir bir yapı için AoB/XSIG imzaları çıkarılmıştır.

## Dosya

- [`ko-2641-offsets.txt`](ko-2641-offsets.txt) — Tam 2641 pointer, VTable, fonksiyon, opcode ve ofset haritası.

## Notlar

- Tüm adresler ve ofsetler, dosya başlığında `PE SHA-256` değeri verilen **Patch 2641** sürümüne özeldir.
- Eğitim, araştırma ve uyumluluk analizi amaçlı paylaşılmıştır.
