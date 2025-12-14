# 1강
## Visual Stuio 
    [Tools] - [Options] - [Projects and Solutions] - [General] Always show Error List if build finishes with errors 꺼주기

    헤더파일 ↔ cpp 변환 단축키: Ctrl + K + O

## GameInstance class 사용하여 Hello Unreal 
    [Tools] - [New C++ Class] - [All Classes] - {GameInstance}

    Visual Commander 설치

    LiveCoding Ctrl+Alt+F11

    Init 함수 볼 때 F12 눌러서 봄

    함수에 Alt + Enter 눌러서 간편하게 작성

    부모 클래스로부터 상속 받을 때 Super::Init() 이런식으로 Super키워드 사용(type def와 Macro사용)

    UE_LOG() 활용해서 로그 남기기 

    TEXT("%s"), TEXT("헬로 언리얼") 매크로로 문자 다루기. 

    Ctrl + F5 디버깅 없이 실행

    GameInstance란 application의 뼈대(싱글톤)

# 2강
    Google Coding Style: https://google.github.io/styleguide/cppguide.html#Self_contained_Headers

## UE5 Coding Style: https://dev.epicgames.com/documentation/ko-kr/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine?application_version=5.4
    Pascal Casing: 합성어의 첫 글자를 대문자로 사용해 명명

# 3강
    기본타입이 명확하지 않으면 성능에 안좋은 영향을 미치기에 int32, int64이렇게 명확하게 명시하는 방식을 채택

    C#의 경우 int로 선언하지만, 내부적으로 int32로 되어있다.

    bool 타입은 크기가 명확하지않아서 네트워크전송이나 디스크파일에 저장할 때에는(헤더파일) unit8을 사용하되  Bit Field오퍼레이터 사용한다

    uint8 bNetTemporary:1;

    const TCHAR* LongCharPtr = *LogCharString;

    TCHAR* LogCharPtr = LogCharString.GetCharArray().GetData();

# 4강
    C++: 저수준의 빠른 처리를 위한 기능 구현(접두사 F)

    언리얼 C++: 콘텐츠 제작에 관련된 복잡한 설계 구현에 사용(접두사 U)

    generated.h는 프로젝트 > Intermediate > Win64 > UnrealEditor > Inc > UnrealObject > UHT(언리얼 헤더 툴)

# 5강
    https://dev.epicgames.com/documentation/ko-kr/unreal-engine/reflection-system-in-unreal-engine?application_version=5.4

    Instance->GetClass()를 사용해서 UObject 인스턴스 유형 구할 수 있다.
    언리얼 오브젝트는 new()가 아니라 NewObject()로 생성해야한다.

    ▶ 예제 실습
    어떤 학교에서 학생과 교수가 함께 수업하는 상황

    학교 정보는 GameInstance에서 지정
    인물 클래스 (Person)
    학생 클래스 (Student)
    선생 클래스 (Teacher)

# 6강
    Diagram(Person, Teacher, Student)

    .generated.h는 가장 밑에와야한다.
    
    📑School Diagram
    ├─ Person[Name(이름), Year(연차)]
    │    └─ Student[Id(학번)]
    │    └─ Teacher[Id(사번)]
    └─  NOTE: 논리적 다이어그램(DBMS용 아님)
    #include "MyGameInstance2.h"
    #include "Student.h"
    #include "Teacher.h"

    헤더 위치도 매우 중요하다!

# 7강
    Pawn 클래스는 INavAgentInterface구현해야한다.
    ILessonInterface
    pip install fastapi uvicorn bcrypt pyjwt
    http://127.0.0.1:8080/docs
    I접두사로 시작하는 곳에서 구현
    git push --force-with-lease 실패

    PS E:\2025_Code\UE5\Part1_1_0> git log --oneline --graph --all
    * 2c3b1ce (HEAD -> master) 7강 인터페이스 구현(편의상 인터페이스에서 구현)
    | * 268b5b5 (origin-local/master, origin-local/HEAD) 7강 인터페이스 (편의상 바로 인터페이스에 구현)
    |/
    * acd098e 7강 인터페이스 구현(정석적인 인터페이스 구현 방법)
    * 7f09452 Update MyGameInstance3.cpp
    * ae2e4a6 7강 C++ 설계(인터페이스)_공백 알고리즘 실패
    * 015248c 6강 언리얼 오브젝트 리플렉션
    * df8c03e 5강 언리얼 오브젝트 리플렉션 시스템
    * c33f3fc 4강 언리얼 오브젝트 기초
    * e28ac3f Update README.txt
    * 65f187d 3강 언리얼 C++ 기본타입과 문자열
    * ea58561 (origin/master, origin/HEAD) 2강 언리얼 엔진 코딩 표준
    * 8ac8dcd 1강 헬로 언리얼!
    * ffb169b 1강 헬로 언리얼!
    * d58a013 Added MyGameInstance.cpp, MyGameInstance.h in submodule
    * e9f08b3 Project Init
    PS E:\2025_Code\UE5\Part1_1_0> git push --force-with-lease
    Enumerating objects: 17, done.
    Counting objects: 100% (17/17), done.
    Delta compression using up to 32 threads
    Compressing objects: 100% (9/9), done.
    Writing objects: 100% (9/9), 1.00 KiB | 1.00 MiB/s, done.
    Total 9 (delta 7), reused 0 (delta 0), pack-reused 0
    remote: error: denying non-fast-forward refs/heads/master (you should pull first)
    To G:\BlendingArt\Code\Part1_1_0
    ! [remote rejected] master -> master (non-fast-forward)
    error: failed to push some refs to 'G:\BlendingArt\Code\Part1_1_0'

    해결: 브랜치새로 만들어서 remote에 올린 후(백업), master에서 git pull한 다음 다시push함으로써 해결

# 8강 Has-A(컴포지션)
    Subobject: 내가 소유한 언리얼 오브젝트
    Outer: 나를 소유한 언리얼 오브젝트
    컴포지션은 전방선언! (Person2.h) 언리얼5부터 TObjectPtr 컨테이너 클래스 사용하는 것을 권장함.(기본적으로 Pointer)
    const FString& GetName() const; 앞 부분 const자리는 return값 고정, 함수 뒤에 const는 this가 고정 

# 9강 언리얼 C++ 델리게이트
    ICheck 하는 행동에 대해서 인터페이스를 만드는 것이 번거롭다고 생각할 때, 델리게이트를 구현하는 것.

    멀티-캐스트, 다이내믹, 래핑된(wrapped) 델리게이트에 대한 변종 매크로도 제공됩니다:

        DECLARE_MULTICAST_DELEGATE...
        DECLARE_DYNAMIC_DELEGATE...
        DECLARE_DYNAMIC_MULTICAST_DELEGATE...
        DECLARE_DYNAMIC_DELEGATE...
        DECLARE_DYNAMIC_MULTICAST_DELEGATE...
    발행 구독 디자인 패턴
    언리얼 델리게이트 선언시 고려사항

    ▶델리게이트를 설계하기 위한 고려 사항
    어떤 데이터를 전달하고 받을 것인가? 인자의 수와 각각의 타입을 설계
    몇 개의 인자를 전달할 것인가?
    어떤 방식으로 전달할 것인가?
    일대일로 전달
    일대다로 전달
    프로그래밍 환경 설정
    C++프로그래밍만 사용
    UFUNCTION으로 지정된 블루프린트 함수와 사용
    어떤 함수와 연결할 것인가?
    클래스 외부에 설계된 C++함수와 연결
    전역에 설계된 정적 함수와 연결
    언리얼 오브젝트의 멤버 함수와 연결 (대부분의 경우에 이 방식)

    DECLARE_{델리게이트유형}DELEGATE{함수정보}

    ▶델리게이트유형
    일대일: (공란)
    일대다(C++전용): MULTICAST
    일대일(블루프린트지원): DYNAMIC
    일대다(블루프린트): DYNAMIC_MULTICAST

    ▶함수정보
    인자가 없고 반환값도 없으면 공란으로 둔다.
    인자가 하나고 반환값이 없으면 OneParam으로 지정한다.
    인자가 세 개고 반환값이 있으면 RetVal_ThreeParams로 지정한다.(MULTICAST는 반환값 지원하지 않음)
    최대 9개까지 지원함

    ▶실습
    학사 정보가 변경되면 알림 주체와 내용을 학생에게 전달한다
    두 개의 인자를 가짐
    변경된 학사 정보는 다수 인원을 대상으로 발송한다
    MULTICAST
    오직 C++ 프로그래밍에서만 사용한다.
    DYNAMIC 사용안함

    DECLARE_MULTICAST_DELEGATE_TwoParams

# 10강 TArray, TSet
    TArray: 맨끝에 데이터를 추가하는 것은 가볍다. 중간에 요소를 추가하거나 삭제하는 작업은 비용이 크다.
    TSet: 중복 없는 데이터 집합을 구축하는데 유용
    TMap: 빠른 조회

    include "Algo/Accumulate.h"