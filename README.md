# sasssoiframe — SAS Viya Raporlarını Portala Gömme (SSO + iFrame)

> **Durum:** Beyin fırtınası / tasarım aşaması. Henüz kod yok.
> Bu dosya, amacı ve şimdiye kadar konuştuğumuz tüm kararları/kısıtları kaydeder ki
> sonraki oturumlarda baştan tartışmadan devam edelim.
>
> İlgili proje: **`../viya-report-service`** (Viya'dan PDF üreten, çalışan FastAPI servisi).
> Bu yeni proje onun yerine geçmiyor; **canlı interaktif gömme** katmanını ekliyor.

---

## 1. Amaç

SAS Viya 4 raporlarını bir **portala** sunmak. Hedef **ikisi birden**:
1. **Canlı, interaktif rapor** (iframe / SAS Visual Analytics SDK ile gömülü) — ekrandaki gibi.
2. **PDF indirme** (mevcut `viya-report-service` ile — arşiv/baskı).

**Mutlak kısıt: RLS (Row-Level Security) korunacak.** Her kullanıcı sadece kendi yetkili
satırlarını görmeli.

---

## 2. Ortam gerçekleri (bilinenler)

- Viya host: **`https://bys.meb.gov.tr`** (Viya 4, cloud-native / Kubernetes).
- Kurulum **tamamen on-prem**.
- Auth bugün: `viya-report-service` SASLogon **password grant** (`sas.cli`, secretsiz) kullanıyor.
- **RLS grup bazlı:** Viya'da kullanıcılar **il / ilçe / genel müdürlük** gruplarına ayrılmış;
  datalar bu alanlara göre filtreleniyor. Yani kullanıcı kendi kimliğiyle doğrulandığında
  Viya gruplarını çözüp doğru satırları gösteriyor.
- Raporlar **public değil** — guest erişim YOK.
- Portal domain'i: **bys ile aynı üst-domain'de bir alt-domain olabilir** (örn.
  `portal.meb.gov.tr`). Bu çerez paylaşımı için önemli (bkz. §6).

---

## 3. Kaynak dokümanlar

1. **"SSO and iFrame with SAS Viya4.docx"** (kullanıcının masaüstünde) — SSO modelleri + iframe önkoşulları.
2. **SAS Paper 2145-2018** "Integrating SAS Analytics into Your Web Page"
   `https://support.sas.com/resources/papers/proceedings18/2145-2018.pdf`
   - Gömme yöntemleri: REST API, **Visual Analytics SDK (va-report-component / sas-report)**,
     **iframe**, rapor render.
   - **iframe URL kalıbı:**
     `https://{server}/reports/view?reportUri={path}&sectionIndex={n}&appSwitcherEnabled={bool}&reportViewOnly={bool}`
   - Auth: guest access, mevcut oturum/çerez ile session yönetimi, cross-domain için çerez yayılımı.

---

## 4. SSO / AD FS / SAML — kısa sözlük (kullanıcı için netleştirildi)

- **AD (Active Directory):** Kullanıcı/grup/şifre rehberi. Tek başına web SSO sağlamaz.
- **IdP (Identity Provider):** Kimliği doğrulayıp uygulamaya "kefil olan" sistem. **AD FS**,
  Microsoft'un IdP'si; AD'nin önünde durur.
- **SAML:** IdP ↔ uygulama arasında "bu kullanıcı doğrulandı, kimliği şu" mesajının standardı.
  (OIDC = modern alternatifi.)
- **AD FS SAML akışı:**
  `Kullanıcı → Viya → AD FS'e yönlendirme → AD FS şifreyi AD'ye sorar → imzalı SAML → Viya güvenir → giriş`
- Viya, SAML sonrası **kullanıcıyı + gruplarını (LDAP ile AD'den)** çözer → **RLS bu sayede işler.**
- On-prem için **önerilen yol: AD + AD FS (SAML).**
- **Bu kurulum altyapı/sistemci işi**, kod değil. Ama canlı gömme bunun üstüne oturur.

---

## 5. KRİTİK teknik ayrım: token vs tarayıcı oturumu (cookie)

Bu, tüm mimariyi belirleyen nokta:

| Yöntem | Ne üretir | Neyi besler | RLS |
|---|---|---|---|
| **Password grant (mevcut backend)** | Bearer **token** | Sunucu-tarafı render → **PDF** | ✅ kullanıcının token'ı |
| **Canlı iframe görüntüleyici** | **Çerez** tabanlı oturum ister | İframe içindeki canlı rapor | ✅ ama çerez şart |

- Canlı görüntüleyici (`/reports/view`) tarayıcıda **çerezle** çalışır.
- Backend'deki bearer token **iframe'e enjekte EDİLEMEZ** (iframe GET'ine Authorization header konmaz).
- Sonuç:
  - **PDF** → password grant ile tamam, RLS korunur (zaten böyle çalışıyor).
  - **Canlı görüntü** → tarayıcıda **o kullanıcıya ait Viya oturum çerezi** olmalı.

### "Şu anki gibi kimlik gir → tıkla → canlı gör" nasıl olur?
Kullanıcı kimliğini girince giriş, **tarayıcıyı Viya'ya** karşı da doğrulamalı:
```
Kimlik gir → tarayıcı Viya SASLogon'a doğrulanır → Viya çerezi açar (gruplar dahil)
   → portal rapor listesi → tıkla → <iframe .../reports/view?reportUri=..> CANLI
   → Viya kullanıcının il/ilçe/GM grubuna göre RLS uygular ✅
```
UX birebir aynı kalır; sadece perde arkasında **Viya tarayıcı oturumu** da oluşur.

### RLS'in elediği yollar
- ❌ Guest access (herkes aynı kimlik → RLS çöker)
- ❌ Tek paylaşımlı servis hesabıyla proxy (herkes o hesabın satırlarını görür)
- ✅ Sadece **son kullanıcının kendi kimliğini uçtan uca taşıyan** yöntemler

---

## 6. Önkoşullar / engeller (canlı taraf için)

1. **Embedding izni:** Viya iframe'i varsayılan engeller (`X-Frame-Options`, CSP `frame-ancestors`).
   Portal domain'i **ingress (NGINX) + SAS Logon** katmanında allowlist'lenmeli. (Yönetici işi.)
   - Olmazsa iframe "refused to connect" / boş gelir → ilk doğrulanacak şey bu.
2. **Çerez (SameSite / third-party):** Portal farklı domain'deyse tarayıcı Viya çerezini bloklayabilir.
   → **Portal'ı `.meb.gov.tr` alt-domain'ine koymak** (örn. `portal.meb.gov.tr`) bunu büyük
   ölçüde çözer (çerez `.meb.gov.tr` altında paylaşılır).
3. **SAML login iframe içinde kırılır:** AD FS giriş sayfası genelde `X-Frame-Options: DENY` döner.
   İlk giriş **üst pencerede** olmalı, sonra iframe authenticated yüklenir.
4. **HTTPS** zorunlu.

---

## 7. Mimari (öneri)

```
Portal sayfası (yeni — sasssoiframe)
 ├─ Giriş: kullanıcı kendi Viya kimliğiyle (SSO ideal; yoksa Viya'ya doğrudan login)
 ├─ Rapor kataloğu        ← REST: GET /reports/reports (mevcut servisteki mantık)
 ├─ Tıkla → CANLI:  <iframe .../reports/view?reportUri=..&sectionIndex=..&reportViewOnly=true>
 │        (veya SAS VA SDK / sas-report web component — daha temiz)
 │        └─ section sekmeleri ← rapor /content'ten Section listesi
 └─ "PDF İndir"           ← mevcut viya-report-service (RLS-korumalı, kullanıcı token'ı)
```

İki katman birbirini tamamlar: **canlı = günlük kullanım**, **PDF = arşiv/baskı**.

### Auth seçenekleri
- **A) SSO (AD FS SAML) — asıl hedef:** Tek giriş, sorunsuz, RLS otomatik. Altyapı kurulumu gerekir.
- **B) SSO yokken ara çözüm:** Kullanıcı tarayıcıda Viya'ya kendi kimliğiyle bir kez login →
  iframe o oturumu kullanır → RLS korunur. Tek-giriş konforu yok ama PoC için yeterli.
- **C) Tek girişle hem canlı hem PDF:** Tarayıcı Viya oturumundan authorization-code akışıyla
  backend token'ı da alınır → PDF de aynı girişle. Viya'da authorization-code OAuth client kaydı gerekir (yönetici).

---

## 8. Bonus avantaj: canlı gömme eski iki sorunu çözüyor

`viya-report-service`'te takıldığımız iki şey, canlı gömmede kendiliğinden çözülür çünkü
render **kullanıcının kendi tarayıcı oturumunda** olur:
- **WYSIWYG:** Rapor ekrandaki gibi, interaktif (PDF'in akıtma/obje-başına-sayfa derdi yok).
- **CASUSER veri sorunu:** Kullanıcının oturumuna yüklü tablolar görünür (arka plan servis
  oturumu sorunu yaşanmaz). (Bkz. `../viya-report-service/GELISTIRME-NOTLARI.md` §5.)

---

## 9. Açık sorular / kararlar (sıradaki oturum için)

1. **Portal domain'i:** `.meb.gov.tr` alt-domain'i mi olacak (çerez için kritik), yoksa tamamen ayrı mı?
2. **SSO (AD FS) kurulacak mı, ne zaman?** "Otomatik + RLS + canlı" üçlüsü ancak SSO ile.
   Yoksa ara çözüm B ile gideriz.
3. **Görüntüleyici path doğrulaması:** Bu kurulumda `/reports/view` mi, yoksa
   `/SASVisualAnalyticsViewer/...` mı? (Token'la hızlı teyit edilebilir.)
4. **Embedding (CSP/X-Frame) açık mı?** Bir test sayfasıyla hemen anlaşılır; kapalıysa ingress allowlist gerekir.
5. **SDK mi düz iframe mi?** SAS VA SDK auth/section/postMessage için daha temiz; iframe en hızlı PoC.

---

## 10. Sıradaki somut adımlar

1. **Doğrulama (kod değil):** kullanıcı token'ıyla görüntüleyici URL path'ini ve embedding
   davranışını teyit et.
2. **PoC test sayfası:** basit HTML + bir rapor iframe'i; tarayıcıda Viya oturumu varken
   raporun gömülüp gömülmediğini ve RLS'in (kendi il/ilçe satırları) göründüğünü canlı gör.
3. CSP/çerez engeli çıkarsa → ingress allowlist + alt-domain kararı (yönetici ile).
4. Çalışınca → portal'ı kur: rapor listesi + canlı iframe + section sekmeleri + "PDF indir".
5. Paralelde SSO (AD FS SAML) yol haritası — altyapı ekibiyle.
