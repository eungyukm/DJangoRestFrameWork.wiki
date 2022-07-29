목차
=========
01. 파이썬 가상환경을 구축합니다.     
```
python -m venv env
source env/Scripts/activate
```      

02. 장고를 설치 합니다.      
```
pip install django
```    

03. requirements.txt를 생성합니다.     
```
pip freeze > requirements.txt
```     

04. django-admin을 사용하면 아래와 같이 명령어가 보입니다.     
```
django-admin
    check
    compilemessages
    createcachetable
    dbshell
    diffsettings
    dumpdata
    flush
    inspectdb
    loaddata
    makemessages
    makemigrations
    migrate
    runserver
    sendtestemail
    shell
    showmigrations
    sqlflush
    sqlmigrate
    sqlsequencereset
    squashmigrations
    startapp
    startproject
    test
    testserver
```      

05. Project 생성     
```
django-admin startproject simpleblog
django-admin startproject simpleblog .
```     

06. python manage.py 명령어     
```
[auth]
    changepassword
    createsuperuser

[contenttypes]
    remove_stale_contenttypes

[django]
    check
    compilemessages
    createcachetable
    dbshell
    diffsettings
    dumpdata
    flush
    inspectdb
    loaddata
    makemessages
    makemigrations
    migrate
    sendtestemail
    shell
    showmigrations
    sqlflush
    sqlmigrate
    sqlsequencereset
    squashmigrations
    startapp
    startproject
    test
    testserver

[sessions]
    clearsessions

[staticfiles]
    collectstatic
    findstatic
    runserver
```     

07. runserver    
```
python manage.py runserver
```      

08. rest framework install    
```
pip install djangorestframework
pip freeze > requirements.txt
```

09. app 생성     
```
python manage.py startapp posts
```    

10. Settings.py에 INSTALLED_APP을 아래와 같이 작성합니다.    
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'posts',

    #third-party-apps
    'rest_framework'
]
```    

Reference
=====================     
<https://www.youtube.com/watch?v=Df7YBcLfPKg>