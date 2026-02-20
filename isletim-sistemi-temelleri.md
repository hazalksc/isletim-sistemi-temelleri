
## İşletim sistemi(OS) bilgisayardaki tüm kaynakları(CPU,RAM,Disk,Donanım)yöneten temel yazılımdır.Programlar tek başına bu kaynakları kullanamazlar araya işletim sistemi girer. Eğer OS olmazsa bilgisayar açılmaz,programlar çalışmaz,veriler okunamaz,donanım kullanılamaz bilgisayar tamamen işe yaramaz olur.

## Kernel,işletim sisteminin kalbidir.İşlemciyi yönetir,belleği yönetir,dosya sistemini yönetir ve donanımı yönetir.Uygulamalar kernel'e "system call" ile istek gönderir.
Örneğin chrome dosya okumak ister eğer kernel izin verirse okur.
 Kernel olmasaydı programlar donanıma doğrudan erişirdi,Çatışma olurdu,Çökme olurdu,güvenlik kalmazdı.

## Süreç Yönetimi(process management) 
 Process = Çalışan bir programın kendine ait bellek alanıyla çalışan örneği.
 Örnek:Chrome’u açtığında bir process oluşur.

## Process özellikleri:
 CPU kullanır,RAM kullanır,Sistem kaynaklarını ister,Bağımsızdır.

 Eğer bir process çökerse diğer processleri etkilemez ,OS sadece onu kapatır.Bu yüzden Spotify crash olur ama Windows çökmez.

## Thread(İş Parçacığı) Process içindeki küçük çalışma birimleridir.
 Örneğin Chrome bir program (process), içinde bir sürü thread vardır.Sayfa görüntüleme,sekme yönetimi,video oynatma,kullanıcı girişi,reklamlar...Hepsi aynı anda çalışıyormuş gibi görünür.

## Thread kullanmanın amaçları:
 Daha hızlı çalışmak,Aynı anda birden fazla iş yapmak,cPU’yu verimli kullanmak,Kullanıcı deneyimini arttırmak

 Örneğin Instagram’da video izlerken:
 1 thread video oynatır
 1 thread yorumları yükler
 1 thread network (internet) için çalışır
 1 thread bildirim alır

Threadler aynı bellek alanını paylaşır,aynı kaynakları kullanır,çok hızlı iletişir ama dezavantaj eğer bir thread çuvallarsa Process de çökebilir


## Bellek Yönetimi (Memory Management)
RAM sınırlıdır ve pahalıdır.
OS’in görevleri RAM’i bölümlere ayırır,Hangi programa ne kadar RAM vereceğini belirler,Process’lere ayırır,Gerektiğinde geri alır,Uygulamaları izole eder,Çöpü temizler
Gerektiğinde diski kullanarak sanal bellek yapar,RAM dolarsa OS Az kullanılan verileri diske taşır
Yoğun programlara yer açar buna Swap denir.
Eğer OS bu işi iyi yapmazsa bilgisayar kasmaya başlar programlar çöker “Out of Memory” hatası alınır



## Yapılan teknikler:
1) Paging (sayfalama)
RAM’i küçük bloklara ayırır.

2) Virtual Memory (sanal bellek)
RAM yetmediğinde disk kullanılır.Disk yavaş ama “idare eder”.Windows’ta “kasmanın” sebebi buydu: RAM doldu, disk kullanılmaya başlandı.

3) Memory Protection (koruma)
Bir program başka programın belleğini göremez.Bu sayede virüsler rastgele başka veriyi silemez.Bellek yönetimi olmasa:Sistemde çılgınca çökme olurProgramlar birbirinin verisini bozar.Performans yerle bir olurdu.

## CPU Zamanlayıcıları (Scheduler)
OS, CPU zamanını paylaştırır.Bu olaya Scheduling denir.

## Temel algoritmalar:

1) Round Robin:Her process’e sırayla CPU zamanı verilir.

2) Priority Scheduling:Önceliği yüksek olan önce çalışır.

3) Multilevel Queue:Sistem görevleri her zaman önce.

4) Shortest Job First:Çabuk biten önce çalışır.

 Scheduler Olmazsa Ne Olur?

CPU bir programa saplanır kalır,Diğerleri bekler,Sistem donar,Hiçbir program düzgün çalışmaz.

Scheduler, bilgisayarı “aynı anda bir sürü işlem yapıyormuş” gibi gösteren sihirbazdır.


özet       =>   kavramlar
Kernel     : Donanımı yönetir
Process    :Çalışan program
Thread	   :Program içi küçük süreç
Memory	   :RAM yönetimi
File System:	Depolama düzeni
UI	       :Kullanıcı arayüzü
Driver     :	Donanım sürücüsü
Permissions:Güvenlik