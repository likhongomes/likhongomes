---
layout: "project"
order: 6
title: "Offline-first product catalog"
label: "Enterprise / 06"
category: "mobile"
summary: "Enterprise iPadOS application for product demonstrations and client notes at trade shows."
technologies: [Swift, UIKit, GRDB, SQLite, URLSession, REST APIs, PencilKit]
workflow:
  mermaid: |
    %%{init: {"theme":"base","themeVariables":{"primaryColor":"#002849","primaryTextColor":"#99cfff","primaryBorderColor":"#1b3c56","lineColor":"#aaa","edgeLabelBackground":"#00111e","fontFamily":"Arial"},"flowchart":{"htmlLabels":true,"curve":"bumpY","nodeSpacing":40,"rankSpacing":44}}}%%
    flowchart TD
        Server("Remote Server") <--> API("URLSession / REST API")
        API <--> Sync("Data Synchronization")
        Sync <--> DB[("GRDB / SQLite")]
        DB --> UI("Product Catalog UI")

        Spacer[" "] ~~~ Pencil("Apple Pencil")
        Pencil --> Layer("Annotation Layer")
        Layer <--> Notes[("Saved Annotations")]
        Notes ~~~ UI
        Layer -. Overlay .-> UI

        style Spacer fill:none,stroke:none
        classDef component fill:#002849,stroke:#1b3c56,color:#99cfff
        class Server,API,Sync,DB,UI,Pencil,Layer,Notes component
---

## The project

- Developed an enterprise iPadOS product catalog application for trade shows and conferences, enabling sales representatives to showcase products and capture client feedback.
- Designed and implemented the user interface and navigation programmatically using Swift and UIKit.
- Built an offline-first data architecture using GRDB (SQLite) for local persistence and URLSession for REST API integration, automatically synchronizing data upon network reconnection.
- Integrated Apple Pencil support through a non-destructive annotation layer, allowing users to save and revisit handwritten notes over product information without modifying the underlying product records.
