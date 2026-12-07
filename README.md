# Linky

**현재 페이지의 링크를 복사하고, 최근 링크를 팝업에서 관리하는 브라우저 확장 프로그램입니다.**

자료를 찾다가 잠깐 보관하거나 다른 곳에 붙여 넣을 링크를 `Alt + C`로 빠르게 모을 수 있습니다. 페이지의 URL과 제목을 함께 저장하며, 목록은 최대 10개까지 유지됩니다.

[Firefox에서 설치](https://addons.mozilla.org/en-US/firefox/addon/linky-a-quick-link-clipper/) · [소스 코드](https://github.com/WhAnci/Linky)

## 사용 흐름

```mermaid
flowchart LR
    A["웹페이지에서 Alt + C"] --> B["URL을 클립보드에 복사"]
    A --> C["URL·제목을 로컬 목록에 저장"]
    C --> D["팝업에서 열기 · 복사 · 삭제"]
```

## 주요 기능

- **빠른 복사와 저장** — `Alt + C`로 현재 페이지 URL을 복사하고 제목과 함께 저장합니다.
- **최근 링크 10개** — 새 링크는 목록 맨 위에 추가되며, 10개를 넘으면 가장 오래된 항목을 제거합니다.
- **중복 방지** — 같은 URL은 목록에 다시 추가하지 않습니다.
- **팝업 관리** — 저장한 페이지 열기, URL 다시 복사하기, 개별 삭제, 전체 삭제를 지원합니다. 삭제 전에는 확인 버튼이 표시됩니다.
- **브라우저 로컬 저장** — 링크 목록은 `chrome.storage.local`에 보관합니다.

## 설치

### Firefox: 배포 버전

[Firefox Add-ons의 Linky 페이지](https://addons.mozilla.org/en-US/firefox/addon/linky-a-quick-link-clipper/)에서 설치할 수 있습니다.

### Chrome: 저장소의 소스로 실행

현재 저장소의 `manifest.json`은 Manifest V3의 `background.service_worker`와 `minimum_chrome_version` 설정을 사용하는 Chrome용 구성입니다. Firefox 배포 버전과 저장소 소스의 브라우저 설정은 구분해서 확인해 주세요.

1. 저장소를 내려받습니다.

   ```bash
   git clone https://github.com/WhAnci/Linky.git
   ```

   또는 GitHub의 **Code → Download ZIP**으로 내려받아 압축을 풉니다.

2. Chrome에서 `chrome://extensions`를 열고 **개발자 모드**를 켭니다.
3. **압축 해제된 확장 프로그램을 로드합니다**를 누릅니다.
4. `manifest.json`이 들어 있는 Linky 폴더를 선택합니다.

별도의 패키지 설치나 빌드 과정은 없습니다.

## 사용 방법

1. 저장할 웹페이지를 열고 `Alt + C`를 누릅니다.
2. 브라우저 툴바에서 Linky 아이콘을 눌러 목록을 엽니다.
3. 제목을 누르면 페이지가 새 탭에서 열립니다. 복사 버튼으로 URL을 다시 복사할 수 있습니다.
4. 삭제 버튼이나 전체 삭제 버튼을 누른 뒤 확인하면 해당 항목이 삭제됩니다.

Chrome에서 단축키가 충돌하면 `chrome://extensions/shortcuts`에서 변경하세요. 팝업의 키보드 버튼으로도 이 설정을 열 수 있습니다.

## 구현 구조

| 파일 | 역할 |
| --- | --- |
| [manifest.json](manifest.json) | 확장 프로그램 설정, 권한, 단축키 정의 |
| [background.js](background.js) | 단축키 이벤트 처리와 현재 탭에 콘텐츠 스크립트 실행 |
| [content.js](content.js) | URL 복사, 제목·URL 저장, 중복 확인과 10개 제한 |
| [popup.html](popup.html) · [popup.js](popup.js) · [style.css](style.css) | 저장 목록 표시와 복사·삭제 UI |
| [onboarding.html](onboarding.html) | 설치 시 표시하는 안내 화면 |

**사용 기술:** JavaScript, HTML, CSS, Chrome Extensions API, Manifest V3

## 권한과 동작 범위

| 권한 | 코드에서 사용하는 용도 |
| --- | --- |
| `activeTab` | 사용자가 단축키를 실행한 현재 탭에 접근 |
| `scripting` | 현재 페이지에 링크 복사·저장 스크립트 실행 |
| `storage` | 브라우저 로컬에 링크 목록 저장 |

브라우저 내부 페이지 등 스크립트 실행이 제한된 페이지에서는 단축키가 동작하지 않을 수 있습니다. 클립보드 복사가 거부되더라도 목록 저장은 별도로 진행되므로, 저장 알림이 복사 성공까지 보장하지는 않습니다.

## 개발 기록

이 프로젝트는 Gemini 등 AI 도구의 도움을 받아 개발되었습니다.
