# DeepWork Public (보관)

이전 DeepWork 데스크톱 앱(0.7.x 이하)의 공개 소개·배포 허브였던 저장소입니다.
2026-12-09 에 소개 페이지를 내리고 저장소를 보관했습니다.

지금 DeepWork 는 아래 주소에서 제공합니다.

- 제품 소개: <https://deepwork.brain-crew.com/>
- 공식 다운로드: <https://deepwork.brain-crew.com/download>
- 개인정보처리방침: <https://deepwork.brain-crew.com/privacy.html>

## 계속 제공하는 주소

이미 설치된 이전 앱과 외부에 등록한 항목이 읽는 주소라 그대로 둡니다.
기준 주소는 `https://braincrew-lab.github.io/deepwork-public` 입니다.

| 경로 | 읽는 곳 |
| --- | --- |
| `/` | 새 홈페이지로 이동합니다. `#downloads`·`#primary-download`·`#windows-download` 로 들어오면 새 다운로드 페이지로 이동합니다(이전 앱의 업데이트 안내 링크). |
| `/releases/stable.json` | 이전 앱의 업데이트 확인 |
| `/deepcode/latest.json`, `/deepcode/install.sh`, `/deepcode/install.ps1` | DeepCode CLI 설치와 업데이트 |
| `/privacy/deepwork-chrome-bridge/` | Chrome 웹 스토어 DeepWork Chrome Bridge 항목(`khklcdfoafkbllfoiecjmjfnafmelihg`)의 개인정보처리방침 주소 |
| `/hwpx-form-fill/`, `/assets/forms/hwpx-form-fill-example.hwpx` | 이전에 배포한 사용 안내서가 가리키는 HWPX 양식 채우기 예시 |
| `/windows-first-install-reset.ps1` | 이전 앱(MSIX) 테스트 PC 초기화 스크립트 |
| [GitHub Releases](https://github.com/braincrew-lab/deepwork-public/releases) | 이전 앱 설치 파일, DeepCode CLI, 이전 앱이 첫 실행 때 받는 VM 이미지와 `install-policy.json` |

`releases/`, `updates/`, `docs/` 의 문서는 보관 전 운영 기준을 적은 기록입니다.

## 바꿀 일이 생기면

보관을 풀어야 푸시와 Pages 배포가 됩니다. `main` 에 푸시하면
`.github/workflows/pages.yml` 이 저장소 루트를 그대로 게시합니다.
주소를 없앨 때는 위 표의 읽는 곳을 먼저 옮깁니다.

## Windows 첫 설치 초기화

이전 앱의 패키지, 서비스, 앱 데이터, 실행 기록, VM 캐시, 등록 정보, 로컬 테스트 인증서를 지우는 스크립트입니다.
`-ResetWindowsVirtualization` 을 주면 HCS/HNS 를 멈추고 `VirtualMachinePlatform` 을 끄며 재부팅이 필요합니다.
버려도 되는 전용 Windows 테스트 PC 의 관리자 PowerShell 에서만 실행합니다.

바꾸지 않고 계획만 보기:

```powershell
$u='https://braincrew-lab.github.io/deepwork-public/windows-first-install-reset.ps1';$p=Join-Path $env:TEMP 'windows-first-install-reset.ps1';Invoke-WebRequest -UseBasicParsing $u -OutFile $p;if((Get-FileHash $p -Algorithm SHA256).Hash.ToLowerInvariant() -ne '0fef3e3650fd185acda96dfcc338e290fe6ca3716e7629074e95dd9c1d0246a1'){throw 'DeepWork reset script hash mismatch'};& powershell.exe -NoProfile -ExecutionPolicy Bypass -File $p -WhatIf -ResetWindowsVirtualization
```

초기화하고 재부팅:

```powershell
$u='https://braincrew-lab.github.io/deepwork-public/windows-first-install-reset.ps1';$p=Join-Path $env:TEMP 'windows-first-install-reset.ps1';Invoke-WebRequest -UseBasicParsing $u -OutFile $p;if((Get-FileHash $p -Algorithm SHA256).Hash.ToLowerInvariant() -ne '0fef3e3650fd185acda96dfcc338e290fe6ca3716e7629074e95dd9c1d0246a1'){throw 'DeepWork reset script hash mismatch'};& powershell.exe -NoProfile -ExecutionPolicy Bypass -File $p -ConfirmFactoryReset -ResetWindowsVirtualization -Restart
```

체크섬은 [`windows-first-install-reset.ps1.sha256`](windows-first-install-reset.ps1.sha256) 에 있습니다.

## 라이선스

공개 저장소이지만 오픈소스가 아닙니다. 이 저장소의 웹 페이지, 릴리스 메타데이터, 그래픽, 제품 이름, 설치 파일은
브레인크루의 자산입니다. [LICENSE](LICENSE) 와 [NOTICE.md](NOTICE.md) 를 봅니다.
