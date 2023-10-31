docker build -t chepe/billionaire .

docker run -p 5000:80 chepe/billionaire

http://localhost:5000/weatherforecast

Push docker hub
docker login -u chepevo
dckr_pat_rBv6C8LVxk0eN1LV0GYfpFSgZNs


Push docker to docker hub
docker tag chepe/billionaire:latest chepevo/billionaire:latest
docker push chepevo/billionaire:latest


Jenkin
c2e7700f058d4b1db7f50f43a30e8ce5
/var/jenkins_home/secrets/initialAdminPassword

Username Jenkin: chepevo
