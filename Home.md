[windows]

1. 사용하는 함수 설명
  1)  함수 CreateThread : 주어진 개수만큼 쓰레드를 생성한다.
    - 첫 번째 인자 lpThreadAttributes : 반환된 핸들을 자식 프로세스가 상속할 수 있는 지 결정. NULL을 입력하면 핸들은 자식 프로세스 생성 시 상속 대상에서 제외
    - 두 번째 인자 dwStackSize : 바이트로 정의한 스택 초기 사이즈. 0으로 설정하면 실행하는데 필요한 기본 사이즈로 새로운 Thread가 생성
    - 세 번째 인자 lpStartAddress : Thread에서 실행할 함수 이름
    - 네 번째 인자 lpParameter  : Thread 함수에 전달할 인자
    - 다섯 번째 인자 dwCreationFlags : Thread 의 생성을 제어하는 플래그. 0으로 하면 Thread가 생성 직후에 실행되도록 설정한 것임
    - 여섯 번째 인자 lpThreadId : Thread의 식별자를 받는 변수의 포인터. 이 매개변수가 NULL이면 Thread 식별자가 반환되지 않음

    - 결과
      - NULL이 아닌 경우 : 생성된 Thread의 핸들을 반환
      - NULL일 경우 : Thread 생성에 실패한 경우
 
  2) 함수 WaitForSingleObject : Thread 핸들을 하나씩만 처리. 샘플코드는 WaitForMultipleObjects 로 구현
  
  3) 함수 WaitForMultipleObjects : 지정된 개체(생성된 쓰레드) 중 하나 또는 모두가 리턴 신호를 받은 상태가 됙거?시간 제한 간격이 경과할때까지 대기
    - 첫 번째 인자 nCount : 기다릴 쓰레드의 개수. 생성한 쓰레드보다 큰 수를 입력하면 129번 에러가 발생.
    - 두 번째 인자 Handles : 생성된 Thread 배열의 핸들
    - 세 번째 인자 bWaitAll : 이 매개 변수가 TRUE면 Thread 배열에 있는 모든 개체가 신호를 받은 상태에 반환 /    FALSE면 객체 중 하나의 상태가 신호를 받으면 반환됨
    - 네 번째 인자 dwMilliseconds : 타임아웃 간격을 밀리세컨드로 잡는다. 시간을 설정할 수도 있고 INFINITE 옵션을 주면 생성된 Thread가 모두 반환 신호를 보낼 때까지 대기
    - 헤더 파일 : #include <windows.h>
    - 참고 : https://msdn.microsoft.com/ko-kr/library/windows/desktop/ms687025(v=vs.85).aspx

  4) 함수 GetExitCodeThread : 지정한 Thread의 종료 상태를 가져옴

  5) 함수 원형

			HANDLE WINAPI CreateThread(
				_In_opt_  LPSECURITY_ATTRIBUTES  lpThreadAttributes,
				_In_      SIZE_T                 dwStackSize,
				_In_      LPTHREAD_START_ROUTINE lpStartAddress,
				_In_opt_  LPVOID                 lpParameter,
				_In_      DWORD                  dwCreationFlags,
				_Out_opt_ LPDWORD                lpThreadId
			);

			BOOL WINAPI GetExitCodeThread(
				_In_  HANDLE  hThread,
				_Out_ LPDWORD lpExitCode
			);

			DWORD WINAPI WaitForMultipleObjects(
				_In_       DWORD  nCount,
				_In_ const HANDLE *lpHandles,
				_In_       BOOL   bWaitAll,
				_In_       DWORD  dwMilliseconds
			);
			
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

[unix]

1. 사용하는 함수 설명
  1) 함수 pthread_create : Thread를 생성한다. 윈도우와 다르게 주어지는 수가 없고 하나씩만 생성이 된다.
    - 첫 번째 인자 pthread_t* : 생성된 Thread 의 ID를 저장할 변수의 포인터
    - 두 번째 인자 const pthread_attr_t* : Thread 의 특성을 설정할 때 사용되는데, 주로 NULL을 사용하고 기본 속성으로 Thread를 생성
	  - 세 번째 인자 void *(*start_routine) (void *) : Thread 가 생성되고 나서 실행될 함수가 온다.
	  - 네 번째 인자 void *arg : 세번째 인자에서 호출되는 함수에 전달하고자 하는 인자 값. void 포인터이므로 인자를 하나를 넘길 수 있고, 여러개를 넘길 경우 구조체를 이용해 넘겨야함

	2) 함수 pthread_join : 생성한 Thread가 모두 종료될 때까지 기다린다.
    - 첫 번째 인자 th : Thread ID. 이 ID가 종료할 때까지 실행을 지연시키니다.
    - 두 번째 인자 thread_return : Thread가 종료시 반환하는 값을 받을 수 있다.
 
  3) 함수 원형
	    int pthread_create(pthread_t * thread, const pthread_attr_t *attr, void* (*start_routine)(void*), void *arg);
            int pthread_join(pthread_t th, void **thread_return);
			
			