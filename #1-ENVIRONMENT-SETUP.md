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