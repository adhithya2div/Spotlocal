# SpotLocal

**Scan a product, ask nearby shops, and get directions to a store that confirms stock.**

SpotLocal is an Android app for finding packaged goods in nearby stores. A shopper can start with a product name, a barcode, or a photo of the packaging. SpotLocal identifies the item and asks nearby retailers whether they have it. Shopkeepers can respond directly without maintaining a live digital inventory.

[Android APK](spotlocal.apk) · [Project report](Spotlocal_report.pdf) · [Presentation](Spotlocal.pdf) · [SCOFT ’26 poster](Spotlocal_SCOFT_POSTER.png)

<img width="629" height="431" alt="Screenshot 2026-12-29 at 12 37 41 AM" src="https://github.com/user-attachments/assets/b3d84888-a210-4bbf-b22f-4a5bbbfd2d1a" />


## How it works

Imagine you have an empty 400 g packet of chocolate cereal. You want the same variety and pack size today, but you don't know which shop carries it.

1. **Identify the product.** Scan the barcode, photograph the packet, or type the product name. Check the suggested match, especially the variant and weight.
2. **Find nearby shops.** SpotLocal uses your location to shortlist retailers within the selected search radius, up to 5 km in the project demonstration.
3. **Ask about stock.** Nearby shopkeepers receive a notification and can respond from their phones.
4. **Choose a shop.** Responses appear in the customer app. Select a retailer that confirmed availability and open directions.

A product match identifies the item. A retailer's reply confirms availability at the time of the response. A shop that hasn't replied may still have the item.

## Try the Android app

The supplied APK is approximately 54.2 MiB and targets **ARM64 Android devices**. The project report lists Android 8.0 (API 26) or later.

1. Transfer `spotlocal.apk` to a compatible phone and open it with the Android package installer.
2. Launch SpotLocal with an internet connection. Allow camera access for scanning and location access for nearby searches. Retailer alerts require notifications.
3. For a two-device demo, use a customer account on one phone and a registered nearby retailer on the other. Send a request, respond from the retailer phone, and check that the customer receives the update.

The full workflow depends on the deployed vision service, Firebase configuration, and participating retailers. The APK alone cannot reproduce a live stock confirmation.

## System architecture

```mermaid
flowchart TD
    A[Text, photo or barcode] --> B[Flutter customer app]
    B --> C[ML Kit barcode scanning and OCR]
    C --> D[FastAPI product resolver]
    B -->|Typed query| D
    D --> E[Verified catalog and Open Food Facts]
    D -->|Unresolved packaging| F[Gemini Flash]
    E --> G[Product match]
    F --> G
    G --> H[Nearby retailer search]
    H --> I[Firestore and Cloud Functions]
    I -->|FCM alert| J[Retailer app]
    J -->|Stock response| K[Firestore]
    K --> L[Customer updates and map directions]
```

| Component | Technology and purpose |
| --- | --- |
| Mobile client | Flutter, Dart, and Riverpod manage the customer and retailer screens and live updates. |
| Camera and vision | Google ML Kit reads text and barcodes. The Python FastAPI service uses OpenCV to improve image contrast and checks EAN-13 barcode digits. |
| Product matching | RapidFuzz compares label text with catalog entries. Open Food Facts v3 extends coverage. Gemini Flash provides a fallback for unfamiliar packaging. |
| Location and maps | Geolocator supplies GPS coordinates. Geohashes narrow the search, the Haversine formula checks distance, and OpenStreetMap provides map context. |
| Retailer communication | Cloud Firestore stores requests and responses. Cloud Functions triggers Firebase Cloud Messaging alerts. |

## Evaluation

The project report records the following results. The packaging test covered ten products, so it does not establish accuracy across all brands, pack sizes, or lighting conditions.

| Test | Reported result |
| --- | ---: |
| Flutter client tests | 12 of 12 passed |
| Cloud Functions tests | 5 of 5 passed |
| Commercial packages recognized | 10 of 10 |
| Barcode check | 18 ms |
| OCR text normalization | 42 ms |
| Open Food Facts lookup | 165 ms |
| Retailer push notification | 210 ms |

The timings measure individual stages. The SCOFT ’26 poster reports a scan-to-confirmation demonstration in under 90 seconds. Actual waiting time depends on connectivity and how quickly a shopkeeper replies.

## Limitations and future work

Glare and curved packaging can make labels difficult to read. Indoor GPS accuracy can affect which shops appear, and straight-line distance can differ from walking distance.

Proposed extensions include voice search in Tamil, Hindi, and Telugu, on-device recognition from live video, and augmented reality guidance to store shelves.

## Academic credits

**Final-year B.Tech project in Artificial Intelligence and Data Science**  
Institute of Science & Technology, NMV University, Chennai, India · December 2026

| Role | Name |
| --- | --- |
| Project submitted by | Adhithya K and Shaik Eesub |
| Project supervisor | Dr. S. Ilavarasan |
| SCOFT ’26 poster authors | Shaik Eesub and Adhithya K |

**Project report title**  
*SpotLocal: An AI-Powered Computer Vision and Geospatial System for Hyperlocal Product Identification and Availability Discovery*
