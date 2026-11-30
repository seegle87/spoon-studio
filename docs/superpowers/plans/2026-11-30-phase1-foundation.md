# Spoon Studio 1단계(기반) 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 이 단계가 끝나면 앱 안에 스푼 웹을 띄우고, Rust 엔진이 섞은 마이크 소리와 시스템 소리를 스푼 웹 방송에 넣을 수 있다. 채팅 이벤트를 받아 표시하고, 입장 인사 봇 하나가 돌아간다.

**Architecture:** Electron 메인 창에 스푼 웹(`WebContentsView`, `persist:spoon`)과 앱 UI 패널을 함께 둔다. Rust 엔진(napi-rs 애드온)은 `utilityProcess`에서 돌고, 섞은 PCM을 `MessagePort`로 스푼 뷰 렌더러에 보낸다. 렌더러의 AudioWorklet이 이를 MediaStream으로 바꿔 가로챈 `getUserMedia`의 결과로 돌려준다. 스푼의 WebSocket 메시지는 넣어 둔 코드가 관찰해서 내부 이벤트로 변환한다.

**Tech Stack:** Electron + electron-vite + React + TypeScript, pnpm, vitest. Rust(stable, msvc) 쪽은 napi-rs, `windows` 크레이트(WASAPI), rubato(리샘플), nnnoiseless, rtrb(lock-free 링버퍼).

**Spec:** `docs/superpowers/specs/2026-11-30-spoon-studio-design.md`

## Global Constraints

- 대상 OS: Windows 10 2004 이상만 지원한다.
- ZIZI의 코드, 압축된 JS, 이미지, 아이콘, 문구, 디자인은 열지도 옮기지도 않는다. 이름과 UI는 독자적으로 만든다.
- 스푼 웹 뷰는 `nodeIntegration: false`, `contextIsolation: true`, `partition: 'persist:spoon'`으로 띄운다.
- 스푼 인증 정보는 저장하지 않는다. 세션은 Chromium partition에만 있다. 프로토콜 기록에서는 토큰, 쿠키, 다른 사용자 개인정보를 지운다.
- 오디오 형식: 48kHz, 스테레오, f32. 프레임은 10ms(480 샘플/채널)다.
- 마이크부터 스푼 웹 스트림까지 추가 지연은 50ms 이하로 한다.
- 실시간 오디오 스레드에서는 메모리 할당과 잠금을 쓰지 않는다.
- 봇: 같은 사용자 재인사 쿨다운 기본 10분, 전체 전송 속도 기본 3초에 1건, 내 방송에서만 동작, 켜고 끄는 스위치가 있다.
- 설정 파일은 `%APPDATA%/spoon-studio/config.json`에 두고, 버전 필드를 가진다.
- ZIZI(`Gooni.exe`)가 실행 중이면 봇을 켤 때 경고한다.
- 스푼과 연동이 끊겨도 앱은 멈추지 않고 "연결 끊김"을 표시한다.

## Review Focus

1. **방송 중에 마이크 장치를 뽑을 때:** 해당 소스만 무음 처리되고, 시스템 소리와 방송은 계속돼야 한다. UI에는 장치 끊김을 표시한다. → Task 5, Task 9
2. **방송 중에 엔진 프로세스가 죽을 때:** 스푼 쪽 스트림은 끊기지 않고 무음을 내보내다가, 엔진이 재시작되면 소리가 돌아와야 한다. → Task 7, Task 8
3. **스푼 웹이 새로고침되거나 페이지를 이동할 때:** `getUserMedia` 가로채기와 WebSocket 관찰이 다시 설치돼야 한다. → Task 3
4. **한꺼번에 입장이 30명 몰릴 때:** 봇이 3초에 1건을 넘기지 않아야 하고, 60초 넘게 밀린 인사는 버려야 한다. → Task 12
5. **설정 파일이 깨졌거나 예전 버전일 때:** 앱이 기본값으로 켜지고, 원본 파일은 `.bak`으로 남겨야 한다. → Task 1

---

### Task 0: 개발 환경 준비 (사용자 직접 설치)

현재 PC에는 Node v24만 있고 Rust, pnpm이 없다. 아래는 사용자가 직접 설치한다.

- [ ] Rust: rustup 설치 후 `rustup default stable-x86_64-pc-windows-msvc`
- [ ] Visual Studio 2022 Build Tools의 "C++를 사용한 데스크톱 개발" 워크로드
- [ ] pnpm: `corepack enable` 후 `corepack prepare pnpm@latest --activate`
- [ ] 확인: `rustc --version`, `cargo --version`, `pnpm --version`가 모두 버전을 출력하면 된다.

### Task 1: 앱 뼈대 + 설정 저장

**Files:**
- Create: `package.json`, `electron.vite.config.ts`, `tsconfig*.json`, `src/main/index.ts`, `src/renderer/index.html`, `src/renderer/main.tsx`, `src/renderer/App.tsx`
- Create: `src/main/config.ts`, `src/shared/config-schema.ts`
- Test: `src/main/config.test.ts`

**Interfaces:**
- Produces: `AppConfig` 타입(`version: 1`, `audio: AudioSettings`, `bot: GreetingBotSettings`, `window: {width, height, maximized}`)
- Produces: `loadConfig(dir: string): AppConfig`, `saveConfig(dir: string, cfg: AppConfig): void`, `DEFAULT_CONFIG`
- Produces: `AudioSettings = {micDeviceId: string|null, micVolume: number /*0..2*/, micMuted: boolean, micNoiseSuppression: boolean, systemEnabled: boolean, systemVolume: number, systemMuted: boolean}`
- Produces: `GreetingBotSettings = {enabled: boolean, template: string /*기본 "{nickname}님 어서오세요"*/, cooldownMs: number /*600000*/, minIntervalMs: number /*3000*/}`

- [ ] **Step 1:** electron-vite React-TS 템플릿으로 뼈대를 만들고, `pnpm dev`로 빈 창이 뜨는지 확인한다.
- [ ] **Step 2: 실패하는 테스트 작성**
  - `loads defaults when file missing`: 파일이 없으면 `loadConfig(tmp)`가 `DEFAULT_CONFIG`와 같다.
  - `round-trips saved config`: `saveConfig` 후 `loadConfig`의 결과가 같다.
  - `corrupted file falls back and keeps backup`: `config.json`에 `"{oops"`가 있으면 기본값을 돌려주고, `config.json.bak`에 원래 내용이 남는다.
  - `fills missing fields from defaults`: `{version:1, audio:{micVolume:0.5}}`만 있으면 `micVolume===0.5`이고, 나머지는 기본값이다.
  - `unknown future version falls back`: `version: 99`이면 기본값을 돌려주고 `.bak`을 만든다.
- [ ] **Step 3:** `pnpm vitest run src/main/config.test.ts`를 실행해 FAIL을 확인한다.
- [ ] **Step 4:** `config.ts`를 구현한다(쓸 때는 임시 파일에 쓴 뒤 rename한다). main에서 `app.getPath('appData')/spoon-studio`를 쓴다.
- [ ] **Step 5:** 테스트가 PASS하는지 확인하고 커밋한다: `feat: app skeleton and versioned config`

### Task 2: 스푼 웹 뷰 + 화면 배치

**Files:**
- Create: `src/main/spoon-view.ts`, `src/main/url-policy.ts`, `src/preload/spoon.ts`, `src/preload/app.ts`
- Modify: `src/main/index.ts`
- Test: `src/main/url-policy.test.ts`

**Interfaces:**
- Produces: `isSpoonUrl(url: string): boolean`, `createSpoonView(win: BrowserWindow): WebContentsView`, 오른쪽 패널 폭 상수 `PANEL_WIDTH = 320`

- [ ] **Step 1: 실패하는 테스트 작성:** `isSpoonUrl`
  - true: `https://www.spoon.me/kr`, `https://spoon.me/live/123`, 스푼 하위 도메인
  - false: `https://spoon.me.evil.com`, `http://spoon.me`(http), `https://google.com`, `javascript:alert(1)`
  - 실제 스푼 하위 도메인 목록은 Task 3에서 관찰한 결과로 보충한다.
- [ ] **Step 2:** 테스트를 실행해 FAIL을 확인한다.
- [ ] **Step 3:** 구현한다.
  - 창 이동(`will-navigate`)과 새 창 열기(`setWindowOpenHandler`)에서 스푼 주소가 아니면 `shell.openExternal`로 외부 브라우저에서 연다.
  - User-Agent는 Electron 표기를 뺀 일반 Chrome 문자열로 바꾼다.
  - 창 크기가 바뀌면 뷰의 bounds를 다시 계산한다.
- [ ] **Step 4:** 테스트 PASS를 확인한다. 수동 확인: 로그인한 뒤 앱을 다시 켜도 로그인 상태가 유지돼야 한다(완료 기준 1).
- [ ] **Step 5:** 커밋한다: `feat: embedded spoon web view`

### Task 3: 가능/불가 시험 (사용자와 실방송 필요, go/no-go)

**선행:** Task 2. 사용자가 본인 계정으로 테스트 방송을 켜고, 두 번째 계정으로 입장하고, 채팅하고, 좋아요를 누른다. ZIZI는 꺼 둔다.

**Files:**
- Create: `src/preload/spoon-inject/gum-hook.ts`(getUserMedia 가로채기), `src/preload/spoon-inject/ws-observer.ts`, `src/main/protocol-recorder.ts`, `src/shared/redact.ts`
- Create: `docs/spoon-protocol.md`, `test/fixtures/spoon/*.json`(개인정보를 지운 샘플)
- Test: `src/shared/redact.test.ts`

**Interfaces:**
- Produces: `installGumHook(provider: () => Promise<MediaStream>): void`. 지금은 440Hz 테스트 톤을 쓰고, Task 8에서 엔진 스트림으로 바꾼다.
- Produces: `installWsObserver(onFrame: (f: {dir:'in'|'out', url:string, data:string, at:number}) => void): void`
- Produces: `redact(obj: unknown): unknown`
- Produces: 채팅 전송 경로 결정(WebSocket 전송인지 입력창 조작인지). `docs/spoon-protocol.md`에 기록한다.

- [ ] **Step 1: 실패하는 테스트 작성:** `redact`
  - 키 이름이 `token|authorization|cookie|password|refresh` 계열(대소문자 무시, 중첩 포함)이면 값을 `"[REDACTED]"`로 바꾼다.
  - JWT 형태의 문자열(`xxx.yyy.zzz` base64url)은 값 위치와 상관없이 지운다.
  - 다른 사용자의 `nickname`과 `id`는 `user_1`, `user_2`처럼 일관된 가명으로 바꾼다.
- [ ] **Step 2:** FAIL을 확인한 뒤 구현하고 PASS를 확인한다.
- [ ] **Step 3:** 훅을 구현한다. 넣어 둔 코드는 문서가 시작되기 전에 설치한다. 새로고침이나 SPA 이동 후에도 다시 설치되는지 `did-navigate`와 `did-navigate-in-page`에서 확인한다(Review Focus 3). 기록은 개발 모드에서만 켜고, `redact`를 거친 뒤에만 저장한다.
- [ ] **Step 4: 실방송 확인 (사용자와 함께)**
  - (a) 테스트 톤이 두 번째 계정 청취 화면에서 들리는지
  - (b) 입장, 채팅, 좋아요, 선물 메시지가 기록되는지
  - (c) 앱이 보낸 테스트 채팅 한 건이 방에 표시되는지
- [ ] **Step 5:** `docs/spoon-protocol.md`에 이벤트 구분 기준과 채팅 전송 경로를 적고, 샘플을 fixture로 저장한다.
- [ ] **Step 6: go/no-go 판단:** (a)~(c) 중 하나라도 안 되면 **여기서 멈추고 사용자와 다시 논의한다.** 다른 방법으로 몰래 바꾸지 않는다.
- [ ] **Step 7:** 커밋한다: `feat: spoon integration spike (gum hook, ws observer)`

### Task 4: Rust 엔진 — 믹서 핵심 (순수 로직)

Task 1~3과 나란히 진행해도 된다.

**Files:**
- Create: `engine/Cargo.toml`(workspace), `engine/core/src/{lib.rs,mixer.rs,meter.rs,limiter.rs,frame.rs}`
- Test: `engine/core/src/mixer.rs` 안의 `#[cfg(test)]`

**Interfaces:**
- Produces: `pub const SAMPLE_RATE: u32 = 48_000; pub const FRAME: usize = 480; pub const CHANNELS: usize = 2;`
- Produces: `pub enum SourceId { Mic, System }`, `pub struct SourceParams { volume: f32, muted: bool }`
- Produces: `pub struct Mixer`, `Mixer::new() -> Self`, `set_params(&mut self, id: SourceId, p: SourceParams)`, `process(&mut self, mic: Option<&[f32]>, system: Option<&[f32]>, out: &mut [f32]) -> Levels`
  - 입력과 출력은 모두 interleaved이고 길이는 `FRAME*CHANNELS`다. `None`이면 무음으로 처리한다.
- Produces: `pub struct Levels { mic: Level, system: Level, master: Level }`, `pub struct Level { peak: f32, rms: f32 }`

- [ ] **Step 1: 실패하는 테스트 작성**
  - `sums_sources_with_gain`: mic=0.2(volume 1.0) + system=0.1(volume 2.0)이면 out=0.4다.
  - `muted_source_is_silent`: mic muted이면 out은 system만 남는다.
  - `none_input_is_silence`: 둘 다 `None`이면 out은 모두 0이다.
  - `limiter_bounds_output`: mic=0.9, system=0.9, 볼륨 2.0이어도 모든 |out| ≤ 1.0이다.
  - `levels_report_peak_and_rms`: 진폭 0.5 사인파 입력이면 peak≈0.5, rms≈0.354(±0.01)다.
  - `process_does_not_allocate`: `assert_no_alloc` 크레이트로 `process` 호출 중 할당이 없음을 확인한다.
- [ ] **Step 2:** `cargo test -p core`를 실행해 FAIL을 확인한다.
- [ ] **Step 3:** 구현한다. 리미터는 소프트 니(knee) 방식이고, 임계값 0.9 위에서 tanh 곡선을 쓴다.
- [ ] **Step 4:** PASS를 확인하고 커밋한다: `feat(engine): mixer core`

### Task 5: Rust 엔진 — WASAPI 캡처 (마이크 + 우리 앱을 뺀 process loopback)

**Files:**
- Create: `engine/capture/src/{lib.rs,devices.rs,mic.rs,process_loopback.rs,resample.rs}`, `engine/cli/src/main.rs`
- Test: `engine/capture/src/resample.rs`의 단위 테스트, `engine/capture/tests/smoke.rs`(`#[ignore]`, 실제 장치 필요)

**Interfaces:**
- Consumes: Task 4의 `FRAME`, `SAMPLE_RATE`, `CHANNELS`
- Produces: `pub fn list_input_devices() -> Result<Vec<Device>, CaptureError>`, `pub struct Device { id: String, name: String, is_default: bool }`
- Produces: `pub fn start_mic(device_id: Option<&str>, tx: rtrb::Producer<f32>) -> Result<CaptureHandle, CaptureError>`
- Produces: `pub fn start_system_excluding(pid: u32, tx: rtrb::Producer<f32>) -> Result<CaptureHandle, CaptureError>`
- Produces: `pub enum CaptureError { ProcessLoopbackUnsupported, DeviceNotFound(String), DeviceLost, Os(i32) }`
- Produces: `CaptureHandle`는 drop하면 멈추고, `fn lost(&self) -> bool`를 가진다.

- [ ] **Step 1: 실패하는 테스트 작성:** `resample`
  - 44.1kHz 모노 1초 사인파를 넣으면 48kHz 스테레오 48000프레임(±1)이 나오고, 주파수가 유지된다(영교차 수로 확인).
- [ ] **Step 2:** FAIL을 확인한 뒤 rubato로 구현하고 PASS를 확인한다.
- [ ] **Step 3:** 마이크 캡처(공유 모드, 이벤트 구동)와 process loopback(`ActivateAudioInterfaceAsync` + `AUDIOCLIENT_ACTIVATION_TYPE_PROCESS_LOOPBACK`, `PROCESS_LOOPBACK_MODE_EXCLUDE_TARGET_PROCESS_TREE`)을 구현한다. 지원하지 않는 OS이면 `ProcessLoopbackUnsupported`를 돌려준다. 장치가 빠지면(`AUDCLNT_E_DEVICE_INVALIDATED`) `lost()=true`가 되고 스레드는 정상 종료한다(Review Focus 1).
- [ ] **Step 4:** CLI `engine-cli record --seconds 5 --exclude-pid <pid> out.wav`로 수동 확인한다.
  - 마이크 소리와, 유튜브 등 다른 앱 소리가 녹음돼야 한다.
  - `--exclude-pid`로 지정한 앱의 소리는 녹음되지 않아야 한다.
  - 녹음 중 USB 마이크를 뽑아도 CLI가 죽지 않고 "device lost"를 출력해야 한다.
- [ ] **Step 5:** 커밋한다: `feat(engine): wasapi mic and process-loopback capture`

### Task 6: Rust 엔진 — 처리 체인 + 노이즈 제거

**Files:**
- Create: `engine/core/src/chain.rs`, `engine/core/src/denoise.rs`
- Test: 같은 파일 안의 테스트

**Interfaces:**
- Produces: `pub trait Processor: Send { fn process(&mut self, buf: &mut [f32]); fn set_enabled(&mut self, on: bool); }`. 3단계의 에코 제거와 VST3도 이 trait로 끼운다.
- Produces: `pub struct Chain { .. }`, `Chain::push(Box<dyn Processor>)`, `Chain::process(&mut self, buf: &mut [f32])`
- Produces: `pub struct Denoise`(nnnoiseless 기반, 480샘플 프레임, 채널별 상태)
- Modify: `Mixer`에 소스별 `Chain`을 두고, `Mixer::chain_mut(id) -> &mut Chain`을 추가한다.

- [ ] **Step 1: 실패하는 테스트 작성**
  - `disabled_denoise_is_bypass`: 꺼져 있으면 출력이 입력과 비트 단위로 같다.
  - `denoise_reduces_white_noise`: 백색 잡음(rms 0.1) 1초를 넣으면 출력 rms가 0.05보다 작다.
  - `chain_runs_in_order`: 두 개의 테스트 Processor(+1, ×2)를 넣으면 1.0 → 4.0이 된다.
- [ ] **Step 2:** FAIL → 구현 → PASS. nnnoiseless 입력 스케일(i16 범위)로 변환하는 것에 주의한다.
- [ ] **Step 3:** 커밋한다: `feat(engine): processing chain and denoise`

### Task 7: napi 애드온 + utilityProcess 엔진 호스트

**Files:**
- Create: `engine/node/src/lib.rs`(napi-rs), `engine/node/package.json`
- Create: `src/engine-host/index.ts`(utilityProcess 진입점), `src/main/engine-supervisor.ts`, `src/shared/engine-protocol.ts`
- Test: `src/main/engine-supervisor.test.ts`

**Interfaces:**
- Consumes: Task 4~6
- Produces (napi): `class NativeEngine { constructor(excludePid: number); listDevices(): Device[]; setAudio(s: AudioSettings): void; start(): void; stop(): void; onFrame(cb: (pcm: Float32Array) => void): void; onEvent(cb: (e: EngineEvent) => void): void }`
- Produces: `EngineEvent = {type:'levels', mic, system, master} | {type:'device-lost', source:'mic'|'system'} | {type:'system-unsupported'} | {type:'error', message}`
- Produces: `EngineSupervisor`
  - `start(): void`
  - `setAudio(s: AudioSettings): void`
  - `attachPcmPort(port: MessagePortMain): void`
  - `on('event', (e: EngineEvent) => void)`
  - `on('status', (s: 'running'|'restarting'|'stopped') => void)`
  - 최근 `AudioSettings`를 기억했다가, 재시작하면 다시 적용한다.
- 레벨 이벤트는 초당 25회로 줄여서 보낸다. PCM 프레임은 10ms마다 하나씩 port로 보낸다(Float32Array transfer).

- [ ] **Step 1: 실패하는 테스트 작성** (utilityProcess 대신 가짜 fork 함수를 주입한다)
  - `restarts after crash`: 자식이 exit(1)하면 500ms 안에 다시 fork되고, status가 `restarting`을 거쳐 `running`이 된다.
  - `reapplies settings after restart`: 재시작 뒤 첫 메시지가 마지막 `setAudio` 값이다.
  - `gives up after 5 crashes in 60s`: status가 `stopped`가 되고 error 이벤트가 나간다.
- [ ] **Step 2:** FAIL → 구현 → PASS를 확인한다.
- [ ] **Step 3:** `pnpm build:engine`(napi build, release)을 만들고, 앱에서 엔진이 뜨면서 레벨 이벤트가 로그에 찍히는지 수동으로 확인한다. `excludePid`에는 `process.pid`(main)를 넣는다. 프로세스 트리를 빼는 방식이라 렌더러와 스푼 뷰의 소리도 함께 빠진다.
- [ ] **Step 4:** 커밋한다: `feat: native engine addon and supervised utility process`

### Task 8: 스푼 뷰 오디오 브리지 (엔진 PCM → MediaStream)

**Files:**
- Create: `src/preload/spoon-inject/pcm-ring.ts`, `src/preload/spoon-inject/engine-worklet.ts`(AudioWorkletProcessor), `src/preload/spoon-inject/engine-stream.ts`
- Modify: `src/preload/spoon.ts`(port 받기), `src/main/spoon-view.ts`(`MessageChannelMain`을 만들어 엔진 쪽과 스푼 뷰 쪽에 나눠 줌)
- Modify: Task 3의 `installGumHook` provider를 테스트 톤에서 엔진 스트림으로 바꾼다.
- Test: `src/preload/spoon-inject/pcm-ring.test.ts`

**Interfaces:**
- Produces: `class PcmRing { constructor(capacityFrames: number); push(frame: Float32Array): void; pull(out: Float32Array /*128*2 interleaved*/): void; stats(): {underruns: number, overflows: number, fillFrames: number} }`
- Produces: `createEngineStream(port: MessagePort): Promise<MediaStream>`

- [ ] **Step 1: 실패하는 테스트 작성:** `PcmRing`
  - `pull on empty fills zeros and counts underrun`
  - `push beyond capacity drops oldest and counts overflow`
  - `pull returns pushed samples in order across 480/128 boundary`: 480샘플 프레임 3개를 넣고 128씩 꺼내도 순서가 그대로다.
  - `prebuffers 20ms before first output`: 채워진 양이 960샘플보다 적으면 무음을 내보낸다.
- [ ] **Step 2:** FAIL → 구현 → PASS를 확인한다. 용량은 100ms, 목표 채움은 20ms다.
- [ ] **Step 3:** 엔진이 재시작되는 동안에는 워크릿이 무음을 계속 내보내서 MediaStream이 끊기지 않게 한다(Review Focus 2). 수동 확인: 방송 중에 작업 관리자에서 엔진 프로세스를 강제 종료하면 청취 쪽에서 잠깐 조용해졌다가 소리가 돌아와야 한다.
- [ ] **Step 4: 지연 측정:** 마이크에 박수를 치고 스푼 뷰 스트림을 녹음해서 비교한다. 추가 지연이 50ms 이하인지 확인하고, 결과를 `docs/spoon-protocol.md`의 "오디오 측정" 절에 적는다.
- [ ] **Step 5:** 커밋한다: `feat: route engine audio into spoon getUserMedia`

### Task 9: 오디오 패널 UI + 제어 IPC

**Files:**
- Create: `src/renderer/panels/AudioPanel.tsx`, `src/renderer/components/LevelMeter.tsx`, `src/main/ipc-audio.ts`
- Modify: `src/preload/app.ts`
- Test: `src/renderer/panels/AudioPanel.test.tsx`(testing-library)

**Interfaces:**
- Consumes: `EngineSupervisor`, `AppConfig.audio`
- Produces (preload API): `window.studio.audio.listDevices(): Promise<Device[]>`, `.set(patch: Partial<AudioSettings>): Promise<void>`, `.onLevels(cb)`, `.onEngineEvent(cb)`

- [ ] **Step 1: 실패하는 테스트 작성**
  - 볼륨 슬라이더를 움직이면 `set({micVolume})`가 불린다.
  - 음소거 버튼을 누르면 `micMuted`가 토글된다.
  - `device-lost(mic)` 이벤트가 오면 "마이크 연결 끊김" 표시가 나타난다(Review Focus 1).
  - `system-unsupported` 이벤트가 오면 시스템 소리 스위치가 비활성화되고 안내 문구가 나온다.
- [ ] **Step 2:** FAIL → 구현 → PASS를 확인한다. 바뀐 값은 즉시 엔진에 적용하고, 설정 저장은 500ms 디바운스한다. 패널 하단에 "헤드폰 사용을 권장합니다"를 안내한다.
- [ ] **Step 3:** 수동 확인: 방송 중에 볼륨, 음소거, 장치를 바꾸면 끊김 없이 바로 적용돼야 한다(완료 기준 2, 3).
- [ ] **Step 4:** 커밋한다: `feat: audio control panel`

### Task 10: 스푼 이벤트 변환기 + 연결 상태

**Files:**
- Create: `src/shared/spoon-event.ts`, `src/main/spoon-adapter.ts`, `src/main/connection-monitor.ts`
- Test: `src/main/spoon-adapter.test.ts`(Task 3 fixture 사용), `src/main/connection-monitor.test.ts`

**Interfaces:**
- Consumes: `installWsObserver`의 frame, `docs/spoon-protocol.md`
- Produces: `type SpoonEvent = {type:'join'|'chat'|'like'|'gift', user:{id:string, nickname:string}, payload: Record<string, unknown>, at:number}`
- Produces: `parseFrame(f): SpoonEvent | null`. 모르는 형식이면 null을 돌려주고, 던지지 않는다.
- Produces: `ConnectionMonitor`. 상태는 `'connected'|'disconnected'|'not-live'`이고, 소켓이 닫히거나 60초 동안 프레임이 없으면 `disconnected`가 된다.
- Produces: `isOwnLive(): boolean`. 판별 기준은 Task 3 문서를 따른다.

- [ ] **Step 1: 실패하는 테스트 작성**
  - fixture마다 기대하는 `SpoonEvent`가 나온다(입장, 채팅, 좋아요, 선물 각 1개 이상).
  - 깨진 JSON이나 모르는 type이면 null이 나오고 예외가 없다.
  - 가짜 시계 기준으로 60초 동안 프레임이 없으면 `disconnected`, 새 프레임이 오면 `connected`가 된다.
- [ ] **Step 2:** FAIL → 구현 → PASS를 확인한다.
- [ ] **Step 3:** 커밋한다: `feat: spoon event adapter and connection monitor`

### Task 11: 이벤트 로그 + 상단 상태바

**Files:**
- Create: `src/renderer/panels/EventLog.tsx`, `src/renderer/components/StatusBar.tsx`
- Test: `src/renderer/panels/EventLog.test.tsx`

**Interfaces:**
- Consumes: `SpoonEvent`, 연결 상태
- Produces (preload): `window.studio.events.on(cb)`, `window.studio.connection.on(cb)`

- [ ] **Step 1: 실패하는 테스트 작성**
  - 이벤트 종류별로 한 줄씩 표시된다(예: "입장: 닉네임").
  - 최근 500건만 남는다.
  - `disconnected`이면 상태바에 "연결 끊김"이 표시된다(완료 기준 4, 6).
- [ ] **Step 2:** FAIL → 구현 → PASS를 확인하고 커밋한다: `feat: event log and status bar`

### Task 12: 입장 인사 봇

**Files:**
- Create: `src/main/bots/greeting-bot.ts`, `src/main/chat-sender.ts`, `src/main/zizi-detect.ts`, `src/renderer/panels/BotToggle.tsx`
- Test: `src/main/bots/greeting-bot.test.ts`, `src/main/zizi-detect.test.ts`

**Interfaces:**
- Consumes: `SpoonEvent`, `isOwnLive()`, `GreetingBotSettings`, 채팅 전송 경로(Task 3)
- Produces: `class GreetingBot { constructor(deps: {send: (text: string) => Promise<void>, now: () => number, isOwnLive: () => boolean}, settings: GreetingBotSettings); handle(e: SpoonEvent): void; tick(): void; update(s: GreetingBotSettings): void }`
- Produces: `renderTemplate(t: string, vars: {nickname: string}): string`
- Produces: `isZiziRunning(list: () => Promise<string[]>): Promise<boolean>`. 프로세스 이름 `Gooni.exe` 또는 `ZIZI.exe`를 찾는다.

- [ ] **Step 1: 실패하는 테스트 작성** (가짜 시계)
  - 입장하면 `"{nickname}님 어서오세요"`를 닉네임으로 바꿔 보낸다.
  - 같은 사용자가 9분 뒤 다시 들어오면 보내지 않고, 10분 1초 뒤에는 보낸다.
  - 30명이 동시에 입장하면, 3초마다 최대 1건씩 보낸다(Review Focus 4).
  - 60초 넘게 대기열에 있던 인사는 버린다(Review Focus 4).
  - `enabled=false`이거나 `isOwnLive()=false`이면 보내지 않는다.
  - `send`가 실패해도 봇이 멈추지 않고 다음 인사를 진행한다.
  - `isZiziRunning`: 목록에 `Gooni.exe`가 있으면 true다.
- [ ] **Step 2:** FAIL → 구현 → PASS를 확인한다.
- [ ] **Step 3:** 봇 스위치를 켤 때 ZIZI가 실행 중이면 "ZIZI의 봇과 인사가 중복될 수 있습니다" 경고를 띄운다.
- [ ] **Step 4:** 커밋한다: `feat: greeting bot with cooldown and rate limit`

### Task 13: 1단계 완료 검증 (사용자와 실방송)

ZIZI는 꺼 두고, 두 번째 계정을 사용한다.

- [ ] 1. 앱을 다시 켜도 로그인이 유지된다.
- [ ] 2. 마이크와 시스템 소리가 섞여 송출되고, 두 번째 계정에서 들린다. 스푼 웹이 재생하는 소리는 되먹임되지 않는다.
- [ ] 3. 방송 중에 볼륨, 음소거, 장치를 바꾸면 끊김 없이 바로 적용된다.
- [ ] 4. 입장과 채팅 이벤트가 이벤트 로그에 표시된다.
- [ ] 5. 두 번째 계정으로 들어오면 인사가 1번만 나오고, 바로 나갔다가 다시 들어와도 쿨다운이 지켜진다.
- [ ] 6. 네트워크를 잠깐 끊으면 "연결 끊김"이 표시되고 앱은 멈추지 않는다. 다시 연결되면 복구된다.
- [ ] 결과를 `docs/phase1-acceptance.md`에 기록하고 커밋한다.
