# HDRReset — Fix Lenovo Legion Pro 27UD-10 HDR Brightness Dimming

A small Windows utility for the **Lenovo Legion Pro 27UD-10 QD-OLED**.

Some users have reported that HDR brightness drops significantly after the monitor has been running for a while. HDRReset is a workaround for this issue.

## How it works

HDRReset uses **DDC/CI** to resend the monitor's **HDR Photo** mode command periodically.

It does **not** toggle Windows HDR or change the monitor's brightness setting.

* Refreshes HDR once on startup
* Automatically refreshes every 30 minutes
* Runs in the system tray
* Press `1` to refresh immediately

## Download

**[Download HDRReset.zip](https://github.com/ruhui12621-hub/legionpro27ud10HDRReset/releases/latest/download/HDRReset.zip)**

Extract the ZIP and run `Install.bat`.

The installer creates a Windows startup entry and launches HDRReset.
> [!IMPORTANT]
> Enable **DDC/CI** in your monitor's OSD settings.

Update: 

The current version supports HDR mode switching. Click the system tray icon to open the interactive interface.

## Compatibility

**Tested on:**

* Lenovo Legion Pro 27UD-10 QD-OLED
* Windows 10 / Windows 11 x64

The workaround uses:

`DDC/CI VCP 0xEF / 0x09` — HDR Photo

Other monitors may use different DDC/CI commands. Compatibility with other models is **not guaranteed**.

## Uninstall

1. Run the following command in **PowerShell** to remove HDRReset from startup and close the running program.

```powershell
Remove-Item -LiteralPath (Join-Path $env:APPDATA 'Microsoft\Windows\Start Menu\Programs\Startup\HDRReset.lnk') -Force -ErrorAction SilentlyContinue; Stop-Process -Name HDRReset -Force -ErrorAction SilentlyContinue
```

2. Manually delete the entire extracted program folder.

## Disclaimer

This is a **workaround**, not an official Lenovo fix.

<details>
<summary><strong>
我的显示设置（可选阅读） 
  </strong></summary>

Windows 设置：

<table>
  <tr>
    <td rowspan="2" valign="top">系统 > 屏幕 > HDR</td>
    <td>SDR 内容亮度：70</td>
  </tr>
  <tr>
    <td>自动 HDR：关</td>
  </tr>
</table>

OBS Studio:

文件 > 设置 > 高级 > SDR白电平 : 400 nits

显示器OSD:

Dolby Vision : 开

独占全屏游戏启用HDR会退出杜比视界，使用无边框窗口

</details>

## License

The original program code is available under the [BSD Zero Clause License (0BSD)](LICENSE). You are welcome to use, copy, modify, and redistribute it for any purpose, including commercial use, without attribution.

Third-party components and external reference data retain their own terms.

## Standalone HDR dimming firmware repair

This repair writes to the monitor's firmware and only supports an exact match to the verified firmware in the checked Flash range. It requires 64-bit Windows and a direct HDMI connection to an AMD GPU. **A failed or interrupted flash can brick the monitor.** [View the firmware repair project](https://github.com/ruhui12621-hub/lenovo-legion-27ud10-hdr-fix)
