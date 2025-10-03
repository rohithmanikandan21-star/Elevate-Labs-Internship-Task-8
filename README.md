# Elevate-Labs-Internship-Task-8
Task 8
1.To install proton vpn, We nedd to to get the packages to install the application. Follow the below steps to install proton vpn.
             1.wget https://repo.protonvpn.com/debian/dists/stable/main/binary-all/protonvpn-stable-release_1.0.8_all.deb
             2.sudo dpkg -i ./protonvpn-stable-release_1.0.8_all.deb && sudo apt update
             3.sudo apt install proton-vpn-gnome-desktop
2.Now open proton VPN and signin/signup. After logging in connect to any free server(eg; USA,Canada,UK,etc)
3.To verify that your IP adddress is changed, Go to "whatsmyipaddress.com" in browser and check that the IP is changed
4.Now browse any website or search something and now open wireshark in the background while the page is opened.
5.Now in wireshark you can see the traffic is encrypted. It shows "wireguard" in the protocol section and destination ip is changed
6.The speed of the browser will slow for everyone because you are using the server of another country to search content. and it also depends upon the country too
7.Now diconnect the VPN and search any website to see the differnce in speed of loading a page
8.VPN encryption and Privacy features:
           1.VPNs encrypt data between your device and the VPN server, creating a secure “tunnel” through which your traffic passes
           2.Perfect Forward Secrecy (PFS): ensures that encryption keys are regularly re-negotiated so that if one session’s key is compromised, past or future sessions cannot be decrypted easily
           3.A VPN provider could see your traffic (after decryption) and logs if they choose to — so you are trusting the provider’s policy
           4.Common encryption algorithms: AES-256 is a widely used strong symmetric encryption standard
9.VPN benefits:
           1.Privacy / IP masking
           2.Encryption / protection on insecure networks
           3.Bypassing geo-restrictions / censorship
           4.Access to blocked content
10.VPN limitations:
           1.Trust in VPN provider
           2.Speed / latency overhead
           3.Free VPN restrictions / drawbacks
           4.Legal / policy constraints
11. Attached required screenshot in the repository          
          
