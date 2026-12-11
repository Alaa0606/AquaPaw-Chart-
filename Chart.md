# AquaPaw Chart

## Chart – Veckans lärdomar

- Chart används för att presentera information och data i form av diagram.
- Det gör det enklare att förstå, jämföra och analysera olika värden.
- Det finns olika typer av diagram, till exempel stapeldiagram, linjediagram och cirkeldiagram.
- Med hjälp av HTML, CSS och JavaScript kan man skapa och anpassa diagram.
- Under veckan har vi lärt oss grunderna i Chart och hur man använder det för att presentera data på ett tydligt och visuellt sätt.
- Syftet är att dela med oss av våra lärdomar så att nya studenter lättare kan förstå hur Chart fungerar.


## Verktyg och kodstruktur 

Vi har använt oss av följande. 

- HTML : Skapa platsen där diagrammet visas med ett canvas element.
- JavaScript: Skapa diagrammet, lägga in data och bestämma dess utseende. 
- Chart.js: Skapa stapeldiagrammet. 
- Chart.js Annotation Plugin: Skapa ett markerat referensområde i vårat diagram. 
- CSS: Använde vi för att kunna anpassa diagrammets utseende och placering. 


## Kod


Kod för diagrammet

``` javascript
const ctx = document.getElementById("myChart");

const myType = "bar";

const myLabels = ["MÅN", "TIS", "ONS", "TOR", "FRE", "LöR", "SÖN"];

const myValues = [200, 160, 175, 200, 150, 155, 180];

const myChartConfig = {
  type: myType,

  data: {
    labels: myLabels,

    datasets: [{
      label: 'Vattenintag ml',
      data: myValues,
      backgroundColor: '#8D7DBD',
      borderRadius: 4
    }]
  },

  options: {
    plugins: {
      annotation: {
        annotations: {
          referensomrade: {
            type: 'box',
            yMin: 100,
            yMax: 250,
            backgroundColor: 'rgba(0, 107, 104, 0.15)',
            borderColor: '#006B68',
            borderWidth: 1,
            drawTime: 'beforeDatasetsDraw'
          }
        }
      }
    },

    scales: {
      y: {
        min: 0,
        max: 300,
        ticks: {
          stepSize: 50
        }
      }
    }
  }
};
```


## Vårt diagram 

<img width="605" height="603" alt="Diagram" src="https://github.com/user-attachments/assets/ed0ba405-8209-4393-a1d7-dcc17949f4a6" />
