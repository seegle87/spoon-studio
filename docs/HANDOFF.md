# 이어서 작업하기 (인계 메모)

마지막 갱신: 2026-11-30

## 지금 상태
- 설계 문서 승인 완료, 1단계 구현 계획 작성 완료. **코드는 아직 없다.**
- 진행 방식: **Subagent 방식**(작업마다 구현 에이전트 + 검토 에이전트, `superpowers:subagent-driven-development`)으로 하기로 정했다.
- 다음에 할 일: 계획의 **Task 0(개발 환경) → Task 1(앱 뼈대 + 설정 저장)**.

## 새 PC에서 할 일
1. 이 저장소를 받는다.
2. 개발 도구를 설치한다(Task 0):
   ```powershell
   corepack enable
   corepack prepare pnpm@latest --activate
   winget install --id Rustlang.Rustup -e
   rustup default stable-x86_64-pc-windows-msvc
   winget install --id Microsoft.VisualStudio.2022.BuildTools -e --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
   ```
   새 터미널에서 `pnpm --version; rustc --version; cargo --version`이 모두 나오면 된다.
3. Claude Code에서 이 폴더를 열고 이렇게 요청한다:
   > docs/HANDOFF.md 읽고, 1단계 계획(docs/superpowers/plans/2026-11-30-phase1-foundation.md)을 Subagent 방식으로 Task 1부터 진행해줘.

## 지금까지 정한 것 (이유 포함)
- **참고 대상**: 상용 프로그램 ZIZI(구니, 비공개 소스). 기능 목록은 설치 폴더의 화면 파일 이름과 설정 항목 이름으로만 파악했다. **ZIZI의 코드, 이미지, 문구, 디자인은 보지도 옮기지도 않는다**(소스 침해 방지). 새 PC에서도 ZIZI 설치 파일을 분석하지 않는다.
- **스푼 연동**: 앱 안에 spoon.me를 띄우고, 스푼 웹의 `getUserMedia`를 가로채 우리 엔진이 섞은 소리를 넣는다. 사용자는 지금 PC 웹으로 방송하므로, 이 방법이면 비공개 송출 API를 분석하지 않아도 된다.
- **오디오 엔진**: Rust 네이티브 엔진을 직접 만든다. 처음에는 Chromium 기반을 골랐다가 바꿨다. 바꾼 이유는 우리 앱 소리를 뺀 시스템 소리 캡처(에코 방지)와 VST3(3단계)가 필요해서다. ZIZI의 `@sopia-bot/audio-engine`(MIT)은 소스 없는 바이너리라 쓰지 않는다.
- **사용자 환경**: 방송할 때 헤드폰을 쓴다(에코 제거는 3단계). 테스트용 두 번째 계정이 있다. 테스트하는 동안에는 ZIZI를 꺼 둔다.
- **Task 3(가능/불가 시험)은 사용자가 실방송을 켜야 한다.** 실패하면 멈추고 상의한다.

## 전체 단계 (설계 문서 3장)
1 기반 → 2 라이브(봇 전체, 채팅창, 프리셋) → 3 오디오 확장(에코 제거, VST3, 효과음, STT) → 4 자동화(워크플로, 확장) → 5 부가(스티커, 이미지, 메모, 대시보드, 다시보기, 백업)
