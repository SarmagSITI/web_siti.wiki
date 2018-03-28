## Development guide merupakan panduan cara kerja, aturan aturan, konvensi, requirement2 dll.

* [Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/)

## Aturan Commit 
* Mendapatkan tugas untuk mengerjakan suatu issue
* Issue yang dikerjakan dapat berupa edit fitur/modul dalam suatu file project, menyelesaikan bug, dll.
* Jika issue yang dikerjakan telah selesai, maka pada saat push dan commit harus disertakan dengan pesan commit dengan format:
  #(nomor issue) (pesan commit perubahan apa yang dikerjakan)
* Aturan commit ini memudahkan dalam melakukan tracking terhadap issue yang akan dikerjakan, yang telah diselesaikan, serta dengan orang yang mengerjakan issue tersebut.

# Langkah Instalasi Project di Komputer
pre requirements:
* python3
* database: mysql

## Buat Virtual Environment
Buat environment dengan nama "sitienv" bisa juga dengan nama lain.

`python3 -m venv sitienv`


## Setup Database
Buat Database ikuti langkah [tutorial database](http://www.digitalocean.com/community/tutorials/how-to-use-mysql-or-mariadb-with-your-django-application-on-ubuntu-14-04)

## Edit file `sitienv/bin/activate`

tambahkan setelah 'export VIRTUAL_ENV':
export DATABASE_NAME='<your mysql database>'
export DATABASE_USER='<your mysql user>'
export DATABASE_PASSWORD='<your mysql user password>'

tambahkan setelah 'unset VIRTUAL_ENV':
unset DATABASE_NAME
unset DATABASE_USER
unset DATABASE_PASSWORD

## Aktifkan Virtual Environment

`source sitienv/bin/activate`


## Clone 
CLONE DI LUAR FOLDER ENVIRONMENT !!! JANGAN SATUKAN FOLDER PROJECT DAN ENVIRONTMENT
Clone project dengan syntax berikut,

`git clone https://github.com/SarmagSITI/web_siti.git `

## Install Requierement
Masuk ke folder project `cd web_siti`, lalu install requirement `pip install -r requirements.txt`

## Migrate dan Runserver
migrate: `python manage.py migrate`
runserver: `python manage.py runserver`

Lalu buka browser 127.0.0.1:8000





