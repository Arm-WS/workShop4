# Workshop 4.1 - Fiber RESTful API

This minimal project starts a Fiber HTTP server that responds to `GET /` with JSON `{ "message": "hello world" }` on port `3000`.

Setup and run:

```bash
# change to project directory
cd "/Users/witthawat.s/Library/CloudStorage/OneDrive-KASIKORNBANKGROUP/KBTG_Learning/Generative_AI_5/Generative_AI_5_WorkShop/workShop4"

# initialize go module (only needed once)
go mod init workshop4

# get Fiber
go get github.com/gofiber/fiber/v2@latest

# run the server
go run main.go

# verify (in another terminal)
curl -s http://localhost:3000/
```

Expected response:

```
{"message":"hello world"}
```

Docs: https://docs.gofiber.io/
