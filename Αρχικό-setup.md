Αρχικά πρέπει να πραγματοποιήσουμε μια σειρά από ρυθμίσεις στο raspberry έτσι ώστε να μπορέσει να συνεργαστεί και να λειτουργήσει με τους αισθητήρες του AirPi kit.
Το πρώτο που κάνουμε είναι να ελέγξουμε ότι έχουμε ενημερωμένο το σύστημά μας και εκτελούμε τις ακόλουθες εντολές:

sudo apt-get update

sudo apt-get upgrade

Στην συνέχεια κάνουμε εγκατάσταση των απαιτούμενων πακέτων στήριξης:

sudo apt-get install python-dev python-smbus python-setuptools python-requests python3-dev python3-requests libxml2-dev libxslt1-dev python-lxml i2c-tools

Ενεργοποιούμε το πακέτο I2C στο Raspbeery (για το αισθητήρα BMP085):

sudo echo "i2c-dev" >> /etc/modules

sudo echo "# Enable I2C (http://www.raspberrypi.org/forums/viewtopic.php?f=28&t=97314)" >> /boot/config.txt

sudo echo "dtparam=i2c1=on" >> /boot/config.txt

sudo echo "" >> /boot/config.txt

Αν δεν πραγματοποιήσατε το apt-get upgrade νωρίτερα, και τρέχετε Raspbian από το 2014 ή νεότερο, τότε θα πρέπει να κάνετε αυτό:

sudo sed -i 's/#i2c-bcm2708/i2c-bcm2708/g' /etc/modprobe.d/raspi-blacklist.conf

Στην συνέχεια κάνουμε επανεκκίνησει και ελέγχουμε αν αναγνωρίζεται από το hardware:

sudo reboot

sudo i2cdetect -y 1

Αν πάρουμε μια εικόνα όπως παρακάτω τότε η εγκατάσταση πέτυχε:


    0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

30: -- -- -- -- -- -- -- -- -- -- -- UU -- -- -- -- 

40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

70: -- -- -- -- -- -- -- 77

[Προαιρετικό] Ενεργοποίηση GPS, ελέγχουμε αν λειτουργεί:

sudo apt-get install gpsd gpsd-clients python-gps

sudo gpsd /dev/ttyAMA0 -F /var/run/gpsd.sock

cgps -s

Κατεβάζουμε το AirPi software:

cd ~

git clone https://github.com/haydnw/airpi AirPi

sudo echo "export PATH=$PATH:/home/pi/AirPi" >> /home/pi/.profile

Τέλος επανεκκίνησει.

sudo reboot

__________________________________________________________________________________________________________________
 
 Ή τρέχουμε το πρόγραμμα που μας δίνει ο Haydn Williams στο github
 https://github.com/haydnw/AirPi/blob/master/install.sh

##Αυτόματη εγκατάσταση

Στο terminal, τρέχουμε τα ακόλουθα:

curl -s https://raw.githubusercontent.com/haydnw/AirPi/development2/install.sh | sudo sh

Ελέγξτε τρέχοντας:

curl -s https://raw.githubusercontent.com/haydnw/AirPi/development2/install.sh | more

Σε περίπτωση προβλήματος στην εγκατάσταση ακολουθήστε τα βήματα που περιγράφονται στο χειροκίνητο τρόπο.

##Για να στείλουμε τα δεδομένα στο server μας

Για να στείλουμε τα δεδομένα στο server μας πρέπει να ενεργοποιήσουμε το script του pi-client να τρέχει από την εκκίνηση του pi μας. Τρέχουμε τις παρακάτω εντολές (όπου weatherpistation ο κατάλογος που είναι το αρχικό directory από το github page του project):

> cd ~/weatherpistation/pi-client

Αλλάζουμε την μεταβλητή urlstr στην γραμμή 7 του script client.py με το όνομα του server των δεδομένων μας και στη συνέχεια αποθηκεύουμε τις αλλαγές στο αρχείο. Στη συνέχεια κάνουμε:

> sudo crontab -e

Προσθέτουμε στο τέλος του αρχείο την εξής γραμμή:

> @reboot python home/pi/weatherpistation/pi-client/client.py \<path to airpi.log\> \<rpi-id\> &

Στα \<path to airpi.log\> και \<rpi-id\> αλλάζουμε με τη θέση του αρχείου που αποθηκεύονται τα δεδομένα από το AirPi και με το μοναδικό αναγνωριστικό του raspberry μας, αντίστοιχα. Τέλος κλείνουμε και αποθηκεύουμε το αρχείο μας. Κάθε φορά που θα ξεκιναέι το pi μαζί με το airpi ο server μας θα πρέπει να αποθηκεύει στη βάση του τις καινούριες μετρήσεις που λαμβάνει από τους αισθητήρες του airpi.