# SO-case: Machine learning med k-nearest neighbour

Programmering B og Matematik A · 2.g HTX · individuel opgave

**Demoer:** [Data cleaner](https://simmoe.github.io/so-case-ml/01_data_cleaner/) · [KNN start](https://simmoe.github.io/so-case-ml/02_knn_start/) · [KNN færdig](https://simmoe.github.io/so-case-ml/03_knn_faerdig/) · [K-means](https://simmoe.github.io/so-case-ml/04_k_means/)

I dette forløb undersøger vi, hvordan en computer kan lære at sortere data, som den aldrig har set før, ved at kigge på data, den allerede kender. I vælger selv et datasæt, bygger en model i JavaScript, der forudsiger en kategori, og undersøger med matematik, hvor meget I kan stole på den.

Forløbet handler om klassifikation: k-nearest neighbour (KNN) til data med labels og k-means til data uden labels.

| Mappe | Hvad den er | Demo |
|---|---|---|
| [`01_data_cleaner`](01_data_cleaner) | Læser en CSV-fil og laver rene rækker med to tal og en label | [Åbn](https://simmoe.github.io/so-case-ml/01_data_cleaner/) |
| [`02_knn_start`](02_knn_start) | Data og punktdiagram virker. Algoritmen skriver I selv | [Åbn](https://simmoe.github.io/so-case-ml/02_knn_start/) |
| [`03_knn_faerdig`](03_knn_faerdig) | Færdig KNN med sliders, valg af k og resultat | [Åbn](https://simmoe.github.io/so-case-ml/03_knn_faerdig/) |
| [`04_k_means`](04_k_means) | K-means clustering til data uden labels | [Åbn](https://simmoe.github.io/so-case-ml/04_k_means/) |

Alle mapper er vanilla JavaScript med p5.js. KNN tegner grafen med Chart.js.

---

## 1. Supervised og unsupervised learning

En model, der lærer af eksempler med det rigtige svar, kaldes **supervised**. En model, der selv skal finde grupper i data uden svar, kaldes **unsupervised**.

| | Data | Spørgsmål | Algoritme |
|---|---|---|---|
| Supervised | Hver række har en label (fx art, risiko, type) | Hvilken label har et nyt punkt? | k-nearest neighbour |
| Unsupervised | Ingen labels | Hvilke grupper findes der i data? | k-means |

Jeres valg af algoritme skal kunne begrundes ud fra jeres data. Har datasættet en kolonne med det, I vil forudsige, er det supervised.

## 2. Find og rens et datasæt

I skal finde et datasæt med mindst to talkolonner og (til KNN) én kolonne med en kategori.

**Trin**

1. Find et datasæt som CSV, fx på [Kaggle Datasets](https://www.kaggle.com/datasets) eller [UCI Machine Learning Repository](https://archive.ics.uci.edu/).
2. Læg filen i `01_data_cleaner/assets`, og skriv filnavnet i `filename` øverst i `index.js`.
3. Åbn siden og konsollen. Konsollen viser kolonnernes navne.
4. Skriv de to talkolonner i `colX` og `colY` og kategorien i `colLabel`.
5. Genindlæs. Konsollen viser nu de rene rækker.

Det sker i koden:

```js
let processedData = table.rows.map(row => {
    return {
        [colX]: Number(row.get(colX)),
        [colY]: Number(row.get(colY)),
        label: row.get(colLabel)
    }
})
.filter(item => !isNaN(item[colX]) && !isNaN(item[colY]) && item.label !== "")
```

`map` laver en ny liste med kun de kolonner, I skal bruge. Alt i en CSV-fil er tekst, så `Number()` gør tallene til tal. `filter` smider rækker væk, hvor et tal mangler (`NaN`) eller labelen er tom.

**Krav:** to talkolonner og én label, som giver mening sammen. Mindst 100 rene rækker.

**Tips:** Er kategorien et tal med mange forskellige værdier (fx en pris eller en alder), er det ikke en kategori. Del den op i grupper (lav, middel, høj), eller vælg en anden kolonne.

## 3. Data som punktdiagram

Åbn `02_knn_start`, og skift filnavn og kolonner øverst i `index.js` til jeres eget datasæt. Trin 1–4 virker allerede: data bliver læst, renset og tegnet som et punktdiagram med én farve pr. label.

Kig på diagrammet, før I bygger modellen. Ligger farverne i hver sin klump, har modellen noget at arbejde med. Ligger de oven i hinanden, bliver det svært at gætte rigtigt, uanset algoritme. Det er en vigtig iagttagelse til opgavens analyse.

## 4. Algoritmen k-nearest neighbour

KNN gætter labelen på et nyt punkt ved at spørge de *k* nærmeste punkter, hvilken label de har. Flertallet vinder.

**Trin** (i `classifyUnknown()` i `02_knn_start/index.js`)

1. **Afstand.** Beregn afstanden fra gættet til hvert punkt, og gem den i `p.distance`.
2. **Sortér.** Sortér data, så den mindste afstand står først.
3. **Naboer.** Tag de første `k` punkter med `slice(0, k)`.
4. **Stem.** Tæl, hvor mange naboer der har hver label.
5. **Vinder.** Find den label med flest stemmer.

Afstanden er Pythagoras i planen:

$$d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$$

```js
data = data.map(p => {
    p.distance = dist(inputX, inputY, p.x, p.y)
    return p
})
data.sort((a, b) => a.distance - b.distance)
var neighbors = data.slice(0, k)
```

Stemmerne tælles i et objekt, hvor hver label er en nøgle:

```js
var votes = {}
neighbors.map(n => {
    if (votes[n.label] === undefined) {
        votes[n.label] = 0
    }
    votes[n.label] = votes[n.label] + 1
})
```

**Krav:** jeres model gætter en label, når man trykker GÆT, og I kan ændre *k* med slideren.

**Tips:** Brug et ulige *k*, så to labels ikke kan stå lige. Sidder I fast, ligger den færdige løsning i `03_knn_faerdig`. Læs den efter, I selv har prøvet.

## 5. Test af modellen

En model er kun interessant, hvis vi ved, hvor ofte den har ret. Det finder I ud af ved at gemme nogle rækker væk, gætte deres label og tælle, hvor mange gange modellen rammer.

**Trin**

1. Bland data, og del dem i et **træningssæt** (80 %) og et **testsæt** (20 %).
2. Gæt labelen for hvert punkt i testsættet ud fra træningssættet.
3. Beregn **nøjagtigheden**: antal rigtige gæt divideret med antal gæt.
4. Gentag med forskellige værdier af *k*, og skriv resultaterne i en tabel.

```js
function predict(trainSet, x, y, k) {
    var neighbors = trainSet
        .map(p => ({ label: p.label, distance: dist(x, y, p.x, p.y) }))
        .sort((a, b) => a.distance - b.distance)
        .slice(0, k)
    var votes = {}
    neighbors.map(n => votes[n.label] = (votes[n.label] || 0) + 1)
    return Object.keys(votes).reduce((a, b) => votes[a] >= votes[b] ? a : b)
}

function testModel(k) {
    var mixed = shuffle([...data])
    var testCount = Math.floor(mixed.length * 0.2)
    var testSet = mixed.slice(0, testCount)
    var trainSet = mixed.slice(testCount)
    var correct = testSet.filter(t => predict(trainSet, t.x, t.y, k) === t.label).length
    console.log('k =', k, 'nøjagtighed =', correct / testSet.length)
}
```

Læg funktionerne nederst i `index.js`, og kald fx `testModel(5)` i konsollen.

**Krav:** en tabel med nøjagtigheden for mindst tre værdier af *k*.

**Tips:** Har jeres to kolonner meget forskellige skalaer (fx kroner og antal værelser), vil den store skala bestemme afstanden alene. Normalisér hver kolonne til intervallet 0–1, før I måler afstand:

$$x_{norm} = \frac{x - x_{min}}{x_{max} - x_{min}}$$

## 6. K-means til data uden labels

Har jeres data ingen labels, bruger I `04_k_means`. Algoritmen placerer *k* centre tilfældigt og gentager to trin:

1. Hvert punkt hører til det nærmeste center.
2. Hvert center flytter hen til gennemsnittet (tyngdepunktet) af sine punkter.

Når centrene holder op med at flytte sig, har algoritmen fundet sine grupper. Skabelonen henter et eksempeldatasæt fra nettet og bruger de to første talkolonner. Skift `url` og kolonnenumrene øverst i `index.js` til jeres egne data.

**Krav:** I kan forklare, hvad grupperne betyder i jeres data, og hvorfor I har valgt netop det antal grupper.

---

## Opgaven

I skriver en individuel opgave på 6–8 normalsider om jeres egen model.

**Problemformulering og underspørgsmål**

I skriver én problemformulering og 4–6 underspørgsmål. Underspørgsmålene skal dække tre niveauer:

- **Redegør:** machine learning, supervised/unsupervised og jeres algoritme. Det matematiske grundlag: afstand, normalisering, nøjagtighed.
- **Analysér:** jeres datasæt, jeres kode og jeres resultater (punktdiagram, tabel over *k* og nøjagtighed).
- **Diskutér:** hvor meget man kan stole på modellen, hvad data ikke fortæller, og hvad der kunne gøre den bedre.

Problemformuleringen spørger til jeres data, ikke til machine learning i almindelighed.

**Krav til aflevering**

- Opgaven som PDF.
- Koden som link til jeres GitHub-repo og GitHub Pages, eller som zip.
- Kilde til datasættet og til den kode, I bygger videre på, fx klassens repo.
- Kodeeksempler i opgaven er skærmbilleder eller kodeblokke med linjenumre. Koden tæller ikke med i antal anslag, men kommentarer og forklaringer gør.

## Du skal kunne forklare

- Forskellen på supervised og unsupervised learning, og hvorfor I valgte jeres algoritme.
- Hvordan afstanden mellem to datapunkter beregnes, og hvorfor skalaen betyder noget.
- Hvad `map`, `filter`, `sort` og `slice` gør i jeres kode.
- Hvad *k* er, og hvad der sker med resultatet, når *k* bliver større.
- Hvad nøjagtighed er, og hvorfor modellen skal testes på data, den ikke har set.
