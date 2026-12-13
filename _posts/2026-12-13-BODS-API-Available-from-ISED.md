# Another Win on Open Data to close out 2026 
> Canada's National Data gets a new foundational asset with ***Standards Conforming, Internationally Interoperable, Thoughtfully Architected*** Corporate Beneficial Ownership Data

- I happened to go to ISED's Corporations Canada API, but noticed a big update was available. 


<img width="500" height="547" alt="image" src="https://github.com/user-attachments/assets/1a87fae0-db60-449a-9006-d8d267e71c69" />

-There is a significant release for the Corporation API, which provides endpoints for the `Individuals with significant control`, more commonly known as Beneficial Ownership internationally. 


The API has options for a typical parameter API query, but also bulk data exports with 4 levels of granularity.  

> Dataset [String] :
>  1. `summary`: Basic corporate information.
>  1. `summary-history`: Basic corporate information including filings/history.
>  1. `expanded`: Basic information plus current directors and individuals of significant control (ISC).  
>  1. `expanded-history`: Expanded data including filings and historical directors/ISC.  

This bulk mode is a appreciated option for efficiently integrating BODS information as an enrichment to another large dataset without hammering the endpoint with 100,000s of API calls.

- The API requires registering for the ISED API Catalogue, then subscribe to the individual API, then create a api key for that service.
- It's a simple fixed API key - easy   

## Use Case 1: Grants 


- The first thing I decided to try was looking the ownership behind corporations that received GC Grants. 

I opened a colab notebook and told the Clanker:
 
  
  > * start with a new notebook
  > 
  > ```
  > get 'https\://apigateway-passerelledapi.ised-isde.canada.ca/cc/api/v1/bulk/corporations/expanded/data' \\\
  > -H 'Accept-Language: en-US,en;q=0.9,fr;q=0.8' \\\
  > -H 'Cache-Control: no-cache' \\\
  > -H 'Connection: keep-alive' \\\
  > -H 'DNT: 1' \\\
  > -H 'Origin: https\://api.ised-isde.canada.ca' \\\
  > -H 'Pragma: no-cache' \\\
  > -H 'Referer: https\://api.ised-isde.canada.ca/' \\\
  > -H 'Sec-Fetch-Dest: empty' \\\
  > -H 'Sec-Fetch-Mode: cors' \\\
  > -H 'Sec-Fetch-Site: same-site' \\\
  > -H 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36' \\\
  > -H 'accept: application/gzip' \\\
  > -H 'sec-ch-ua: "Chromium";v="158", "Not.A/Brand";v="24", "Google Chrome";v="158"' \\\
  > -H 'sec-ch-ua-mobile: ?0' \\\
  > -H 'sec-ch-ua-platform: "Windows"' \\\
  > -H 'user_key: xxxxxxxxxxxxxxxxxxxxx6f'
  >```
  > * then get [https://open.canada.ca/data/en/datastore/dump/1d15a62f-5656-49ad-8c88-f40ce689d831?format=json](https://open.canada.ca/data/en/datastore/dump/1d15a62f-5656-49ad-8c88-f40ce689d831?format=json)
  >
  > * create a jsonlines dataset with 1 line per grant (ref_number,owner_org) should be the composite unique ID per grant. Ammendments should be part of the record, (ref_number,amendment_number,owner_org) is the unique key per ammendment within a grant record. 
  > 
  > * Then keep only grants where atleast one ammendment has a valid recipient_business_number populated. trim anything after the first 9 integers i.e. 899226310RR0001 --> 899226310\
  > * Then add the Federal Corporations Data as part of the record per valid recipient_business_number in the amendments of the grants. 
  >
  > * Then we will create 1 one html file webapp for gisthost, that has a Web UI to view each corporation mentioned and their grants they've received.
  
  <img width="1225" height="877" alt="image" src="https://github.com/user-attachments/assets/7fe0cbb9-d605-43ad-9f50-019417d1ff9b" />
This uses the 550K out of 1.3M grants records that have a comprehendable usable value in the `recipient_business_number`. 

### After 2-3 interations we got the free Clanker built into Google Colab to build out a few features to explore the data

<img width="1170" height="860" alt="image" src="https://github.com/user-attachments/assets/a5468f19-e212-4286-8190-c1e35d248400" />

*There are also a lot of records with BN values that are populated with nuisance data.*   
***Its an optional field..*** Better to leave it blank than store: 0 or 99999999, or xxxxxxxx, or worse 'not applicable' when it's in the registry - definintion of misinformation. 

My challenge was pairing down the grants data to a few key fields and compressing it enough to have it embeddable in the html file, (I wanted this to be self contained and small enough for a single gist file.) 
Something like 2.5G of grants and 500MB of BODS data - this wasn't an ideal good use case to have the data embedded in the markup.

#### So Deliverable 1✅ - data is accessible 

## But what about standards conforming?  

The Beneficial Ownership Data Standard has a whole ecosystem of existing tooling and comptable applications.

- We can use the review tool to test the data conformance
[Data Review Tool](https://datareview.openownership.org/)
With a quick tweak the `expanded` bulk data export is validated structurally.

The data transform from the `expanded bulk format` to the BODs JSON is summarized to these mappings.
<img width="2092" height="1050" alt="image" src="https://github.com/user-attachments/assets/aa6336d2-75f6-4e8d-bc57-3189a46b9e97" />


- From there we can leverage the [BODS data visualiser](https://www.openownership.org/en/publications/beneficial-ownership-visualisation-system/bods-data-visualiser/) to render the BODS JSON into standardized representation with comprehensive design patterns to predictably depict a variety of semantically rich relations between entities.   

<img width="635" height="635" alt="bods (8)" src="https://github.com/user-attachments/assets/725b0d93-904a-4f64-b16d-562dbb9a8a11" />

### BOVS Based Data Explorer 

For this data exploration we used GPT6.2 SOL to output the app as a one-shot.   
This prompt was the input, with the previous work still loaded in the context.  
> The example looks good, now let's create a new 1file webapp that gets all the data from
> 
> curl -X GET "https\://apigateway-passerelledapi.ised-isde.canada.ca/cc/api/v1/bulk/corporations/expanded/data" \\\
> -H "accept: application/gzip" \\\
> -H "user_key: exxxxxxxxxxxxxxx6f"
>
> - discard any corporations not created under the Canada Business Corporations Act (CBCA)
>
> then has a search where you can find a corporatation, or indiviudal with significant control. Then use the dedicated visualization library to display the relationship in the nice UI library.&#x20;
>
> The diagrams should be able to show in **both an Owner or** **Entity** **Focus.** That is, they either:
>
> - Focus on selected Entities (at the ends of Chains), then trace backwards all of their Interested Parties.
> - Focus on selected Beneficial Owners (at the starts of Chains), and trace forwards all the Entities they are interested in.
>
> on a dedicated page, explain the data model starting from the API data and how it is transformed to BODS JSON 0.4&#x20;
>
> include the data embedded within the html, but stored in whatever format/compression/serialization is the best&#x20;
>
> it will be a 1 file gist using gisthost


. Recommendation 24 requires countries to ensure, as a necessary prerequisite for the identification of beneficial
ownership, that basic information on companies is obtained and recorded by the company registry
23. This should include the following:
i. the company name, proof of incorporation, legal form and status, the address
of the registered office, basic regulating powers (for example, memorandum
and articles of association), a list of directors a list of directors, and unique
identifier such as a tax identification number or equivalent (where this
exists)

<img width="297" height="410" alt="image" src="https://github.com/user-attachments/assets/5d5fffa9-b2de-4dbb-acad-8b8a8956aadf" />

Transparency and beneficial ownership (IO.5)
Since its last mutual evaluation, Canada has considerably advanced its framework for beneficial ownership transparency.
The country applies a multi-pronged approach to accessing BO information, enabling authorities to access it in a timely manner and supporting investigative needs.
The assessment however finds that the overall effectiveness is impacted by uneven implementation across provinces and territories.


Following the assessment, Canada received a roadmap of Key Recommended Actions to complete within three years.
These include strengthening the effectiveness of risk-based supervision, including of DNFBPs, continuing to progress implementation of a pan-Canadian corporate beneficial ownership framework, prioritising investigation and prosecution of complex professional and standalone money laundering cases in line with the country’s risk profile, and expanding asset recovery.

https://transparencyfabric.gleif.org/demo/
<img width="1095" height="577" alt="image" src="https://github.com/user-attachments/assets/41a6bedf-2991-4b11-9e19-534b1e5ab4d3" />

https://www.gleif.org/en https://www.opensanctions.org/ https://www.openownership.org/en/ 

https://datareview.openownership.org/
