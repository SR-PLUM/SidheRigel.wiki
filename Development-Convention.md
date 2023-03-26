개발에 사용할 변수, 파일명 등의 Convention

* 변수명
* 함수명
* 클래스
* 구조체
* enum
* 매크로
* C++ 파일 외
* 파일명
* 브랜치 컨벤션
  * master : 배포 가능한 버전
  * develop : 개발 완료된 기능들을 머지해둘 브랜치
  * develop-{Feature}: 개발중인 feature를 나눌 브랜치
    * develop에서 브랜치를 생성하여, develop-{Feature Name}의 형태로 작성
    *  {Feature Name}은 대문자와 언더바(_)를 조합하여 사용합니다.
       * ex)develop-GridManager
 
* 깃 컨벤션