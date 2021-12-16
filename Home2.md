Welcome to the pcf_buildpack wiki!

> https://www.youtube.com/watch?v=jM2HwFbVtIg

> https://javagyanmantra.wixsite.com/website/single-post/2018/02/14/pivotal-cloud-foundry

```
$ cf login
Enter Email Id and password for successful authentication

$cf push
Run the push command by navigating to the Project folder.

```

Spring Boot

Cloud Foundry manifest.yml

```yml
applications:
 - name: myApp
path: target/myApp.jar
memory:950M
instances:1


```