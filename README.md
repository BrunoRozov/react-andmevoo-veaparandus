# Reacti andmevoo veaparandus

Väike Reacti + Vite'i kursuste kataloog. Rakendus sisaldab tahtlikult mitut andmete edastamise ja oleku haldamise viga. Eesmärk on vead üles leida, põhjendada ja parandada. Ära kirjuta rakendust nullist ümber.

## Käivitamine

Vajalik on Node.js.

```bash
npm install
npm run dev
```

Ava terminalis kuvatud kohalik aadress.

## Ülesanne

Uuri kõigepealt rakenduse failistruktuuri ja komponentide omavahelisi seoseid. Seejärel leia ja paranda vead.

### 1. Props

- Kursusekaart peab kuvama kursuse nimetuse, kategooria, kestuse ja taseme.
- Uuri, milliseid props'e CourseList edastab ja milliseid CourseCard vastu võtab.
- Leia, miks osa kursuse andmeid ei ilmu õigesti.
- Paranda andmete edastamine nii, et kõik kursusekaardid kuvaksid õiged andmed.

### 2. useState

- Otsinguväli peab filtreerima kursusi nime järgi.
- Kategooria valimine peab filtreerima kursusi kategooria järgi.
- Otsing ja kategooriafilter peavad töötama samaaegselt.
- Nupp „Ainult lemmikud” peab kuvama ainult lemmikuks märgitud kursusi.
- Uuri, millised olekud on loodud ja millised kasutajategevused neid muudavad.

### 3. useContext

- Päises kuvatav lemmikute arv peab vastama kursusekaartidel valitud lemmikutele.
- Kursusekaardil lemmikuks märkimine ja eemaldamine peab muutma sama ühist lemmikute nimekirja.
- Uuri, kus asub FavoritesProvider ning millised komponendid kasutavad FavoritesContext'i.
- Paranda Provider'i paigutus või konteksti kasutamine nii, et kõik vajalikud komponendid kasutaksid sama konteksti väärtust.

### 4. Rakenduse struktuur

- Uuri üle rakenduse failide ning komponentide struktuur.
- Rakenda kõik parandused/muudatused, mida teeksid.

### 5. Kontroll ja selgitus

Testi vähemalt järgmisi olukordi:
1. Otsi kursust nime osa järgi.
2. Vali kategooria ja kasuta samal ajal otsingut.
3. Lisa kaks kursust lemmikuks.
4. Eemalda üks kursus lemmikutest.
5. Ava ainult lemmikkursuste vaade.
6. Kontrolli, kas päises kuvatav lemmikute arv muutub õigesti.

Esita parandatud projekt, kus README.md failis asub põhjalik selgitus iga leitud vea kohta:
- millises failis viga asus;
- milles probleem seisnes;
- miks see põhjustas vale tulemuse;
- kuidas vea parandasid.

Ole valmis näitama koodis props'ide liikumist, oleku loomist ja muutmist ning Context'i Provider'i ja kasutamist.

Rakendus on meelega vigane. Kõik vead ei pruugi olla ühes failis ning mõned vead mõjutavad teineteist. Kontrolli rakendust pärast iga parandust uuesti.
