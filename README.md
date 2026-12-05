# VoiceMeeter Potato v3.1.2.2 — License Bypass Patcher

Binary patcher for VoiceMeeter Potato x64 (educational/CTF reverse engineering).

> **Legal note:** This tool is for personal, educational use only.  
> VoiceMeeter is donationware by [VB-Audio](https://vb-audio.com). If you use it regularly, please donate.

---

## What it does

Patches `voicemeeter8x64.exe` on disk so VoiceMeeter opens without:
- Nag / registration dialog
- "Unregistered license" label in the UI
- Stripe watermark overlay
- Transparent/broken background

No extra launchers or scripts needed — just run the patched EXE directly.

---

## Requirements

- VoiceMeeter Potato v3.1.2.2 installed  
  (`C:\Program Files (x86)\VB\Voicemeeter\voicemeeter8x64.exe`)
- PowerShell (Windows 10/11)
- Run as Administrator

---

## Usage

1. **Close VoiceMeeter completely** (check Task Manager)
2. Open PowerShell as Administrator
3. Run:
   ```powershell
   powershell -ExecutionPolicy Bypass -File VoiceMeeterDiskPatch.ps1
   ```
4. The patched file is saved as `voicemeeter8x64_patched.exe` in the same folder
5. Rename it to `voicemeeter8x64.exe` (replace the original), or run it directly

---

## Patches applied

| # | File offset | Description |
|---|-------------|-------------|
| 1 | `0x1201E2` | NOP hash-mismatch JNZ (WM_CREATE crash guard 1/3) |
| 2 | `0x1201FF` | NOP RSA-fail JNZ (WM_CREATE crash guard 2/3) |
| 3 | `0x120216` | NOP init-fail JNZ (WM_CREATE crash guard 3/3) |
| 4 | `0x24D8E`  | NOP nag countdown JGE (suppress dialog) |
| 5 | `0x0FADE`  | NOP JNZ in hash checker (force return registered) |
| 6 | `0x11FB41` | JMP over stripe/watermark draw block |
| 7 | `0x11FA59` | JMP over "Unregistered license" label block |
| 8 | `0x0F961`  | Redirect MD5 CALL to code cave stub |
| 9 | `0x1346FE` | Code cave: hardcode correct MD5 → RSA key buffer |
| 10 | `0xC5839`  | NOP stripe-flag write (FUN_1400c61a0) |
| 11 | `0xC5B87`  | NOP stripe-flag write (FUN_1400c6470) |
| 12 | `0xF7D7E`  | NOP stripe-flag write (FUN_1400f8850, path 1) |
| 13 | `0xF7D86`  | NOP stripe-flag write (FUN_1400f8850, path 2) |
| 14 | `0xE09AF`  | JMP over stripe draw (FUN_1400e0e20) |
| 15 | `0x108624` | JMP over stripe draw (FUN_140107e50, check 1) |
| 16 | `0x10867D` | JMP over stripe draw (FUN_140107e50, check 2) |
| 17 | `0x10BF4D` | JMP over stripe draw (FUN_14010cb10) |

---

## Technical notes

- **Code cave** at `.text` padding (`VA 0x1401352FE`, file `0x1346FE`): hardcodes  
  the original EXE's MD5 (`95 FD 4E 14 FA 2F DB 54 2B 9E 75 E7 C8 94 B0 F2`)  
  into the RSA key buffer so decryption succeeds even on a modified binary.
- **Stripe flag** (`[obj+0x519a0]`): written from heap-allocated object (not BSS),  
  so NOPing writes alone is insufficient; all render-side JZ branches are also patched.
- Patcher verifies original bytes before each patch and aborts if the binary doesn't match.

---

## Files

| File | Description |
|------|-------------|
| `VoiceMeeterDiskPatch.ps1` | Main disk patcher — creates `voicemeeter8x64_patched.exe` |
| `VoiceMeeterPatch.ps1` | In-memory patcher (run while VoiceMeeter is open, suppresses nag) |

---

## Disclaimer

For educational/research purposes only. Do not distribute patched binaries.
