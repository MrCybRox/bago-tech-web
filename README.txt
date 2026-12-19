Bagotech website
===================
खोलने के लिए: zip को extract करें, फिर index.html पर डबल-क्लिक करें।

डेटा बदलना:  assets/data.js  (नाम, फ़ोन, ईमेल, WhatsApp, प्रोजेक्ट, रिव्यू, ब्लॉग, आँकड़े)
रंग बदलना:   assets/style.css की पहली लाइनें (:root)
अपनी फ़ोटो:   assets/ में रखें, फिर data.js में  image: "assets/photo.jpg"
पेज का टेक्स्ट: संबंधित .html फ़ाइल में

लाइव करने से पहले: नमूना रिव्यू, आँकड़े, टाइमलाइन और ईमेल/फ़ोन को अपनी असली जानकारी से बदलें।
ऑनलाइन डालना: पूरा फ़ोल्डर किसी भी static hosting (Netlify, GitHub Pages, cPanel) पर अपलोड करें।

WhatsApp बटन: data.js में whatsapp: "92XXXXXXXXXX" (सिर्फ़ अंक) भरें।
3D लैपटॉप: assets/laptop.js (three.js लाइब्रेरी, MIT license, साथ में है)

टीम की फ़ोटो: data.js में team: के अंदर image: "assets/team1.jpg"
लोगो: assets/logo.png (और assets/logo-data.js, जिसमें वही लोगो कोड के रूप में है)

--- पोर्टफोलियो में अपनी फ़ोटो / वीडियो / लिंक ---
1) फ़ाइल को assets फ़ोल्डर में रखें (नाम छोटा, English में: result1.jpg, reel1.mp4)
2) assets/data.js में projects: के अंदर उस प्रोजेक्ट की लाइन में ये भरें:
   image:"assets/result1.jpg"
   video:"assets/reel1.mp4"        (या YouTube/Vimeo का लिंक: video:"https://youtu.be/XXXXXXXXXXX")
   link:"https://..."              (वैकल्पिक: "View project" बटन)
3) save करें और browser refresh करें।
रंग: assets/style.css के आख़िर में v4 वाले हिस्से में (lime #d7ff46, dark green #0a120f, cream #f1ebdd)
