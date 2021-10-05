
# ขั้นตอนการ deploy บน ec2
* ขั้นแรกให้ทำการรัน shh ขึ้นบน ec2
แล้วก็ทำการเพิ่ม port 3000 ด้วยการทำ Edit inbound rules ดังรูปด้านล่าง

![](https://cdn.discordapp.com/attachments/689410844382986311/890638544983449620/unknown.png)

ต่อมาก็ทำการ update ด้วยคำสั่งใน command prompt

* sudo yum -y update

แล้วก็ install git ด้วยคำสั่ง

* sudo yum install git -y

แล้วทำการอัปเดตระบบและติดตั้งตัว nodejs และ npm ด้วยคำสั่ง

* sudo yum -y --enablerepo=epel install nodejs npm

แล้วทำการ clone โปรเจกต์ของกลุ่มมาลงบน ec2

git clone https://github.com/kaokts/projectcs360.git

แล้วก็เข้าถึงโปรเจกต์ที่ได้สร้างมา

cd projectcs360/

* แล้วขั้นตอนที่สองส่วนนี้คืออัปเดตตัว nodejs ใช้คำสั่ง

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash

![](https://cdn.discordapp.com/attachments/689410844382986311/890631929815253002/unknown.png)

แล้วก็ใช้ 
. ~/.nvm/nvm.sh

nvm install node

node -e "console.log('Running Node.js ' + process.version)"

ได้ดังรูป

![](https://cdn.discordapp.com/attachments/689410844382986311/890632714426941450/unknown.png)

* แล้วก็ขั้นตอนที่สามทำการลง MongoDB

cd /etc/yum.repos.d/

sudo touch mongodb-org-5.0.repo

sudo nano mongodb-org-5.0.repo

แล้วก็ใช้ script 

[mongodb-org-5.0]

name=MongoDB Repository

baseurl=https://repo.mongodb.org/yum/amazon/2/mongodb-org/5.0/x86_64/

gpgcheck=1

enabled=1

gpgkey=https://www.mongodb.org/static/pgp/server-5.0.asc

แล้ว Ctrl + X ตามด้วย Y และ Esc

![](https://cdn.discordapp.com/attachments/689410844382986311/890633550083272824/unknown.png)

แล้วก็กลับไปที่หน้า ec2 ด้วยคำสั่ง cd /home/ec2-user/ เพื่อทำการ install MongoDB ด้วยคำสั่ง

sudo yum install -y mongodb-org

แล้วทำการ start MongoDB ด้วยคำสั่ง start mongo 

sudo systemctl start mongod

* ขั้นตอนต่อมาคือกลับไปที่ไฟล์ project เพื่อลง npm install และ รันตัว seed

cd projectcd360/

npm install

![](https://cdn.discordapp.com/attachments/689410844382986311/890635157458006066/unknown.png)

แล้วก็เข้าไปตัวไฟล์ seed เพื่อ run

เข้าไปที่ไฟล์ cd seed/ 

ใช้คำสั่ง node product-seeder.js เพื่อ run แล้วกลับไปที่ project โดยกาใช้ cd .. กลับไป

![](https://cdn.discordapp.com/attachments/689410844382986311/890636732926656543/unknown.png)

* ขั้นตอนสุดท้ายคือการรันด้วยคำสั่ง npm start

![](https://cdn.discordapp.com/attachments/689410844382986311/890637121335984198/unknown.png)

แล้วก็ไปรันบน port ที่ได้เพิ่มขึ้นมาใน ec2 จากขั้นตอนแรก โดยใช้ Public IPv4 address ในการเปิดเว็บขึ้นมา

![](https://cdn.discordapp.com/attachments/689410844382986311/890637656277545000/unknown.png)

แล้วจะได้เว็บดังรูป ที่ได้จากการรัน บน port Public IPv4 address

![](https://cdn.discordapp.com/attachments/689410844382986311/890638069252911135/unknown.png)










