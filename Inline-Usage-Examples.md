```
package main
import (
    "fmt"
    "bufio"
    "github.com/ihciah/rabbit-tcp/client"
    "github.com/ihciah/rabbit-tcp/logger"
    "github.com/ihciah/rabbit-tcp/server"
    "github.com/ihciah/rabbit-tcp/tunnel"
)

func runAsClient() {
    cipher, _ := tunnel.NewAEADCipher("CHACHA20-IETF-POLY1305", nil, "password")
    tunnelN := 6
    addr := "your.server:port"
    c := client.NewClient(tunnelN, addr, cipher)
    
    conn := c.Dial("golang.org:80")
    fmt.Fprintf(conn, "GET / HTTP/1.0\r\n\r\n")
    status, err := bufio.NewReader(conn).ReadString('\n')
    fmt.Println(status, err)
}

func runAsServer() {
    cipher, _ := tunnel.NewAEADCipher("CHACHA20-IETF-POLY1305", nil, "password")
    addr := ":port"
    s := server.NewServer(cipher)
    s.Serve(addr)
}
```