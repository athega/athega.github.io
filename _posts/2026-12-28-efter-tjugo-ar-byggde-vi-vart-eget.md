---
title: "Efter tjugo år med samma system byggde vi vårt eget"
date: 2026-12-28
draft: false
description: "Om varför vi lämnade vårt gamla tidrapporteringssystem och byggde ett eget tillsammans med hundra procent AI-utveckling."
tags:
  - blogg
  - AI
  - arbetssatt
last_updated_by: chrille
image_url: /assets/blog/2026-12-28-efter-tjugo-ar-byggde-vi-vart-eget/huvudbild.webp
assets_path: /assets/blog/2026-12-28-efter-tjugo-ar-byggde-vi-vart-eget
---

![Ett klassiskt gammalt stämpelur i metall bredvid ett avskalat modernt objekt i aluminium och elfenbensvitt med en orange detalj.]({{ image_url }})

I nästan tjugo år använde vi samma system för tidrapportering och fakturering.

Det fungerade. Med åren vänjer man sig vid skavet. Man klickar lite extra, hoppar över funktioner som är gjorda för helt andra bolag och fixar det sista vid sidan om när fakturaunderlagen ska ihop i slutet av månaden.

Att vi stannade kvar så länge var helt rimligt. Att bygga egna system för intern administration har länge varit en dålig idé. Det tar månader av utvecklingstid, kräver löpande underhåll och stjäl fokus från kunderna. Man anpassar sig efter verktyget istället.

Men förutsättningarna för att bygga mjukvara ser annorlunda ut idag.

## Varför vi började bygga

När vi på Athega började jobba med [AI som primär arbetsmetod](/blogg/2026/01/25/ai-som-primar-arbetsmetod/) dök frågan upp ganska naturligt. Om det nu går att ta sig från idé till fungerande kod på dagar istället för månader, varför sitter vi kvar i ett system som bara passar oss halvbra?

Vi började utan kravspecifikation. Istället frågade vi oss hur tidrapportering och fakturaunderlag skulle fungera om vi utgick helt från hur ett mindre konsultbolag faktiskt jobbar.

Svaret blev enkelt. Snabb rapportering av veckans timmar, tydlig koll på kunder, projekt och priser, stöd för både löpande och fast pris och en rak väg till färdiga fakturaunderlag utan extra kalkylark.

## Hur vi jobbade tillsammans

Systemet fick namnet [Debbido](https://debbido.com) och är byggt med hundra procent AI-utveckling. All kod är skriven av agenter.

Det betyder förstås att vi fortfarande behövde vara väldigt närvarande, bara på ett annat sätt. Agenterna stod för tempo, implementation, refaktorering och tester. Vi stod för domänförståelsen, riktningen och omdömet.

Det som gjorde störst skillnad var att alla på bolaget var användare av det vi byggde. Avståndet mellan att märka något som skaver i vardagen och att faktiskt ändra på det försvann nästan helt.

Vi jobbade i korta loopar. Någon reagerade på ett flöde som kändes trögt, ett specialfall kring ett projekt eller hur fakturerad tid borde låsas. En stund senare fanns det en ny version att klicka i och tycka till om. Blev det inte bra slängde vi det utan prestige och provade igen.

> När det blir billigt att prova slutar man kompromissa av vana.

Eftersom det alltid fanns något verkligt framför oss att reagera på kunde fler än utvecklarna vara med och forma verktyget. Diskussionerna handlade om det vi såg på skärmen, inte om hur vi trodde att något borde fungera.

## AI i fokus även i användningen

När vi ändå byggde från grunden ville vi tänka nytt kring hur tidrapportering faktiskt går till.

Ibland är en vanlig, snabb veckovy precis vad man vill ha. Andra gånger sitter man redan i ett samtal med sin AI-assistent och vet vad man jobbat med under dagen eller veckan.

Därför har Debbido stöd för MCP från start. Det går att koppla tjänsten till verktyg som Claude eller ChatGPT och berätta med vanlig text vad man har gjort. Assistenten tar fram ett förslag på hur tiden ska föras in, och man granskar och godkänner innan något sparas.

![Ada granskar en orange tidsbricka innan hon sätter den på plats i veckans tidrapport.]({{ assets_path }}/ada-granskar-tidrapport.webp)
*AI föreslår hur tiden ska fördelas. Du avgör om det stämmer.*

Principen är densamma som när vi bygger: låt AI ta hand om det repetitiva, men behåll kontrollen innan något blir skarpt.

## Skarp drift på riktigt

Det är stor skillnad på en snabb prototyp och ett system som ett bolag faktiskt drivs på. Vi flyttade över vår egen historik med kunder, projekt, timmar och gamla fakturor och kör nu vår vardag i Debbido.

Då räcker det inte att bara vibea sig fram. Kvalitet måste byggas in i arbetssättet med automatiska tester, spärrar mot dubbeldebitering, låsning av fakturerad tid och granskning i flera led.

Samma sak gällde drift och integritet. När man hanterar både sin egen och sina kunders data finns det inga genvägar. För oss var det självklart från början att tjänsten skulle hostas i Europa och byggas med fullt GDPR-stöd från grunden, så att vi har full kontroll över var datan ligger och hur den hanteras.

## Öppet för fler

Vi byggde Debbido för att passa oss och företag som jobbar ungefär som vi. Längs vägen blev det tydligt att behoven knappast är unika för Athega. Många mindre konsultbolag lever med samma skav i sina gamla verktyg, samtidigt som AI redan blivit en vanlig del av arbetsdagen.

Så vi valde att göra tjänsten tillgänglig för andra också. För den som är nyfiken finns den på [debbido.com](https://debbido.com).

För egen del har projektet framför allt visat hur mycket gränsen har flyttats för vad som är värt att bygga själv. Ibland är det enklaste sättet att få verktyg som passar hur man faktiskt arbetar helt enkelt att bygga dem.

/ [Chrille](/chrille/)
