# In VM1:

## 1. Start the database.

<img width="987" height="275" alt="image" src="https://github.com/user-attachments/assets/cd7781c6-92aa-4bab-925d-24811b77fcb1" />

## 2. Start the listener.

<img width="1202" height="603" alt="image" src="https://github.com/user-attachments/assets/d8f4293e-7f4f-4d6e-b261-fa7eb0ffa167" />


# In VM2:

## 1. Start the database.

<img width="603" height="282" alt="image" src="https://github.com/user-attachments/assets/8778bdd5-830a-443d-b678-d03d0699a959" />

## 2. Configure TNS and ping the tns.

<img width="773" height="655" alt="image" src="https://github.com/user-attachments/assets/8e7d8b91-ec5b-40d6-95ee-85fbaa348266" />

<img width="1908" height="342" alt="image" src="https://github.com/user-attachments/assets/bd0e9e81-f1b2-4c79-ba74-7cabcbcab167" />

## 3. Create user and grant all the privilege to create dblink.

<img width="651" height="295" alt="image" src="https://github.com/user-attachments/assets/30147f33-3fcd-415e-8150-32b01207b42c" />

<img width="1172" height="88" alt="image" src="https://github.com/user-attachments/assets/788b20c2-8c3d-4582-ae0a-a5b576e2b35d" />

## 4. We must verify it before proceeding further.

## In my case, I am getting error.

<img width="671" height="323" alt="image" src="https://github.com/user-attachments/assets/be6a2839-2eff-4ee3-b649-3b7c8473cf4a" />

## To fix this I have created same user sha10 in VM1 and granted the privileges, then only we able to verify.

# In VM1:

<img width="540" height="195" alt="image" src="https://github.com/user-attachments/assets/6a1a2236-bcf6-47cc-9746-1db98e511fd0" />

# In VM2:

## To verify, 

<img width="508" height="146" alt="image" src="https://github.com/user-attachments/assets/3c525740-017c-4382-9f96-d7a038679b37" />

<img width="1158" height="460" alt="image" src="https://github.com/user-attachments/assets/ab982e71-259f-4c10-b63b-12ec35dabf6d" />

## 5. Create directory on VM2 with SYS user.

<img width="410" height="101" alt="image" src="https://github.com/user-attachments/assets/98626657-c0e8-4536-9c02-a35af9dc8a28" />

<img width="705" height="192" alt="image" src="https://github.com/user-attachments/assets/435a0ec5-9d6c-47ef-9194-f17dee32b9b4" />

## 6. Now, finally take the backup of emp table with dblink.

## When taking backup, it is giving error.

<img width="1512" height="386" alt="image" src="https://github.com/user-attachments/assets/bc553ee5-2fc6-44c1-a9e5-278ca2db151f" />

## To fix this, we must give quota to user sha10.

# In VM1:

<img width="547" height="151" alt="image" src="https://github.com/user-attachments/assets/5a50a80f-6330-4d54-9867-2f2d3dd453f0" />

# In VM2:

## Now the problem is fixed and we can try again for taking backup and this will work.

<img width="1706" height="516" alt="image" src="https://github.com/user-attachments/assets/f27c1f7a-f4e7-4f1a-9810-33c271bc9f8b" />

## .

## .

## .

## .

## .

# Lets try to take backup with dblink but taking FULL BACKUP.

# In VM2:

<img width="513" height="151" alt="image" src="https://github.com/user-attachments/assets/d62bb566-220a-4658-973c-83cf9fbb9f40" />

<img width="1580" height="782" alt="image" src="https://github.com/user-attachments/assets/1aaf6d9c-40d2-4bcc-9e8e-e669d24eb557" />

<img width="1396" height="786" alt="image" src="https://github.com/user-attachments/assets/0a12aeca-c142-4e14-b3a5-7f7170ecca5e" />

## To verify the backup files.

<img width="870" height="167" alt="image" src="https://github.com/user-attachments/assets/eebab04f-1d09-4954-9539-1d3fb71da28c" />

