PART 1
@#########################@
#~  docker run -d --name alpine_sleeper alpine sleep 1000
05532a7fe32d164ba7a560f5d0853fe847ead640324b746fe4200368f1941da8
#~  docker stop alpine_sleeper
#~  docker container rm alpine_sleeper
#~  docker rmi alpine_sleeper

****************************************************************************
PART 2
&#########################&
1st TERMINAL::
#docker pull ubuntu
#docker run -it --name ubuntu_server ubuntu sh -c 'while true; do echo "Input website:"; read website; echo "Searching.."; sleep 1; curl http://$website; done'
#Input website:
helsinki.fi
<html>
<head><title>301 Moved Permanently</title></head>
<body>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>nginx/1.24.0</center>
</body>
</html>
**the same time 2nd TERMINAL::
docker exec -it ubuntu_server bash
apt update
apt install -y curl

