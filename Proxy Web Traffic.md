Testing Laptop:

```
iproxy 2222 22 

ssh p 2222 root@localhost -R 9090:127.0.0.1:8080

Configure a burp proxy on 8080 
```

On the iDevice:

```
Settings > WiFi > HTTP Proxy > Manual

Server: 127.0.0.1

Port: 9090

Authentication: Off
```

Install Burp CA:

- http://burp in safari browser
- CA Certificate >  Install > Install 
- General > About > Certificate > Enable full trust for root certificates

