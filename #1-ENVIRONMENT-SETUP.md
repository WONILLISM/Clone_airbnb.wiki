### created by wopark
## m1 맥 brew 설치  
  
```
# We'll be installing Homebrew in the /opt directory.
 cd /opt

 # Create a directory for Homebrew. This requires root permissions.
 sudo mkdir homebrew

 # Make us the owner of the directory so that we no longer require root permissions.
 sudo chown -R $(whoami) /opt/homebrew

 # Download and unzip Homebrew. This command can be found at https://docs.brew.sh/Installation.
 curl -L https://github.com/Homebrew/brew/tarball/master | tar xz --strip 1 -C homebrew

 # Add the Homebrew bin directory to the PATH. If you don't use zsh, you'll need to do this yourself.
 echo "export PATH=/opt/homebrew/bin:$PATH" >> ~/.zshrc
```  
  
+ 터미널 재실행
+ `brew update`

## python 버전 관리
python은 2.x버전과 3.x버전이 많이다르고, 요즘은 3.x버전을 많이 사용하지만 3.x버전들끼리도 조금씩 차이가 있다.
이를 해결하기 위한 방법으로 virtureenv라는 것이 있는데, 각 프로젝트마다 쓰일 가상환경을 생성하여 그 프로젝트에 해당되는 python 버전을 활성화 한 후에 실행시킨다.

## pyenv란?
pyenv란 여러 버전의 python을 쉽게 바꿔서 쓸 수 있게 해주는 도구이다.
pyenv를 사용함으로써 python 버전에 대한 의존성을 해결할 수 있다.
  
`brew install pyenv`  

**설치 가능한 버전 리스트**
pyenv install -list

**파이썬 버전 설치**
pyenv install [python-version]

**파이썬 버전 삭제**
pyenv uninstall [python-version]

**파이썬 버전 사용(일시적)**
pyenv local [python-version]

**파이썬 버전 사용(전역적)**
pyenv global [python-version]

**로컬에 설치된 파이썬으로 되돌리기**
pyenv global system

**현재 파이썬 버전 확인**
pyenv version

**pyenv로 설치된 파이썬 버전 목록**
pyenv versions  
  
+ zsh 사용시 설정
  + echo 'eval "$(pyenv init --path)"' >> ~/.zprofile
  + echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zprofile
  + echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zprofile
  + echo 'eval "$(pyenv init --path)"' >> ~/.zprofile
  + echo 'eval "$(pyenv init -)"' >> ~/.zshrc
  
1. python version 3.7.11사용  
2. pipenv 설치.
   1. sudo python3 -m pip install --upgrade pip
   2. pip install pipenv
3. pipenv shell을 이용해서 가상환경을 켠다.
4. pipenv install Django==2.2.5
5. django-admin으로 잘 설치되었는지 확인.
   1. 가상환경이 실행되지 않은 쉘에서는 장고를 찾을 수 없다.
6. exit로 가상환경을 종료할 수 있다.


### created by mki
# **#1.0 The Package Installer for Python (05:25)**

- pipenv

### 1 NodeJS, React를 아는사람, npm

파이썬을 받으면 pip가 딸려 온다. npm같은 것.

```rust
react
express
pip은 모두 global
pipenv를 설치해야 한다. npn package.json
```

### 2 모르는 사람

pip는 패키지를 받는 수단.

누군가 다운로드 받을 수 있어야 한다.

Package Installer for Python

```rust
pip install Django==2.2.5
```

global하게 설치하기 싫다.

Django 2.2와 Django3.0을 따로 사용하고 싶다.

원하는 것은 버블 같은 것!

글로벌 설치는 언제나 안좋다!

# **#1.1 Meet Pipenv (02:55)**

- pipenv는 패키지 관리의 최고를 가져온다...?
- 파이썬 패키지 매니저
- pipenv는 윈도우에도 신경썼다.
- pip는 모든 것을 글로벌로 설치한다.
- pipenv는 버블을 생성한다.
- pipenv

### pipenv 설치법

[https://github.com/pypa/pipenv](https://github.com/pypa/pipenv)

[https://pipenv.pypa.io/en/latest/install/#installing-pipenv](https://pipenv.pypa.io/en/latest/install/#installing-pipenv)

```rust
pip install --upgrade pip
pip install pipenv

or

brew install pipenv
```

# **#1.2 Creating our Env and Installing Django (06:56)**

```rust
pipenv

mkdir airbnb-clone
cd airbnb-clone

pipenv --three
pipenv --python 3.7

code .

Pipfile

버블을 만들긴 했지만 아직 밖에 있다.
버블 안으로 들어가기 위해서는 아래 명령을 입력하자.
pipenv shell

pipenv install Django==2.2.5

2019 9월

버전을 꼭 찝에서 설치하자
이번 영상은 버블을 설명하고 들어가는게 목표였다

django-admin
```

# **#1.3 Creating the Github Repository (03:55)**

repository airbnb-clone

설명란. Cloning Airbnb using Python, Django, Tailwind and more...

```rust
git init
git remote origin 
git add .
git commit -m "fff"
touch README.md
touch .gitignore

#README.md

# Airbnb Clone

Cloning Airbnb with Python, Django, Tailwind and more... 

# .gitignore

https://www.toptal.com/developers/gitignore
python django

# Mac

.DS_Store
```

# **#1.4 Testing the Bubble (02:36)**

버블이 어떻게 작동하는지...

새 탭을 열고

```rust
django-admin
```

comand not found가 뜬다.

pipenv shell로 돌아가면...

django-admin이 동작한다.

버블의 안과 바깥의 차이

pipenv shell부터 실행해야 한다!

언제나 pipenv shell

which django-admin

```rust
pipenv shell
django-admin
항상 확인
```