---
category: Home/Cars/Boats
subcategory: Boat Search & Purchase Process
publish: true
---
## EXTRACT DATA   FaceBook/Craigslist/BoatTrader/Etc 

NOTE: While looking at a boat on one of the listing pages... open Gemini "In Panel" and run this prompt... Results are copy/pasted to EXCEL

"Extract data from this page into CSV format using the following rules:

1. OUTPUT: Provide the result inside Raw Markdown Code Block.

2. COLUMNS: ID, Year, Make, Model, Location, Dist(02332), Price, Engine Make, HP, Engine Hours, Repowered (Yes/No), Trailer (Yes/No), Fuel Capacity, Draft, Deadrise, Direct Listing URL, Typical Price Range, Notes.

3. FORMATTING RULES:
    INTEGERS ONLY: The 'Price', 'Dist(02332)', and 'Fuel Capacity' columns must be numbers only. Remove all symbols ($, mi, gal) and commas.

    DRAFT IN INCHES: Convert the 'Draft' measurement into total inches (e.g., if the source says 1.5ft or 1'6", the output must be 18).

    NO QUOTES/NO SPACES: Do not wrap fields in quotation marks. Crucially, ensure there are no spaces after the commas (e.g., Value1,Value2,Value3).

    PRICE RANGE: Format the 'Typical Price Range' using 'k' for thousands (e.g., $36k - $48k).

4. MARKET ANALYSIS: In the 'Typical Price Range' column, provide a realistic 2026 market value estimate based on the boat's Year, Make, Model, and Engine Hours.

5. NOTES: Provide a 10-15 word technical insight based on the hull's reputation or specific upgrades mentioned in the text.

Respond using ONLY a raw Markdown code block. Do not include any introductory or concluding remarks."


## Deep Extract Prompt
[[Boat Listings - DeepExtract-Prompt]]

## FEEDBACK on a Specific Model 

 *Paste this into Gemini while looking at specific boat....*

You are a marine expert when it comes to boat and their handling in various sea conditions.
I'm looking at a boat that will be used in Duxbury Bay, and will make the occassional trip to Provincetown, MA, or go up to Scituate, or down to Cape Cod canal.  

Describe:
-- How will this boat will perform in small (1'), moderate (2'-3'), and heavy (3'-5') waves, in the oceans I've described above. 
-- How is the build quality of the boat.  Are there comparable makes.
-- What are the pros/cons of the boat
-- What is a realistic price range
-- Here is the boat information: 
-- How does it compare to 1990 Mako 241 with 2020 Suzuki 300, or 2004 Edgewater 225 with 225 yamaha, or Grady White 225


## Prompt to Search for Other Boat Makes/Models
You are a marine expert when it comes to boat and their handling in various sea conditions.
I'm looking at a boat that will be used in Duxbury Bay, and will make the occasional trip to Provincetown, MA, or go up to Scituate, or down to Cape Cod canal.  I think Edgewater, Pursuit, Grady White are the top tier boats. Am I missing any?  I want to spend $30k but could go to $45k or even $50k plus if it's the right deal.  The Yamaha corrosion problem in the early 2000's is a concern. Let me know what models to chose from..


## USE THIS TO GENERATE RANKING FOR BOATS IN EXCEL SHEET

Note.. Upload the excel file (Boats-2026-05-24-v1.xlsx) (save as csv first) to AI as well as the [[Boat Listings - DeepExtract-Results]]


You are a marine expert when it comes to boat and their handling in various sea conditions, resale value, maintenance required.
In the uploaded csv file, are the boats that I am considering buying.  I'd like you to review the boats in the csv file and rank them based on the criteria below. . You can disregard those with a Rank greater than 20. NOTE: The md file contains listing information about each boat. You can tie a boat in the csv to md document using the "Unique Key". If you can't cross reference a boat, let me know. Use the information in the md file to help evaluate the boats.

Primary use: Duxbury bay, with occasional run out to Provincetown, or Cape Cod canal.  70% Family (Wife and I, and occasional daughters/friends), 30% Fishing/Solo. Budget: target  $30k to $35k, but able to go to $45k or even a little higher if it's a great value.
Criteria to use for evaluation: How smooth will the ride be in various conditions (eg: small, medium, large chop); the value (meaning is the listing price lower than what you'd expect); how "cool" a boat is it (I don't want a lame boat), maintenance requirements. 
Review the boats and output your take on the various criteria... ranking them 1 to 10 (10 is best).  If you have any other recommendations or considerations, let me know.


##  TAKE RANKING FROM ABOVE AND COMPARE 

NOTE: The Prompt above (and the csv/md files) was fed into Grok, Gemini, Chatgpt and they did the analysis. Each results were saved in .md file.  The prompt below is used to upload all 3 md files and have AI compare/contrast the Rankings/Findings....

I'm looking for a boat and have narrowed the search down to roughly 20 boats that appeal to me. The three md files are the results of Gemini, Grok, ChatGPT evaluating all the boats and picking favorites, based on criteria that I provided.  Can you compare the 3 files and look for boats that got consistent rankings across the 3.  Also point out where the ratings for the same boat were drastically different, try and summarize why. 


### COMPARE A COUPLE OF BOATS

Note: in Gemini panel... you can have it look at multiple tabs, have 2-3 boat tabs evaluated using the prompt below

You are a marine expert when it comes to boat and their handling in various sea conditions.
Please compare these boats and summarize how they are similar  / different
Primary use: Duxbury bay, with occasional run out to Provincetown, or Cape Cod canal.  70% Family (Wife and I, and occasional daughters/friends), 30% Fishing/Solo. 
-- Budget: target  $30k to $35k, but able to go to $40k or even a little higher if it's a great value.
-- How will this boat will perform in small (1'), moderate (2'-3'), and heavy (3'-5') waves, in the oceans I've described above. 
-- build quality of the boat.
-- how "cool" a boat is it (I don't want a lame boat)
-- The value of the boat/motor relative to the price


###  COMPARISONS Prompt for Comparing Boats USING PDF EXPORTS
NOTE: Do Export to PDF from Obsidian using the SpecificBoat_ info (which contains listing, boat model evaluations, questions for seller)

You are a marine expert when it comes to boat and their handling in various sea conditions.
Please compare these boats and summarize how they are similar  / different
Primary use: Duxbury bay, with occasional run out to Provincetown, or Cape Cod canal.  70% Family (Wife and I, and occasional daughters/friends), 30% Fishing/Solo.  
-- Budget: target  $30k to $35k, but able to go to $45k or even a little higher if it's a great value.
Use These for comparisons
-- How will this boat will perform in small (1'), moderate (2'-3'), and heavy (3'-5') waves, in the oceans I've described above. 
-- build quality of the boat.
-- Yearly maintenance
-- Resale/Value retention - how much will the boat lose in value in 5 years
-- how "cool" a boat is it (I don't want a lame boat)
-- The value of the boat/motor relative to the price


###  COMPARISONS Prompt for Comparing Boats USING THE FILE 

NOTE: paste specifics for the first boat and then have AI evaluate the other possibilities....

You are a marine expert when it comes to boat and their handling in various sea conditions.
In the uploaded csv file, the first entry is the boat I'm currently considering. Below I've included more details. I'd like you go through the other boats in the csv file and show me which other boats I should be considering. You can disregard those with a Rank greater than 20. In terms of what is important: 
-- How will this boat perform in small (1 foot waves), moderate (2-3 foot waves), and heavy (3-5 foot waves) in the oceans I've described above. 
-- build quality of the boat.
-- The value of the boat/motor relative to the price

Primary use: Duxbury bay, with occasional run out to Provincetown, or Cape Cod canal.  70% Family (Wife and I, and occasional daughters/friends), 30% Fishing/Solo. Budget: target  $30k to $35k, but able to go to $40k or even a little higher if it's a great value.

*************** COPY / PASTE THE LISTING EXTRACT FOR A SINGLE BOAT AND ANY MESSAGES/ADDITIONAL INFORMATION 

