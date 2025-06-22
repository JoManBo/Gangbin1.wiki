20250512
```
#include <stdio.h>
int main()
{
    int n = 10;  //변수 n에 10저장
    int n2 = n;  //변수 n2에 n의 값(10)복사
    int* p = &n; //포인터 p는 n의 주소를 저장
    int* p2 = p; //포인터 p2는 p가 가리키는 주소를 똑같이 가짐 --> p2도 n을 가리킴
}

#include <stdio.h>
int main()
{
    int n = 10;  //변수 n에 10저장
    int n2 = n;  //변수 n2에 n의 값(10)복사
    int* p = &n; //포인터 p는 n의 주소를 저장
    int* p2 = p; //포인터 p2는 p가 가리키는 주소를 똑같이 가짐 --> p2도 n을 가리킴
}
```