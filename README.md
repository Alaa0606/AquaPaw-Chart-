# AquaPaw Chart

## Syfte  

Syftet med diagrammet är att ge användaren en tydligöversikt över husdjurets vattenintag under en vecka. Användaren kan enkelt se och jämföra hur mycket vatten husdjuret dricker varje dag. 



## Verktyg och kodstruktur 

Vi har använt oss av följande. 

- HTML : För att skpa platsen där diagrammet visas med ett canvas event.
- JavaScript: För att skapa diagrammet, lägga in data och bestämma dess utseende. 
- Chart.js: JavaScript bibliotek som användes för att skapa stapeldiagrammet. 
Chart.js Annotation Plugin: Användes för att skapa ett markerat referensområde i vårat diagram. 
- CSS: Använde vi för att kunna anpassa diagrammets utseende och placering. 



## Kod



Kod för diagrammet

```javascript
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
