### created by mki
# **#0.0 Read this First**

# **#0.0 Introduction (02:15)**

장고를 사용

장고는 웹 어플리케이션을 만드는데 중요한 툴

50~60개 프로젝트를 장고를 사용했다.

장고는 매력적이다.

디자인은 tailwindcss

utility first CSS 프레임워크

클래스가 많고 디자인되어있다.

CSS 프레임워크를 적극적으로 활용할 것이다.

# **#0.1 Therory Requirements (02:22)**

- HTML
    - class
    - id
    - flex
    - box
- CSS
- Python
    - 대부분 사용할 것이다.
    - Function
    - Class
    - Inheritance
    - Object Oriented
- JavaScript
    - 사진 슬라이드
- 장고는 Class와 Inheritence로 대부분 이루어져있다.

# **#0.2 Softwere Requirement part One (04:13)**

- VSC
    - 무료
    - 색깔이쁨
    - Extention
- 몇몇은 Pycharm
    - IDE
    - 파이썬 전용 플러그인
    - 무료가 아니다.
    - Community버전은 무료. 하지만 장고에 대한 지원이 없다.
    - 장고, HTML, JS지원을 받기 위해서는... 유료버전을 사용해야 한다.
- 무료 오픈 소스인 대체제를 사용해야 한다.
- 파이썬을 전문으로 사용하고 싶다면, JetBrains의 Pycharm을 사용하면 좋은 선택이다.

# **#0.3 Softwere Requirement part Two (04:55)**

- python 3.7.3
- python 3.7.4가 최신인 시절
- python
- python3
- alias
- Mac에서는 brew를 이용해서 설치하는게 좋다.
- 윈도우는 WSL를 사용해야 하며, PATH에 반드시 추가해야 한다.

# **#0.4 Django vs Flak (06:33)**

- Django를 선택한 이유
    - 거대한 프레임워크이다.
    - 많은 유틸리티가 만들어져있다. 장고가 다 만들어 놓았다.
    - 웹 애플리케이션에 공통적ㅇ로 필유한 부분이 무엇인지 알고 기능을 미리 넣어놨다.
    - Battary Included
    - Fully loaded
    - 관리자 페이지, 사용자 인증!
    - 이메일 백엔드
    - 패스워드
    - 어마어마하게 많은 기능
    - 아주 빠르고 신속하고 커스터마이징도 쉽다.
    - 우리 목표에 적합하다!
    - 장고는 코드를 강요한다.
    - 웹 프레임워크와 싸우는 일이 없어야 한다.
- Flask, Pyramid
    - 작고 귀여워서 많은 기능을 제공하지 않는다.
    - 아주아주 간단하다.
    - 웹 서버 만드는걸 도와줄게!
    - 직접! 만들게 너무 많다.
    - Flask도 만들 수 있다. 그런데 너무 오래 걸린다. 장고로 일주일이면 걸릴 것을... 3달은 걸릴 것이다.
    - 마이크로 서비스를 구축할 때 좋다.

# **#0.5 Django vs React (05:06)**

- React가 아닌 Django템플릿을 택한 이유
- 모든 프론트엔드가 React를 필요로 하는 것이 아니다.
- React가 필수 사항이 아니다.
- 어메이징한 Django 템플릿 시스템
- 큰 부분을 차지하는 템플릿!
- Django 파폭 인스타 핀터레스트...
- 템플릿을 쓰고 쓰지 않기도 한다. 인스타 핀터는 템플릿을 안쓴다. 다이나믹을 원해서.. 애플리캐이션처럼 동작하길 원해서. 상호작용이 많이 이뤄져 리액트가 필요하다.
- airbnb는 콘텐츠 위주라... 양식을 채우고 보여주기.. 이런 것들이라... 팝업이나 슬라이드가 많지 않다. 그런경우 react를 사용할 필요가 없다.
- National geograpic
- [https://www.nationalgeographic.com/](https://www.nationalgeographic.com/)
- 노마드코더도 장고 템플릿으로 만들었다. 처음에는 React로 만들었지만... Django로 바꾸었다.
- React를 쓸 필요가 없을 때도 있다. 충분하다.
- Django의 API측면만 강조한다.
- 하지만 Django의 템플릿은 강력하다.
- 인스타그램은 거의 React이지만... 몇몇 부분은 Django