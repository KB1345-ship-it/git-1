# [과제 1] 리눅스 핵심 명령어 조사

## <span style="color: lightgreen">1. top (Table of Processes)</span>
### 개념: 시스템의 CPU 사용량, 메모리 소비량, 실행 중인 프로세스 목록을 실시간으로 갱신하여 화면에 보여주는 모니터링 도구
### 주요 명령어 및 활용:
 - M: 메모리 사용량 순으로 정렬
 - P: CPU 사용량 순으로 정렬
 - q: 실행 화면 빠져나가기

## <span style="color: lightgreen">2. ps (Process Status)</span>
### 개념: 시스템에서 실행 중인 특정 사용자의 프로세스 또는 전체 프로세스 상태를 일회성 스냅샷 형태로 출력
### 주요 명령어 및 활용:
 - ps aux: 시스템에서 동작 중인 모든 프로세스를 소유자 정보와 함께 보여준다
 - ps -ef: 모든 프로세스를 부모자식 관계를 포함한 표준 포맷으로 출력

## <span style="color: lightgreen">3. jobs</span>
### 개념: 현재 셸(Shell) 세션에서 백그라운드로 실행 중이거나 일시 중지된 작업들의 목록과 번호, 상태(Running, Stopped, Done)를 보여준다
### 주요 명령어 및 활용:
 - 명령어 뒤에 &를 붙여 백그라운드로 실행한 작업이나 Ctrl + Z를 눌러 일시 정지해 둔 작업의 번호를 확인할 때 사용

## <span style="color: lightgreen">4. kill</span>
### 개념: 특정 프로세스나 작업에 시그널(Signal)을 전달합니다. 기본적으로는 정상적인 종료를 요청하는 시그널(SIGTERM, 15)을 보냅니다.
### 주요 명령어 및 활용:
 - kill [PID]: 해당 PID를 가진 프로세스에 정상 종료 요청
 - kill -9 [PID]: 프로세스가 정상적으로 종료되지 않을 때 강제로 즉시 종료
 - kill %1: jobs 명령어로 확인한 백그라운드 작업 번호(1번)를 종료
