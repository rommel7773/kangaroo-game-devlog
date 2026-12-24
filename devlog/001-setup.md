# #001 저장소와 개발 환경 세팅

- 날짜: 2026-12-24
- 단계: 0. 기반 셋업

## 목표

Git 저장소 2개(본체 비공개, 개발 일지 공개)와 AI 작업 규칙 준비.

## 한 일

- GitHub CLI(`gh`) 설치, 인증
- 본체 저장소: Unity용 `.gitignore`, LFS 설정(`.gitattributes`), AI 규칙(`CLAUDE.md`), 기획 템플릿(`GDD.md`)
- 개발 일지 저장소(이 저장소) 생성

## 결정

- 본체는 비공개: AI 클론이 쏟아지는 상황이라 소스와 아트는 공개하지 않음
- 커밋 작성자 이메일은 GitHub noreply 주소 사용
- 이미지·사운드·폰트는 Git LFS로 관리

## 다음 회차

Unity 6.3 LTS 프로젝트 생성, 도트 설정(PPU, Pixel Perfect Camera), 첫 빌드.