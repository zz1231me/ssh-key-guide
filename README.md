# SSH 공개키 가이드

비밀번호 대신 SSH 키로 라즈베리파이, 리눅스 서버, 다른 PC에 접속하는 방법을 정리한 한국어 가이드입니다.

**페이지 보기:** https://zz1231me.github.io/ssh-key-guide/

## 다루는 내용

1. SSH 키 개념: 개인키 / 공개키, 사용자 키와 호스트 키, 접속 과정 순서도, 용어
2. 시작 전 준비: `.ssh` 폴더 구조와 권한, SSH 클라이언트 확인, 서버 켜기 (라즈베리파이 / Linux / Windows / Mac)
3. 키 만들기: `ssh-keygen` 실제 실행 화면, 공개키 한 줄의 구성, 클립보드 복사
4. 공개키 등록: macOS·Linux / Windows / 직접 붙여넣기, 처음 접속할 때 서버 지문 확인
5. 보안 강화: ssh-agent, 비밀번호 로그인 끄기 (설정 파일 적용 순서), `AllowUsers`, 키별 접속 제한, fail2ban
6. 키 관리: 등록된 키 목록, 특정 기기 키 회수, 키 교체 순서, 공개키 복원
7. 문제 해결: 오류 메시지로 찾는 진단 흐름도, 증상별 해결 13가지
8. 활용 팁: `~/.ssh/config` 별명, 서버별 키, 점프 호스트, GitHub, scp / rsync
9. 명령어 요약표
10. 최종 체크리스트와 권한 숫자 읽는 법

페이지 상단에 서버 사용자명·IP·기기 이름을 입력하면 모든 명령어가 내 환경에 맞게 바뀝니다. 입력값은 브라우저에만 저장됩니다.

## 검증

OpenSSH 10.5로 테스트용 SSH 서버(127.0.0.1)를 띄워 직접 확인했습니다.

- 출력 예시: `ssh-keygen`, `ssh-copy-id`, 처음 접속할 때의 질문과 `y` 입력 시 다시 묻는 화면, 키 암호 입력 화면
- 오류 재현: `Permission denied (publickey)`, `bad ownership or modes`(폴더·파일 권한), `UNPROTECTED PRIVATE KEY FILE`, `invalid format`, `Too many authentication failures`, `REMOTE HOST IDENTIFICATION HAS CHANGED`
- 서버 설정: `from=` 제한, `AllowUsers`, `MaxAuthTries`, `sshd_config.d`에서 먼저 읽은 파일이 이긴다는 점, `ssh -v` 로그 문구
- 클라이언트 설정: `~/.ssh/config`의 먼저 나온 값 우선 규칙, `ProxyJump`, `IgnoreUnknown`
- 리눅스 명령(`sed -i`, `chown`, `chmod go-w`)은 Debian 12에서 확인

Debian 12 컨테이너(OpenSSH 9.2)에서 리눅스 서버 쪽도 확인했습니다.

- 비밀번호 로그인 상태에서 `ssh-copy-id` 실제 출력, 만들어지는 권한(755 / 700 / 600)
- Windows용 한 줄 등록 명령의 동작 (Windows 줄바꿈(CRLF)이 섞여도 정상)
- 권한이 잘못됐을 때 비밀번호로 넘어가는 동작과 `bad ownership or modes` 로그, 가이드의 권한 복구 명령
- `sshd_config.d/01-hardening.conf`가 `50-cloud-init.conf`를 이기는 것, `sshd -T` 출력, 비밀번호 로그인이 실제로 거부되는 것
- `sshd -t`의 `/run/sshd` 메시지, `ss -tlnp`, `hostname -I`, UFW `OpenSSH` 프로필
- fail2ban 1.0.2 설정 검사 (`fail2ban-client -t`)와 `backend = systemd` 적용

직접 실행하지 못한 것: Windows PowerShell 명령, fail2ban의 실제 차단 동작(컨테이너에 systemd가 없음), `journalctl` 출력.

## 구성

외부 빌드 도구 없이 `index.html` 한 파일로 되어 있으며 GitHub Pages로 배포합니다.
