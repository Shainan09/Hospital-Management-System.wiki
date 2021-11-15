Hospital Management System
Database Management Final Project
Simple Problem Statement:

•       A healthcare clinic that provides a variety of services is seeking to create a database to track patient appointments. The clinic separates doctors into offices by specialty. Each office has one or more doctors, one or more nurses, and one or more staff employees. Each patient arrives with an appointment to see a specific doctor in a specific room. The assigned doctor is assisted by whatever nurse is assigned to their department that day. After the appointment, the clinic sends a bill to the patient tracking each individual service that was provided. The clinic classifies all services as either a medical procedure, a medication, or a consultation with a doctor.



Business Rules:

•        Each appointment is made with one doctor and one patient
•        Each appointment is held in one and only one room.
•        Each appointment results in one bill that may contain many services provided at that appointment
•        Services will be of type Procedure, Medication, or Consultation
•        Each doctor is assigned to one department and a department may have many doctors assigned to it
•        Each nurse is assigned to one department and a department may have many nurses
•        Each staff employee is assigned to one department and a department may have many staff members
•        The clinic is open weekdays from 9am to 5pm. Doctors and nurses are salaried and work each day the clinic is open. Staff are hourly employees (part or full time).
•        If the patient has insurance, bills are automatically sent to insurance before going to the patient for the remaining amount.


Entities (Go through normalization checklist for 3NF): 
Office: Office_ID (PK), Office_Specialty, Office_Phone_Number, /Num_of_Employees
Employee: Emp_ID (PK), Emp_FName, Emp_LName, Emp_DOB, Emp_Type (Note: subtype discriminator, types are doctor, nurse, and staff), Office_ID (FK)
Doctor (Subtype of Employee):  Emp_ID (PK), Doctor_Specialty, Doctor_Certification_Number, Doctor_Degree_Type (Note: M.D. or D.O.), Doctor_Salary
Nurse (Subtype of Employee): Emp_ID (PK), Nurse_Rank (Note: Nurse Practitioner, RN, Etc), Nurse_Certification_Number, Nurse_Salary
Staff (Subtype of Employee):   Emp_ID (PK), Staff_Job_Title, Staff_Hours_per_Week, Staff_Hourly_Wage
Appointment: Apt_Num (PK), Emp_ID (FK), Patient_ID (FK), Room_Num (FK), Bill_Num (FK) Apt_Date, Apt_Time, Apt_Reason (Note: String description of patient’s problem)
Patient: Patient_ID (PK), Patient_FName, Patient_LName, Patient_DOB, Patient_Phone_Number, Patient_Insurance_Number (Note: Can be null)
Room: Room_Num (PK), Room_Type (Note: surgical, exam, etc), Room_Floor, Room_Capacity
Bill: Bill_Num (PK), /Bill_Total, Bill_Amount_Paid_By_Insurance, Bill_Issued_Date, Bill_Due_Date, Bill_Status (Note: Paid, waiting for insurance, pending, unpaid, late)
Service: Service_Num (PK), Service_Type(Subtype Discriminator),  Service_Duration, Service_Price, Bill_Num (FK)
Procedure: Service_Num (PK), Procedure_Name, Procedure_Outcome, Procedure_Notes
Medication: Service_Num (PK), Medication_Name, Medication_Pharmacy_Name
Consultation: Service_Num (PK), Consultation_Topic, Consultation_Outcome









Draft ERD: 



SQL SCRIPT FOR CREATING THE DATABASE

/*CREATE DATABASE CLINIC_DATABASE */

USE CLINIC_DATABASE

CREATE TABLE OFFICE (
OFFICE_ID	INTEGER PRIMARY KEY,
OFFICE_SPECIALTY		VARCHAR(35) 	NOT NULL,
OFFICE_PHONE 		VARCHAR(14) 		NOT NULL,
OFFICE_NUM_OF_EMP   	CHAR(2) 		NOT NULL);

CREATE TABLE EMPLOYEE (
EMP_ID  		INTEGER		PRIMARY KEY,
EMP_FNAME		VARCHAR(15) 	NOT NULL,
EMP_LNAME		VARCHAR(15) 	NOT NULL,
EMP_DOB		DATETIME,
EMP_TYPE		CHAR(10),
EMP_HIRE_DATE	DATETIME,
OFFICE_ID		INTEGER,
EMP_PHONE		CHAR(14),
FOREIGN KEY (OFFICE_ID) REFERENCES OFFICE(OFFICE_ID));

CREATE TABLE DOCTOR (
EMP_ID  	INTEGER	PRIMARY KEY,
DOCTOR_SPECIALTY	VARCHAR(20),
DOCTOR_CERTIFICATION_NUMBER VARCHAR(10),
DOCTOR_DEGREE_TYPE	VARCHAR(4),
DOCTOR_SALARY	MONEY,
FOREIGN KEY (EMP_ID) REFERENCES EMPLOYEE(EMP_ID));

CREATE TABLE NURSE (
EMP_ID  	INTEGER	PRIMARY KEY,
NURSE_RANK	VARCHAR(20),
NURSE_CERTIFICATION_NUMBER VARCHAR(10),
NURSE_SALARY MONEY,
FOREIGN KEY (EMP_ID) REFERENCES EMPLOYEE(EMP_ID));

CREATE TABLE STAFF (
EMP_ID  	INTEGER	PRIMARY KEY,
STAFF_JOB_TITLE 	VARCHAR(40),
STAFF_HOURS_PER_WEEK INTEGER,
STAFF_HOURLY_WAGE MONEY,
FOREIGN KEY (EMP_ID) REFERENCES EMPLOYEE(EMP_ID));

CREATE TABLE PATIENT (
PATIENT_ID 	INTEGER NOT NULL PRIMARY KEY,
PATIENT_FNAME	VARCHAR(15) NOT NULL,
PATIENT_LNAME	VARCHAR(15) NOT NULL,
PATIENT_DOB	DATETIME,
PATIENT_PHONE_NUMBER  	VARCHAR(8),
PATIENT_INSURANCE_NUMBER  VARCHAR(10));

CREATE TABLE BILL (
BILL_NUMBER     INTEGER PRIMARY KEY,
BILL_TOTAL  	MONEY,
BILL_AMOUNT_PAID_BY_INSURANCE INTEGER,
BILL_ISSUED_DATE  	DATETIME DEFAULT CURRENT_TIMESTAMP NOT NULL,
BILL_DUE_DATE    DATETIME	NOT NULL,
BILL_STATUS  VARCHAR(40));


CREATE TABLE ROOM (
ROOM_NUM	INTEGER	PRIMARY KEY,
ROOM_TYPE		VARCHAR(20),
ROOM_FLOOR	INTEGER,
ROOM_CAPACITY	INTEGER);

CREATE TABLE APPOINTMENT (
APT_NUM  	INTEGER	PRIMARY KEY,
EMP_ID      INTEGER,
PATIENT_ID  INTEGER,
ROOM_NUM    INTEGER,
BILL_NUMBER    INTEGER,
APT_DATE_TIME    DATETIME,
APT_REASON  VARCHAR(200) NOT NULL,
FOREIGN KEY (PATIENT_ID) REFERENCES PATIENT(PATIENT_ID),
FOREIGN KEY (EMP_ID) REFERENCES DOCTOR(EMP_ID),
FOREIGN KEY (ROOM_NUM) REFERENCES ROOM(ROOM_NUM),
FOREIGN KEY (BILL_NUMBER) REFERENCES BILL(BILL_NUMBER));

CREATE TABLE SERVICE_PROVIDED (
SERVICE_NUM  	INTEGER	PRIMARY KEY,
SERVICE_TYPE	VARCHAR(20),
SERVICE_DURATION	INTEGER,
SERVICE_PRICE		MONEY,
BILL_NUMBER		INTEGER,
FOREIGN KEY (BILL_NUMBER) REFERENCES BILL(BILL_NUMBER));

CREATE TABLE MEDICAL_PROCEDURE (
SERVICE_NUM  	INTEGER	PRIMARY KEY,
PROCEDURE_NAME	VARCHAR(40),
PROCEDURE_OUTCOME	VARCHAR(100),
PROCEDURE_NOTES	VARCHAR(200),
FOREIGN KEY (SERVICE_NUM) REFERENCES SERVICE_PROVIDED(SERVICE_NUM));

CREATE TABLE MEDICATION (
SERVICE_NUM  	INTEGER	PRIMARY KEY,
MEDICATION_NAME		VARCHAR(50),
MEDICATION_PHARMACY_NAME	VARCHAR(50),
FOREIGN KEY (SERVICE_NUM) REFERENCES SERVICE_PROVIDED(SERVICE_NUM));

CREATE TABLE CONSULTATION (
SERVICE_NUM  	INTEGER	PRIMARY KEY,
CONSULTATION_TOPIC	VARCHAR(50),
CONSULTATION_OUTCOME	VARCHAR(200),
FOREIGN KEY (SERVICE_NUM) REFERENCES SERVICE_PROVIDED(SERVICE_NUM));






























SQL SCRIPT FOR ENTERING DATA


/* ROOM DATA (VALUES FOR ROOM CAPACITY ARE IN # of PEOPLE) */

INSERT INTO ROOM VALUES(101, 'General', 1, 4 );
INSERT INTO ROOM VALUES(102, 'Consultation', 1, 3);
INSERT INTO ROOM VALUES(103, 'Examination', 1, 4);
INSERT INTO ROOM VALUES(104, 'Laboratory', 1, 6);
INSERT INTO ROOM VALUES(201, 'Examination', 2, 4);
INSERT INTO ROOM VALUES(202, 'Surgery', 2, 6);
INSERT INTO ROOM VALUES(203, 'Consultation', 2, 3);
INSERT INTO ROOM VALUES(301, 'Examination', 3, 4);
INSERT INTO ROOM VALUES(302, 'Surgery', 3, 6);
INSERT INTO ROOM VALUES(303, 'ICU', 3, 8);


/* PATIENT DATA */

INSERT INTO PATIENT VALUES(0011,'John', 'Davis', ' 03-MAR-1959', '365-5960', 'BC818395');
INSERT INTO PATIENT VALUES(1276, 'Emily', 'Barrett', '06-JUN-1990', '503-3411', 'DD780516');
INSERT INTO PATIENT VALUES(0178, 'Bryan', 'Adrian', '28-FEB-1988', '850-5000', 'EJ500651');
INSERT INTO PATIENT VALUES(0792, 'Janet', 'Hamilton', '03-NOV-1945', '111-3863', 'IW360112');
INSERT INTO PATIENT VALUES(1003, 'Laura', 'Johnson', '29-JUN-2000', '365-3423', 'CJ001721');
INSERT INTO PATIENT VALUES(0960, 'Becca', 'Martinez', '15-JAN-1996', '239-0566', 'VM694432');
INSERT INTO PATIENT VALUES(1045, 'Dorathy', 'Gray', '30-SEP-2005', '112-2210', 'MC161827');
INSERT INTO PATIENT VALUES(0654, 'Mary', 'Roberts', '12-DEC-1999', '609-4359', 'FL200068');
INSERT INTO PATIENT VALUES(0883, 'Paul', 'Williams', '01-JUL-1982', '200-4308', 'TT553075');
INSERT INTO PATIENT VALUES(0008, 'Richard', 'Smith', '16-JUL-1969', '580-5700', 'XB989703');
INSERT INTO PATIENT VALUES(0440, 'Bill', 'Lopez', '06-OCT-1992', '709-9129', 'NU491129');
INSERT INTO PATIENT VALUES(1026, 'Edward', 'Thompson', '27-APR-1977', '460-8000', 'YQ319888');

/* OFFICE DATA */

INSERT INTO OFFICE VALUES(1,'Cardiology','615-223-3234','2');
INSERT INTO OFFICE VALUES(2,'Neurology','615-215-8995','2');
INSERT INTO OFFICE VALUES(3,'Oncology','615-228-3245','2');
INSERT INTO OFFICE VALUES(4,'Radiology','615-889-2546','1');
INSERT INTO OFFICE VALUES(5,'Psychiatry','615-678-1419','1');
INSERT INTO OFFICE VALUES(6,'Allergy','615-678-3998','1');
INSERT INTO OFFICE VALUES(7,'Gynecology','615-228-1410','1');
INSERT INTO OFFICE VALUES(8,'Endocrinology','615-898-1234','10');
INSERT INTO OFFICE VALUES(9,'Dermatology','615-227-0093','4');
INSERT INTO OFFICE VALUES(10,'Gastroenterology'  ,'615-890-3529','3');
  

/* EMPLOYEE DATA */

INSERT INTO EMPLOYEE VALUES(101,'Ramas','Alfred','01-NOV-1961','Doctor','10-NOV-2019',1,'615-987-3620');
INSERT INTO EMPLOYEE VALUES(102,'Dunne','Leona','03-FEB-1989','Doctor','23-JAN-2008',2,'615-654-3256');
INSERT INTO EMPLOYEE VALUES(103,'Smith','Kathy','05-OCT-1976','Doctor','12-APR-2015',3,'615-321-9098');
INSERT INTO EMPLOYEE VALUES(104,'Doug','Cruise','07-JAN-1993','Doctor','14-DEC-2018',4,'615-094-3365');
INSERT INTO EMPLOYEE VALUES(105,'Abby','Lipka','09-MAR-1971','Doctor','16-JUN-1997',5,'615-764-9844');
INSERT INTO EMPLOYEE VALUES(106,'Adam','Ding','11-FEB-1988','Doctor','18-SEP-1997',6,'615-867-7876');
INSERT INTO EMPLOYEE VALUES(107,'Adrian','Sheppe','13-DEC-1969','Doctor','20-MAR-2000',7,'615-540-3266');
INSERT INTO EMPLOYEE VALUES(108,'Aimee','Hittinger','15-APR-1991','Doctor','22-DEC-2013',8,'615-144-4701');
INSERT INTO EMPLOYEE VALUES(109,'Alan','Spindel','17-Jun-1983','Doctor','24-NOV-2005',9,'615-952-7987');
INSERT INTO EMPLOYEE VALUES(110,'Alex','Dixon','19-MAY-1982','Doctor','28-OCT-2014',10,'615-032-0989');

INSERT INTO EMPLOYEE VALUES(111,'Andrew','Cavish','21-JUL-1991','Nurse','26-SEP-2013',1,'615-082-9831');
INSERT INTO EMPLOYEE VALUES(112,'Daniel','Rust','23-SEP-1993','Nurse','30-AUG-2016',2,'615-733-0763');
INSERT INTO EMPLOYEE VALUES(113,'Emily','Rose','25-AUG-1989','Nurse','05-JUL-2011',3,'615-391-7431');
INSERT INTO EMPLOYEE VALUES(114,'Herman','Chan','27-OCT-1987','Nurse','20-JUN-2020',4,'615-054-1209');
INSERT INTO EMPLOYEE VALUES(115,'Jane','Wang','29-NOV-1997','Nurse','10-MAY-2020',5,'615-651-9871');
INSERT INTO EMPLOYEE VALUES(116,'Karen','Payne','31-OCT-1992','Nurse','15-APR-2017',6,'615-823-8294');
INSERT INTO EMPLOYEE VALUES(117,'Kimberley','Benzie','02-DEC-1994','Nurse','17-MAR-2019',7,'615-937-7124');
INSERT INTO EMPLOYEE VALUES(118,'Mac','Seder','04-MAR-1989','Nurse','23-FEB-2016',8,'615-290-7865');
INSERT INTO EMPLOYEE VALUES(119,'Matthew','Long','06-JAN-1985','Nurse','18-JAN-2008',9,'615-293-0222');
INSERT INTO EMPLOYEE VALUES(120,'Michael','Stelma','08-MAR-1971','Nurse','01-NOV-1999',10,'615-205-1204');

INSERT INTO EMPLOYEE VALUES(121,'Williams','George','03-NOV-1991','Staff','03-NOV-2000',1,'615-123-9813');
INSERT INTO EMPLOYEE VALUES(122,'Smith','Olette','18-OCT-1987','Staff','09-Jul-2002',2,'615-456-6521');
INSERT INTO EMPLOYEE VALUES(123,'Farriss','Anne','2-JAN-1988','Staff','31-MAY-2004',3,'615-789-8975');
INSERT INTO EMPLOYEE VALUES(124,'Orlando','Myron','16-AUG-1975','Staff','15-SEP-2006',4,'615-101-3275');
INSERT INTO EMPLOYEE VALUES(125,'Olowski','Paul','21-FEB-1983','Staff','05-OCT-2008',5,'615-134-0997');
INSERT INTO EMPLOYEE VALUES(126,'Brown','James','14-APR-1981','Staff','07-JUN-2010',6,'615-789-3286');
INSERT INTO EMPLOYEE VALUES(127,'Smythe','Melanie','07-NOV-1977','Staff','03-DEC-2012',7,'615-543-8754');
INSERT INTO EMPLOYEE VALUES(128,'Diante','Jorge','23-MAR-1990','Staff','14-MAR-2014',8,'615-054-1356');
INSERT INTO EMPLOYEE VALUES(129,'Brandon','Marie','19-JUN-1994','Staff','27-APR-2016',9,'615-654-3765');
INSERT INTO EMPLOYEE VALUES(130,'Kolmycz','George','11-DEC-2000','Staff','03-FEB-2018',10,'615-195-9787');

/* DOCTOR DATA */

INSERT INTO DOCTOR VALUES(101,'Cardiology','PAT1000036','MBBS',7000);
INSERT INTO DOCTOR VALUES(102,'Neurology','5UYU364572','MBBS',7500);
INSERT INTO DOCTOR VALUES(103,'Oncology','DF7675Q171','MBBS',7800);
INSERT INTO DOCTOR VALUES(104,'Radiology','HJJ6234564','MD',8100);
INSERT INTO DOCTOR VALUES(105,'Psychiatry','917OUO2487','MD',8800);
INSERT INTO DOCTOR VALUES(106,'Allergy','43653WER5','MD',9700);
INSERT INTO DOCTOR VALUES(107,'Gynecology','BCN2143514','MD',9850);
INSERT INTO DOCTOR VALUES(108,'Endocrinology','KHD8095498','MBBS',6500);
INSERT INTO DOCTOR VALUES(109,'Dermatology','MLK3279836','MBBS',7700);
INSERT INTO DOCTOR VALUES(110,'Gastroenterology','ERT2145332','MD',8500);

/* NURSE DATA */
INSERT INTO NURSE VALUES(111,'Assistant Nurse','6565KJL',1500);
INSERT INTO NURSE VALUES(112,'Relief Charge Nurse','6215DGH',2700);
INSERT INTO NURSE VALUES(113,'Nurse Anesthetist','2155BNB',3000);
INSERT INTO NURSE VALUES(114,'Charge Nurse','1286FHQ',1500);
INSERT INTO NURSE VALUES(115,'Staff Nurse','6786CFD',1500);
INSERT INTO NURSE VALUES(116,'Clinical Nurse','4521FXS',3000);
INSERT INTO NURSE VALUES(117,'Assistant Nurse','0779AWE',2900);
INSERT INTO NURSE VALUES(118,'Supervisor Nurse','0972GHJ',4000);
INSERT INTO NURSE VALUES(119,'Nursing Manager','5757REA',4200);
INSERT INTO NURSE VALUES(120,'Head Nurse','1354HHB',4500);

/*STAFF DATA */
INSERT INTO STAFF VALUES(121,'Administrative',40,22);
INSERT INTO STAFF VALUES(122,'Janitor',51,15);
INSERT INTO STAFF VALUES(123,'Clerical',55,15);
INSERT INTO STAFF VALUES(124,'Administrative',42,22);
INSERT INTO STAFF VALUES(125,'Janitor',56,15);
INSERT INTO STAFF VALUES(126,'Clerical',53,15);
INSERT INTO STAFF VALUES(127,'Administrative',36,22);
INSERT INTO STAFF VALUES(128,'Janitor',59,15);
INSERT INTO STAFF VALUES(129,'Clerical',48,15);
INSERT INTO STAFF VALUES(130,'Administrative',45,22);


/* BILL DATA */

INSERT INTO BILL VALUES(1501,65000.00,34500,'16-NOV-2020','01-jan-2021','Pending Bill');
INSERT INTO BILL VALUES(1502,78000.00,75000,'17-NOV-2020','02-jan-2021','Completed Bill');
INSERT INTO BILL VALUES(1503,89000.00,45000,'18-NOV-2020','03-jan-2021','Pending Bill');
INSERT INTO BILL VALUES(1504,91000.00,50000,'19-NOV-2020','04-jan-2021','Pending Bill');
INSERT INTO BILL VALUES(1505,41200.00,41000,'20-NOV-2020','05-jan-2021','Pending Bill');
INSERT INTO BILL VALUES(1506,88000.00,76000,'21-NOV-2020','06-jan-2021','Completed Bill');
INSERT INTO BILL VALUES(1507,32000.00,00,'22-NOV-2020','07-jan-2021','Completed Bill');
INSERT INTO BILL VALUES(1508,5000.00,4500,'23-NOV-2020','08-jan-2021','Pending Bill');
INSERT INTO BILL VALUES(1509,71000.00,71000,'24-NOV-2020','09-jan-2021','Completed Bill');
INSERT INTO BILL VALUES(1510,98000.00,13000,'25-NOV-2020','10-jan-2021','Pending Bill');

/* SERVICE_PROVIDED DATA */

INSERT INTO SERVICE_PROVIDED VALUES(1,'MEDICAL_PROCEDURE',60,1000.00,1501);
INSERT INTO SERVICE_PROVIDED VALUES(2,'MEDICAL_PROCEDURE',60,1000.00,1502);
INSERT INTO SERVICE_PROVIDED VALUES(3,'MEDICAL_PROCEDURE',60,1000.00,1503);
INSERT INTO SERVICE_PROVIDED VALUES(4,'MEDICAL_PROCEDURE',30,500.00,1504);
INSERT INTO SERVICE_PROVIDED VALUES(5,'MEDICAL_PROCEDURE',30,500.00,1505);
INSERT INTO SERVICE_PROVIDED VALUES(6,'MEDICAL_PROCEDURE',30,500.00,1506);
INSERT INTO SERVICE_PROVIDED VALUES(7,'MEDICAL_PROCEDURE',120,2000.00,1507);
INSERT INTO SERVICE_PROVIDED VALUES(8,'MEDICAL_PROCEDURE',120,2000.00,1508);
INSERT INTO SERVICE_PROVIDED VALUES(9,'MEDICAL_PROCEDURE',120,2000.00,1509);
INSERT INTO SERVICE_PROVIDED VALUES(10,'MEDICAL_PROCEDURE',180,3000.00,1510);
INSERT INTO SERVICE_PROVIDED VALUES(11,'MEDICATION',15,150.00,1501);
INSERT INTO SERVICE_PROVIDED VALUES(12,'MEDICATION',15,150.00,1502);
INSERT INTO SERVICE_PROVIDED VALUES(13,'MEDICATION',15,100.00,1503);
INSERT INTO SERVICE_PROVIDED VALUES(14,'MEDICATION',15,50.00,1504);
INSERT INTO SERVICE_PROVIDED VALUES(15,'MEDICATION',15,75.00,1505);
INSERT INTO SERVICE_PROVIDED VALUES(16,'MEDICATION',15,25.00,1506);
INSERT INTO SERVICE_PROVIDED VALUES(17,'MEDICATION',15,25.00,1507);
INSERT INTO SERVICE_PROVIDED VALUES(18,'MEDICATION',10,25.00,1508);
INSERT INTO SERVICE_PROVIDED VALUES(19,'MEDICATION',10,200.00,1509);
INSERT INTO SERVICE_PROVIDED VALUES(20,'MEDICATION',10,99.99,1510);
INSERT INTO SERVICE_PROVIDED VALUES(21,'CONSULTATION',15,50.00,1501);
INSERT INTO SERVICE_PROVIDED VALUES(22,'CONSULTATION',15,50.00,1502);
INSERT INTO SERVICE_PROVIDED VALUES(23,'CONSULTATION',15,50.00,1503);
INSERT INTO SERVICE_PROVIDED VALUES(24,'CONSULTATION',30,100.00,1504);
INSERT INTO SERVICE_PROVIDED VALUES(25,'CONSULTATION',30,100.00,1505);
INSERT INTO SERVICE_PROVIDED VALUES(26,'CONSULTATION',30,100.00,1506);
INSERT INTO SERVICE_PROVIDED VALUES(27,'CONSULTATION',45,150.00,1507);
INSERT INTO SERVICE_PROVIDED VALUES(28,'CONSULTATION',45,150.00,1508);
INSERT INTO SERVICE_PROVIDED VALUES(29,'CONSULTATION',60,200.00,1509);
INSERT INTO SERVICE_PROVIDED VALUES(30,'CONSULTATION',60,200.00,1510);


/* MEDICAL_PRODCEDURE DATA */

INSERT INTO MEDICAL_PROCEDURE VALUES(1,'Aortic Surgery',' Success','Visit again in 6 weeks for general Checkup ');
INSERT INTO MEDICAL_PROCEDURE VALUES(2,'Spinal neurosurgery','Success','No further checkup required');
INSERT INTO MEDICAL_PROCEDURE VALUES(3,'Pancreatic Surgery','Next date to be scheduled','Visit again in 1 week for Surgery ');
INSERT INTO MEDICAL_PROCEDURE VALUES(4,'Interventional','Success','General follow-up checkup after 4 weeks');
INSERT INTO MEDICAL_PROCEDURE VALUES(5,'Self Help Plan','Counselling session successful','Next counselling session in 2 weeks');
INSERT INTO MEDICAL_PROCEDURE VALUES(6,'Breast Cancer','Complications','Reperforn surgery in 1 week');
INSERT INTO MEDICAL_PROCEDURE VALUES(7,'Colposcopy','Success','No follow up checkup required');
INSERT INTO MEDICAL_PROCEDURE VALUES(8,'Ashley Treatment','Next date to be scheduled','Visit again in 1 week for Surgery');
INSERT INTO MEDICAL_PROCEDURE VALUES(9,'Skin Graft','Success','Prescribed Medication');
INSERT INTO MEDICAL_PROCEDURE VALUES(10,'Liver Scan','Success','Scan Report provided to the patient');

/* MEDICATION DATA */

INSERT INTO MEDICATION VALUES(11,'Morphine','cvs');
INSERT INTO MEDICATION VALUES(12,'Neurontin','Peoples Rx');
INSERT INTO MEDICATION VALUES(13,'Tylenol','Texan Pharmacy');
INSERT INTO MEDICATION VALUES(14,'Sevoflurane','Liberty Pharmacy');
INSERT INTO MEDICATION VALUES(15,'Propofol','HEB Pharmacy');
INSERT INTO MEDICATION VALUES(16,'Valium','Peoples Rx');
INSERT INTO MEDICATION VALUES(17,'benzodiazepine','Henry Schein');
INSERT INTO MEDICATION VALUES(18,'Dilaudid','CVS');
INSERT INTO MEDICATION VALUES(19,'hydromorphone','Martin’s Wellness');
INSERT INTO MEDICATION VALUES(20,'opioids','Tarrytown Pharmacy');

/* CONSULTATION DATA */
INSERT INTO CONSULTATION VALUES(21,'Pre-Operative Consultation', 'Operation rescheduled due to change in patient condition');
INSERT INTO CONSULTATION VALUES(22,'Pre-Operative Consultation','Operation can continue as scheduled.');
INSERT INTO CONSULTATION VALUES(23,'Pre-Operative Consultation','Operation can continue as scheduled.');
INSERT INTO CONSULTATION VALUES(24,'Post-Operative Consultation','Patient given post operative instruction and should follow up in 2 weeks');
INSERT INTO CONSULTATION VALUES(25,'Post-Operative Consultation','Patient given post operative instruction and should follow up in 1 month');
INSERT INTO CONSULTATION VALUES(26,'Post-Operative Consultation','Patient should refrain from lifting more than 10 lbs for 2 months.');
INSERT INTO CONSULTATION VALUES(27,'Medication Question','Patient changed to different medication due to side effects.');
INSERT INTO CONSULTATION VALUES(28,'Medication Question','Medication dosage increased due to persistent symptoms.');
INSERT INTO CONSULTATION VALUES(29,'Medication Question','Patient reported medication was too expensive, changed to a generic equivalent.');
INSERT INTO CONSULTATION VALUES(30,'Medication Question','Patient provided with dosing instructions appropriate for their age/weight. Previous dosage ineffective.Follow up in 1 month.');


/* APPOINTMENT DATA */
INSERT INTO APPOINTMENT VALUES(1, 101, 0011, 102, 1501,'2020-11-01 09:00:00', 'Patient having difficulty breathing');
INSERT INTO APPOINTMENT VALUES(2, 102, 1276, 201, 1502, '2020-11-05 11:00:00', 'Patient showing symptoms of neurological disorder');
INSERT INTO APPOINTMENT VALUES(3, 103, 0178, 103, 1503,'2020-11-08 10:00:00', 'Patient needs to be examined'); 
INSERT INTO APPOINTMENT VALUES(4, 104, 0792, 104, 1504,'2020-11-10 13:00:00', 'An X-ray needs to be performed on patient'); 
INSERT INTO APPOINTMENT VALUES(5, 105, 1003, 203, 1505,'2020-11-10 16:00:00', 'Patient showing symptoms of psychiatric disorder');
INSERT INTO APPOINTMENT VALUES(6, 106, 0960, 202, 1506,'2020-11-11 10:30:00', 'A surgical operation to be performed on patient');
INSERT INTO APPOINTMENT VALUES(7, 107, 1045, 301, 1507,'2020-11-11 15:00:00', 'Patient to be examined by a gynecologist');
INSERT INTO APPOINTMENT VALUES(8, 108, 0654, 102, 1508,'2020-11-12 09:30:00', 'Diabetic patient follow-up visit');
INSERT INTO APPOINTMENT VALUES(9, 109, 0883, 102, 1509,'2020-11-14 11:30:00', 'Patient experiencing some skin disorder');
INSERT INTO APPOINTMENT VALUES(10, 110, 0008, 201, 1510,'2020-11-14 15:30:00', 'Patient experiencing indigestion related issues');













REPORT IDEAS

Show all bills that are pending (unpaid) as of now (Anthony)
Show all employee pay (Salary and Hours*hourly rate) (Folusayo)
Show all appointments on a given day (Shainan) 
Show a given bill and all associated services (Alex)


Show all appointments on a given day



declare @appointment_date datetime = '2020-11-11'

select 
appointment.apt_num as APPOINTMENT_NUMBER,
appointment.APT_DATE_TIME as APPOINTMENT_DATE_TIME, 
concat (patient.patient_fname,' ',patient.patient_lname)as [PATIENT FULL NAME],
patient.patient_insurance_number as [PATIENT INSURANCE NUMBER],
Room.Room_num as ROOM_NUMBER
from appointment join patient
on patient.patient_id=appointment.patient_id join ROOM
on appointment.Room_num = Room.Room_num
where convert(DATE,appointment.APT_DATE_TIME) = @appointment_date
group by appointment.apt_num,appointment.APT_DATE_TIME,Room.Room_num,patient.patient_fname,patient.patient_lname,patient.patient_DOB,patient.patient_insurance_number
go



Show all employee pay



select employee.emp_id,
concat(emp_fname, ' ',emp_lname) as [Employee Full name],
staff_job_title, staff_hours_per_week, staff_hourly_wage,  
(staff_hours_per_week * staff_hourly_wage) as [Total Weekly pay]
from employee join staff
on employee.emp_id = staff.emp_id
group by employee.emp_id, emp_fname, emp_lname, staff_job_title, staff_hours_per_week, staff_hourly_wage

Show all Unpaid bills



select 
concat (p.patient_fname,' ',p.patient_lname)as [PATIENT FULL NAME],
b.bill_status, b.bill_due_date as [DUE_DATE],b.bill_total
from patient p 
inner join appointment a on p.patient_id = a.patient_id
join bill b on a.bill_number = b.bill_number
where ((b.BILL_TOTAL > 0) and b.bill_status = 'Pending Bill')

 
Show all Services Associated with a Bill Number;p



declare @bill_id int = 1501
select 
	SERVICE_NUM, SERVICE_TYPE, SERVICE_DURATION, SERVICE_PRICE
from SERVICE_PROVIDED
where (BILL_NUMBER = @bill_id)



