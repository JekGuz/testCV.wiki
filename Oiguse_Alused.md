## 1. Importimine
***

`import json`

Importib json-mooduli, mida kasutatakse andmete salvestamiseks JSON-formaadis.

## 2. Andmete sisestamine kasutajalt

***

`company_name = input("Sisesta oma ettevõtte nimi: ")`

Küsib kasutajalt ettevõtte nime ja salvestab selle muutujasse company_name.

`while True:
    contact_email = input("Sisesta oma isiklik email address: ")
    if "@" in contact_email and "." in contact_email.split("@")[-1]:
        break
    print("Viga: Palun sisesta korrektne email!")`

Küsib kasutajalt e-posti aadressi ja kontrollib, kas see sisaldab @ ja vähemalt ühte punkti (.) pärast @.
Kui sisestus ei vasta nõuetele, palutakse kasutajal uuesti sisestada.

`data_collection_type = input("Millised andmed salvestame: ")
data_usege = input("Kuidas andmed kasutatakse: ")
data_storage_limit = input("Kui kaua andem salvestatakse: ")
cookie = input("Kas te olite nõus, et ankeet salvestatud cookie jah/ei: ")`

Küsib kasutajalt erinevaid andmekaitsega seotud küsimusi, näiteks milliseid andmeid kogutakse, kuidas neid kasutatakse, kui kaua salvestatakse ja kas küpsised on lubatud.

## 3. Privaatsuspoliitika andmete salvestamine JSON-faili
***

`privacy_data = {
    "company_name": company_name,
    "contact_email": contact_email,
    "data_collection_type": data_collection_type,
    "data_usege": data_usege,
    "data_storage_limit": data_storage_limit,
    "cookie": cookie
}`

Loob sõnastiku (dictionary) privacy_data, mis sisaldab kõiki kasutaja sisestatud väärtusi.

`with open("privacy_template.json", "w", encoding="utf-8") as file:
    json.dump(privacy_data, file, indent=4)
print("Kõik on salvestatud")`

Avab või loob faili privacy_template.json kirjutamisrežiimis ("w") ja salvestab andmed JSON-formaadis.
indent=4 muudab JSON-faili loetavamaks.

## 4. HTML-malli loomine ja täitmine
***

`html_temlate = """
<!DOCTYPE html>
<html>
<head>
<title> Privaasuspooliitika </title>
</head>
<body>
    <h1> Poliitika pühendanud ettevõttele - {company_name} </h1>
    <p> Kontakt: {contact_email} </p>
    <h2> Millised andmed kogume?</h2>
    <p> {data_collection_type} </p>
    <h2> Kuidas andmed kasutatakse</h2>
    <p> {data_usege} </p>
    <h2> Kui kaua andem salvestatakse</h2>
    <p> {data_storage_limit} </p>
    <h2> Te olite nõus te me saalvestame cookie</h2>
    <p> {cookie} </p>
</body>
</html>
"""`

Loob HTML-malli (html_template), kus {} sulgudes olevad kohad täidetakse kasutaja andmetega.

`privacy_policy = html_temlate.format(**privacy_data)`

Asendab mallis {} märgitud kohad privacy_data sõnastikus olevate väärtustega.

## 5. HTML-faili loomine ja salvestamine
***

`with open("privacy_template.html", "w", encoding="utf-8") as file:
    file.write(privacy_policy)`

Avab või loob privacy_template.html ja kirjutab sinna täidetud HTML-malli.

`print("html fail ole genereeritud edukalt")`

Väljastab teate, et HTML-fail on edukalt loodud.

**See programm kogub privaatsuspoliitika andmeid, salvestab need JSON-faili ja genereerib neist automaatselt HTML-lehe. 🚀**