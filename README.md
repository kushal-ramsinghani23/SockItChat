<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0B141A,100:005C4B&height=190&section=header&text=SockItChat&fontSize=56&fontColor=E9EDEF&fontAlignY=36&desc=raw%20TCP%20sockets%20%C2%B7%20real-time%20%C2%B7%20zero%20frameworks&descAlignY=58&descSize=16" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=15&duration=2600&pause=1100&color=25D366&center=true&vCenter=true&width=560&lines=ServerSocket.accept()+%E2%86%92+someone+new+is+here;One+socket.+Text%2C+files+and+images.;A+thread+pool+behind+every+hello" alt="typing" />

<br/>

<img src="https://img.shields.io/badge/Java-21-0B141A?style=flat-square&logo=openjdk&logoColor=white&labelColor=005C4B"/>
<img src="https://img.shields.io/badge/Build-Maven-0B141A?style=flat-square&logo=apachemaven&logoColor=white&labelColor=005C4B"/>
<img src="https://img.shields.io/badge/GUI-Swing_%2B_FlatLaf_3.4.1-0B141A?style=flat-square&labelColor=005C4B"/>
<img src="https://img.shields.io/badge/Transport-TCP_%3A5000-0B141A?style=flat-square&labelColor=005C4B"/>
<img src="https://img.shields.io/badge/Networking_frameworks-0-0B141A?style=flat-square&labelColor=005C4B"/>

</div>

<br/>

## 💬 First message

<p align="right" ><kbd>hey, what is SockItChat? ✓✓</kbd></p>

<p align="left">🟢 <b>SockItChat</b><br/>
A multi-client, real-time chat app in plain Java. No Spring, no Netty, no WebSockets: just <code>java.net</code> sockets, a thread pool, and a binary protocol designed from scratch.</p>

<p align="right"><kbd>can it send files? ✓✓</kbd></p>

<p align="left">🟢 <b>SockItChat</b><br/>
Text, files and images all travel over the <b>same connection</b>. Every message is tagged with its type, and files carry their size up front, so the other side knows exactly how many bytes to read.</p>

<p align="right"><kbd>and it looks like…? ✓✓</kbd></p>

<p align="left">🟢 <b>SockItChat</b><br/>
A WhatsApp-style dark desktop app: your messages in green on the right, everyone else's in grey on the left, and system notices in the middle.</p>

<br/>

## ✨ What's inside

<table>
<tr>
<td width="50%" valign="top">

**⚡ Real-time group chat**<br/>
Everyone connected lands in the **Global Chatroom**. Every message is broadcast instantly to all other users.

**📎 File and image sharing**<br/>
Hit **`+`**, pick any file, and it streams over the same socket. Received files save themselves to `~/Downloads/SockItChat/`.

**👤 Profiles**<br/>
Click your profile in the sidebar to set a status and a profile picture (JPG, PNG or BMP), drawn as a circle. Default status: *"Hey there! I'm using SockItChat"*.

</td>
<td width="50%" valign="top">

**🧵 Built for many users at once**<br/>
A fixed thread pool, one reader thread per connection, and a thread-safe online list.

**📦 Custom binary protocol**<br/>
`DataInputStream` / `DataOutputStream` frames with type tags and length prefixes. No text-line parsing.

**🛑 Clean exits**<br/>
Drop-outs are detected, the room is told who left, and a JVM shutdown hook drains the pool before the server stops.

</td>
</tr>
</table>

<br/>

## 🏗️ Architecture

<p align="center">
  <img src="architechture.png" width="560" alt="Architecture: clients connect over TCP to ServerSocket.accept(), which hands each connection to a 100-thread ExecutorService; every ClientHandler shares a CopyOnWriteArrayList of everyone online" />
</p>

Each new connection is accepted, wrapped in a `ClientHandler` (a `Runnable`) and handed to the pool, so the accept loop is free for the next person straight away. A broadcast is just a loop over the online list.

<br/>

## 📨 Life of a message

<p align="center">
  <img src="message-flow.png" width="100%" alt="Life of a message: after the handshake, the sender draws its own bubble and sends TEXT; the server handler broadcasts to every other client; the receiver's reader thread shows a grey bubble" />
</p>

<br/>

## 📦 The wire protocol

TCP is one long stream of bytes with no message boundaries, so every frame says **what it is** before **what it carries**:

| Frame | Direction | Bytes on the wire, in order |
|----|----|----|
| 🤝**Handshake** | client → server, once | `UTF username` · `UTF status` · `boolean hasImage` · [`long size` · `image bytes`] |
| 💬 **TEXT** | both ways | `UTF "TEXT"` · `UTF message` |
| 📎 **FILE** | both ways | `UTF "FILE"` · `UTF filename` · `long size` · `raw bytes` |
| 🔔 **SYSTEM** | server → client | `UTF "SYSTEM"` · `UTF notice` |

```java
// ChatClient.sendFile(): a type tag, the name, a length prefix, then the bytes
out.writeUTF("FILE");
out.writeUTF(selectedFile.getName());
out.writeLong(fileBytes.length);
out.write(fileBytes);
out.flush();
```

The receiver reads in exactly the same order: `readUTF()` for the type, then the fields, then `readNBytes(size)` for the payload.

<br/>

## 🧵 Under the hood

| Piece | Lives in | Why it's there |
|---|---|---|
| `ExecutorService` fixed pool (100) | `Server` | Reuses threads and caps how many exist |
| A reader thread per client | `ClientHandler` | `readUTF()` blocks, so every connection gets its own listener |
| `CopyOnWriteArrayList` | `Server.clients` | Broadcasts loop over a snapshot while others join or leave: no `ConcurrentModificationException`, no locks |
| `ThreadLocal<String> currentUser` | `UserContext` | A per-thread username, set in both threads and cleared with `remove()` in `finally`, because pool threads are reused |
| `SwingUtilities.invokeLater` | `ChatClient` | Only the Event Dispatch Thread touches the UI |
| Background connect + daemon reader | `ChatClient` | The window never freezes on network calls |
| Shutdown hook | `Server` | `pool.shutdown()` + `awaitTermination(30s)` on Ctrl+C |

<br/>

## 🎨 The look

<p>
<img src="https://img.shields.io/badge/your_bubble-%23005C4B-005C4B?style=for-the-badge"/>
<img src="https://img.shields.io/badge/their_bubble-%231E2428-1E2428?style=for-the-badge"/>
<img src="https://img.shields.io/badge/system_notice-%232D3238-2D3238?style=for-the-badge"/>
<img src="https://img.shields.io/badge/disconnected-%23FF4A4A-FF4A4A?style=for-the-badge"/>
</p>

FlatLaf's `FlatDarkLaf` sets the theme. A `CardLayout` flips between the **login** and **chat** screens. Messages are HTML rendered in a `JTextPane`, with your messages on the right, others on the left under their name, and notices centred. The chat scrolls itself to the newest message.

<br/>

## 🗂️ Project structure

```text
SockItChat/
├── assets/                         # README diagrams
├── pom.xml                         # Java 21 · FlatLaf 3.4.1
└── src/main/java/com/kushal/sockitchat/
    ├── server/
    │   ├── Server.java             # accept loop · thread pool · shutdown hook
    │   └── ClientHandler.java      # handshake · reader thread · broadcasts
    ├── client/
    │   ├── ChatClient.java         # Swing GUI + protocol client
    │   └── Client.java             # early console client (text-line version)
    ├── common/
    │   └── UserContext.java        # ThreadLocal for the current user
    └── SockItChat.java             # project entry stub
```

<br/>

## 🚀 Run it

**You'll need:** JDK 21 and Maven.

```bash
git clone https://github.com/kushal-ramsinghani23/SockItChat.git
cd SockItChat
mvn compile

# terminal 1: start the server (listens on port 5000)
mvn exec:java -Dexec.mainClass=com.kushal.sockitchat.server.Server

# terminal 2, 3, …: open as many clients as you like
mvn exec:java -Dexec.mainClass=com.kushal.sockitchat.client.ChatClient
```

Enter a **username**, leave **Server IP** as `localhost` (or type the server machine's IP on your network), and hit **Connect to Chatroom**.

> 💡 The `pom.xml` default main class is the `SockItChat` stub, so pass `-Dexec.mainClass` as shown. You can also run `Server.main` and then `ChatClient.main` straight from your IDE.

<br/>

## 📝 Good to know

- 🗨️ There's one room, **Global Chatroom**. Your own messages are drawn locally and aren't echoed back by the server.
- 📥 Received files save to `~/Downloads/SockItChat/` automatically.
- 👥 Up to **100** people can be online at once (the pool size). Anyone beyond that waits in the queue until a seat frees up.
- 📏 Text frames use `writeUTF`, so a single message can be up to 64 KB.

<br/>

<div align="center">

<sub>Built byte by byte by <a href="https://github.com/kushal-ramsinghani23">Kushal Ramsinghani</a> · <code>socket.close();</code> 👋</sub>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:005C4B,100:0B141A&height=110&section=footer" />

</div>
