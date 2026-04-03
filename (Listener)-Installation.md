**Before connecting to a database instance, a user must go through the listener, if the listener is configured for that specific SID (System Identifier). The listener can also perform certain authentication checks, such as verifying the IP address and port number of the client. The listener always runs on the server side, not on the client side.**

***

**After starting the database, go to the Linux terminal and execute the command:**

<img width="741" height="38" alt="image" src="https://github.com/user-attachments/assets/815a9a57-49f7-4776-b532-6e1218ce6b34" />

<img width="775" height="439" alt="image" src="https://github.com/user-attachments/assets/38d5cf0c-0420-48cd-99f6-3df835486f3b" />

***


**After executing netmgr, a dialog box will open on the right-hand side of the screen. This dialog box allows you to configure listeners, service names, and other network settings.**

<img width="1366" height="637" alt="image" src="https://github.com/user-attachments/assets/663d8e21-76f2-4137-a094-8bbafc5a204d" />

***

**After the dialog box opens, click on “Local”. Inside, you will see the list of listeners. Here, you need to enter or select the listener’s name that you want to configure.**

<img width="849" height="609" alt="image" src="https://github.com/user-attachments/assets/8cd94f12-dc57-4504-8ab2-56f47b2d1a0e" />

***

**Here, I have entered the listener name as “LISTENER3”.**

<img width="1355" height="597" alt="image" src="https://github.com/user-attachments/assets/a4d2130f-9d39-4bca-a7e7-a1193440d034" />

***

**To add a network address in a listener, we define the protocol, host (IP address), and port number inside the ADDRESS section of the listener configuration file (listener.ora).**

<img width="1361" height="595" alt="image" src="https://github.com/user-attachments/assets/95ef65d7-0f71-4219-b885-2df39747b4fd" />

***

**I also need to specify the host as the server’s IP address and set the default port to 1522.**

<img width="1363" height="592" alt="image" src="https://github.com/user-attachments/assets/3f2477f7-41de-445d-a856-aeaefbea7432" />

***

**I have created two listener named “LISTENER2” & LISTENER3. When creating multiple listeners, they can share the same IP address, but each listener must have a diferent port number.**

***

**After that, click on the Database Service option to view and manage the services associated with the database, which allows clients to connect to the database through the listener.**

<img width="1366" height="592" alt="image" src="https://github.com/user-attachments/assets/5faa5abb-7ec9-4007-bbb2-b4f73afbcb15" />

***

**While adding a database, we specify the Global Database Name and SID to uniquely identify the database and register it with the listener for client connections.**

<img width="1363" height="597" alt="image" src="https://github.com/user-attachments/assets/fa751fb7-f7a6-4cd0-b40b-6a7b211decf3" />

***

**Go to the File menu, save the network configuration to apply the changes, and then exit the configuration tool.**

<img width="1334" height="606" alt="image" src="https://github.com/user-attachments/assets/54aeb214-33be-458a-b8eb-3667b286409a" />

***

**When a listener is created in Oracle, a configuration file named listener.ora is automatically generated in the network admin directory to store the listener’s settings and network addresses.**

<img width="1366" height="143" alt="image" src="https://github.com/user-attachments/assets/39a890b9-c9bd-4bdb-a810-1f24bd8a4da0" />

***

**To open the listener.ora file in Oracle, navigate to the network admin directory and use a text editor command like:**

<img width="1283" height="98" alt="image" src="https://github.com/user-attachments/assets/7d524288-161f-40aa-809a-094e7cb8f444" />
<img width="1366" height="545" alt="image" src="https://github.com/user-attachments/assets/a9f58551-8f15-4bb5-8257-64f269c8403c" />

***

**After opening the listener.ora file using vi listener.ora to configure the listener, the listener can be started and managed using the lsnrctl command.**

<img width="719" height="182" alt="image" src="https://github.com/user-attachments/assets/028448e2-a285-4067-b8e0-485797b32f7b" />

<img width="763" height="450" alt="image" src="https://github.com/user-attachments/assets/70e24fde-9457-4035-afb7-c0edb4f93016" />

<img width="735" height="419" alt="image" src="https://github.com/user-attachments/assets/6e9f2b37-f2b3-4709-aa69-e73375276d7a" />

***
To stop the Oracle listener, use the command lsnrctl stop LISTENER, which terminates the listener process and prevents new client connections.

<img width="738" height="96" alt="image" src="https://github.com/user-attachments/assets/700a3e2d-492a-4336-803b-9e4f6d66029d" />

***

**We can manage and start the Oracle listener directly using the lsnrctl commands in the terminal without opening the listener prompt. make assignement sentence**

<img width="746" height="433" alt="image" src="https://github.com/user-attachments/assets/d07ced90-af7f-43cc-9c6d-e57909dc5382" />

