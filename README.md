1. สร้าง folder แล้ว setup venv โดย
   1.1 pip install virtualenv
   1.2 py -m venv myvenv
   1.3 myvenv\Scripts\activate.bat
2. ลง lib และ extensions
   2.1 pip install django psycopg2
3. เริ่มสร้าง project และ app
   3.1 django-admin startproject {ชื่อโปรเจค}
   3.2 python manage.py startapp {ชื่อ app} ***อันนี้ต้อง cd เข้าโปรเจคก่อน ***
   // python manage.py runserver >>>> แค่เป็นการเทสรัน
   3.3 แก้ setting ***ก่อนแก้อย่าลืมสร้าง db ใน pgadmin4
	# Database setting
	DATABASES = {
    		"default": {
        	"ENGINE": "django.db.backends.postgresql",
        	"NAME": "myshop",
        	"USER": "postgres",
        	"PASSWORD": "1234",
        	"HOST": "localhost",
        	"PORT": "5432",
    		}
	}

	# Add app blogs to INSTALLED_APPS
	INSTALLED_APPS = [
    		"django.contrib.admin",
    		"django.contrib.auth",
    		"django.contrib.contenttypes",
    		"django.contrib.sessions",
    		"django.contrib.messages",
    		"django.contrib.staticfiles",
    		# Add your apps here
    		"blogs",
	]
4. สร้าง model ตาม er
   4.1 เมื่อสร้าง model เสร็จแล้วให้ใช้ python manage.py makemigrations
   4.2 จากนั้น python manage.py migrate >>> เพื่อให้ Django สร้าง table ใน db
   ex. การสร้าง model, field
   from django.db import models

   class Student(models.Model):
    code = models.CharField(max_length=20, primary_key=True)
    full_name = models.CharField(max_length=200, null=False, blank=False, unique=True)

5. เปิด notebook
    5.1 ลง extension โดย pip install django-extensions ipython jupyter notebook
  5.2 pip install ipython==8.25.0 jupyter_server==2.14.1 jupyterlab==4.2.2 jupyterlab_server==2.27.2 //แก้ ver ของ jupyter
  5.3 pip install notebook==6.5.7 //แก้ ver ของ notebook
  5.4 mkdir notebook ***สร้างใน project ***
  5.5 เพิ่ม "django_extensions" ใน installed_apps ใน setting.py
  5.6 รัน python manage.py shell_plus --notebook
    5.7 import file .ipynb ขึ้น notebook
  ***note: อย่าลืมแก้ตรง kernel ด้วย
  ***note2: ถ้าจะรัน query อย่าลืม 
	import os
	os.environ["DJANGO_ALLOW_ASYNC_UNSAFE"] = "true"

Field lookup
- filter() 
- exclude()
- get()

fieldname__exact — เท่ากับ (เหมือนเขียน fieldname=value)

fieldname__iexact — เท่ากัน แต่ไม่สนใจตัวพิมพ์ใหญ่เล็ก

fieldname__contains — ข้อความนี้อยู่ใน field นั้น

fieldname__gt — มากกว่า

fieldname__gte — มากกว่าหรือเท่ากับ

fieldname__lt — น้อยกว่า

fieldname__lte — น้อยกว่าหรือเท่ากับ

fieldname__in — อยู่ในลิสต์

fieldname__startswith — ข้อความขึ้นต้นด้วย

fieldname__endswith — ข้อความลงท้ายด้วย

