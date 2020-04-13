Welcome to the authserver-jwk wiki!

Various endpoints to test

authorization_code

http://localhost:8080/oauth/authorize?grant_type=authorization_code&response_type=code&client_id=client1&state=1234

http://localhost:8080/oauth/token?grant_type=authorization_code&code=F1mBme&state=1234

implicit

http://localhost:8080/oauth/authorize?response_type=token&grant_type=implicit&client_id=client1&state=1234

password

http://localhost:8080/oauth/token?grant_type=password&username=adam&password=password

client_credentails

http://localhost:8080/oauth/token?grant_type=client_credentials