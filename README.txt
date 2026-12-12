புதுமனை புகுவிழா – இலவச இணைய அழைப்பிதழ்
==========================================

கோப்புகள்
--------
index.html – முழு இணையதளம். HTML, CSS, JavaScript அனைத்தும் இதற்குள் உள்ளது.
வெளிப்புற library / paid service / subscription எதுவும் தேவையில்லை.

முதலில் உங்கள் விவரங்களை மாற்றுவது
-----------------------------------
1. index.html-ஐ திறக்கவும்.
2. கீழே உள்ள `const invitation = { ... }` பகுதியைத் தேடவும்.
3. இந்த மதிப்புகளை உங்கள் விவரங்களால் மாற்றவும்:

   familyNames: "குடும்பத்தினர் பெயர்கள்",
   initials: "இனிய\nஇல்லம்",
   date: "தேதி குறிப்பிடவும்",
   time: "நேரம் குறிப்பிடவும்",
   place: "முழு முகவரி",
   hosts: "குடும்பத்தினர்",
   mapUrl: ""

4. mapUrl-ல் Google Maps-இல் கிடைக்கும் பகிர்வு link-ஐ ஒட்டலாம்.
5. கோப்பை சேமிக்கவும். index.html-ஐ browser-ல் திறந்து சோதிக்கவும்.

GitHub Pages-ல் இலவசமாக வெளியிடுவது
------------------------------------
1. https://github.com/ இல் இலவச account உருவாக்கவும் / sign in செய்யவும்.
2. மேல் வலப்புறம் + > New repository தேர்வு செய்யவும்.
3. Repository name: housewarming-invitation
4. Public தேர்வு செய்து Create repository அழுத்தவும்.
5. Add file > Upload files தேர்வு செய்யவும்.
6. இந்த ZIP-இல் உள்ள index.html கோப்பை மட்டும் upload செய்யவும்.
7. Commit changes அழுத்தவும்.
8. Repository-ல் Settings > Pages செல்லவும்.
9. Build and deployment பகுதியில்:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)
10. Save அழுத்தவும்.
11. சில நிமிடங்களில் உங்கள் website link இதுபோல் கிடைக்கும்:
    https://YOUR-USERNAME.github.io/housewarming-invitation/

முக்கியம்
--------
- GitHub Pages static website hosting இலவசம்; custom domain வாங்கினால் மட்டும் அதற்கான கட்டணம் இருக்கலாம்.
- Public repository-ல் உள்ள website code யாரும் பார்க்க முடியும். வீட்டின் முகவரி / தொலைபேசி எண் போன்ற தனிப்பட்ட விவரங்களைப் பொதுவில் பகிர்வதற்கு முன் கவனமாக முடிவு செய்யவும்.
- GitHub Pages deploy ஆன பிறகு Settings > Pages பகுதியில் website link தெரியும்.
- மாற்றம் செய்தால் index.html-ஐ மீண்டும் upload செய்து commit செய்யவும்.

குறிப்பு: இணையதளம் முழுவதும் Tamil text-ஐ ஆதரிக்கும். உங்கள் browser-ல் Tamil font இல்லாவிட்டால் சாதனத்தின் default Tamil font பயன்படுத்தப்படும்.
