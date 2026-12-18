# TunnelDeck

Cross-platform Flutter VPN client built around `Xray-core` and `sing-box`, with Windows Wintun TUN mode, subscription parsing (VLESS, VMess, Trojan), latency checks, and per-app routing.

## Features

- **Protocol Support**: Parses VLESS, VMess, and Trojan links and Base64 subscription URLs.
- **Desktop & Mobile UI**: Responsive Flutter 3 layout targeting Windows, macOS, Linux, Android, and iOS.
- **Dynamic Port Allocation & Cleanup**: Automatic local port selection and PID-based process cleanup for `xray` / `sing-box` child processes.
- **Per-App Routing**: Configurable application-specific routing rules.

## Setup

1. Install Flutter `3.x` and Dart `3.0+`.
2. Download the official tunneling binaries for your platform and place them in `assets/core/` (excluded from Git):
   - `xray.exe` from [XTLS/Xray-core](https://github.com/XTLS/Xray-core/releases)
   - `sing-box.exe` from [SagerNet/sing-box](https://github.com/SagerNet/sing-box/releases)
   - `wintun.dll` from [wintun.net](https://www.wintun.net/) (Windows TUN mode)
3. Configure optional backend credentials in `lib/core/secrets.dart` if using subscription/auth features.

```bash
git clone https://github.com/T58574/tunneldeck.git
cd tunneldeck

flutter pub get
flutter test
flutter run -d windows
```

## License

MIT. See [LICENSE](LICENSE).
