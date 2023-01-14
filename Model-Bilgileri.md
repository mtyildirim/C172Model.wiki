### Ana Dinamik Model 
"cessna_model.slx" isimli dosyada "Simulation Model" isimli subsystem'de ana dinamik modeli ve çevre modellerini görebilirsiniz. Ana model'in stateleri Araç üzerindeki hızlar, Açısal hızlar, Açısal İvmeler, Euler Açıları, Düz Dünya Kordinat Sistemi üzerindeki pozisyon ve Dünya üzerindeki hızlarıdır. Pozisyon hariç tüm statelerin başlangıç koşulları sıfırdır. Başlangıç pozisyonu Sabiha Gökçen Havalimanı 06 nuamralı pisttir.Waypointler Sabiha Gökçen Havalimanı'ndan Atatürk Havalimanı'na bir trajectory oluşturacak şekilde verilmiştir.Dinamik modelden çıkan bütün çıktılar Düz Dünya Referans Sistemine göre çıkış yaptığından, Düz Dünya – Enlem,Boylam,Yükseklik(GPS) dönüşümleri ve tersi kullanılmıştır.Atmosfer ve Rüzgar / Türbülans modelleri simülasyonun çok yavaş çalışmasına neden olduğu için ihmal edilmiştir.

###### Tüm Modelin Görüntüsü 
![1](https://user-images.githubusercontent.com/85287462/212494406-394910ae-cb4a-4812-b3ca-2402cd9cb96c.png)


###### Simulation Model Subsystem'inin içi
![2](https://user-images.githubusercontent.com/85287462/212494387-303118e6-2fa5-4419-b8c6-430dfe7fd8d8.png)


###### Çevre Modelleri 
![3](https://user-images.githubusercontent.com/85287462/212494428-8d3b8861-6ed3-43c5-9b9c-adbe0e18c533.png)


###### Yerçekimi Ve Ağırlık Merkezi Modelleri
![4](https://user-images.githubusercontent.com/85287462/212494429-864a6ca8-af39-498b-b444-b45c34cedf2c.png)

###### Atmosfer Modelleri
![5](https://user-images.githubusercontent.com/85287462/212494432-a2f661f6-e4e3-4b45-b43b-9013b2b642a0.png)

### Motor Modeli 
Motor modeli "Aerospace Blockset" içindeki SIMULINK blokları ile oluşturulmuştur.Modeli, Cessna 172'nin seyir hızı olan 60m/s'de tutmak için gerekli itkiyi vermek üzere düzenlenmiştir.

###### Motor Modeli 
![6](https://user-images.githubusercontent.com/85287462/212494546-1c471d3c-8590-4ff3-9f11-4c0e6108606a.png)

### Uçuş Bilgisayarı Modeli 
Bu subsystemin içinde tek bir alt subsystem bulunmaktadır ve bu alt subsystem verilen waypointler ile bir yörünge oluşturup dşnamik modelin bu yörüngeyi takip etmesi için gereken kontrol yüzeyi komutlarını oluşturmaya çalışır yani bu alt subsystem aslında otopilottur.Şu ana kadar tam başarılı olarak sayılabilecek bir sistem geliştiremediğim için bu alt subsystem hala geliştirme aşamasındadır.

###### Uçuş Bilgisayarı Subsystem'i
![7](https://user-images.githubusercontent.com/85287462/212494580-ce6bfc23-6319-4e60-af47-b601185be848.png)

### Navigasyon Bilgisayarı

Sensör modelleri ve sensör füzyonları SIMULINK blokları ve kullanıcı tarafından yazılan fonksiyonlar ile oluşturulmuştur.Bu subsystemin içinde 3 farklı alt subsystem göreceksiniz.Bunlar "IMU" , "GPS ve " Position,Velocity and Orientation Sensor Fusion" alt subsystemleridir.Sesnör gürültüleri simülasyonun yavaş çalışmasını engellemek için ihmal edilmiştir.

###### Navigation Computer Subsystem'inin içi
![8](https://user-images.githubusercontent.com/85287462/212494649-88b58ed8-3381-49a1-94c5-2bdeac19ed38.png)


##### IMU 

IMU yani Ataletsel Ölçü Birimi, SIMULINK IMU bloğu ile modellenmiştir. Araç üzerindeki ivmeler, açısal hızlar, açısal ivmeler, aracın ağırlık merkezi ve yerçekimini giriş olarak alır ve İvmeölçer ve Jiroskop datalarını çıktı olarak verir. İvmeölçerin yerçekmini ölçmesinin önüne geçmek için IMU çıktısıyla yerçekimi toplanmıştır. Ayrıca aracın oryantasyonunu hesaplamak için bir "Tümleyici Filtre" yapılmıştır. 

###### IMU Modeli
![9](https://user-images.githubusercontent.com/85287462/212494660-c5db0d13-b098-484e-9a5e-a0f1e62f19b7.png)


##### GPS 

GPS alıcısı SIMULINK GPS bloğu ile modellenmiştir ve giriş olarak ayrık zamanda ana modelden pozisyon ve hız datalarını alır. Çıktı olarak Enlem,Boylam,Yükseklik , hız, Yere göre hız ve burun yönelimini verir.

###### GPS Modeli
![10](https://user-images.githubusercontent.com/85287462/212494673-73dbdf73-08ea-4675-bd63-4c394b9d6379.png)


##### Position,Velocity and Orientation Sensor Fusion

Bu subsystemde aracın pozisyonu, hızı ve oryantasyonu için hesaplamalar bulunmaktadır. Bu subsystemin içinde 3 alt subsystem ve bir ayrık integral göreceksiniz. Ayrık integral IMU'dan gelen ivme verisine uygulanarak bir hız verisi elde edilir.Bu hız verisi, GPS alıcısı üzerinden gelen hız verisi ile füzyonlanarak daha isabetli bir veri elde edilebilir. Ayrıca hız verisi için Pitot Tüpü gibi başka sensörlerde eklenerek sensör füzyonu algoritmalarına katılabilir.

![11](https://user-images.githubusercontent.com/85287462/212494688-bf41e6a9-08d0-4ea3-a9b2-938445d2b80b.png)


###### Position Fusion

Bu alt subsystemin içinde, hız verisine bir ayrık integral uygulayarak, Düz Dünya Kordinat Sisteminde göre bir pozisyon bilgisi elde ederiz. Bu bilgiyi EBY bilgisine çevirdikten sonra GPS'den gelen EBY bilgisi ile bir Kalman Filtresine sokarak sensör füzyonu gerçekleştirmiş olur.Ayrıca bu iki datayı birbirinden çıkararak Kalman Filtresi için gerekli olan R matrisini oluşturmuş olur. Q matrisi "Velocity Fusion" alt subsysteminden gelecektir. Ayrıca yükseklik verisi için bir basınç sensörü modelli kullandım çünkü basınç sensörleri irtifa ölçmede hem IMU hem GPS'e göre daha başarılırdır.Pozisyon için sensör füzyonunda 3 adet sensör verisi kullanılmıştır. X ve Y eksenindeki pozisyon bilgileri için Ataletsel Ölçü Birimi ve GPS alıcısı , yükseklik verisi için ise bir basınç sensörü kullanılmıştır. . Bu Kalman Filtresinde A ve D matrisleri 0 matrisi  olarak, B ve C matrisleri ise Identity Matrx olarak girilmiştir. 

![13](https://user-images.githubusercontent.com/85287462/212494695-295de3ad-2746-4cbb-822b-3dbd652b6dee.png)


###### Velocity Fusion 

3 vektörel hız formülünü ve GPS'den gelen hız verisini kullanarak bir Kalman Filtresi ile sensör füzyonunu gerçekleştirebiliriz.Bu iki datayı birbirinden çıkararak Kalman Filtresi için gerekli Q matrisinide elde etmiş oluruz.Ataletsel Ölçü Biriminden gelen 3 eksendeki hız verileri aşağıdaki formül kullanılarak birleştirilmiştir.Tek veriyi birleştiren bu Kalman Filtresinde A ve D matrisleri [0] olarak , B ve C matrisleri ise [1] olarak girilmiştir

![image](https://user-images.githubusercontent.com/85287462/212494865-82c0add8-5f44-4981-9091-e2a77d4cf578.png)


![12](https://user-images.githubusercontent.com/85287462/212494701-1d470a75-940f-4481-863f-114f536a7855.png)


###### Orientation

Bu alt subsystemde oryantasyonu hesaplamak için iki farklı yöntem bulunmaktadır. Birincisi Jiroskop verileri ile Dördeyler kullanarak oluşturulan oryantasyon verisi diğeri ise IMU subsysteminde oluşturulan "Tümleyici Filtre"dir. Denemelerin sonucunda Dördeylerin daha iyi sonuç verdiğini gördüğüm için Dördeyleri kullandım.

![14](https://user-images.githubusercontent.com/85287462/212494703-125e5e5b-f8c0-4fab-8ea1-d205850293e2.png)

### Sensör Füzyonu Denemelerinin Sonuçları 

Oluşturulan Sensör Füzyonu algoritmalarının sonuçları model verilerinin ham sensör verileri ile karşılaştırılması ve model verilerinin sensör füzyonundan gelen verilerle karşılaştırılması şeklinde verilmiştir.Karşılaştırma yöntemi olarak RMSE kullanılmıştır. Sonuçlar şu şekildedir ; 

RMSEx_model-x_sensor = 0.016789

RMSEy_model-y_sensor = 0.009827

RMSEh_model-h_sensor = 0.003567

RMSEv_model-v_sensor = 0.7423

RMSEx_model-x_fusion = 0.005509

RMSEy_model-y_fusion = 0.006739

RMSEh_model-h_fusion = 0.00260

RMSEv_model-v_fusion = 0.4028




