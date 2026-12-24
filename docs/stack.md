# 도구 스택

| 분류 | 사용 | 메모 |
|---|---|---|
| 엔진 | Unity 6.3 LTS (6000.3) | URP 2D 템플릿 |
| 도트 | 2D Pixel Perfect, 2D Aseprite Importer, 2D Tilemap Extras | |
| 입력 | Input System | 키보드 + 패드 (스팀덱 대응) |
| 카메라 | Cinemachine | |
| 버전관리 | Git + Git LFS + GitHub | GitHub CLI(`gh`) |
| AI | Claude Code + Unity MCP | |
| 도트 툴 | Aseprite | |
| 스팀 연동 | Steamworks.NET | 4단계에서 도입 |

## 도트 초기 설정

- 스프라이트: Filter Mode Point, Compression None, PPU 전 에셋 통일
- Pixel Perfect Camera: Assets PPU = 스프라이트 PPU, Reference Resolution 320×180 또는 640×360
- Quality: Anti Aliasing 끄기, 임포트 설정은 Preset으로 저장

## Git 초기 설정

- Project Settings → Editor: Visible Meta Files, Asset Serialization = Force Text
- `.gitignore`: GitHub 공식 Unity 템플릿
- `.gitattributes`: 이미지·사운드·폰트 LFS, Unity YAML은 UnityYAMLMerge
- 같은 씬을 두 명이 동시에 수정하지 않기