1.	
Entity ROOM 

	data class SleepNight {
  	var nightId: Long = 0L,
 	 var startTimeMilli: Long = System.currentTimeMilis()
 	 var endTimeMill: Long =startTimeMilli
  	var sleepQuality: Int = -1
	}

2.	DAO (objek akses data), kita menentukan kueri SQL dan mengaitkannya dengan panggilan metode. Kompiler memeriksa SQL dan menghasilkan kueri dari anotasi kenyamanan untuk kueri umum, seperti @Insert. Room menggunakan DAO untuk membuat API bersih untuk kode kita

3.	Singleton adalah sebuah pattern yang membatasi penggunakan class menjadi sebuah instance saja pada sebuah aplikasi. Biasanya ada sebuah class pada aplikasi yang pada desain hanya dibutuhkan sekali. Pembatasan ini sebenarnya bisa dibuat sebagai sebuah global static object.

4.	ViewModelFactory adalah kelas yang mengimplementasikan ViewModelProvider.Factory dan itu akan membuat ViewModel dari parameter .class.

class MyViewModelFactory @Inject constructor(private val repository: DataRepository): ViewModelProvider.Factory {
     override fun <T : ViewModel> create(modelClass: Class<T>): T {
        return if (modelClass.isAssignableFrom(MyViewModel::class.java!!)) {
            MyViewModel(this.repository) as T
        } else {
            throw IllegalArgumentException("ViewModel Not Found")
        }
    }
}

5.	Coroutine adalah pola desain serentak yang dapat Anda gunakan di Android untuk menyederhanakan kode yang berjalan secara asinkron. Coroutine digunakan pada saat :
    -	Mengelola tugas yang berjalan lama yang mungkin memblokir thread utama dan menyebabkan aplikasi mengalami freeze.
    -	Menyediakan keamanan utama, atau memanggil jaringan atau operasi disk yang aman dari thread utama.

