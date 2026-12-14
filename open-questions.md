# Open questions: first-pass answers

First-pass answers to the open questions in the [README](README.md), researched in December 2026 with Claude. Treat
every number here as an order-of-magnitude estimate: the point is to find out which parts of the concept are cheap,
which are expensive, and which are blocked. Sources are linked inline; anything marked "assumption" is a judgement
call, not a sourced figure.

## Short answers

- **Rain and the conveyor:** yes, rain is an issue, but a solvable one (enclose the line and move sealed totes
  instead of loose items). Rain is not the conveyor's biggest problem; cost, complexity and the lack of any working
  precedent are.
- **Major problems:** five stand out. The governance model is not legal for a US city, the conveyor has no
  precedent and a history of failures in smaller forms, fire and accessibility codes change the street and roof
  design, the up-front capital is very large, and the plan has no answer yet for jobs, regional transport or
  mobility for people who cannot walk 30 minutes.
- **Population:** roughly 100,000 to 250,000; about 150,000 at a central estimate.
- **Taxes:** running the public services costs roughly $5,000 to $10,000 per resident per year, about 9% of income
  at the central estimate. The bigger number is paying for construction, about $55 to $90 billion, which has to
  come back as rent of very roughly $3,100 to $4,000 per household per month.
- **US regulatory process:** there is no single process. A city like this would be built as private land under a
  county, with a special district for infrastructure, and incorporated later if at all. An unelected ruler of a
  real municipality is not available anywhere in the US.
- **Precedents:** the whole package has never been built. The closest designs on paper are Ebenezer Howard's Garden
  City (1898) and Walt Disney's original EPCOT (1966). Most individual pieces exist somewhere, except the conveyor.
- **Locations:** in the US, the Gulf and south Atlantic coastal plain (Florida, coastal Alabama, Georgia, South
  Carolina, east Texas), Puerto Rico and Hawaii. The site needs to sit beside an existing metro area, on high
  ground, outside wetlands.

## The central case used below

These assumptions turn the README's description into numbers. Change them and the answers move.

- A circle 3 miles across is 7.07 square miles (18.3 km2, about 4,500 acres).
- 10% of that is the central civic circle and its ring park; 3% is the edge nature path and garages. The remaining
  87% (15.9 km2) is urban fabric.
- Buildings cover 55% of the fabric; streets, alleys, pocket parks and borough spaces take the rest (assumption).
  Touching buildings still need daylight on two sides, which limits them to rows about 12 to 15 m deep and is why
  coverage cannot go much higher.
- That gives 8.8 km2 of building footprint and 17.5 million m2 (about 189 million sq ft) of floor area over two
  storeys.
- The upper floor is all residential and 40% of the ground floor is residential (assumption). 80% of gross floor
  area is usable (assumption).

## 1. Is rain an issue for the conveyor network?

Yes. Standard warehouse conveyor is an indoor product: one large US maker states its conveyors ["are not designed
or warranted for outdoor use"](https://blog.hytrol.com/how-climate-conditions-impact-conveyor-selection). Left open
to the weather in a warm, wet climate, the problems are:

- **The cargo.** Cardboard, paper bags and groceries cannot sit in rain. This alone forces either a roof over the
  line or sealed containers.
- **Traction and tracking.** Wet belts slip and mistrack, and wet rollers lose grip on parcels, especially on
  inclines.
- **Sensors and controls.** Sorting depends on photo-eyes and scanners, which misread through water droplets,
  condensation and mildew.
- **Corrosion and rot.** Bearings, chains and frames corrode faster in humid, salty air, and warm damp enclosures
  grow mould. Heat and UV age belts and plastics.
- **Storms.** Warm, wet parts of the US are hurricane country. A roof-level structure hundreds of kilometres long
  has to survive wind and flying debris, and lightning protection matters for a continuous metal network.

All of this has known fixes. Motors and drives rated for washdown exist ([IP66 and
IP67](https://www.abb.com/global/en/areas/motion/drives/expertise-technology/ip66-protection)), and mining and
airport conveyors run outdoors inside hoods or enclosed galleries. The practical design is:

- Enclose the line in a covered gallery that drains and can be opened for maintenance.
- Move everything in standard sealed, tagged totes rather than as loose items. That also solves the hygiene problem
  of trash and groceries sharing a belt, and makes routing and tracking far simpler.
- Use stainless or coated components and outdoor-rated electrics throughout.
- Consider letting the gallery double as a continuous awning over the walkway below, so the same structure shelters
  pedestrians from rain and sun.

Expect weatherproofing to add materially to the cost (no solid per-metre figure for enclosed outdoor parcel
conveyor was found). Rain is a cost and maintenance problem, not a blocker. The harder conveyor problems are in the
next section.

## 2. Are there any obvious major problems with the proposal?

Yes. In rough order of severity:

**1. The governance model is not legal for a US city, and has a poor record where tried.**

- No US state allows a general-purpose municipality to be headed by an unelected individual, and only a government
  can levy taxes. Section 5 covers the detail.
- When one party is landlord, government and often employer, disputes have nowhere to go. Pullman, Illinois failed
  exactly this way: the company cut wages in 1894, held rents, and a court later [ordered the town
  sold](https://en.wikipedia.org/wiki/Pullman,_Chicago).
- If the city owns every building, losing a lease means leaving the city. Residents also build no home equity,
  which is how most American households build wealth; that will narrow who is willing to move in.
- There is no succession plan for the dictator. Walt Disney's EPCOT city [was abandoned after he
  died](https://en.wikipedia.org/wiki/EPCOT_(concept)).
- Non-binding polls only hold while people believe they are listened to. Auroville's appointed board and its
  residents' assembly ended up [in India's Supreme
  Court](https://www.livelaw.in/amp/top-stories/auroville-residents-have-no-right-to-be-part-of-councilcommittee-formed-by-foundations-governing-body-supreme-court-286621).

**2. The conveyor network is the least proven and riskiest element.**

- No city-scale conveyor delivery system has ever been built. Smaller relatives have mostly failed on cost against
  ordinary vehicles: the [Chicago freight tunnels](https://en.wikipedia.org/wiki/Chicago_Tunnel_Company), London's
  [Mail Rail](https://en.wikipedia.org/wiki/London_Post_Office_Railway),
  [Magway](https://www.thegrocer.co.uk/news/pipe-dream-dead-for-martin-lewis-backed-tech-firm-magway/697796.article)
  and Switzerland's [Cargo Sous
  Terrain](https://www.swissinfo.ch/eng/emissions-reduction/switzerland-halts-work-on-futuristic-underground-freight-transport-facility/90045784).
- The closest cautionary tale is Denver airport's automated baggage system: about $230 million, a 16-month delay to
  the airport's opening, and [scrapped in 2005](https://calleam.com/WTPF/?p=9868) because maintenance cost more
  than handling bags by hand. That system served one building complex. This one would serve about 60,000 homes plus
  every business.
- Scale: reaching every building means roughly 600 to 700 km of line (the total length of the building rows), with
  a diverter at every address.
- Roof level is directly above the bedrooms of the "guaranteed residential" top floor, so noise and vibration
  matter around the clock.
- It competes for the same roof space as the walkways, gardens and any solar panels.
- Food and trash moving through warm enclosed galleries will attract rats and insects.
- The alternative is cheap and proven: car-free Zermatt runs on [small electric service
  vehicles](https://en.wikipedia.org/wiki/Zermatt).
- A cheaper version worth testing: run the conveyor only to one hub per borough (about 1,000 hubs instead of 60,000
  or more endpoints) and cover the last 100 m by hand cart. Vacuum tubes for trash are a separate, proven
  technology, although [Songdo's
  system](https://www.koreajoongangdaily.com/business/ifez-yeonsu-district-settle-waste-collection-dispute/11871764)
  spent years in a dispute over who pays to run it.

**3. Fire, accessibility and building codes reshape the streets and roofs.**

- Fire access: the model fire code wants a fire road within 150 ft of every ground-floor exterior wall, 20 ft wide,
  with 13 ft 6 in of clearance and an all-weather surface ([IFC 503, as adopted by one Texas
  city](https://pasadenatx.gov/DocumentCenter/View/1440/International-Fire-Code---Fire-Department-Access-PDF)).
  "Narrow gaps" and "a limited set of roads equipped for vehicles" do not meet that. In practice it means a grid of
  20 ft lanes roughly every 90 m, which is compatible with a car-free city (Culdesac Tempe [widened its main path
  to 26 ft](https://planning.org/planning/2024/apr/bringing-culdesacs-car-free-vision-into-focus/) for this reason)
  but has to be designed in. Bridges and conveyor crossings must clear the lanes.
- Natural surfaces: accessible routes must be ["stable, firm, and slip
  resistant"](https://www.access-board.gov/ada/guides/chapter-3-floor-and-ground-surfaces/). Bare earth in a wet
  climate is mud. Stabilised or permeable paving can keep the look.
- Rooftop walkways: as public routes they need step-free access, which means public elevators or long ramps
  throughout the network, and roofs engineered and waterproofed for crowds.
- Rooftop walkways put a public path over every home and past every upper window: privacy, noise and security are
  real costs for the people underneath.
- The ground is already car-free, so it is not obvious what problem a second pedestrian level solves. Second levels
  tend to drain life from the street
  ([Minneapolis](https://www.startribune.com/once-celebrated-the-skyways-of-minneapolis-are-now-being-blamed-for-downtowns-empty-streets/600334258))
  and fail unless built complete with destinations on that level ([London's
  Pedway](https://en.wikipedia.org/wiki/City_of_London_Pedway_Scheme)). Roofs may work better as a connected park
  than as primary circulation.

**4. The capital cost is very large and the design resists phasing.**

- Construction is on the order of $55 to $90 billion (section 4). No private new-city effort in the US has
  assembled anything close: Telosa has [no
  site](https://www.dezeen.com/2025/08/21/telosa-city-big-marc-lore-big-usa-city-images/) and California Forever is
  nine years in [without
  approval](https://www.kqed.org/news/12106420/california-forever-isnt-on-the-ballot-but-its-looming-large-over-local-elections).
- The city has to work when it is 5% built, but the conveyor and roof networks only pay off when complete.
- A realistic first step is a pilot the size of Culdesac Tempe: about 16 acres and 1,000 residents, which is six or
  seven boroughs.

**5. Jobs, regional transport and mobility inside the city are missing.**

- About 150,000 residents need something like 70,000 jobs. Ground-floor space suits shops, offices and workshops,
  but not industry, logistics or large institutions. If many residents commute out, they do it by car from the edge
  garages.
- Garages: even at half a car per household, that is about 30,000 spaces (four garages of 7,500 each), and a
  resident can live a 30-minute walk from their car. Vauban in Freiburg makes edge parking work at 5,000 residents
  [by making owners buy a garage space](https://en.wikipedia.org/wiki/Vauban,_Freiburg) and by having a tram.
- The site needs a rail or rapid bus link to a neighbouring metro area from day one.
- Walking is the only mode described. The edge is 30 minutes on foot from the centre, in heat and rain. Elderly and
  disabled residents, small children and anyone carrying things need bikes, mobility scooters and some form of
  small electric shuttle.
- Putting all schools in the centre means six-year-olds walking up to 1.5 miles each way. Primary schools and
  clinics probably belong in the neighbourhoods.

**Smaller issues worth noting:**

- **Fixed capacity.** A two-storey cap and a fixed boundary mean the city cannot grow. Once full, either rents rise
  or waiting lists form.
- **Borough count.** At 150 people each there are about 1,000 boroughs, each roughly one city block. A thousand
  separate tax-setting bodies is heavy; a middle tier of districts (10 to 20 boroughs) would help.
- **Leasehold erosion.** Where a public body owns all the land, leaseholders eventually vote or lobby to buy it or
  stop paying for it: Canberra [abolished its land rent in
  1970](https://www.lincolninst.edu/publications/articles/myths-realities-public-land-leasing/) and Letchworth
  residents [won the right to buy freeholds in 1967](https://en.wikipedia.org/wiki/Letchworth).
- **Climate.** "Warm and wet" in the mainland US also means months of oppressive heat, hurricanes, flooding and
  mosquitoes. Shade and covered routes matter as much as greenery.
- **Tourism.** A unique car-free city will attract day visitors. Venice's historic centre has fallen from 174,000
  residents in 1951 to under 50,000, and the city now [charges day-trippers an entry
  fee](https://www.euronews.com/2026/03/30/venice-daytripper-fee-to-return-in-2026-when-will-visitors-have-to-pay).
- **One-way roads.** East-to-west only is fine for deliveries, but emergency vehicles need to ignore it.

## 3. Roughly how many people would a city of this size and density fit?

About 150,000 at the central estimate, within a range of roughly 100,000 to 250,000. The central case gives 9.8
million m2 of usable residential floor area; population then depends on how much space each person gets.

| Building coverage of the urban fabric | US space standard (73 m2 per person) | Between US and Europe (65 m2) | German standard (49 m2) | French or Japanese standard (about 40 m2) |
| --- | --- | --- | --- | --- |
| 45% | 110,000 | 123,000 | 163,000 | 201,000 |
| 55% (central) | 135,000 | 151,000 | 199,000 | 245,000 |
| 65% | 159,000 | 178,000 | 236,000 | 290,000 |

Space standards are from the [US
EIA](https://www.eia.gov/consumption/residential/data/2024/hc/pdf/HC10.9_2024.pdf),
[Destatis](https://www.destatis.de/DE/Presse/Pressemitteilungen/2025/09/PD25_336_31231.html) and
[INSEE](https://www.insee.fr/fr/statistiques/1287961).

Cross-checks:

- 150,000 people is about 8,200 per km2 (21,000 per square mile) over the whole circle. A rowhouse tract in South
  Philadelphia [reaches 41,000 per square
  mile](https://censusreporter.org/profiles/14000US42101002802-census-tract-2802-philadelphia-pa/), so the estimate
  is conservative for the housing type. It is lower here because of the civic centre, the parks and the commercial
  ground floor.
- Ebenezer Howard planned 32,000 people on a 1,000-acre circular town. Scaled to this circle's area that is about
  145,000.

What 150,000 people implies:

- About 60,000 households and about 1,000 boroughs.
- About 22,000 public school pupils (14.8% of population,
  [NCES](https://nces.ed.gov/fastfacts/display.asp?id=372)).
- A hospital of roughly 350 to 400 beds (2.3 to 2.7 beds per 1,000 people,
  [AHA](https://www.aha.org/statistics/fast-facts-us-hospitals)).

## 4. What would taxes need to be like to support the public infrastructure?

There are two separate bills: building the city, and running it.

**Building it: roughly $55 to $90 billion (central estimate about $70 billion).**

| Item | Estimate | Basis |
| --- | --- | --- |
| Buildings, 189 million sq ft | $47 to $71 billion | $200 to $300 per sq ft hard cost ([RLB, Miami multifamily, Q4 2025](https://www.rlb.com/wp-content/uploads/sites/4/2026/01/Q4-2025_QCR.pdf)) plus 25% soft costs (assumption) |
| Conveyor, 600 to 700 km | $3 to $10 billion | From about $4,900 per m (warehouse-grade, [vendor rule of thumb](https://jhfoster.com/automation-blogs/how-much-does-it-cost-to-install-a-conveyor-system/)) to about $14,800 per m ([airport baggage system](https://airportimprovement.com/node/6973)); weatherproofing extra |
| Roads, utilities, drainage, parks | $3 to $6 billion | Assumption |
| Schools for about 22,000 pupils | about $1.5 billion | Assumption |
| Roof bridges and public elevators | about $1 billion | About 3,000 bridges and 1,000 to 2,000 elevators (assumption), priced from [bridge](https://pedbikesafe.org/bikesafe/countermeasures_detail.cfm?CM_NUM=2) and [elevator](https://floridabuilding.org/fbc/commission/FBC_1024/Acc_Adv_Council/679/679_3_COST_EST_COMPLI_WAV679-R0-OtisProposal.pdf) benchmarks |
| Edge garages, about 30,000 spaces | about $1 billion | Assumption |
| Hospital, 350 to 400 beds | $0.7 to $0.8 billion | About [$2 million per bed](https://revistamed.com/hospital-construction-pipeline-swells-to-79m-square-feet/) |

- Because the city owns every building, this is recovered as rent, not tax. Financed at 5% over 40 years
  (assumption), $55 to $70 billion costs $3.2 to $4.1 billion a year.
- That is $21,000 to $27,000 per resident per year, or 28% to 35% of average US personal income ([$76,994 per
  person in 2025](https://fred.stlouisfed.org/data/A792RC0A052NBEA)).
- With commercial tenants carrying about 30% of the floor area, residential rent works out at very roughly $3,100
  to $4,000 per household per month, for a home of about 1,750 sq ft. That is in line with new housing in expensive
  US metros, not cheaper.
- The levers are smaller homes (European space standards cut the cost per person by a quarter to a third), cheaper
  capital, and a cheaper conveyor.

**Running it: roughly $5,000 to $10,000 per resident per year (central estimate about $7,000).**

| Service | Per resident per year | Basis |
| --- | --- | --- |
| Schools | about $2,600 | [$17,619 per pupil](https://www.census.gov/newsroom/press-releases/2026/school-system-finances.html), if the city paid the whole cost |
| Ordinary city services (public safety, parks, administration, streets) | $1,500 to $3,000 | Assumption; city general funds alone run [about $900 to $1,300](https://www.nlc.org/article/2025/06/18/population-growth-municipal-fiscal-outlook-growing-cities-higher-revenues-healthier-reserves/) |
| Conveyor operation and maintenance | $700 to $3,300 | 2% to 5% of capital cost a year (Denver's system ran at about 5%) |
| Public roofs, bridges, elevators and extra greenery | $300 to $700 | Assumption |

- At $7,000 per resident the city needs about $1.05 billion a year, which is about 9% of residents' personal
  income, or about $17,500 per household.
- For comparison, the average US state and local tax burden is [11.2% of
  income](https://taxfoundation.org/data/all/state/tax-burden-by-state-2022/). So the running cost is comparable to
  a normal American state-and-local tax bill.
- The catch is that residents would still owe state and county taxes on top (and federal income tax). In practice
  the state would fund part of the schools, which lowers the city's share.
- The hospital is left out because US hospitals are funded mainly by patient revenue.
- Tourism taxes help at the margin. A city's share of hotel tax is usually a single-digit percentage of the room
  rate (most Texas cities are [capped at 7%](https://texas.public.law/statutes/tex._tax_code_section_351.003)), and
  in Florida it is [a county tax](https://www.flsenate.gov/Laws/Statutes/2024/125.0104), not a city one.
- What households get back: owning and running a car costs [$12,863 a
  year](https://mwg.aaa.com/news/press-release/september-15-2026) (AAA, 2026). A household that gives up one car
  saves roughly three times its share of the conveyor's running cost at the mid-range estimate.

**How to levy it.** A city income tax is the wrong tool for the places this city could be built: local income taxes
exist in only [16 states](https://taxfoundation.org/research/all/state/local-income-taxes-2023/), and Florida,
Texas, Louisiana and Georgia are not among them. Since the city owns all the land, the natural tool is ground rent:
one payment that covers both the building and the services, set by lease. That is how Howard's Garden City was
meant to work, and how Hong Kong [funded about half its
infrastructure](https://www.lincolninst.edu/publications/articles/myths-realities-public-land-leasing/). Business
"income tax" becomes percentage rent, which is standard in commercial leases. Borough taxes become something like
homeowner association dues.

## 5. What does the US regulatory process look like? Does it even exist?

There is no single process for founding a city. This is a summary of research, not legal advice.

**How new places get approved**

- Municipalities are created under state law, and every statute checked assumes residents already live there to
  petition and vote. Florida requires [a special act of the Legislature and, in most counties, at least 5,000
  people](https://www.flsenate.gov/Laws/Statutes/2026/Chapter165/All); Texas requires [an election called on the
  application of 50 voters](https://texas.public.law/statutes/tex._local_gov't_code_section_7.001).
- So a from-scratch city starts as private land under a county: the developer negotiates zoning and a master plan
  with the county, builds, and incorporates later if at all. SpaceX's Starbase did this, [incorporating by a 212 to
  6 vote in 2025](https://www.texastribune.org/2025/05/03/spacex-starbase-texas-vote-elon-musk).

**The benevolent dictator**

- A general-purpose local government must answer to voters. The Supreme Court applies one person, one vote to local
  bodies with general powers ([Avery v. Midland County](https://www.law.cornell.edu/supremecourt/text/390/474)),
  and state constitutions require elected councils (for example
  [Florida's](https://codes.findlaw.com/fl/florida-constitution1968-revision/fl-const-art-8-sect-2/)).
- Landowner-controlled special districts are allowed, but only for narrow purposes such as water or drainage ([Ball
  v. James](https://www.law.cornell.edu/supremecourt/text/451/355)).
- Disney's Reedy Creek district was the most powerful example, and Florida [replaced its board with state
  appointees in 2023](https://flsenate.gov/Session/Bill/2023B/9B/Analyses/2023h00009B.rc.PDF). What a legislature
  grants it can take back.
- The founder can still control a great deal as the owner. A private landlord can set lease terms: no private cars,
  no subleasing, no short-term lets. But a private owner cannot tax; it can only charge rent and fees.
- A fully owned town is still bound by the Constitution in its public spaces ([Marsh v.
  Alabama](https://www.law.cornell.edu/supremecourt/text/326/501)), and by fair housing and tenant law.

**The most workable structure**

- A private entity (a company, trust or foundation) owns the land and buildings and governs by lease.
- A special district finances and runs the infrastructure. In Florida this is a Community Development District: it
  can issue bonds and levy assessments, but it has no police power, and its board [passes from the landowner to
  resident voters](https://www.flsenate.gov/Laws/Statutes/2026/190.006) after 6 to 10 years. Texas has municipal
  utility districts.
- Optionally, incorporate as a city once residents exist, accepting an elected council while the owner keeps its
  influence through ownership.
- Many states cap lease length at 99 years (Louisiana [does](https://legis.la.gov/LEGIS/Law.aspx?d=109740)), so
  "lifetime" leases would be long renewable leases.

**Permits that set the timeline**

- Land-use approval from the county and state. Babcock Ranch in Florida took [about 12
  years](https://babcockranch.com/timeline/) from land purchase to first residents. California Forever started
  buying land in 2017 and still has no approval.
- Wetlands: filling federally protected wetlands needs an Army Corps permit under section 404 of the Clean Water
  Act. The Supreme Court [narrowed which wetlands count in
  2023](https://www.supremecourt.gov/opinions/22pdf/21-454_4g15.pdf), but warm, wet sites are where the issue
  arises.
- Endangered species review, and federal flood rules that require homes to sit [at or above the base flood
  level](https://www.law.cornell.edu/cfr/text/44/60.3).
- Building and fire codes, covered in section 2.

**Routes around the system**

- Tribal land can be leased for up to [75 years for housing](https://www.law.cornell.edu/uscode/text/25/415),
  outside much of state law, but then the tribe is the sovereign, not the founder.
- The federal "freedom cities" idea was [rated stalled in early
  2026](https://www.politifact.com/truth-o-meter/promises/maga-meter-tracking-donald-trumps-2024-promises/promise/1639/create-deregulated-freedom-cities-on-federal-land/),
  with no bill and no site.
- Nevada's "Innovation Zones" proposal, which would have let a company run its own county, was [withdrawn in
  2021](https://thenevadaindependent.com/article/blockchains-withdraws-plan-for-innovation-zone-legislation-citing-lack-of-support-from-state-governor).

## 6. Has something like this been attempted or done before?

Not as a whole. Most of the pieces exist somewhere; the conveyor is the exception.

**Closest overall**

- **Ebenezer Howard's Garden City (1898).** A [circular
  town](https://en.wikisource.org/wiki/Garden_Cities_of_To-morrow/Chapter_1) with a central garden ringed by public
  buildings and a park, 32,000 people on 1,000 acres, all land held in trust, and ground rents paying for services.
  This concept is close to a denser, car-free Garden City. Letchworth (1903) was built on the idea and still
  exists, though its residents later won the right to buy their freeholds.
- **Walt Disney's original EPCOT (1966).** A radial city of 20,000 with traffic underground and every resident
  renting, so that there would be ["no landowners, and therefore no voting
  control"](https://en.wikipedia.org/wiki/EPCOT_(concept)). Never built.
- **Louvain-la-Neuve, Belgium (1969 onwards).** About 30,000 people; [the university owns all the
  land](https://en.wikipedia.org/wiki/Louvain-la-Neuve) and the centre is a pedestrian deck with traffic
  underneath. Probably the nearest thing that was actually built.

**Car-free living**

- At small scale it works and lasts: Venice, the medina of Fes (about 300 hectares, roughly a sixth of this
  circle), Zermatt, and Mackinac Island (cars banned since 1898).
- Pontevedra, Spain pedestrianised the centre of a city of 83,000 from 1999, with [free car parks at the
  edge](https://en.wikipedia.org/wiki/Pontevedra).
- Vauban in Freiburg uses edge garages for 5,000 residents.
- Culdesac Tempe (2023) is the US test: 288 apartments, [nearly fully
  leased](https://www.punchlistmag.com/p/kicking-the-tires-on-car-free-living-in-arizona). Its follow-on project is
  "car-light" rather than car-free.
- Masdar City planned to be car-free with pod transit on a separate level; that level was [cut for cost in
  2010](https://en.wikipedia.org/wiki/Masdar_City).

**Roofs and upper levels as streets**

- Catalhoyuk (about 9,000 years ago) and Taos Pueblo used roofs as the way in.
- Masuleh in Iran, a wet mountain village, still uses [each roof as the street for the row
  above](https://en.wikipedia.org/wiki/Masuleh).
- Chester's Rows have carried [upper-level walkways lined with shops](https://en.wikipedia.org/wiki/Chester_Rows)
  since the 13th century.
- The modern attempts (Minneapolis Skyway, London's Pedway) are the cautionary cases described in section 2.
- No example above village scale exists in a wet climate.

**Moving goods and waste automatically**

- Disney's Magic Kingdom has service tunnels and vacuum trash collection under one owner.
- Roosevelt Island has [moved trash by vacuum tube since the
  mid-1970s](https://www.npr.org/2017/07/26/539304811/how-new-york-s-roosevelt-island-sucks-away-summer-trash-stink);
  Stockholm and Songdo do the same.
- For general goods, nothing at city scale has been built, and the attempts listed in section 2 failed on cost.

**All land owned and leased by one body**

- Singapore: about [80% of residents](https://en.wikipedia.org/wiki/Public_housing_in_Singapore) live in 99-year
  leasehold public flats.
- Hong Kong and Canberra are leasehold cities.
- In the US: the single-tax colonies of [Arden, Delaware](https://en.wikipedia.org/wiki/Arden,_Delaware) and
  [Fairhope, Alabama](https://en.wikipedia.org/wiki/Fairhope,_Alabama) (which still holds over 4,000 acres on
  99-year leases, in a warm, wet place), and about 300 community land trusts.

**New and founder-run cities**

- The record is discouraging. Telosa has no site, California Forever has no approval, and Saudi Arabia's The Line
  was [halted until after
  2030](https://semafor.com/article/05/22/2026/saudis-neom-halts-work-on-the-line-until-after-2030).
- Prospera in Honduras saw its legal framework ruled unconstitutional in 2024 and is [in arbitration against the
  state](https://icsid.worldbank.org/cases/case-database/case-detail?CaseNo=ARB%2F23%2F2). Arcosanti reached about
  100 people of a planned 5,000.
- The ones that got built are conventional master-planned towns: Celebration, Babcock Ranch and The Villages in
  Florida.
- Palmanova, a perfect geometric city founded by Venice in 1593, is a useful warning: [nobody chose to move
  there](https://en.wikipedia.org/wiki/Palmanova). Geometry does not attract people; jobs and neighbours do.

## 7. At a high level, where could this work?

What the site needs, whatever the region:

- **A neighbour.** It should sit next to an existing metro area with an airport and a rail or rapid bus link. A
  city of 150,000 with no private cars cannot be isolated, and the first residents need jobs before the city has
  its own economy.
- **High, dry ground.** Outside the floodplain and away from wetlands. This is the main tension with "warm and
  wet", and it rules out a lot of the Gulf coast.
- **One large holding.** About 4,500 acres for the circle, and realistically 6,000 to 10,000 with a buffer and room
  for the garages and connections.
- **A workable legal framework.** A state with a special-district tool, a county that wants the project, and no ban
  on the revenue model.
- **Water supply and storm exposure** that can be engineered for.

Candidate regions in the US:

- **Florida, inland and central or southwest.** The best legal fit: development districts, large ranch holdings,
  tourism, and Babcock Ranch as a working precedent that [kept its power through Hurricane
  Ian](https://en.wikipedia.org/wiki/Babcock_Ranch,_Florida). Against: hurricanes, summer heat, wetlands and
  insurance costs.
- **Coastal Alabama and the Gulf coast.** Fairhope shows a land-lease colony surviving for over a century. Flood
  and hurricane risk rises towards Louisiana.
- **Coastal Georgia and South Carolina.** Milder than Florida. Savannah's original plan of small wards around
  shared squares is a close relative of the borough idea.
- **East Texas and the Houston region.** The easiest place in the country to get large projects approved, using
  utility districts. Hot, flat and flood-prone.
- **Puerto Rico.** Truly tropical, with trade winds and cheaper land. Against: hurricanes, the power grid and a
  smaller job market.
- **Hawaii.** The best climate match of all, especially the windward and upland areas. Against: the highest land
  and building costs in the country, and the hardest land-use approval.

A caveat on the climate goal: in the mainland Southeast, "you could walk outside most days" is true in winter and
hard in July and August. The places in the world that fit the description year-round are mostly tropical highlands
and mild oceanic islands (for example Medellin, Costa Rica's Central Valley, Madeira, upland Hawaii), which is a
reason to treat shade, breeze and covered walkways as core infrastructure in any US site.

## Confidence

- **Firmest:** the area and capacity arithmetic, the legal position on unelected city government, and the list of
  precedents.
- **Rough:** every cost figure. Building cost per square foot, conveyor cost per metre and the operating budget
  could each be off by a factor of two. The conveyor has no comparable project to price against.
- **Not checked:** state tenant law on lifetime leases, the Florida constitutional clause on local taxes, and
  current local amendments to fire and building codes. A real project would need a land-use lawyer and a cost
  consultant before relying on any of this.
