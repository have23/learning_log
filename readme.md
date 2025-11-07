1. 安装django
pip install django
2. 创建项目(不要忘记这个.,让新项目使用合适的目录结构)
django-admin startproject 11_project .
3. 创建数据库
python manage.py migrate
4. 查看项目
python manage.py runserver
5. 创建应用程序(django项目是由一系列应用程序组成的，他们协同工作成为一个整体)
python manage.py startapp learning_logs
6. 定义模型
在应用中找到models.py，在其中增加模型
7. 激活模型
要使用这些模型，必须让Django将应用添加到项目中，打开项目中的settings.py
    ```
        INSTALLED_APPS = [
            #学习记录
            'learning_logs',
            'django.contrib.admin',
            'django.contrib.auth',
            'django.contrib.contenttypes',
            'django.contrib.sessions',
            'django.contrib.messages',
            'django.contrib.staticfiles',
        ]
    ```
Django修改数据库
python manage.py makemigrations learning_logs
8. Django管理网站
    1. 创建超级用户
    python manage.py createsuperuser
    2. 向管理网站注册模型
    在learning_logs目录下的admin.py注册models.py中的模型

9. 修改models.py
   1. 执行命令python manage.py makemigrations learning_logs
   2. 再执行 python manage.py migrate
   3. python manage.py flush #重建数据库结构，刷新数据库。


### django创建网页
三个步骤:定义URL,编写试图,编写模型
    1. 映射URL,首先在项目中定义url映射到应用。./project1/urls.py 中修改url定义。
    2. 在应用中定义url映射，增加./project1/learning_logs/url.py，并定义url映射。
    3. 编写view模型与项目中的url.py进行对应，主要修改./project1/learning_logs/url.py
       1. 在views.py中新增方法与url.py中的定义对应。
       2. view.py的技术是后端渲染。
       3. url.py中为每一个url都定义了一个name，方便在view层使用。例如:{% url'learning_logs:edit_topic' topic_id %}实际指向了例如
       http://localhost:8000/edit_topic/8这样的url

### django创建账户认证与授权
    1. python manage.py startapp accounts 创建accounts的应用
    2. 在具体accounts应用的urls中增加，path('',include('django.contrib.auth.urls'))，可以处理login与logout
    3. 在项目的settings.py的末尾添加LOGIN_REDIRECT_URL,LOGOUT_REDIRECT_URL来设置登录,登出的跳转地址。
    4. 在accounts应用/templates/registration目录下增加login.html,register.html网页。
       1. views.py的register方法中采用UserCreationForm()来创建注册的表单
    5. 通过@login_required装饰器来限制访问，只有用户登录了Django才运行topics()的代码
    6. 通过request.user来获取当前用户。

### django-bootstrap5
    1. pip install django-bootstrap5

### django支持中文
    修改settings.py修改LANGUAGE_CODE = 'zh-hans'


附件:
   1. vim复制在选中文本后（可视模式），输入 "+y。