Findviewbyid mencari id baris per baris sehingga nested hirarki maksimum 2 kalau tidak akan lambat

Klik kanan -> Generate -> Getter and Setter

Findviewbyid boros memory, ganti dengan alternatif ViewHolder

Transfer object antar activity pakai plugin karena parse byte ribet. Install pluggin di Setting->Plugin, search or browse Parcelable.
Class yg mau di parse di klik kanan Generate Parcelable

Tracking value pakai Log.d (debug) atau Log.v atau Log.e (error)


Cara bikin akun github
VCS-> Enable Version Control Integration -> Pilih Git
Install Git di lokal
Import into Version Control -> Share on Github, masukkan password

atau klik kanan di dalam folder proyek, Git Bash Here
Bila origin belum ada, buka browser github proyek dan paste baris pertama "…or push an existing repository from the command line"
execute di MING

git commit -m 'pesannya disini'

run dua baris git config

git push origin master atau git push namaBranch master


Cara clone:
1. Buat Folder di explorer
2. Klik kanan Git Bash Here
3. git clone {alamat http clone git}

Cara commit
1. Git add -A
2. git commit -m 'isi pesannya disini'
3. git push origin master

SharedPreference seperti cookies, menyimpan pair key value, manajemen penulisan memakai editor


Background processing (AsyncTask) bila tidak di cancel di onDestroy bisa menyebabkan force close, pastikan ada {AsyncTask}.cancel(true) di onDestroy

