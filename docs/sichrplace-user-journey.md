# SichrPlace User Journey: Flowchart

Source: `User-Journey.jpg`. Four swimlanes: Tenant, Landlord, Admin / Account Manager, Marketplace.
Dotted arrows (`-.->`) are cross-lane handoffs or attached detail.

```mermaid
flowchart LR

%% ================= TENANT =================
subgraph TENANT["Tenant journey"]
direction LR
T1["Tenant registration"] --> T2["Accept terms and conditions"]
T2 --> TD["Tenant Dashboard<br/>Profile creation, My Applications, Smartmatching,<br/>Tenant qualifying, Wishlist, Last seen offers, Messages"]
TD --> T3["Looking at apartment listings"]
T3 --> TR["Ratings"]
T3 --> T4["Messaging and booking application"]
T4 --> T5["Screening"]
T5 --> T6["Landlord accepts"]
T6 --> T7["Viewing time discussed with landlord<br/>and viewing request sent"]
T7 --> T8["Viewing done and apartment acceptable for tenant"]
T8 --> TV["Viewing footage stored for 3 months"]
T8 --> T9["Email group and generate contract<br/>and sign by landlord and tenant"]
T9 --> T10["Stripe Connect integration<br/>(maybe in Dashboard)"]
T10 --> T11["Rent schedule appearing in Tenant finances:<br/>days to pay in, amount"]
T11 --> T12["First month rent deposited"]
T12 --> T13["Tenant arrives, deposit is lifted"]
T13 --> T14["Landlord receives first rent"]
T13 --> T15["Recurring rent paying on due date;<br/>rent can be visually seen: what is still left to pay"]
T15 --> T16["Email 10 days before deadline to remind"]
T16 --> T17["Email 3 days before deadline"]
T17 --> T18["Email on deadline day"]
T10 --> T19["Recurring rent income 2% sent to<br/>SichrPlace bank payment account"]
T10 --> T20["Security deposit paid in on<br/>SichrPlace deposit account"]
T20 --> T21["Lifted when rent time is over"]
end

TD -.-> TDa["Messages: can message landlords directly.<br/>AI powered messaging-assistant tools later"]
TD -.-> TDb["Last seen offers: last 5 offers you<br/>directly clicked on and checked"]
TD -.-> TDc["Booking requests / My applications:<br/>status accepted, waiting, rejected"]
TD -.-> TDd["Smart Matching prescreen:<br/>Student yes/no, Gender male/female/other,<br/>Pet yes/no, Smoking yes/no"]
TD -.-> TDe["Profile Creation: photo or selfie (Verif?),<br/>Platform ID, ID, telephone, date of birth,<br/>place of birth, current address, Shufa?"]
TD -.-> TDf["Tenant qualifying?: change to tenant financial<br/>platform edge; see deadlines and pay-in amount"]
TD -.-> TDg["Wishlist: offers where you clicked<br/>the wishlist button"]

T4 -.-> BR["Booking request:<br/>- Stay duration: preferred move-in and move-out date; extend later?<br/>- Tenants: adults (name, relation status with applicant),<br/>children (age), pets (kind)<br/>- About tenant: hobbies, habits, interests, personality type<br/>- Moving in: reason (work, study, temporary stay, apprenticeship,<br/>internship), institution or company<br/>- Who pays the rent: myself, family, scholarship, company<br/>- Detailed reason for stay explanation"]

T9 -.-> TC["Contract generation (Tenant):<br/>Full name on passport, email, phone, current address,<br/>date of birth, place of birth, ID"]

%% ================= LANDLORD =================
subgraph LANDLORD["Landlord journey"]
direction LR
L1["Landlord registration"] --> L2["Accept terms and conditions"]
L2 --> LD["Landlord Dashboard<br/>Profile, Listed Apartments, Payments,<br/>Messages, Booking requests"]
LD --> L3["Listing an apartment"]
L3 --> L4["Communication for messages"]
L4 --> L5["Accepting or declining booking request via screening"]
L5 --> L6["Accepting viewing time"]
L6 --> L7["Let SichrPlace Account Manager in"]
L7 --> L8["Email group and sign generated contract"]
L8 --> L9["Tenant and apartment details from contract<br/>arrive at landlord tenant administration"]
L9 --> L10["See deposits"]
L10 --> L11["Check payments for each tenant<br/>and apartment administration"]
L11 --> L12["See dashboards: which times have more traffic,<br/>financial dashboard on income and profitability"]
end

LD -.-> LDa["Profile creation: photo or Verif selfie, Platform ID, ID,<br/>Are you a student, telephone, date of birth,<br/>place of birth, current address, company name if applicable,<br/>company address"]
LD -.-> LDb["Listing details: exact address; price, deposit, size,<br/>property type, furnished/unfurnished, rooms, single and double beds;<br/>amenities and extra services; description of apartment and area;<br/>full amenities list; availability move-in and move-out date;<br/>notice period; payment due date"]
L5 -.-> L5a["Booking requests shown in table format for easy comparison.<br/>Can only accept one at a time"]
L8 -.-> LC["Contract generation details: full name on passport, email, phone,<br/>current address, date of birth, place of birth, ID,<br/>company name and address if applicable,<br/>PLUS all apartment offer details, move-in and move-out date,<br/>and booking request"]
L9 -.-> LA["Landlord administration record: customer data, ID/passport number,<br/>DB timestamp, status (new, customer, contract signed,<br/>complete or missing data), monthly rental, utilities (warm/kalt),<br/>deposit (2 months rental fee), moving dates, notice period,<br/>payment due date (1-31), next due date (fractional payment),<br/>apartment or room master data, location, address, additional notes"]

%% ================= ADMIN =================
subgraph ADMIN["Admin / Account Manager"]
direction LR
A1["Admin"] --> AD["Dashboard"]
AD --> A2["Account Management"]
A2 --> A2v["Verification"]
AD --> A3["Viewing requests coming in"]
A3 --> A3a["Getting in touch with account managers<br/>on who can take that request"]
A3a --> A3b["Call landlord to confirm date and time"]
A3b --> A3c["Send email and write a code to make sure<br/>they open the door for the right individual"]
A3c --> A3d["Account Manager arrives; with phone or GoPro<br/>makes videos for all details in the apartment inside.<br/>Quick walk around the surrounding area.<br/>Never show the landlord's face. Video voice is not needed"]
A3d --> A3e["Send email with non-downloadable video link to tenant.<br/>Video after 3 days from link activation becomes unavailable"]
AD --> A4["Website user data management"]
A4 --> A4a["All apartment videos are held for 3 months<br/>in case they are needed again"]
A4a --> A4b["Strong data security and data storage is needed"]
AD --> A5["Communication automation"]
AD --> A6["Financial tracking"]
AD --> A7["Contract generation"]
end

A2v -.-> A2t["Tenant: photo or Verif selfie, ID, telephone,<br/>date of birth, place of birth, current address from user profile"]
A2v -.-> A2l["Landlord: photo or Verif selfie, ID, telephone,<br/>date of birth, place of birth, current address"]

%% ================= MARKETPLACE =================
subgraph MARKET["Marketplace user"]
direction LR
M0["Marketplace user"] --> M1["Log in or create an account (any)"]
M1 --> MB["Choose want to buy"]
MB --> MB1["Filter"] --> MB2["Click on offer"] --> MB3["Message or buy now"]
MB3 --> MB4["Pay in fee on deposit"] --> MB5["Receive item"] --> MB6["Click okay and transaction went through"]
M1 --> MS["Choose want to sell"]
MS --> MS1["Edit current item"]
MS --> MS2["Create a new offer"]
MS1 --> MS3["Receive messages for offers"]
MS2 --> MS3
MS3 --> MS4["Agree with buyer"] --> MS5["Deposit arrived but cannot reach it"]
MS5 --> MS6["Offload item"] --> MS7["Fee minus 2% is transferred"] --> MS8["Check item as sold out"]
end

%% ================= CROSS-LANE HANDOFFS =================
T4 -.->|"booking request"| L5
L5 -.->|"accepted"| T6
T7 -.->|"viewing request"| A3
L6 -.-> T7
A3e -.->|"video link"| T8
T9 -.-> L8
L8 -.-> T10
L9 -.-> L10
T20 -.-> L10
A7 -.-> T9
A7 -.-> L8
T11 -.-> A6

%% ================= STYLES =================
classDef tenant fill:#5ce1e6,stroke:#1a9aa0,color:#000
classDef landlord fill:#38b6ff,stroke:#1a74b0,color:#000
classDef admin fill:#ffbd59,stroke:#b87c1a,color:#000
classDef market fill:#c1ff72,stroke:#7aa82a,color:#000
classDef note fill:#fff,stroke:#999,stroke-dasharray:4 3,color:#000
class T1,T2,TD,T3,TR,T4,T5,T6,T7,T8,TV,T9,T10,T11,T12,T13,T14,T15,T16,T17,T18,T19,T20,T21 tenant
class L1,L2,LD,L3,L4,L5,L6,L7,L8,L9,L10,L11,L12 landlord
class A1,AD,A2,A2v,A3,A3a,A3b,A3c,A3d,A3e,A4,A4a,A4b,A5,A6,A7 admin
class M0,M1,MB,MB1,MB2,MB3,MB4,MB5,MB6,MS,MS1,MS2,MS3,MS4,MS5,MS6,MS7,MS8 market
class TDa,TDb,TDc,TDd,TDe,TDf,TDg,BR,TC,LDa,LDb,L5a,LC,LA,A2t,A2l note
```

## Assumptions
- Cross-lane links (dotted, labelled) are inferred from the content. The image has no arrows between lanes.
- Contract generation (Admin) feeds both the tenant and landlord sign steps.
- Viewing requests go to Admin, and the account-manager video goes back to the tenant before "viewing done".
- The Stripe/deposit branch is laid out as in the image: 2% rent fee, security deposit, release at end of rent time.
- Uncertain items from the image are kept with their "?" (e.g. "Verif?", "Shufa?", "maybe in Dashboard").
