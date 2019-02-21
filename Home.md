# Purpose : 
Create an Angular base front-end portal which shows sales and usage statistics send my some micro service 

# Deployment Steps : 

Please follow below deployment step to setup this application : 
 
**Install node (Assuming CentOS/Amazon Linux) : **

`yum install -y gcc-c++ make`

`curl -sL https://rpm.nodesource.com/setup_8.x | bash -`

`yum install -y nodejs`

`#use master branch (Verify with : git branch and check active branch should be master)`

Install Git and get repository : 

`#Get Repository`

`npm install git`

`git clone https://github.com/kmsh13/game-zone.git `

``

`cd game-zone`

**Setup Python script **

`cd myapi #from git root directory i.e game-zone`

`pip install requirements.txt`

`nohup python myapp.py &`

**Setup Angular Application **

`cd dashboard #from git root directory i.e game-zone`

`npm install -g @angular/cli`

`npm install`

Edit src/environment/environment.js update API_URL (Eg. if your public IP is  3.8.15.23 then you can use http://3.8.15.23:4201 or in local you can use http://localhost:4201 )

` ng serve --host 0.0.0.0  --port 4200`

**Access website from : **

Access website from your public ip:4200 (Eg. if your public IP is  3.8.15.23 then you can access from  http://3.8.15.23:4200 or in local you can use http://localhost:4200 )

# Running test

Run test using following command : 

`$ ng test`

You will find output as follows : 

![Test command](https://raw.githubusercontent.com/kmsh13/game-zone/master/wikiimage/test_command.jpg)

![Test browser](https://raw.githubusercontent.com/kmsh13/game-zone/master/wikiimage/test_browser.jpg)

# Running Application

![Running app](https://raw.githubusercontent.com/kmsh13/game-zone/master/wikiimage/run_application%20(1).jpg)

![](https://github.com/kmsh13/game-zone/blob/master/wikiimage/app_home.png?raw=true)

![](https://github.com/kmsh13/game-zone/blob/master/wikiimage/app_report.png?raw=true)
