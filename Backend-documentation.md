
## To run the backend, there are 2 ways:
<b>1) Without docker:</b> <br/>
```
1. change directory to Backend 
2. go build 
3. ./Backend 
```

</br>

<b>1) With docker:</b> <br/>
```
1) Populate the secrets.env file as suggested
2) Build the docker file using command
       docker build -t <image_name> .
3) Run the docker image using command
       docker run -d -it -p 8080:8080 <image_name>
```

</br>

