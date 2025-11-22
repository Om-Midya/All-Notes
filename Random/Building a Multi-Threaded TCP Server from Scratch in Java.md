
If you have ever wondered how web servers like Apache or Nginx handle thousands of connections simultaneously, the best way to understand is to build one yourself.

In this guide, we will strip away frameworks (like Spring Boot) and HTTP libraries. We will use standard Java `ServerSocket` to build a server that listens on a port, accepts connections, and handles concurrency manually.

We will start with a server that can handle only one person at a time, break it, and then evolve it into a scalable, robust system.

## What is a TCP Server?

At its core, a TCP server is a process running on a machine that reserves a specific **Port**. It waits for other computers (clients) to "call" that port. Once a connection is established, the server and client exchange bytes.

- **TCP:** The reliable transport layer. It ensures data arrives in order.
- **Socket:** The endpoint of the connection. Think of it as the "phone" you hold to your ear to talk to a specific client.
    

---

## Step 1: The Bare Minimum (The Listener)

First, we need to reserve a port and wait for a connection. In Java, we use `ServerSocket` for this.

The `accept()` method is the most critical part here. It is a **blocking call**. The code will pause execution at that line and wait indefinitely until a client tries to connect.


```Java
import java.net.ServerSocket;
import java.net.Socket;
import java.io.IOException;

public class SimpleTcpServer {
    public static void main(String[] args) throws IOException {
        // 1. Reserve port 1729
        ServerSocket serverSocket = new ServerSocket(1729);
        System.out.println("Server is listening on port 1729...");

        // 2. Wait for a client to connect (BLOCKING CALL)
        Socket clientSocket = serverSocket.accept();
        
        System.out.println("Client connected: " + clientSocket.getInetAddress());
        
        // 3. Clean up
        clientSocket.close();
        serverSocket.close();
    }
}
```

If you run this and visit `http://localhost:1729` in your browser (or use `curl`), the server prints "Client connected" and immediately quits.

---

## Step 2: Reading and Writing (The Protocol)

A server that hangs up immediately isn't very useful. We need to read what the client sent and reply.

Since we are building this from scratch, we deal with **Raw Bytes**.

1. **Read:** We read bytes from the `InputStream` into a buffer.
    
2. **Write:** We write bytes to the `OutputStream`.
    

Because browsers expect **HTTP**, we must manually format our response to look like a valid HTTP message: `HTTP/1.1 200 OK\r\n\r\nBody`.

```Java
// Inside main() after accept()
InputStream in = clientSocket.getInputStream();
byte[] buffer = new byte[1024];
int len = in.read(buffer); // Read request

String request = new String(buffer, 0, len);
System.out.println("Client Sent:\n" + request);

// Send HTTP Response
OutputStream out = clientSocket.getOutputStream();
String response = "HTTP/1.1 200 OK\r\n\r\nHello from Java TCP Server!";
out.write(response.getBytes());

clientSocket.close(); // Hang up the phone
```

---

## Step 3: The Sequential Server (The "While" Loop)

Currently, our program terminates after handling one client. Real servers run forever. To achieve this, we wrap our acceptance logic in a `while(true)` loop.

However, this introduces a bottleneck. To demonstrate this, let's simulate a heavy task by adding a **5-second sleep** inside the loop.

```Java
while (true) {
    Socket clientSocket = serverSocket.accept();
    
    // Simulate heavy work (e.g., database access)
    Thread.sleep(5000); 
    
    // ... read and write logic ...
    
    clientSocket.close();
}
```

The Problem:

If Client A connects, the server sleeps for 5 seconds. If Client B tries to connect during that time, Client B has to wait. This is a Sequential Server. It processes requests one by one.

---

## Step 4: Concurrency (Thread-per-Request)

To fix the blocking issue, we treat the main thread like a **Receptionist**.

1. Receptionist answers phone (`accept`).
2. Receptionist hires a temporary worker (`new Thread`) to handle the call.
3. Receptionist immediately goes back to answering the phone.

We move the processing logic into a separate method called `doStuff` and run it in a thread.


```Java
while (true) {
    Socket clientSocket = serverSocket.accept();
    
    // Create a new thread for every single request
    new Thread(() -> {
        try {
            doStuff(clientSocket);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }).start();
}
```

**Crucial Note:** Never call `.join()` here, or you will force the main thread to wait, undoing all your work!

---
## Step 5: Scaling (The Thread Pool)

The "Thread-per-Request" model has a fatal flaw. If 100,000 users connect simultaneously, we will spawn 100,000 threads. This will crash the server (Out of Memory) or grind the CPU to a halt.

The solution is a **Thread Pool**. Instead of hiring a new worker every time, we have a fixed team (e.g., 10 threads). They take tasks from a queue.

We use Java's `ExecutorService` to manage this.

```Java
// Create a pool of 10 workers
ExecutorService executor = Executors.newFixedThreadPool(10);

while (true) {
    Socket clientSocket = serverSocket.accept();
    
    // Submit the task to the pool. If all 10 are busy, it waits in a queue.
    executor.execute(() -> {
        try {
            doStuff(clientSocket);
        } catch (Exception e) {
            e.printStackTrace();
        }
    });
}
```

---
## Step 6: Defensive Coding (Timeouts & Cleanup)

We are almost production-ready, but we have two loose ends:

1. **Zombie Connections:** If a client connects using `netcat` but never types anything, our thread will wait forever at `in.read()`. This is a Denial of Service (DoS) vulnerability.
2. **Resource Leaks:** If an error occurs, we must ensure `clientSocket.close()` is called.

**The Fixes:**

- **`setSoTimeout(5000)`:** Tells the socket to throw an exception if no data arrives within 5 seconds.
- **Try-with-Resources:** Java's `try(Socket s = ...)` syntax ensures the socket closes automatically, even if the code crashes.

---
## The Final Code

Here is the complete, robust TCP server implementation combining everything we learned.


```java
package BasicTcpServer;

import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class SimpleTcpServer {
    
    public static void main(String[] args) throws IOException {
        // 1. Create a server socket on port 1729
        ServerSocket serverSocket = new ServerSocket(1729);
        
        // 2. Create a fixed thread pool to handle specific number of clients
        ExecutorService executor = Executors.newFixedThreadPool(10);
        
        System.out.println("Server started on: " + serverSocket.getLocalSocketAddress());

        while (true) {
            // 3. Main thread waits here for a connection
            Socket clientSocket = serverSocket.accept();

            // 4. Hand off the heavy lifting to a worker thread
            executor.execute(() -> {
                try {
                    handleClient(clientSocket);
                } catch (Exception e) {
                    e.printStackTrace();
                }
            });
        }
    }

    private static void handleClient(Socket socket) throws IOException, InterruptedException {
        // 5. Try-with-resources ensures the socket is ALWAYS closed
        try (Socket clientSocket = socket) {
            
            // 6. Safety: Don't wait forever for a client to speak
            clientSocket.setSoTimeout(5000);

            InputStream in = clientSocket.getInputStream();
            OutputStream out = clientSocket.getOutputStream();

            byte[] buffer = new byte[1024];
            
            // This blocks until data arrives (or timeout occurs)
            int len = in.read(buffer); 

            if (len > 0) {
                String request = new String(buffer, 0, len);
                System.out.println("Processing Request...");
                
                // Simulate work
                Thread.sleep(2000); 

                String response = "HTTP/1.1 200 OK\r\n\r\nHello from the Multi-threaded Server!";
                out.write(response.getBytes());
            }
        } catch (Exception e) {
            System.err.println("Client Error: " + e.getMessage());
            // Socket closes automatically here
        }
    }
}
```

### How to Test It

To really see the difference between a raw TCP connection and a browser request, use **Netcat** (`nc`).

1. Run the Java server.
2. Open your terminal and type: `nc localhost 1729`.
3. Type `Hello!` and hit Enter.

You will see your server process the raw text and reply with the HTTP headers we hardcoded. You have now peered under the hood of how the web works!