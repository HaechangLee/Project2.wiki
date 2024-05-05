# localtime 함수와 tm 구조체를 이용하여 월 일 정보 사용하기

localtime(): time_t 값을 활용할 수 있게 가공시켜주는 함수

struct tm localtime(const time_t* timep);
***
struct tm* localtime: 시간 정보가 들어가는 구조체 포인터

struct tm{

  int tm_sec;

  int tm_min;

  int tm_hour;

  **int tm_mday;**

  **int tm_mon;**

  int tm_year;

  int tm_wday;

  int tm_yday;

  int tm_isdst;

}


***

이 중 **tm_mday**와 **tm_mon**을 활용하여 월/일 기준으로 수정일을 비교한다.
