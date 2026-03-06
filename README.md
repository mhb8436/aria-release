# ARIA - KWCAG 2.2 Web Accessibility Checker

KWCAG 2.2 (Korean Web Content Accessibility Guidelines) 기반 웹 접근성 자동 점검 도구입니다.
단일 실행 파일로 제공되며, 별도 런타임 설치 없이 사용할 수 있습니다.

## Requirements

- Chrome 또는 Chromium 브라우저가 설치되어 있어야 합니다
- Chrome 경로가 자동 감지되지 않으면 `CHROME_PATH` 환경변수를 설정하세요

## Download

[Releases](https://github.com/mhb8436/aria-release/releases) 페이지에서 운영체제에 맞는 바이너리를 다운로드하세요.

| 파일명 | 운영체제 |
|--------|----------|
| `aria-darwin-arm64` | macOS (Apple Silicon) |
| `aria-darwin-x64` | macOS (Intel) |
| `aria-linux-x64` | Linux (x86_64) |
| `aria-linux-arm64` | Linux (ARM64) |
| `aria-windows-x64.exe` | Windows (x86_64) |

### Windows 설치

1. [Releases](https://github.com/mhb8436/aria-release/releases) 에서 `aria-windows-x64.exe` 다운로드
2. 원하는 폴더에 저장 (예: `C:\tools\aria\`)
3. 해당 폴더를 PATH 환경변수에 추가 (선택)

#### PATH 환경변수 등록

```
1. Windows 키 + R > "sysdm.cpl" 입력 > 확인
2. [고급] 탭 > [환경 변수] 클릭
3. 시스템 변수 > Path 선택 > [편집]
4. [새로 만들기] > C:\tools\aria 입력 > [확인]
5. 새 명령 프롬프트(cmd) 또는 PowerShell 열기
```

등록 후 어디서든 `aria-windows-x64` 명령으로 실행할 수 있습니다.
파일 이름을 `aria.exe`로 변경하면 더 편리합니다:

```cmd
rename aria-windows-x64.exe aria.exe
```

#### Chrome 브라우저 경로 설정

ARIA는 다음 경로에서 Chrome을 자동으로 찾습니다:

```
C:\Program Files\Google\Chrome\Application\chrome.exe
C:\Program Files (x86)\Google\Chrome\Application\chrome.exe
%LOCALAPPDATA%\Google\Chrome\Application\chrome.exe
C:\Program Files\Microsoft\Edge\Application\msedge.exe
```

Chrome이 기본 경로에 설치되어 있다면 별도 설정이 필요 없습니다.
자동 감지가 되지 않는 경우 `CHROME_PATH` 환경변수를 설정하세요:

**CMD (명령 프롬프트):**
```cmd
set CHROME_PATH=C:\Program Files\Google\Chrome\Application\chrome.exe
aria scan https://example.com
```

**PowerShell:**
```powershell
$env:CHROME_PATH = "C:\Program Files\Google\Chrome\Application\chrome.exe"
.\aria.exe scan https://example.com
```

**영구 설정 (시스템 환경변수):**
```
1. Windows 키 + R > "sysdm.cpl" 입력 > 확인
2. [고급] 탭 > [환경 변수] 클릭
3. 시스템 변수 > [새로 만들기]
4. 변수 이름: CHROME_PATH
5. 변수 값: C:\Program Files\Google\Chrome\Application\chrome.exe
6. [확인] > 새 명령 프롬프트 열기
```

> Microsoft Edge도 지원됩니다. Edge만 설치된 환경에서는 자동으로 Edge를 사용합니다.

#### Windows SmartScreen 경고 해제

처음 실행시 "Windows에서 PC를 보호했습니다" 경고가 나타날 수 있습니다:

```
1. [추가 정보] 클릭
2. [실행] 클릭
```

또는 PowerShell에서 차단을 해제할 수 있습니다:

```powershell
Unblock-File -Path .\aria.exe
```

#### Windows 방화벽 허용

첫 실행시 Windows 방화벽 경고가 나타나면 [액세스 허용]을 클릭하세요.
ARIA는 Chrome 브라우저를 통해 대상 웹사이트에 접속하므로 네트워크 액세스가 필요합니다.

### macOS / Linux 설치

```bash
# 다운로드 후 실행 권한 부여
chmod +x aria-darwin-arm64

# PATH에 추가 (선택)
sudo mv aria-darwin-arm64 /usr/local/bin/aria
```

### macOS Gatekeeper 경고 해제

macOS에서 "확인되지 않은 개발자" 경고가 나타나면:

```bash
xattr -d com.apple.quarantine aria-darwin-arm64
```

## Usage

> 아래 예시에서 `aria`는 실행 파일 이름입니다.
> Windows에서 파일 이름을 변경하지 않았다면 `aria-windows-x64.exe`로 대체하세요.

### 단일 페이지 스캔

```bash
# 기본 스캔
aria scan https://example.com

# 상세 위반 내용 출력
aria scan https://example.com --verbose

# JSON 파일로 결과 저장
aria scan https://example.com -o result.json

# 타임아웃 설정 (밀리초)
aria scan https://example.com -t 60000
```

**Windows CMD 예시:**
```cmd
aria.exe scan https://www.gov.kr --verbose -o result.json
```

**Windows PowerShell 예시:**
```powershell
.\aria.exe scan https://www.gov.kr --verbose -o result.json
```

### 사이트 크롤링 (여러 페이지 스캔)

```bash
# 기본 크롤 (depth 3, 최대 50페이지)
aria crawl https://example.com

# 크롤 깊이와 최대 페이지 수 지정
aria crawl https://example.com --depth 2 --max-pages 20

# 동시 스캔 수 조절
aria crawl https://example.com --concurrency 5

# 결과 저장
aria crawl https://example.com -o crawl-result.json
```

### 리포트 생성

스캔 결과를 DB에 저장한 후, 다양한 형식의 리포트를 생성할 수 있습니다.

```bash
# 스캔하면서 DB에 저장
aria scan https://example.com --db scan.db

# HTML 리포트 생성
aria report --db scan.db --format html -o report.html

# Excel 리포트 생성
aria report --db scan.db --format excel -o report.xlsx

# JSON 리포트 생성
aria report --db scan.db --format json -o report.json
```

### 인증이 필요한 페이지 스캔

```bash
# 쿠키 파일 사용
aria scan https://example.com/mypage --cookie-file cookies.json

# 인증 스크립트 사용
aria scan https://example.com/mypage --auth-script login.js

# 수동 로그인 (브라우저 창이 열림)
aria scan https://example.com/mypage --interactive-login --no-headless
```

#### 쿠키 파일 형식 (cookies.json)

```json
[
  {
    "name": "session_id",
    "value": "abc123",
    "domain": "example.com",
    "path": "/"
  }
]
```

#### 인증 스크립트 형식 (login.js)

```javascript
export default async function(page) {
  await page.goto('https://example.com/login');
  await page.type('#username', 'user');
  await page.type('#password', 'pass');
  await page.click('#login-btn');
  await page.waitForNavigation();
}
```

### KWCAG 2.2 규칙 목록 확인

```bash
# 전체 33개 검사항목 조회
aria rules

# 특정 원칙별 조회
aria rules --principle 1
```

### CI/CD 연동

```bash
# 위반 발견시 exit code 1 반환
aria scan https://example.com --ci

# 허용 위반 수 설정
aria scan https://example.com --ci --threshold 5
```

## KWCAG 2.2 검사 항목 (33개)

| 원칙 | 항목 수 | 자동 검사 | 부분 자동 | 수동 |
|------|---------|-----------|-----------|------|
| 1. 인식의 용이성 | 9 | 4 | 4 | 1 |
| 2. 운용의 용이성 | 15 | 7 | 5 | 3 |
| 3. 이해의 용이성 | 7 | 2 | 4 | 1 |
| 4. 견고성 | 2 | 2 | 0 | 0 |
| **합계** | **33** | **15** | **13** | **5** |

## Output Formats

### HTML 리포트
- 요약 대시보드 (준수율, 원칙별 통계)
- 위반 항목 상세 (HTML 코드, 수정 가이드)
- KWCAG 2.2 전체 체크리스트 (33항목)

### Excel 리포트
- 요약 시트 (점검 URL, 일시, 준수율, 원칙별 통계)
- 상세 결과 시트 (위반별 KWCAG ID, 심각도, HTML, 대상 셀렉터)
- 체크리스트 시트 (33항목 통과/위반/해당없음 상태)

### JSON 리포트
- 프로그래밍 연동 및 CI/CD 파이프라인 통합용 구조화 데이터

## Troubleshooting

### Chrome/Chromium not found

```
Error: Chrome/Chromium not found. Install Chrome or set CHROME_PATH environment variable.
```

Chrome 또는 Edge가 설치되어 있는지 확인하고, 기본 경로가 아닌 곳에 설치했다면 `CHROME_PATH`를 설정하세요.

**Windows에서 Chrome 경로 확인:**
```cmd
where chrome
```
또는 Chrome 바로가기 > 우클릭 > 속성 > "대상" 경로를 확인하세요.

### 스캔 타임아웃

```
Error: Navigation timeout of 30000 ms exceeded
```

네트워크가 느리거나 페이지 로딩이 오래 걸리는 경우 타임아웃을 늘려주세요:
```bash
aria scan https://example.com -t 60000
```

### 리다이렉트 페이지 스캔 실패

일부 사이트는 여러 단계의 리다이렉트를 거칩니다.
ARIA는 자동으로 리다이렉트를 추적하고 최대 3회 재시도합니다.
그래도 실패하면 최종 URL을 직접 지정해보세요:
```bash
# 리다이렉트 최종 도착 URL을 직접 입력
aria scan https://example.com/final-page
```

### 봇 차단 사이트

일부 사이트는 headless 브라우저 접근을 차단합니다 (HTTP 403).
이 경우 실제 브라우저 창을 열어 스캔할 수 있습니다:
```bash
aria scan https://example.com --no-headless
```

### Windows에서 한글 깨짐

명령 프롬프트(cmd)에서 한글이 깨지면 UTF-8 코드 페이지를 설정하세요:
```cmd
chcp 65001
aria scan https://example.com --verbose
```

PowerShell에서는 기본적으로 UTF-8이 지원됩니다.

## License

This project is proprietary software.
