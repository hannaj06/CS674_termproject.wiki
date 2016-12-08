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


CREATE TABLE courses(
course_id serial primary key,
class_id int not null,
student_id int not null,
foreign key (student_id)
	references security_services(user_id),
foreign key (class_id)
	references classes(class_id)
);


insert into dorm(dorm, student_id) values('A dorm', 1);
insert into dorm(dorm, student_id) values('A dorm', 2);
insert into dorm(dorm, student_id) values('A dorm', 3);
insert into dorm(dorm, student_id) values('A dorm', 4);
insert into dorm(dorm, student_id) values('B dorm', 5);
insert into dorm(dorm, student_id) values('B dorm', 6);
insert into dorm(dorm, student_id) values('B dorm', 7);
insert into dorm(dorm, student_id) values('B dorm', 8);
insert into dorm(dorm, student_id) values('C dorm', 9);
insert into dorm(dorm, student_id) values('C dorm', 10);
insert into dorm(dorm, student_id) values('C dorm', 11);
insert into dorm(dorm, student_id) values('C dorm', 12);
insert into dorm(dorm, student_id) values('C dorm', 13);


insert into security_services(email, user_pass, user_name, phone, dob, mothers_name, invalid_attempts, locked, account_type) 
values('example@email.com', md5('pass'), 'Adam', '555-555-5555', current_date, md5('moms name'), 0, False, 'webuser'); 

insert into security_services(email, user_pass, user_name, phone, dob, mothers_name, invalid_attempts, locked, account_type) 
values('example@email.com', md5('pass'), 'Arron', '555-555-5555', current_date, md5('moms name'), 0, False, 'webuser'); 

insert into security_services(email, user_pass, user_name, phone, dob, mothers_name, invalid_attempts, locked, account_type) 
values('example@email.com', md5('pass'), 'Abraham', '555-555-5555', current_date, md5('moms name'), 0, False, 'webuser'); 

insert into security_services(email, user_pass, user_name, phone, dob, mothers_name, invalid_attempts, locked, account_type) 
values('example@email.com', md5('pass'), 'Antonio', '555-555-5555', current_date, md5('moms name'), 0, False, 'webuser'); 

insert into security_services(email, user_pass, user_name, phone, dob, mothers_name, invalid_attempts, locked, account_type) 
values('example@email.com', md5('pass'), 'Brit', '555-555-5555', current_date, md5('moms name'), 0, False, 'webuser'); 

insert into security_services(email, user_pass, user_name, phone, dob, mothers_name, invalid_attempts, locked, account_type) 
values('example@email.com', md5('pass'), 'Barbare', '555-555-5555', current_date, md5('moms name'), 0, False, 'webuser'); 

insert into security_services(email, user_pass, user_name, phone, dob, mothers_name, invalid_attempts, locked, account_type) 
values('example@email.com', md5('pass'), 'Beth', '555-555-5555', current_date, md5('moms name'), 0, False, 'webuser'); 

insert into security_services(email, user_pass, user_name, phone, dob, mothers_name, invalid_attempts, locked, account_type) 
values('example@email.com', md5('pass'), 'Brooke', '555-555-5555', current_date, md5('moms name'), 0, False, 'webuser'); 

insert into security_services(email, user_pass, user_name, phone, dob, mothers_name, invalid_attempts, locked, account_type) 
values('example@email.com', md5('pass'), 'Chloe', '555-555-5555', current_date, md5('moms name'), 0, False, 'webuser'); 

insert into security_services(email, user_pass, user_name, phone, dob, mothers_name, invalid_attempts, locked, account_type) 
values('example@email.com', md5('pass'), 'Charlotte', '555-555-5555', current_date, md5('moms name'), 0, False, 'webuser'); 

insert into security_services(email, user_pass, user_name, phone, dob, mothers_name, invalid_attempts, locked, account_type) 
values('example@email.com', md5('pass'), 'Claire', '555-555-5555', current_date, md5('moms name'), 0, False, 'webuser'); 

insert into security_services(email, user_pass, user_name, phone, dob, mothers_name, invalid_attempts, locked, account_type) 
values('example@email.com', md5('pass'), 'Caroline', '555-555-5555', current_date, md5('moms name'), 0, False, 'webuser'); 

insert into security_services(email, user_pass, user_name, phone, dob, mothers_name, invalid_attempts, locked, account_type) 
values('example@email.com', md5('pass'), 'Catherine', '555-555-5555', current_date, md5('moms name'), 0, False, 'webuser'); 


insert into classes (class_name) values('ECON 101');
insert into classes (class_name) values('ECON 102');
insert into classes (class_name) values('ECON 103');
insert into classes (class_name) values('ECON 105');
insert into classes (class_name) values('ECON 106');
insert into classes (class_name) values('CS 101');
insert into classes (class_name) values('CS 102');
insert into classes (class_name) values('CS 103');
insert into classes (class_name) values('CS 104');
insert into classes (class_name) values('CS 105');
insert into classes (class_name) values('CS 106');
insert into classes (class_name) values('HIS 101');
insert into classes (class_name) values('HIS 102');
insert into classes (class_name) values('HIS 103');
insert into classes (class_name) values('HIS 104');
insert into classes (class_name) values('HIS 105');
insert into classes (class_name) values('HIS 106');
insert into classes (class_name) values('MATH 101');
insert into classes (class_name) values('MATH 102');
insert into classes (class_name) values('MATH 103');
insert into classes (class_name) values('MATH 104');
insert into classes (class_name) values('MATH 105');
insert into classes (class_name) values('MATH 106');
insert into classes (class_name) values('EGR 101');
insert into classes (class_name) values('EGR 102');
insert into classes (class_name) values('EGR 103');
insert into classes (class_name) values('EGR 104');
insert into classes (class_name) values('EGR 105');
insert into classes (class_name) values('EGR 106');


insert into courses(student_id, class_id) values('1',2);
insert into courses(student_id, class_id) values('1',5);
insert into courses(student_id, class_id) values('1',19);
insert into courses(student_id, class_id) values('1',10);
insert into courses(student_id, class_id) values('1',25);
insert into courses(student_id, class_id) values('1',14);
insert into courses(student_id, class_id) values('2',21);
insert into courses(student_id, class_id) values('2',3);
insert into courses(student_id, class_id) values('2',29);
insert into courses(student_id, class_id) values('2',14);
insert into courses(student_id, class_id) values('2',22);
insert into courses(student_id, class_id) values('2',20);
insert into courses(student_id, class_id) values('3',10);
insert into courses(student_id, class_id) values('3',23);
insert into courses(student_id, class_id) values('3',16);
insert into courses(student_id, class_id) values('3',14);
insert into courses(student_id, class_id) values('3',23);
insert into courses(student_id, class_id) values('3',3);
insert into courses(student_id, class_id) values('4',7);
insert into courses(student_id, class_id) values('4',6);
insert into courses(student_id, class_id) values('4',18);
insert into courses(student_id, class_id) values('4',11);
insert into courses(student_id, class_id) values('4',27);
insert into courses(student_id, class_id) values('4',2);
insert into courses(student_id, class_id) values('5',9);
insert into courses(student_id, class_id) values('5',2);
insert into courses(student_id, class_id) values('5',1);
insert into courses(student_id, class_id) values('5',18);
insert into courses(student_id, class_id) values('5',23);
insert into courses(student_id, class_id) values('5',6);
insert into courses(student_id, class_id) values('6',28);
insert into courses(student_id, class_id) values('6',22);
insert into courses(student_id, class_id) values('6',2);
insert into courses(student_id, class_id) values('6',14);
insert into courses(student_id, class_id) values('6',9);
insert into courses(student_id, class_id) values('6',11);
insert into courses(student_id, class_id) values('7',6);
insert into courses(student_id, class_id) values('7',20);
insert into courses(student_id, class_id) values('7',12);
insert into courses(student_id, class_id) values('7',18);
insert into courses(student_id, class_id) values('7',10);
insert into courses(student_id, class_id) values('7',7);
insert into courses(student_id, class_id) values('8',10);
insert into courses(student_id, class_id) values('8',12);
insert into courses(student_id, class_id) values('8',1);
insert into courses(student_id, class_id) values('8',11);
insert into courses(student_id, class_id) values('8',5);
insert into courses(student_id, class_id) values('8',29);
insert into courses(student_id, class_id) values('9',12);
insert into courses(student_id, class_id) values('9',2);
insert into courses(student_id, class_id) values('9',7);
insert into courses(student_id, class_id) values('9',19);
insert into courses(student_id, class_id) values('9',1);
insert into courses(student_id, class_id) values('9',23);
insert into courses(student_id, class_id) values('10',28);
insert into courses(student_id, class_id) values('10',21);
insert into courses(student_id, class_id) values('10',27);
insert into courses(student_id, class_id) values('10',12);
insert into courses(student_id, class_id) values('10',20);
insert into courses(student_id, class_id) values('10',19);
insert into courses(student_id, class_id) values('11',14);
insert into courses(student_id, class_id) values('11',9);
insert into courses(student_id, class_id) values('11',26);
insert into courses(student_id, class_id) values('11',17);
insert into courses(student_id, class_id) values('11',27);
insert into courses(student_id, class_id) values('11',21);
insert into courses(student_id, class_id) values('12',20);
insert into courses(student_id, class_id) values('12',7);
insert into courses(student_id, class_id) values('12',6);
insert into courses(student_id, class_id) values('12',26);
insert into courses(student_id, class_id) values('12',12);
insert into courses(student_id, class_id) values('12',11);
insert into courses(student_id, class_id) values('13',1);
insert into courses(student_id, class_id) values('13',14);
insert into courses(student_id, class_id) values('13',18);
insert into courses(student_id, class_id) values('13',10);
insert into courses(student_id, class_id) values('13',25);
insert into courses(student_id, class_id) values('13',13);
```
