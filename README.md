# Echo-Client-and-Server-using-TCP-Sockets
## AIM
To write a python program for creating Echo Client and Echo Server using TCP Sockets Links.

## ALGORITHM:
1.Import the necessary modules in python

2.Create a socket connection to using the socket module.

3.Send message to the client and receive the message from the client using the Socket module in server .

4.Send and receive the message using the send function in socket.

## PROGRAM
## SERVER
```
import socket

# Create TCP socket
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(('localhost', 8000))
server.listen(1)

print("Echo Server is running...")
print("Waiting for client connection...\n")

conn, addr = server.accept()
print("Connected to client:", addr)

while True:
    data = conn.recv(1024).decode()
    if not data:
        break

    print("Received from client:", data)
    conn.send(data.encode())  # Echo back

conn.close()
server.close()

```
## CLIENT
```
import socket

# Create TCP socket
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect(('localhost', 8000))

while True:
    msg = input("Enter message (or 'exit' to stop): ")

    if msg.lower() == "exit":
        break

    client.send(msg.encode())
    reply = client.recv(1024).decode()
    print("Echo from server:", reply)

client.close()

```
## OUPUT
## SERVER

<img width="1043" height="396" alt="image" src="https://github.com/user-attachments/assets/51c89d75-320c-43cd-9536-9aa05b563e78" />

## CLIENT

<img width="1215" height="439" alt="image" src="https://github.com/user-attachments/assets/e445efe3-4cfc-4467-ab1e-1523dd6a30c9" />

## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links was successfully created and executed.
