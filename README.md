# China Industrial Embedded Hardware Sourcing Library (`hardware-data`)

Complete verified library of **120 PDFs** (`2,367` pages, `271.93 MB` uncompressed) covering Chinese industrial ARM SBCs/SoMs (Rockchip RK3568J / RK3588J & NXP i.MX8MP reference), wide-temperature (`-30°C ~ +85°C`) LVDS/eDP LCD panels, USB-to-CVBS capture modules, compiled supplier contact dossiers, and hardware compliance matrices.

## Repository Contents
- [`hardware_data/`](./hardware_data/) — Single folder containing `hardware_data.zip` split into **25 chunks** (`hardware_data.zip.001` – `hardware_data.zip.025`, strictly `<= 10.0 MB` each) + `CHECKSUMS.sha256`
- [`MANIFEST.md`](./MANIFEST.md) — Human-readable verification manifest for all 120 PDFs (size, page count, SHA-256, original source URL)
- [`manifest.json`](./manifest.json) — Machine-readable manifest

## Reassemble & Verify `hardware_data.zip`

- **Expected SHA-256:** `0F1E4D73788D7016B4C1612D534B0837D1ACDDDE290B3306391C4841F39F3865`

### Windows (CMD)
```cmd
cd hardware_data
copy /b hardware_data.zip.* ..\hardware_data.zip
certutil -hashfile ..\hardware_data.zip SHA256
```

### Windows (PowerShell)
```powershell
cd hardware_data
$out = [System.IO.File]::Create("..\hardware_data.zip")
Get-ChildItem "hardware_data.zip.*" | Sort-Object Name | ForEach-Object {
  $bytes = [System.IO.File]::ReadAllBytes($_.FullName)
  $out.Write($bytes, 0, $bytes.Length)
}
$out.Dispose()
(Get-FileHash ..\hardware_data.zip -Algorithm SHA256).Hash
```

### Linux / macOS
```bash
cd hardware_data
cat hardware_data.zip.* > ../hardware_data.zip
sha256sum ../hardware_data.zip
```

### 7-Zip
Right-click `hardware_data/hardware_data.zip.001` -> **7-Zip -> Extract Here**.
