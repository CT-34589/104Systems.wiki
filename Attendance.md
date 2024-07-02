# Setup
Setting up the bot for attendance is pretty straight forward

## Creating the attendance roles
Just like how you would create roles in a server, you need to create roles for attendance

1. Go to the Server Settings > Roles
2. Click Create Role and name the role Game Attendance: 0 and repeat up to 10+
3. Now, you should see a page like this.

## Log Channel
In the server there needs to be 1 channel that has all attendance logs in it. Its recommended that all active members can type in the channel aswell.

## Set up command and activation
DANGER: This command is only for the Bot owner. Notify CPL Ollie when you are ready to set the attendance system up.

Once the setup command has been successfully run, your server will be able to use the attendance system.

TIP: All members will need an attendance role in their roles otherwise their attendance will not be adjusted by the bot.
***
# Attendance Logging
This is short and sweet. This is the command that will be used most often and is realy simple to use.

## Command
The command is .attendance. The are only 2 requirements for the command to work:

1. The first line must be .attendance and nothing else.
2. The members getting attendance must be @ mentioned in the message

![image](https://github.com/CT-34589/104Systems/assets/93412021/9226e9a8-d7f5-406b-ab23-0733d5b10049)
_Attendance Successfully Logged_

![image](https://github.com/CT-34589/104Systems/assets/93412021/da790df3-4d68-4761-94e9-79080a6a65cd)
_Unsuccessful Attendance log_

if you get an Unsuccessful log try it again and if it still doesnt work notify CPL Ollie CT-34589
***
# Resetting Attendance
Here is there command that is responsible for resetting attendance:
![image](https://github.com/CT-34589/104Systems/assets/93412021/fdba51a4-f512-4698-92d5-41be484136e8)

TIP: Limit the use of this command to staff in intergrations page in the discord server.
DANGER: Once the command has been sent it cant be stopped. Use carefully.

## Embeds
Here is what to expect when resetting attendance:
![image](https://github.com/CT-34589/104Systems/assets/93412021/6b684791-f3f1-4a97-87f3-2cc2e9bc5030)

This is the first event that will happen, the message above gets sent to the channel that was set to house the attendance system. Once this message gets sent the bot will then go through all the members in the server and reset and record their attendance numbers for that interval.

![image](https://github.com/CT-34589/104Systems/assets/93412021/51a92011-1c63-4bb5-8534-c3d5f885d350)
![image](https://github.com/CT-34589/104Systems/assets/93412021/756be0bf-2ce1-4463-a489-6f6ce62bfb7e)
