# VS Code 세팅 가이드 (SekAI Backend)

> SekAI 백엔드(Java 21 / Spring Boot 4 / Gradle) 개발용 VS Code 환경 구성 가이드.

---

## 1. 사전 준비

| 항목 | 확인 방법 | 비고 |
|------|-----------|------|
| VS Code | `code --version` | [code.visualstudio.com](https://code.visualstudio.com/) |
| JDK 21 | `java -version` | 없어도 됨 — Gradle이 foojay 리졸버로 자동 다운로드 (`settings.gradle`). 단, VS Code Java 확장은 별도 JDK가 필요하므로 §3 참고 |
| Docker Desktop | `docker info` | `bootRun` 시 PostgreSQL·Redis 컨테이너 자동 기동에 필요 |
| Git | `git --version` | 서브모듈 포함 클론: `git clone --recurse-submodules https://github.com/Novel-SekAI/SekAI.git` |

---

## 2. 확장 프로그램 설치

| 확장 | ID | 용도 |
|------|-----|------|
| Extension Pack for Java | `vscjava.vscode-java-pack` | 언어 서버·디버거·테스트·Maven/Gradle 지원 묶음 |
| Spring Boot Extension Pack | `vmware.vscode-boot-dev-pack` | Spring Boot Dashboard, application.yaml 자동완성 |
| Gradle for Java | `vscjava.vscode-gradle` | Gradle 태스크 실행·의존성 트리 |

> Lombok 지원은 Extension Pack for Java에 포함되어 있어 별도 설치가 필요 없다.

명령 팔레트 없이 터미널로 한 번에 설치:

```powershell
code --install-extension vscjava.vscode-java-pack
code --install-extension vmware.vscode-boot-dev-pack
code --install-extension vscjava.vscode-gradle
```

---

## 3. JDK 연결

Gradle 빌드는 foojay 리졸버가 JDK 21을 자동으로 받아서 쓰지만, **VS Code의 Java 언어 서버(인텔리센스)는 로컬 JDK를 직접 지정**해야 한다.

### 방법 A — Gradle이 받은 JDK 재사용 (추가 설치 없음)

Gradle이 내려받은 JDK 경로를 확인한다:

```
C:\Users\<사용자>\.gradle\jdks\eclipse_adoptium-21-amd64-windows.2\
```

`Ctrl+,` → `java.configuration.runtimes` 검색 → `settings.json`에 추가:

```jsonc
{
  "java.configuration.runtimes": [
    {
      "name": "JavaSE-21",
      "path": "C:\\Users\\<사용자>\\.gradle\\jdks\\eclipse_adoptium-21-amd64-windows.2",
      "default": true
    }
  ],
  "java.jdt.ls.java.home": "C:\\Users\\<사용자>\\.gradle\\jdks\\eclipse_adoptium-21-amd64-windows.2"
}
```

### 방법 B — JDK 21 직접 설치 (IDE·터미널 모두에서 쓰려면 이쪽)

```powershell
winget install EclipseAdoptium.Temurin.21.JDK
```

설치 후 VS Code를 재시작하면 자동 감지된다. 안 되면 방법 A처럼 `java.configuration.runtimes`에 설치 경로(`C:\Program Files\Eclipse Adoptium\jdk-21.x.x-hotspot`)를 지정한다.

---

## 4. 워크스페이스 설정

**backend 폴더를 단독으로 여는 것을 권장** — Java 언어 서버 인식이 빠르다. 서브모듈 전체를 오가려면 SekAI 루트 폴더를 열어도 된다.

`.vscode/settings.json` 생성 (개인 설정이므로 커밋 여부는 팀 합의에 따름):

```jsonc
{
  // Java
  "java.compile.nullAnalysis.mode": "automatic",
  "java.configuration.updateBuildConfiguration": "automatic",  // build.gradle 변경 시 자동 반영

  // 저장 시 포맷
  "editor.formatOnSave": true,

  // 파일 인코딩·줄바꿈 (Windows 협업 시 명시 권장)
  "files.encoding": "utf8",
  "files.eol": "\n",

  // 검색 제외
  "search.exclude": {
    "**/build": true,
    "**/.gradle": true
  }
}
```

---

## 5. 실행·디버그

### 실행 (3가지 중 편한 것)

1. **Spring Boot Dashboard** (권장): 좌측 Spring Boot 아이콘 → `backend` → ▶ 실행 / 🐞 디버그
2. **터미널**:
   ```powershell
   .\gradlew.bat bootRun
   ```
3. **F5 디버그**: `BackendApplication.java` 열고 F5 → "Java" 선택

실행 전 **Docker Desktop이 켜져 있어야 한다.** `spring-boot-docker-compose`가 `compose.yaml`의 PostgreSQL·Redis를 자동으로 띄운다.

### 확인

```powershell
curl http://localhost:8080/actuator/health
# {"status":"UP"} 이면 정상
```

포트 8080 충돌 시 점유 프로세스 확인:

```powershell
netstat -ano | findstr :8080
```

### 테스트

- 좌측 플라스크(테스트) 아이콘에서 개별 실행, 또는:
  ```powershell
  .\gradlew.bat test
  ```
- Testcontainers 테스트도 Docker Desktop이 필요하다.

---

## 6. 자주 겪는 문제

| 증상 | 해결 |
|------|------|
| import에 빨간 줄, 자동완성 안 됨 | `Ctrl+Shift+P` → `Java: Clean Java Language Server Workspace` → Reload |
| Lombok `@RequiredArgsConstructor` 인식 안 됨 | Extension Pack for Java 최신 버전 확인 후 창 재시작 |
| `Cannot find a Java installation ... languageVersion=21` | §3 JDK 연결 확인. Gradle 쪽은 `settings.gradle`의 foojay 플러그인이 처리 |
| bootRun에서 포트 8080 사용 중 | 위 `netstat`로 점유 프로세스 확인 후 종료 |
| Docker 데몬 연결 실패 | Docker Desktop 실행 후 재시도 |
| build.gradle 수정했는데 반영 안 됨 | 우하단 코끼리(Gradle) 아이콘 → 새로고침, 또는 `Java: Reload Projects` |

---

## 7. 참고 문서

> 아래 문서는 SekAI 루트 저장소의 `docs` 서브모듈에 있다 (backend 단독 클론 시에는 [Novel-SekAI/docs](https://github.com/Novel-SekAI/docs) 참고).

- 백엔드 구조·레이어 규칙: `docs/02-설계/BE-ARCHITECTURE.md`
- 환경변수·시크릿 규칙: `docs/03-컨벤션/ENVIRONMENT.md`
- 브랜치·커밋 컨벤션: `docs/03-컨벤션/BRANCH-STRATEGY.md` · `docs/03-컨벤션/COMMIT-CONVENTION.md`
