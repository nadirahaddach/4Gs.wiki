Outline for deployment

* Deploy website everyday
* Everyone push your code before 8pm Friday. Bria can check that all the codes meets the requirement, and Jessie will deploy the page and test that everything works.
* Every Friday at 8PM, everyone stop pushing code so I can deploy at 8PM.
* Use cloud machine for deployment
* Then, we have to set up Git for deployment (Wiki) (done?)
* Get domain from either freenom.com or git (need to prove that I am a student).
* Run requirement.txt and resolve dependencies for Web app
* Gunicorn testing
* AWS console account creation
* Checking in with crossover team's deployment managers for confirmation to complete other steps.

Deployment manager tangibles for week 3
Update procedure: <link to deployment guid that contains procedure for someone to make an update to deployment>
* cd ~/4Gs
* source homesite/bin/activate
* sudo systemctl start homesite.service
* git pull
* pip install -r requirements.txt
* sudo systemctl restart homesite.service
Nginx config: 
server {
    listen 80;
    listen [::]:80;
    server_name 4g-coders.cf;

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/pi/4g-coders/homesite.sock;
    }
}

Service config: 
[Unit]
Description=Gunicorn instance to serve homesite web project
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/home/ubuntu/4Gs
Environment="PATH=/home/ubuntu/4Gs/homesite/bin"
ExecStart=/home/ubuntu/4Gs/homesite/bin/gunicorn --workers 3 --bind unix:homesite.sock -m 007 main:app

[Install]
WantedBy=multi-user.target


