# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program:
```
server.py

import socket

s = socket.socket()
s.bind(("localhost",8080))
s.listen(1)

print("Server running...")

while True:
    c,addr = s.accept()
    
    request = c.recv(1024).decode()
    print("Request received")

    if "GET" in request:
        f = open("index.html","r")
        data = f.read()
        f.close()

        response = "HTTP/1.1 200 OK\n\n" + data
        c.send(response.encode())

    elif "POST" in request:
        data = request.split("\n\n")[1]

        f = open("upload.txt","w")
        f.write(data)
        f.close()

        c.send("HTTP/1.1 200 OK\n\nFile Uploaded".encode())

    c.close()

client.py
import socket

s = socket.socket()
s.connect(("localhost",8080))

ch = input("1.Download 2.Upload : ")

# Download webpage
if ch == "1":
    req = "GET / HTTP/1.1\nHost: localhost\n\n"
    s.send(req.encode())

    data = s.recv(4096)
    print(data.decode())

# Upload file
else:
    msg = input("Enter data to upload: ")

    req = "POST / HTTP/1.1\nHost: localhost\n\n" + msg
    s.send(req.encode())

    data = s.recv(1024)
    print(data.decode())

s.close()

index.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Welcome Page</title>
</head>
<body>
    <h1>Welcome to the Python HTTP Server!</h1>
    <p>This is the default page served by the server.</p>

</body>
</html>
developed by: A.HARIPRASAD
reg no: 212225240048
```

## OUTPUT
server.py
<img width="417" height="187" alt="image" src="https://github.com/user-attachments/assets/89f09392-e543-45ba-ae31-7c5fc18355bf" />

client.py
<img width="595" height="468" alt="image" src="https://github.com/user-attachments/assets/f44f28db-6bcf-4559-9589-eaaeb3b885e0" />

server.py
<img width="422" height="157" alt="image" src="https://github.com/user-attachments/assets/2e3b7d07-f5f4-4a44-8890-75da70bc8439" />

client.py
<img width="570" height="152" alt="image" src="https://github.com/user-attachments/assets/d5e60f88-8b26-4d02-b93b-ab2f0a14aef6" />
<img width="842" height="347" alt="image" src="https://github.com/user-attachments/assets/656297c0-d3d9-41b9-95cc-71e8b80a1597" />





## Result
Thus the socket for HTTP for web page upload and download created and Executed
