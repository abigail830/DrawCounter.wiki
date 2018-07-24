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

#### * To get the default value as of today 
```
from datetime import date
join_date = models.DateField('The date joined as member', default=date.today)
```

#### * Define toString function for each object
If it is not defined, in backend admin page, it would only showing as "object1/object2 without detail info". Could use str() to convert the non-char fields.
Sample:
```
def __str__(self):
        return self.member.member_name + ': remain ' + str(self.available_count) + ' times @' + str(self.last_update_date)
```

#### * Regarding timezone setting
```
TIME_ZONE = 'Asia/Shanghai'  ---> if not set, default using UTC
USE_TZ = True
```

#### * To access in backend admin page
First to create user
``` 
python manage.py createsuperuser
```
Then to add the required table into admin
```
from counter.models import Member,Counter
# Register your models here.
admin.site.register(Member)
admin.site.register(Counter)
```

