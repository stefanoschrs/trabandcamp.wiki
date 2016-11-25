Welcome to the **Dark Side**

If you want to build the binary yourself you can run  
```
export GOOS=<Operating System>
export GOARCH=<Architecture>
go build -o build/trabandcamp-${GOOS}-${GOARCH} trabandcamp.go
```
*for targeting ARM architecture you have to also add a GOARM variable*