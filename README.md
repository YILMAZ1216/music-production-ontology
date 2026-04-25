# Music Production Ontology

Bu ontoloji, dijital müzik üretim ortamlarında kullanılan ses öğelerini semantik olarak 
modellemek amacıyla geliştirilmiştir. Ontoloji, FL Studio, Studio One, Logic Pro, Ableton Live 
ve benzeri Digital Audio Workstation (DAW) yazılımlarında kullanılan içeriklerin 
yapılandırılmış, sınıflandırılmış ve sorgulanabilir bir biçimde temsil edilmesini sağlar.

Ontolojinin temel amacı; müzik prodüksiyonunda kullanılan ses bileşenlerini sistematik bir 
şekilde organize etmek, bu bileşenler arasındaki ilişkileri tanımlamak ve semantik çıkarım 
(reasoning) süreçlerini desteklemektedir. Bu sayede farklı müzik üretim yazılımları arasında 
veri tutarlılığı ve yeniden kullanılabilirlik sağlanır.

## Ana Kategoriler

**Instrument (Enstrüman):**
Melodik ve armonik içerik üretmek için kullanılan ses kaynaklarını kapsar.
Hem akustik hem de dijital (VST) enstrümanları içerir.
(ör: piano, guitar, synthesizer)

**Drum (Davul):**
Ritim oluşturma amacıyla kullanılan perküsyon tabanlı sesleri kapsar.
(ör: kick, snare, hi-hat)

**Bass (Bas):**
Düşük frekanslı sesleri temsil eder ve müzik parçasının temel yapısını destekler.
(ör: sub bass, synth bass)

**SFX:**
Müzik prodüksiyonunda doku, atmosfer ve derinlik katmak için kullanılan müzikal olmayan 
ses efektlerini kapsar. Ortam sesleri, glitch, impact, noise ve riser gibi unsurları içerir.

## Dosyalar
- `music-ontology.owl` → OWL formatı
- `music-ontology.ttl` → Turtle formatı
- `music-ontology.owx` → OWL/XML formatı
- `terms.txt` → Terimler listesi

## Geliştirme Ortamı
WebProtégé (Stanford University)