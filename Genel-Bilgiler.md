## Cessna 172

Cessna 172 Skyhawk 4 kişilik, yüksek kanatlı, tek motorlu Cessna modelidir. Dünyanın en popüler eğitim uçağıdır.İlk kez 1956 yılında üretilmeye başlandı. Cessna bu uçakta ilk kez tricycle iniş takımı sistemini kullandı. 2 adet gövdede, 1 adet de burunda motorun altına yerleştirilmiş tricycle iniş takımı sistemi Cessna için yeni bir sistemdi. İlk kalkışını 1955 yılında yapan C172, ilk yılında 1400 adet üretildi. Omni-Vision tasarıma sahip uçak, arkasında pencere barındıran ender modellerdendir. Böylece pilot arkasını da görebilmektedir.Daha fazla bilgi için uçağın Vikipedi sayfası incelenebilir.

https://tr.wikipedia.org/wiki/Cessna_172

![image](https://user-images.githubusercontent.com/85287462/212493833-8ca2d5ef-e9f1-4c14-a238-9ab8ab4a81a9.png)

###### Cessna 172

## Nonlineer 6 Dereceli Dinamik Model 

Dinamik model kararlılık katsayıları ve Aerodinamik Katsayılar ile oluşturulmuş ve MATLAB'da .m dosyası olarak kodlanmıştır.Kararlılık Katsayıları ile hesaplanan Aerodinamik Katsayılar aracın Aerodinamik etkilere ve sistem girişlerine olan etkilerini belirten katsayılardır ve geliştirilen dinamik modelin hareket 
denklemlerinde kullanılmıştır.Hareket denklemleri olarak Newton Euler Denklemleri kullanılmıştır.Simülasyon 100 saniye ve 0.01 saniye sabit adım ile koşturulacaktır.Sabit kanatlı hava araçlarının dinamik modellerinin geliştirebilmesi için çeşitli 
değerlerin önceden belirlenmesi gerekmektedir.Bunlar ; Atalet Matrisi( Ɪ ), Kütle( m ) ,Kanat 
Alanı( S ), Kanat Açıklığı( b ),Ortalama Aerodinamik Veter ( Cbar )’dır. Yerçekimi = -9.81 𝑚𝑠2 sabit, Hava yoğunlu = 1.225 𝑘𝑔𝑚3
sabit kabul edilmiştir.
Bu projede Ɪ = 1285.3154279 0 −161.5
0 1824.9309767 0−161.5 0 2666.893931, M = 815 Kg ve sabit,
S = 16m2, b = 11 m , Cbar = 1.45 m olarak kullanılmıştır.

## Sensör Füzyonu 
Sensör füzyonu, sensör ölçümlerinde oluşacak belirsizlikleri giderebilmek için bir veya birden fazla sensörün verisinin çeşitli algoritmalar ile birleştirilmesi sürecine verilen isimdir.Ataletsel ölçü birimleri, GNSS alıcıları, LIDAR, SONAR, kameralar vb füzyonlanabilecek sensörlere birkaç örnektir.Belirsizliğin giderilmesi; daha isabetli, daha doğru ve daha tutarlı sonuçlar elde etmek anlamına gelmektedir.Sensör füzyonu yapabilmek için birçok metod ve algoritma bulunmaktadır. Bunlardan bazıları ; Kalman Filtresi, Bayes Ağları, Dempster-Shafer teorisi ve Gauss Süreçleri’dir.Sensör füzyonu ayrıca son yıllarda revaçta olan akademik bir araştırma konusudurve üzerinde birçok çalışma mevcuttur.Bir otonom aracın, çevresini belirsizlik bulunmadan doğru algılaması elzemdir. Araç algıladığı verilere göre yol planlama ve yol takibi gibi süreçleri yöneteceğinden çevre bilgisinin doğru alınması gerekmektedir.Yanlış alınan verilere göre, yol planlaması veya takibi bir faciaya neden olabilir. Sensör füzyonu algoritmaları hayata geçirilirken sensörlerin güçlü ve zayıf yönleri dikkate alınmalıdır. Örnek olarak Jiroskopların merkezlerinde zamana bağlı bir kayma olacağından, bir süre sonra ölçümler hatalı olarak gelmeye başlayacaktır.Bu hata aracın oryantasyonunun ölçümünün hatalı olmasına sebep olur. Farklı bir sensör olan İvmeölçer ise iç titreşimlerinden dolayı sürekli düşük frekanslı sensör gürültüsüne sahiptir fakat uzun sürelerde genel olarak doğru sonuç verir. Bu iki sensörün verilerini füzyonlayarak aracın oryantasyonu daha isabetli bir şekilde ölçülebilir. Bu iki sensörün füzyonlandığı algoritmaya «Tümleyici Filtre» denir. Tümleyici filtre, sensör füzyonunun en basit örneklerinden birisidir.

![image](https://user-images.githubusercontent.com/85287462/212494278-088dd46c-b3be-4c02-abf2-5abba76f00a9.png)

###### Tümleyici Filtre

Sensör Füzyonu için kullanılabilecek algoritmalardan biride «Kalman Filtresi»’dir. 1960 yılında Rudolf Kalman tarafından bir durum kestirimcisi olarak geliştirilmiştir. Kalman filtresi; gürültü,ölçümler ve diğer belirsizlikleri kullanarak normal ölçümlere göre daha isabetli veriler verebilir. Kalman Filtresi’nin birden fazla çeşidi vardır. Bunlara örnek olarak; EKF, UKF, EnKF, CKF gösterilebilir. Kalman Filtresi ayrıca bir Sensör Füzyonu algoritması olarak kullanılabilir.

![image](https://user-images.githubusercontent.com/85287462/212494300-c3215ce5-4890-4695-bcaa-94ed77264803.png)

###### Kalman Filtresinin Algoritması 


