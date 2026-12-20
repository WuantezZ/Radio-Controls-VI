# Radio Controls · v1.0.0

[English](#english) · [Türkçe](#türkçe)

## English

Control volume, seek and switch tracks from the GTA VI radio wheel using an Xbox controller or keyboard. The panel changes with the source so you can see which actions are available without leaving the wheel.

**Required** — Windows x64, [VISE](https://github.com/letilav0/VISE) and **VICE HITS v1.1.0** or another host implementing `RadioPanelV1`. This separate ASI needs a compatible host. Unmodified GTA6 Custom Radio v1.9.2 does not provide the bridge.

### Install

1. Close the game and install the compatible host first.
2. Extract `RadioControls-v1.0.0.zip`. Copy `plugins/RadioControls.asi` into `vodka-win64/plugins/`, alongside `gta6-custom-radio.asi`.
3. Start the game and open the radio wheel in a vehicle. To uninstall, close the game and remove only `RadioControls.asi`.

### Controls

Keep the vehicle radio wheel open. On the default Xbox layout, hold D-pad Left. Release any trigger already held when opening the wheel, then press it again to seek.

| Action | Xbox | Keyboard | Availability |
|---|---|---|---|
| Seek backward / forward | LT / RT | `U` / `O` | Broadcasts with timing data and seek support |
| Volume down / up | B / Y | `9` / `0` | Game stations, VICE HITS and Spotify |
| Restart / skip segment | View / Menu | `-` / `=` | Game stations |
| Previous / next track | View / Menu | `-` / `=` | VICE HITS and Spotify |
| Pause / resume | RS | `P` | VICE HITS and Spotify |
| Cycle sources | X | `.` | VICE HITS when multiple sources are available |
| Toggle track repeat | LS | `[` | Local and archive tracks |

**RS** and **LS** mean clicking the right and left sticks. A light trigger press seeks 1 second. A full press or keyboard input seeks 5 seconds. Hold to repeat. Volume changes by 5 points per step. Punctuation keys follow the US keyboard layout.

**Spotify** — Start a song in Spotify, select VICE HITS, then press X or `.` with the wheel open. Available commands depend on the player, account and broadcast.

### Compatibility and troubleshooting

- Game stations use broadcast segments. Skip can lead to a DJ break or an ad. Restart goes to the beginning of the current segment.
- Live streams and some talk stations may not expose timing data. If seeking is unavailable, the panel cannot move the broadcast.
- Use Spotify through VICE HITS. The separate `vi_radio.asi` uses the same station ID as the host and should not be loaded alongside it.
- If the panel is missing, verify that both ASI files are directly inside `plugins`. Check `vise.log` and `plugins/gta6-custom-radio/radio.log` after launching the game.

## Türkçe

Radyo menüsünden çıkmadan sesi değiştir, parçayı sar veya sıradaki yayına geç. Panel, seçtiğin kaynağa göre kullanılabilen Xbox ve klavye kontrollerini gösterir.

**Gereksinimler** — Windows x64, [VISE](https://github.com/letilav0/VISE) ve **VICE HITS v1.1.0** veya `RadioPanelV1` desteği bulunan başka bir oynatıcı. Radio Controls ayrı bir ASI dosyasıdır. Çalışması için uyumlu bir oynatıcı gerekir. Standart GTA6 Custom Radio v1.9.2 bu bağlantıyı sağlamaz.

### Kurulum

1. Oyunu kapat ve önce uyumlu oynatıcıyı kur.
2. `RadioControls-v1.0.0.zip` dosyasını çıkar. Paketteki `plugins/RadioControls.asi` dosyasını `vodka-win64/plugins/` içine, `gta6-custom-radio.asi` ile aynı klasöre kopyala.
3. Oyunu başlat, bir araca bin ve radyo menüsünü aç. Kaldırmak için oyunu kapatıp yalnızca `RadioControls.asi` dosyasını çıkar.

### Kontroller

Araçta radyo menüsünü açık tut. Varsayılan Xbox düzeninde sol yön tuşunu basılı tutarak açabilirsin. Menü açıldığında basılı olan gaz veya fren tetiğini önce bırak, ardından sarma için yeniden bas.

| İşlev | Xbox | Klavye | Kullanılabildiği yer |
|---|---|---|---|
| Geri / ileri sar | LT / RT | `U` / `O` | Süre bilgisi sağlayan yayınlar |
| Sesi azalt / artır | B / Y | `9` / `0` | Oyun radyoları, VICE HITS ve Spotify |
| Mevcut bölümü başa al / sonraki bölüme geç | View / Menu | `-` / `=` | Oyun radyoları |
| Önceki / sonraki parça | View / Menu | `-` / `=` | VICE HITS ve Spotify |
| Duraklat / devam et | RS | `P` | VICE HITS ve Spotify |
| Kaynak değiştir | X | `.` | Birden fazla kaynak varsa VICE HITS içinde |
| Parça tekrarını aç / kapat | LS | `[` | Yerel parçalar ve oyun arşivinden okunan parçalar |

**RS** sağ çubuğa, **LS** sol çubuğa basmak demek. Hafif tetik basışı 1 saniye, tam basış veya klavye 5 saniye sarar. Basılı tutunca işlem tekrarlanır. Ses her adımda 5 puan değişir. Klavye simgeleri ABD düzenine göredir. Türkçe klavyede noktalama tuşlarının yerleri değişebilir.

**Spotify** için uygulamada bir parça başlat. Oyunda VICE HITS'i seç ve radyo menüsü açıkken X veya `.` ile kaynak değiştir. Spotify'ın izin verdiği komutlar hesaba, cihaza ve yayına göre değişebilir.

### Uyumluluk ve sorun giderme

- Oyun radyolarında sonraki bölüm reklam veya DJ konuşması olabilir. Başa alma, o anki yayın bölümünün başlangıcına döner.
- Canlı yayınlar ve bazı konuşma radyoları süre bilgisi sunmayabilir. Bu durumda sarma kullanılamaz.
- Spotify’ı VICE HITS üzerinden seç. Ayrı `vi_radio.asi` aynı istasyon kimliğini kullandığı için iki eklentiyi birlikte yükleme.
- Panel görünmüyorsa iki ASI dosyasının da doğrudan `plugins` altında olduğunu kontrol et. Oyunu açtıktan sonra `vise.log` ve `plugins/gta6-custom-radio/radio.log` dosyalarına bak.

## Developer notes

The ZIP includes `src/panel.h` and `src/panel.cpp`. A compatible host calls `RadioPanelV1` once per radio tick, including when the wheel is closed. Pass a fresh, zero-initialized panel, a monotonic clock in milliseconds and the current XInput values. Apply commands only while the wheel is open. The host handles playback and drawing. See the header for the interface.
