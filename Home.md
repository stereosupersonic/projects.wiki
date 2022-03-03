# Welcome to the projects wiki!

## ideas

### raspi as wlan accesspoint 

* running on archimedes 
* https://www.elektronik-kompendium.de/sites/raspberry-pi/2002161.htm

#### problem no internet connection on the host 

maybe try this one https://kalitut.com/set-up-raspberry-pi-as-wlan-bridge-wlan/
or this: https://github.com/RaspAP/raspap-webgui

* ct article: https://www.heise.de/ratgeber/Raspberry-Pi-als-WLAN-Accesspoint-oder-Bridge-nutzen-4602449.html

### homepage redesign 

* Portfolio
* integrate TIL
* blog?

### setup bitcoin full note ✅ 

* umbrel https://github.com/getumbrel/umbrel
* * docker compose https://github.com/getumbrel/umbrel/blob/master/docker-compose.yml

* raspiblitz https://github.com/rootzoll/raspiblitz 

### build docker images via github actions including raspi (Arm) images 

* e.g. https://github.com/getumbrel/docker-tor/blob/master/.github/workflows/on-push.yml

### setup a tor relay 

* https://blog.torproject.org/run-a-bridge-campaign/

* video https://www.youtube.com/watch?v=sk1afsot2n8

* https://community.torproject.org/relay/setup/bridge/docker/



### setup raspi via ansible ✅ 

* [traefik](https://github.com/myth/ansible-traefik-docker)
* https://github.com/stereosupersonic/ansible-pi

### internet speed monitoring on a Raspi 

* https://www.jeffgeerling.com/blog/2021/monitor-your-internet-raspberry-pi


### status monitor

* https://github.com/louislam/uptime-kuma
* https://www.youtube.com/watch?v=7-GgSoewyJg
* https://schroederdennis.de/monitoring/uptime-kuma-die-statusseite-fur-die-eigene-webseite-monitoring/

### k8s raspi cluster ✅ 

https://github.com/stereosupersonic/k3s-ansible/projects/1

* https://github.com/stereosupersonic/projects/wiki/kubernetes-raspi-cluster
#### k3s storage 

* nfs or something else https://rpi4cluster.com/k3s/k3s-storage-setting/

##### nfs 
* ct test nas server https://www.heise.de/select/ct/2021/1/2030915104959490405

* https://www.amazon.de/Qnap-TS-230-2-Bay-6TB-Bundle/dp/B08BS2CLGF/ref=sr_1_4?crid=2R4ANK929KDH&keywords=QNAP%2BTS-230&qid=1641207776&sprefix=qnap%2Bts-230%2Caps%2C110&sr=8-4&th=1

* https://www.amazon.de/Cloud-EX2-Ultra-Spielkonsolen-WDBVBZ0080JCH-EESN/dp/B01BIGSRLS/ref=psdc_430138031_t3_B085R946DJ?th=1

* setup nfs server on raspi https://github.com/geerlingguy/kubernetes-101/tree/master/episode-05/nfs-server
* https://getmob.de/2021/04/16/mount-wd-my-cloud-ex2-nas-in-raspberry/

#### k3s depoy jenkins via ansible

* https://www.youtube.com/watch?v=H7EzPDUBZQE

### mp3 jukebox for party and @home

* TODO 

### spotify to mp3 
add a spotify song id or url and get a mp3 back

* https://github.com/mopidy/libspotify-archive
* https://github.com/thibmaek/spotify-ripper-docker