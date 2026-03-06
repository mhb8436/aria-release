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

## License

This project is proprietary software.
