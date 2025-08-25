# Tariff

> Our software requires a specific tariff sheet structure to that end we need to translate the tariff sheets (also known as Rate Cards) to our internal structure.

# Goal: Automation
Our goal is to create a library of scripts that we can use for the carrier-specific rate card layouts so that we can use the same scripts for future rate cards from the same carrier.

# Tariff explanation
Tariffs are applicable only to shipments conforming to certain limits. The easiest to understand of these is the **route** - A given tariff only applies to shipments traveling from a certain origin to a certain destination. These are explained in [[#Regions and Routes]]. 
For example a tariff might only apply to shipments going from Tokyo to London, of from New Zealand to China. 

Other [[#Units and Limits]] include metrics for example a shipment might only be allowed to weigh between 100kg and 1000kg for a tariff to apply.
The units most often seen are kilograms \[kg] for weight, \[ldm] for loading meters, cubic meters \[m^3]  for volumes and pallets \[pallets].
# Units and Limits
To translate the metric limits we use a specific syntax for our tariff sheet and surcharge sheet headers. (example for this chapter: rate applies to shipments weighing between: 100 kg to 1000 kg) 
	*lower-limit*\_up\_to\_*higher-limit*\[*limit-unit*]
Example:
> 100_up_to_1000\[kg]
	
In addition to that at the very end of the limit string we append the metric which is actually used to calculate prices using this tariff. 

Some tariffs apply a flat fee (e.g. 100$ for all shipments weighing between 100 and 1000 kg) while others list a per_unit price (e.g. 5$ per kg).  
	*lower-limit*\_up\_to\_*higher-limit*\[*limit-unit-two*]\[**calculation-unit** or **flat**]
Example:
> 100_up_to_1000\[kg]\[flat] for the flat fee (e.g. 100$ flat)
> 100_up_to_1000\[kg]\[kg] for the per unit price (e.g. 5$ per kg)

Sometimes tariffs are limited by more than one unit. E.g. a given tariff might only apply to shipments weighing between 100 and 1000kg **and** only if the shipment is between 0 and 1 cubic meter in volume.
We would translate these cases with this syntax:
	*lower-limit*\_up\_to\_*higher-limit*\[*limit-unit1-one]*lower-limit*\_up\_to\_*higher-limit*\[*limit-unit-two*]\[**calculation-unit** or **flat**]
Example:
> 100_up_to_1000\[kg]0_up_to_1\[m^3]\[flat] for the flat fee (e.g. 100$ flat)
> 100_up_to_1000\[kg]0_up_to_1\[m^3]\[kg] for the per unit price (e.g. 5$ per kg)

The order of these limits does not matter so :
 100_up_to_1000\[kg]0_up_to_1\[m^3]\[kg] 
 is equal to (\==):
  0_up_to_1\[ldm]100_up_to_1000\[kg]\[kg]

> If we have no lower or upper limit we usually replace them with 0 and 9999999 respectively so if a tariff applies per kg to >100kg -> 100_up_to_9999999\[kg]\[kg] would be the limit-header.
# Regions and Routes
Almost all tariffs only apply for shipments from a specific origin point/region to a specific destination point/region.
For this we will pick the example: From London to Paris.

We decided for our structure to first implement the _regions_ that deliveries can be made from/to and then build the **routes** that a specific tariff applies to from there.
This allows us to define _regions_ in several ways and still have the same **routes** for the tariffs.

## Regions
A region is basically any origin, pick-up point, destination or load-off point. 

Common examples seen in tariffs are city names (e.g. London -> Paris), Airports (e.g. LHR -> CDG), Seaports (e.g. GBLON -> FRPAR), Country codes and Zipcodes/Zip-prefixes (e.g. GB TW6 1EW -> FR 95700 _or_ GB TW -> FR 95)

> Explanation to Zipcode Prefixes:
> Sometimes for a zipcode we just receive a prefix from the carrier e.g. instead of FR 95700 we receive FR 9 or FR 95 or FR957. These can be interpreted as any zipcodes starting with this prefix e.g. FR 9 equals FR9XXXX so any value between FR90000 to FR99999. 
> This is very useful for keeping the number of regions low.

### Region Fields
We use many optional fields to specify certain regions:
- Country Code (e.g. GB, FR, CH, CN etc)
- Zip Prefix (e.g. 9, 95, 957 etc.)
- City (e.g. London, Paris etc.)
- Airport (e.g. LHR, CDG etc.)
- Seaport (e.g. GBLON, FRPAR etc.)
- identifier_string (for weird cases e.g. Zone 1 or other non-geographical identifiers)

Guidelines for integration/Automation:
- Use zip prefixes wherever possible!
- Do not add or subtract information from the Rate Card, Most of the fields will be empty that is okey.
	If it says FR9 as region -> 
		country = FR ,
		zip prefix = 9 
	are all the fields we need to put into the region sheet.
	
	But if it says FR95711 Roissy Charles de Gaulle Cedex then we need to translate the full identification into a region. ->
		country = FR,
		zip prefix = 95711
		city = Roissy
		identifier_string = Charles de Gaulle Cedex
- Make sure to not duplicate regions, we only need the same origin/destination once and can reuse it if it shows up again.

## Routes
Routes are just an ordered list of regions! 
E.g. if our region with the airport code "LHR" has id 1 and our region with the airport code "CDG" has region 2, then the route from London Heathrow to Paris Charles de Gaulle could be noted as **\[1,2]**. And that is already it, the full route!

There have been cases where a tariff or surcharge applies to multiple specific routes.
For these cases we instead insert a list of lists! E.g. if we do not only want the tariff to apply from London to Paris but also from Paris back to London we could write it like this:
**\[\[1,2],\[2,1]]** Which also illustrates why we are using Regions, with these ids it becomes easy to write out routes.

Of course if a route were to make a stop at a specific third location (we did not have such a case yet), we could add it into the route. E.g. if our plane flies from London to Zurich and then to its destination in Paris our route might be (assuming ZHR is linked to the region with id 3): **\[1,3,2]** this equals "LHR" -> "ZHR" -> "CDG".
# How to build the sheets:
We have three sheets in our excel file for a given carrier/mode of transportation:
- Tariffs -> here the actual rates and their limits are saved
- Regions -> a table for storing identifying information for [[#Regions]]
- Surcharges -> mirrors the tariffs sheet in structure but describes additional fees and charges applied to shipments.
## Workflow:
Recommended order of filling in the sheets:  Regions -> Tariffs -> Surcharges.
	The tariff sheet relies on the region-ids to implement the routes which the tariff applies to. There is therefor a dependance on the region sheet being filled out first.
	The surcharges page references certain tariff-ids -> fill out tariffs sheet before surcharges.
## Regions
- Headers
	There is no need to edit the template headers for this Sheet.

For each region identified in the rate card fill out one row of this sheet as follows:
- id -> the number of this region (normally row-number + 1)
- matching \_strategy -> this is an old field no longer present in the new template, this field can be ignored,  leave it out
- client: the client this carrier is used by. -> Given, same value for each row.
- carrier: the carrier which provides the rate cards -> Given, same value for each row.

The remaining fields can be empty and need only the information found on the rate card inserted (all **if present**):
- country: two digit country code of the region -> E.g. GB, FR, CH, CN etc.
- zipcode: Zip-Prefix or full zipcode of the region -> E.g. 9, 95711 etc.
- ciry: city string/name -> E.g. London, Paris etc.
- airport: three digit airport code -> E.g. LHR, CDG, ZHR etc.
- seaport: three digit seaport code (without country code) -> E.g. LON, PAR etc. (instead of GBLON, FRPAR because GB, FR are already in the country field)
- identifier_string: any remaining information that does not fit into the other fields (e.g. Zone 1, Agentur Inc. etc.)
## Tariffs
- Headers
	First we should implement the [[#Units and Limits]] headers.
	> Examples: 
	> 	0_up_to_50\[kg]\[flat]
	> 	700_up_to_1000\[kg]\[kg]
	> 	 0_up_to_1\[ldm]100_up_to_1000\[kg]\[kg]

For each tariff identified in the rate card fill out one row of this sheet as follows:
- id -> the number of this tariff (normally row-number +1)
- start_date
- end_date
- matching_strategy -> this is an old field no longer present in the new template, this field can be ignored,  leave it out
- client: the client this carrier is used by. -> Given, same value for each row.
- carrier: the carrier which provides the rate cards -> Given, same value for each row.

The remaining fields found in the template capture various information about the tariff: 
- route: the list of regions as defined in [[#Routes]] for which this tariff is valid.
- currency: the three character currency of the tariff sheet -> EUR, CHF, USD etc. 
- service_type: if we have multiple service types for a carrier we insert it here. -> E.G. Express, Type B, Standard, WW Saver etc.
- ldm_conversion: sometimes rate cards list a conversion rate from kilograms to loading-meters (usually around 1000-2000), if so insert it here.
- cbm_conversion: sometimes rate cards list a conversion rate from kilograms to cubic-meters (usually around 100-300), if so insert it here.
- min_price: sometimes the tariff lists a minimum price, if so insert it here.
- max_price: sometimes the tariff lists a maximum price, if so insert it here.

After that should be the [[#Units and Limits]] headers defined by you. These are filled in with the actual rates.
> Example: if the rate for this tariff between the weights 50 and 100kg is 2.50$ per kg then under the column "50_up_to_100\[kg]\[kg]" you would enter 2.5
## Surcharges
- Headers
	First we should implement the [[#Units and Limits]] headers.
	> Example:
	> 	0_up_to_9999999\[shipment]\[flat]
	> 	0_up_to_1\[ldm]100_up_to_1000\[kg]\[kg]
	> 	70_up_to_125\[kg]\[flat]

For each surcharge identified in the rate card fill out one row of this sheet as follows:
- id -> the number of this surcharge (normally row-number +1)
- start_date
- end_date
- matching_strategy -> this is an old field no longer present in the new template, this field can be ignored,  leave it out
- client: the client this carrier is used by. -> Given, same value for each row.
- carrier: the carrier which provides the rate cards -> Given, same value for each row.

The remaining fields found in the template capture various information about the surcharge these fields can be left empty: 
- tariff_ids: A list of tariff_ids for which this surcharge can be applied to. (e.g.  1, \[1,2,5]) if it applies to all tariffs leave the field empty.
- dyn_function -> this field would capture surcharges for which dynamic calculations need to be done -> this field can be ignored,  leave it out
- category: the identifier or name of the surcharge. (e.g. Diesel floater, Same day-delivery, real-time tracking) -> Insert the same name/identifier as used in the rate card.
- route: the list of regions as defined in [[#Routes]] for which this surcharge is valid. (if all of them just leave this field empty)
- currency: the three character currency of the rate card -> EUR, CHF, USD etc. 
- ldm_conversion: sometimes rate cards list a conversion rate from kilograms to loading-meters (usually around 1000-2000), if so insert it here.
- cbm_conversion: sometimes rate cards list a conversion rate from kilograms to cubic-meters (usually around 100-300), if so insert it here.
- min_price: sometimes the rates lists a minimum price for a surcharge, if so insert it here.
- max_price: sometimes the tariff lists a maximum price for a surcharge, if so insert it here.

After that should be the [[#Units and Limits]] headers defined by you. These are filled in with the actual rates.
> Example: if the rate for this tariff between the weights 50 and 100kg is 2.50$ per kg then under the column "50_up_to_100\[kg]\[kg]" you would enter 2.5


# Example
As an additional illustration lets go through implementing a single tariff by hand.

Lets say the client is Intellyse and the Carrier is "Post AG"

These are two rows from a real rate card, from the general information on the sheet we know that all of these tariffs apply to a specified route from DE-20 to one of the italian zip code-prefixes listed.

We also know that the prices listed are per 1 kilograms and in Euros (EUR). There is no service_type specified so we can leave it empty.

Take a look:

| PLZ IT | 30 kg   | 50 kg   | 75 kg   | 100 kg  | - 300 kg | - 500 kg |
| ------ | ------- | ------- | ------- | ------- | -------- | -------- |
| 00     | 38.70 € | 44.64 € | 50.38 € | 57.27 € | 41.82 €  | 38.49 €  |
| 01     | 40.27 € | 46.21 € | 52.58 € | 61.33 € | 43.29 €  | 39.43 €  |
First lets implement the regions for these two lines.
We need an origin region (here DE-20) and two destination regions so a total of three region entries.

This is what our region sheet would look like:

| id  | client    | carrier | country | zipcode | city | airport | seaport | identifier_string |
| --- | --------- | ------- | ------- | ------- | ---- | ------- | ------- | ----------------- |
| 1   | Intellyse | Post    | DE      | 20      |      |         |         |                   |
| 2   | Intellyse | Post    | IT      | 00      |      |         |         |                   |
| 3   | Intellyse | Post    | IT      | 01      |      |         |         |                   |
Take note of how the id is just incremented by 1 each row. 
We only need DE-20 once as a region even if it appears in every route!
Next lets create the Tariff sheet:
- For the headers we have -30kg, -50kg, -75kg etc. in the original.
  Translated to our header structure these would be the headers for our file:

| id  | start_date | end_date | carrier | route | currency | service_type | 0_up_to_30[kg][kg] | 30_up_to_50[kg][kg] | 50_up_to_75[kg][kg] | 75_up_to_100[kg][kg] | 100_up_to_300[kg][kg] | 300_up_to_500[kg][kg] |
| --- | ---------- | -------- | ------- | ----- | -------- | ------------ | ------------------ | ------------------- | ------------------- | -------------------- | --------------------- | --------------------- |

For the routes we have from DE-20 to IT-00 and from DE-20 to IT-01 so our routes are
\[1,2] and \[1,3]

Lets fill in the route currency dates etc:

| id  | start_date | end_date   | client    | carrier | route | currency | 0_up_to_30[kg][kg] | 30_up_to_50[kg][kg] | 50_up_to_75[kg][kg] | 75_up_to_100[kg][kg] | 100_up_to_300[kg][kg] | 300_up_to_500[kg][kg] |
| --- | ---------- | ---------- | --------- | ------- | ----- | -------- | ------------------ | ------------------- | ------------------- | -------------------- | --------------------- | --------------------- |
| 1   | 2025-01-01 | 2025-12-31 | Intellyse | Post    | [1,2] | EUR      |                    |                     |                     |                      |                       |                       |
| 2   | 2025-01-01 | 2025-12-31 | Intellyse | Post    | [1,3] | EUR      |                    |                     |                     |                      |                       |                       |

Now as a final step we include the prices listed in the original table


| id  | start_date | end_date   | client    | carrier | route | currency | 0_up_to_30[kg][kg] | 30_up_to_50[kg][kg] | 50_up_to_75[kg][kg] | 75_up_to_100[kg][kg] | 100_up_to_300[kg][kg] | 300_up_to_500[kg][kg] |
| --- | ---------- | ---------- | --------- | ------- | ----- | -------- | ------------------ | ------------------- | ------------------- | -------------------- | --------------------- | --------------------- |
| 1   | 2025-01-01 | 2025-12-31 | Intellyse | Post    | [1,2] | EUR      | 38.7               | 44.64               | 50.38               | 57.27                | 41.82                 | 38.49                 |
| 2   | 2025-01-01 | 2025-12-31 | Intellyse | Post    | [1,3] | EUR      | 40.27              | 46.21               | 52.58               | 61.33                | 43.29                 | 39.43                 |

And with this the tariff and region sheets would be done for this case!

# HELP
If you encounter any cases which seemingly can't be translated into this structure please send an example case for the problem tariff to k.baumgartner@intellyse.com or write Kim Baumgartner on teams.
