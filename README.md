# UK Stream Water Chemistry Dashboard
 
An interactive dashboard exploring long-term stream water chemistry at UK Environmental Change Network (ECN) monitoring sites.
 
![Dashboard showing potassium at sites T06 and T11](image_dash.png)
 
## Features
 
- **Site filter:** compare one or several monitoring sites
- **Parameter selector:** aluminium, calcium, dissolved organic carbon (DOC) or potassium
- **Time series:** average measured value by date, one line per site
 
## Sites
 
| Code | Site | Country |
|---|---|---|
| T02 | Glensaugh | Scotland |
| T04 | Moor House – Upper Teesdale | England |
| T05 | North Wyke | England |
| T06 | Rothamsted | England |
| T07 | Sourhope | Scotland |
| T08 | Wytham | England |
| T11 | Y Wyddfa (Snowdon) | Wales |
| T12 | Cairngorms | Scotland |
 
## Pipeline
 
```mermaid
flowchart LR
    A[ECN CSV data] --> B[Clean and type]
    B --> C[Filter parameters]
    C --> D[Data model]
    D --> E[Power BI dashboard]
```
 
## Example observation
 
In the view above, potassium is consistently higher and more variable at Rothamsted (T06) than at Snowdon (T11), with a sharp isolated spike at T06 in late 2003. The chart alone does not explain the cause.
 
## Limitations
 
- Long straight segments join points across gaps in the data.
- Isolated spikes should be checked against the dataset's supporting information before interpretation.
- The data ends in 2015, so it does not describe current water quality.
 
## Future improvements
 
- Show gaps as breaks in the line
- Add units to the axis for each parameter
- Add monthly or annual trends and a site map
 
## Data source and licence
 
Contains data supplied under the Open Government Licence.
 
Rennie, S. et al. (2017). *UK Environmental Change Network (ECN) stream water chemistry data: 1992-2015.* NERC Environmental Information Data Centre. https://doi.org/10.5285/fd7ca5ef-460a-463c-ad2b-5ad48bb4e22e
 
