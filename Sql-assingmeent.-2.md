1.**Display the first name in uppercase for all employees.**
**cmd: select first_name, upper(first_name) from employees**
<img width="1920" height="1080" alt="2025-08-11 (1)" src="https://github.com/user-attachments/assets/5fc65b42-5972-4677-bb94-1b64de89c508" />
 
2. ****Show the last name in lowercase for all employees whose salary is greater than****
****cmd: select last_name, lower(last_name), salary from employees where salary> 10000**
<img width="1920" height="1080" alt="2025-08-11 (11)" src="https://github.com/user-attachments/assets/316f9f12-8a66-445f-bba7-2f2593675278" /> 

3. **Display employee full names in the format LAST_NAME, First_Name.**
**cmd: select last_name || ' ' || first_name "Full_name" from employees**
<img width="1920" height="1080" alt="2025-08-12" src="https://github.com/user-attachments/assets/923c34ca-504f-48d0-9592-53c4d58097ef" />

4. **Extract the first 4 characters of each employee's first name.**
**cmd: select first_name, substr(first_name,1,4) from employees;**









