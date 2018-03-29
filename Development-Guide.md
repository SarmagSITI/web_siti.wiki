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

## Issue yang sudah bisa diperiksa

* Setelah melakukan commit, issue yang sudah bisa diperiksa, lalu ketikkan perintah `git status` dan pastikan ada tulisan "Nothing to commit,.... "
* Lakukan push commit pekerjaan tersebut sesuai dengan branch issue yang dikerjakan. Perintahnya yaitu `git push origin (nomor branch / issue)`
* Lakukan pull request untuk dilakukan pemeriksaan terhadap issue yang sudah dikerjakan, langkahnya adalah sebagai berikut:
1. kunjungi webs : [Pull Request](https://github.com/SarmagSITI/web_siti/pulls)
2. Klik button "New pull request"
3. Ganti branch "compare" ke nomor branch yang mau diperiksa
4. Klik button "Create pull request"
5. Ganti judul dengan #(nomor issue) (rangkuman pesan perubahan), jika pesan terlalu panjang dan catatan khusus dapat ditambahkan di kolom comment, setelah itu dapat klik "Create pull request"
6. Beritahu reviewer untuk melihat pekerjaanmu untuk digabungkan. 

CATATAN: JANGAN KLIK BUTTON Merge pull request (itu tugas reviewer)

## Rutinitas untuk mengupdate branch terbaru dari dev
Catatan: Lakukan jika diperlukan untuk mengupdate dari branch terbaru di dev
* Ketikkan perintah `git status` dan pastikan ada tulisan "Nothing to commit,.... "
* Pindah ke branch dev dengan perintah `git checkout dev`
* Pull perubahan terbaru branch dev `git pull origin dev`
* Pindah ke branch yang ingin diupdate perubahan terbaru dari dev `git checkout (nomor branch)`
* Merge perubahan dari dev dengan perintah `git merge dev`
* Apabila ada conflict, tanyakan ke dev lain yang paham untuk meresolve conflictnya.
