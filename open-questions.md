# Open questions: first-pass answers

First-pass answers to the open questions in the [README](README.md), researched in December 2026 with Claude. Treat
every number here as an order-of-magnitude estimate: the point is to find out which parts of the concept are cheap,
which are expensive, and which are blocked. Sources are linked inline; anything marked "assumption" is a judgement
call, not a sourced figure.

## The concept these answers assume

The answers were first written for a city 3 miles across run by a benevolent dictator, with a conveyor to every
building. They have been redone for the revised concept:

- **Size:** 1.5 miles across, not 3.
- **Phasing:** the project starts small, with just the inner circle carved out and one or more boroughs around it.
  Shared infrastructure is built out as needed, and boroughs are added by demand.
- **Conveyor:** it connects one hub per borough, where goods arrive and are dispatched, and does not reach every
  building.
- **Governance:** as close to a direct democracy as possible, by voting and citizen proposals in the app, backed by
  a strict charter that is very hard to change.
- **Codes:** the minimum number of 20 ft hard-surface paths needed for fire and accessibility codes, and permits
  for low-speed vehicles (under 15 mph) for people who cannot walk.
- **Jobs:** from companies in the city, remote work, or commuting to a large city within half an hour by car.
- **Food:** always comes from outside. The city does not aim to be self-sustaining.

## Short answers

- **Rain and the conveyor:** yes, rain is an issue, but a solvable one: enclose the line and move sealed totes.
  With borough hubs the outdoor run is only about 30 to 45 km and the sorting equipment can sit indoors.
- **Major problems:** the revisions removed or eased most of the original ones. What remains: paying for it, giving
  the roof level a clear purpose, making app-based direct democracy legally binding and financially safe, and the
  fact that commuting by car keeps most households car owners.
- **Population:** about 35,000 at a central estimate, within a range of roughly 25,000 to 60,000. That is the cap
  when fully built, not a target.
- **Taxes:** running the public services costs roughly $4,500 to $7,500 per resident per year, about 7% to 8% of
  income. Construction is about $13 to $20 billion at full build and comes back as rent of very roughly $3,100 to
  $4,000 per household per month. A first phase of about 1,000 people is in the region of half a billion dollars.
- **US regulatory process:** there is no single process. The direct democracy has to live in a private,
  resident-controlled body that owns the city, because US law neither allows app voting in public elections nor
  lets a municipal charter lock itself.
- **Precedents:** the whole package has never been built. At this size it is almost exactly Ebenezer Howard's
  Garden City (1,000 acres, 32,000 people) without the farm belt. Arden, Delaware and Co-op City in the Bronx are
  the nearest governance precedents.
- **Locations:** the edge of a large metro area in Florida, Texas, coastal Georgia, South Carolina or Alabama, or
  near Honolulu or San Juan. The site is now only about 1,100 acres, which widens the choice a lot.
- **Minimum population for a hospital:** higher than this city. About 35,000 people can sustain an emergency
  department and a small satellite hospital, not a full general hospital. Borrowing the rest from a city half an
  hour away is normal practice, and is how most American suburbs work.

## The central case used below

These assumptions turn the README's description into numbers. Change them and the answers move.

- A circle 1.5 miles across is 1.77 square miles (4.6 km2, about 1,130 acres).
- 10% of that is the central civic circle and its ring park; 5% is the edge nature path. The remaining 85% (3.9
  km2) is urban fabric.
- Buildings cover 55% of the fabric; paths, fire lanes, pocket parks and borough spaces take the rest (assumption).
  Touching buildings still need daylight on two sides, which limits them to rows about 12 to 15 m deep and is why
  coverage cannot go much higher.
- That gives 2.1 km2 of building footprint and 4.3 million m2 (about 46 million sq ft) of floor area over two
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
- **Storms.** Warm, wet parts of the US are hurricane country. A roof-level structure has to survive wind and
  flying debris, and lightning protection matters for a continuous metal network.

All of this has known fixes. Motors and drives rated for washdown exist ([IP66 and
IP67](https://www.abb.com/global/en/areas/motion/drives/expertise-technology/ip66-protection)), and mining and
airport conveyors run outdoors inside hoods or enclosed galleries. The practical design is:

- Enclose the line in a covered gallery that drains and can be opened for maintenance.
- Move everything in standard sealed, tagged totes rather than as loose items. That also solves the hygiene problem
  of trash and groceries sharing a belt, and makes routing and tracking far simpler.
- Use stainless or coated components and outdoor-rated electrics throughout.
- Put each borough hub indoors, in or beside the borough's community space. The diverters, scanners and storage,
  which are the weather-sensitive parts, are then under a roof, and only the plain trunk runs between hubs are
  outdoors.
- Consider letting the gallery double as a continuous awning over the path below, so the same structure shelters
  pedestrians from rain and sun.

The hub design shrinks the problem. A line to every building would be about 140 to 180 km at this city size; a line
linking about 235 borough hubs is roughly 30 to 45 km. Since food and goods always come from outside, the network
also needs intake depots at the edge, most naturally at the garages, where trucks unload into totes.

Expect weatherproofing to add materially to the cost (no solid per-metre figure for enclosed outdoor parcel
conveyor was found). Rain is a cost and maintenance problem, not a blocker.

## 2. Are there any obvious major problems with the proposal?

**What the revisions fixed or eased**

- **Unelected rule.** The original plan had a benevolent dictator, which no US state allows for a city. That is
  gone.
- **Conveyor scale.** Borough hubs cut the line length by about three quarters and the number of delivery points
  from about 14,000 homes to about 235 hubs.
- **Walking distances.** The edge is now 15 minutes on foot from the centre, not 30. Schools and clinics in the
  centre are within reach of children.
- **Emergency access.** Fire lanes are designed in from the start.
- **Mobility.** There is now an answer for people who cannot walk.
- **Jobs and phasing.** Both are now defined.
- **Capital.** The full build is about a quarter of the original, and it is built by demand, not all at once.

**What remains, in rough order of severity**

**1. Paying for it.**

- A full build is still on the order of $13 to $20 billion, about $370,000 to $570,000 per resident (section 4).
  Housing here is not cheaper than elsewhere; the buildings are the cost, not the special infrastructure.
- Starting small is the right response. A first phase of seven boroughs (about 1,000 people, the size of [Culdesac
  Tempe](https://www.punchlistmag.com/p/kicking-the-tires-on-car-free-living-in-arizona)) is roughly $350 to $520
  million of buildings, plus the first central facilities.
- The first few boroughs cannot fund a school, a clinic or a conveyor on their own. In the early years almost
  everything shared has to be borrowed from the neighbouring city (section 8), and the charter and budget should
  say so.
- Whoever lends the money will want a say that resident votes cannot override. That has to be reconciled with
  direct democracy (item 3).

**2. The roof level still needs a clear purpose.**

- The ground is already car-free, so it is not obvious what problem a second pedestrian level solves. Second levels
  tend to drain life from the street
  ([Minneapolis](https://www.startribune.com/once-celebrated-the-skyways-of-minneapolis-are-now-being-blamed-for-downtowns-empty-streets/600334258))
  and fail unless built complete with destinations on that level ([London's
  Pedway](https://en.wikipedia.org/wiki/City_of_London_Pedway_Scheme)).
- Building by demand makes this harder: a roof network is only as useful as it is complete.
- As public routes, rooftop walkways need step-free access, which means public elevators or long ramps, and roofs
  engineered and waterproofed for crowds.
- They put a public path over every home and past every upper window: privacy, noise and security are real costs
  for the people underneath.
- The walkways, the conveyor gallery, gardens and any solar panels all compete for the same roof.
- Roofs may work better as a connected park than as primary circulation.

**3. Direct democracy by app has to be made binding, and made safe.**

- It cannot be the legal form of the city government in the states where this city would be built, and public
  elections cannot be held in an app anywhere in the US. Section 5 explains the structure that does work: a
  private, resident-controlled body.
- Turnout is the usual failure. Open town meetings in Massachusetts drew [4.3% of registered
  voters](https://scholarworks.umb.edu/doctoral_dissertations/1160) on average from 2000 to 2024, and attendance
  falls as towns grow. An app lowers the effort (in Estonia [about half of all votes](https://www.valimised.ee/en)
  are now cast online), but a small group of regulars can still end up deciding. Quorums and proposal thresholds
  matter.
- Residents are also the tenants, so they can vote their own rent below what the city costs. Canberra's land rent
  was [abolished in 1970 to win
  votes](https://www.lincolninst.edu/publications/articles/myths-realities-public-land-leasing/), and Co-op City's
  residents [withheld payments for 13 months in 1975](https://en.wikipedia.org/wiki/Co-op_City,_Bronx). The charter
  needs a rent formula that votes cannot push below cost.
- A majority can vote against a minority. The charter needs protected rights as well as protected ideals.
- A direct democracy still needs someone to run the city day to day. Arden, Delaware governs by an assembly of all
  residents, but it [meets four times a year](https://charters.delaware.gov/arden.shtml) and has 430 people. A city
  of 35,000 needs a professional manager and a small executive answerable to the vote.
- Online ballots are hard to make both secret and auditable. That is acceptable for a members' association, but
  worth designing carefully.

**4. Commuting by car keeps most households car owners.**

- If commuting to a city half an hour away is one of the three sources of jobs, a large share of working households
  will own a car. Peachtree City, Georgia is a useful comparison: [38,000
  residents](https://peachtree-city.org/66/Facts-and-Figures), 100 miles of cart paths, and still a car suburb of
  Atlanta.
- At half a car to one car per household, the four garages hold 7,000 to 14,000 spaces between them, and the roads
  outside carry the commuter traffic.
- The household saving from car-free living ([$12,863 a year per
  car](https://mwg.aaa.com/news/press-release/september-15-2026), AAA) mostly disappears for those households.
- A frequent bus or rail link to the neighbouring city would do more for the car-free goal than anything inside the
  circle.

**5. The conveyor is smaller, but still unproven.**

- No city-scale conveyor delivery system has ever been built, and smaller relatives failed on cost against ordinary
  vehicles: the [Chicago freight tunnels](https://en.wikipedia.org/wiki/Chicago_Tunnel_Company), London's [Mail
  Rail](https://en.wikipedia.org/wiki/London_Post_Office_Railway),
  [Magway](https://www.thegrocer.co.uk/news/pipe-dream-dead-for-martin-lewis-backed-tech-firm-magway/697796.article)
  and Switzerland's [Cargo Sous
  Terrain](https://www.swissinfo.ch/eng/emissions-reduction/switzerland-halts-work-on-futuristic-underground-freight-transport-facility/90045784).
  Denver airport's automated baggage system was [scrapped in 2005](https://calleam.com/WTPF/?p=9868) because
  maintenance cost more than handling bags by hand.
- The hub design makes it a much more ordinary piece of engineering: a few hundred sort points, not tens of
  thousands.
- It now has a direct competitor inside the city. The fire lanes and the low-speed vehicle permits exist anyway,
  and a handful of small electric carts could serve the same 235 hubs with no fixed infrastructure. That is how
  car-free [Zermatt](https://en.wikipedia.org/wiki/Zermatt) works.
- Building by demand suits it: a short line between the first few boroughs is a cheap way to find out whether it
  beats a cart.
- Roof level is above the bedrooms of the "guaranteed residential" top floor, so noise still matters, and food and
  trash in warm galleries attract pests.

**Smaller issues worth noting**

- **Fixed capacity.** A two-storey cap and a fixed boundary mean the city cannot grow past about 35,000. Once full,
  either rents rise or waiting lists form.
- **No home equity.** Residents lease and never own, and home equity is how most American households build wealth.
  That will narrow who is willing to move in.
- **Leasehold erosion.** Where one body owns all the land, leaseholders eventually vote or lobby to buy it:
  Letchworth residents [won the right to buy freeholds in 1967](https://en.wikipedia.org/wiki/Letchworth). This is
  another job for the charter.
- **Climate.** "Warm and wet" in the mainland US also means months of oppressive heat, hurricanes, flooding and
  mosquitoes. Shade and covered routes matter as much as greenery.
- **Tourism.** A unique car-free town will attract day visitors. Venice's historic centre has fallen from 174,000
  residents in 1951 to under 50,000, and the city now [charges day-trippers an entry
  fee](https://www.euronews.com/2026/03/30/venice-daytripper-fee-to-return-in-2026-when-will-visitors-have-to-pay).

**Fire lanes, hard surfaces and low-speed vehicles**

The plan to build the minimum of 20 ft hard-surface paths is workable. The details that decide how little is
enough:

- **The basic rule.** A fire lane must reach within 150 ft of every ground-floor exterior wall, be 20 ft wide with
  13 ft 6 in of clearance, and carry a 75,000 lb fire engine in all weather ([fire code as adopted in
  Georgia](https://up.codes/viewer/georgia/ifc-2018/chapter/5/fire-service-features)).
- **Sprinklers are the lever, more than building size.** If every building is sprinklered, the fire official may
  stretch the 150 ft. The code gives no number; Fort Worth [allows 300
  ft](https://www.fortworthtexas.gov/files/assets/public/fire/documents/firelane-hydrant-code.pdf) and Florida's
  code [allows 450
  ft](https://ffmia.wildapricot.org/resources/Documents/informal%20interpretations/Exterior%20Wall%20Distance%20to%20access%20road%208-5-22%20-%20Copy.pdf).
- **Larger buildings help only up to a point.** They need less lane per square foot, but above 62,000 sq ft
  (124,000 if sprinklered) or 100 homes (200 if sprinklered) a building [needs two separate access
  roads](https://up.codes/viewer/georgia/ifc-2018/chapter/D/fire-apparatus-access-roads) where that part of the
  code is adopted.
- **Stay under 30 ft.** A roof more than 30 ft above the ground triggers a 26 ft lane along one whole side for
  ladder trucks. Two storeys fit under that if parapets, roof structures and the conveyor gallery are kept low.
- **Avoid dead ends.** A dead-end lane longer than 150 ft needs a turning area, so lanes should run through from
  edge to edge. The README's one-way east-to-west roads already do this.
- **How much lane that is.** A lane around every borough block would be about 60 km, covering about 10% of the
  built-up area. With sprinklers and a 300 ft allowance, parallel lanes in one direction only would do: about 30
  km, or 5%.
- **The surface.** It need not be asphalt. Reinforced grass and paver systems that carry the load are [accepted
  case by case](https://www.sandiego.gov/sites/default/files/legacy/fire/pdf/modifiedroadway.pdf).
- **Accessible routes.** Separately from fire lanes, every door needs a route at least [36 inches
  wide](https://www.access-board.gov/ada/chapter/ch04/) that is ["stable, firm, and slip
  resistant"](https://www.access-board.gov/ada/guides/chapter-3-floor-and-ground-surfaces/). Bare earth in a wet
  climate fails that, so natural-surface paths need a stabilised strip.
- **Low-speed vehicle permits.** A vehicle limited to under 15 mph falls below the federal "low-speed vehicle"
  class ([20 to 25 mph](https://www.law.cornell.edu/cfr/text/49/571.3)), so the rules are the state's and the
  city's own. Zermatt runs this way: [almost 500 permitted electric
  vehicles](https://www.zermatt.ch/it/Media/News/Shops/Zermatt-e-buses-celebrate-30th-anniversary), need-based
  permits and a 20 km/h (12 mph) limit.
- **One limit on permits.** Under [federal disability rules](https://www.law.cornell.edu/cfr/text/28/35.137),
  wheelchairs and mobility scooters must be allowed anywhere pedestrians go without a permit, and the city may not
  demand proof of disability for other powered devices; it can only ask for "credible assurance". It can set speed
  limits by class of device. So the permit scheme should cover vehicles, not people.
- **Keep permits scarce.** Peachtree City has about 11,000 registered golf carts for 38,000 residents. If permits
  are easy to get, the cart becomes the default way to move and the walking city is lost.

## 3. Roughly how many people would a city of this size and density fit?

About 35,000 at the central estimate, within a range of roughly 25,000 to 60,000. The central case gives 2.4
million m2 of usable residential floor area; population then depends on how much space each person gets.

| Building coverage of the urban fabric | US space standard (73 m2 per person) | Between US and Europe (65 m2) | German standard (49 m2) | French or Japanese standard (about 40 m2) |
| --- | --- | --- | --- | --- |
| 45% | 27,000 | 30,000 | 40,000 | 49,000 |
| 55% (central) | 33,000 | 37,000 | 49,000 | 60,000 |
| 65% | 39,000 | 44,000 | 58,000 | 71,000 |

Space standards are from the [US
EIA](https://www.eia.gov/consumption/residential/data/2024/hc/pdf/HC10.9_2024.pdf),
[Destatis](https://www.destatis.de/DE/Presse/Pressemitteilungen/2025/09/PD25_336_31231.html) and
[INSEE](https://www.insee.fr/fr/statistiques/1287961).

If 35,000 is still more than intended, the size sets it. On the same assumptions:

| Diameter | Walk from edge to edge | Central population estimate |
| --- | --- | --- |
| 0.75 miles | 15 minutes | about 8,000 |
| 1 mile | 20 minutes | about 15,000 |
| 1.5 miles | 30 minutes | about 35,000 |
| 3 miles (original) | 1 hour | about 150,000 |

Because boroughs are added by demand, these are caps on the finished city, not targets.

Cross-checks:

- 35,000 people is about 7,600 per km2 (20,000 per square mile) over the whole circle. A rowhouse tract in South
  Philadelphia [reaches 41,000 per square
  mile](https://censusreporter.org/profiles/14000US42101002802-census-tract-2802-philadelphia-pa/), so the estimate
  is conservative for the housing type. It is lower here because of the civic centre, the parks and the commercial
  ground floor.
- Ebenezer Howard planned 32,000 people on a 1,000-acre circular town, which is almost exactly this.

What 35,000 people implies:

- About 14,000 households and about 235 boroughs, each roughly one block 130 m across.
- About 5,200 public school pupils (14.8% of population, [NCES](https://nces.ed.gov/fastfacts/display.asp?id=372)),
  of whom about 1,600 are of high school age: one large high school or two of the [average US
  size](https://nces.ed.gov/programs/digest/d21/tables/dt21_216.45.asp).
- Something like 16,000 jobs needed, across the city's own businesses, remote work and commuters.

## 4. What would taxes need to be like to support the public infrastructure?

There are two separate bills: building the city, and running it.

**Building it: roughly $13 to $20 billion at full build (central estimate about $16 billion).**

| Item | Estimate | Basis |
| --- | --- | --- |
| Buildings, 46 million sq ft | $11.5 to $17.3 billion | $200 to $300 per sq ft hard cost ([RLB, Miami multifamily, Q4 2025](https://www.rlb.com/wp-content/uploads/sites/4/2026/01/Q4-2025_QCR.pdf)) plus 25% soft costs (assumption) |
| Paths, fire lanes, utilities, drainage, parks | $0.75 to $1.5 billion | Assumption |
| Conveyor between borough hubs, 30 to 45 km | $0.15 to $0.67 billion | From about $4,900 per m (warehouse-grade, [vendor rule of thumb](https://jhfoster.com/automation-blogs/how-much-does-it-cost-to-install-a-conveyor-system/)) to about $14,800 per m ([airport baggage system](https://airportimprovement.com/node/6973)); weatherproofing extra |
| Schools for about 5,200 pupils | about $0.35 billion | Assumption |
| Edge garages, 7,000 to 14,000 spaces | $0.25 to $0.45 billion | Assumption |
| Roof bridges and public elevators | about $0.25 billion | Assumption, priced from [bridge](https://pedbikesafe.org/bikesafe/countermeasures_detail.cfm?CM_NUM=2) and [elevator](https://floridabuilding.org/fbc/commission/FBC_1024/Acc_Adv_Council/679/679_3_COST_EST_COMPLI_WAV679-R0-OtisProposal.pdf) benchmarks |
| Emergency department and small hospital | under $0.05 billion | [$7 to $30 million](https://www.emerus.com/articles/grow-hospital-think-micro/) for a micro-hospital, usually paid by the health system that runs it |

- The buildings are about 85% of the bill. The conveyor with hubs is now about 1% to 3% of it.
- Because the city owns every building, this is recovered as rent, not tax. Financed at 5% over 40 years
  (assumption), $13 to $16 billion costs about $0.75 to $0.95 billion a year.
- That is $22,000 to $27,000 per resident per year, or 28% to 35% of average US personal income ([$76,994 per
  person in 2025](https://fred.stlouisfed.org/data/A792RC0A052NBEA)).
- With commercial tenants carrying about 30% of the floor area, residential rent works out at very roughly $3,100
  to $4,000 per household per month, for a home of about 1,750 sq ft. That is in line with new housing in expensive
  US metros, not cheaper.
- The cost per resident is the same as for the larger city. Making the city smaller cuts the total, not the price
  of living there.
- The levers are smaller homes (European space standards cut the cost per person by a quarter to a third) and
  cheaper capital.
- Built by demand, each borough of 150 people is roughly $50 to $75 million of buildings.

**Running it: roughly $4,500 to $7,500 per resident per year (central estimate about $5,800).**

| Service | Per resident per year | Basis |
| --- | --- | --- |
| Schools | about $2,600 | [$17,619 per pupil](https://www.census.gov/newsroom/press-releases/2026/school-system-finances.html), if the city paid the whole cost |
| Ordinary city services (public safety, parks, administration, paths) | $1,500 to $3,000 | Assumption; city general funds alone run [about $900 to $1,300](https://www.nlc.org/article/2025/06/18/population-growth-municipal-fiscal-outlook-growing-cities-higher-revenues-healthier-reserves/) |
| Public roofs, bridges, elevators and extra greenery | $300 to $700 | Assumption |
| Conveyor operation and maintenance | $100 to $950 | 2% to 5% of capital cost a year (Denver's system ran at about 5%) |

- At $5,800 per resident the city needs about $200 million a year, which is 7% to 8% of residents' personal income,
  or about $14,500 per household.
- For comparison, the average US state and local tax burden is [11.2% of
  income](https://taxfoundation.org/data/all/state/tax-burden-by-state-2022/). The catch is that residents would
  still owe state and county taxes on top (and federal income tax). In practice the state would fund part of the
  schools, which lowers the city's share.
- Services bought from the neighbouring city or county (section 8) replace some of these lines; they do not make
  them free.
- Tourism taxes help at the margin. A city's share of hotel tax is usually a single-digit percentage of the room
  rate (most Texas cities are [capped at 7%](https://texas.public.law/statutes/tex._tax_code_section_351.003)), and
  in Florida it is [a county tax](https://www.flsenate.gov/Laws/Statutes/2024/125.0104), not a city one.

**How to levy it.** A city income tax is the wrong tool for the places this city could be built: local income taxes
exist in only [16 states](https://taxfoundation.org/research/all/state/local-income-taxes-2023/), and Florida,
Texas, Louisiana and Georgia are not among them. Since the city owns all the land, the natural tool is ground rent:
one payment that covers both the building and the services, set by lease. That is how Howard's Garden City was
meant to work, and how Hong Kong [funded about half its
infrastructure](https://www.lincolninst.edu/publications/articles/myths-realities-public-land-leasing/). Business
"income tax" becomes percentage rent, which is standard in commercial leases. Borough taxes become something like
homeowner association dues. Under direct democracy, residents vote on the level of services, and the charter fixes
the rule that rent must cover the cost.

## 5. What does the US regulatory process look like? Does it even exist?

There is no single process for founding a city. This is a summary of research, not legal advice.

**How new places get approved**

- Municipalities are created under state law, and every statute checked assumes residents already live there to
  petition and vote. Florida requires [a special act of the Legislature and, in most counties, at least 5,000
  people](https://www.flsenate.gov/Laws/Statutes/2026/Chapter165/All); Texas requires [an election called on the
  application of 50 voters](https://texas.public.law/statutes/tex._local_gov't_code_section_7.001).
- So a from-scratch city starts as private land under a county, or inside an existing city: the developer
  negotiates zoning and a master plan, builds, and incorporates later if at all. SpaceX's Starbase did this,
  [incorporating by a 212 to 6 vote in
  2025](https://www.texastribune.org/2025/05/03/spacex-starbase-texas-vote-elon-musk).
- At about 1,100 acres and built in stages, this is now an ordinary-sized master-planned community. That is a far
  easier approval than a 4,500-acre new city, and it could sit inside a willing existing city and use its services.

**Direct democracy by app**

- As the form of a city government, direct democracy exists in the US only as the New England [open town
  meeting](https://en.wikipedia.org/wiki/Town_meeting). Elsewhere a city must have an elected council: Florida's
  constitution says ["Each municipal legislative body shall be
  elective."](https://fcit.usf.edu/florida/docs/c/const/const08.htm)
- No state lets ordinary voters cast a ballot online in a public election. Electronic return is limited to
  overseas, military and disabled voters ([NCSL, June
  2026](https://www.ncsl.org/elections-and-campaigns/electronic-ballot-return-internet-voting)).
- A city charter cannot lock itself. In [Florida](https://www.flsenate.gov/Laws/Statutes/2025/166.031) and
  [Texas](https://texas.public.law/statutes/tex._local_gov't_code_section_9.005) a simple majority of voters can
  amend it; in Georgia [the council can amend it
  alone](https://codes.findlaw.com/ga/title-36-local-government/ga-code-sect-36-35-3/); and the state legislature
  can override any of them.
- Private membership bodies can do all three things. Florida lets homeowner associations [hold binding votes
  online](https://www.flsenate.gov/Laws/Statutes/2025/0720.317), and Texas lets nonprofits take member votes ["by
  electronic message"](https://texas.public.law/statutes/tex._bus._orgs._code_section_22.160) if their bylaws allow
  it.
- A fully owned town is still bound by the Constitution in its public spaces ([Marsh v.
  Alabama](https://www.law.cornell.edu/supremecourt/text/326/501)), and by fair housing and tenant law.

**The most workable structure**

- **A resident body that owns or controls the city.** A membership nonprofit or cooperative in which every adult
  resident is a member. It holds the land and buildings, sets rents and rules by lease, and takes its decisions by
  binding app vote and member proposals under its bylaws. Co-op City in the Bronx shows resident control at this
  scale: [15,372 homes and about 44,000 residents](https://en.wikipedia.org/wiki/Co-op_City,_Bronx) under an
  elected resident board.
- **A lock on the charter held by someone else.** A document is only hard to change if the people who want to
  change it are not the only ones who must agree. The strongest tool found is a perpetual purpose trust that holds
  the land or a veto: under Oregon's statute, changes need the [unanimous agreement of the trust's committee and
  its independent enforcers](https://oregon.public.law/statutes/ors_130.193). Patagonia is [owned this
  way](https://www.patagonia.com/ownership/).
- **Backstops.** Every lease incorporates the charter, and a recorded covenant lets a third party enforce it.
  Covenants expire unless renewed (after 30 years in Florida, 20 in much of Georgia), and Texas lets [67% of the
  owners in a subdivision amend its covenants](https://texas.public.law/statutes/tex._prop._code_section_209.0041)
  whatever they say, so they are a second line, not the first.
- **A thin public layer.** A special district finances and runs the infrastructure. In Florida this is a Community
  Development District: it can issue bonds and levy assessments, has no police power, and its board [passes from
  the landowner to resident voters](https://www.flsenate.gov/Laws/Statutes/2026/190.006) after 6 to 10 years. Texas
  has municipal utility districts. If the place later incorporates, it gets a small elected council, and app votes
  stay binding only on the resident body.
- **A handover.** Whoever funds the first phase will hold control at the start. The charter should fix the point at
  which control passes to residents, as development districts and homeowner associations do.
- Many states cap lease length at 99 years (Louisiana [does](https://legis.la.gov/LEGIS/Law.aspx?d=109740)), so
  "lifetime" leases would be long renewable leases.

**Permits that set the timeline**

- Land-use approval from the city or county. Babcock Ranch in Florida took [about 12
  years](https://babcockranch.com/timeline/) from land purchase to first residents. California Forever started
  buying land in 2017 and [still has no
  approval](https://www.kqed.org/news/12106420/california-forever-isnt-on-the-ballot-but-its-looming-large-over-local-elections).
  Culdesac Tempe, at 17 acres, was approved in [about a
  year](https://planning.org/planning/2024/apr/bringing-culdesacs-car-free-vision-into-focus/); a first phase
  should aim to look like that.
- Wetlands: filling federally protected wetlands needs an Army Corps permit under section 404 of the Clean Water
  Act. The Supreme Court [narrowed which wetlands count in
  2023](https://www.supremecourt.gov/opinions/22pdf/21-454_4g15.pdf), but warm, wet sites are where the issue
  arises.
- Endangered species review, and federal flood rules that require homes to sit [at or above the base flood
  level](https://www.law.cornell.edu/cfr/text/44/60.3).
- Building and fire codes, covered in section 2.

**Routes around the system**

- Tribal land can be leased for up to [75 years for housing](https://www.law.cornell.edu/uscode/text/25/415),
  outside much of state law, but then the tribe is the sovereign.
- The federal "freedom cities" idea was [rated stalled in early
  2026](https://www.politifact.com/truth-o-meter/promises/maga-meter-tracking-donald-trumps-2024-promises/promise/1639/create-deregulated-freedom-cities-on-federal-land/),
  with no bill and no site.

## 6. Has something like this been attempted or done before?

Not as a whole. Most of the pieces exist somewhere; the conveyor is the exception.

**Closest overall**

- **Ebenezer Howard's Garden City (1898).** A [circular
  town](https://en.wikisource.org/wiki/Garden_Cities_of_To-morrow/Chapter_1) with a central garden ringed by public
  buildings and a park, 32,000 people on 1,000 acres, all land held in trust, and ground rents paying for services.
  At 1.5 miles across, this concept is the same size and population. The differences are that it is car-free and
  denser in form, and that it drops Howard's 5,000-acre farm belt: food always comes from outside. Letchworth
  (1903) was built on Howard's idea and still exists.
- **Walt Disney's original EPCOT (1966).** A radial city of 20,000 with traffic underground and every resident
  renting. [Never built](https://en.wikipedia.org/wiki/EPCOT_(concept)), and designed to avoid resident control,
  which is the opposite of the revised governance.
- **Louvain-la-Neuve, Belgium (1969 onwards).** About 30,000 people; [the university owns all the
  land](https://en.wikipedia.org/wiki/Louvain-la-Neuve) and the centre is a pedestrian deck with traffic
  underneath. Probably the nearest thing that was actually built, and at the same population.

**Resident self-government on leased land**

- **Arden, Delaware (1900).** The land is leased from trustees and the village is governed by a [town assembly of
  all adult residents](https://charters.delaware.gov/arden.shtml), with no council. It is the closest existing
  match to the revised governance, at 430 people.
- **Co-op City, the Bronx (1968 onwards).** About 44,000 residents in a resident-controlled housing cooperative. It
  also shows the risks: a default and 13-month payment strike in 1975, and a board president who pleaded guilty
  over kickbacks in 2007.
- **Fairhope, Alabama (1894).** A single-tax colony that [still holds over 4,000
  acres](https://en.wikipedia.org/wiki/Fairhope,_Alabama) on 99-year leases, in a warm, wet place.
- About 300 community land trusts in the US use 99-year ground leases and boards that mix residents with outside
  members.

**Car-free living**

- At small scale it works and lasts: Venice, the medina of Fes (about 300 hectares, two thirds the size of this
  circle), Zermatt, and Mackinac Island (cars banned since 1898).
- Pontevedra, Spain pedestrianised the centre of a city of 83,000 from 1999, with [free car parks at the
  edge](https://en.wikipedia.org/wiki/Pontevedra).
- Vauban in Freiburg uses edge garages for 5,000 residents, with [owners buying a garage
  space](https://en.wikipedia.org/wiki/Vauban,_Freiburg) and a tram to the city.
- Culdesac Tempe (2023) is the US test: 288 apartments, nearly fully leased. Its follow-on project is "car-light"
  rather than car-free.
- Peachtree City, Georgia has the same population as this city and a second network for golf carts; it shows how
  readily a small vehicle becomes the default.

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
  Stockholm and Songdo do the same, though [Songdo's
  system](https://www.koreajoongangdaily.com/business/ifez-yeonsu-district-settle-waste-collection-dispute/11871764)
  spent years in a dispute over who pays to run it.
- For general goods, nothing at city scale has been built, and the attempts listed in section 2 failed on cost.

**New cities from scratch**

- The record for large ones is discouraging. Telosa has [no
  site](https://www.dezeen.com/2025/08/21/telosa-city-big-marc-lore-big-usa-city-images/), California Forever has
  no approval, and Saudi Arabia's The Line was [halted until after
  2030](https://semafor.com/article/05/22/2026/saudis-neom-halts-work-on-the-line-until-after-2030). Arcosanti
  reached about 100 people of a planned 5,000.
- The ones that got built started as ordinary-sized projects and grew: Celebration, Babcock Ranch and The Villages
  in Florida. Starting with the centre and a few boroughs puts this project in that group.
- Palmanova, a perfect geometric city founded by Venice in 1593, is a useful warning: [nobody chose to move
  there](https://en.wikipedia.org/wiki/Palmanova). Geometry does not attract people; jobs and neighbours do.

## 7. At a high level, where could this work?

What the site needs, whatever the region:

- **A large city within half an hour.** This is now part of the concept: it supplies jobs, the hospital, the
  airport and most of the infrastructure in section 8.
- **A transit link as well as a road.** A bus or rail connection to that city is what lets a household actually
  give up its car.
- **High, dry ground.** Outside the floodplain and away from wetlands. This is the main tension with "warm and
  wet", and it rules out a lot of the Gulf coast.
- **About 1,100 acres in one holding,** and realistically 1,500 to 2,500 with a buffer, the garages and the road
  connections. Parcels this size exist on the edge of most Sunbelt metros, which was not true of the original 4,500
  acres.
- **A willing host.** A city or county that will approve it and sell it water, sewer and emergency backup.
- **A state whose law fits.** Electronic member voting, no approval hurdle for a new hospital satellite, and a fire
  code that rewards sprinklers.

Candidate regions in the US:

- **Florida, on the inland edge of Orlando, Tampa, Jacksonville or Fort Myers.** The best legal fit: development
  districts, online voting for associations, no state approval needed for a new hospital, a 450 ft sprinkler
  allowance, and Babcock Ranch as a working precedent that [kept its power through Hurricane
  Ian](https://en.wikipedia.org/wiki/Babcock_Ranch,_Florida). Against: hurricanes, summer heat, wetlands and
  insurance costs.
- **Texas, on the edge of Houston, San Antonio or Austin.** The easiest place in the country to get projects
  approved, with utility districts, electronic voting for nonprofits and no hospital approval hurdle. Houston is
  the wet one, and is hot, flat and flood-prone; Austin and San Antonio are drier.
- **Coastal Georgia and South Carolina, near Savannah or Charleston.** Milder than Florida. Savannah's original
  plan of small wards around shared squares is a close relative of the borough idea. Georgia requires state
  approval for new hospitals.
- **Coastal Alabama, near Mobile.** Fairhope, across the bay, shows a land-lease colony surviving for over a
  century.
- **Puerto Rico, near San Juan.** Truly tropical, with trade winds and cheaper land. Against: hurricanes, the power
  grid and a smaller job market.
- **Hawaii, near Honolulu.** The best climate match of all. Against: the highest land and building costs in the
  country, and the hardest land-use approval.

A caveat on the climate goal: in the mainland Southeast, "you could walk outside most days" is true in winter and
hard in July and August. The places in the world that fit the description year-round are mostly tropical highlands
and mild oceanic islands (for example Medellin, Costa Rica's Central Valley, Madeira, upland Hawaii), which is a
reason to treat shade, breeze and covered walkways as core infrastructure in any US site.

## 8. What is the minimum population for self-sufficient infrastructure such as a hospital? Can the city borrow from nearby larger cities?

**The hospital**

A full general hospital needs more people than this city will have. About 35,000 people can sustain emergency care
and a small satellite, and should borrow the rest.

- **What 35,000 people generate.** About 80 beds' worth of demand ([2.3 community hospital beds per 1,000
  people](https://www.kff.org/other/state-indicator/total-hospital-beds/)), about 16,000 emergency visits a year,
  or 45 a day ([CDC](https://www.cdc.gov/nchs/products/databriefs/db503.htm)), and about 370 births a year.
- **What a general hospital needs.** Hospitals get efficient at [200 to 300
  beds](https://pmc.ncbi.nlm.nih.gov/articles/PMC5371367), which is the demand of roughly 90,000 to 130,000 people.
  A smaller 100-bed hospital needs about 45,000 people, all of whom use it.
- **Not all of them will.** With a big-city hospital half an hour away, many residents will go there. Rural
  hospitals in counties next to urban ones are the ones that [lose patients and
  close](https://aspe.hhs.gov/reports/rural-hospitals-report).
- **Specialist care needs far more.** A top-level trauma centre, heart surgery or a newborn intensive care unit
  each need several hundred thousand people. No city of this size has them.
- **Maternity is marginal.** Rural hospital leaders put the floor at [about 200 births a
  year](https://pmc.ncbi.nlm.nih.gov/articles/PMC8956977), which needs about 19,000 people if every mother delivers
  locally.
- **No subsidy is available.** The federal Critical Access Hospital programme requires the hospital to be [more
  than 35 miles from another](https://cms.gov/files/document/mln006400-information-critical-access-hospitals.pdf).

So as a rule of thumb: about 15,000 people for a staffed emergency department (hospital-run satellites see [20 to
100 patients a
day](https://www.medpac.gov/wp-content/uploads/import_data/scrape_files/docs/default-source/reports/jun17_ch8.pdf)),
about 50,000 for a small general hospital, about 100,000 for an efficient one, and several hundred thousand for
specialist centres.

The format that fits is a satellite of a health system in the neighbouring city:

- A freestanding emergency department or a "micro-hospital": [8 to 10 emergency bays and 8 to 10 short-stay
  beds](https://trustees.aha.org/articles/1327-microhospitals-are-helping-to-meet-the-health-care-needs-of-communities),
  within about 30 minutes of the parent hospital, which is exactly this city's situation.
- Florida requires such a unit to be [owned by a licensed
  hospital](https://flsenate.gov/Laws/Statutes/2026/395.002); Texas also allows independent ones. Neither state
  requires approval to build one; Georgia and Alabama
  [do](https://www.ncsl.org/health/certificate-of-need-state-laws).
- Alongside it: primary care, urgent care, a pharmacy and the city's own ambulances.
- In the first phase, with a few hundred residents, a clinic and an ambulance arrangement are all that can be
  justified.

**Other infrastructure**

What the city can and should run itself at 35,000 people:

- **Schools.** One high school and the primary schools that feed it.
- **Fire and ambulance.** The standard is a first fire engine within [four minutes'
  travel](https://mtas.tennessee.edu/reference/estimating-travel-time-fire-apparatus), about 1.5 road miles. The
  whole circle is within 0.75 miles of the centre, so one central station covers it. Towns this size typically run
  [three
  stations](https://www.leacounty.gov/DocumentCenter/View/546/US-Fire-Department-Profile-2020-Supporting-Tables-PDF)
  and [two
  ambulances](https://hmpgloballearningnetwork.com/site/emsworld/article/1223842/ambulance-allocation-whats-right-balance);
  compactness is a real saving here.
- **Everyday policing, parks, paths, the conveyor and local utilities' pipes and wires.**

What it should borrow, as most American suburbs do:

- **Water and sewage treatment.** Bought wholesale: Dallas [sells treated water to 23 other
  cities](https://dallascityhall.com/departments/waterutilities/Pages/water_intersting_facts.aspx), and one
  regional sewage system near it serves [21
  customers](https://trinityra.org/services/wastewater_treatment_facilities/central_regional_wastewater_system/).
- **Waste disposal.** One landfill serves [five north Texas cities](https://ntmwd.com/291).
- **Emergency backup and dispatch.** Around Phoenix, the closest fire unit responds [regardless of city
  boundaries](https://www.phoenix.gov/administration/departments/fire/about-us/units-divisions/regional-dispatch-center.html),
  and shared 911 centres are common.
- **Policing, if wanted.** A quarter of California's cities [contract it from the
  county](https://www.lakewoodca.gov/About/Our-History/The-Lakewood-Plan).
- **Courts, the jail, the airport, universities and specialist hospitals,** which are county or regional
  everywhere.

Three things follow. Borrowed services are paid for, by contract or by county taxes, so they shift cost without
removing it. They depend on a willing neighbour, which makes the choice of host city or county part of choosing the
site. And they are what makes starting small possible: the first boroughs can rely on the neighbour for nearly
everything and take services in-house as the population grows.

## Confidence

- **Firmest:** the area and capacity arithmetic, the legal limits on municipal government and online voting, and
  the list of precedents.
- **Rough:** every cost figure. Building cost per square foot, conveyor cost per metre and the operating budget
  could each be off by a factor of two. The conveyor has no comparable project to price against, and the fire lane
  lengths are geometry, not a design.
- **Rules of thumb, not standards:** the population thresholds for hospitals. They are worked out from average US
  demand and assume every resident uses the local facility.
- **Not checked:** state tenant law on lifetime leases, how courts treat purpose trusts and covenants in each
  candidate state, the Florida constitutional clause on local taxes, and current local amendments to fire and
  building codes. A real project would need a land-use lawyer and a cost consultant before relying on any of this.
