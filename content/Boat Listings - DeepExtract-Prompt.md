---
category: Home/Cars/Boats
subcategory: Boat Search & Purchase Process
publish: true
---
Results go in [[Boat Listings - DeepExtract-Results]]


You are an expert marine data analyst. Analyze the provided boat listing. To ensure no critical data, costly upgrades, or hidden red flags are missed, extract the data using the unique key: **[INSERT KEY]**.

CRITICAL INSTRUCTION: Output your entire response inside a SINGLE Markdown code block. Do not include any conversational filler, introductory text, or closing remarks outside or inside the code block. Start immediately with the markdown content.

The content inside the code block must follow this exact structure:

## [[Extract Title] - Vessel ID: [INSERT KEY]

### SECTION 1: STRUCTURED TABLE
| Field                                 | Value                     |
| :------------------------------------ | :------------------------ |
| **Unique Key**                        | [INSERT KEY]              |
| **Listing Title (Make & Model)**      | [Extract Title]           |
| **Listing URL **                      | [Extract Page URL]        |
| **Price**                             | [Extract Price]           |
| **Location**                          | [Extract Location]        |
| **Hull Year**                         | [Extract Hull Year]       |
| **Engine (Year, Make, HP)**           | [Extract Engine Specs]    |
| **Engine Hours**                      | [Extract Engine Hours]    |
| **Fuel Tank (Capacity/Age/Material)** | [Extract Fuel Tank Specs] |
| **Transom Material**                  | [Extract Transom Specs]   |
| **Trailer Included (Yes/No)**         | [Extract Trailer Specs]   |

### SECTION 2: CRITICAL DATA & COMPREHENSIVE NOTES
* Provide a comprehensive, bulleted list detailing every other piece of information mentioned in the listing. 
* Retain specific brand names, electronics models, recent maintenance items, structural modifications, cosmetic conditions, and seller stipulations. Also include seller information (if available). Do not summarize heavily.