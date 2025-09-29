# Network Enumeration Task: Full TCP Port Scan

Is task mein, maine ek target IP address (`192.168.209.179`) par pura TCP port scan kiya. Yeh step kisi bhi security assessment ya pentesting ke liye bahut zaroori hai, taaki pata chal sake ki network par kya kya services expose ho rahi hain.

## I. Istemal Kiya Gaya Command

Maine Nmap (Network Mapper) tool ka istemaal kiya, jo ki Kali Linux par bahut common hai.

```bash
nmap -Pn 192.168.209.179 -p 1-65535
