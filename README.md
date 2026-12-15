# Testing my home IoT Wi-Fi

I use the IoT Wi-Fi on my Verizon router for cameras, a TV, and speakers. I wanted to see if a device on that Wi-Fi could reach a device on my main network, so I tested with my Windows desktop and a spare laptop.

I started by pinging the desktop from the laptop. All four requests timed out on IoT Wi-Fi. The same thing happened on the main Wi-Fi, so I flipped the test and pinged the laptop from the desktop. That worked with both devices on the main Wi-Fi. I kept the laptop as the target for the rest of the tests.

| Desktop (sent ping) | Laptop (received ping) | Replies |
| --- | --- | --- |
| Main Wi-Fi | Main Wi-Fi | 4/4 |
| Main Wi-Fi | IoT Wi-Fi | 4/4 |
| IoT Wi-Fi | Main Wi-Fi | 4/4 in each of two runs |

The laptop kept the same IP address, subnet mask, and default gateway when I switched Wi-Fi networks. For the last test, the desktop was connected only to IoT Wi-Fi, and it still got replies from the laptop on the main Wi-Fi.

In this setup, the separate Wi-Fi names let me group devices, but ping still worked across them in both directions. I only tested ping. I'd have to test a specific service separately to see whether it was reachable.


## Repeating the test

I used `ipconfig` to check the laptop’s IPv4 settings and `netsh wlan show interfaces` to confirm the connected Wi-Fi name. From the desktop I used `ping -n 4 <laptop-ip>` for each run. I kept the same laptop as the target, checked its IP after switching Wi-Fi, and used Wi-Fi only on both machines. The first laptop-to-desktop timeouts stayed inconclusive because that direction also failed with both devices on Main.

The replies show that ICMP echo traffic crossed between these two clients under the settings I tested. The matching IP settings were useful context. The replies were the evidence that traffic passed.

For a follow-up, I’d repeat the same matrix against a known TCP service on one of my own test devices. I’d first verify that the service responds on Main, then switch the client to IoT and test the same port. That would tell me whether the result extends to that service.
