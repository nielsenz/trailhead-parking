# Adventure Pass buying guide: source check, December 9, 2026

Published page: https://trailheadparking.com/adventure-pass/ (prepared, not deployed).
Checked December 9, 2026, about 9:10–9:40 PM Pacific. The September 19 record
([sources](adventure-pass-buying-sources-2026-09-19.md),
[vendors](adventure-pass-vendors-2026-09-19.json)) is unchanged.

## Primary sources

- [Forest Service Adventure Pass page](https://www.fs.usda.gov/r05/passes/adventure-pass) (fetched directly; titled "2026-2028 Adventure Passes"): $5 daily, $30 annual, $5 second-vehicle pass with an annual; annual valid 12 months from the purchase month, to the end of that month the following year; ways to buy are Forest Service offices, the vendor map and MyScenicDrives; "all Forest Service Offices in southern California" sell Adventure and America the Beautiful passes; card payment for phone, mail or email orders; no refunds, exchanges or extensions as general policy; interagency passes accepted wherever the Adventure Pass is required and the "better buy" for forests outside Southern California. Its offices link (`/detail/sbnf/about-forest/offices`) now redirects to a 404; the guide links the [regional office directory](https://www.fs.usda.gov/r05/offices) instead.
- Forest pages: [Angeles passes](https://www.fs.usda.gov/r05/angeles/passes), [Cleveland passes](https://www.fs.usda.gov/r05/cleveland/passes), [Los Padres passes](https://www.fs.usda.gov/r05/lospadres/passes) and [John Wayne passes](https://www.fs.usda.gov/r05/johnwayne/passes) all link to the regional Adventure Pass page. **None publishes its own vendor list.** The Cleveland page's text lists the four forests as "Angeles, Cleveland, Los Padres, and John Wayne".
- [Vendor dashboard](https://www.arcgis.com/apps/dashboards/2d1b34fe80e948c5be01b3366d14119a) (item modified 2026-11-12) and its [public layer](https://services1.arcgis.com/gGHDlz6USftL5Pau/arcgis/rest/services/VendorLocations_PublicVIEWLayer/FeatureServer/2) (lastEditDate 2026-11-12T20:22Z): 1,275 records; all 277 Adventure Pass records share the `ForestName` "National Forest Adventure Pass" and are active. 34 are REI stores and 124 are Big 5 branches. The selected records are in [adventure-pass-vendors-2026-12-09.json](adventure-pass-vendors-2026-12-09.json). A listing is directory participation, not stock or hours.
- [Big Pines Parking Pass](https://www.fs.usda.gov/r05/angeles/passes/big-pines-parking-pass) (updated September 24, 2026): $5/$30; replaces the Adventure Pass at Mountain High concession sites including Vincent Gap Trailhead; Adventure and interagency passes not honored for day use there.
- [Rename release](https://www.fs.usda.gov/r05/johnwayne/newsroom/releases/san-bernardino-national-forest-becomes-john-wayne-national), December 7, 2026: the San Bernardino National Forest is now the John Wayne National Forest; services, sites and permits unchanged. `/r05/sanbernardino` URLs now return 404; `/r05/johnwayne` equivalents return 200.
- [Recreation.gov AP21330](https://www.recreation.gov/activitypass/AP21330): still titled "San Bernardino National Forest Day Use Pass", gateway "John Wayne National Forest". Valid only for the date and vehicle, until 11:59 PM; printed copy recommended when bought ahead; on-site purchase is checked by license plate; download the app first; interagency holders need it only for a second vehicle. Price not visible in the readable page.
- [John Wayne on-site digital payments](https://www.fs.usda.gov/r05/johnwayne/passes/make-site-digital-payments) (updated October 22, 2026): Scan & Pay at sites with QR codes; write the confirmation code and display it on the dash. Kept beside Recreation.gov's plate-check wording rather than reconciled.
- [USGS recreational passes](https://store.usgs.gov/recreational-passes): resolves. The "at least three weeks" delivery note is from the John Wayne passes page.
- [MyScenicDrives daily](https://www.myscenicdrives.com/store/forest-passes/southern-california/daily), [annual](https://www.myscenicdrives.com/store/forest-passes/southern-california/annual) and [FAQ](https://www.myscenicdrives.com/store/frequently-asked-questions): $5 and $30, "typically ships same day"; forest passes shipped by mail, cannot be downloaded or printed, receipt not valid; weekday orders by 2 pm PST usually ship that day; USPS First Class 2–9 days.
- [Big Bear Visitor Center](https://www.bigbear.com/travel-tools/visitor-center-big-bear-magazine/): sells $5 daily and $30 annual passes, cash or card; building hours 9 AM–5 PM Monday–Sunday; 909-866-7000.

## Not rechecked

- REI product pages (daily 810590, annual 810592): curl failed (HTTP/2 error, then a hang) and a web reader got 403. The guide labels them "checked September 19, 2026". REI store participation is verified separately through the vendor layer.
- No official digital day product was found for the Angeles, Cleveland or Los Padres forests in a Recreation.gov search. That is not proof none exists, and the guide does not claim one way or the other.

## Corrections

- Arrowbear Liquor and Deli (32861 Hilltop Blvd, Running Springs; September ObjectID 606) is no longer in the layer. It was replaced with Running Springs Fine Foods (31987 Hilltop Blvd), which is listed for daily and annual passes.
- The other eight September sellers are still listed with the same products. Their ObjectIDs changed (the layer was rebuilt), so match them by name and address, not by ID.

## Editorial choices

Cleveland and Los Padres seller groups are our own geography, built from vendor-map listings, and the guide says so. The guide keeps the San Bernardino name because the regional page and the Recreation.gov product still use it, and adds one dated line about the rename. The site-wide forest rename and the 21 dead `r05/sanbernardino` links in `data/trailheads.json` are out of scope here.
