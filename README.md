# Kedi Tespit Web Uygulaması

Kendi eğittiğim kedi tespit modelini, kullanıcı girişi olan tam bir web uygulamasına dönüştürdüğüm proje. Kullanıcılar kayıt olup giriş yapıyor, fotoğraf yüklüyor ve sistem fotoğraftaki kedileri işaretleyip sayıyor. Geçmiş tespitler kullanıcının hesabında saklanıyor.

> Bu repoda yalnızca projenin açıklaması var. Uygulama; eğitilmiş model dosyasına, PostgreSQL veritabanına ve gizli anahtarlar içeren ortam değişkenlerine bağlı olduğu için başka bir bilgisayarda doğrudan çalışmıyor.

**Kullandıklarım**
- **Backend:** Python, FastAPI, SQLAlchemy, PostgreSQL, JWT (python-jose), bcrypt (passlib), Ultralytics YOLO
- **Frontend:** React, Vite, React Router, Tailwind CSS, lucide-react

## İzlediğim yol
1. **Model:** [AI-Project](https://github.com/suleyolalan/AI-Project) reposunda anlattığım, Roboflow verisiyle eğittiğim YOLO11 kedi tespit modelini (`best.pt`) kullandım.
2. **Veritabanı:** PostgreSQL'de `users` ve `detections` tablolarını tasarladım. Her tespit; kullanıcıya, yüklenen görsele, sonuç görseline ve kedi sayısına bağlı olarak kaydediliyor.
3. **Backend (FastAPI):**
   - `/register` ve `/login`: Şifreler bcrypt ile hashlenerek saklanıyor, girişte JWT token üretiliyor.
   - `/detect`: Yüklenen fotoğrafa benzersiz (UUID) bir isim verip kaydediyor, modeli çalıştırıyor, kutuların çizildiği sonuç görselini ve kedi sayısını döndürüyor.
   - `/detections`: Giriş yapan kullanıcının geçmiş tespitlerini listeliyor.
   - Veritabanı adresi ve gizli anahtar kodun içine yazılmadı, `.env` dosyasından okunuyor. Frontend'in backend'e erişebilmesi için CORS ayarı yaptım.
4. **Frontend (React):** Kayıt, giriş, fotoğraf yükleyip sonucu görme ve geçmiş tespitler sayfalarını yaptım. Token ile korunan istekler atıyor; arayüzü Tailwind ile tasarladım.

## Ekran görüntüleri

**Fotoğraf yükleme ve tespit sonucu**

![Fotoğraf yükleme ekranı](ekran-goruntuleri/fotograf-yukleme.png)

**Geçmiş işlemler**

![Geçmiş işlemler ekranı](ekran-goruntuleri/gecmis-islemler.png)

## Sonuç
Bir yapay zeka modelini sadece komut satırında çalışan bir scriptten çıkarıp kimlik doğrulaması, veritabanı ve ayrı bir frontend'i olan uçtan uca bir uygulamaya dönüştürmeyi öğrendim. Backend-frontend iletişimi (REST, CORS), şifrelerin güvenli saklanması ve token tabanlı oturum yönetimi bu projede edindiğim en önemli kazanımlar oldu.
