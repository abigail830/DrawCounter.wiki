The tool is building with django+python. So here is also a summary for how to build it as django tutorial.

# Dev Env Setup

* To ensure the python3 and django is installed correctly
``` python3 -m django --version```

* To create the project
``` django-admin startproject DrawCounter```

* To create the app inside
``` python manage.py startapp counter```

* To startup the web server
``` python manage.py runserver```

# To design and prepare for DB models
Given the DB requirement is simple, we just using default SQLite is good enough.

### Command we used to make DB model changes:
* python3 manage.py makemigrations
* python3 manage.py migrate

### Model object define
Basically we just need 2 sets of info, one is the member personal info(such as name, mobile, reg_date, remark), another part is the counter, it would foreign key link to member with many-to-one relationship, and then its the last_udpate_time, and maybe a remark as well.

Detail could refer to [models.py](https://github.com/abigail830/DrawCounter/blob/master/counter/models.py)

