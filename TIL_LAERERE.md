# Til lærere: sådan kørte forløbet i foråret 2026

Forløbet blev kørt i 2.T (HTX) som SO-case mellem Programmering B og Matematik A. Teksten her er rekonstrueret ud fra koden, holdets problemformuleringer og beskeder mellem lærerne. Datoer og omfang er cirka.

## Forløbet i tid

| Hvornår | Hvad |
|---|---|
| Start februar | Fælles introdag: machine learning og supervised/unsupervised. Matematiklæreren havde slides om ML og matematikken bag. Eleverne begynder at lede efter datasæt. |
| Start februar | Data cleaner kodet live i klassen (`01_data_cleaner`). |
| Midt i februar | KNN kodet live i klassen: punktdiagram, afstand, sortering, stemmer (`02_knn_start` → `03_knn_faerdig`). |
| Februar | Eleverne skriver problemformulering og underspørgsmål i et fælles dokument. Lærerne giver feedback. |
| Start marts | Aflevering af den individuelle opgave (6–8 sider). |
| Efter påske | Fælles feedback fra begge lærere og én samlet karakter. |

## Hvad der skete undervejs

- **De fleste valgte KNN.** Ca. 20 problemformuleringer, kun én valgte k-means. Næsten alle satte "supervised", også dem, der beskrev clustering.
- **Mange gik efter regression uden at vide det.** Flere ville forudsige et tal (rating, spilletid, levealder, højde) med KNN-klassifikation. Det fanges bedst ved godkendelsen af problemformuleringen: del tallet op i kategorier, eller gør regression til et eksplicit valg.
- **Redegørelsen fyldte for meget.** Mange underspørgsmål begyndte med "Hvad er machine learning?" og "Hvad er supervised/unsupervised?". Opgaveteksten i README'en kræver nu, at problemformuleringen spørger til elevens egne data.
- **Test og nøjagtighed manglede i koden.** Den kode, vi brugte i klassen, kunne gætte, men ikke måle, hvor ofte den havde ret. Det spurgte flere elever selv om. Afsnit 5 i README'en (træning/test og nøjagtighed) er ny.
- **Skalering.** Skabelonen måler afstand på rå værdier. Det er fint til de eksempeldatasæt, der ligger i mappen, men ikke til data med meget forskellige skalaer. Normalisering står nu i README'en som tip og hører naturligt til i matematikdelen.
- **Filformater.** Der var problemer med afleveringer i Word-format og odt. Bed om PDF.

## Hvad der er ryddet op

Koden lå i Programmering B-repoet i fire mapper med navne, der begyndte med "ML", og i en ekstra mappe, der blev kodet live i klassen. Her er kun de nødvendige mapper med:

- `01_data_cleaner`: den rensede udgave af data cleaneren.
- `02_knn_start`: den færdige skabelon, hvor selve algoritmen (afstand, sortering, stemmer) er fjernet, så eleverne skriver den selv.
- `03_knn_faerdig`: løsningen.
- `04_k_means`: k-means med et eksempeldatasæt hentet fra nettet. Videofilerne fra den oprindelige mappe blev ikke brugt og er ikke med.

## Matematikdelen

Afstandsformlen, normalisering, tyngdepunkt (k-means) og nøjagtighed er de steder, hvor koden og matematikken mødes. Resten af matematikken (fx modeller og diskret matematik) aftales med matematiklæreren.
