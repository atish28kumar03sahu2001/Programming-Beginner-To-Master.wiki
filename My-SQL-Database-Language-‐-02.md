```sql
-- Create Database
create database test1;

-- How To Use Particular Database
use test1;

-- Create A Table Command In Database
create table candidate( croll bigint, cname varchar(50), cgender varchar(10), cdob date);

-- Insert Data's In A Particular Table
insert into candidate(croll, cname, cgender, cdob)
values 
(1, "Maks Void", "Male", "2001-03-28"),
(2, "Lipun Sahu", "Male", "2000-05-15"),
(3, "Sarita Dash", "Female", "2001-08-08"),
(4, "Monika Yen", "Female", "2001-09-18");

-- Show Data Of A Particular Table
select * from candidate;
```

# Datatypes In My SQL

## String

01. char() = 0 to 255
02. varchar() = 0 to 65,535
03. binary() = 0 to 255
04. varbinary() =  0 to 65,535
05. tinytext() = 255 character
06. text() = 65,535 bytes
07. mediumtext() = 16,777,215 character
08. longtext = 4,294,967,295 character
09. tinyblob = 255 bytes
10. blob() = 65,535 bytes
11. mediumblob() = 16,777,215 bytes
12. longblob() = 4,294,967,295 bytes
13. enum(val1, val2, val3,….) = list up to 65,535 values
14. set(val1, val2, val3,……..) = list up to 64 values

## Numeric

01. bit()= 1 to 64
02. tinyint() = -128 to 127
03. int() = -2,147,483,648 to 2,147,483,647
04. integer() = 2,147,483,648 to 2,147,483,647
05. smallint() = -32,768 to 32,767
06. mediumint() = -83,88,608 to 83,88,607
07. bigint() = -922,337,203,685,447,758,808 to 922,337,203,685,447,758,807
08. bool = 0 / 1
09. boolean = 0 / 1 
10. float(p) = 255.568
11. double(size, d) = 255.568
12. decimal(size, d) = size = 60, d = 30
13. dec(size, d) = size = 60, d = 30

## Date & Time

01. date = 1000-01-01 to 9999-12-31 = (year-month-date)	
02. datetime(fsp) = year-month-date hour:minute:second
03. timestamp(fsp) = year-month-date hour:minute:second
04. time(fsp) = hour:minute:second
05. year = four-digit format -> 1901
