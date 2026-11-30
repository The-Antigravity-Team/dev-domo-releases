# Dev-Domo — 당신의 바이브코더 친구

> **로컬 우선(Local-First) AI-Native DevSecOps · 오픈소스 라이선스 · LLM FinOps 데스크톱 클라이언트**  
> 공식 홈페이지: https://dev-domo.ban-gravity.com/ · 다운로드: [GitHub Releases](https://github.com/The-Antigravity-Team/dev-domo-releases/releases)

---

## 1. 요약 (Summary)

**Dev-Domo**는 AI 코딩(바이브 코딩)으로 빠르게 만든 프로젝트가 배포 전에 **보안 사고**, **라이선스 분쟁**, **LLM API 비용 폭탄**을 겪지 않도록 지켜주는 데스크톱 보안·운영 도우미입니다.

### 왜 Dev-Domo인가요?
- **로컬 우선(Local-First) & 오프라인 내장 엔진**: 원격 서버가 꺼져 있거나 인터넷이 없어도 앱 내부의 Rust/SSOT 엔진이 즉시 스캔을 수행합니다.
- **소스코드·개인정보(PII) 최소 수집 원칙**: 파일 원본이나 회원·결제 원장을 분석 엔진 서버에 저장하지 않으며, 로컬에서 안전하게 정적 분석을 수행합니다.
- **초보자도 바로 고치는 2단계 눈높이 가이드**: 취약점 탐지에서 끝나지 않고, KISA 시큐어코딩·OWASP Top 10 기반의 **쉬운 개념 설명 + 복사 가능한 수정 예시**를 제공합니다.

---

## 2. 절차 (다운로드 및 설치 가이드)

[Releases 페이지](https://github.com/The-Antigravity-Team/dev-domo-releases/releases)에서 사용 중인 운영체제에 맞는 설치 파일을 다운로드하세요.

| 운영체제 | 추천 설치 파일 | 대안 파일 | 지원 아키텍처 |
| :--- | :--- | :--- | :--- |
| **Windows** | `Dev-Domo_*_x64-setup.exe` *(추천안)* | `Dev-Domo_*_x64_en-US.msi` | Windows 10 / 11 (x64) |
| **macOS** | `Dev-Domo_*_aarch64.dmg` | `Dev-Domo_aarch64.app.tar.gz` | Apple Silicon (M1 ~ M4) |
| **Linux** | `Dev-Domo_*_amd64.AppImage` *(추천안)* | `.deb` (Ubuntu/Debian), `.rpm` (Fedora/RHEL) | x86_64 |

### 베타 초기 배포 최초 실행 안내 (코드 서명 미적용)

현재 베타 버전은 OS 코드 서명 및 공증이 적용되기 전 단계이므로, 최초 실행 시 OS 보안 경고가 표시될 수 있습니다.

1. **Windows (`.exe` / `.msi`)**
   - SmartScreen 창이 뜨면 **`추가 정보`** 클릭 후 **`실행`** 버튼을 누르세요.
2. **macOS Apple Silicon (`.dmg`)**
   - `Dev-Domo.app`을 `Applications` 폴더로 드래그해 복사한 뒤, 최초 1회 아래 명령어를 터미널에서 실행하거나 **`시스템 설정 → 개인정보 보호 및 보안 → 그래도 열기`**를 클릭하세요.
   ```bash
   xattr -cr "/Applications/Dev-Domo.app"
   ```
3. **Linux (`.AppImage`)**
   - 다운로드한 파일에 실행 권한을 부여한 뒤 실행하세요.
   ```bash
   chmod +x Dev-Domo_*.AppImage
   ./Dev-Domo_*.AppImage
   ```

---

## 3. 예시 (6대 핵심 기능 및 활용 시나리오)

| 기능 탭 | 해결하는 문제 | 주요 동작 |
| :--- | :--- | :--- |
| **① 코드·의존성 보안 스캔** | API 키 하드코딩, SQLi/XSS, 취약한 패키지 | **63종 보안 규칙**(코드 44 + 웹 18 + OSV 의존성 1) 기반 Python AST · JS/TS Tree-sitter 정밀 탐지 및 증분 스캔 |
| **② 웹 URL 패시브 점검** | HTTPS·보안 헤더 누락, 민감 경로 노출 | 배포된 웹사이트 URL의 TLS 인증서, CSP/HSTS 헤더, 쿠키 보안 속성, 노출된 `.env`/`.git` 경로 점검 |
| **③ SPDX 라이선스 감사** | 상용 배포 시 GPL 등 카피레프트 분쟁 | 로컬 `node_modules`, `.venv`, `Cargo` 실제 의존성을 읽어 SPDX 기준 허용/주의/위험 라이선스 분류 |
| **④ 실시간 보안 권고 피드** | 최신 제로데이·취약점 대응 지연 | **KISA 보호나라 · CISA KEV · GitHub Advisory** 최신 보안 권고 통합 조회 및 내 스택 영향도 확인 |
| **⑤ LLM FinOps 비용 감사** | 무한 루프 호출, 과도한 모델 단가 폭탄 | 코드 내 LLM 비용 폭탄 5대 패턴 탐지 및 상용 모델 · 월정액 구독 · 로컬 Ollama(`$0`) 단가 시뮬레이션 |
| **⑥ 클라우드·프레임워크 가이드** | 배포 직전 인프라·프레임워크 보안 누락 | 7대 클라우드(Cloudflare, Vercel, Supabase, AWS, GCP, Azure, NCP) 및 11대 프레임워크 체크리스트 제공 |

---

## 4. 검증 방법 (설치 후 정상 동작 확인)

설치를 마친 뒤 아래 3단계로 정상 동작을 확인할 수 있습니다.

1. **앱 실행 확인**: 데스크톱 앱 실행 시 상단/대시보드에 `Dev-Domo` 메인 화면과 6대 탭이 정상 렌더링되는지 확인합니다.
2. **샘플 프로젝트 스캔**: 보유 중인 로컬 프로젝트 폴더를 선택해 **스캔 실행**을 누르면 `(mtime, size)` 기반 빠른 파일 수집 후 취약점·라이선스·비용 감사 결과가 표시됩니다.
3. **오프라인/원격 하이브리드 확인**: 네트워크 연결이 없어도 기본 SSOT 내장 엔진으로 스캔이 동작하며, 네트워크 연결 시 최신 권고 피드 및 원격 정밀 분석 서버와 자동 연동됩니다.

---

## 5. 용어집 (Glossary)

| 용어 | 설명 |
| :--- | :--- |
| **Local-First (로컬 우선)** | 클라우드 서버에 의존하지 않고 사용자 PC 내부에서 핵심 분석·데이터 처리를 우선 수행하는 설계 방식입니다. |
| **SSOT (단일 진실 공급원)** | 보안 규칙, 조치 가이드, LLM 단가표 등 기준 데이터를 한 곳에서 관리하여 CLI·서버·데스크톱 앱이 항상 동일한 결과를 내도록 보장하는 원칙입니다. |
| **SPDX** | 소프트웨어 패키지의 오픈소스 라이선스(MIT, Apache-2.0, GPL-3.0 등)를 표준화된 식별자로 표기하는 국제 규격입니다. |
| **OSV (Open Source Vulnerabilities)** | 오픈소스 패키지 생태계(npm, PyPI, Cargo 등)의 알려진 보안 취약점 데이터베이스 표준입니다. |
| **FinOps** | 클라우드 및 LLM API 사용 비용을 코드·인프라 수준에서 가시화하고 최적화하는 운영 관행입니다. |
| **SmartScreen / Gatekeeper** | Windows와 macOS에서 인터넷으로 다운로드한 미서명 실행 파일의 실행 여부를 확인하는 OS 내장 보안 보호 기능입니다. |
