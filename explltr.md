# This produces a container image named:
dotnet publish --os linux --arch x64 /t:PublishContainer


How to run the container
docker run -p 5000:8080 planetarium-api:latest

