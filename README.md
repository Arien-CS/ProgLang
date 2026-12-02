Project:
    Programing Languages
    TCP Chat Server (Track 1)
    Arien Stalford, Jakob Thompson

Project Description:
    Our project contains code for two TCP chat clients and one chat server. This project serves to teach us the 
        basics of the Rust language and TCP connections via Rust libraries. 

Required Software:
    This software requires you to have either both codes for the clients and code for the server if you wish to 
        use one device, or if you use three devices, you need two devices with either copies of the client software and one device that has the server code.

Dependencies:
    None

Setup instructions:
    Server:
        - Download server code onto device. (code found on GitHub in ProgLang/semiserver copy)
        - retrieve server address(127.0.0.1 if on single device)
    Clients (if two device):
        - Download both client codes onto devices (code found on GitHub in ProgLang/semiserver and ProgLang/    
            semiserver copy 2)
        -change _server on line 15 to 127.0.0.1:6767 on both versions of code.
        -Comment out lines 77, 78, and 79, uncomment line 80 (if needed) on both versions of code.
            Clients (if using three+ devices):
        - Download a version of client code on all devices(code found on GitHub in ProgLang/semiserver or ProgLang/
            semiserver copy 2)
        - change _server on line 15 to IP of server device (leave the port numbers)
        - comment out line 80 and uncomment lines 77, 78, and 79 (if needed) on all devices

Running application:
    -One device:
        -Open all folders containing .src for each version of code.
        - On server (semiserver copy) do "cargo run" and wait for server to boot up.
        - Go to first client terminal and do "cargo run"
        - Go to second client terminal and do "cargo run"
        - On second client you should see table of IPs, enter 0 to connect to first client
        - On first client, enter 1 to connect to second client.
        - Take turns sending messages to each other
        - When done sending messages, enter "Exit" with a capital E on both clients to end chat.
        - Go to sever and do ^c to stop server code.

GitHub Repository link
    https://github.com/Arien-CS/ProgLang.git

Sample inputs
    - Out side of what was written above, can be anything from letters to paragraphs, there is no
        specific inputs  given.
