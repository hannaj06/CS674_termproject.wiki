SQL DDL

```sql
CREATE TABLE security_services(
user_id serial primary key,
email varchar not null,
user_pass char(32) not null,
user_name varchar not null,
phone varchar not null,
dob date not null,
mothers_name char(32) not null,
invalid_attempts smallint not null,
locked boolean not null,
account_type varchar not null
);

CREATE TABLE security_log(
id serial primary key,
user_name varchar not null,
email varchar not null,
timestamp timestamp not null,
notes text not null
);

CREATE TABLE security_api(
id serial primary key,
service_name varchar not null,
api_key char(32) not null
);

CREATE TABLE classes(
class_id serial primary key,
class_name varchar(60) not null,
description text
);


CREATE TABLE dorm(
id serial primary key,
dorm varchar(60) not null,
student_id int,
foreign key (student_id) references security_services(user_id)
);


create table courses(
course_id serial primary key,
class_id int not null,
student_id int not null,
foreign key (student_id)
	references security_services(user_id),
foreign key (class_id)
	references classes(class_id)
);




```
