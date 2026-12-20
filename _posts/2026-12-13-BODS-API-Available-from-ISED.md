# Another Open Data Win to Close Out 2026

> Canada’s national corporate transparency just got a fundamental upgrade with **standards-conforming, internationally interoperable, thoughtfully architected** Beneficial Ownership data.

While going in to use ISED’s Corporations Canada API recently, I noticed a major new release.

<img width="500" height="547" alt="image" src="https://github.com/user-attachments/assets/1a87fae0-db60-449a-9006-d8d267e71c69" />

The API now exposes endpoints for **Individuals with Significant Control (ISC)** data—more commonly known internationally as **Beneficial Ownership**.

## Beneficial Ownership and FATF Background 

<details> <summary> Optional Background </summary>


 
<img width="297" height="410" alt="image" src="https://github.com/user-attachments/assets/5d5fffa9-b2de-4dbb-acad-8b8a8956aadf" />
  
Canada’s reputation as a destination for money laundering and a safe haven for terrorist financing became a growing reputational liability during the 2010s and early 2020s, with TD Bank’s $3 billion fine for AML failures marking the apex of the `#SnowWashing` era. Well before the TD fine, reforms were already underway—but the flash-to-bang time from announcement to real-world behaviour change is rarely immediate.

Internationally, FATF **Recommendation 24** requires countries to ensure that company registries obtain and record basic corporate information as a prerequisite for identifying beneficial ownership. That baseline includes:

- Company name, proof of incorporation, legal form, and status
- Registered office address and basic regulating powers (e.g., memorandum and articles of association)
- List of directors
- Unique identifier, such as a tax ID (where applicable)

In 2016, Canada was placed under enhanced follow-up status, taking roughly five years to implement sufficient reforms to return to regular follow-up. As the fall 2026 FATF Mutual Evaluation of Canada approached, specialist industry publications discussed the risk of regressing to heightened monitoring—or even landing on the "grey list." That concern was aggravated by an unpredictable relationship with the U.S. and commentary from former Pentagon officials like Michael Rubin arguing that Canada should be grey-listed as geopolitical tensions with India and Canadian activists of Indian heritage turned kinetic. Delivering technical interoperability and public access to BODS data checks off a major deliverable hanging over Canada’s FATF follow-up action items.




**2026 Report Summary:**

Since its last mutual evaluation, Canada has significantly advanced its beneficial ownership transparency framework, using a multi-pronged approach that gives authorities timely access to data for investigative needs. However, the assessment noted that overall effectiveness is still limited by uneven implementation across provinces and territories.

Following that assessment, Canada received a three-year roadmap of key recommended actions, including:

- Strengthening risk-based supervision (including for DNFBPs)
- Continuing to build out a pan-Canadian corporate beneficial ownership framework
- Prioritizing the investigation and prosecution of complex, professional, and standalone money laundering cases
- Expanding asset recovery

</details>


## How the API Works

Alongside standard parameterized queries, the API offers **bulk data exports** across four levels of granularity:

> `Dataset [String]`:
>
> 1. `summary` — Basic corporate information.
> 2. `summary-history` — Basic corporate information, including filings and history.
> 3. `expanded` — Basic information plus current directors and Individuals with Significant Control (ISC).
> 4. `expanded-history` — Expanded data, including filings and historical directors/ISC.

Having a bulk mode is a huge win: it lets you enrich other large datasets with Beneficial Ownership Data Standard (BODS) information efficiently, without hammering the API with hundreds of thousands of individual requests.

Getting started is straightforward: register for the [ISED API Catalogue](https://api.ised-isde.canada.ca/en), subscribe to the Corporations Canada API, and generate a simple, fixed API key.

## Use Case 1: Tracking Federal Grants

The first thing I wanted to test was tracing the ownership behind corporations that have received Government of Canada grants.

I spun up a Google Colab notebook and prompted the built-in AI assistant ("the Clanker"):

> * Start with a new notebook.
> * Fetch the bulk corporate data:
>
> ```
> curl -X GET 'https://apigateway-passerelledapi.ised-isde.canada.ca/cc/api/v1/bulk/corporations/expanded/data' \
>   -H 'accept: application/gzip' \
>   -H 'sec-ch-ua: "Chromium";v="158", "Not.A/Brand";v="24", "Google Chrome";v="158"' \
>   -H 'sec-ch-ua-mobile: ?0' \
>   -H 'sec-ch-ua-platform: "Windows"' \
>   -H 'user_key: xxxxxxxxxxxxxxxxxxxxx6f'
> ```
>
> * Fetch the Open Canada Grants & Contributions dataset: `https://open.canada.ca/data/en/datastore/dump/1d15a62f-5656-49ad-8c88-f40ce689d831?format=json`
> * Create a JSON Lines (`.jsonl`) dataset with one line per grant, using `(ref_number, owner_org)` as the composite unique ID. Nest amendments inside the record using `(ref_number, amendment_number, owner_org)` as the unique key per amendment.
> * Keep only grants where at least one amendment has a valid `recipient_business_number`. Trim anything after the first 9 digits (e.g., `899226310RR0001` → `899226310`).
> * Join the Federal Corporations data to each valid `recipient_business_number`.
> * Generate a single-file HTML web app (for gisthost) with a UI to browse each corporation and the grants it has received.

---

<img width="1225" height="877" alt="image" src="https://github.com/user-attachments/assets/7fe0cbb9-d605-43ad-9f50-019417d1ff9b" />

This matched roughly **550,000 of the 1.3 million** grant records that contained a usable `recipient_business_number`.

### Iterating in Colab

After two or three quick iterations, Google Colab’s free assistant built out a working set of interactive exploration features:

<img width="1170" height="860" alt="image" src="https://github.com/user-attachments/assets/a5468f19-e212-4286-8190-c1e35d248400" />

🚨 **Thousands of Gs&Cs records contain nuisance data in the Business Number field.**
 - *Note for data stewards:* It is far better to leave a field blank than to fill it with `0`, `99999999`, `xxxxxxxx`, or `"not applicable"`—especially for companies that have full, active records in Corporations Canada’s database. That is the textbook definition of misinformation.


The main technical hurdle was paring down the dataset to a few essential fields and compressing it enough to embed directly inside a single HTML gist. With ~2.5 GB of grants data and ~500 MB of corporate data, embedding raw files in markup isn't ideal.

**Deliverable 1 ✅ — The data is accessible.**
------------------------------------------------
## But Is It Standards-Conforming?

The **Beneficial Ownership Data Standard (BODS)** comes with a mature ecosystem of existing tooling and compatible applications.

Using Open Ownership’s [Data Review Tool](https://datareview.openownership.org/), we can test structural conformance. With just a minor tweak, the `expanded` bulk export passes structural validation. Here is a summary of the mappings from the `expanded` bulk format to BODS JSON:

<img width="1092" height="525" alt="image" src="https://github.com/user-attachments/assets/aa6336d2-75f6-4e8d-bc57-3189a46b9e97" />

From there, we can plug the output directly into the [BODS Data Visualiser](https://www.openownership.org/en/publications/beneficial-ownership-visualisation-system/bods-data-visualiser/) to render standardized, semantically rich ownership diagrams:

<img width="635" height="635" alt="bods (8)" src="https://github.com/user-attachments/assets/725b0d93-904a-4f64-b16d-562dbb9a8a11" />

## Use Case 2: Using the BODS Tooling Ecosystem to Explore the Data

### Building a BOVS-Based Data Explorer

For the second prototype, I used GPT-6.2 SOL to generate the entire app in a single shot, keeping the previous notebook context loaded:

> The example looks good. Now create a new single-file web app that pulls all data from:
>
> ```
> curl -X GET "https://apigateway-passerelledapi.ised-isde.canada.ca/cc/api/v1/bulk/corporations/expanded/data" \
>   -H "accept: application/gzip" \
>   -H "user_key: exxxxxxxxxxxxxxx6f"
> ```
>
> * Discard any corporations not created under the Canada Business Corporations Act (CBCA).
> * Include a search interface for both corporations and Individuals with Significant Control, paired with the dedicated visualization library to display relationships.
> * Support **both Entity Focus and Owner Focus** in the diagrams:
>   * **Entity Focus:** Start at the selected entity (end of the chain) and trace backward to all interested parties.
>   * **Owner Focus:** Start at the selected beneficial owner (start of the chain) and trace forward to all entities they have an interest in.
> * Add a dedicated documentation page explaining the data model and how the raw API export is transformed into BODS JSON 0.4.
> * Embed the data directly inside the HTML using the most efficient compression/serialization format available, packaged as a single gist file for gisthost.

----------

### Entity Focus (view the graph based on the company)

<img width="945" height="890" alt="image" src="https://github.com/user-attachments/assets/a3944662-0ac5-4e43-a29d-8f3f873bed56" />

### Owner Focus (view the graph based on an owner)

<img width="985" height="885" alt="image" src="https://github.com/user-attachments/assets/4c974cea-49ef-45a2-bdb2-f3a047eafa2f" />

### Output: Disposable Webapp

The application created through this exploratory data analysis is a static snapshot in time as of 2026-12-12.

This self-contained 1file-webapp is available as a static site from [Federal Ownership Explorer](https://patlittle.github.io/assets/federal-ownership-explorer.html) for anyone to explore. It is an ephemeral artefact of the exploratory process—a disposable, one-time-use output rather than something built for enduring value.

### Federal Ownership Explorer Window
<iframe
  src="https://patlittle.github.io/assets/federal-ownership-explorer.html"
  title="BODS embedded page"
  width="1600"
  height="1200"
  loading="lazy"
></iframe>

## Right on Time: Interoperability at Inception for the Debt Forgiveness Registry

The timing of this release couldn't be better—Bill C-230 received Royal Assent earlier this week:

<img width="1042" height="640" alt="image" src="https://github.com/user-attachments/assets/b2742f7d-338d-409f-ac62-f9ccb2d74b9b" />

With the **debt forgiveness registry** slated to be created, having live, bulk, BODS-conforming corporate data available right now creates a rare opportunity to build **interoperability at inception**.

In government IT, data standards and cross-registry linking are too often treated as an expensive, brittle retrofit—resulting in the exact kind of nuisance data (`0`, `99999999`, `"not applicable"`) we just saw in the Grants & Contributions dataset. By designing the debt forgiveness registry to integrate directly with Corporations Canada’s ISC/BODS API from day one, teams can:

- **Validate entities at the point of entry:** Anchor federal Canadian corporate records to a verified 9-digit Business Number or CBCA identifier rather than free-text fields. *(This won't provide full coverage of every entity, but it is a strong start.)*
- **Reuse existing open tooling:** Because the underlying corporate data already aligns with BODS 0.4, the new registry inherits compatibility with the broader Open Ownership ecosystem—a huge force multiplier for data users.


### Further Reading & Ecosystem Links

- [GLEIF Transparency Fabric Demo](https://transparencyfabric.gleif.org/demo/)

<img width="1095" height="577" alt="image" src="https://github.com/user-attachments/assets/41a6bedf-2991-4b11-9e19-534b1e5ab4d3" />

Integrating GLEIF, OpenSanctions, and Open Ownership (BODS) illustrates the direction of travel so data decision-makers can paddle the canoe roughly in the same direction.

[GLEIF – Global Legal Entity Identifier Foundation](https://www.gleif.org/en) | [OpenSanctions](https://www.opensanctions.org/) | [Open Ownership](https://www.openownership.org/en/)

- [BODS Data Review Tool](https://datareview.openownership.org/)

## Digital Public Goods

- Canada is a new member of the Digital Public Goods alliance, and so far after 6 months of membership Canada has not updated any action plan priorities CDS established.
<img width="625" height="907" alt="image" src="https://github.com/user-attachments/assets/89867126-a0b4-41a6-82ec-25d982a245f4" />

- BODS is one of a handful of interoperable Open Standards recommended by DPG that Digital pubic goods should conform to.  
<img width="860" height="535" alt="image" src="https://github.com/user-attachments/assets/f56b1c79-7448-460f-b782-37be7c3ae48b" />

- Along with other Open Data ecosystem standards, some of which Canada aligns to.
<img width="642" height="731" alt="image" src="https://github.com/user-attachments/assets/4c8bde25-ac8d-49cd-b11d-7ab8b3be1173" />
   - IATI: Finance, GAC, IDRC use to report international aid data, far better data architecture than what was GC Grants uses.
   - EITI: NRCan devotes $10Ms to support countries to adopt.. Does Canada use it then? No way - we prefer artisanal home baked data standards to fit our eclectic taste.
   - OCDS: In use for public procurement in 50+ Eurpoean states, Quebec, Montreal, Australia, Mexico, Brazil, Chile, Kenya, Nigreria, Uganda, Ukraine, etc., etc. What about Canada!? We did a pilot several years ago..
   - 360giving: Not used outside of the UK, however similar to Gc&Cs - candidate for extending with a Canadian Application Profile  

