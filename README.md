# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT
<img width="610" height="87" alt="Screenshot 2026-12-02 151849" src="https://github.com/user-attachments/assets/8f428a85-517a-4212-9cec-4977d742aa5d" />

Remove the directory "my-folder"

## COMMAND AND OUTPUT
<img width="695" height="445" alt="Screenshot 2026-12-02 151858" src="https://github.com/user-attachments/assets/24ffa286-bf21-4608-80ec-a7c144a2a991" />


Create the file Rose.txt

## COMMAND AND OUTPUT
<img width="757" height="121" alt="Screenshot 2026-12-02 151907" src="https://github.com/user-attachments/assets/02f3f620-e13c-4f62-bb16-7d36b6997d84" />


Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT
<img width="757" height="121" alt="Screenshot 2026-12-02 151907" src="https://github.com/user-attachments/assets/56729076-3132-410d-9d6b-914942323b5f" />

Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
<img width="631" height="217" alt="Screenshot 2026-12-02 151950" src="https://github.com/user-attachments/assets/14a0837c-77b6-417b-961b-498bfa74879e" />

Remove the file hello1.txt

## COMMAND AND OUTPUT
<img width="631" height="217" alt="Screenshot 2026-12-02 151950" src="https://github.com/user-attachments/assets/ed596854-99b3-46ff-963d-605df0bab90f" />

List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT

<img width="511" height="112" alt="Screenshot 2026-12-02 152019" src="https://github.com/user-attachments/assets/9da45a79-338e-47d3-99ae-e43a5655794c" />

List out all the associated file extensions 

## COMMAND AND OUTPUT

<img width="607" height="212" alt="Screenshot 2026-12-02 152029" src="https://github.com/user-attachments/assets/d88b9021-260b-4d4c-8a51-37d17aaaac6d" />


Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".

~~~
@echo off
set name=John
echo Hello, %name%!
pause
~~~



## OUTPUT

<img width="490" height="70" alt="Screenshot 2026-12-02 152101" src="https://github.com/user-attachments/assets/06af6041-2bf0-4ee5-87f1-c86d2cba5aeb" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.
~~~
@echo off
:main
set /p number=Enter a number:
set /a remainder=%number% %% 2

if %remainder%==1 (
    echo %number% is an odd number.
) else (
    echo %number% is not an odd number.
)

:choice
set /p continue=Do you want to check another number? (Y/N):
if /i "%continue%"=="Y" goto main
if /i "%continue%"=="N" goto end
echo Invalid choice, please enter Y or N.
goto choice

:end
echo Thank you for using the odd number checker!
pause
~~~


## OUTPUT


<img width="622" height="217" alt="Screenshot 2026-12-02 152220" src="https://github.com/user-attachments/assets/89b1f188-43a1-4269-8252-8639e78e2ded" />



Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.
~~~
@echo off
for %%i in (1 2 3 4 5) do (
    echo Number: %%i
)
pause
~~~



## OUTPUT


<img width="563" height="112" alt="Screenshot 2026-12-02 152232" src="https://github.com/user-attachments/assets/48d67ac2-0a7d-41ba-80bf-a5c8c29f18c9" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):
~~~
@echo off
if exist sample.txt (
    echo sample.txt exists.
) else (
    echo sample.txt does not exist.
)
pause
~~~

## OUTPUT

<img width="636" height="135" alt="Screenshot 2026-12-02 152300" src="https://github.com/user-attachments/assets/4d06b910-66f3-4862-8eba-93026bd783f4" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.
~~~
@echo off
:menu
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit

set /p choice=Choose an option:

if "%choice%"=="1" goto hello
if "%choice%"=="2" goto createfile
if "%choice%"=="3" goto end
goto menu

:hello
echo Hello, World!
goto menu

:createfile
echo Creating a file...
echo This is a new file > newfile.txt
goto menu

:end
echo Goodbye!
pause
~~~

## OUTPUT

<img width="616" height="290" alt="Screenshot 2026-12-02 152311" src="https://github.com/user-attachments/assets/9f961851-8cfa-4060-8e60-e7c4d8a26038" />


# RESULT:
The commands/batch files are executed successfully.

