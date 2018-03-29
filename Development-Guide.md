## Development guide merupakan panduan cara kerja, aturan aturan, konvensi, requirement2 dll.

* [Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/)

## Cara Membuat Branch

* Ketikkan perintah `git status` pada folder project, pastikan ada tulisan "Nothing to commit,.... ". Kalau tidak ada tulisan tersebut maka lakukan commit terlebih dahulu.
* Pindah ke branch dev yang menjadi branch yang selalu terupdate dengan seluruh versi yang telah digabung, perintahnya `git checkout dev`
* Update versi tebaru dengan perintah `git pull origin dev`
* Buat Branch sesuai dengan nomor issue yang dikerjakan
* Sintaks dalam pembuatan branch yang sesuai dengan issue ada dengan perintah `git checkout -b (nomor issue)`
* Kerjakan issue sesuai pada branch tersebut 


## Aturan Commit 
* Mendapatkan tugas untuk mengerjakan suatu issue
* Issue yang dikerjakan dapat berupa edit fitur/modul dalam suatu file project, menyelesaikan bug, dll.
* Jika issue yang dikerjakan telah selesai, maka pada saat push dan commit harus disertakan dengan pesan commit dengan format:
  #(nomor issue) (pesan commit perubahan apa yang dikerjakan)
* Aturan commit ini memudahkan dalam melakukan tracking terhadap issue yang akan dikerjakan, yang telah diselesaikan, serta dengan orang yang mengerjakan issue tersebut.

