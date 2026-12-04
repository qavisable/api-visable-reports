# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/tests/requests/qdr-popup-cr.spec.ts >> QDR popup — QDR-FU-CR >> 1251 — switching reason keeps form stable
- Location: ui/tests/requests/qdr-popup-cr.spec.ts:210:7

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('button', { name: /Nachricht senden|Send message/i })
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('button', { name: /Nachricht senden|Send message/i }) with timeout 15000ms
  - waiting for getByRole('button', { name: /Nachricht senden|Send message/i })

```

```yaml
- banner:
  - img
  - textbox "Search form":
    - /placeholder: What are you looking for?
    - text: ANYTHERM AG
  - img
  - button "Search"
  - button "Get quotes":
    - img
    - text: Get quotes
  - button "Request Hub":
    - img
    - text: Request Hub
  - link "My company":
    - /url: /en/my-account/company-selection
    - img
    - text: My company
  - link "Messages":
    - /url: /en/conversations
    - img
    - text: Messages
  - button:
    - img
  - button "PA"
  - button "DE"
- list:
  - listitem: Products & services
  - listitem: Suppliers
- link "Relevance":
  - /url: "#"
- list:
  - listitem:
    - link "wer liefert was (wlw) homepage":
      - /url: /en
      - img "wer liefert was (wlw) homepage"
  - listitem:
    - link "Hardware for information and communication technology":
      - /url: /en/showroom-cate/hardware%20for%20information%20and%20communication%20technology-100050
  - listitem: ANYTHERM AG
- img "Deep Search"
- paragraph: Search Process
- button
- heading "Understanding your requirements" [level=3]
- paragraph:
  - text: You're looking for
  - emphasis: ANYTHERM AG
  - text: .
- heading "Reasoning for search strategy" [level=3]
- paragraph: I am thoroughly analyzing product listings, verifying images, descriptions, specs, and supplier credentials.
- heading "Matching products and search keywords" [level=3]
- paragraph:
  - text: We meticulously analyzed market trends, carefully reviewed product offerings, and conducted thorough research to ensure accurate insights into
  - strong: ANYTHERM AG
  - text: "'s business landscape."
- text: Company profile
- checkbox "Verified"
- text: Verified
- checkbox "Responds reliably"
- text: Responds reliably Supplier type
- checkbox "Manufacturer/Producer"
- text: Manufacturer/Producer
- checkbox "Customer-specific manufacturer"
- text: Customer-specific manufacturer
- checkbox "Distributor"
- text: Distributor
- checkbox "Service provider"
- text: Service provider
- checkbox "Wholesaler"
- text: Wholesaler Supplier country
- checkbox "Germany"
- text: Germany
- checkbox "Switzerland"
- text: Switzerland
- checkbox "Austria"
- text: Austria
- checkbox "Italy"
- text: Italy Near me Reset Enter your location
- textbox "Enter your location":
  - /placeholder: City or postal code
- link "Location Use my location":
  - /url: "#"
  - img "Location"
  - text: Use my location
- text: "Radius(km): 10 25 50 75 100 125 250"
- slider [disabled]: "2"
- text: Price range (EUR) Reset
- radio "< 5"
- text: < 5
- radio "5 - 10"
- text: 5 - 10
- radio "≥ 10"
- text: ≥ 10 Minimum
- textbox: "0"
- text: Maximum
- textbox: "1000001"
- text: "- Employees"
- checkbox "1-4"
- text: 1-4
- checkbox "5-9"
- text: 5-9
- checkbox "10-19"
- text: 10-19
- checkbox "20-49"
- text: 20-49
- checkbox "50-99"
- text: 50-99
- link "Agar Agar":
  - /url: /en/company/proagro-gmbh-1917048/products/agar-agar-36111808
  - img "Agar Agar"
- link "Agar Agar":
  - /url: /en/company/proagro-gmbh-1917048/products/agar-agar-36111808
  - heading "Agar Agar" [level=2]
- link "Agar Agar in various qualities Packaging units available upon request...":
  - /url: /en/company/proagro-gmbh-1917048/products/agar-agar-36111808
- link "ProAgro GmbH":
  - /url: /en/company/proagro-gmbh-1917048
- button
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Agitators for various industrial applications Next":
  - /url: /en/company/hennlich-oesterreich-193472/products/ruehrwerke-fuer-verschiedene-industrielle-anwendungen-36353021
  - img "Agitators for various industrial applications"
  - img "Next"
- link "Agitators for various industrial applications":
  - /url: /en/company/hennlich-oesterreich-193472/products/ruehrwerke-fuer-verschiedene-industrielle-anwendungen-36353021
  - heading "Agitators for various industrial applications" [level=2]
- link "Agitators are mechanical systems for the targeted movement of liquids or mixed phases in vessels and reactors. They perform key tasks such as suspendi...":
  - /url: /en/company/hennlich-oesterreich-193472/products/ruehrwerke-fuer-verschiedene-industrielle-anwendungen-36353021
- link "HENNLICH Österreich":
  - /url: /en/company/hennlich-oesterreich-193472
- button
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- 'link "ANYTHERM: heat exchangers, industrial air treatment systems (AHU), exhaust recuperators, flue gas recuperators, pumping stations Next"':
  - /url: /en/company/anytherm-ag-20029187/products/anytherm-waermetauscher-industrielle-luftaubereitungsanlagen-ahu-abgasrekuperatoren-rauchgasrekuperatoren-pumpstation-35827513
  - 'img "ANYTHERM: heat exchangers, industrial air treatment systems (AHU), exhaust recuperators, flue gas recuperators, pumping stations"'
  - img "Next"
- button "Matches 1/1 requirement"
- 'link "ANYTHERM: heat exchangers, industrial air treatment systems (AHU), exhaust recuperators, flue gas recuperators, pumping stations"':
  - /url: /en/company/anytherm-ag-20029187/products/anytherm-waermetauscher-industrielle-luftaubereitungsanlagen-ahu-abgasrekuperatoren-rauchgasrekuperatoren-pumpstation-35827513
  - 'heading "ANYTHERM: heat exchangers, industrial air treatment systems (AHU), exhaust recuperators, flue gas recuperators, pumping stations" [level=2]'
- link "ANYTHERM AG, Switzerland/ Anytherm advises its customers in a solution-oriented, competent, and neutral manner, calculating, designing, and producing...":
  - /url: /en/company/anytherm-ag-20029187/products/anytherm-waermetauscher-industrielle-luftaubereitungsanlagen-ahu-abgasrekuperatoren-rauchgasrekuperatoren-pumpstation-35827513
- link "ANYTHERM AG":
  - /url: /en/company/anytherm-ag-20029187
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Technical consulting and analysis for automation technology, PLC programming, and machine optimization":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/technische-beratung-und-analyse-fuer-automatisierungstechnik-sps-programmierung-und-maschinenoptimierung-38001182
  - img "Technical consulting and analysis for automation technology, PLC programming, and machine optimization"
- link "Technical consulting and analysis for automation technology, PLC programming, and machine optimization":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/technische-beratung-und-analyse-fuer-automatisierungstechnik-sps-programmierung-und-maschinenoptimierung-38001182
  - heading "Technical consulting and analysis for automation technology, PLC programming, and machine optimization" [level=2]
- link "Product Description In-depth analysis as a basis for economic automation solutions LSTec supports companies with technical consulting and a structure...":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/technische-beratung-und-analyse-fuer-automatisierungstechnik-sps-programmierung-und-maschinenoptimierung-38001182
- link "LStec – Laich Steuerungstechnik":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012
- button
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Electronics manufacturing with AI – intelligent automation & data-driven quality assurance for EMS & series production Next":
  - /url: /en/company/pit-deutschland-1761113/products/elektronikfertigung-mit-ki-intelligente-automatisierung-datengetriebene-qualitaetssicherung-fuer-ems-serienproduktion-36293468
  - img "Electronics manufacturing with AI – intelligent automation & data-driven quality assurance for EMS & series production"
  - img "Next"
- link "Electronics manufacturing with AI – intelligent automation & data-driven quality assurance for EMS & series production":
  - /url: /en/company/pit-deutschland-1761113/products/elektronikfertigung-mit-ki-intelligente-automatisierung-datengetriebene-qualitaetssicherung-fuer-ems-serienproduktion-36293468
  - heading "Electronics manufacturing with AI – intelligent automation & data-driven quality assurance for EMS & series production" [level=2]
- link "Our electronics manufacturing with AI support combines industrial precision with artificial intelligence to make manufacturing processes faster, more ...":
  - /url: /en/company/pit-deutschland-1761113/products/elektronikfertigung-mit-ki-intelligente-automatisierung-datengetriebene-qualitaetssicherung-fuer-ems-serienproduktion-36293468
- link "PIT Deutschland":
  - /url: /en/company/pit-deutschland-1761113
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Engineering and automation services for mechanical engineering, testing systems, and PLC programming Next":
  - /url: /en/company/l-p-elektroautomatisations-gmbh-977547/products/engineering-und-automatisierungsdienstleistungen-fuer-maschinenbau-pruefsysteme-und-sps-programmierung-36430962
  - img "Engineering and automation services for mechanical engineering, testing systems, and PLC programming"
  - img "Next"
- link "Engineering and automation services for mechanical engineering, testing systems, and PLC programming":
  - /url: /en/company/l-p-elektroautomatisations-gmbh-977547/products/engineering-und-automatisierungsdienstleistungen-fuer-maschinenbau-pruefsysteme-und-sps-programmierung-36430962
  - heading "Engineering and automation services for mechanical engineering, testing systems, and PLC programming" [level=2]
- link "L & P Elektroautomatisations GmbH offers a comprehensive service portfolio in the fields of automation, mechanical engineering, and electrical enginee...":
  - /url: /en/company/l-p-elektroautomatisations-gmbh-977547/products/engineering-und-automatisierungsdienstleistungen-fuer-maschinenbau-pruefsysteme-und-sps-programmierung-36430962
- link "L &_P Elektroautomatisations GmbH":
  - /url: /en/company/l-p-elektroautomatisations-gmbh-977547
- button
- button
- 'link "MOQ: 1 Flat rate"':
  - /url: /en/company/l-p-elektroautomatisations-gmbh-977547/products/engineering-und-automatisierungsdienstleistungen-fuer-maschinenbau-pruefsysteme-und-sps-programmierung-36430962
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Custom manufacturing of components & systems – tailored solutions for industry & mechanical engineering | DTG Next":
  - /url: /en/company/dtg-gmbh-development-technology-1456930/products/individuelle-anfertigung-von-komponenten-anlagen-massgeschneiderte-loesungen-fuer-industrie-maschinenbau-dtg-36476916
  - img "Custom manufacturing of components & systems – tailored solutions for industry & mechanical engineering | DTG"
  - img "Next"
- link "Custom manufacturing of components & systems – tailored solutions for industry & mechanical engineering | DTG":
  - /url: /en/company/dtg-gmbh-development-technology-1456930/products/individuelle-anfertigung-von-komponenten-anlagen-massgeschneiderte-loesungen-fuer-industrie-maschinenbau-dtg-36476916
  - heading "Custom manufacturing of components & systems – tailored solutions for industry & mechanical engineering | DTG" [level=2]
- link "Custom manufacturing of components and complete systems – tailored solutions developed and produced exactly according to your requirements. DTG GmbH r...":
  - /url: /en/company/dtg-gmbh-development-technology-1456930/products/individuelle-anfertigung-von-komponenten-anlagen-massgeschneiderte-loesungen-fuer-industrie-maschinenbau-dtg-36476916
- link "DTG GmbH Development & Technology":
  - /url: /en/company/dtg-gmbh-development-technology-1456930
- button
- 'link "MOQ: 1 Flat rate"':
  - /url: /en/company/dtg-gmbh-development-technology-1456930/products/individuelle-anfertigung-von-komponenten-anlagen-massgeschneiderte-loesungen-fuer-industrie-maschinenbau-dtg-36476916
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Agitator":
  - /url: /en/company/officine-smac-spa-8026797/products/agitator-14129416
  - img "Agitator"
- link "Agitator":
  - /url: /en/company/officine-smac-spa-8026797/products/agitator-14129416
  - heading "Agitator" [level=2]
- link "Agitator for ceramic inks. Device for automatic stirring of ink tanks, positioned directly on the decoration line near the inkjet digital printer. TA...":
  - /url: /en/company/officine-smac-spa-8026797/products/agitator-14129416
- link "OFFICINE SMAC SPA":
  - /url: /en/company/officine-smac-spa-8026797
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Net Zero Roadmaps / CO2 Neutrality / Decarbonization / CO2-Neutral Energy Supply / Net Zero Roadmaps for Industry Next":
  - /url: /en/company/anytherm-ag-20029187/products/netto-null-fahrplaene-co2-neutralitaet-dekarbonisierung-co2-neutrale-energieversorgung-net-zero-roadmaps-fuer-die-industrie-36006242
  - img "Net Zero Roadmaps / CO2 Neutrality / Decarbonization / CO2-Neutral Energy Supply / Net Zero Roadmaps for Industry"
  - img "Next"
- button "Matches 1/1 requirement"
- link "Net Zero Roadmaps / CO2 Neutrality / Decarbonization / CO2-Neutral Energy Supply / Net Zero Roadmaps for Industry":
  - /url: /en/company/anytherm-ag-20029187/products/netto-null-fahrplaene-co2-neutralitaet-dekarbonisierung-co2-neutrale-energieversorgung-net-zero-roadmaps-fuer-die-industrie-36006242
  - heading "Net Zero Roadmaps / CO2 Neutrality / Decarbonization / CO2-Neutral Energy Supply / Net Zero Roadmaps for Industry" [level=2]
- link "Net Zero Roadmaps / CO2 Neutrality / CO2-Neutral Energy Supply / Net Zero Roadmaps for Industry Net Zero Roadmaps provide companies with a clear visi...":
  - /url: /en/company/anytherm-ag-20029187/products/netto-null-fahrplaene-co2-neutralitaet-dekarbonisierung-co2-neutrale-energieversorgung-net-zero-roadmaps-fuer-die-industrie-36006242
- link "ANYTHERM AG":
  - /url: /en/company/anytherm-ag-20029187
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Control planning for mechanical and plant engineering – individual automation concepts and PLC project planning":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/steuerungsplanung-fuer-maschinenbau-und-anlagenbau-individuelle-automatisierungskonzepte-und-sps-projektierung-38001212
  - img "Control planning for mechanical and plant engineering – individual automation concepts and PLC project planning"
- link "Control planning for mechanical and plant engineering – individual automation concepts and PLC project planning":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/steuerungsplanung-fuer-maschinenbau-und-anlagenbau-individuelle-automatisierungskonzepte-und-sps-projektierung-38001212
  - heading "Control planning for mechanical and plant engineering – individual automation concepts and PLC project planning" [level=2]
- link "Product Description Structured Control Planning for Efficient Automation Solutions LSTec supports machine builders, plant manufacturers, and producti...":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/steuerungsplanung-fuer-maschinenbau-und-anlagenbau-individuelle-automatisierungskonzepte-und-sps-projektierung-38001212
- link "LStec – Laich Steuerungstechnik":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012
- button
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "AnyChat – AI Chat & Live Chat Next":
  - /url: /en/company/newmountainsit-inh-raphael-neuberger-22408813/products/anychat-ki-chat-live-chat-39619808
  - img "AnyChat – AI Chat & Live Chat"
  - img "Next"
- link "AnyChat – AI Chat & Live Chat":
  - /url: /en/company/newmountainsit-inh-raphael-neuberger-22408813/products/anychat-ki-chat-live-chat-39619808
  - heading "AnyChat – AI Chat & Live Chat" [level=2]
- link "from €7.90 net/month – Whitelabel AI chat and live chat for website and shop, GDPR-compliant on EU servers. AnyChat is your AI chatbot for the website...":
  - /url: /en/company/newmountainsit-inh-raphael-neuberger-22408813/products/anychat-ki-chat-live-chat-39619808
- link "Newmountains.IT, Inh. Raphael Neuberger":
  - /url: /en/company/newmountainsit-inh-raphael-neuberger-22408813
- 'link "MOQ: 1 piece"':
  - /url: /en/company/newmountainsit-inh-raphael-neuberger-22408813/products/anychat-ki-chat-live-chat-39619808
- link "7,90 €":
  - /url: /en/company/newmountainsit-inh-raphael-neuberger-22408813/products/anychat-ki-chat-live-chat-39619808
- button "Contact supplier"
- link "IT Infrastructure & Network Technology – Planning, Setup, and Maintenance":
  - /url: /en/company/inntal-handels-und-dienstleistungsgesellschaft-mbh-22375615/products/it-infrastruktur-netzwerktechnik-planung-aufbau-und-wartung-36611389
  - img "IT Infrastructure & Network Technology – Planning, Setup, and Maintenance"
- link "IT Infrastructure & Network Technology – Planning, Setup, and Maintenance":
  - /url: /en/company/inntal-handels-und-dienstleistungsgesellschaft-mbh-22375615/products/it-infrastruktur-netzwerktechnik-planung-aufbau-und-wartung-36611389
  - heading "IT Infrastructure & Network Technology – Planning, Setup, and Maintenance" [level=2]
- link "A stable and secure IT infrastructure is the foundation of your business. We plan, install, and support networks, servers, and the entire IT environme...":
  - /url: /en/company/inntal-handels-und-dienstleistungsgesellschaft-mbh-22375615/products/it-infrastruktur-netzwerktechnik-planung-aufbau-und-wartung-36611389
- link "Inntal Handels- und Dienstleistungsgesellschaft mbH":
  - /url: /en/company/inntal-handels-und-dienstleistungsgesellschaft-mbh-22375615
- 'link "From: 85,00 €"':
  - /url: /en/company/inntal-handels-und-dienstleistungsgesellschaft-mbh-22375615/products/it-infrastruktur-netzwerktechnik-planung-aufbau-und-wartung-36611389
- button "Contact supplier"
- link "On-site IT service for businesses including electrical engineering and network infrastructure Next":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/it-vor-ort-service-fuer-unternehmen-inklusive-elektrotechnik-und-netzwerkinfrastruktur-36366129
  - img "On-site IT service for businesses including electrical engineering and network infrastructure"
  - img "Next"
- link "On-site IT service for businesses including electrical engineering and network infrastructure":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/it-vor-ort-service-fuer-unternehmen-inklusive-elektrotechnik-und-netzwerkinfrastruktur-36366129
  - heading "On-site IT service for businesses including electrical engineering and network infrastructure" [level=2]
- link "As an on-site IT service partner, we support companies with all matters related to IT systems and the associated infrastructure. From setting up new w...":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/it-vor-ort-service-fuer-unternehmen-inklusive-elektrotechnik-und-netzwerkinfrastruktur-36366129
- link "HWS-Informationssysteme GmbH":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625
- 'link "MOQ: 1 hour"':
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/it-vor-ort-service-fuer-unternehmen-inklusive-elektrotechnik-und-netzwerkinfrastruktur-36366129
- link "1,00 - 1.000.000,00 €":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/it-vor-ort-service-fuer-unternehmen-inklusive-elektrotechnik-und-netzwerkinfrastruktur-36366129
- button "Contact supplier"
- link "Full Service Advertising Agency for B2B, Industry, and Technology Next":
  - /url: /en/company/digital-motion-picture-datenverarbeitungs-gmbh-22354243/products/full-service-werbeagentur-fuer-b2b-industrie-und-technologie-36455903
  - img "Full Service Advertising Agency for B2B, Industry, and Technology"
  - img "Next"
- link "Full Service Advertising Agency for B2B, Industry, and Technology":
  - /url: /en/company/digital-motion-picture-datenverarbeitungs-gmbh-22354243/products/full-service-werbeagentur-fuer-b2b-industrie-und-technologie-36455903
  - heading "Full Service Advertising Agency for B2B, Industry, and Technology" [level=2]
- link "We are the advertising agency dmp – an internationally operating B2B full-service agency that is consistently focused on B2B communication for B2B, in...":
  - /url: /en/company/digital-motion-picture-datenverarbeitungs-gmbh-22354243/products/full-service-werbeagentur-fuer-b2b-industrie-und-technologie-36455903
- link "Digital Motion Picture Datenverarbeitungs GmbH":
  - /url: /en/company/digital-motion-picture-datenverarbeitungs-gmbh-22354243
- 'link "From: 400,00 €"':
  - /url: /en/company/digital-motion-picture-datenverarbeitungs-gmbh-22354243/products/full-service-werbeagentur-fuer-b2b-industrie-und-technologie-36455903
- button "Contact supplier"
- link "Industrial Process Equipment / Contract Manufacturing Based on Customer Designs Next":
  - /url: /en/company/anytherm-ag-20029187/products/industrielle-prozessausruestung-auftragsfertigung-basierend-auf-kundenentwuerfen-35827511
  - img "Industrial Process Equipment / Contract Manufacturing Based on Customer Designs"
  - img "Next"
- button "Matches 1/1 requirement"
- link "Industrial Process Equipment / Contract Manufacturing Based on Customer Designs":
  - /url: /en/company/anytherm-ag-20029187/products/industrielle-prozessausruestung-auftragsfertigung-basierend-auf-kundenentwuerfen-35827511
  - heading "Industrial Process Equipment / Contract Manufacturing Based on Customer Designs" [level=2]
- link "Anytherm offers the manufacturing of plant components and process equipment based on customer designs. We benefit from our understanding of the qualit...":
  - /url: /en/company/anytherm-ag-20029187/products/industrielle-prozessausruestung-auftragsfertigung-basierend-auf-kundenentwuerfen-35827511
- link "ANYTHERM AG":
  - /url: /en/company/anytherm-ag-20029187
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "SPS commissioning, plant optimization, and production start-up for automated machines and industrial plants":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/sps-inbetriebnahme-anlagenoptimierung-und-produktionsanlauf-fuer-automatisierte-maschinen-und-industrieanlagen-38000574
  - img "SPS commissioning, plant optimization, and production start-up for automated machines and industrial plants"
- link "SPS commissioning, plant optimization, and production start-up for automated machines and industrial plants":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/sps-inbetriebnahme-anlagenoptimierung-und-produktionsanlauf-fuer-automatisierte-maschinen-und-industrieanlagen-38000574
  - heading "SPS commissioning, plant optimization, and production start-up for automated machines and industrial plants" [level=2]
- link "Product Description Professional SPS Commissioning for a Safe and Efficient Production Start LSTec supports companies in the commissioning of new mac...":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/sps-inbetriebnahme-anlagenoptimierung-und-produktionsanlauf-fuer-automatisierte-maschinen-und-industrieanlagen-38000574
- link "LStec – Laich Steuerungstechnik":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012
- button
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Planning, installation, and maintenance of ventilation, air conditioning, and refrigeration systems for":
  - /url: /en/company/astra-klimatechnik-ag-1070261/products/planung-installation-und-wartung-von-lueftungs-klima-und-kaelteanlagen-fuer-33491722
  - img "Planning, installation, and maintenance of ventilation, air conditioning, and refrigeration systems for"
- link "Planning, installation, and maintenance of ventilation, air conditioning, and refrigeration systems for":
  - /url: /en/company/astra-klimatechnik-ag-1070261/products/planung-installation-und-wartung-von-lueftungs-klima-und-kaelteanlagen-fuer-33491722
  - heading "Planning, installation, and maintenance of ventilation, air conditioning, and refrigeration systems for" [level=2]
- link "- Clean rooms - Laboratory rooms - Production rooms - Office spaces - IT rooms - Sales areas - Storage rooms - Workshops - Hotel rooms - Restaurants -...":
  - /url: /en/company/astra-klimatechnik-ag-1070261/products/planung-installation-und-wartung-von-lueftungs-klima-und-kaelteanlagen-fuer-33491722
- link "Astra Klimatechnik AG":
  - /url: /en/company/astra-klimatechnik-ag-1070261
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Electrical installation for modern solutions":
  - /url: /en/company/huber-gebaeudetech-inh-christoph-huber-22290056/products/elektroinstallation-fuer-moderne-loesungen-35977059
  - img "Electrical installation for modern solutions"
- link "Electrical installation for modern solutions":
  - /url: /en/company/huber-gebaeudetech-inh-christoph-huber-22290056/products/elektroinstallation-fuer-moderne-loesungen-35977059
  - heading "Electrical installation for modern solutions" [level=2]
- link "Huber Gebäudetechnik – Your Partner for Modern Solutions We offer comprehensive services in the areas of electrical installation, building automation,...":
  - /url: /en/company/huber-gebaeudetech-inh-christoph-huber-22290056/products/elektroinstallation-fuer-moderne-loesungen-35977059
- link "Huber Gebäudetech, Inh. Christoph Huber":
  - /url: /en/company/huber-gebaeudetech-inh-christoph-huber-22290056
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Facility IT Services – Complete package for IT and electrical engineering from a single source Next":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/facility-it-services-komplettpaket-fuer-it-und-elektrotechnik-aus-einer-hand-36366123
  - img "Facility IT Services – Complete package for IT and electrical engineering from a single source"
  - img "Next"
- link "Facility IT Services – Complete package for IT and electrical engineering from a single source":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/facility-it-services-komplettpaket-fuer-it-und-elektrotechnik-aus-einer-hand-36366123
  - heading "Facility IT Services – Complete package for IT and electrical engineering from a single source" [level=2]
- link "Our Facility IT Services combine IT and electrical expertise into a comprehensive offering. Companies require not only powerful IT systems but also a ...":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/facility-it-services-komplettpaket-fuer-it-und-elektrotechnik-aus-einer-hand-36366123
- link "HWS-Informationssysteme GmbH":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625
- 'link "MOQ: 1 hour"':
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/facility-it-services-komplettpaket-fuer-it-und-elektrotechnik-aus-einer-hand-36366123
- link "1,00 - 1.000.000,00 €":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/facility-it-services-komplettpaket-fuer-it-und-elektrotechnik-aus-einer-hand-36366123
- button "Contact supplier"
- link "Consulting for Data Analysis and Data Management":
  - /url: /en/company/grant-thornton-ag-wirtschaftspruefungsgesellschaft-20037997/products/beratung-fuer-datenanalyse-und-datenmanagement-35221662
  - img "Consulting for Data Analysis and Data Management"
- link "Consulting for Data Analysis and Data Management":
  - /url: /en/company/grant-thornton-ag-wirtschaftspruefungsgesellschaft-20037997/products/beratung-fuer-datenanalyse-und-datenmanagement-35221662
  - heading "Consulting for Data Analysis and Data Management" [level=2]
- link "Our Data Analysis and Data Engineering consulting helps your company ensure the optimal use of your data. We support you in the implementation and eva...":
  - /url: /en/company/grant-thornton-ag-wirtschaftspruefungsgesellschaft-20037997/products/beratung-fuer-datenanalyse-und-datenmanagement-35221662
- link "Grant Thornton AG Wirtschaftsprüfungsgesellschaft":
  - /url: /en/company/grant-thornton-ag-wirtschaftspruefungsgesellschaft-20037997
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Your specialist company for maintenance, cleaning, and distribution of industrial filtration systems.":
  - /url: /en/company/filter-system-technik-joachim-zimmermann-e-k-inh-uwe-bellingrath-1621915/products/ihr-fachbetrieb-fuer-wartung-reinigung-und-vertrieb-von-industriellen-filteranlagen-33555780
  - img "Your specialist company for maintenance, cleaning, and distribution of industrial filtration systems."
- link "Your specialist company for maintenance, cleaning, and distribution of industrial filtration systems.":
  - /url: /en/company/filter-system-technik-joachim-zimmermann-e-k-inh-uwe-bellingrath-1621915/products/ihr-fachbetrieb-fuer-wartung-reinigung-und-vertrieb-von-industriellen-filteranlagen-33555780
  - heading "Your specialist company for maintenance, cleaning, and distribution of industrial filtration systems." [level=2]
- link "Industrial filtration systems have been our expertise for over 30 years. As a TÜV Rheinland certified specialist company, we are pleased to offer our ...":
  - /url: /en/company/filter-system-technik-joachim-zimmermann-e-k-inh-uwe-bellingrath-1621915/products/ihr-fachbetrieb-fuer-wartung-reinigung-und-vertrieb-von-industriellen-filteranlagen-33555780
- link "Filter System Technik Joachim Zimmermann e. K. Inh. Uwe Bellingrath":
  - /url: /en/company/filter-system-technik-joachim-zimmermann-e-k-inh-uwe-bellingrath-1621915
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Automation technology for production systems, special machines and industrial manufacturing processes":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/automatisierungstechnik-fuer-produktionsanlagen-sondermaschinen-und-industrielle-fertigungsprozesse-38000569
  - img "Automation technology for production systems, special machines and industrial manufacturing processes"
- link "Automation technology for production systems, special machines and industrial manufacturing processes":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/automatisierungstechnik-fuer-produktionsanlagen-sondermaschinen-und-industrielle-fertigungsprozesse-38000569
  - heading "Automation technology for production systems, special machines and industrial manufacturing processes" [level=2]
- link "Product description Individual automation solutions for efficient and economical production processes LSTec develops holistic solutions in the field ...":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/automatisierungstechnik-fuer-produktionsanlagen-sondermaschinen-und-industrielle-fertigungsprozesse-38000569
- link "LStec – Laich Steuerungstechnik":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012
- button
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Agy knives":
  - /url: /en/company/suban-instruments-germany-gmbh-20021034/products/agykesek-36959948
  - img "Agy knives"
- link "Agy knives":
  - /url: /en/company/suban-instruments-germany-gmbh-20021034/products/agykesek-36959948
  - heading "Agy knives" [level=2]
- link "Surgery → Knives → Surgical Knives → Brain Knives...":
  - /url: /en/company/suban-instruments-germany-gmbh-20021034/products/agykesek-36959948
- link "SUBAN Instruments Germany GmbH":
  - /url: /en/company/suban-instruments-germany-gmbh-20021034
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "AGM Batteries - High Power (HP)":
  - /url: /en/company/triathlon-system-gmbh-1780968/products/agm-batterien-high-power-hp-12680832
  - img "AGM Batteries - High Power (HP)"
- link "AGM Batteries - High Power (HP)":
  - /url: /en/company/triathlon-system-gmbh-1780968/products/agm-batterien-high-power-hp-12680832
  - heading "AGM Batteries - High Power (HP)" [level=2]
- link "The Triathlon series HP in AGM technology stands for the highest standards. It is excellently suited for uninterruptible power supply (UPS). The high...":
  - /url: /en/company/triathlon-system-gmbh-1780968/products/agm-batterien-high-power-hp-12680832
- link "Triathlon System GmbH":
  - /url: /en/company/triathlon-system-gmbh-1780968
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Maintenance and upkeep with Self-Healing network solutions Next":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/wartung-und-instandhaltung-mit-self-healing-netzwerkloesungen-36373226
  - img "Maintenance and upkeep with Self-Healing network solutions"
  - img "Next"
- link "Maintenance and upkeep with Self-Healing network solutions":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/wartung-und-instandhaltung-mit-self-healing-netzwerkloesungen-36373226
  - heading "Maintenance and upkeep with Self-Healing network solutions" [level=2]
- link "A stable network is only efficient if it can self-regulate even in the event of disturbances. We implement Self-Healing network solutions that automat...":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/wartung-und-instandhaltung-mit-self-healing-netzwerkloesungen-36373226
- link "HWS-Informationssysteme GmbH":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625
- 'link "MOQ: 1 hour"':
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/wartung-und-instandhaltung-mit-self-healing-netzwerkloesungen-36373226
- link "1,00 - 1.000.000,00 €":
  - /url: /en/company/hws-informationssysteme-gmbh-1551625/products/wartung-und-instandhaltung-mit-self-healing-netzwerkloesungen-36373226
- button "Contact supplier"
- link "AGM Battery with High Active Mass Density":
  - /url: /en/company/hoppecke-batterien-gmbh-co-kg-1252126/products/bateria-agm-com-alta-densidade-de-massa-ativa-36448681
  - img "AGM Battery with High Active Mass Density"
- link "AGM Battery with High Active Mass Density":
  - /url: /en/company/hoppecke-batterien-gmbh-co-kg-1252126/products/bateria-agm-com-alta-densidade-de-massa-ativa-36448681
  - heading "AGM Battery with High Active Mass Density" [level=2]
- link "The efficiency in the intermediate storage of electrical energy is a fundamental characteristic of AGM batteries, which is closely linked to their bas...":
  - /url: /en/company/hoppecke-batterien-gmbh-co-kg-1252126/products/bateria-agm-com-alta-densidade-de-massa-ativa-36448681
- link "HOPPECKE Batterien GmbH & Co. KG":
  - /url: /en/company/hoppecke-batterien-gmbh-co-kg-1252126
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "AGM Batteries":
  - /url: /en/company/batterien-vertrieb-guenter-hamann-gmbh-838601/products/agm-batterien-33480752
  - img "AGM Batteries"
- link "AGM Batteries":
  - /url: /en/company/batterien-vertrieb-guenter-hamann-gmbh-838601/products/agm-batterien-33480752
  - heading "AGM Batteries" [level=2]
- link "AGM batteries represent an advanced technology of lead-acid batteries, designed to meet the increased demands of today's battery management. This batt...":
  - /url: /en/company/batterien-vertrieb-guenter-hamann-gmbh-838601/products/agm-batterien-33480752
- link "Batterien Vertrieb Günter Hamann GmbH":
  - /url: /en/company/batterien-vertrieb-guenter-hamann-gmbh-838601
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Agrobs Naturmineral Next":
  - /url: /en/company/agrobs-gmbh-1134267/products/agrobs-naturmineral-38501811
  - img "Agrobs Naturmineral"
  - img "Next"
- link "Agrobs Naturmineral":
  - /url: /en/company/agrobs-gmbh-1134267/products/agrobs-naturmineral-38501811
  - heading "Agrobs Naturmineral" [level=2]
- link "Naturmineral High-quality mineral supply for all horses Meaningful combination of organically and inorganically bound trace elements - balanced calciu...":
  - /url: /en/company/agrobs-gmbh-1134267/products/agrobs-naturmineral-38501811
- link "Agrobs GmbH":
  - /url: /en/company/agrobs-gmbh-1134267
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Control technology for mechanical engineering, special machines, and industrial automation solutions":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/steuerungstechnik-fuer-maschinenbau-sondermaschinen-und-industrielle-automatisierungsloesungen-38000541
  - img "Control technology for mechanical engineering, special machines, and industrial automation solutions"
- link "Control technology for mechanical engineering, special machines, and industrial automation solutions":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/steuerungstechnik-fuer-maschinenbau-sondermaschinen-und-industrielle-automatisierungsloesungen-38000541
  - heading "Control technology for mechanical engineering, special machines, and industrial automation solutions" [level=2]
- link "Product Description Custom Control Technology for Efficient and Future-Proof Production Processes LSTec develops tailored solutions in the field of c...":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/steuerungstechnik-fuer-maschinenbau-sondermaschinen-und-industrielle-automatisierungsloesungen-38000541
- link "LStec – Laich Steuerungstechnik":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012
- button
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- link "Retrofit automation for machine modernization, PLC renewal, and control technology in special machine construction":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/retrofit-automatisierung-fuer-maschinenmodernisierung-sps-erneuerung-und-steuerungstechnik-im-sondermaschinenbau-38000531
  - img "Retrofit automation for machine modernization, PLC renewal, and control technology in special machine construction"
- link "Retrofit automation for machine modernization, PLC renewal, and control technology in special machine construction":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/retrofit-automatisierung-fuer-maschinenmodernisierung-sps-erneuerung-und-steuerungstechnik-im-sondermaschinenbau-38000531
  - heading "Retrofit automation for machine modernization, PLC renewal, and control technology in special machine construction" [level=2]
- link "Product Description Economically modernize existing machines instead of investing in new ones LSTec supports companies in modernizing existing machin...":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012/products/retrofit-automatisierung-fuer-maschinenmodernisierung-sps-erneuerung-und-steuerungstechnik-im-sondermaschinenbau-38000531
- link "LStec – Laich Steuerungstechnik":
  - /url: /en/company/lstec-laich-steuerungstechnik-22388012
- button
- button
- paragraph: Pricing details available on request
- button "Contact supplier"
- link:
  - /url: /en/products?q=ANYTHERM%20AG
- link "1":
  - /url: /en/products?q=ANYTHERM%20AG
- link "2":
  - /url: /en/products/page/2?q=ANYTHERM%20AG
- link:
  - /url: /en/products/page/2?q=ANYTHERM%20AG
- button "Entry Get quotes":
  - img "Entry"
  - text: Get quotes
- heading "Our app is here!" [level=2]
- text: Use our improved supplier search or create your inquiries on the go with our new app.
- heading "Download in the App Store" [level=3]
- link "Apple Store":
  - /url: https://wlw.test-app.link/websitePSERPBanner?$desktop_url=https%3A%2F%2Fapps.apple.com%2Fus%2Fapp%2Fwer-liefert-was-wlw%2Fid1531873496%3Fl%3Den
  - img "App Store"
- link "Google Play Store":
  - /url: https://wlw.test-app.link/websitePSERPBanner?$desktop_url=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.visable.wlw%26hl%3Den
  - img "Google Play"
- contentinfo:
  - img
  - text: Subscribe to newsletter for buyers and stay informed.
  - textbox "Your email address"
  - link "Subscribe":
    - /url: https://mail.wlw.com/newsletter-registrierung?email=&visable_lead_source=Buyer_wlw_subscribe_bar
  - text: Start with
  - img
  - text: today. Use the full potential of DACH region's leading B2B marketplace. Start now for free.
  - link "My company overview":
    - /url: /en/my-account/company-selection
    - img
    - text: My company overview
  - button "Unlock our exclusive benefits":
    - img
    - text: Unlock our exclusive benefits
  - link "account My account":
    - /url: /en/user-frontend/settings
    - img "account"
    - text: My account
  - text: "Download our app from the App stores:"
  - link "Download_on_the_App_Store_Badge_US-UK_RGB_blk_4SVG_092917":
    - /url: https://wlw.app.link/websiteFooter?$desktop_url=https%3A%2F%2Fapps.apple.com%2Fus%2Fapp%2Fwer-liefert-was-wlw%2Fid1531873496%3Fl%3Den
    - img "Download_on_the_App_Store_Badge_US-UK_RGB_blk_4SVG_092917"
  - link:
    - /url: https://wlw.app.link/websiteFooter?$desktop_url=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.visable.wlw%26hl%3Den
    - img
  - text: For Buyers
  - list:
    - listitem:
      - link "Request for Quotes":
        - /url: /en/rfq
    - listitem:
      - link "Help Center for Buyers":
        - /url: https://hilfe.wlw.de/en/einkaeufer
  - text: For Suppliers
  - list:
    - listitem:
      - link "List your company":
        - /url: /en/supplier-registration
    - listitem:
      - link "Visable Media Services":
        - /url: https://www.visable.com/en_int/online-marketing
    - listitem:
      - link "Help Center for Suppliers":
        - /url: https://hilfe.wlw.de/en/anbieter
  - text: More about Visable
  - list:
    - listitem:
      - link "Press":
        - /url: https://www.visable.com/en_int/about-us/press
    - listitem:
      - link "Contact":
        - /url: https://www.visable.com/en_int/contact-us
    - listitem:
      - link "Career":
        - /url: https://www.visable.com/en_int/career
    - listitem:
      - link "About us":
        - /url: https://www.visable.com/en_int/about-us
  - text: Trust and partners
  - link "BME Certified with BME Seal of Approval":
    - /url: https://www.bme.de/services/siegel/Anbietersuche-wlw
    - img "BME"
    - text: Certified with BME Seal of Approval
  - text: This site is protected by reCAPTCHA
  - img
  - text: Partner of the marketplace
  - link "linkedin":
    - /url: https://www.linkedin.com/company/wer-liefert-was-gmbh
    - img "linkedin"
  - link:
    - /url: https://www.facebook.com/werliefertwas
    - img
  - link:
    - /url: https://www.youtube.com/user/werliefertwasde
    - img
  - link:
    - /url: https://x.com/wlw_vonvisable
    - img
  - list:
    - listitem:
      - link "Terms and Conditions":
        - /url: /en/firm/legal-notice/gtc
    - listitem:
      - link "General Conditions of Use":
        - /url: /en/firm/legal-notice/terms-of-use
    - listitem:
      - link "Privacy policy":
        - /url: /en/firm/legal-notice/data-privacy
    - listitem:
      - link "Imprint":
        - /url: /en/firm/legal-notice/imprint
- dialog "Contact supplier":
  - banner:
    - text: Contact supplier
    - button "Minimize":
      - img
    - button "Close":
      - img
  - strong: "To:"
  - text: ANYTHERM AG
  - strong: "From:"
  - text: test@account.com What do you need?* Quotes or details Other Request title*
  - button "Help for request title"
  - textbox "Please add a short title or subject for your request": "ANYTHERM: heat exchangers, industrial air treatment systems (AHU), exhaust recuperators, flue gas recuperators, pumping stations"
  - text: Delivery location*
  - textbox "Country, city or zip code": San Antonio, United States
  - text: Quantity*
  - textbox "200 Kg, 500 items"
  - text: Message*
  - button "Optimize with AI"
  - 'textbox "Let suppliers know what exactly you are looking for, including details about specifications, material, size, and any other relevant information. Specifications (e.g.): • Capacity: • Material: • Color:"':
    - /placeholder: "Let suppliers know what exactly you are looking for, including details about specifications, material, size, and any other relevant information.\n\nSpecifications (e.g.):\n• Capacity:\n• Material:\n• Color:"
    - text: AUTO-REASON-1251
  - text: 16 / 3000 Attachments (optional)
  - img
  - text: Add images or files - Maximum size 25 MB (jpg. png. pdf. csv. txt. word. excel. ppt. zip) 0/5
  - checkbox "After 48 hours with no reply, expand my supplier search and use AI to adapt my request for other suppliers." [checked]
  - img
  - text: After 48 hours with no reply, expand my supplier search and use AI to adapt my request for other suppliers. Company name*
  - textbox "Add the name of your company": Visable
  - paragraph:
    - text: By submitting the form, I accept the
    - link "Terms of use":
      - /url: /en/firm/legal-notice/terms-of-use
    - text: and the
    - link "GTC":
      - /url: /en/firm/legal-notice/gtc
    - text: . I have acknowledged the
    - link "privacy policy":
      - /url: /en/firm/legal-notice/data-privacy
    - text: . An account on our platform is required to access responses from your communication partners.
  - button "Send Request"
- iframe
```

# Test source

```ts
  1   | /**
  2   |  * `expect` whose every matcher call becomes an Allure step carrying its expected
  3   |  * value, so the report lists assertions instead of bare `Expect "toBe"` lines.
  4   |  * API assertions are synchronous; web-first assertions (`expect(locator)`,
  5   |  * `expect(page)`, `expect(response).toBeOK()`) return promises and need the
  6   |  * async step API. `expect.poll` stays untouched for the same reason.
  7   |  * Matcher options render as readable pairs (`timeout: 90s`) instead of raw JSON.
  8   |  */
  9   | import { expect as baseExpect } from '@playwright/test';
  10  | import { step as asyncStep } from 'allure-js-commons';
  11  | import { step } from 'allure-js-commons/sync';
  12  | 
  13  | const MAX_PREVIEW = 80;
  14  | 
  15  | function preview(value: unknown): string {
  16  |   if (typeof value === 'string') {
  17  |     const text = value.length > MAX_PREVIEW ? `${value.slice(0, MAX_PREVIEW)}…` : value;
  18  |     return JSON.stringify(text);
  19  |   }
  20  |   if (
  21  |     value === null ||
  22  |     typeof value === 'number' ||
  23  |     typeof value === 'boolean' ||
  24  |     typeof value === 'undefined'
  25  |   ) {
  26  |     return String(value);
  27  |   }
  28  |   if (value instanceof RegExp) return String(value);
  29  |   try {
  30  |     const json = JSON.stringify(value);
  31  |     if (json !== undefined) return json.length > MAX_PREVIEW ? `${json.slice(0, MAX_PREVIEW)}…` : json;
  32  |   } catch {
  33  |     // circular structures fall through to the type preview
  34  |   }
  35  |   if (Array.isArray(value)) return `Array(${value.length})`;
  36  |   if (value instanceof Map) return `Map(${value.size})`;
  37  |   if (value instanceof Set) return `Set(${value.size})`;
  38  |   if (typeof value === 'object') {
  39  |     return (value as object).constructor?.name ?? 'object';
  40  |   }
  41  |   return String(value);
  42  | }
  43  | 
  44  | type MatcherFunction = (...args: unknown[]) => unknown;
  45  | type Matchers = Record<PropertyKey, unknown>;
  46  | 
  47  | /** Long millisecond waits read better as seconds in the report. */
  48  | function previewOption(key: string, value: unknown): string {
  49  |   if (typeof value === 'number' && value >= 1000 && /timeout|interval/i.test(key)) {
  50  |     return `${key}: ${value / 1000}s`;
  51  |   }
  52  |   return `${key}: ${preview(value)}`;
  53  | }
  54  | 
  55  | /** Options objects render as `timeout: 90s, foo: "bar"` instead of `{"timeout":90000}`. */
  56  | function previewArg(value: unknown): string {
  57  |   if (
  58  |     value !== null &&
  59  |     typeof value === 'object' &&
  60  |     !Array.isArray(value) &&
  61  |     !(value instanceof RegExp) &&
  62  |     !(value instanceof Map) &&
  63  |     !(value instanceof Set)
  64  |   ) {
  65  |     const pairs = Object.entries(value as Record<string, unknown>).map(([key, entry]) =>
  66  |       previewOption(key, entry),
  67  |     );
  68  |     const joined = pairs.join(', ');
  69  |     if (pairs.length && joined.length <= 120) return joined;
  70  |   }
  71  |   return preview(value);
  72  | }
  73  | 
  74  | /** Web-first assertions poll and return a promise; locators, pages and API responses use them. */
  75  | function isAsyncTarget(actual: unknown): boolean {
  76  |   if (!actual || typeof actual !== 'object') return false;
  77  |   const target = actual as Record<string, unknown>;
  78  |   if (typeof target._frame === 'object' && target._frame !== null) return true;
  79  |   if (typeof target.goto === 'function' && typeof target.context === 'function') return true;
  80  |   return typeof target.status === 'function' && typeof target.headersArray === 'function';
  81  | }
  82  | 
  83  | function withSteps(matchers: Matchers, negated: boolean, actual: unknown): Matchers {
  84  |   return new Proxy(matchers, {
  85  |     get(target, prop, receiver) {
  86  |       const value = Reflect.get(target, prop, receiver);
  87  |       if (typeof prop !== 'string') return value;
  88  |       if (prop === 'not') return withSteps(value as Matchers, !negated, actual);
  89  |       if (typeof value !== 'function') return value;
  90  |       return (...args: unknown[]) => {
  91  |         const title = `assert ${negated ? 'not ' : ''}${prop}(${args.map(previewArg).join(', ')})`;
> 92  |         const matcher = () => (value as MatcherFunction).apply(target, args);
      |                                                          ^ Error: expect(locator).toBeVisible() failed
  93  |         if (isAsyncTarget(actual)) return asyncStep(title, matcher);
  94  |         return step(title, matcher);
  95  |       };
  96  |     },
  97  |   });
  98  | }
  99  | 
  100 | export const expect = new Proxy(baseExpect, {
  101 |   apply(target, _thisArg, args: [unknown, ...unknown[]]) {
  102 |     return withSteps(
  103 |       (target as unknown as (...a: unknown[]) => Matchers)(...args),
  104 |       false,
  105 |       args[0],
  106 |     );
  107 |   },
  108 |   get(target, prop, receiver) {
  109 |     const value = Reflect.get(target, prop, receiver);
  110 |     if (prop === 'soft') {
  111 |       return (actual: unknown, message?: string) =>
  112 |         withSteps(
  113 |           (value as (a: unknown, m?: string) => Matchers)(actual, message),
  114 |           false,
  115 |           actual,
  116 |         );
  117 |     }
  118 |     if (prop === 'poll') {
  119 |       return (...args: unknown[]) => (value as (...a: unknown[]) => unknown)(...args);
  120 |     }
  121 |     return typeof value === 'function' ? value.bind(target) : value;
  122 |   },
  123 | }) as unknown as typeof baseExpect;
  124 | 
```